---
layout: post
title: 'PostgreSQL 대량 INSERT: 한 건씩, 묶음, COPY를 비교하고 임시 테이블로 검증한 뒤 반영하기'
author : 효준
date: 2026-12-26 01:00
tags: [backend]
image: /files/covers/hpi.png
---

## 10만 줄짜리 파일을 DB에 넣어야 한다면

거래처가 보낸 가격표, 다른 시스템에서 내려받은 회원 목록처럼 **파일 하나를 통째로 DB에 넣는 일**은 자주 생깁니다. 가장 먼저 떠오르는 코드는 파일을 한 줄씩 읽으며 `INSERT`를 부르는 반복문입니다. 100줄일 때는 문제가 없지만 10만 줄이 되면 몇 분씩 걸리기 시작합니다.

그래서 `COPY`로 바꾸면 이번에는 다른 문제를 만납니다. 9만 줄 가까이 잘 들어가다가 가격 칸에 `N/A`가 적힌 한 줄 때문에 전체가 실패합니다. 빠르게 넣는 것과 **잘못된 데이터를 걸러 안전하게 넣는 것**은 따로 풀어야 합니다.

이 글은 같은 10만 건을 여섯 가지 방법으로 넣어 시간을 비교합니다. 그다음 불량이 섞인 파일을 임시 테이블에서 검증하고, 달라진 행만 운영 테이블에 반영하는 스크립트를 만듭니다.

<!--more-->

실험은 노트북의 Docker에서 PostgreSQL 17.11(`public.ecr.aws/supabase/postgres:17.11.0.018` 이미지)로 했습니다. `fsync`와 `synchronous_commit`은 켜 두었고 `wal_level`은 이미지 기본값인 `logical`입니다. 상품과 가격은 모두 만들어 낸 데이터입니다. **숫자는 이 예제 환경의 결과이며 실제 서비스 수치가 아닙니다.**

## 1. 한 건씩 넣으면 왜 느린가

`INSERT` 한 번에는 행을 쓰는 일 말고도 여러 비용이 붙습니다.

- **커밋:** 자동 커밋이면 행마다 트랜잭션이 하나씩 끝납니다. PostgreSQL 문서는 행마다 따로 커밋하면 추가되는 행마다 많은 일을 하게 된다고 설명합니다.
- **왕복:** 문장을 보내고 응답을 받은 뒤 다음 문장을 보냅니다. 앱과 DB 사이의 네트워크 지연이 행 수만큼 쌓입니다.
- **문장 처리:** 문장마다 구문을 분석하고 실행 계획을 세웁니다.

셋 다 데이터 크기가 아니라 **문장 수와 커밋 수**에 비례합니다. 그래서 여러 행을 한 문장에 묶거나, 명령 하나로 전체를 보내는 `COPY`를 쓰면 줄어듭니다.

## 2. 재현: 같은 10만 건을 여섯 가지로 넣기

이미 50만 건이 있고 인덱스가 두 개(기본 키, `category`)인 상품 가격표에 새 상품 10만 건을 넣었습니다.

```sql
CREATE TABLE product_prices (
  sku        text PRIMARY KEY,
  name       text        NOT NULL,
  category   text        NOT NULL,
  price      integer     NOT NULL CHECK (price > 0),
  stock      integer     NOT NULL CHECK (stock >= 0),
  updated_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX product_prices_category_idx ON product_prices (category);
```

`psql`로 SQL 파일을 실행했고, 방법마다 넣은 행을 지운 뒤 다시 넣어 3회 반복했습니다. DB와 같은 컨테이너에서 접속했으므로 네트워크 지연은 거의 없습니다.

| 방법 | 걸린 시간 | WAL 양 |
|---|---|---|
| 한 건씩, 자동 커밋 | 11.6~12.1초 | 28~29MB |
| 한 건씩, 트랜잭션 하나 | 5.3~5.5초 | 24MB |
| 100건씩 묶은 INSERT | 0.45~0.53초 | 24MB |
| 1,000건씩 묶은 INSERT | 0.35~0.38초 | 24MB |
| 10,000건씩 묶은 INSERT | 0.33~0.55초 | 24MB |
| `COPY` | 0.19~0.26초 | 19MB |

트랜잭션 하나로 감싸기만 해도 절반 이하가 됐습니다. 하지만 더 큰 차이는 **묶을 때** 났습니다. 100건씩만 묶어도 트랜잭션 하나로 한 건씩 넣을 때의 10분의 1 정도였습니다. 1,000건에서 10,000건으로 늘렸을 때는 뚜렷한 이득이 없었습니다.

### 네트워크가 끼면 차이가 더 벌어진다

실제 앱은 보통 DB와 다른 서버에 있습니다. 이를 흉내 내려고 양방향으로 1ms씩 늦추는 작은 프록시를 두고 3,000건을 넣었습니다. 타이머 오차 등이 더해져 `SELECT 1`의 실제 왕복 시간은 중앙값 3.2ms였습니다. 2회씩 측정했고, 시간에는 `psql` 접속 시간도 들어 있습니다.

| 방법 (3,000건) | 왕복 0.4ms | 왕복 3.2ms |
|---|---|---|
| 한 건씩, 자동 커밋 | 1.1~1.2초 | 9.6초 |
| 한 건씩, 트랜잭션 하나 | 1.0초 | 9.4~9.6초 |
| 100건씩 묶은 INSERT | 33~37ms | 133~147ms |
| 1,000건씩 묶은 INSERT | 22~23ms | 46~53ms |
| `COPY` | 18ms | 36~38ms |

왕복이 길어지자 **트랜잭션으로 감싼 효과가 거의 사라졌습니다.** 시간 대부분이 응답을 기다리는 데 쓰였기 때문입니다. "트랜잭션으로 묶었는데도 느리다"면 커밋이 아니라 왕복 횟수를 의심해 볼 만합니다. 반복문 안에서 쿼리를 부르는 문제는 [N+1 쿼리 글](/2026/11/30/n-plus-one-query/)과 원리가 같습니다.

## 3. 빠르게 넣는 방법 고르기

### 여러 행을 묶은 INSERT

`VALUES` 뒤에 행을 여러 개 붙이는 방법입니다. 지금 쓰는 드라이버와 코드를 그대로 쓸 수 있습니다.

```sql
INSERT INTO product_prices (sku, name, category, price, stock)
VALUES ('SKU-00500001', '상품 500001', 'C01', 57000, 1),
       ('SKU-00500002', '상품 500002', 'C02', 57037, 2);
```

값을 바인드 파라미터로 넘긴다면 한도가 있습니다. PostgreSQL 문서의 쿼리 파라미터 한도는 65,535개입니다. 컬럼이 5개면 한 문장에 13,107행까지입니다. 위 결과를 보면 한도까지 채울 이유가 적으니, 수백~1,000행에서 시작해 직접 재 보는 편이 무난합니다.

### COPY

`COPY`는 명령 하나로 데이터를 흘려보냅니다. 문서는 많은 행을 넣을 때 `COPY`가 거의 항상 `INSERT`보다 빠르며, 준비된 문장과 트랜잭션 묶음을 함께 써도 그렇다고 설명합니다.

```sql
\copy product_prices (sku, name, category, price, stock) FROM 'new.csv' WITH (FORMAT csv, HEADER true)
```

`COPY ... FROM '파일'`과 `\copy`는 다릅니다. 앞의 것은 **DB 서버**에 있는 파일을 서버가 직접 읽습니다. `\copy`는 `psql`이 내 컴퓨터의 파일을 읽어 `COPY FROM STDIN`으로 보냅니다. 앱에서도 `COPY FROM STDIN`을 쓸 수 있는데, Node.js는 `pg-copy-streams`, Python은 psycopg의 `Cursor.copy()`, Java는 PostgreSQL JDBC의 `CopyManager`가 이 기능을 제공합니다.

### 빈 테이블이라면 인덱스는 나중에

문서는 새로 만든 테이블이라면 데이터를 먼저 넣고 인덱스를 나중에 만드는 것이 가장 빠르다고 안내합니다. 빈 테이블에 50만 건을 무작위 순서로 넣어 보니, 인덱스 두 개를 먼저 만들면 1.6~1.7초, 나중에 만들면 인덱스 생성까지 합쳐 0.7~0.8초였습니다(3회).

운영 중인 테이블에는 그대로 적용하기 어렵습니다. 인덱스가 없는 동안 다른 조회가 느려지고, 유니크 인덱스를 지우면 그동안 중복을 막지 못합니다.

## 4. COPY만 쓰면 만나는 문제

이제 새 상품 10만 건 중 **한 줄만 불량**인 파일을 운영 테이블에 바로 넣어 보겠습니다. 파일의 90,001번째 줄 가격이 `N/A`입니다.

```text
ERROR:  invalid input syntax for type integer: "N/A"
CONTEXT:  COPY product_prices, line 90001, column price: "N/A"
```

한 건도 들어가지 않았습니다. 전부 취소되는 것 자체는 안전한 동작입니다. 하지만 불편한 점이 둘 있습니다.

첫째, 오류를 **첫 번째 것만** 알려 줍니다. 불량이 18줄이면 고치고 다시 넣기를 여러 번 반복해야 합니다. 둘째, 실패해도 디스크를 씁니다. 행 수는 50만으로 그대로인데 테이블 크기는 37MB에서 43MB로 늘었습니다. 문서도 실패한 `COPY`가 넣던 행은 보이지 않을 뿐 공간을 차지하며, `VACUUM`으로 회수해야 한다고 설명합니다.

### ON_ERROR ignore는 절반만 해결한다

PostgreSQL 17에는 오류 행을 건너뛰는 `ON_ERROR ignore` 옵션이 추가됐습니다. `N/A`가 든 파일에 써 보니 한 줄만 빼고 99,999건이 들어갔습니다.

```text
NOTICE:  1 row was skipped due to data type incompatibility
COPY 99999
```

그런데 같은 줄의 가격을 `-100`으로 바꾸자 옵션을 켰는데도 전체가 실패했습니다.

```text
ERROR:  new row for relation "product_prices" violates check constraint "product_prices_price_check"
```

이 옵션이 건너뛰는 것은 **값을 컬럼 타입으로 바꾸지 못한 경우**뿐입니다. `CHECK` 제약 위반은 대상이 아닙니다. 게다가 불량이 1줄이든 5만 줄이든 성공으로 끝나므로, 조용히 데이터를 잃을 수 있습니다.

## 5. 해결: 임시 테이블에 받고, 검증하고, 반영하기

그래서 파일을 먼저 **아무것도 거르지 않는 임시 테이블**(스테이징 테이블)에 넣습니다. 검증은 그 안에서 SQL로 하고, 통과한 행만 운영 테이블로 옮깁니다.

<img src="{{ site.baseurl }}/files/bulk-load-copy-staging/staging-flow.svg" alt="feed.csv 100,000줄을 COPY로 staging 임시 테이블에 넣고, 검증 SQL로 불량 18줄을 rejects에 모은 뒤, 건수와 불량 수를 보는 문지기를 통과하면 product_prices에 15,000행을 반영하고 실패하면 중단하는 흐름도" style="max-width:100%;height:auto;">

시험 파일 `feed.csv`는 10만 줄입니다. 기존 상품이 9만 줄, 새 상품이 1만 줄이고, 기존 상품 중 5,000줄은 가격이 바뀌었습니다. 여기에 불량 18줄을 섞었습니다.

### 1단계: 전부 text로 받는다

```sql
CREATE TEMP TABLE staging (
  line_no  bigint GENERATED ALWAYS AS IDENTITY,
  sku text, name text, category text, price text, stock text
);
\copy staging (sku, name, category, price, stock) FROM 'feed.csv' WITH (FORMAT csv, HEADER match)
ANALYZE staging;
```

컬럼을 `text`로 두고 제약을 걸지 않으니 `N/A`나 음수가 있어도 일단 들어갑니다. `HEADER match`는 헤더의 컬럼 이름과 순서가 다르면 오류를 냅니다. 보낸 쪽이 `price`와 `stock`의 자리를 바꿨을 때 뒤바뀐 채로 들어가는 사고를 막아 줍니다.

`ANALYZE`를 직접 부르는 이유도 있습니다. 문서에 따르면 autovacuum은 임시 테이블에 접근하지 못하므로, 복잡한 쿼리에 쓰기 전에 직접 실행하는 편이 좋습니다.

### 2단계: 불량을 이유와 함께 모은다

```sql
CREATE TEMP TABLE rejects AS
SELECT line_no + 1 AS file_line, sku, name, price, stock, reason   -- +1은 헤더 줄
FROM (
  SELECT *, CASE
    WHEN sku IS NULL OR name IS NULL OR category IS NULL THEN '필수 값 없음'
    WHEN price IS NULL OR NOT pg_input_is_valid(price, 'integer') THEN '가격이 정수가 아님'
    WHEN stock IS NULL OR NOT pg_input_is_valid(stock, 'integer') THEN '재고가 정수가 아님'
    WHEN price::integer <= 0 THEN '가격이 0 이하'
    WHEN stock::integer < 0 THEN '재고가 음수'
    WHEN count(*) OVER (PARTITION BY sku) > 1 THEN '파일 안에서 SKU 중복'
  END AS reason
  FROM staging
) t
WHERE reason IS NOT NULL;
```

`pg_input_is_valid`는 문자열을 그 타입으로 읽을 수 있는지 오류 없이 `true`/`false`로 알려 줍니다. 형 변환이 실패할 값을 앞의 `WHEN`에서 먼저 걸러야 뒤의 `price::integer`가 안전합니다.

중복 검사도 꼭 넣어야 합니다. 같은 SKU가 두 줄 있는 채로 upsert를 하면 PostgreSQL은 문장 전체를 거부합니다.

```text
ERROR:  ON CONFLICT DO UPDATE command cannot affect row a second time
```

`DISTINCT ON`으로 하나만 골라 넣으면 오류는 사라집니다. 하지만 가격이 서로 다른 두 줄 중 무엇이 맞는지는 DB가 알 수 없습니다. 그래서 여기서는 둘 다 불량으로 돌려보냅니다. 실행하면 18줄이 이유별로 한 번에 나옵니다.

```text
        reason        | lines | first_line
----------------------+-------+------------
 가격이 0 이하        |     3 |      40002
 가격이 정수가 아님   |     5 |      20002
 파일 안에서 SKU 중복 |     6 |      80002
 필수 값 없음         |     4 |      60002
```

### 3단계: 문지기를 둔다

불량 몇 줄은 빼고 넣어도 되지만, 절반이 불량이라면 파일 자체가 잘못됐을 가능성이 큽니다. 그래서 **받은 건수**와 **불량 수**가 기준을 벗어나면 멈추게 합니다.

```sql
SELECT (SELECT count(*) FROM staging) AS loaded, (SELECT count(*) FROM rejects) AS rejected \gset
SELECT :loaded <> :expected OR :rejected > :max_errors AS stop \gset
\if :stop
  DO $$ BEGIN RAISE EXCEPTION '검증 실패: 반영하지 않고 중단합니다'; END $$;
\endif
```

실행할 때 `psql -v expected=100000 -v max_errors=20 -f load.sql`처럼 기준을 넘깁니다. `expected`는 보낸 쪽이 알려 준 건수여야 의미가 있습니다. 받은 파일의 줄 수를 세어 넣으면 중간에 끊긴 파일을 알아챌 수 없습니다. 스크립트 맨 위에 `\set ON_ERROR_STOP on`이 있어야 예외가 났을 때 뒤의 반영 단계로 넘어가지 않습니다.

| 상황 | 결과 | 운영 테이블 |
|---|---|---|
| 불량 18줄, 허용 0줄 | 중단(종료 코드 3) | 50만 건 그대로 |
| 7만 줄에서 끊긴 파일, 허용 20줄 | 건수가 달라 중단(종료 코드 3) | 50만 건 그대로 |
| 불량 18줄, 허용 20줄 | 15,000행 반영 | 51만 건 |
| 같은 파일을 한 번 더 | 0행 반영 | 51만 건 그대로 |

### 4단계: 달라진 행만 반영한다

```sql
BEGIN;
SET LOCAL lock_timeout = '3s';
INSERT INTO product_prices (sku, name, category, price, stock)
SELECT s.sku, s.name, s.category, s.price::integer, s.stock::integer
FROM staging s
LEFT JOIN product_prices p ON p.sku = s.sku
WHERE NOT EXISTS (SELECT 1 FROM rejects r WHERE r.file_line = s.line_no + 1)
  AND (p.sku IS NULL OR (p.name, p.category, p.price::text, p.stock::text)
       IS DISTINCT FROM (s.name, s.category, s.price, s.stock))
ORDER BY s.sku
ON CONFLICT (sku) DO UPDATE
SET name = EXCLUDED.name, category = EXCLUDED.category,
    price = EXCLUDED.price, stock = EXCLUDED.stock, updated_at = now();
COMMIT;
```

핵심은 `LEFT JOIN`으로 **새 상품과 값이 달라진 상품만 먼저 고르는** 부분입니다. 검증부터 반영까지 전체 스크립트는 약 0.3초에 끝났습니다(3회). 한 건씩 바로 넣는 것보다 할 일이 훨씬 많은데도 빠릅니다.

## 6. 바뀌지 않은 행까지 쓰면 생기는 일

upsert를 쓸 때는 파일의 모든 행을 그대로 `DO UPDATE`하기 쉽습니다. `DO UPDATE` 뒤에 `WHERE`를 붙여 같은 값은 건너뛰게 하는 방법도 있습니다. 불량이 없는 10만 줄 파일로 세 방법을 비교했습니다(3회). 바뀐 내용이 있는 첫 실행과, 바뀐 내용이 없는 재실행을 나눠 쟀습니다.

| 방법 | 첫 실행 | 첫 실행 WAL | 재실행 | 재실행 WAL |
|---|---|---|---|---|
| 모두 `DO UPDATE` | 485~490ms | 37MB | 486~597ms | 37MB |
| `DO UPDATE ... WHERE`로 거르기 | 208~215ms | 9.4~16MB | 171~181ms | 5.4MB |
| `SELECT`에서 미리 거르기 | 169~193ms | 4.9~5.4MB | 102~115ms | 12kB |

모두 갱신하면 바뀐 것이 하나도 없는 재실행에서도 10만 행을 다시 씁니다. 테이블 크기도 재실행 뒤 51MB가 됐고, 나머지 두 방법은 38MB였습니다. `updated_at`까지 전부 바뀌므로 "무엇이 언제 바뀌었나"도 알 수 없게 됩니다.

예상과 달랐던 것은 두 번째 방법입니다. **반영된 행이 0건인데도 WAL이 5.4MB** 쌓였습니다. 문서에 이유가 있습니다. `WHERE`가 참인 행만 갱신되지만, `DO UPDATE`를 타는 행은 **모두 잠깁니다.**

이 잠금은 앱에도 영향을 줍니다. 바뀐 행이 없는 upsert를 트랜잭션으로 열어 둔 채, 다른 연결에서 같은 상품을 `UPDATE`해 봤습니다. 두 번째 방법에서는 1초로 둔 `lock_timeout`에 걸려 실패했고, 미리 거른 방법에서는 바로 성공했습니다. 가격은 그대로인데 배치가 도는 동안 주문이 재고를 못 고치는 상황이 생길 수 있다는 뜻입니다.

## 7. 주의할 점과 한계

- **임시 테이블은 연결에 묶입니다.** 연결이 끝나면 사라지고 다른 연결에서는 보이지 않습니다. 커넥션 풀을 쓰는 앱이라면 적재부터 반영까지 같은 연결에서 해야 합니다.
- **단계를 나눠 실행한다면 `UNLOGGED` 테이블도 있습니다.** 10만 줄을 받을 때 일반 테이블은 WAL을 약 4.6MB 썼고 임시 테이블과 `UNLOGGED` 테이블은 거의 쓰지 않았습니다. 다만 `UNLOGGED` 테이블은 비정상 종료 뒤 자동으로 비워지고 복제 서버로도 가지 않습니다. 원본 파일이 남아 있는 스테이징에만 쓰는 것이 좋습니다.
- **반영이 길면 잠금도 길어집니다.** 바뀐 행이 수백만 건이면 한 트랜잭션 대신 SKU 범위로 나눠 반영하는 것을 고려합니다. 그러면 중간에 멈췄을 때 일부만 반영된 상태가 됩니다. 다시 실행해도 안전한 구조여야 합니다. `lock_timeout`을 다루는 법은 [운영 DB 직접 수정 글](/2026/12/25/safe-manual-update/)에 정리했습니다.
- **외래 키가 있으면 메모리도 봐야 합니다.** 문서는 외래 키가 있는 테이블에 수백만 행을 넣으면 검사할 트리거 이벤트가 쌓여 메모리가 넘칠 수 있다고 경고합니다. 이 실험의 테이블에는 외래 키가 없습니다.
- **많이 넣은 뒤에는 `ANALYZE`를 실행합니다.** 데이터 분포가 크게 바뀌면 옛 통계로 나쁜 실행 계획을 고를 수 있습니다.
- **파일에서 빠진 상품은 처리하지 않았습니다.** 파일에 없는 상품을 판매 중지할지는 업무 규칙입니다. "없으면 삭제"를 자동으로 넣으면 끊긴 파일 하나가 큰 사고가 됩니다.
- **줄 번호가 어긋날 수 있습니다.** CSV 값 안에 줄바꿈이 들어 있으면 `line_no`는 파일의 실제 줄 번호가 아니라 몇 번째 레코드인지를 뜻합니다.
- **측정의 한계도 있습니다.** 노트북 한 대에서 다른 부하 없이 잰 값입니다. 행이 크거나 인덱스가 많거나 디스크가 다르면 차이의 폭이 달라집니다.

## 8. 어떤 방법을 고를까

| 상황 | 권하는 방법 |
|---|---|
| 앱에서 한 번에 수십~수천 건 저장 | 여러 행을 묶은 INSERT |
| 한 건씩 넣는 코드를 당장 못 바꿈 | 트랜잭션 하나로 감싸기(왕복이 짧을 때만 효과) |
| 믿을 수 있는 데이터를 빈 테이블에 | `COPY` 후 인덱스 생성, `ANALYZE` |
| 외부에서 받은 파일을 운영 테이블에 | `COPY` → 임시 테이블 → 검증 → 달라진 행만 반영 |
| 일부 값이 깨져도 되는 분석용 적재 | `COPY`에 `ON_ERROR ignore`, 건너뛴 건수 기록 |

지금 한 건씩 넣고 있다면 묶는 것부터 시작해도 충분합니다. 실험에서는 100건씩 묶기만 해도 대부분의 이득을 얻었습니다. 파일을 외부에서 받는다면 속도보다 검증 단계를 먼저 만드는 편이 낫습니다.

## 마무리

- 한 건씩 넣기가 느린 이유는 행이 많아서가 아니라 **문장·왕복·커밋이 행 수만큼** 생기기 때문입니다.
- 네트워크 왕복이 길면 트랜잭션으로 감싸는 것만으로는 거의 빨라지지 않습니다. 묶거나 `COPY`를 씁니다.
- `ON_ERROR ignore`는 타입 오류만 건너뜁니다. 제약 위반과 중복은 직접 검증해야 합니다.
- 임시 테이블에 `text`로 받으면 불량을 한 번에 모두 찾아 이유와 함께 돌려줄 수 있습니다.
- 받은 건수와 불량 수가 기준을 벗어나면 **운영 테이블을 건드리기 전에** 멈춥니다.
- upsert는 달라진 행만 미리 골라서 합니다. `DO UPDATE`의 `WHERE`로 거르면 바뀌지 않은 행도 잠깁니다.

## 참고 자료

- PostgreSQL Global Development Group, [PostgreSQL 17 문서: Populating a Database](https://www.postgresql.org/docs/17/populate.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: COPY](https://www.postgresql.org/docs/17/sql-copy.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: INSERT](https://www.postgresql.org/docs/17/sql-insert.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: CREATE TABLE](https://www.postgresql.org/docs/17/sql-createtable.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: PostgreSQL Limits](https://www.postgresql.org/docs/17/limits.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: System Information Functions](https://www.postgresql.org/docs/17/functions-info.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 릴리스 노트](https://www.postgresql.org/docs/17/release-17.html), 2024-09-26
- Psycopg, [Using COPY TO and COPY FROM](https://www.psycopg.org/psycopg3/docs/basic/copy.html)
- node-pg-copy-streams, [README](https://github.com/brianc/node-pg-copy-streams)
- PostgreSQL JDBC, [CopyManager API 문서](https://jdbc.postgresql.org/documentation/publicapi/org/postgresql/copy/CopyManager.html)
