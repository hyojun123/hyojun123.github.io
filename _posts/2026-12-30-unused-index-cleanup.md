---
layout: post
title: '안 쓰는 인덱스 지우기: PostgreSQL에서 후보를 찾고 쓰기 비용을 잰 뒤 안전하게 DROP하는 순서'
author : 효준
date: 2026-12-30 01:00
tags: [backend]
image: /files/covers/offcuts.jpg
---

## 만들기는 쉬운데 지우기는 무서운 인덱스

느린 쿼리가 나올 때마다 인덱스를 하나씩 더하다 보면, 몇 년 된 테이블에는 인덱스가 열 개 가까이 붙어 있곤 합니다. 만든 사람도, 만든 이유도 남아 있지 않습니다. 지우면 어디선가 조회가 느려질 것 같아 그대로 둡니다.

그런데 아무도 읽지 않는 인덱스도 **쓸 때마다 비용을 냅니다**. PostgreSQL 공식 문서도 인덱스는 테이블과 계속 맞춰야 하므로 데이터 변경 작업에 부담을 더하고, 거의 쓰지 않는 인덱스는 지우는 편이 좋다고 설명합니다. 이 글은 PostgreSQL 17에서 지울 후보를 찾고, 비용을 재고, 서비스를 멈추지 않고 지우는 순서를 정리합니다.

<!--more-->

글의 숫자는 노트북에서 Docker로 띄운 PostgreSQL 17.11(`public.ecr.aws/supabase/postgres:17.11.0.018` 이미지, `shared_buffers` 128MB)로 잰 **예제 결과이며, 실제 서비스의 수치가 아닙니다.** 주문 30만 건을 만들어 썼고, 조건을 맞추려고 이 테이블의 autovacuum은 꺼 두었습니다. 환경에 따라 값은 달라질 수 있습니다.

## 1. 왜 비용이 드나: 읽지 않아도 써야 한다

행을 하나 넣으면 테이블뿐 아니라 그 행이 해당되는 **모든 인덱스**에 항목이 들어갑니다. 인덱스가 9개면 넣을 곳도 9곳입니다. 이 변경은 WAL(변경 기록 로그)에도 남으니, 복제와 백업으로 흘러가는 양도 함께 늘어납니다.

`UPDATE`에는 비용이 하나 더 있습니다. PostgreSQL은 인덱스가 참조하는 열이 바뀌지 않고(BRIN 같은 요약 인덱스는 예외) 같은 페이지에 빈자리가 있으면, 인덱스를 건드리지 않는 HOT(Heap-Only Tuple) 업데이트를 합니다. 반대로 `updated_at`처럼 **매번 바뀌는 열에 인덱스를 걸면** 이 최적화가 통째로 사라집니다. 바뀌지 않은 다른 열의 인덱스에도 새 항목이 들어갑니다. HOT의 조건은 [복합 인덱스와 커버링 인덱스 글]({{ site.baseurl }}/2026/12/13/composite-index-column-order-covering/)에서도 다뤘습니다.

## 2. 예제 테이블: 인덱스 9개

주문 테이블에 흔히 쌓일 법한 인덱스를 붙였습니다.

```sql
-- 테이블을 만들 때 생기는 것: 기본 키 orders_pkey, 유니크 orders_order_no_key
CREATE INDEX orders_customer_created_idx  ON orders (customer_id, created_at);
CREATE INDEX orders_coupon_id_idx         ON orders (coupon_id);   -- coupons를 가리키는 외래 키 열
CREATE INDEX orders_customer_idx          ON orders (customer_id);
CREATE INDEX orders_customer_created_idx1 ON orders (customer_id, created_at);
CREATE INDEX orders_status_idx            ON orders (status);
CREATE INDEX orders_updated_at_idx        ON orders (updated_at);
CREATE INDEX orders_channel_idx           ON orders (channel);
```

그다음 사용 기록을 비우고 세 가지 조회를 300번씩 실행했습니다. 기본 키(`id`)로 한 건 찾기, 고객의 최근 주문 20건, 고객의 주문 수입니다. 주문 1,000건도 새로 넣었습니다.

## 3. 후보 찾기 1: 사용 기록 보기

`pg_stat_user_indexes`의 `idx_scan`은 그 인덱스로 시작한 스캔 횟수입니다. PostgreSQL 17에서는 마지막으로 쓴 시각인 `last_idx_scan`도 볼 수 있습니다. 다만 이 값만 보면 위험하니, 지우면 안 되는 이유가 있는지도 한 번에 조회합니다.

```sql
SELECT s.indexrelname AS index, s.idx_scan, s.last_idx_scan,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS size,
       (i.indisunique OR i.indisexclusion OR i.indisreplident) AS rule,
       EXISTS (SELECT 1 FROM pg_constraint c
               WHERE c.contype = 'f' AND c.conrelid = i.indrelid
                 AND c.conkey[1] = i.indkey[0]) AS fk,
       i.indisvalid AS valid
FROM pg_stat_user_indexes s JOIN pg_index i USING (indexrelid)
WHERE s.relname = 'orders'
ORDER BY s.idx_scan, pg_relation_size(s.indexrelid) DESC;
```

`rule`은 유니크·제외 제약이나 복제 식별에 쓰이는 인덱스인지, `fk`는 외래 키 열로 시작하는 인덱스인지를 뜻합니다. 결과는 이렇습니다.

| 인덱스 | idx_scan | 크기 | rule | fk |
|---|---|---|---|---|
| `orders_order_no_key` | 0 | 15MB | 예 | |
| `orders_customer_created_idx` | 0 | 9,264kB | | |
| `orders_updated_at_idx` | 0 | 6,624kB | | |
| `orders_customer_idx` | 0 | 2,488kB | | |
| `orders_status_idx` | 0 | 2,088kB | | |
| `orders_channel_idx` | 0 | 2,080kB | | |
| `orders_coupon_id_idx` | 0 | 2,080kB | | 예 |
| `orders_pkey` | 300 | 6,624kB | 예 | |
| `orders_customer_created_idx1` | 600 | 9,264kB | | |

아홉 개 중 일곱 개가 0입니다. 하지만 **일곱 개를 다 지우면 안 됩니다.** `orders_order_no_key`는 주문 번호가 겹치지 않게 지키는 유니크 인덱스입니다. 주문 1,000건을 넣는 동안 중복 검사를 했는데도 `idx_scan`은 0이었습니다. 조회에 쓰이지 않았다는 뜻일 뿐, 일을 안 했다는 뜻이 아닙니다.

`orders_customer_created_idx`가 0인 이유도 다릅니다. 똑같은 쌍둥이 인덱스가 있어서 플래너가 그중 하나만 골라 쓴 것입니다. 0이라고 적힌 쪽과 600이라고 적힌 쪽을 **둘 다** 지우면 고객별 조회가 갈 곳을 잃습니다.

## 4. 후보 찾기 2: 겹치는 인덱스 보기

사용 기록만으로는 겹치는 인덱스를 다 찾을 수 없습니다. 겹치는 두 인덱스가 모두 조금씩 쓰이면 양쪽 다 0이 아니기 때문입니다. 그래서 **정의**를 비교합니다. 한 인덱스의 열이 다른 인덱스의 앞부분과 순서까지 같다면 후보입니다.

```sql
SELECT a.indexrelid::regclass AS candidate, b.indexrelid::regclass AS covered_by,
       a.indkey::text = b.indkey::text AS same
FROM pg_index a JOIN pg_index b
  ON a.indrelid = b.indrelid AND a.indexrelid <> b.indexrelid
 AND (b.indkey::text || ' ')       LIKE (a.indkey::text || ' %')
 AND (b.indclass::text || ' ')     LIKE (a.indclass::text || ' %')
 AND (b.indcollation::text || ' ') LIKE (a.indcollation::text || ' %')
 AND (b.indoption::text || ' ')    LIKE (a.indoption::text || ' %')
JOIN pg_class ca ON ca.oid = a.indexrelid
JOIN pg_class cb ON cb.oid = b.indexrelid AND cb.relam = ca.relam
WHERE a.indrelid = 'orders'::regclass
  AND NOT a.indisunique
  AND a.indpred IS NULL AND b.indpred IS NULL      -- 부분 인덱스는 따로 본다
  AND a.indexprs IS NULL AND b.indexprs IS NULL    -- 식 인덱스도 따로 본다
  AND b.indisvalid
ORDER BY 1, 2;
```

| candidate | covered_by | same |
|---|---|---|
| `orders_customer_created_idx` | `orders_customer_created_idx1` | 예 |
| `orders_customer_idx` | `orders_customer_created_idx` | |
| `orders_customer_idx` | `orders_customer_created_idx1` | |
| `orders_customer_created_idx1` | `orders_customer_created_idx` | 예 |

`same`이 '예'인 쌍은 서로를 대신하므로 하나만 남깁니다. `orders_customer_idx`는 `(customer_id, created_at)`의 앞부분이라 `customer_id`만으로 찾는 조회를 복합 인덱스가 대신할 수 있습니다. 거꾸로 `(created_at)` 인덱스가 있었다면 후보가 아닙니다. B-tree 복합 인덱스는 앞쪽 열에 조건이 있을 때 가장 효율적이기 때문입니다.

실제로 고객의 주문 수를 세는 쿼리는 `orders_customer_idx`와 쌍둥이 하나를 지우기 전후 모두 복합 인덱스로 Index Only Scan을 했고, 읽은 버퍼도 7개로 같았습니다. 다만 이 예제에서는 지우기 전에도 플래너가 복합 인덱스를 고르고 있었습니다. 작은 단일 열 인덱스가 활발히 쓰이던 테이블이라면, 더 큰 복합 인덱스로 옮겨 갈 때 읽는 양이 늘 수 있으니 전후 실행 계획을 비교해 보세요.

## 5. 얼마나 아끼나: 쓰기 비용 재기

후보 다섯 개를 뺀 4개짜리 테이블과 원래의 9개짜리 테이블에 같은 일을 시켰습니다. 주문 5만 건을 한 번에 넣고, 전체에 고르게 흩어진 3만 건의 `status`와 `updated_at`을 바꿨습니다. 매번 테이블을 새로 만들었습니다.

| 항목 | 인덱스 9개 | 인덱스 4개 |
|---|---|---|
| 인덱스 전체 크기 | 54MB | 32MB |
| INSERT 5만 건 시간 (6회) | 529~811ms | 282~316ms |
| INSERT 5만 건 WAL | 75.5MB | 43.8MB |

읽히지 않던 인덱스 다섯 개를 빼자 INSERT의 WAL이 42% 줄었습니다. 시간은 회차마다 흔들렸지만 두 범위가 겹치지는 않았습니다.

`UPDATE`는 테이블 페이지에 빈자리를 얼마나 남기는지(`fillfactor`)에 따라 크게 달랐습니다. 조건마다 3번씩 쟀습니다.

| fillfactor | 인덱스 | HOT 업데이트 | UPDATE 3만 건 시간 | WAL |
|---|---|---|---|---|
| 100 (기본값) | 9개 | 0건 | 397~595ms | 96.3MB |
| 100 (기본값) | 4개 | 0건 | 256~308ms | 72.9MB |
| 90 | 9개 | 0건 | 447~487ms | 96.3MB |
| 90 | 4개 | 30,000건 | 55~65ms | 35.5MB |

기본값 100에서는 인덱스를 줄여도 HOT이 0건이었습니다. 페이지가 꽉 차 있어 새 버전을 같은 페이지에 넣을 수 없었기 때문입니다. 반대로 `fillfactor`만 90으로 낮추고 `status`·`updated_at` 인덱스를 남겨도 역시 0건이었습니다. **두 조건이 함께 맞아야** HOT이 됩니다.

이 실험은 빈틈없이 채운 새 테이블을 한 번 고친 결과입니다. 실제 테이블은 앞선 수정과 정리로 빈자리가 생기므로 기본값에서도 HOT이 일부 일어날 수 있습니다. `pg_stat_user_tables`의 `n_tup_upd`와 `n_tup_hot_upd`로 비율을 먼저 확인하세요. 또 WAL은 측정 직전에 체크포인트를 실행해서 잰 값이라, 체크포인트 뒤 처음 바뀐 페이지를 통째로 적는 양까지 들어 있습니다.

## 6. idx_scan이 0이어도 바로 지우면 안 되는 경우

지우기 전에 확인할 것을 순서로 그리면 이렇습니다.

<img src="{{ site.baseurl }}/files/unused-index-cleanup/drop-index-checks.svg" alt="인덱스를 지우기 전 확인 순서. 첫째, 기본 키나 유니크 같은 규칙을 지키면 남긴다. 둘째, 외래 키 열의 인덱스면 남기는 쪽을 기본으로 한다. 셋째, 사용 기록이 충분히 오래 쌓이지 않았으면 더 지켜본다. 모두 통과하면 정의를 저장하고 DROP INDEX CONCURRENTLY로 하나씩 지운 뒤 invalid 여부와 조회 지연을 확인한다." style="max-width:100%;height:auto;">

### 외래 키 열의 인덱스

`orders_coupon_id_idx`는 조회에 한 번도 쓰이지 않았습니다. 그런데 쿠폰 한 건을 지우면 PostgreSQL은 그 쿠폰을 쓰는 주문이 있는지 `orders`에서 찾아야 합니다. 주문에 쓰인 적 없는 쿠폰을 한 건씩 지우며 `EXPLAIN ANALYZE`에 나오는 외래 키 확인 시간을 쟀습니다.

| `orders_coupon_id_idx` | 외래 키 확인 시간 (3회) |
|---|---|
| 있음 | 0.2~1.0ms |
| 없음 | 9.7~12.2ms |

30만 건에서 한 건을 지울 때의 차이입니다. 쿠폰을 여러 건 지우면 이 확인이 건마다 되풀이되고, 주문이 많을수록 한 번에 훑는 양도 늘어납니다. 부모 행을 지우는 일이 드물수록 사용 기록은 0에 가깝게 보이니, 외래 키 열의 인덱스는 **남기는 쪽을 기본**으로 두는 편이 안전합니다.

### 사용 기록이 지워진 경우

`idx_scan`은 마지막으로 초기화된 뒤의 누적값입니다. 공식 문서에 따르면 정상 종료하면 기록이 저장되지만, 서버가 비정상 종료했거나 베이스 백업·시점 복구로 시작했다면 모든 통계가 초기화됩니다. 컨테이너를 두 가지 방법으로 껐다 켜 보았습니다.

| 시점 | `orders_pkey`의 idx_scan | `pg_stat_database.stats_reset` |
|---|---|---|
| 종료 전 | 343 | 초기화한 시각 |
| `docker stop` 후 다시 시작 | 343 | 그대로 |
| `docker kill` 후 다시 시작 | **0** | **NULL** |

강제 종료 뒤에는 방금까지 쓰던 기본 키 인덱스까지 0이 되었습니다. 게다가 `stats_reset`이 NULL이라, 이 값만 봐서는 언제부터 쌓인 기록인지 알 수 없습니다. 그러니 한 번 조회한 값을 믿지 말고, `idx_scan`을 **매일 따로 저장해 늘어나는지** 보는 방법을 권합니다. 서버가 언제 시작했는지는 `pg_postmaster_start_time()`으로 함께 확인합니다.

### 가끔만, 또는 다른 곳에서 쓰는 경우

GitLab의 개발 문서는 인덱스가 안 쓰이는 것처럼 보이는 이유로 주기적으로 도는 크론 작업과, 데이터가 적어 순차 스캔이 먼저 선택되는 테이블을 듭니다. 자기네 서비스의 인덱스는 최소 6개월 치 사용 기록을 모든 DB 인스턴스에 걸쳐 확인하라고 안내합니다. 월말 정산이나 분기 보고서가 있다면 그 주기가 최소한 한 번은 지나야 합니다.

읽기 복제본도 빠뜨리기 쉽습니다. 통계는 서버마다 따로 쌓이므로, 복제본에서만 도는 통계 쿼리가 쓰는 인덱스는 주 서버에서 0으로 보입니다. 인덱스는 주 서버에서 지우면 복제본에서도 사라지니, **모든 서버의 기록**을 합쳐 봐야 합니다.

## 7. 지우기: DROP INDEX가 조회까지 멈추는 순간

`DROP INDEX`는 테이블에 `ACCESS EXCLUSIVE` 락을 겁니다. 지우는 일은 금방 끝나도, 먼저 시작한 트랜잭션이 테이블을 쓰고 있으면 기다려야 합니다. 그리고 그 뒤에 온 조회는 **기다리는 DROP 뒤에 줄을 섭니다**.

`orders`를 한 번 읽고 5초 동안 열려 있는 트랜잭션을 만든 뒤, 1초쯤 지나 인덱스를 지웠습니다. 그 사이 다른 세션은 기본 키로 한 건을 찾는 조회를 20번 했습니다. 두 번 반복한 결과입니다.

| 방법 | DROP이 끝나기까지 | 다른 조회의 최대 응답 시간 |
|---|---|---|
| `DROP INDEX` | 4.1초 | 약 3,485ms |
| `DROP INDEX CONCURRENTLY` | 4.1초 | 1.0~1.2ms |

지우는 데 걸린 시간은 같지만, `CONCURRENTLY`는 기다리는 동안 다른 조회를 막지 않았습니다. 락 대기열이 생기는 원리는 [무중단 스키마 변경 글]({{ site.baseurl }}/2026/12/03/zero-downtime-schema-migration-expand-contract/)에서 자세히 다뤘습니다.

공식 문서에 적힌 제약도 알아 두어야 합니다.

- 한 번에 인덱스 하나만 지울 수 있고 `CASCADE`는 쓸 수 없습니다. 그래서 유니크·기본 키 제약을 받치는 인덱스는 이 방법으로 지울 수 없습니다.
- 트랜잭션 블록 안에서 실행할 수 없습니다. 마이그레이션 도구가 파일마다 트랜잭션을 여는 설정이라면 이 파일만 꺼야 합니다.
- 파티션 테이블의 인덱스에는 쓸 수 없습니다.

### 중간에 끊기면 invalid 인덱스가 남는다

같은 상황에서 `lock_timeout`을 1초로 걸고 `DROP INDEX CONCURRENTLY`를 실행했더니 시간 초과로 실패했습니다. 이때 인덱스는 원래대로 돌아오지 않고 `indisvalid = false`, `indisready = true` 상태로 남았습니다.

공식 문서의 설명대로라면 이 상태는 **조회에는 쓸 수 없지만 INSERT와 UPDATE 때는 계속 갱신해야 하는** 인덱스입니다. 지우려다가 비용만 내는 인덱스를 남긴 셈입니다. 같은 명령을 다시 실행하니 정상적으로 사라졌습니다. 작업 뒤에는 남은 것이 없는지 확인하세요.

```sql
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
```

## 8. 안전하게 지우는 순서

지금까지의 내용을 작업 순서로 묶으면 다음과 같습니다.

```sql
-- 1. 되돌릴 수 있게 정의를 저장한다
SELECT pg_get_indexdef('orders_updated_at_idx'::regclass);

-- 2. 오래 열린 트랜잭션이 없는지 본다
SELECT pid, state, xact_start, left(query, 60)
FROM pg_stat_activity WHERE xact_start < now() - interval '1 minute';

-- 3. 하나만 지운다
DROP INDEX CONCURRENTLY orders_updated_at_idx;

-- 4. 문제가 생기면 저장한 정의에 CONCURRENTLY를 붙여 되살린다
CREATE INDEX CONCURRENTLY orders_updated_at_idx ON public.orders USING btree (updated_at);
```

하나를 지운 뒤에는 바로 다음 것으로 넘어가지 말고, 조회 지연과 순차 스캔 횟수(`pg_stat_user_tables.seq_scan`)를 지켜봅니다. 여러 개를 한꺼번에 지우면 문제가 생겼을 때 어느 인덱스 때문인지 가려내기 어렵습니다. 느려진 쿼리를 찾는 방법은 [슬로우 쿼리 고치는 순서]({{ site.baseurl }}/2026/12/12/slow-query-explain-analyze-index/)에 정리해 두었습니다.

되살리는 시간도 미리 가늠해야 합니다. 예제에서는 2MB짜리 인덱스를 다시 만드는 데 0.12초면 충분했지만, 큰 테이블에서는 그동안 느린 조회를 견뎌야 합니다. 크기가 큰 인덱스일수록 관찰 기간을 길게 잡고, 요청이 적은 시간에 지우는 편이 좋습니다.

## 9. 주의할 점과 한계

- 겹치는 인덱스 쿼리는 부분 인덱스와 식 인덱스를 빼고, `INCLUDE` 열과 일반 열도 구분하지 않습니다. 결과는 **후보 목록**이니 지우기 전에 `pg_get_indexdef`로 두 정의를 직접 비교하세요.
- 외래 키 확인 쿼리는 외래 키의 첫 열만 봅니다. 여러 열로 된 외래 키가 있다면 따로 살펴야 합니다.
- INSERT 5만 건을 문장 하나로 넣은 결과라, 한 건씩 커밋하는 서비스에서는 줄어드는 비율이 다릅니다. 커밋 비용이 큰 비중을 차지하기 때문입니다.
- 쓰기가 거의 없는 테이블이라면 인덱스를 지워 얻는 이득이 작습니다. 위험을 감수할 만큼 크기나 쓰기량이 되는 것부터 고르세요.

## 10. 어떻게 판단할까

| 상황 | 판단 |
|---|---|
| 정의가 똑같은 인덱스가 둘 | 하나를 지운다. 가장 먼저 할 만한 일 |
| 다른 복합 인덱스의 앞부분과 같음 | 실행 계획을 비교하고 지운다 |
| 자주 바뀌는 열의 인덱스이고 idx_scan이 계속 0 | 효과가 크니 우선 검토한다. HOT 비율도 함께 본다 |
| 유니크·기본 키 인덱스인데 idx_scan이 0 | 남긴다 |
| 외래 키 열의 인덱스인데 idx_scan이 0 | 부모 행을 지우거나 키를 바꿀 일이 없을 때만 검토한다 |
| 최근에 비정상 종료나 복구가 있었음 | 기록을 다시 쌓은 뒤 판단한다 |

## 마무리

- 읽히지 않는 인덱스도 쓰기마다 비용을 냅니다. 예제에서는 9개를 4개로 줄이자 INSERT의 WAL이 **75.5MB에서 43.8MB**로 줄었습니다.
- `idx_scan = 0`은 "조회에 안 쓰였다"는 뜻입니다. 유니크 검사처럼 **다른 일을 하는 인덱스**도 0으로 보입니다.
- 사용 기록은 비정상 종료로 사라질 수 있고 서버마다 따로 쌓입니다. **매일 저장해 추이**로 판단합니다.
- 정의를 저장하고, `DROP INDEX CONCURRENTLY`로 **하나씩** 지우고, invalid로 남지 않았는지 확인합니다.
- HOT 업데이트까지 살리려면 자주 바뀌는 열의 인덱스와 `fillfactor`를 함께 봐야 합니다.

## 참고 자료

- PostgreSQL 17 문서, [Introduction (Indexes)](https://www.postgresql.org/docs/17/indexes-intro.html)
- PostgreSQL 17 문서, [The Cumulative Statistics System](https://www.postgresql.org/docs/17/monitoring-stats.html)
- PostgreSQL 17 문서, [Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/17/storage-hot.html)
- PostgreSQL 17 문서, [Multicolumn Indexes](https://www.postgresql.org/docs/17/indexes-multicolumn.html)
- PostgreSQL 17 문서, [DROP INDEX](https://www.postgresql.org/docs/17/sql-dropindex.html)
- PostgreSQL 17 문서, [pg_index 카탈로그](https://www.postgresql.org/docs/17/catalog-pg-index.html)
- PostgreSQL 17 문서, [Constraints](https://www.postgresql.org/docs/17/ddl-constraints.html)
- GitLab Docs, [Adding Database Indexes](https://docs.gitlab.com/development/database/adding_database_indexes/)
