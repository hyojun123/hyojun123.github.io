---
layout: post
title: '요청 ID 전파와 구조화 로그: 장애 난 요청 하나의 로그를 여러 서비스에서 정확히 찾는 법'
author : 효준
date: 2026-12-09 01:00
tags: [backend]
image: /files/covers/links.jpg
---

## 로그는 넘치는데 원인은 안 보인다

고객 한 명이 "결제 버튼을 눌렀더니 오류가 났다"고 문의합니다. 시각은 대략 알고 있습니다. 게이트웨이 로그를 열어 그 시각의 `ERROR` 줄을 찾았지만, 그 뒤에 있는 주문 서비스와 결제 서비스 로그에는 같은 시간대에 다른 사용자의 요청이 수백 줄 섞여 있습니다. 어느 줄이 이 고객의 요청인지 알 방법이 없습니다.

서비스가 하나일 때는 시간 순서만으로도 버틸 수 있습니다. 하지만 요청 하나가 여러 서비스를 거치고 동시에 수십 개가 처리되면, 각 서비스의 로그는 서로 다른 요청의 줄이 뒤섞인 상태가 됩니다. 필요한 것은 "이 줄은 어느 요청의 것인가"를 알려 주는 표시, 즉 **요청 ID**와 그것을 모든 서비스에 똑같이 실어 나르는 **전파**입니다.

이 글은 서비스 세 개로 이루어진 결제 흐름을 Node.js로 만들어, ID 없는 로그에서 실패 요청을 찾을 때 얼마나 많은 줄을 뒤져야 하는지 측정합니다. 그다음 ID를 인자로 넘기는 방식, `AsyncLocalStorage`와 W3C `traceparent` 헤더로 자동 전파하는 방식, 구조화(JSON) 로그를 차례로 적용하고 같은 조건에서 다시 측정합니다.

<!--more-->

글의 숫자는 Apple M4 Pro 맥북에서 Node.js v24.3.0 표준 라이브러리만으로 띄운 **가짜 HTTP 서비스 세 개**(gateway → order → payment, 처리 시간은 `setTimeout`으로 흉내 냄)로 측정한 예제 결과입니다. 실제 서비스의 수치가 아니며, 환경에 따라 달라질 수 있습니다. 실험마다 요청 1,000개를 동시 50개로 보냈고, 결제 서비스는 약 3% 확률로 실패하게 했습니다. 시드를 바꿔 세 번 돌린 값을 범위로 적었습니다.

## 1. 로그가 섞이는 이유

요청 하나는 이렇게 흘러갑니다. 게이트웨이가 요청을 받아 주문 서비스를 부르고, 주문 서비스는 재고를 잡은 뒤 결제 서비스를 부릅니다. 이 과정에서 서비스 세 곳이 각자 로그를 남기고, 한 요청이 남기는 줄은 7줄입니다.

```
2026-12-09T01:00:00.496Z INFO gateway: GET /checkout
2026-12-09T01:00:00.498Z INFO order: order received
2026-12-09T01:00:00.499Z INFO order: stock reserved
2026-12-09T01:00:00.500Z INFO payment: charge start
2026-12-09T01:00:00.512Z ERROR payment: card declined by issuer
...
```

요청이 하나뿐이면 이 순서 그대로 읽힙니다. 하지만 동시에 50개가 처리되면 그 사이사이에 다른 요청의 `order received`, `charge start`가 끼어듭니다. 서비스마다 로그 파일이나 수집 위치가 다르면 더 어렵습니다. 각 서비스의 시계가 조금씩 어긋나 있으면 시각으로 줄을 맞추는 것조차 믿을 수 없습니다.

AWS Builders' Library의 「Instrumenting distributed systems for operational visibility」는 이 문제의 해법으로 **트레이스 ID를 로그에 남기고 백엔드 호출에 전파하라**고 권합니다. 처음 요청을 받는 "front door" 서비스가 작업 단위마다 ID를 붙이고, 이후 서비스들이 그 ID를 이어받아 남기면 서비스 사이의 로그를 맞춰 볼 수 있다는 설명입니다.

## 2. 재현: ID 없는 로그에서 실패 요청 찾기

먼저 아무 ID도 남기지 않는 평범한 텍스트 로그(plain)로 돌렸습니다. 그리고 실패한 요청마다, 그 요청이 시작해서 끝날 때까지의 시간 동안 order·payment 서비스에 찍힌 줄을 셌습니다. ID가 없으면 조사하는 사람은 이 줄을 전부 후보로 놓고 봐야 합니다.

| 측정값 (3회) | 결과 |
|---|---|
| 전체 로그 줄 수 | 7,000줄 |
| 실패한 요청 수 | 29~36건 |
| 실패 요청 하나가 실제로 남긴 줄 | 7줄 (order·payment 5줄) |
| 같은 시간대 order·payment 후보 줄 (중앙값) | 236~277줄 |
| 같은 시간대 order·payment 후보 줄 (최댓값) | 352~442줄 |

실패 요청 하나가 order·payment에 남긴 줄은 5줄인데, 같은 시간대에 찍힌 줄은 중앙값으로 236~277줄이었습니다. 찾아야 할 줄의 약 50배나 되는 후보 속에서 고르는 셈입니다. 게다가 이 예제의 결제 실패 메시지는 모두 같은 문장이라, 같은 시간대에 실패가 두 건 겹치면 어느 쪽이 문의한 고객의 것인지도 구분할 수 없습니다.

## 3. 해결 1: ID를 인자로 넘기기

가장 먼저 떠오르는 방법은 게이트웨이에서 ID를 만들어 헤더로 넘기고, 각 서비스에서는 로그를 찍을 때마다 그 ID를 인자로 넘기는 것입니다.

```js
const order = http.createServer(async (req, res) => {
  const reqId = req.headers['x-request-id'];
  log.info('order received', { requestId: reqId });
  await checkStock();                       // ← 여기에는 reqId를 안 넘겼다
  const r = await call(PAY_PORT, '/charge', { 'x-request-id': reqId });
  ...
});

async function checkStock() {
  await reserve();
  log.info('stock reserved');               // requestId 없음
}
```

예제에서는 재고 확인 헬퍼 하나에만 ID를 넘기지 않았습니다. 그 결과 ID가 붙은 줄은 **85.7%**(7줄 중 6줄)였고, 실패 요청을 ID로 검색하면 그 요청 줄의 85.7%만 찾았습니다. 세 번 모두 같았습니다.

이 방식의 약점은 사람이 모든 호출 경로에 ID를 빠짐없이 넘겨야 한다는 점입니다. 함수 시그니처마다 `requestId` 인자가 늘어나고, 라이브러리 안쪽이나 새로 추가한 헬퍼에서는 쉽게 빠집니다. 빠진 줄은 오류가 나지도 않으니 장애가 나서 그 줄이 필요해질 때까지 아무도 모릅니다.

## 4. 해결 2: AsyncLocalStorage로 자동으로 붙이기

Node.js에는 비동기 호출을 따라 값을 이어 주는 `AsyncLocalStorage`가 있습니다. 공식 문서에서 안정(Stable) 등급이며, v16.4.0부터 Experimental에서 Stable로 바뀌었습니다. `run(store, callback)` 안에서 시작된 비동기 작업은 `getStore()`로 같은 값을 꺼낼 수 있고, 그 밖에서는 `undefined`가 나옵니다.

요청이 들어올 때 컨텍스트를 한 번 만들고, 로거가 매번 컨텍스트에서 ID를 꺼내 붙이게 하면 각 함수는 ID를 몰라도 됩니다.

```js
const { AsyncLocalStorage } = require('node:async_hooks');
const als = new AsyncLocalStorage();

function makeLogger(service) {
  const write = (level, msg, fields = {}) => {
    const ctx = als.getStore() ?? {};
    out.write(JSON.stringify({
      ts: new Date().toISOString(), level, service, msg,
      requestId: ctx.requestId, traceId: ctx.traceId, spanId: ctx.spanId,
      ...fields,
    }) + '\n');
  };
  return { info: (m, f) => write('INFO', m, f), error: (m, f) => write('ERROR', m, f) };
}

// 서버 진입점: 요청마다 컨텍스트를 만든다
function withContext(req, handler) {
  const tp = parseTraceparent(req.headers['traceparent']);
  const ctx = {
    requestId: req.headers['x-request-id'] || crypto.randomUUID(),
    traceId: tp ? tp.traceId : crypto.randomBytes(16).toString('hex'),
    spanId: crypto.randomBytes(8).toString('hex'),   // 이 서비스가 하는 작업의 ID
  };
  return als.run(ctx, handler);
}
```

문서는 컨텍스트에 들어가는 방법으로 `enterWith()`도 소개하지만, 이 메서드는 아직 Experimental이고 특별한 이유가 없으면 `run()`을 쓰라고 안내합니다. `enterWith()`는 현재 동기 실행 전체에 컨텍스트를 바꿔 같은 이벤트 핸들러 뒤쪽 코드에도 영향을 줄 수 있기 때문입니다.

### 다음 서비스로 넘길 때는 traceparent

서비스 경계를 넘을 때는 헤더로 넘깁니다. 자체 헤더(`x-request-id`)를 써도 되지만, W3C Trace Context 표준(2021년 11월 23일 Recommendation)의 `traceparent` 헤더를 쓰면 트레이싱 도구와도 맞출 수 있습니다. 형식은 `버전-trace-id-parent-id-trace-flags`이고, trace-id는 16진수 32자, parent-id는 16진수 16자입니다. 표준 문서의 예시는 `00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01`입니다.

```js
function parseTraceparent(h) {
  const m = /^00-([0-9a-f]{32})-([0-9a-f]{16})-([0-9a-f]{2})$/.exec(h || '');
  if (!m) return null;
  if (/^0+$/.test(m[1]) || /^0+$/.test(m[2])) return null; // 전부 0이면 무효
  return { traceId: m[1], parentId: m[2], flags: m[3] };
}

function outgoingHeaders() {
  const c = als.getStore();
  return {
    'x-request-id': c.requestId,
    traceparent: `00-${c.traceId}-${c.spanId}-01`,   // parent-id 자리에 내 span id
  };
}
```

표준은 trace-id나 parent-id가 모두 0이면 무효로 보고 그 `traceparent`를 무시해야 한다고 정합니다. 또 다음 서비스로 넘길 때 parent-id를 현재 작업의 ID로 바꾸는 것을 가장 일반적인 동작이자 기본값으로 봅니다. 그래서 예제는 trace-id는 그대로 두고 parent-id 자리에 자기 `spanId`를 넣어 넘깁니다. 위 정규식은 버전 `00`만 받도록 단순화한 것이라, 다른 버전을 받아야 한다면 표준 문서의 처리 규칙을 따로 확인해야 합니다.

### 결과

| 방식 | ID가 붙은 줄 | 실패 요청을 ID로 검색해 찾은 비율 | 다른 요청 줄이 섞인 수 |
|---|---|---|---|
| plain (ID 없음) | 0% | 검색 불가 | - |
| ID를 인자로 넘기기 | 85.7% | 85.7% | 0줄 |
| AsyncLocalStorage + 헤더 전파 | 100% | 100% | 0줄 |

세 번 모두 같은 결과였습니다. 실패 요청의 게이트웨이 `ERROR` 줄에서 `requestId`를 하나 꺼내 검색하면 서비스 세 곳에 흩어진 7줄이 정확히 나왔고, 다른 요청의 줄은 한 줄도 섞이지 않았습니다. 별도로 요청 200개를 돌려 확인했을 때도 200개 요청 모두가 서비스 세 곳에서 trace-id 하나로 묶였습니다.

```json
{"level":"INFO","service":"gateway","msg":"GET /checkout","requestId":"a74385ab-...","traceId":"1d32b450...","spanId":"2cf51207..."}
{"level":"INFO","service":"order","msg":"order received","requestId":"a74385ab-...","traceId":"1d32b450...","spanId":"778dbb9e..."}
{"level":"ERROR","service":"payment","msg":"card declined by issuer","requestId":"a74385ab-...","traceId":"1d32b450...","spanId":"1ccf23a0..."}
{"level":"ERROR","service":"gateway","msg":"checkout failed status=502","requestId":"a74385ab-...","traceId":"1d32b450...","spanId":"2cf51207..."}
```

trace-id는 서비스 세 곳에서 같고 span-id는 서비스마다 다릅니다. 그래서 trace-id로는 요청 전체를 모으고, span-id로는 그중 어느 서비스의 작업인지 나눌 수 있습니다.

## 5. 함정: 타이머가 컨텍스트를 붙잡는다

`AsyncLocalStorage`를 붙였다고 끝은 아닙니다. 예제에 흔한 패턴 하나를 넣어 봤습니다. 감사 로그를 요청마다 바로 쓰지 않고 모았다가 20ms마다 한꺼번에 쓰는 배처입니다. 첫 항목이 들어올 때 `setTimeout`을 겁니다.

```js
function makeBatcher(log) {
  let items = [], timer = null;
  return (item) => {
    items.push(item);
    if (!timer) timer = setTimeout(() => {          // 첫 요청의 컨텍스트 안에서 만들어진다
      for (const it of items) log.info(`audit saved order=${it.order}`);
      items = []; timer = null;
    }, 20);
  };
}
```

`run()` 안에서 만든 비동기 작업은 그 컨텍스트를 이어받으니, 이 타이머는 **첫 항목을 넣은 요청**의 컨텍스트에 속합니다. 그래서 같은 묶음에 들어간 다른 요청의 감사 로그도 전부 첫 요청의 ID를 달고 찍힙니다. 결과는 아래와 같았습니다.

| 측정값 (3회) | 배처 그대로 | 넣을 때 컨텍스트 저장 |
|---|---|---|
| 감사 로그 줄 | 964~975줄 | 960~970줄 |
| 다른 요청의 ID가 붙은 줄 | 941~952줄 (약 97~98%) | 0줄 |
| ID가 붙은 줄 비율 | 100% | 100% |

눈여겨볼 점은 "ID가 붙은 줄 비율"이 두 경우 모두 100%라는 것입니다. ID가 빠진 줄은 찾기 쉽지만, **엉뚱한 ID가 붙은 줄**은 비율 지표로 잡히지 않고 조사하는 사람을 잘못된 요청으로 데려갑니다. 제대로 붙은 20여 줄은 타이머를 만든 요청, 즉 묶음마다 첫 항목의 줄입니다.

고치는 방법은 항목을 넣는 순간의 컨텍스트를 함께 저장해 두었다가, 쓸 때 그 컨텍스트 안에서 실행하는 것입니다. Node.js 문서는 이 용도로 `AsyncLocalStorage.snapshot()`과 `AsyncLocalStorage.bind(fn)`을 제공합니다. 둘 다 v19.8.0·v18.16.0에 추가되었고 v23.11.0·v22.15.0에서 안정 API로 표시되었습니다.

```js
return (item) => {
  item.ctx = AsyncLocalStorage.snapshot();   // 넣는 순간의 컨텍스트
  items.push(item);
  if (!timer) timer = setTimeout(() => {
    for (const it of items) it.ctx(() => log.info(`audit saved order=${it.order}`));
    items = []; timer = null;
  }, 20);
};
```

이렇게 바꾼 뒤 엉뚱한 ID가 붙은 줄은 세 번 모두 0줄이었습니다. 컨텍스트를 저장하는 대신 `requestId`를 항목 데이터에 직접 넣어도 됩니다. 공식 문서의 "Context loss" 절은 드물게 비동기 작업 중 컨텍스트가 끊길 수 있다고 하며, 콜백 기반 API나 직접 만든 thenable에는 `AsyncResource`를, 콜백 코드에는 `util.promisify()`로 감싸기를 권합니다. 의심되는 호출 뒤에서 `getStore()`를 찍어 `undefined`가 나오는 지점을 찾으라는 디버깅 방법도 함께 안내합니다.

## 6. 해결 3: 로그를 JSON 한 줄로 남기기

요청 ID만큼 중요한 것이 로그 형식입니다. 위 예제는 처음부터 JSON 한 줄로 남겼는데, 텍스트 로그와 비교하면 차이가 분명합니다. 사용자 입력에 줄바꿈이 들어온 경우를 만들어 봤습니다.

```js
const evil = 'kim\n2026-12-09T00:00:00.000Z ERROR payment: refund approved amount=990000';
`... INFO gateway: login user=${evil}`                    // 텍스트
JSON.stringify({ level: 'INFO', msg: 'login', user: evil }) // JSON
```

| 형식 | 실제로 생긴 줄 수 | 로그에 생긴 `ERROR` 줄 |
|---|---|---|
| 텍스트 | 2줄 | 1줄 (가짜) |
| JSON | 1줄 | 0줄 (`level`은 `INFO`) |

텍스트 로그에서는 사용자가 넣은 문자열이 그대로 새 줄이 되어, 실제로 일어나지 않은 `ERROR payment: refund approved` 줄이 생겼습니다. JSON에서는 줄바꿈이 `\n`으로 이스케이프되어 한 줄로 남고, `level` 필드도 바뀌지 않았습니다. AWS 글도 로그에 들어가는 입력을 인코딩·이스케이프하고 길이를 제한해 정제하라고 권합니다.

JSON 로그의 장점은 검색과 집계에서도 드러납니다. `requestId`, `service`, `level`이 필드로 나뉘어 있으니 "payment 서비스의 ERROR 중 requestId가 X인 줄"처럼 필드 단위로 정확히 거를 수 있습니다. OpenTelemetry의 로그 데이터 모델(Stable)도 `TraceId`, `SpanId`, `TraceFlags`를 로그 레코드의 최상위 필드로 두고, `TraceId`를 W3C Trace Context가 정의한 요청 트레이스 ID라고 설명합니다. 나중에 트레이싱 도구를 붙일 생각이라면 필드 이름을 처음부터 이 모델에 맞춰 두면 옮기기 쉽습니다.

### 비용은 얼마나 드나

로그 한 줄을 문자열로 만드는 비용을 30만 번씩 재 봤습니다. 디스크나 네트워크로 쓰는 시간은 빼고 문자열을 만드는 시간만 잰 값입니다.

| 방식 | 한 줄 만드는 시간 (3회) |
|---|---|
| 텍스트 (템플릿 문자열) | 305~370ns |
| JSON.stringify | 440~469ns |
| JSON.stringify + `getStore()`로 ID 3개 추가 | 524~533ns |

JSON에 컨텍스트 조회까지 더해도 한 줄에 0.2µs 안팎이 더 들었습니다. 이 예제 요청 하나가 서비스마다 수십 ms를 쓰는 것과 비교하면 작은 값입니다. 다만 실제 비용은 쓰기 I/O와 로그 저장·수집 쪽이 훨씬 크니, 줄 길이와 양을 따로 관리해야 합니다.

## 7. 주의할 점과 한계

- **민감 정보는 남기지 않습니다.** 필드로 나누면 요청 본문을 통째로 넣고 싶어지지만, AWS 글은 처리에 필요 없는 민감한 파라미터를 로그에서 빼고 로그 자체에도 접근 제어와 암호화를 두라고 권합니다.
- **로그 양이 곧 비용입니다.** 같은 글은 요청마다 자세히 남기는 것이 비쌀 수 있다며 샘플링, 메모리 집계, 로그 볼륨 부하 테스트를 권합니다.
- **밖에서 들어온 ID를 그대로 믿지 않습니다.** 예제는 `x-request-id`를 검사 없이 받았지만, 실제로는 길이와 문자 형식을 검사하고 맞지 않으면 새로 만드는 편이 안전합니다. `traceparent`도 형식이 틀리거나 전부 0이면 무시해야 합니다.
- **실패한 호출의 ID도 남깁니다.** 외부 API가 응답에 자체 요청 ID를 준다면, 실패했을 때 그 ID를 같이 남겨야 상대 쪽에 문의할 수 있습니다. AWS 글도 실패한 서비스 호출의 요청 ID를 로그에 남기라고 권합니다.
- **큐와 배치에도 실어야 합니다.** HTTP 헤더만 챙기면 메시지 큐를 거치는 순간 ID가 끊깁니다. 메시지에 ID를 넣고 소비자에서 다시 `run()`으로 컨텍스트를 만듭니다. 큐 처리 자체는 [큐 백프레셔와 DLQ](/2026/12/06/queue-backpressure-dlq-redis-streams/) 글에서 다뤘습니다.
- **예제의 한계.** 서비스 세 개가 한 프로세스 안에 있어 시계가 같았습니다. 서버가 나뉘면 시계 오차 때문에 시간 기준 찾기는 이 결과보다 더 어려워지고, 요청 ID의 가치는 더 커집니다.

## 8. 어떤 방법을 고를까

| 상황 | 추천 | 이유 |
|---|---|---|
| 서비스가 하나, 동시 요청도 적음 | 요청 ID + JSON 로그 | 전파할 곳이 없어도 섞인 줄을 가를 수 있음 |
| 서비스 여러 개가 HTTP로 연결 | AsyncLocalStorage + `traceparent` 전파 | 함수마다 ID를 넘기지 않아도 모든 줄에 붙음 |
| 타이머·배치·커넥션 풀 등 공유 자원 | `snapshot()`/`bind()` 또는 ID를 데이터에 저장 | 엉뚱한 ID가 붙는 것을 막음 |
| 큐·비동기 작업자 | 메시지에 ID를 넣고 소비자에서 `run()` | 헤더가 없는 경계에서도 이어짐 |
| 트레이싱 도구 도입 예정 | OpenTelemetry 로그 모델 필드 이름 사용 | 로그와 트레이스를 같은 ID로 연결 |

요청 ID를 붙였다면 장애를 알아채는 쪽과 연결하면 좋습니다. [p99 응답 시간과 SLO](/2026/12/08/latency-percentile-p99-slo/)로 느려진 것을 알아채고, 느린 요청의 ID로 로그를 찾아 [타임아웃·서킷 브레이커](/2026/11/26/timeout-circuit-breaker-bulkhead/) 중 어디서 막혔는지 보는 흐름이 만들어집니다.

## 마무리

- ID 없는 로그에서는 실패 요청 하나(order·payment 5줄)를 찾으려고 같은 시간대의 236~277줄(중앙값)을 뒤져야 했습니다.
- ID를 인자로 넘기면 헬퍼 하나만 빠뜨려도 ID가 붙은 줄이 85.7%로 떨어졌습니다.
- `AsyncLocalStorage`와 `traceparent` 전파로 모든 줄에 ID가 붙었고, ID 하나로 서비스 세 곳의 줄을 정확히 모았습니다.
- 첫 요청 때 만든 타이머로 묶어 쓰는 배처는 감사 로그의 약 97~98%에 엉뚱한 ID를 붙였고, `snapshot()`으로 고쳤습니다.
- JSON 한 줄 로그는 로그 주입을 막고 필드 단위 검색을 가능하게 하며, 이 예제에서는 한 줄에 0.2µs 안팎만 더 들었습니다.

예제 코드는 Node.js 표준 라이브러리만 씁니다. `lab.js`(서비스 세 개와 모드별 실험)와 `bench.js`(샘플 로그, 로그 주입, 한 줄 비용 측정) 두 파일이며, `node lab.js`와 `node bench.js`로 이 글의 실험을 모두 다시 돌릴 수 있습니다.

## 참고 자료

- W3C, [Trace Context](https://www.w3.org/TR/trace-context/), 2021-11-23
- Node.js, [Asynchronous context tracking](https://nodejs.org/api/async_context.html)
- AWS Builders' Library, [Instrumenting distributed systems for operational visibility](https://builder.aws.com/content/3EuxPBdIiiUhB5IK47p3O3fxhy7/instrumenting-distributed-systems-for-operational-visibility), 2019-12-05
- OpenTelemetry, [Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- OpenTelemetry, [Logs](https://opentelemetry.io/docs/concepts/signals/logs/)
