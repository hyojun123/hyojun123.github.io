---
layout: post
title: 'Node.js 이벤트 루프 지연: API 하나가 느려지면 전부 느려지는 이유와 worker_threads로 옮기는 기준'
author : 효준
date: 2026-12-27 01:00
tags: [backend]
image: /files/covers/plug-socket.jpg
---

## 보고서 API를 열었는데 왜 로그인이 느려질까

Node.js 서버에 계산이 무거운 API를 하나 추가했습니다. 그 API가 느린 건 이해가 되는데, 이상하게 아무 상관 없는 로그인과 상태 확인까지 같이 느려집니다. DB도 한가하고 네트워크도 멀쩡합니다.

이럴 때 의심할 곳이 **이벤트 루프**입니다. Node.js는 자바스크립트 콜백을 기본적으로 스레드 하나에서 차례로 실행합니다. 한 요청이 그 스레드를 270ms 동안 붙잡으면, 그 사이에 도착한 다른 요청은 모두 기다립니다.

이 글은 이 상황을 직접 재현한 뒤 지연을 재고, 막는 함수를 찾고, 작업을 쪼개거나 `worker_threads`로 옮겼을 때 무엇이 달라지는지 비교합니다. `async`를 붙였는데도 전혀 나아지지 않는 경우도 함께 확인합니다.

<!--more-->

글의 숫자는 노트북(Apple M4 Pro, 14코어)의 Node.js v26.15.0에서 외부 패키지 없이 측정한 예제 결과입니다. DB는 쓰지 않았고, 가짜 주문 금액 5만 건을 메모리에 만들어 계산했습니다. 실제 서비스의 수치가 아니며, 환경에 따라 달라질 수 있습니다.

## 1. 왜 하나가 막히면 전부 막히나

Node.js 공식 가이드는 모든 요청과 응답이 이벤트 루프를 지나간다고 설명합니다. 그래서 콜백 하나가 오래 걸리면 다른 클라이언트는 차례를 얻지 못합니다. 가이드는 클라이언트를 공평하게 대하는 일이 애플리케이션의 책임이라고 말합니다.

흔히 헷갈리는 부분이 있습니다. DB 조회나 외부 API 호출처럼 **기다리는 일**은 이벤트 루프를 막지 않습니다. 결과가 올 때까지 다른 요청을 처리할 수 있기 때문입니다. 문제는 반복문, 큰 JSON 변환, 동기 암호화처럼 **CPU를 계속 쓰는 일**입니다.

공식 가이드가 서버에서 조심하라고 꼽는 것은 다음과 같습니다.

- **동기 API:** `crypto.pbkdf2Sync`, `zlib.deflateSync`, 동기 파일 시스템 함수, `child_process.execSync` 등
- **큰 JSON:** `JSON.parse`와 `JSON.stringify`는 입력 크기에 비례해 오래 걸립니다.
- **위험한 정규식:** `(a+)*`처럼 반복이 겹친 패턴은 특정 입력에서 아주 느려질 수 있습니다.

이 문제는 성능에만 그치지 않습니다. 가이드는 입력을 일부러 조작해 스레드를 붙잡아 두는 서비스 거부 공격으로도 이어질 수 있다고 경고합니다.

## 2. 재현: 가벼운 요청의 3분의 1이 100ms를 넘었다

예제 서버에는 API가 두 개 있습니다. `/ping`은 바로 `ok`를 돌려주고, `/report`는 주문 금액 평균의 신뢰구간을 계산합니다. 주문을 무작위로 다시 뽑아 평균 내기를 200번 반복하는 작업이라, CPU만 약 270ms 동안 씁니다.

```js
export function reportSync(amounts) {
  const means = [];
  for (let r = 0; r < ROUNDS; r++) means.push(resampleMean(amounts, r));   // 200번 반복
  return toInterval(means);
}
```

별도 프로세스에서 `/ping`을 10ms마다, `/report`를 500ms마다 5초 동안 보냈습니다. 앞 요청이 늦어져도 다음 요청은 예정된 시각에 보냅니다. 같은 실험을 세 번 반복해 범위로 적었습니다.

| 상황 | `/ping` p50 | `/ping` p99 | 100ms 넘은 `/ping` (500회 중) |
|---|---|---|---|
| `/report` 요청 없음 | 0.6ms | 1.1~1.2ms | 0회 |
| `/report`를 한 번에 계산 | 12.2~17.6ms | 259~260ms | 162~166회 |

`/ping`은 하는 일이 없는데도 p99가 약 260ms로 뛰었습니다. 보고서 계산 시간과 거의 같습니다. 계산이 시작된 직후 도착한 요청은 계산이 끝날 때까지 통째로 기다렸기 때문입니다. 평균 대신 p99를 봐야 하는 이유는 [p99와 SLO 글](/2026/12/08/latency-percentile-p99-slo/)에 정리해 두었습니다.

## 3. 이벤트 루프 지연을 재는 두 가지 숫자

응답 시간만 보면 DB가 느린지 루프가 막혔는지 구분하기 어렵습니다. Node.js에는 이를 직접 재는 기능이 `node:perf_hooks`에 들어 있습니다.

- **이벤트 루프 지연:** `monitorEventLoopDelay()`가 지연 시간을 히스토그램으로 모읍니다. 값의 단위는 **나노초**입니다.
- **이벤트 루프 사용률(ELU):** `performance.eventLoopUtilization()`이 루프가 일한 시간의 비율을 0~1로 알려 줍니다. CPU 사용률과는 다릅니다. 공식 문서는 `spawnSync`로 자식 프로세스를 기다리는 예를 듭니다. CPU는 거의 놀지만 루프는 막혀 있어 ELU가 1이 됩니다.

두 값을 주기적으로 로그로 남기는 코드입니다.

```js
import { monitorEventLoopDelay, performance } from 'node:perf_hooks';

export function watchEventLoop({ everyMs = 10_000, warnP99Ms = 100 } = {}) {
  const delay = monitorEventLoopDelay({ resolution: 10 });
  delay.enable();
  let last = performance.eventLoopUtilization();
  setInterval(() => {
    const now = performance.eventLoopUtilization();
    const row = {
      msg: 'event_loop',
      p99Ms: +(delay.percentile(99) / 1e6).toFixed(1),   // 나노초로 나온다
      maxMs: +(delay.max / 1e6).toFixed(1),
      elu: +performance.eventLoopUtilization(now, last).utilization.toFixed(2),
    };
    console[row.p99Ms > warnP99Ms ? 'warn' : 'log'](JSON.stringify(row));
    delay.reset();                                       // 구간마다 새로 센다
    last = now;
  }, everyMs).unref();
}
```

한가한 구간과 보고서를 계산한 구간에서 각각 이렇게 찍혔습니다. 확인하기 쉽게 주기를 2초로 줄여 실행한 결과입니다.

```text
{"msg":"event_loop","p99Ms":12.1,"maxMs":12.1,"elu":0}
{"msg":"event_loop","p99Ms":279.2,"maxMs":280,"elu":0.54}
```

읽을 때 주의할 점이 있습니다. **한가한 서버인데도 지연이 약 10~12ms로 나왔습니다.** 기본 방식은 `resolution`(기본값 10ms) 간격의 타이머로 표본을 모으므로, 이 예제에서는 그 간격이 값에 섞여 보였습니다. 0이 정상이라고 생각하고 알림 기준을 5ms로 잡으면 계속 울립니다. 평소 값을 먼저 재고 기준을 정하는 편이 안전합니다.

최신 문서에는 루프 반복마다 표본을 모으는 `samplePerIteration` 옵션도 있습니다. 두 방식의 값은 크게 다르므로 서로 비교하지 말라고 안내합니다. 서버마다 다른 방식을 섞어 쓰지 않아야 합니다.

## 4. 막는 함수 찾기: --cpu-prof

지연을 확인했다면 어떤 함수가 범인인지 찾아야 합니다. `--cpu-prof` 옵션을 붙이면 프로세스가 끝날 때 CPU 프로파일을 파일로 남깁니다. 문서상 기본 표본 간격은 1,000마이크로초입니다.

```bash
node --cpu-prof --cpu-prof-dir=./prof server.js
```

서버를 띄우고 `/report`를 다섯 번 호출한 뒤 종료했습니다. `.cpuprofile` 파일은 Chrome 개발자 도구에서 열 수도 있지만, JSON이라 짧은 스크립트로도 읽을 수 있습니다. 함수 자신이 쓴 시간을 합산해 정렬한 결과입니다.

```text
  1197ms  resampleMean work.js:16
  1001ms  (idle) :0
    11ms  compileForInternalLoader realm:425
```

`resampleMean` 하나에 시간이 몰려 있습니다. 다섯 번 호출했으니 한 번에 약 240ms씩 쓴 셈입니다. 여기서 끝내지 말고 **그 함수를 부른 요청이 무엇인지**도 확인해야 합니다. 요청 단위로 로그를 묶는 방법은 [요청 ID 글](/2026/12/09/request-id-propagation-structured-logging/)을 참고하세요.

이때 알고리즘 자체를 줄일 수 있는지 먼저 살펴보는 것이 순서입니다. 같은 계산을 반복한다면 결과를 캐시하고, DB가 더 잘하는 집계라면 쿼리로 옮깁니다. 아래 방법은 그래도 남는 계산에 씁니다.

## 5. 함정: async를 붙여도 그대로다

가장 흔한 첫 시도는 함수를 `async`로 바꾸고 중간에 `await`를 넣는 것입니다.

```js
// 겉보기만 나눈 것: await는 했지만 이벤트 루프로 돌아가지 않는다
async function reportFakeAsync() {
  const means = [];
  for (let r = 0; r < ROUNDS; r++) {
    means.push(resampleMean(amounts, r));
    await null;
  }
  return toInterval(means);
}
```

계산이 200조각으로 나뉘었지만 결과는 거의 그대로였습니다. `/ping` p99는 259~261ms, 100ms를 넘은 요청은 164~166회였습니다.

이미 끝난 값을 `await`하면 뒤에 이어질 코드가 마이크로태스크로 들어갑니다. 마이크로태스크는 큐가 빌 때까지 이어서 실행되므로, 새 요청을 받는 단계로 넘어가지 못합니다. 공식 문서도 `process.nextTick()`을 재귀로 부르면 같은 식으로 I/O가 굶을 수 있다고 경고합니다.

**`async`는 기다리는 일을 편하게 쓰는 문법이지, 계산을 다른 곳으로 옮겨 주는 장치가 아닙니다.**

## 6. 방법 1: 쪼개고 setImmediate로 차례 넘기기

진짜로 양보하려면 이벤트 루프가 다음 단계로 넘어가게 해야 합니다. `setImmediate`의 콜백은 I/O 콜백 이후의 단계에서 실행되고, 실행 중에 새로 넣은 것은 다음 반복으로 미뤄집니다. 그 사이에 밀린 요청이 처리됩니다.

```js
import { setImmediate as yieldToLoop } from 'node:timers/promises';

// 10ms 넘게 붙잡았으면 이벤트 루프에 차례를 넘긴다
async function reportChunked(budgetMs = 10) {
  const means = [];
  let started = performance.now();
  for (let r = 0; r < ROUNDS; r++) {
    means.push(resampleMean(amounts, r));
    if (performance.now() - started >= budgetMs) {
      await yieldToLoop();
      started = performance.now();
    }
  }
  return toInterval(means);
}
```

`/ping` p99는 약 260ms에서 **13.3~13.9ms**로 줄었고, 100ms를 넘은 요청은 없었습니다. 보고서 응답 시간의 중앙값도 269~271ms로 한 번에 계산할 때와 비슷했습니다.

건수 대신 **시간**으로 끊은 데는 이유가 있습니다. "1,000건마다 양보"처럼 정하면 한 건의 처리 시간이 늘었을 때 조각도 같이 길어집니다. 시간을 기준으로 하면 다른 요청이 기다리는 시간을 직접 조절할 수 있습니다. 다만 반복 한 번이 이미 길다면 그 안쪽도 나눠야 합니다.

### 쪼개기의 한계: 총 계산량은 줄지 않는다

공식 가이드는 이 방식이 이벤트 루프만 쓰므로 여러 코어의 이점을 얻지 못한다고 설명합니다. 주문을 20만 건으로 늘려 계산이 약 890ms 걸리게 하고, 요청은 그대로 500ms마다 보내 보았습니다. 들어오는 일이 한 코어가 처리할 수 있는 양보다 많은 상황입니다. 두 번 반복한 범위입니다.

| 방법 | `/ping` p99 | `/report` p50 | ELU |
|---|---|---|---|
| 한 번에 계산 | 6,047~6,523ms | 1,770~1,812ms | 1 |
| 쪼개서 계산 | 138~208ms | 4,893~4,971ms | 1 |
| Worker 풀 4개 | 0.3~0.5ms | 915~918ms | 0.01 |

쪼개면 `/ping`은 훨씬 나아지지만 보고서는 오히려 더 늦게 끝났습니다. 여러 보고서가 번갈아 조금씩 진행되면서 다 함께 늦어진 것입니다. **ELU가 1에 붙어 있다면 쪼개기로는 부족하고, 계산을 루프 밖으로 내보내야 합니다.**

## 7. 방법 2: worker_threads로 옮기기

`worker_threads`는 자바스크립트를 다른 스레드에서 병렬로 실행합니다. 공식 문서는 CPU를 많이 쓰는 작업에 유용하고, I/O 위주 작업에는 별로 도움이 되지 않는다고 설명합니다. 세 가지 방식의 차이를 그림으로 보면 이렇습니다.

<img src="{{ site.baseurl }}/files/event-loop-lag-worker-threads/event-loop-sync-chunk-worker.svg" alt="보고서 계산 방식 세 가지의 시간 흐름 비교. 한 번에 계산하면 끝난 뒤에야 밀린 요청을 처리하고, 쪼개서 계산하면 조각 사이에 요청이 끼어들며, worker_threads로 옮기면 메인 스레드는 요청만 처리하고 작업자 스레드가 계산한다" style="max-width:100%;height:auto;">

작업자 쪽 코드는 짧습니다.

```js
// report-worker.js
import { parentPort, workerData } from 'node:worker_threads';
import { reportSync } from './work.js';

parentPort.on('message', () => {
  parentPort.postMessage(reportSync(workerData.amounts));
});
```

요청마다 새로 만들지 않고 정해진 수의 작업자를 재사용하는 풀을 만듭니다. 공식 문서도 풀을 권하며, 매번 만들면 생성 비용이 이득보다 클 수 있다고 설명합니다.

```js
// pool.js
import { Worker } from 'node:worker_threads';
import { AsyncResource } from 'node:async_hooks';

export class ReportPool {
  constructor(size, amounts, maxQueue = 20) {
    this.amounts = amounts;
    this.maxQueue = maxQueue;
    this.idle = [];
    this.queue = [];
    for (let i = 0; i < size; i++) this.addWorker();
  }

  addWorker() {
    const worker = new Worker(new URL('./report-worker.js', import.meta.url), {
      workerData: { amounts: this.amounts },   // SharedArrayBuffer라 복사되지 않는다
    });
    worker.on('message', (result) => {
      const job = worker.job;
      worker.job = null;
      this.idle.push(worker);
      this.next();
      job.done(null, result);
    });
    worker.on('error', (err) => { worker.failure = err; });
    worker.on('exit', (code) => {              // 죽은 작업자는 빼고 새로 채운다
      this.idle = this.idle.filter((w) => w !== worker);
      worker.job?.done(worker.failure ?? new Error(`worker exit ${code}`));
      this.addWorker();
    });
    this.idle.push(worker);
    this.next();
  }

  run() {
    if (this.idle.length === 0 && this.queue.length >= this.maxQueue) {
      return Promise.reject(new Error('QUEUE_FULL'));
    }
    return new Promise((resolve, reject) => {
      const done = AsyncResource.bind((err, value) => (err ? reject(err) : resolve(value)));
      this.queue.push({ done });
      this.next();
    });
  }

  next() {
    if (this.queue.length === 0 || this.idle.length === 0) return;
    const worker = this.idle.pop();
    worker.job = this.queue.shift();
    worker.postMessage('run');
  }
}
```

2절과 같은 조건으로 잰 전체 결과입니다. 계산 결과는 모든 방법에서 같았습니다.

| 방법 | `/ping` p99 | `/report` p50 | 루프 지연 p99 | ELU |
|---|---|---|---|---|
| 한 번에 계산 | 259~260ms | 269~270ms | 276~278ms | 0.54~0.55 |
| `await null`만 추가 | 259~261ms | 270~271ms | 277~279ms | 0.54~0.55 |
| 쪼개서 계산 | 13.3~13.9ms | 269~271ms | 23~28ms | 0.55 |
| 요청마다 새 Worker | 0.6~1.0ms | 271~274ms | 12~13ms | 0.01 |
| Worker 풀 4개 | 0.7~1.0ms | 269~271ms | 12ms | 0.01 |

쪼개기는 ELU가 그대로인데 Worker는 0.01로 떨어졌습니다. 전자는 같은 스레드에서 일을 나눠 한 것이고, 후자는 일을 밖으로 내보낸 것이라는 차이가 숫자로 드러납니다.

### 보고서 8개가 한꺼번에 오면

동시에 8개를 보내고 모두 끝날 때까지 걸린 시간을 세 번 쟀습니다.

| 방법 | 첫 응답 | 전부 끝난 시간 |
|---|---|---|
| 한 번에 계산 | 237~238ms | 1,915~1,963ms |
| 쪼개서 계산 | 1,511~1,603ms | 1,916~1,952ms |
| 요청마다 새 Worker | 276~281ms | 279~286ms |
| Worker 풀 4개 | 268ms | 539~541ms |

풀이 "요청마다 새 Worker"보다 느린 것은 예상과 달라 보일 수 있습니다. 풀은 4개씩 두 번에 나눠 처리했고, 새 Worker 방식은 스레드 8개를 한꺼번에 띄웠기 때문입니다. 이 노트북은 코어가 14개라 8개가 동시에 돌 수 있었습니다. 빈 Worker가 뜨는 데 걸린 시간도 중앙값 약 3.7ms로, 270ms짜리 작업에 비하면 작았습니다.

그래도 풀을 권하는 까닭은 **상한** 때문입니다. 요청마다 스레드를 만들면 요청이 몰릴 때 스레드와 메모리도 함께 늘어납니다. 작업이 몇 ms로 짧다면 생성 비용의 비중도 커집니다.

## 8. 옮길 때 자주 놓치는 것

### 데이터를 넘기는 비용은 메인 스레드가 낸다

`postMessage`로 보낸 값은 복사됩니다. 이 복사는 보내는 쪽에서 바로 일어나므로, 큰 객체를 넘기면 **이벤트 루프가 다시 막힙니다.** 20만 건을 넘길 때 `postMessage` 호출이 메인 스레드를 붙잡은 시간입니다(20회 중앙값, 두 번 실행).

| 넘기는 방식 | 메인 스레드가 붙잡힌 시간 |
|---|---|
| 객체 배열 복사 (필드 4개) | 약 21ms |
| `Float64Array` 복사 | 약 0.07ms |
| `Float64Array` 이전(transfer) | 0.01ms 미만 |
| `SharedArrayBuffer` 공유 | 0.01ms 미만 |

객체 배열과 숫자 배열은 담은 정보량이 달라 똑같은 조건의 비교는 아닙니다. 그래도 방향은 분명합니다. 필요한 필드만 숫자 배열로 넘기거나, 아예 조회 조건만 넘겨 작업자가 직접 DB에서 읽게 하는 편이 좋습니다.

이전한 버퍼는 보낸 쪽에서 더 쓸 수 없습니다. `SharedArrayBuffer`는 양쪽에서 접근할 수 있는 대신, 동시에 고치면 경합이 생깁니다. 예제처럼 읽기 전용으로 쓰면 이 문제를 피할 수 있습니다.

### 대기열에는 끝이 있어야 한다

풀이 꽉 찼는데 계속 받기만 하면 대기열이 메모리를 채우고, 사용자는 이미 포기한 요청의 결과를 서버가 뒤늦게 계산합니다. 작업자 1개, 대기열 2칸으로 요청 4개를 보내면 마지막 요청은 바로 `QUEUE_FULL`로 거절됩니다. 예제 서버는 이를 503으로 돌려줍니다. 자세한 설계는 [큐 백프레셔 글](/2026/12/06/queue-backpressure-dlq-redis-streams/)에서 다뤘습니다.

### 작업자는 죽을 수 있다

작업자에서 잡히지 않은 예외가 나면 그 작업자는 종료됩니다. 이때 기다리던 요청에 오류를 돌려주지 않으면 요청이 영원히 끝나지 않습니다. 예제에서 계산 중인 작업자를 강제로 종료하니, 그 요청은 `worker exit 1`로 실패했고 다음 요청은 새 작업자가 정상 처리했습니다.

다만 이 풀은 설명용이라 빠진 것이 있습니다. 작업자가 **시작하자마자 죽는 오류**라면 쉬지 않고 다시 만들게 됩니다. 실제로 쓸 때는 재시작 간격과 횟수 제한, 작업별 시간 제한, 종료 처리를 더하거나 검증된 풀 라이브러리를 쓰는 편이 낫습니다.

### 비동기 암호화와 압축은 이미 다른 스레드에서 돈다

`crypto.pbkdf2()`나 비동기 `zlib` 함수는 libuv의 스레드 풀에서 실행되므로, 굳이 Worker로 옮기기 전에 동기 함수부터 비동기 함수로 바꾸면 됩니다. 이 풀의 기본 크기는 4이고, 비동기 파일 작업과 `dns.lookup()`도 함께 씁니다. 암호화 작업이 풀을 다 차지하면 파일 읽기까지 기다릴 수 있다는 뜻입니다. 크기는 프로세스를 시작할 때 `UV_THREADPOOL_SIZE` 환경 변수로 조절합니다.

### 이 실험의 한계

- 모든 부하를 노트북 한 대에서 만들었습니다. CPU가 1~2개인 컨테이너라면 Worker를 늘려도 병렬로 돌 코어가 없어 이득이 작아집니다. 풀 크기는 배포 환경의 CPU 제한에 맞춰 다시 재야 합니다.
- `/ping` p50은 보고서가 없을 때(0.6ms)보다 Worker를 쓸 때(0.2ms) 더 짧게 나왔습니다. 원인은 확인하지 않았으므로, 1ms 아래의 차이에는 의미를 두지 않는 것이 좋습니다.
- 서버 프로세스를 여러 개 띄우면 막힘의 영향은 나뉘지만, 막힌 프로세스에 배정된 요청은 여전히 기다립니다.

## 9. 어떤 방법을 고를까

| 상황 | 먼저 해 볼 방법 |
|---|---|
| 동기 API(`pbkdf2Sync`, `readFileSync` 등)를 요청 처리 중에 사용 | 비동기 버전으로 교체 |
| 단순 반복문이고, 가끔 실행되며, ELU에 여유가 있음 | 시간 기준으로 쪼개고 `setImmediate` |
| 계산이 무겁거나 자주 겹치고, ELU가 1에 가까움 | `worker_threads` 풀 |
| 몇 초 넘게 걸려 응답을 붙잡아 두기 곤란함 | 작업 큐에 넣고 별도 프로세스에서 처리 |
| 원인을 아직 모름 | 루프 지연·ELU 기록 후 `--cpu-prof` |

마지막에서 두 번째 경우처럼 접수와 처리를 나누는 API 설계는 [오래 걸리는 작업을 비동기 API로 만드는 글](/2026/12/21/llm-long-job-async-api/)을 참고하세요. LLM 작업을 예로 들었지만 구조는 같습니다.

## 마무리

- 상관없는 API까지 함께 느려졌다면 이벤트 루프가 막혔는지부터 확인합니다. 예제에서는 270ms짜리 계산 때문에 `/ping` p99도 약 260ms가 됐습니다.
- `monitorEventLoopDelay()`와 ELU를 함께 기록합니다. 지연 값은 나노초이고, 한가할 때도 10ms 안팎이 나올 수 있으니 평소 값을 기준으로 삼습니다.
- `async`와 `await`만 붙이면 계산은 여전히 루프를 막습니다. `setImmediate`로 차례를 넘겨야 합니다.
- 쪼개기는 다른 요청을 살리지만 총 계산량은 그대로입니다. ELU가 1에 가까우면 Worker 풀로 옮깁니다.
- 풀에는 대기열 상한과 작업자 장애 처리를 넣고, 큰 객체를 그대로 넘기지 않습니다.

## 참고 자료

- Node.js, [Don't Block the Event Loop (or the Worker Pool)](https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop)
- Node.js, [The Node.js Event Loop](https://nodejs.org/learn/asynchronous-work/event-loop-timers-and-nexttick)
- Node.js, [Performance measurement APIs (v26 문서)](https://nodejs.org/docs/latest-v26.x/api/perf_hooks.html)
- Node.js, [Worker threads (v26 문서)](https://nodejs.org/docs/latest-v26.x/api/worker_threads.html)
- Node.js, [Timers (v26 문서)](https://nodejs.org/docs/latest-v26.x/api/timers.html)
- Node.js, [Command-line API (v26 문서)](https://nodejs.org/docs/latest-v26.x/api/cli.html)
- libuv, [Thread pool work scheduling](https://docs.libuv.org/en/v1.x/threadpool.html)
