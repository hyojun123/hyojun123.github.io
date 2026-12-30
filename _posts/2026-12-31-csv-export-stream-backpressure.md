---
layout: post
title: 'CSV 내려받기 메모리 초과: Node.js 스트림과 배압으로 50만 행을 나눠 보내는 방법'
author : 효준
date: 2026-12-31 01:00
tags: [backend]
image: /files/covers/kage-idc.jpg
---

## 내려받기 버튼 하나가 서버를 죽일 때

관리자 화면의 'CSV 내려받기'는 대개 짧은 코드로 시작합니다. 조회하고, 문자열로 바꾸고, 응답으로 보냅니다. 데이터가 몇천 건일 때는 아무 문제가 없습니다. 그런데 주문이 수십만 건으로 늘고 월말에 여러 명이 같은 버튼을 누르면, 서버가 `heap out of memory`를 남기고 종료될 수 있습니다. 이때 같은 프로세스가 처리하던 다른 요청도 함께 끊깁니다.

해결책으로 흔히 "스트림을 쓰라"고 합니다. 맞는 말이지만 **나눠 보내기만 해서는 부족합니다.** 받는 쪽이 느릴 때 읽기를 멈추지 않으면 메모리는 여전히 쌓입니다. 이 글은 50만 행을 네 가지 방식으로 내려받아 메모리를 비교하고, 도중에 끊기거나 오류가 났을 때 생기는 일까지 확인합니다.

<!--more-->

글의 숫자는 노트북(Apple M4 Pro)에서 Node.js 26.15와 Docker로 띄운 PostgreSQL 17.11로 측정한 예제 결과이며, 실제 서비스 수치가 아닙니다. 데이터는 가짜 주문 50만 행이고, CSV로 만들면 51.8MB입니다. DB 접속에는 측정용으로 만든 최소 클라이언트를 썼으므로, 다른 드라이버를 쓰면 숫자가 달라질 수 있습니다.

## 1. 왜 51.8MB 파일에 수백 MB가 필요한가

가장 흔한 코드는 이런 모양입니다.

```js
export async function buffered(res) {
  const db = await connect();
  const rows = await db.query(`SELECT ${COLS} FROM orders ORDER BY id`);
  db.close();
  setHeaders(res);
  res.end(HEADER + toCsv(rows));
}
```

이 코드는 같은 데이터를 여러 형태로 동시에 들고 있습니다. DB에서 받은 행 객체 50만 개, 행마다 만든 CSV 문자열, 그것을 이어 붙인 전체 문자열이 겹칩니다. 그래서 필요한 메모리는 파일 크기보다 훨씬 큽니다.

메모리만 문제가 아닙니다. 50만 행을 CSV로 바꾸는 작업은 중간에 쉬지 않는 동기 코드입니다. 그동안 Node.js의 이벤트 루프가 멈춰 다른 요청도 기다립니다. 이 현상은 [이벤트 루프 지연을 다룬 글](/2026/12/27/event-loop-lag-worker-threads/)에서 자세히 정리했습니다.

### 배압: 받는 쪽 속도에 맞추기

DB는 빠르고 클라이언트의 네트워크는 느립니다. 이 속도 차이를 조절하는 장치가 **배압(backpressure)**입니다. 받는 쪽이 밀리면 보내는 쪽에 "잠깐 멈추라"고 알리는 것입니다.

Node.js에서는 `write()`의 반환값이 그 신호입니다. HTTP 문서에 따르면 `response.write()`는 데이터가 모두 커널 버퍼로 넘어가면 `true`를, 전부 또는 일부가 사용자 메모리에 쌓이면 `false`를 돌려줍니다. `false`를 받았다면 `'drain'` 이벤트가 올 때까지 쓰기를 멈춰야 합니다.

멈추지 않아도 당장 오류는 나지 않습니다. 스트림 문서는 이 경우 Node.js가 쓴 조각을 모두 버퍼에 쌓고, 최대 메모리에 이르면 무조건 종료된다고 설명합니다. 상대가 데이터를 읽지 않으면 소켓이 영영 비지 않을 수 있어, 원격에서 악용할 수 있는 취약점이 될 수 있다고도 경고합니다.

아래 그림은 배압을 무시할 때와 지킬 때 데이터가 어디에 머무는지 비교한 것입니다.

<img src="{{ site.baseurl }}/files/csv-export-stream-backpressure/backpressure-flow.svg" alt="배압을 무시하면 PostgreSQL에서 빠르게 읽은 CSV 조각이 Node.js 메모리에 쌓여 최대 268~272MB를 쓰고, pipeline을 쓰면 클라이언트가 비울 때까지 다음 조회를 미뤄 최대 133~137MB에 머무는 흐름 비교" style="max-width:100%;height:auto;">

## 2. 재현: 같은 50만 행을 네 가지로 내려받기

비교한 방식은 다음과 같습니다.

- **한 번에**: 전체를 조회해 문자열 하나로 만들어 보냅니다.
- **배압 무시**: 커서로 1,000행씩 읽되 `res.write()`의 반환값을 보지 않습니다.
- **커서 + pipeline**: 커서로 1,000행씩 읽고 `pipeline()`으로 연결합니다.
- **키셋 + pipeline**: `id` 기준으로 1,000행씩 따로 조회하고 `pipeline()`으로 연결합니다.

메모리는 프로세스가 쓴 최대 RSS(`process.resourceUsage().maxRSS`)입니다. 힙 바깥 메모리까지 포함하며, 아무 일도 하지 않은 서버가 이미 약 70MB를 씁니다. 매번 서버를 새로 띄워 세 번씩 쟀고, 네 방식이 만든 파일의 해시는 모두 같았습니다.

### 클라이언트가 빠를 때

| 방식 | 최대 메모리 | 첫 바이트까지 | 전체 시간 | 다른 요청의 최대 지연 |
|---|---|---|---|---|
| 한 번에 | 778~786MB | 547~603ms | 578~634ms | 249~286ms |
| 배압 무시 | 115MB | 1ms | 652~706ms | 2~3ms |
| 커서 + pipeline | 146~149MB | 1~2ms | 664~682ms | 1~2ms |
| 키셋 + pipeline | 148MB | 1ms | 646~649ms | 1~2ms |

한 번에 만드는 방식은 전체 시간이 조금 짧았지만, 51.8MB 파일을 보내느라 780MB 안팎을 썼습니다. 그사이 가벼운 `/ping` 요청이 최대 286ms 밀렸습니다.

눈여겨볼 점은 **배압을 무시한 방식의 메모리가 가장 적었다**는 것입니다. 같은 컴퓨터 안에서 빠르게 받으니 쌓일 틈이 없었습니다. 개발 환경에서만 시험하면 이 문제를 발견하기 어려운 이유입니다.

### 클라이언트가 느릴 때

이번에는 받는 속도를 초당 10MB로 제한했습니다.

| 방식 | 최대 메모리 | 전체 시간 | 다른 요청의 최대 지연 | 트랜잭션이 열린 시간 |
|---|---|---|---|---|
| 한 번에 | 687~781MB | 5.7~5.8초 | 232~276ms | 0.3초 |
| 배압 무시 | 268~272MB | 5.2초 | 6~11ms | 0.7초 |
| 커서 + pipeline | 133~137MB | 5.2초 | 5~6ms | 4.9~5.0초 |
| 키셋 + pipeline | 124~134MB | 5.2초 | 5~6ms | 0.1초 미만 |

순서가 바뀌었습니다. 배압을 무시한 방식은 115MB에서 270MB 안팎으로 늘었고, `pipeline()`을 쓴 두 방식은 늘지 않았습니다. 대신 커서 방식은 **트랜잭션이 내려받는 내내 열려 있습니다.** 이 문제는 5번에서 다룹니다.

### 여러 명이 동시에 누르면

이번에는 서버를 `--max-old-space-size=512`로 띄웠습니다. V8 힙에서 오래 사는 객체가 머무는 영역을 512MB로 제한하는 옵션입니다. 클라이언트마다 초당 20MB로 받게 하고 두 번씩 돌렸습니다.

| 방식 | 1개 | 3개 | 5개 |
|---|---|---|---|
| 한 번에 | 611~687MB | **프로세스 종료** | **프로세스 종료** |
| 배압 무시 | 258~266MB | 430~442MB | 287~302MB |
| 커서 + pipeline | 150MB | 160~165MB | 210MB |
| 키셋 + pipeline | 133~151MB | 159~160MB | 205~208MB |

한 번에 만드는 방식은 3개만 겹쳐도 두 번 모두 `heap out of memory`로 종료됐습니다. 성공한 내려받기는 하나도 없었습니다.

배압 무시가 3개보다 5개일 때 덜 쓴 것은 뜻밖이었습니다. 5개가 받는 속도를 합치면 초당 100MB인데, 이 예제 서버가 CSV를 만드는 속도는 초당 80MB 안팎입니다. 받는 쪽이 더 빨라 쌓이지 않았다고 보고, 속도를 초당 5MB로 낮춰 5개를 다시 돌렸습니다. 결과는 **배압 무시 767~768MB, 커서 + pipeline 169~175MB**였습니다.

정리하면 배압을 무시한 코드의 메모리는 서버가 아니라 **클라이언트의 속도가 정합니다.** 서버에서 통제할 수 없는 값입니다.

## 3. 해결: 커서로 읽고 pipeline으로 잇기

먼저 DB에서 나눠 읽는 부분입니다. PostgreSQL의 커서는 큰 결과에서 적은 수의 행을 차례로 가져오게 해 줍니다.

```js
async function* cursorRows() {
  const db = await connect();
  try {
    await db.query('BEGIN READ ONLY');
    await db.query(`DECLARE c NO SCROLL CURSOR FOR SELECT ${COLS} FROM orders ORDER BY id`);
    while (true) {
      const rows = await db.query('FETCH 1000 FROM c');
      if (rows.length === 0) break;
      yield rows;
    }
    await db.query('COMMIT');
  } finally {
    db.close();   // 중간에 멈춰도 연결을 닫아 트랜잭션을 끝낸다
  }
}
```

다음은 응답과 잇는 부분입니다.

```js
import { Readable } from 'node:stream';
import { pipeline } from 'node:stream/promises';

async function* csvChunks(batches) {
  yield HEADER;
  for await (const rows of batches) yield toCsv(rows);
}

export async function cursorStream(res) {
  setHeaders(res);
  const source = Readable.from(csvChunks(cursorRows()), { objectMode: false });
  await pipeline(source, res);
}
```

제너레이터는 다음 값을 달라고 할 때만 앞으로 나아갑니다. `pipeline()`은 응답 버퍼가 차면 읽기를 멈추고, 그러면 다음 `FETCH`도 실행되지 않습니다. 배압이 네트워크에서 DB까지 이어지는 셈입니다.

`Readable.from()`은 기본이 객체 모드라 버퍼를 조각 개수로 셉니다. 여기서는 1,000행을 묶은 약 100KB짜리 문자열을 보내므로, `objectMode: false`로 크기를 기준으로 삼게 했습니다. 다만 문서가 밝히듯 버퍼 기준값(`highWaterMark`)은 엄격한 상한이 아니라 "더 달라고 하기를 멈추는" 문턱입니다.

### pg를 쓰고 있다면

node-postgres에는 같은 일을 하는 `pg-cursor`가 있습니다. 아래는 공식 문서의 `read`와 `close`를 이용해 바꿔 본 모양이며, 이 글의 측정에는 쓰지 않았습니다.

```js
async function* cursorRows(pool) {
  const client = await pool.connect();
  const cursor = client.query(new Cursor('SELECT * FROM orders ORDER BY id'));
  try {
    while (true) {
      const rows = await cursor.read(1000);
      if (rows.length === 0) break;
      yield rows;
    }
  } finally {
    await cursor.close();
    client.release();
  }
}
```

행을 객체 스트림으로 바로 받고 싶다면 `pg-query-stream`도 있습니다. 이 패키지 역시 서버의 커서를 써서 적은 수의 행만 메모리에 둔다고 설명합니다.

## 4. 끊김과 오류까지 확인하기

### 사용자가 도중에 창을 닫으면

클라이언트가 1MB만 받고 연결을 끊게 한 뒤, 3초 동안 서버가 읽은 행을 셌습니다.

| 방식 | 끊긴 뒤까지 서버가 읽은 행 |
|---|---|
| 한 번에 | 500,000 |
| 배압 무시 | 500,000 |
| 커서 + pipeline | 11,000 |
| 키셋 + pipeline | 11,000 |

앞의 두 방식은 받을 사람이 없는데도 끝까지 읽었습니다. `pipeline()`은 끊김을 감지해 `ERR_STREAM_PREMATURE_CLOSE`로 끝났고, 제너레이터의 `finally`가 실행돼 DB 연결도 정리됐습니다. 답답해서 버튼을 여러 번 누르는 상황이라면 이 차이가 그대로 DB 부하가 됩니다.

### 절반쯤 보냈는데 조회가 실패하면

더 위험한 것은 **잘린 파일이 정상 파일처럼 보이는 경우**입니다. 25만 번째 행에서 일부러 오류를 내고 `curl`로 받아 봤습니다.

| 오류 처리 | HTTP 상태 | 받은 크기 | curl 종료 코드 |
|---|---|---|---|
| `catch` 뒤에 `res.end()` | 200 | 25.7MB | 0 (성공) |
| `pipeline()` | 200 | 25.7MB | 18 (일부만 받음) |

두 경우 모두 이미 헤더를 보낸 뒤라 상태 코드를 500으로 바꿀 수 없습니다. 하지만 `res.end()`를 부르면 응답이 정상적으로 끝났다는 표시까지 나갑니다. 받는 쪽은 절반이 빠진 파일을 온전한 파일로 여깁니다.

`pipeline()`은 오류가 나면 연결된 스트림을 모두 닫습니다. HTTP/1.1 표준(RFC 9112)은 청크 전송에서 끝을 알리는 크기 0짜리 청크가 오지 않으면 메시지가 불완전하다고 정합니다. 그래서 클라이언트가 실패를 알아챌 수 있습니다. 호출하는 쪽에서는 이렇게 처리합니다.

```js
try {
  await cursorStream(res);
} catch (e) {
  console.error('내려받기 중단:', e.code ?? e.message);
  if (!res.headersSent) { res.statusCode = 500; res.end(); }
}
```

정산처럼 건수가 중요한 파일이라면 화면에 전체 건수를 함께 보여 주어 받은 사람이 대조하게 하는 것도 좋습니다.

## 5. 커서와 키셋 가운데 고르기

커서 방식의 약점은 표에서 본 대로 트랜잭션입니다. `WITH HOLD` 없이 만든 커서는 트랜잭션 안에서만 쓸 수 있어, 사용자의 네트워크가 느리면 트랜잭션도 그만큼 오래 열립니다. PostgreSQL 문서는 잠금이 없더라도 열린 트랜잭션이 최근에 죽은 행의 정리를 막아 테이블이 불어날 수 있다고 설명합니다. 자세한 재현은 [오래 열린 트랜잭션과 VACUUM 글](/2026/12/28/long-transaction-blocks-vacuum/)에 있습니다.

키셋 방식은 마지막으로 읽은 `id` 다음부터 따로 조회합니다.

```js
const rows = await db.query(
  `SELECT ${COLS} FROM orders WHERE id > ${last} ORDER BY id LIMIT 1000`);
last = Number(rows.at(-1).id);
```

쿼리마다 트랜잭션이 끝나고, 이 예제에서는 커서와 속도 차이도 거의 없었습니다. 정렬 기준에 인덱스가 있고 값이 겹치지 않아야 하는데, 조건을 잡는 법은 [키셋 페이지네이션 글](/2026/12/01/offset-keyset-pagination/)을 참고하세요. 여기의 `last`는 DB에서 받은 값을 숫자로 바꾼 것이지만, 실제 코드에서는 바인딩 변수를 쓰는 편이 안전합니다.

대신 키셋은 **한 시점의 데이터가 아닙니다.** 내려받는 도중에 뒤쪽 1,000행의 상태를 바꿔 봤습니다.

| 방식 | 파일에 담긴 변경된 행 |
|---|---|
| 커서 + pipeline | 0 |
| 키셋 + pipeline | 1,000 |

커서는 시작할 때의 데이터를 끝까지 보여 주고, 키셋은 읽는 순간의 최신 값을 담습니다. 목록 확인용이라면 키셋이, 합계가 맞아야 하는 정산용이라면 커서가 어울립니다.

## 6. CSV 형식에서 놓치기 쉬운 것

### 쉼표와 큰따옴표

`join(',')`만 쓰면 메모에 쉼표가 하나만 있어도 열이 밀립니다. RFC 4180은 쉼표·큰따옴표·줄바꿈이 든 값을 큰따옴표로 감싸고, 안쪽 큰따옴표는 두 번 쓰라고 정리합니다.

```js
const cell = (v) => {
  const s = v === null ? '' : String(v);
  return /[",\r\n\t]/.test(s) ? `"${s.replaceAll('"', '""')}"` : s;
};
```

예제 데이터의 10%에 쉼표와 큰따옴표가 든 메모를 넣었습니다. Python의 `csv` 모듈로 다시 읽어 50만 행이 모두 6열인 것을 확인했습니다.

### 엑셀에서 깨지는 한글

Microsoft 지원 문서는 UTF-8 CSV가 BOM과 함께 저장돼 있으면 엑셀에서 평소처럼 열 수 있다고 안내합니다. 그래서 예제의 헤더 앞에 `\uFEFF`를 붙였습니다. 다만 다른 프로그램이 읽는 파일이라면 첫 열 이름에 BOM이 섞일 수 있으니, 용도에 맞게 정하세요.

### 수식으로 실행되는 값

사용자가 입력한 값이 `=`로 시작하면 엑셀 같은 프로그램이 수식으로 해석할 수 있습니다. OWASP는 이를 CSV 인젝션이라 부르며 `=`, `+`, `-`, `@`, 탭, 줄바꿈 문자와 전각 기호로 시작하는 값을 주의하라고 합니다. 엑셀에서는 따옴표로 감싼 값 앞에 탭을 넣는 방법을 소개합니다.

```js
const safeText = (v) => (/^[=+\-@\t\r\n＝＋－＠]/.test(v) ? '\t' + v : v);
```

이 함수는 **사용자가 입력한 글자 열에만** 적용하세요. 금액 열에 쓰면 음수 앞에도 탭이 붙습니다. OWASP도 탭이 데이터에 남아 다른 프로그램이 읽을 때 영향을 줄 수 있다고 밝힙니다.

## 7. 주의할 점과 한계

- **DB 연결을 오래 잡습니다.** 예제는 두 방식 모두 내려받는 동안 연결 하나를 씁니다. 풀이 10개인데 10명이 느린 네트워크로 받으면 일반 요청이 기다립니다. 내려받기용 풀을 따로 두거나 동시 개수를 제한하세요. 이유는 [커넥션 풀 고갈 글](/2026/11/29/connection-pool-exhaustion/)에서 다뤘습니다.
- **앞단 프록시가 대신 받아 둘 수 있습니다.** nginx는 기본 설정에서 응답을 가능한 한 빨리 받아 버퍼에 두고, 메모리에 다 들어가지 않으면 일부를 임시 파일로 저장할 수 있습니다. 이때 Node.js가 느끼는 속도는 사용자가 아니라 프록시의 속도입니다.
- **시간대를 확인하세요.** 예제의 주문 시각은 DB 세션의 시간대인 UTC로 나왔습니다. 한국 시간이 필요하면 조회할 때 명시적으로 바꿔야 합니다.
- **브라우저 동작은 시험하지 않았습니다.** 끊긴 응답의 결과는 `curl`로만 확인했습니다. 브라우저가 실패를 어떻게 보여 주는지는 직접 확인하세요.
- **로컬 연결로 측정했습니다.** 실제 네트워크에서는 왕복 시간이 더해져, 1,000행마다 한 번씩 조회하는 비용이 커질 수 있습니다.

## 8. 어떤 방법을 고를까

| 상황 | 추천 |
|---|---|
| 항상 몇천 건 이하이고 상한이 있음 | 한 번에 만들기 (`LIMIT`으로 상한 고정) |
| 건수가 많고 최신 값이면 충분함 | 키셋 + pipeline |
| 건수가 많고 한 시점의 데이터여야 함 | 커서 + pipeline, 동시 개수 제한 |
| 만드는 데 몇 분씩 걸림 | 백그라운드 작업으로 파일을 만들고 링크 전달 |

이미 운영 중인 내려받기 기능이 있다면 두 가지를 먼저 찾아보세요. 하나는 상한 없이 전체를 조회하는 코드이고, 다른 하나는 반복문 안에서 반환값을 확인하지 않는 `res.write()`입니다. 고친 뒤에는 **받는 속도를 일부러 늦춰** 메모리를 재야 합니다. `curl --limit-rate 5M`이면 간단히 흉내 낼 수 있습니다.

## 마무리

- 전체를 한 번에 만들면 파일 크기보다 훨씬 많은 메모리를 씁니다. 예제에서는 51.8MB 파일에 최대 786MB가 필요했습니다.
- 나눠 보내더라도 **배압을 무시하면** 느린 클라이언트 때문에 메모리가 쌓입니다.
- `pipeline()`은 배압, 연결 끊김, 오류 처리를 함께 맡아 줍니다.
- 오류 뒤에 `res.end()`를 부르면 **잘린 파일이 성공으로** 보입니다.
- 한 시점의 데이터가 필요하면 커서를, 트랜잭션을 짧게 두고 싶으면 키셋을 고릅니다.

## 참고 자료

- Node.js, [Backpressuring in Streams](https://nodejs.org/en/learn/modules/backpressuring-in-streams)
- Node.js, [Stream 문서](https://nodejs.org/api/stream.html)
- Node.js, [HTTP 문서: response.write()](https://nodejs.org/api/http.html)
- Node.js, [Understanding and Tuning Memory](https://nodejs.org/en/learn/diagnostics/memory/understanding-and-tuning-memory)
- PostgreSQL, [DECLARE (17)](https://www.postgresql.org/docs/17/sql-declare.html)
- PostgreSQL, [Client Connection Defaults (17)](https://www.postgresql.org/docs/17/runtime-config-client.html)
- node-postgres, [pg.Cursor](https://node-postgres.com/apis/cursor)
- node-postgres, [pg-query-stream](https://github.com/brianc/node-postgres/tree/master/packages/pg-query-stream)
- IETF, [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html), 2022-06
- IETF, [RFC 4180: Common Format and MIME Type for CSV Files](https://www.rfc-editor.org/rfc/rfc4180.txt), 2005-10
- OWASP, [CSV Injection](https://owasp.org/www-community/attacks/CSV_Injection)
- Microsoft, [Opening CSV UTF-8 files correctly in Excel](https://support.microsoft.com/en-us/office/opening-csv-utf-8-files-correctly-in-excel-8a935af5-3416-4edd-ba7e-3dfd2bc4a032)
- nginx, [ngx_http_proxy_module: proxy_buffering](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- curl, [curl 매뉴얼](https://curl.se/docs/manpage.html)
