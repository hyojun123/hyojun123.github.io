---
layout: post
title: 'Node.js 메모리 누수 찾기: 힙 스냅샷 두 개를 비교해 놓아주지 않는 객체 잡아내기'
author : 효준
date: 2027-01-01 01:00
tags: [backend]
image: /files/covers/links.jpg
---

## 재시작하면 괜찮아지는 서버

배포 직후에는 멀쩡한데 며칠 지나면 메모리가 한도에 닿아 죽고, 재시작하면 다시 멀쩡해지는 서버가 있습니다. 코드를 아무리 읽어도 의심스러운 곳은 보이지 않고, 결국 메모리 한도를 올리거나 주기적으로 재시작하는 것으로 넘어가기 쉽습니다.

이럴 때 코드보다 먼저 볼 것은 **메모리에 실제로 무엇이 쌓였는가**입니다. Node.js는 힙에 있는 객체를 통째로 파일에 적는 힙 스냅샷을 기본으로 제공합니다. 시간 차를 두고 두 개를 찍어 비교하면, 그사이에 생기고 사라지지 않은 객체가 이름과 개수로 드러납니다.

이 글은 누수가 두 개 숨어 있는 작은 서버를 만들어, 누수인지 확인하고 → 스냅샷을 비교하고 → 누가 붙잡고 있는지 따라가 고치는 과정을 끝까지 밟습니다. 운영 서버에서 스냅샷을 찍을 때 얼마나 멈추는지도 쟀습니다.

<!--more-->

글의 숫자는 노트북(Apple M4 Pro, 메모리 48GB)에서 Node.js v26.15.0으로 직접 돌린 **예제 결과이며 실제 서비스 수치가 아닙니다.** 외부 패키지나 DB 없이 Node.js 내장 모듈만 썼습니다. 메모리 증가 실험은 v24.3.0에서도 한 번 돌려 같은 흐름을 확인했습니다.

## 1. 가비지 컬렉터가 있는데 왜 샐까

V8의 가비지 컬렉터는 "더는 필요 없는 객체"를 알아낼 수 없습니다. 대신 루트에서 출발해 참조를 따라가며 **닿을 수 있는 객체는 남기고, 닿을 수 없는 객체만** 치웁니다. MDN도 이 방식을 "필요 없음"을 "도달할 수 없음"으로 바꿔 정의한 것이라고 설명합니다.

그래서 자바스크립트의 메모리 누수는 대부분 **일이 끝난 객체를, 오래 사는 객체가 아직 참조하고 있는 상태**입니다. 서버에서 오래 사는 객체는 모듈 최상단의 `Map`과 배열, 프로세스 내내 쓰는 `EventEmitter`, 지우지 않은 타이머 같은 것들입니다. 요청마다 만들어지는 객체가 여기에 하나씩 매달리면 요청 수만큼 메모리가 늘어납니다.

누수를 찾는 일은 결국 두 질문에 답하는 일입니다. **무엇이 쌓이는가**, 그리고 **누가 그것을 붙잡고 있는가**입니다.

## 2. 재현: 누수가 두 개 있는 서버

주문을 조회하는 서버입니다. 요청마다 `RequestContext`를 만들고, 처리 중인 요청을 `inFlight`에 적어 둡니다. 설정이 바뀌면 진행 중인 요청에도 반영하려고 `settings`의 `change` 이벤트를 듣습니다.

```js
const settings = new EventEmitter();   // 프로세스 내내 살아 있는 객체
const inFlight = new Map();            // 처리 중인 요청 목록
const productCache = new Map();        // 최대 5,000개까지만 차는 정상 캐시

function handleLeaky(id, res) {
  const ctx = new RequestContext(id);
  inFlight.set(id, ctx);
  settings.on('change', () => ctx.refresh());
  const product = getProduct(id % 5000);
  if (id % 10 === 0) {                 // 10건 중 1건은 없는 주문
    res.statusCode = 404;
    return res.end();
  }
  res.end(JSON.stringify(product));
  inFlight.delete(id);
}
```

문제는 두 군데입니다. 리스너를 붙이기만 하고 떼지 않습니다. 그리고 404로 일찍 빠져나갈 때는 `inFlight.delete`에 닿지 않습니다. 스무 줄도 안 되는 코드라 눈에 띄지만, 등록과 해제가 다른 파일에 있다면 리뷰에서 놓치기 쉽습니다.

## 3. 먼저 정말 누수인지 확인하기

메모리 그래프가 오른다고 모두 누수는 아닙니다. 가비지 컬렉션은 필요할 때 한꺼번에 돌기 때문에 `heapUsed`는 원래 오르내립니다. 봐야 할 것은 **컬렉션이 끝난 직후의 값이 계속 높아지는지**입니다.

예열로 1만 건을 보낸 뒤 1만 건씩 다섯 번 더 보내면서, 매번 `--expose-gc`로 켠 `gc()`를 부르고 `process.memoryUsage().heapUsed`를 쟀습니다. 아래는 세 번 반복한 결과입니다. 회차별 차이는 0.2MB 이내였습니다.

| 누적 요청 | 누수 두 개 | 리스너만 고침 | 둘 다 고침 |
|---|---|---|---|
| 1만 | 14.5MB | 9.1MB | 8.5MB |
| 2만 | 20.4~20.5MB | 9.6MB | 8.5~8.6MB |
| 4만 | 32.4MB | 10.7MB | 8.6MB |
| 6만 | 44.3MB | 11.8MB | 8.5MB |

누수 두 개가 있는 서버는 1만 건마다 약 6MB씩, 요청 수에 정비례해 늘었습니다. 둘 다 고친 서버는 6만 건을 받아도 그대로입니다. 가운데의 "리스너만 고침"은 1만 건에 0.4~0.7MB씩만 늘어, 짧게 보면 다 고쳤다고 착각하기 좋습니다.

<img src="{{ site.baseurl }}/files/nodejs-memory-leak-heap-snapshot/heap-growth.svg" alt="누적 요청 1만에서 6만까지 가비지 컬렉션 직후 heapUsed를 그린 꺾은선 그래프. 누수 두 개인 서버는 14.5MB에서 44.3MB로 곧게 오르고, 리스너만 고친 서버는 9.1MB에서 11.8MB로 천천히 오르며, 둘 다 고친 서버는 8.5MB 근처에 머문다" style="max-width:100%;height:auto;">

반면 컬렉션 전에 잰 값은 둘 다 고친 서버에서도 10.2~13.4MB 사이를 오르내렸습니다. 이 숫자 한두 개만 비교하면 누수가 없는데도 있다고 판단할 수 있습니다.

### heapUsed가 그대로인데 RSS만 오른다면

힙 스냅샷이 답을 주지 못하는 경우도 있습니다. `Buffer`의 내용은 V8 힙 바깥에 저장됩니다. 64KB짜리 `Buffer` 2,000개(총 125MB)를 배열에 담아 두고 재 보았습니다.

| 항목 | 담기 전 | 담은 후 |
|---|---|---|
| `heapUsed` | 3.7MB | 3.8MB |
| `external` | 1.7MB | 126.7MB |
| `rss` | 약 52MB | 182~184MB |

`heapUsed`만 보고 있었다면 아무 일도 없는 것처럼 보입니다. 그래서 모니터링에는 `heapUsed`, `external`, `rss`를 함께 남기는 편이 좋습니다. 어느 값이 오르는지에 따라 다음에 볼 곳이 달라집니다.

| 오르는 값 | 먼저 의심할 것 |
|---|---|
| `heapUsed` | 객체·배열·클로저가 쌓임 → 이 글의 방법 |
| `external` | `Buffer`를 쌓아 두고 있음 → 누가 `Buffer`를 붙잡는지 확인 |
| `rss`만 | 네이티브 모듈이나 메모리 할당자 쪽 → 힙 스냅샷만으로는 알기 어려움 |

큰 조회 결과를 한 번에 메모리에 올려서 생기는 급증은 누수와 다른 문제입니다. 그 경우는 [CSV 내려받기를 스트림으로 바꾸는 글](/2026/12/31/csv-export-stream-backpressure/)에서 다뤘습니다.

## 4. 힙 스냅샷 두 개를 찍는 순서

Node.js 공식 가이드가 안내하는 순서는 다음과 같습니다. 핵심은 **두 스냅샷의 차이에 누수가 아닌 것이 섞이지 않게** 하는 것입니다.

1. 서버를 띄우고 초기화가 끝나기를 기다립니다.
2. 의심되는 기능을 먼저 써서, 처음 한 번만 생기는 할당을 끝냅니다(예열).
3. 첫 번째 스냅샷을 찍습니다.
4. 같은 기능을 계속 씁니다. 그사이 다른 일은 되도록 하지 않습니다.
5. 두 번째 스냅샷을 찍어 비교합니다.

예열을 건너뛰면 어떻게 되는지도 확인했습니다. **누수를 모두 고친 서버**에서 예열 전과 2만 건 처리 후를 비교했더니 `Product`가 5,000개 늘었다고 나왔습니다. 상한이 있는 정상 캐시가 채워진 것뿐인데 누수처럼 보입니다. 예열 뒤에 찍은 두 스냅샷에서는 `Product`가 하나도 늘지 않았습니다.

### 찍는 방법

코드를 고치지 않고 신호로 찍을 수 있습니다. 실행할 때 옵션을 주고, 원하는 순간에 신호를 보내면 작업 디렉터리에 `Heap.날짜.시각.PID.….heapsnapshot` 파일이 생깁니다.

```bash
node --heapsnapshot-signal=SIGUSR2 server.mjs
kill -USR2 <PID>
```

코드에서 직접 부를 수도 있습니다. 예제의 측정도 이 함수로 했습니다.

```js
import { writeHeapSnapshot } from 'node:v8';
const file = writeHeapSnapshot();      // 저장한 파일 이름을 돌려준다
```

이 함수를 HTTP 주소로 열어 둔다면 외부에서 절대 접근할 수 없어야 합니다. 공식 가이드도 다른 사람이 그 주소를 부를 수 없게 하라고 경고합니다. 뒤에서 보듯 호출 한 번이 서버를 멈추기 때문입니다.

## 5. 비교: 1만 건 사이에 무엇이 늘었나

크롬 개발자 도구의 **Memory** 탭에서 오래된 파일을 먼저, 새 파일을 나중에 불러옵니다. 새 스냅샷을 고르고 위쪽 보기를 **Summary**에서 **Comparison**으로 바꾸면 이름별 증감이 나옵니다. 여기서 크게 늘어난 항목을 찾습니다.

터미널에서 빠르게 보고 싶다면 파일을 직접 읽어도 됩니다. 스냅샷은 JSON이고 객체마다 번호가 있어서, 두 번째 파일에만 있는 번호를 이름별로 세면 됩니다.

```js
// node count.mjs 이전.heapsnapshot 이후.heapsnapshot
import { readFileSync } from 'node:fs';

function load(file) {
  const { snapshot: { meta }, nodes, strings } = JSON.parse(readFileSync(file, 'utf8'));
  const f = (name) => meta.node_fields.indexOf(name);
  const objects = new Map();                          // 객체 번호 → 이름
  for (let n = 0; n < nodes.length; n += meta.node_fields.length) {
    const type = meta.node_types[f('type')][nodes[n + f('type')]];
    const name = strings[nodes[n + f('name')]];
    if (type === 'object') objects.set(nodes[n + f('id')], name);
    if (type === 'closure') objects.set(nodes[n + f('id')], `(closure) ${name || '이름 없음'}`);
  }
  return objects;
}

const [before, after] = process.argv.slice(2).map(load);
const delta = {};
for (const [id, name] of after) if (!before.has(id)) delta[name] = (delta[name] ?? 0) + 1;
for (const [id, name] of before) if (!after.has(id)) delta[name] = (delta[name] ?? 0) - 1;
console.table(Object.entries(delta).sort((a, b) => b[1] - a[1]).slice(0, 5));
```

다만 공식 문서는 이 JSON의 구조가 문서화되지 않았고 V8 버전에 따라 바뀔 수 있다고 밝힙니다. 간단한 확인용으로만 쓰고, 깊이 볼 때는 개발자 도구를 쓰는 편이 안전합니다.

예열 뒤 스냅샷을 찍고, 1만 건을 더 보낸 뒤 다시 찍어 비교한 결과입니다.

| 이름 | 누수 두 개 | 리스너만 고침 | 둘 다 고침 |
|---|---|---|---|
| `RequestContext` | +10,000 | +1,000 | 0 |
| `(closure)` 이름 없음 | +10,000 | 0 | 0 |
| `system / Context` | +10,000 | 0 | 0 |
| `Array` | +10,000 | +1,000 | 0 |

요청 1만 건에 정확히 1만 개가 늘었습니다. **증가량이 요청 수와 맞아떨어지면** 요청마다 하나씩 새고 있다는 강한 신호입니다. 1,000개처럼 일부만 맞아떨어지면 특정 조건, 여기서는 10건 중 1건인 404에서만 새는 것입니다. 보낸 요청 수를 1만처럼 딱 떨어지는 수로 정해 두면 이 대응을 알아보기 쉽습니다.

`(closure)`는 함수이고, `system / Context`는 함수가 바깥 변수를 기억하려고 만드는 내부 객체입니다. 이 둘이 `RequestContext`와 같은 수로 늘었다면 요청마다 만든 함수가 `ctx`를 붙잡고 있을 가능성이 큽니다.

## 6. 누가 붙잡고 있나: 참조 경로 따라가기

무엇이 쌓이는지 알았으니 이제 누가 붙잡는지 볼 차례입니다. 개발자 도구에서 늘어난 객체 하나를 고르면 아래쪽 **Retainers** 영역에 그 객체를 가리키는 객체들이 나옵니다. 여기서 오래 사는 객체, 즉 우리 코드의 전역 변수가 나올 때까지 따라 올라갑니다.

예제 스냅샷에서 루트부터의 경로를 뽑으면 이렇게 나옵니다. 앞부분의 내부 항목은 생략했습니다.

```text
settings (EventEmitter) → _events → change (Array) → [10000] → (closure) 이름 없음
inFlight (Map) → table → RequestContext
```

첫 줄은 `settings`의 `change` 리스너 배열이 1만 번째가 넘는 함수까지 들고 있다는 뜻입니다. 둘째 줄은 `inFlight`에 끝난 요청이 남아 있다는 뜻입니다. 변수 이름이 그대로 나오므로 코드에서 고칠 곳을 바로 찾을 수 있습니다.

<img src="{{ site.baseurl }}/files/nodejs-memory-leak-heap-snapshot/retainer-path.svg" alt="루트에서 RequestContext까지 이어지는 두 참조 경로. 위쪽은 settings EventEmitter, change 배열, ctx를 기억하는 closure를 거치고, 아래쪽은 inFlight Map에서 바로 이어진다" style="max-width:100%;height:auto;">

그림처럼 **한 객체를 붙잡는 경로는 여러 개일 수 있습니다.** 404로 끝난 요청의 `RequestContext`는 리스너와 `inFlight` 양쪽에 매달려 있습니다. 이런 객체는 한쪽만 끊어서는 사라지지 않습니다. 하나를 고친 뒤 반드시 같은 순서로 다시 재야 하는 이유입니다.

### Shallow Size와 Retained Size

개발자 도구에는 크기가 두 가지로 나옵니다. **Shallow Size**는 객체 자신이 차지하는 크기이고, **Retained Size**는 그 객체가 사라질 때 함께 풀려나는 크기입니다.

예제에서 늘어난 `RequestContext` 1만 개의 자체 크기는 469KB였지만, 배열 내용물인 `(array)`는 4,222KB가 늘었습니다. 크기순으로만 보면 `(array)`가 맨 위라 막막합니다. 이럴 때는 **내가 이름 붙인 클래스**를 먼저 찾고, 그 객체의 Retained Size를 보는 편이 빠릅니다.

## 7. 고치기: 등록한 곳에서 해제까지 보장하기

두 누수 모두 원인은 같습니다. 등록과 해제가 짝을 이루지 않았습니다. 그래서 어떤 길로 빠져나가든 해제가 실행되도록 `finally`에 모읍니다.

```js
function handleFixed(id, res) {
  const ctx = new RequestContext(id);
  const onChange = () => ctx.refresh();
  inFlight.set(id, ctx);
  settings.on('change', onChange);
  try {
    const product = getProduct(id % 5000);
    if (id % 10 === 0) {
      res.statusCode = 404;
      return res.end();
    }
    res.end(JSON.stringify(product));
  } finally {
    inFlight.delete(id);
    settings.off('change', onChange);
  }
}
```

`off`에는 `on`에 넘긴 **같은 함수**를 넘겨야 합니다. 그래서 익명 함수를 변수에 담았습니다. 처리 함수가 비동기라면 `try` 안에서 작업을 `await`해야 합니다. 기다리지 않으면 일이 끝나기 전에 `finally`가 먼저 실행됩니다.

더 단순한 방법도 있습니다. 요청마다 리스너를 붙이지 않고, 서버를 시작할 때 **한 번만** 붙여 `inFlight`를 돌며 `refresh()`를 부르면 해제할 리스너 자체가 없어집니다. 짝을 맞춰야 할 곳이 적을수록 샐 곳도 줄어듭니다.

자주 만나는 다른 모양도 같은 원칙으로 고칩니다.

| 붙잡는 곳 | 고치는 방향 |
|---|---|
| 상한 없는 `Map` 캐시 | 최대 개수와 만료 시간을 둔다 |
| 해제하지 않은 `setInterval` | 끝나는 시점에 `clearInterval`을 부른다 |
| 객체에 덧붙이는 부가 정보 | 객체를 키로 쓰는 `WeakMap`에 둔다 |
| 끝나지 않는 외부 호출 | 제한 시간을 둬서 반드시 끝나게 한다 |

`WeakMap`은 키로 쓴 객체를 다른 곳에서 더는 참조하지 않으면 그 항목이 수거될 수 있게 해 줍니다. 다만 키가 객체여야 도움이 됩니다. 요청 번호 같은 숫자나 일반 문자열은 키로 쓸 수 없습니다.

## 8. 운영 서버에서 찍을 때 치르는 비용

스냅샷은 공짜가 아닙니다. 공식 문서는 생성 작업이 **이벤트 루프를 막고**, 그 시점 힙의 약 두 배에 이르는 메모리가 필요해 프로세스가 강제 종료될 위험이 있다고 경고합니다. 힙 크기를 바꿔 가며 세 번 이상씩 직접 재 보았습니다. 스냅샷을 찍는 동안 다른 프로세스에서 가벼운 요청을 계속 보냈습니다.

| 찍기 전 힙 | 멈춘 시간 | 파일 크기 | RSS 변화 |
|---|---|---|---|
| 48MB | 0.33~0.36초 | 23~24MB | 137MB → 최대 332~333MB |
| 192MB | 1.3~1.6초 | 79MB | 311MB → 최대 1,013~1,088MB |
| 776MB | 6.5~6.6초 | 312MB | 904~905MB → 최대 2,448~3,187MB |

가벼운 요청의 최악 응답 시간은 스냅샷에 걸린 시간과 거의 같았습니다. 그동안 서버는 **아무 요청도 처리하지 못한 것**입니다. 이 예제에서는 메모리도 문서의 "두 배"보다 많이 들어, 힙이 776MB일 때 RSS가 1.5GB 넘게 늘었습니다. 작은 객체가 아주 많은 힙이라 더 불리했을 수 있으며, 객체 구성에 따라 달라집니다.

그래서 운영에서는 다음을 지키는 편이 좋습니다.

- **힙이 작을 때 찍습니다.** 누수는 한도에 닿기 전에도 보입니다. 앞의 예제는 힙이 20MB일 때 이미 답이 나왔습니다.
- **트래픽에서 뺀 서버 한 대에서 찍습니다.** 멈춘 동안 헬스 체크에 실패할 수 있으니 로드 밸런서에서 먼저 제외합니다. 빼는 순서는 [무중단 배포 글](/2026/12/18/zero-downtime-deploy-health-check-graceful-shutdown/)과 같습니다.
- **컨테이너 메모리 여유를 확인합니다.** 한도가 빠듯하면 찍는 도중에 강제 종료됩니다.
- **파일을 비밀 정보처럼 다룹니다.** 스냅샷에는 메모리에 있던 문자열이 들어갑니다. 요청 헤더를 붙잡아 둔 작은 서버로 확인해 보니, `Authorization` 헤더에 넣은 예시 토큰이 파일 안에서 그대로 검색됐습니다. 메신저에 올리거나 저장소에 커밋하면 안 됩니다.

이벤트 루프가 막히면 왜 모든 요청이 함께 느려지는지는 [이벤트 루프 지연 글](/2026/12/27/event-loop-lag-worker-threads/)에 정리했습니다.

### 죽기 직전에 자동으로 남기기

언제 터질지 모르는 누수라면 힙 한도에 가까워졌을 때 자동으로 찍게 할 수 있습니다.

```bash
node --max-old-space-size=60 --heapsnapshot-near-heap-limit=2 \
     --diagnostic-dir=/var/snapshots server.mjs
```

누수가 있는 예제 서버를 한도 60MB로 띄우고 계속 요청을 보냈습니다. 프로세스는 `JavaScript heap out of memory`로 죽었고, 그 전에 54MB와 144MB짜리 스냅샷 두 개를 남겼습니다. 둘을 비교하니 `RequestContext`와 이름 없는 함수가 똑같이 161,029개씩 늘어 있었습니다. 따로 재현하지 않아도 범인이 나온 셈입니다.

주의할 점도 보였습니다. 한도를 60MB로 줬는데 종료 직전 힙은 약 250MB였습니다. 문서에 따르면 Node.js는 스냅샷을 만들 때 드는 메모리를 감당하려고 힙 한도를 조정합니다. 그래서 컨테이너 한도를 `--max-old-space-size`에 딱 맞춰 두면, 스냅샷을 다 쓰기 전에 운영체제가 프로세스를 끝낼 수 있습니다.

## 9. 놓치기 쉬운 신호와 한계

**리스너 경고를 끄지 않습니다.** 예제 서버는 11번째 리스너가 붙는 순간 `MaxListenersExceededWarning: Possible EventEmitter memory leak detected`를 출력했습니다. 1만 건을 보낼 필요도 없이 11건 만에 알려 준 것입니다. `setMaxListeners(0)`으로 경고를 끄면 이 단서가 사라집니다. 정말 많은 리스너가 필요할 때만, 예상하는 개수에 맞춰 올립니다. 반대로 `inFlight` 누수에는 아무 경고가 없었습니다.

**함수와 클래스에 이름을 붙입니다.** 스냅샷에는 생성자 이름과 함수 이름이 나옵니다. 요청 데이터를 `{ ... }`로만 만들면 수많은 `Object`에 섞이지만, `class RequestContext`로 만들면 한눈에 보입니다. 이벤트 리스너도 이름이 있으면 `(closure)` 목록에서 구별됩니다.

**워커 스레드는 따로 찍습니다.** 스냅샷은 V8 인스턴스 하나만 담습니다. 메인 스레드에서 찍은 파일에는 워커의 객체가 들어 있지 않습니다.

**천천히 새는 누수는 요청을 늘려 봅니다.** 이 예제는 요청마다 새지만, 실제 누수는 특정 오류나 연결 끊김에서만 생기기도 합니다. 정상 요청만 보내서 늘지 않는다면 404, 시간 초과, 중간에 끊긴 요청을 섞어 다시 재 봅니다.

## 10. 상황별로 무엇부터 할까

| 상황 | 먼저 할 일 |
|---|---|
| 메모리가 오르는데 누수인지 모름 | GC 직후 `heapUsed` 추세를 본다 |
| `heapUsed`는 그대로, `rss`만 오름 | `external`을 확인하고 `Buffer`를 의심한다 |
| 로컬에서 재현됨 | 예열 → 스냅샷 → 같은 요청 → 스냅샷 → 비교 |
| 운영에서만 생김 | 트래픽에서 뺀 한 대에서 `--heapsnapshot-signal`로 찍는다 |
| 언제 터질지 모름 | `--heapsnapshot-near-heap-limit`를 켜고 메모리 여유를 둔다 |
| 급해서 우선 버텨야 함 | 주기적 재시작으로 시간을 벌되, 재시작 전에 스냅샷을 남긴다 |

메모리 한도를 올리는 것은 해결이 아니라 다음 장애까지의 시간을 늘리는 일입니다. 게다가 힙이 커질수록 스냅샷을 찍는 비용도 함께 커집니다. 한도를 올리더라도 그 전에 한 쌍은 찍어 두는 편이 낫습니다.

## 마무리

- 누수는 끝난 일의 객체를 **오래 사는 객체가 계속 참조**해서 생깁니다.
- 그래프의 높이가 아니라 **가비지 컬렉션 직후 값의 추세**로 판단합니다.
- **예열한 뒤** 첫 스냅샷을 찍어야 정상 캐시를 누수로 오해하지 않습니다.
- 늘어난 개수를 **보낸 요청 수와 맞춰 보면** 어떤 경로에서 새는지 좁혀집니다.
- 한 객체를 붙잡는 곳이 여러 개일 수 있으니 **고친 뒤 같은 순서로 다시** 잽니다.
- 스냅샷은 서버를 멈추고 메모리를 크게 씁니다. **트래픽에서 뺀 서버**에서, 힙이 작을 때 찍습니다.

## 참고 자료

- Node.js, [Using Heap Snapshot](https://nodejs.org/learn/diagnostics/memory/using-heap-snapshot)
- Node.js, [V8 모듈 문서(v26): writeHeapSnapshot](https://nodejs.org/docs/latest-v26.x/api/v8.html)
- Node.js, [명령줄 옵션 문서(v26)](https://nodejs.org/docs/latest-v26.x/api/cli.html)
- Node.js, [Process 문서(v26): process.memoryUsage](https://nodejs.org/docs/latest-v26.x/api/process.html)
- Node.js, [Events 문서(v26): setMaxListeners](https://nodejs.org/docs/latest-v26.x/api/events.html)
- Chrome for Developers, [Record heap snapshots](https://developer.chrome.com/docs/devtools/memory-problems/heap-snapshots), 2026-11-16 갱신
- Chrome for Developers, [Memory terminology](https://developer.chrome.com/docs/devtools/memory-problems/get-started)
- MDN, [Memory management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Memory_management)
