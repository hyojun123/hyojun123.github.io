---
layout: post
title: 'COUNT(*)가 느릴 때: PostgreSQL 목록 화면의 전체 건수를 추정치·상한·집계 테이블로 바꾸기'
author : 효준
date: 2027-01-02 01:00
tags: [backend]
image: /files/covers/dices.jpg
---

## 목록은 빠른데 전체 건수가 느리다

관리자 화면의 주문 목록에는 보통 두 가지가 함께 나옵니다. 최근 주문 20건과 "전체 1,200,677건"이라는 숫자입니다. 20건은 인덱스만 잘 맞으면 데이터가 늘어도 빠릅니다. 그런데 전체 건수는 **데이터가 늘어난 만큼 느려집니다**.

화면에서는 작은 글씨 한 줄이지만, DB에서는 그 한 줄이 목록 조회보다 수백 배 무거울 수 있습니다. 이 글은 PostgreSQL 17에서 그 차이를 재고, 정확한 `COUNT(*)`, 통계 기반 추정치, 상한을 둔 건수, 집계 테이블을 같은 데이터로 비교한 뒤 화면별로 무엇을 쓸지 정리합니다.

<!--more-->

글의 숫자는 노트북에서 Docker로 띄운 PostgreSQL 17.11(`public.ecr.aws/supabase/postgres:17.11.0.018` 이미지, `shared_buffers` 128MB)로 잰 **예제 결과이며, 실제 서비스의 수치가 아닙니다.** 주문 300만 건(테이블 384MB)을 만들어 썼고, 조건을 맞추려고 이 테이블의 autovacuum은 꺼 두었습니다. 단일 쿼리 시간은 한 번 데운 뒤 5번 잰 중앙값이고, 이를 두 번 되풀이해 범위로 적었습니다.

## 1. 왜 느린가: 세려면 다 읽어야 한다

PostgreSQL 공식 문서는 조건 없는 `count(*)`에 **테이블 크기에 비례하는 작업**이 필요하다고 설명합니다. 테이블 전체나, 모든 행이 들어 있는 인덱스 전체를 읽어야 하기 때문입니다.

"행 수를 어딘가에 적어 두면 되지 않나" 싶지만, MVCC(다중 버전 동시성 제어) 때문에 간단하지 않습니다. 트랜잭션마다 보이는 행이 다를 수 있어 **모두에게 맞는 하나의 숫자가 없습니다**. PostgreSQL 위키도 느린 건수의 이유로 이 점을 듭니다.

목록 조회는 사정이 다릅니다. `ORDER BY`와 맞는 인덱스가 있으면 앞에서 20건만 읽고 멈춥니다. 전체가 2천 건이든 120만 건이든 읽는 양이 비슷합니다.

## 2. 재현: 목록 0.1ms, 건수 43ms

예제 데이터는 한쪽으로 쏠려 있습니다. 1번 매장이 주문의 40%인 1,200,677건을 갖고, 500번 매장은 1,840건입니다. 인덱스는 목록용 하나만 두었습니다.

```sql
CREATE INDEX orders_shop_created_idx ON orders (shop_id, created_at DESC, id DESC);

-- 목록 첫 페이지
SELECT id, status, amount, created_at FROM orders
WHERE shop_id = 1 ORDER BY created_at DESC, id DESC LIMIT 20;

-- 전체 건수
SELECT count(*) FROM orders WHERE shop_id = 1;
```

| 쿼리 | 결과 | 실행 시간 | 읽은 버퍼 |
|---|---|---|---|
| 1번 매장 목록 20건 | 20행 | 0.05~0.1ms | 5 |
| 테이블 전체 건수 | 3,000,000 | 83~91ms | 8,205 |
| 1번 매장 건수 | 1,200,677 | 42~43ms | 5,924 |
| 500번 매장 건수 | 1,840 | 0.2ms | 14 |
| 1번 매장 + `canceled` | 60,031 | 47~53ms | 49,181 |
| 1번 매장 + `disputed` | 120 | 47~49ms | 49,181 |

매장이 작으면 정확한 건수도 0.2ms에 끝납니다. **느린 것은 `COUNT(*)`가 아니라, 많이 읽는 `COUNT(*)`입니다.** 상태 필터를 더하면 결과는 줄지만 시간은 줄지 않았습니다. `status`가 인덱스에 없어 테이블 전체(49,181페이지)를 읽었기 때문입니다.

### 동시에 들어오면 차이가 더 커진다

43ms는 혼자 실행했을 때의 값입니다. 게다가 실행 계획을 보면 이 쿼리는 병렬 워커 2개를 더 써서 프로세스 3개가 나눠 셌습니다. 요청이 몰리면 이렇게 나눠 쓸 CPU가 남지 않습니다. `pgbench`로 접속 16개가 1번 매장 화면을 4초씩 계속 여는 상황을 세 번 재 봤습니다.

| 한 화면에서 실행한 쿼리 | 초당 처리 | 평균 지연 |
|---|---|---|
| 목록만 | 163,812~167,403 | 0.1ms |
| 목록 + `COUNT(*)` | 172~184 | 87~93ms |
| 목록 + 상한 건수(4절) | 62,857~66,575 | 0.24~0.26ms |

건수 쿼리 하나를 붙이자 처리량이 약 900분의 1이 됐습니다. 모든 접속이 가장 큰 매장만 여는 극단적인 조건이지만, 큰 고객의 화면 하나가 DB 전체의 CPU를 쓸 수 있다는 뜻이기도 합니다.

### 인덱스가 있어도 VACUUM이 밀리면 느려진다

위 표의 1번 매장 건수는 테이블을 거의 안 읽는 Index Only Scan으로 처리됐습니다. 이 방식은 페이지의 "모두 보임" 표시가 남아 있을 때만 이득입니다. 주문의 1%를 `UPDATE`한 뒤 다시 재자 플래너가 테이블 전체 읽기로 바꿨고, 시간은 41ms에서 84ms가 됐습니다. `VACUUM`을 돌리자 48ms로 돌아왔습니다. 자세한 원리는 [커버링 인덱스 글]({{ site.baseurl }}/2026/12/13/composite-index-column-order-covering/)에서 다뤘습니다.

## 3. 방법 1: 통계에서 추정치 읽기

정확하지 않아도 된다면 세지 않고 읽는 방법이 있습니다. 플래너가 쓰려고 모아 둔 통계입니다.

```sql
-- 테이블 전체
SELECT reltuples::bigint FROM pg_class WHERE oid = 'public.orders'::regclass;
```

`reltuples`는 `VACUUM`, `ANALYZE`, `CREATE INDEX` 같은 일부 DDL이 갱신하는 추정값입니다. 한 번도 `VACUUM`이나 `ANALYZE`를 하지 않은 테이블에서는 -1이 나오므로, **음수면 "모름"으로 처리**해야 합니다.

조건이 붙으면 `EXPLAIN`의 예상 행 수를 씁니다. PostgreSQL 위키에는 쿼리 문자열을 받는 함수가 실려 있는데, 정제하지 않은 입력을 넘기면 SQL 인젝션에 취약하다는 경고도 함께 있습니다. 그래서 여기서는 정수만 받는 함수로 좁혔습니다.

```sql
CREATE FUNCTION estimate_shop_orders(p_shop_id int) RETURNS bigint
LANGUAGE plpgsql AS $$
DECLARE plan json;
BEGIN
  EXECUTE format('EXPLAIN (FORMAT JSON) SELECT 1 FROM orders WHERE shop_id = %s', p_shop_id)
  INTO plan;
  RETURN (plan->0->'Plan'->>'Plan Rows')::bigint;
END $$;
```

`ANALYZE` 없이 `EXPLAIN`만 쓰므로 쿼리를 실제로 실행하지 않습니다. `reltuples` 조회는 0.04ms, `EXPLAIN`의 계획 시간은 0.2~0.6ms였습니다. `ANALYZE`를 세 번 다시 돌리며 실제 값과 비교한 결과입니다.

| 조건 | 추정치 | 실제 |
|---|---|---|
| 테이블 전체 | 2,999,827~2,999,945 | 3,000,000 |
| 1번 매장 | 1,197,731~1,209,672 | 1,200,677 |
| 500번 매장 | 1,783~1,794 | 1,840 |
| 1번 매장 + `canceled` | 58,729~60,967 | 60,031 |
| 1번 매장 + `disputed` | 1~160 | 120 |
| `canceled` + 환불 완료 | 7,212~7,671 | 149,877 |
| `canceled` + 환불 없음 | 139,879~144,026 | 0 |

테이블 전체와 1번 매장은 오차가 1% 안쪽이었고, 500번 매장과 `canceled`도 약 3% 안쪽이었습니다. 반면 드문 값인 `disputed`는 1에서 160까지 흔들렸습니다. `ANALYZE`는 큰 테이블에서 무작위 표본만 읽으므로, 표본에 몇 번 걸렸는지에 따라 값이 크게 달라집니다.

### 서로 얽힌 조건은 크게 틀린다

마지막 두 줄이 더 위험합니다. 예제에서는 취소된 주문이 모두 환불 완료 상태입니다. 그런데 플래너는 보통 여러 조건이 **서로 독립**이라고 보고 비율을 곱합니다. 그래서 15만 건을 7천 건으로, 0건을 14만 건으로 추정했습니다.

함께 움직이는 열을 알고 있다면 확장 통계로 알려 줄 수 있습니다.

```sql
CREATE STATISTICS orders_status_refund (dependencies, mcv)
  ON status, refund_state FROM orders;
ANALYZE orders;
```

추정치는 각각 148,907건과 400건으로 바뀌었습니다. 0건이 정확히 0이 되지는 않으므로, 추정치로 **"결과가 없습니다"를 판단하면 안 됩니다**.

### 큰 변경 직후에는 옛날 숫자다

복사한 테이블에서 30%를 지운 직후 `reltuples`는 3,000,041이었고 실제는 2,100,000건이었습니다. `ANALYZE`를 돌리자 2,099,258이 됐습니다. 평소에는 autovacuum이 `ANALYZE`도 실행하지만, 대량 적재나 삭제를 마친 작업에서는 직접 한 번 돌리는 편이 좋습니다.

## 4. 방법 2: 상한을 두고 세기

"1,200,677건"과 "1,000건 이상"은 목록을 보는 사람에게 큰 차이가 없을 때가 많습니다. 그렇다면 **1,001건까지만 세고 멈추면** 됩니다.

```sql
SELECT count(*) FROM (
  SELECT 1 FROM orders WHERE shop_id = 1 LIMIT 1001
) t;
```

`LIMIT`은 반드시 서브쿼리 안에 둡니다. `SELECT count(*) ... LIMIT 1001`로 쓰면 이미 다 센 결과 한 줄에 상한을 거는 셈이라 효과가 없습니다. 1,000이 아니라 1,001인 이유는 "딱 1,000건"과 "1,000건 초과"를 구분하기 위해서입니다.

공개된 서비스도 비슷한 방식을 씁니다. Elasticsearch는 기본적으로 10,000건까지만 정확히 세고, 그 이상이면 `total.relation`에 `gte`를 담아 하한값임을 알립니다. Stripe의 고객 검색 API도 `total_count`가 10,000까지만 정확하다고 문서에 적어 두었고, 기본 응답에는 아예 넣지 않습니다.

| 조건 | 정확한 건수 | 상한 1,001건 |
|---|---|---|
| 1번 매장 | 42~43ms | 0.17~0.19ms |
| 500번 매장 | 0.2ms | 0.17~0.2ms |
| 1번 매장 + `canceled` | 47~53ms | 2.5~2.9ms |
| 1번 매장 + `disputed` | 47~49ms | **48~50ms** |

### 상한이 통하지 않는 경우

마지막 줄은 전혀 빨라지지 않았습니다. 맞는 행이 120건뿐이라 1,001건을 끝내 채우지 못하고, 테이블 끝까지 읽은 뒤에야 끝났습니다. 상한은 **맞는 행이 많을 때만** 일찍 멈추게 해 줍니다.

<img src="{{ site.baseurl }}/files/list-total-count/limit-stop-point.svg" alt="LIMIT 1001을 건 건수 쿼리가 읽는 범위 비교. canceled 조건은 1,001번째 행을 찾고 앞부분에서 멈춰 2.5~2.9ms, disputed 조건은 맞는 행이 120건뿐이라 300만 행을 끝까지 읽어 48~50ms, 인덱스를 만든 뒤의 disputed는 120건만 읽고 0.07~0.08ms" style="max-width:100%;height:auto;">

드문 조건에는 상한이 아니라 인덱스가 필요합니다. `(shop_id, status)` 인덱스를 만들고 다시 쟀습니다.

| 조건 | 정확한 건수 | 상한 1,001건 |
|---|---|---|
| 1번 매장 + `canceled` | 3.3~3.4ms | 0.15~0.18ms |
| 1번 매장 + `disputed` | 0.07~0.09ms | 0.07~0.08ms |

인덱스는 읽는 범위를 맞는 행으로 줄이고, 상한은 맞는 행이 많을 때의 최댓값을 묶습니다. 둘을 함께 쓰면 드문 조건과 흔한 조건이 모두 빨라집니다.

### 그래도 남는 조합은 시간으로 막기

필터가 여러 개인 화면에서 모든 조합에 인덱스를 만들 수는 없습니다. 이럴 때는 건수 쿼리에만 짧은 제한 시간을 둡니다.

```sql
BEGIN;
SET LOCAL statement_timeout = '20ms';
SELECT count(*) FROM (
  SELECT 1 FROM orders WHERE shop_id = 1 AND status = 'disputed' LIMIT 1001
) t;
ROLLBACK;
-- ERROR:  canceling statement due to statement timeout
```

시간을 넘기면 건수 없이 목록만 보여 줍니다. 오류가 나면 그 트랜잭션은 더 쓸 수 없으므로 **목록 조회와 다른 트랜잭션**에서 실행해야 합니다. 20ms는 취소되는 모습을 보려고 정한 값이니, 실제 값은 화면의 목표 응답 시간에 맞춰 정합니다.

### API 응답에 "정확한지"를 함께 담기

건수가 정확한지, 하한인지, 모르는지를 숫자만으로는 알 수 없습니다. 응답에 관계를 함께 담으면 화면이 알맞게 표시할 수 있습니다.

```js
const CAP = 1000;

// counted: LIMIT 1001을 건 건수 쿼리의 결과. 시간 초과면 null
function toTotal(counted) {
  if (counted === null) return { value: null, relation: 'unknown' };
  if (counted > CAP) return { value: CAP, relation: 'gte' };
  return { value: counted, relation: 'eq' };
}
```

Node.js 24에서 실행하면 1,000은 `eq`, 1,001은 `gte`가 됩니다. 화면에서는 각각 "1,000건", "1,000건 이상"으로 보여 줍니다. 추정치를 쓴다면 `approx` 같은 값을 하나 더 두고, `Intl.NumberFormat('ko-KR', { notation: 'compact' })`로 1,201,578을 "약 120만"처럼 줄여 표시합니다. 끝자리까지 보여 주면 정확한 값으로 오해하기 쉽습니다.

## 5. 방법 3: 집계 테이블로 미리 세어 두기

정확한 숫자가 꼭 필요하고 자주 읽힌다면, 쓸 때 미리 세어 둡니다. 매장과 상태별 건수를 담는 테이블을 만들고 트리거로 맞춥니다.

```sql
CREATE TABLE order_counts (
  shop_id int    NOT NULL,
  status  text   NOT NULL,
  slot    int    NOT NULL,
  n       bigint NOT NULL,
  PRIMARY KEY (shop_id, status, slot)
);

CREATE FUNCTION apply_order_counts() RETURNS trigger LANGUAGE plpgsql AS $$
DECLARE
  s int := floor(random() * 16)::int;               -- 슬롯 16개 중 하나
BEGIN
  IF TG_OP = 'INSERT' THEN
    INSERT INTO order_counts AS c
    SELECT shop_id, status, s, count(*) FROM new_rows
    GROUP BY shop_id, status ORDER BY shop_id, status
    ON CONFLICT (shop_id, status, slot) DO UPDATE SET n = c.n + excluded.n;
  ELSIF TG_OP = 'DELETE' THEN
    INSERT INTO order_counts AS c
    SELECT shop_id, status, s, -count(*) FROM old_rows
    GROUP BY shop_id, status ORDER BY shop_id, status
    ON CONFLICT (shop_id, status, slot) DO UPDATE SET n = c.n + excluded.n;
  ELSE
    INSERT INTO order_counts AS c
    SELECT shop_id, status, s, sum(d)
    FROM (SELECT shop_id, status, 1 AS d FROM new_rows
          UNION ALL
          SELECT shop_id, status, -1 FROM old_rows) t
    GROUP BY shop_id, status HAVING sum(d) <> 0 ORDER BY shop_id, status
    ON CONFLICT (shop_id, status, slot) DO UPDATE SET n = c.n + excluded.n;
  END IF;
  RETURN NULL;
END $$;
```

읽을 때는 슬롯을 더합니다. 120만 건짜리 1번 매장의 건수가 0.28ms, `canceled`만은 0.1ms에 나왔습니다.

```sql
SELECT sum(n) FROM order_counts WHERE shop_id = 1;
```

슬롯 하나하나는 음수가 될 수 있습니다. 넣을 때와 지울 때 다른 슬롯이 뽑히기 때문입니다. 의미가 있는 값은 **합계뿐**입니다.

### 슬롯을 나누는 이유

건수를 한 행에만 두면 같은 매장의 모든 주문이 그 행의 잠금을 기다립니다. 잠금은 커밋할 때까지 유지되므로 쓰기가 한 줄로 늘어섭니다. 접속 16개가 1번 매장에 주문을 한 건씩 넣는 상황을 4초씩 세 번 쟀습니다.

| 구성 | 초당 INSERT | 평균 지연 |
|---|---|---|
| 집계 없음 | 35,812~40,400 | 0.40~0.45ms |
| 매장·상태마다 한 행 | 5,283~6,586 | 2.4~3.0ms |
| 슬롯 16개로 나눔 | 20,240~26,112 | 0.61~0.79ms |

한 행으로 세면 처리량이 약 6~7분의 1로 떨어졌고, 16개로 나누면 집계가 없을 때의 57~65%까지 회복했습니다. **공짜는 아닙니다.** 모든 주문 쓰기가 건수 한 줄을 위해 일을 더 하는 셈입니다. 쓰기를 나누는 생각은 [핫키 글]({{ site.baseurl }}/2026/11/28/hot-key-redis-key-split-local-cache/)의 키 분할과 같습니다.

### 트리거는 문장 단위로

위 함수는 행마다가 아니라 SQL 문장마다 한 번 실행됩니다. 바뀐 행 전체를 전환 테이블(`new_rows`, `old_rows`)로 받아 한꺼번에 더합니다. 10만 건을 `INSERT ... SELECT`로 한 번에 넣어 비교했습니다.

| 트리거 | 10만 건 INSERT |
|---|---|
| 없음 | 239~265ms |
| 행 단위 | 3,338~3,623ms |
| 문장 단위 | 262~293ms |

행 단위는 집계 테이블을 10만 번 갱신해 10배 넘게 걸렸습니다. 문장 단위는 트리거가 없을 때와 큰 차이가 없었습니다.

### 운영 중인 테이블에 붙이기

트리거를 먼저 만들고 나중에 기존 건수를 세면, 그 사이에 들어온 주문이 두 번 세어질 수 있습니다. 둘을 **한 트랜잭션**에 넣으면 막을 수 있습니다.

```sql
BEGIN;
CREATE TRIGGER orders_count_ins AFTER INSERT ON orders
  REFERENCING NEW TABLE AS new_rows
  FOR EACH STATEMENT EXECUTE FUNCTION apply_order_counts();
CREATE TRIGGER orders_count_del AFTER DELETE ON orders
  REFERENCING OLD TABLE AS old_rows
  FOR EACH STATEMENT EXECUTE FUNCTION apply_order_counts();
CREATE TRIGGER orders_count_upd AFTER UPDATE ON orders
  REFERENCING OLD TABLE AS old_rows NEW TABLE AS new_rows
  FOR EACH STATEMENT EXECUTE FUNCTION apply_order_counts();

INSERT INTO order_counts (shop_id, status, slot, n)
SELECT shop_id, status, 0, count(*) FROM orders GROUP BY shop_id, status;
COMMIT;
```

`CREATE TRIGGER`는 `SHARE ROW EXCLUSIVE` 잠금을 잡습니다. 이 잠금은 커밋할 때까지 다른 트랜잭션의 쓰기를 막으므로, 세는 동안 숫자가 바뀌지 않습니다. 격리 수준은 기본값인 `READ COMMITTED`여야 잠금을 얻은 뒤의 최신 상태를 셉니다.

접속 8개가 INSERT·UPDATE·DELETE를 계속하는 중에 이 작업을 실행했습니다. 설치에 0.6초가 걸렸고, 부하가 끝난 뒤 실제 건수와 비교하니 어긋난 행이 없었습니다. 뒤집어 말하면 그중 잠금을 잡은 동안, **최대 0.6초가량 쓰기가 멈췄다**는 뜻입니다. 테이블이 훨씬 크다면 그만큼 길어지니 한가한 시간을 고르고, [무중단 스키마 변경 글]({{ site.baseurl }}/2026/12/03/zero-downtime-schema-migration-expand-contract/)에서 다룬 `lock_timeout`도 함께 겁니다.

## 6. 주의할 점과 한계

- **`TRUNCATE`는 집계에 반영되지 않습니다.** `TRUNCATE`는 `ON DELETE` 트리거를 부르지 않습니다. 예제에서도 테이블은 0건인데 집계는 99,182건으로 남았습니다. `ON TRUNCATE` 트리거를 따로 두거나 집계도 함께 비워야 합니다.
- **집계는 주기적으로 대조합니다.** 트리거를 잠시 끄고 데이터를 고치는 작업이 한 번만 있어도 숫자가 어긋난 채 남습니다. `GROUP BY`로 센 값과 비교하는 점검을 한가한 시간에 돌립니다.
- **데드락 가능성이 남습니다.** 함수 안에서는 갱신 순서를 정렬했지만, 한 트랜잭션이 여러 문장으로 여러 매장의 주문을 바꾸면 순서가 엇갈릴 수 있습니다. 대처법은 [데드락 글]({{ site.baseurl }}/2026/12/22/postgres-deadlock-lock-order-retry/)에 정리했습니다.
- **집계 테이블은 정해 둔 조건만 답합니다.** 기간이나 검색어처럼 자유로운 필터의 건수는 미리 세어 둘 수 없습니다.
- **데이터가 모두 메모리에 있는 조건에 가깝습니다.** 여러 번 데운 뒤 쟀으므로, 디스크에서 읽어야 하는 환경에서는 정확한 건수가 훨씬 느릴 수 있습니다.

## 7. 화면별로 무엇을 고를까

방법을 고르기 전에 "이 숫자를 보고 사용자가 무엇을 하나"를 먼저 물어보는 편이 좋습니다. 아무 행동도 하지 않는다면 빼는 것이 가장 빠릅니다.

| 화면 | 추천 | 이유 |
|---|---|---|
| 무한 스크롤, "더 보기" | 건수 없음, 한 건 더 읽기 | 다음 페이지가 있는지만 알면 된다 |
| 필터가 있는 관리자 목록 | 상한 건수 + 제한 시간 | 적을 때는 정확하고, 많을 때는 "1,000건 이상"이면 충분하다 |
| 대시보드의 "전체 약 300만 건" | `reltuples` 추정치 | 세지 않고 읽는다 |
| 상태별 탭의 배지 숫자 | 집계 테이블 또는 상한 건수 | 자주 읽히고 조건이 정해져 있다 |
| 정산, 감사, 내보내기 전 확인 | 정확한 `COUNT(*)` | 틀리면 안 된다. 화면과 분리해 실행한다 |
| 행이 적은 테이블·고객 | 정확한 `COUNT(*)` | 1,840건은 0.2ms였다. 바꿀 이유가 없다 |

첫 줄의 "한 건 더 읽기"는 [페이지네이션 글]({{ site.baseurl }}/2026/12/01/offset-keyset-pagination/)에서 다룬 방법입니다. 페이지 번호가 꼭 필요하다면 상한 건수와 잘 맞습니다. 상한이 1,000건이고 한 페이지가 20건이면 50페이지까지만 번호를 보여 주고, 그 뒤는 필터를 좁히도록 안내합니다.

처음 손댈 곳을 하나만 고르라면 **상한 건수**입니다. 새 테이블도 트리거도 필요 없고, 건수 쿼리만 바꾸면 필터 없는 목록에서는 가장 큰 고객의 화면도 나머지 고객과 비슷한 속도가 됩니다. 집계 테이블은 상한으로 부족하다는 것이 분명해진 뒤에 붙여도 늦지 않습니다.

## 마무리

- 전체 건수는 **맞는 행을 모두 읽어야** 나옵니다. 20건짜리 목록과 비용이 전혀 다릅니다.
- 추정치는 큰 숫자에 잘 맞지만, **드문 값과 서로 얽힌 조건**에서는 크게 틀립니다.
- 상한 건수는 맞는 행이 많을 때 빠릅니다. 드문 조건에는 **인덱스와 제한 시간**을 함께 씁니다.
- 집계 테이블은 정확하고 빠르지만 **모든 쓰기가 비용을 나눠 냅니다**. 슬롯과 문장 단위 트리거로 줄입니다.
- 응답에는 숫자와 함께 그 숫자가 **정확한지, 하한인지**를 담습니다.

## 참고 자료

- PostgreSQL 17 문서, [Aggregate Functions](https://www.postgresql.org/docs/17/functions-aggregate.html)
- PostgreSQL 17 문서, [pg_class 카탈로그](https://www.postgresql.org/docs/17/catalog-pg-class.html)
- PostgreSQL 17 문서, [Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/17/indexes-index-only-scans.html)
- PostgreSQL 17 문서, [Statistics Used by the Planner](https://www.postgresql.org/docs/17/planner-stats.html)
- PostgreSQL 17 문서, [ANALYZE](https://www.postgresql.org/docs/17/sql-analyze.html)
- PostgreSQL 17 문서, [CREATE TRIGGER](https://www.postgresql.org/docs/17/sql-createtrigger.html)
- PostgreSQL 17 문서, [TRUNCATE](https://www.postgresql.org/docs/17/sql-truncate.html)
- PostgreSQL 17 문서, [Explicit Locking](https://www.postgresql.org/docs/17/explicit-locking.html)
- PostgreSQL Wiki, [Slow Counting](https://wiki.postgresql.org/wiki/Slow_Counting)
- PostgreSQL Wiki, [Count estimate](https://wiki.postgresql.org/wiki/Count_estimate)
- Elastic, [Search your data: Track total hits (8.17)](https://www.elastic.co/guide/en/elasticsearch/reference/8.17/search-your-data.html)
- Stripe API Reference, [Search pagination](https://docs.stripe.com/api/pagination/search)
