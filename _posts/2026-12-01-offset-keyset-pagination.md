---
layout: post
title: 'OFFSET 페이지네이션이 뒤로 갈수록 느린 이유와 키셋(커서) 페이지네이션으로 바꾸는 법'
author : 효준
date: 2026-12-01 01:00
tags: [backend]
image: /files/covers/date.jpg
---

## 1페이지는 빠른데 5만 페이지는 느리다

주문 목록, 게시판, 관리자 화면처럼 목록을 보여 주는 API는 대개 `LIMIT 20 OFFSET 40` 같은 쿼리로 시작합니다. 페이지 번호를 받아 `(페이지 - 1) × 20`을 OFFSET에 넣으면 끝이니 구현이 쉽습니다. 처음 몇 페이지는 아무 문제 없이 빠릅니다.

문제는 데이터가 쌓이고 누군가 뒤쪽 페이지를 열 때 드러납니다. 같은 20건을 읽는데 페이지가 뒤로 갈수록 응답이 느려집니다. 전체 데이터를 내보내는 배치가 OFFSET으로 페이지를 넘기면, 뒤로 갈수록 한 페이지가 점점 비싸져 전체 시간이 크게 늘어납니다. 사용자가 목록을 넘기는 사이 새 글이 들어오면 같은 항목이 두 페이지에 걸쳐 보이는 일도 생깁니다.

이 글은 OFFSET이 왜 뒤로 갈수록 느린지 PostgreSQL 17로 재현하고, 키셋(keyset) 페이지네이션으로 바꿨을 때 속도와 일관성이 어떻게 달라지는지 측정합니다. 커서를 잘못 잡으면 행을 놓치는 함정과 인덱스 설계도 함께 다룹니다.

<!--more-->

실험은 노트북의 Docker에서 `public.ecr.aws/supabase/postgres:17.11.0.018` 이미지(PostgreSQL 17.11)를 띄워 진행했습니다. 설정은 기본값(`shared_buffers` 128MB, `work_mem` 4MB)이고, 주문 100만 건(테이블과 인덱스 합계 202MB)을 가짜 데이터로 만들었습니다. 시간은 `EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)`가 보고한 서버 실행 시간이며 네트워크 왕복은 빠져 있습니다. **모두 예제 환경의 결과이며 실제 서비스의 수치가 아닙니다.**

## 1. OFFSET은 왜 뒤로 갈수록 느린가

OFFSET은 "앞의 N행을 건너뛰라"는 뜻입니다. 그런데 데이터베이스는 건너뛸 행이 어디서 끝나는지 미리 알 수 없습니다. 정렬 순서대로 행을 하나씩 만들어 세고, 그중 앞의 N개를 버린 뒤 그다음 20개를 돌려줍니다. PostgreSQL 공식 문서도 OFFSET으로 건너뛴 행은 서버 안에서 여전히 계산해야 하므로 큰 OFFSET은 비효율적일 수 있다고 설명합니다.

즉 `OFFSET 500000 LIMIT 20`은 50만 20행을 읽고 20행만 보여 주는 쿼리입니다. 인덱스가 있어도 이 사실은 바뀌지 않습니다. 인덱스는 정렬된 순서로 읽게 해 줄 뿐, 50만 번째 위치로 바로 뛰어가게 해 주지는 않습니다.

정렬도 짚고 넘어가야 합니다. PostgreSQL 문서는 LIMIT을 쓸 때 결과를 **유일한 순서**로 고정하는 ORDER BY를 쓰라고 하고, 그렇지 않으면 LIMIT/OFFSET 값을 바꿔 가며 읽은 부분 결과가 서로 맞지 않을 수 있다고 경고합니다. 그래서 이 글의 모든 쿼리는 `created_at`이 같을 때를 대비해 `ORDER BY created_at DESC, id DESC`로 정렬합니다.

## 2. 실험 준비

테이블과 데이터는 다음과 같습니다. `created_at`은 일부러 세 행마다 같은 값을 넣어 정렬 키에 동률이 생기게 했습니다. 실제 서비스에서도 같은 초(또는 같은 밀리초)에 생긴 행은 흔합니다.

```sql
CREATE TABLE orders (
  id         bigserial PRIMARY KEY,
  user_id    int         NOT NULL,
  amount     int         NOT NULL,
  created_at timestamptz NOT NULL,
  memo       text        NOT NULL
);

INSERT INTO orders (user_id, amount, created_at, memo)
SELECT (g % 10000) + 1,
       (g * 37) % 100000,
       timestamptz '2026-01-01' + ((g / 3) * interval '1 second'),  -- 3행씩 같은 시각
       repeat('x', 100)
FROM generate_series(1, 1000000) AS g;

CREATE INDEX orders_created_id_idx ON orders (created_at, id);
VACUUM ANALYZE orders;
```

OFFSET 쿼리는 이렇게 생겼습니다.

```sql
SELECT id, user_id, amount, created_at
FROM orders
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 500000;
```

## 3. 재현: 같은 20건인데 위치에 따라 수천 배 차이

시작 위치를 0부터 거의 끝(999,980)까지 바꿔 가며 20건씩 읽었습니다. 위치마다 한 번 예열한 뒤 3번 측정했고, 전체 측정을 두 번 돌렸습니다. 표의 시간은 6번 측정의 범위입니다.

| 시작 위치 | OFFSET 실행 시간 | OFFSET이 읽은 행 | 버퍼(8KB 블록) | 플랜 |
|---|---|---|---|---|
| 0 | 0.03~0.04ms | 20 | 4 | Index Scan |
| 1,000 | 0.10~0.13ms | 1,020 | 31 | Index Scan |
| 10,000 | 0.74~0.80ms | 10,020 | 272 | Index Scan |
| 100,000 | 6.96~7.38ms | 100,020 | 2,693 | Index Scan |
| 500,000 | 81.4~82.9ms | 500,020 | 19,319 | 병렬 Seq Scan + Sort |
| 999,980 | 198~205ms | 1,000,000 | 19,237 | Seq Scan + Sort |

읽은 행 수가 정확히 `OFFSET + 20`입니다. 시간도 거의 이에 비례해 늘었습니다. 50만 번째 위치부터는 플래너가 인덱스를 버리고 테이블 전체를 읽어 정렬하는 쪽을 골랐습니다. 인덱스로 50만 행을 하나씩 따라가는 것보다 통째로 읽어 정렬하는 편이 싸다고 판단한 것입니다. 어느 쪽이든 건너뛸 행을 모두 만들어야 한다는 점은 같습니다.

배치처럼 처음부터 끝까지 페이지를 넘기는 경우는 더 심각합니다. 앞 10만 행을 20건씩 5,000페이지로 나눠 PL/pgSQL 루프 안에서 차례로 읽었더니 OFFSET은 **약 6.9초**(세 번 실행 6,920~6,930ms)가 걸렸습니다. 페이지마다 그 앞을 다시 읽기 때문에, 넘긴 페이지 수의 제곱에 가깝게 비용이 늘어납니다.

## 4. 해결: 키셋(커서) 페이지네이션

키셋 페이지네이션은 "몇 개를 건너뛸까" 대신 **"마지막으로 본 행 다음부터"** 읽습니다. 앞 페이지의 마지막 행이 `(created_at, id) = ('2026-01-02 22:18:00', 500041)`이었다면 다음 페이지는 이렇게 읽습니다.

```sql
SELECT id, user_id, amount, created_at
FROM orders
WHERE (created_at, id) < ('2026-01-02 22:18:00+00', 500041)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

`(created_at, id) < (...)`는 PostgreSQL의 행 생성자 비교입니다. 공식 문서에 따르면 `<`, `>` 같은 비교는 원소를 왼쪽부터 차례로 비교하다가 처음으로 다른 쌍에서 결과가 정해집니다. 즉 `created_at`이 작거나, `created_at`이 같고 `id`가 작은 행이라는 뜻입니다. `(created_at, id)` 인덱스가 있으면 데이터베이스는 이 위치를 인덱스에서 바로 찾아 거기서부터 20개만 읽습니다.

PostgreSQL 문서는 ORDER BY와 LIMIT n이 함께 쓰일 때 인덱스가 있으면 나머지를 훑지 않고 처음 n행을 바로 꺼낼 수 있다고 설명합니다. 키셋은 이 성질을 페이지가 아무리 뒤로 가도 유지하게 해 줍니다.

### 같은 위치에서 비교

같은 위치에서 OFFSET과 키셋을 비교했습니다. 측정 스크립트는 위치마다 두 쿼리가 돌려준 id 목록이 같은지도 확인했고, 모든 위치에서 일치했습니다.

| 시작 위치 | OFFSET | 키셋 | 키셋이 읽은 행 | 키셋 버퍼 |
|---|---|---|---|---|
| 1,000 | 0.10~0.13ms | 0.04ms | 20 | 4 |
| 10,000 | 0.74~0.80ms | 0.04ms | 20 | 4 |
| 100,000 | 6.96~7.38ms | 0.04~0.06ms | 20 | 4 |
| 500,000 | 81.4~82.9ms | 0.05~0.07ms | 20 | 4 |
| 999,980 | 198~205ms | 0.03~0.04ms | 20 | 4 |

키셋은 위치와 관계없이 20행, 버퍼 4개만 읽었습니다. 앞 10만 행을 5,000페이지로 넘기는 배치도 OFFSET은 약 6.9초, 키셋은 **55~58ms**였습니다. 한 페이지 비용이 일정하니 전체 비용이 페이지 수에 비례합니다.

### 페이지를 넘기는 사이 데이터가 바뀌면

속도만큼 중요한 차이가 일관성입니다. Slack 엔지니어링 블로그는 OFFSET 방식에서 항목이 추가되거나 지워지면 페이지 범위가 어긋나 결과를 건너뛰거나 중복으로 돌려줄 수 있다고 설명합니다. 이 상황을 그대로 재현했습니다. 1페이지(최신 20건)를 읽은 뒤 데이터를 바꾸고 2페이지를 읽어 1페이지와 비교했습니다. 세 번 실행 결과가 모두 같았습니다.

| 1페이지와 2페이지 사이에 일어난 일 | OFFSET 2페이지 | 키셋 2페이지 |
|---|---|---|
| 새 주문 5건 추가 | 1페이지에서 본 5건이 **다시 나옴** | 중복 0건 |
| 1페이지 안의 주문 5건 삭제 | 원래 2페이지 앞쪽 5건을 **아무 데서도 못 봄** | 빠진 행 0건 |

새 행이 앞에 끼어들면 OFFSET 20 지점이 다섯 칸 밀리면서 이미 본 행이 다시 나옵니다. 앞쪽 행이 지워지면 반대로 다섯 칸 당겨져서, 원래 2페이지 첫머리에 있던 다섯 행은 1페이지에도 2페이지에도 나타나지 않습니다. 키셋은 "이 행 다음"이라는 기준이 데이터에 묶여 있어 두 경우 모두 영향을 받지 않았습니다. 무한 스크롤이나 피드처럼 새 항목이 계속 들어오는 목록이라면 이 차이가 속도보다 더 중요할 수 있습니다.

## 5. API로 내보내기: 커서 설계

키셋을 API에 적용할 때 페이지 번호 대신 **커서**를 주고받습니다. 공개 API에서도 쓰는 방식입니다. Stripe의 목록 API는 커서 기반 페이지네이션을 쓰며, 객체 ID를 `starting_after`나 `ending_before`로 넘겨 목록에서의 위치를 정하고, `limit`(1~100)으로 개수를, 응답의 `has_more`로 뒤에 더 있는지를 알려 줍니다. GitHub REST API는 응답의 `link` 헤더로 이전·다음·처음·마지막 페이지 URL을 주며, 엔드포인트에 따라 `page`, `before`/`after`, `since` 파라미터를 씁니다. 이런 `Link` 헤더의 형식은 RFC 8288(Web Linking)이 정의합니다.

정렬 키가 두 개 이상이면 커서도 그 값들을 모두 담아야 합니다. 클라이언트가 커서 내용에 기대지 않도록 감싸서 주고, 받을 때는 반드시 검증합니다.

```js
// 커서를 클라이언트가 해석하지 못하게 감싸고, 받은 커서를 검증해 푸는 함수
function encodeCursor(row) {
  return Buffer.from(JSON.stringify([row.created_at, row.id])).toString('base64url');
}

function decodeCursor(cursor) {
  try {
    const [createdAt, id] = JSON.parse(Buffer.from(cursor, 'base64url').toString());
    if (Number.isNaN(Date.parse(createdAt)) || !Number.isSafeInteger(id)) throw new Error();
    return { createdAt, id };
  } catch {
    return null; // 400 Bad Request로 돌려준다
  }
}

// limit + 1건을 읽어 다음 페이지가 있는지 판단한다
function toPage(rows, limit) {
  const hasMore = rows.length > limit;
  const items = hasMore ? rows.slice(0, limit) : rows;
  return { items, has_more: hasMore, next_cursor: hasMore ? encodeCursor(items.at(-1)) : null };
}
```

SQL은 `LIMIT :limit + 1`로 한 건 더 읽고, 커서가 없으면 WHERE 조건 없이 첫 페이지를 읽습니다. 한 건을 더 읽으면 `COUNT(*)` 없이도 다음 페이지가 있는지 알 수 있습니다. 커서 값은 문자열을 이어 붙이지 말고 반드시 바인드 파라미터로 넘깁니다. 위 코드는 이 Mac의 Node.js 24에서 실행해 21건을 넣으면 20건과 `has_more: true`, 잘못된 커서에는 `null`이 나오는 것을 확인했습니다.

## 6. 주의할 점과 한계

### 정렬 키가 유일하지 않으면 행을 놓친다

가장 흔한 실수는 `created_at`만 커서로 쓰는 것입니다. `WHERE created_at < :last ORDER BY created_at DESC LIMIT 20`으로 100만 행을 처음부터 끝까지 넘겨 봤습니다.

| 커서 | 받은 행 | 놓친 행 |
|---|---|---|
| `created_at`만 | 952,382 | **47,618** |
| `(created_at, id)` | 1,000,000 | 0 |

페이지 경계가 같은 시각을 가진 행 묶음 한가운데에서 끊기면, 다음 페이지는 "그 시각보다 작은 행"부터 읽으므로 묶음의 나머지가 통째로 빠집니다. 이 데이터는 세 행씩 같은 시각이라 페이지마다 한 행씩 빠졌고, 그래서 약 21행 중 1행(100만 ÷ 21 ≈ 47,619)을 놓쳤습니다. 에러도 경고도 없이 조용히 빠진다는 점이 위험합니다. **정렬 키 끝에는 항상 기본 키처럼 유일한 열을 붙이세요.**

### OR로 풀어 쓰면 인덱스를 제대로 못 쓸 수 있다

행 생성자 비교를 지원하지 않는 데이터베이스나 ORM에서는 같은 조건을 OR로 풀어 씁니다.

```sql
WHERE created_at < :ts OR (created_at = :ts AND id < :id)
```

의미는 같지만 PostgreSQL 17에서는 결과가 크게 달랐습니다. 50만 번째 위치에서 이 쿼리는 30.2~32.0ms가 걸렸고, 인덱스를 맨 앞부터 훑으며 50만 행을 필터로 버렸습니다. OFFSET과 다를 바가 없습니다. 거의 끝 위치(999,980)에서는 플래너가 비트맵 스캔을 골라 0.06ms로 빨랐는데, 남은 행이 적다고 판단해서입니다. 위치에 따라 플랜이 바뀌니 더 위험합니다.

범위의 시작점을 인덱스 조건으로 따로 주면 해결됩니다.

```sql
WHERE created_at <= :ts
  AND (created_at < :ts OR id < :id)
```

같은 50만 번째 위치에서 이 쿼리는 `created_at <= :ts`를 인덱스 조건으로 써서 버퍼 4개만 읽었고, 실행 시간은 0.013~0.017ms였습니다. 필터로 버린 행은 커서와 같은 시각을 가진 3행뿐이었습니다. OR 형태를 써야 한다면 `EXPLAIN`으로 `Index Cond`에 범위 조건이 들어갔는지 꼭 확인하세요.

### 조건이 붙으면 인덱스도 조건을 포함해야 한다

"특정 사용자의 주문 목록"처럼 WHERE 조건이 붙으면 `(created_at, id)` 인덱스만으로는 부족합니다. `user_id = 42`인 주문(100건) 중 50번째 뒤를 키셋으로 읽어 봤습니다. 세 번 측정한 결과입니다.

| 인덱스 | 실행 시간 | 플랜 |
|---|---|---|
| `(created_at, id)`만 | 16.4~17.0ms | 병렬 Seq Scan + Sort (약 100만 행 필터로 버림) |
| `(user_id, created_at, id)` 추가 | 0.04~0.12ms | Index Scan Backward |

인덱스는 **등호 조건 열을 앞에, 정렬 열을 뒤에** 두는 순서로 만듭니다. 그래야 `user_id = 42`인 구간 안에서 커서 위치로 바로 찾아 들어갈 수 있습니다. 필터 조합이 많은 관리자 화면이라면 자주 쓰는 조합만 골라 인덱스를 두고, 나머지는 결과 범위를 좁히도록 UI에서 유도하는 편이 현실적입니다.

### 정렬 방향이 섞이면 인덱스 정의를 맞춘다

`ORDER BY created_at DESC, id ASC`처럼 열마다 방향이 다르면 두 가지가 걸립니다. 먼저 행 생성자 비교는 모든 원소를 같은 방향으로 비교하므로 쓸 수 없고, OR로 풀어 써야 합니다. 또 PostgreSQL 문서에 따르면 `(x, y)` 인덱스는 앞으로 읽어 `ORDER BY x, y`를, 거꾸로 읽어 `ORDER BY x DESC, y DESC`를 만족할 수 있지만 방향이 섞인 순서는 만들 수 없습니다. 이때는 인덱스를 `(x ASC, y DESC)`처럼 방향을 맞춰 정의해야 합니다. 가능하면 모든 정렬 열의 방향을 같게 두는 편이 단순합니다.

### NULL이 섞인 정렬 키

PostgreSQL 문서는 행 비교에서 원소 중 하나가 NULL이면 그 비교 결과가 NULL(알 수 없음)이 된다고 설명합니다. 정렬 키에 NULL이 들어가면 그 행들은 커서 조건을 통과하지 못해 목록에서 사라질 수 있습니다. 정렬에 쓰는 열은 `NOT NULL`로 두는 것이 가장 안전합니다.

### 키셋으로는 할 수 없는 것

Slack 엔지니어링 블로그가 정리한 커서 방식의 단점은 두 가지입니다. 전체 페이지 수나 결과 수라는 개념이 없고, 클라이언트가 특정 페이지로 바로 뛰어갈 수 없다는 점입니다. "123페이지로 이동" 버튼이 꼭 필요한 화면이라면 키셋만으로는 해결되지 않습니다. 또 정렬 기준을 사용자가 자유롭게 바꿀 수 있는 화면이라면, 정렬 기준마다 커서 형식과 인덱스가 달라집니다.

## 7. 어떤 방식을 고를까

| 상황 | 추천 |
|---|---|
| 무한 스크롤, 피드, 모바일 목록 | 키셋. 중복·누락이 없고 깊이와 관계없이 빠름 |
| 전체 데이터 내보내기, 배치 처리 | 키셋(보통 기본 키 하나로 충분) |
| 공개 API의 목록 엔드포인트 | 키셋 + 감싼 커서 + `has_more` 또는 `Link` 헤더 |
| 페이지 번호로 이동해야 하는 관리자 화면, 데이터가 적음 | OFFSET도 괜찮음. 다만 정렬 끝에 유일 키를 붙임 |
| 페이지 번호가 필요한데 데이터가 많음 | 이동 가능한 페이지 범위를 제한하거나, 검색·필터로 결과를 좁히게 하고 그 안에서 키셋 |

정리하면 "사람이 페이지 번호를 골라야 하는가"가 갈림길입니다. 그렇지 않다면 키셋이 거의 항상 낫습니다. 페이지 번호가 꼭 필요하다면 OFFSET을 쓰되, 아주 깊은 페이지 요청은 비용이 크다는 점을 감안해 허용 범위를 정해 두세요. 깊은 페이지를 반복해서 긁어 가는 요청이 걱정된다면 [레이트 리밋](/2026/11/27/rate-limit-token-bucket-sliding-window-redis/)을 함께 거는 것도 방법입니다.

## 마무리

- OFFSET은 건너뛸 행을 모두 계산한 뒤 버리므로, 같은 20건이라도 위치가 뒤로 갈수록 느려집니다. 예제에서는 0.03ms에서 약 200ms까지 늘었습니다.
- 키셋 페이지네이션은 "마지막으로 본 행 다음부터" 읽어, 위치와 관계없이 일정한 비용(예제에서 20행, 버퍼 4개)으로 끝납니다.
- 페이지 사이에 데이터가 추가·삭제돼도 키셋은 중복이나 누락이 생기지 않았고, OFFSET은 5건씩 중복·누락됐습니다.
- 정렬 키 끝에는 반드시 유일한 열(기본 키)을 붙이고, 그 순서대로 인덱스를 만듭니다. WHERE 조건이 있으면 등호 조건 열을 인덱스 앞에 둡니다.
- OR로 풀어 쓴 커서 조건은 인덱스를 제대로 쓰지 못할 수 있으니 `EXPLAIN`으로 확인합니다.
- 페이지 번호로 이동하거나 전체 개수를 보여 줘야 한다면 키셋만으로는 안 되므로, 그 요구가 정말 필요한지부터 따져 봅니다.

## 참고 자료

- PostgreSQL Global Development Group, [PostgreSQL 17 문서: 7.6. LIMIT and OFFSET](https://www.postgresql.org/docs/17/queries-limit.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: 9.25. Row and Array Comparisons](https://www.postgresql.org/docs/17/functions-comparisons.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: 11.4. Indexes and ORDER BY](https://www.postgresql.org/docs/17/indexes-ordering.html)
- Slack Engineering (Michael Hahn), [Evolving API Pagination at Slack](https://slack.engineering/evolving-api-pagination-at-slack/), 2017-08-15
- Stripe, [API Reference: Pagination](https://docs.stripe.com/api/pagination)
- GitHub, [Using pagination in the REST API](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api)
- IETF (M. Nottingham), [RFC 8288: Web Linking](https://www.rfc-editor.org/rfc/rfc8288), 2017-10
