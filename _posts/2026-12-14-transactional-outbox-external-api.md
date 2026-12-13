---
layout: post
title: '트랜잭션 안에서 외부 API 호출하면 생기는 일: 아웃박스 패턴으로 유령 메시지·유실 막기'
author : 효준
date: 2026-12-14 01:00
tags: [backend]
image: /files/covers/solid-state-logic.jpg
---

## 주문은 롤백됐는데 알림은 이미 나갔다

주문을 저장하면서 결제 승인, 알림 발송, 다른 서비스 통보 같은 외부 API를 함께 부르는 코드는 흔합니다. 가장 손쉬운 방법은 DB 트랜잭션 안에서 API를 부르고, 성공하면 커밋하는 것입니다. 실패하면 롤백되니 안전해 보입니다.

하지만 외부 API는 DB 트랜잭션에 묶이지 않습니다. API 호출이 성공한 뒤 커밋 직전에 서버가 죽으면 주문은 롤백되는데 알림은 이미 나갔습니다. 반대로 커밋한 뒤에 부르면, 그사이 서버가 죽을 때 알림이 영영 나가지 않습니다. 게다가 트랜잭션 안에서 API 응답을 기다리는 동안 DB 연결과 행 잠금도 계속 붙잡혀 있습니다.

이 글은 이 문제를 PostgreSQL과 Node.js로 직접 재현하고, **트랜잭션 아웃박스(transactional outbox) 패턴**으로 바꿨을 때 무엇이 달라지는지 측정합니다. 아웃박스가 해결하지 못하는 부분(중복 전송, 전달 지연)도 숫자로 확인합니다.

<!--more-->

글의 숫자는 이 Mac에서 Docker로 띄운 `public.ecr.aws/supabase/postgres:17.11.0.018` 이미지(PostgreSQL 17.11)와 Node.js v24로 측정한 **예제 결과이며 실제 서비스 수치가 아닙니다**. 외부 API는 같은 프로세스 안에 띄운 가짜 HTTP 서버로, 정해진 시간만큼 기다렸다가 응답하고 받은 요청을 모두 기록합니다. 서버가 죽는 상황은 DB 연결을 강제로 끊어서 흉내 냈습니다. 드라이버를 새로 설치하지 않으려고 PostgreSQL 프로토콜을 직접 구현한 작은 클라이언트를 썼습니다.

## 1. 왜 생기나: DB와 API는 한 트랜잭션이 아니다

DB 하나 안에서는 트랜잭션이 "전부 반영 또는 전부 취소"를 보장합니다. 그런데 외부 API 호출은 그 바깥에서 일어나는 일이라 DB가 롤백해도 되돌려지지 않습니다. 이렇게 DB와 다른 시스템에 따로 쓰는 것을 흔히 **이중 쓰기(dual write)** 문제라고 부릅니다.

microservices.io의 아웃박스 패턴 문서는 이 요구 사항을 이렇게 정리합니다. 트랜잭션이 커밋되면 메시지는 반드시 보내야 하고, 롤백되면 보내지 말아야 한다는 것입니다. 같은 문서는 DB와 메시지 브로커를 2단계 커밋(2PC)으로 묶는 것은 선택지가 아니라고 봅니다. AWS Prescriptive Guidance도 같은 문제를 다루며, DB는 갱신됐는데 알림이 실패하거나 그 반대가 되는 경우를 짚습니다.

여기에 성능 문제가 겹칩니다. PostgreSQL 문서에 따르면 행 잠금은 트랜잭션이 끝날 때 풀립니다. 트랜잭션 안에서 재고 행을 `UPDATE`한 뒤 외부 API를 기다리면, **API 응답 시간만큼 그 행을 아무도 수정하지 못합니다**. DB 연결도 그동안 풀에 돌아가지 못합니다.

아래 그림은 세 가지 방식에서 서버가 중간에 죽었을 때 어떤 결과가 남는지 보여 줍니다.

<img src="{{ site.baseurl }}/files/transactional-outbox-external-api/dual-write-failures.svg" alt="세 방식 비교 그림. 트랜잭션 안에서 호출하면 API 호출 뒤 커밋 전에 죽을 때 API는 받았는데 주문이 없는 유령 메시지가 남고, 커밋 뒤에 호출하면 커밋 뒤 호출 전에 죽을 때 주문은 있는데 API는 모르는 메시지 유실이 생기며, 아웃박스는 주문과 아웃박스 행을 한 트랜잭션에 넣어 커밋 전에 죽으면 둘 다 없어 어긋나지 않는다" style="max-width:100%;height:auto;">

## 2. 재현 1: 트랜잭션 안의 API 호출이 잠금을 얼마나 붙잡나

주문 하나는 재고 행 하나(`products.id = 1`)를 1 줄이고 `orders`에 한 줄을 넣습니다. 초당 30건씩 4초 동안 주문 120건을 보냈고, 커넥션 풀은 10개, 가짜 API는 100ms 뒤에 응답합니다. 세 방식을 세 번씩 돌렸습니다.

```js
await q(c, 'begin');
await q(c, 'update products set stock = stock - 1 where id = 1');   // 재고 행에 쓰기 잠금
const { data } = await q(c, 'insert into orders (product_id, qty) values (1, 1) returning id');
await api.call({ orderId: data[0][0] });                            // 잠금을 쥔 채로 100ms 대기
await q(c, 'commit');
```

| 방식 | 120건 처리 시간 | 주문 응답 p50 | 주문 응답 p99 | 트랜잭션 평균 길이 | 락 대기 세션 최대 |
|---|---|---|---|---|---|
| 트랜잭션 안에서 API 호출 | 12.5~15.9초 | 4,333~6,437ms | 8,749~12,047ms | 991~1,259ms | 9 |
| 커밋 뒤에 API 호출 | 4.1초 | 103~124ms | 108~236ms | 2~30ms | 0~3 |
| 아웃박스(API는 릴레이가 호출) | 4.0초 | 2~24ms | 9~245ms | 2.7~38.9ms | 0~3 |

트랜잭션 안에서 부르면 재고 행 잠금이 100ms씩 이어지므로 주문이 사실상 한 줄로 섭니다. 초당 30건이 들어오는데 120건을 12.5~15.9초에 걸쳐, 즉 초당 7.5~9.6건밖에 처리하지 못했습니다. 대기열이 쌓여 p99가 8.7~12.0초까지 늘었습니다. 락 대기 세션 수(`pg_stat_activity`의 `wait_event_type = 'Lock'`)는 풀 크기에서 잠금을 쥔 한 연결을 뺀 9까지 찼습니다. 풀이 이 상태면 재고와 상관없는 다른 쿼리도 연결을 얻지 못하고 기다리게 됩니다. 이 현상은 [커넥션 풀 고갈](/2026/11/29/connection-pool-exhaustion/) 글에서 자세히 다뤘습니다.

API 호출을 커밋 뒤로 빼거나 아웃박스로 바꾸면 처리 시간이 요청을 보낸 4초와 거의 같아졌습니다. 아웃박스와 커밋 뒤 호출의 p99가 실행마다 9~245ms로 크게 흔들렸는데, 트랜잭션 평균 길이가 2ms인 회차와 30~40ms인 회차가 섞여 있었습니다. 두 방식에서 같은 폭으로 흔들렸으므로 방식의 차이보다는 Docker Desktop 위 DB의 측정 잡음으로 봅니다.

## 3. 재현 2: 중간에 죽으면 무엇이 어긋나나

이번에는 주문 1,000건을 작업자 10개로 처리하면서 **주문마다 10% 확률로 서버가 죽는** 상황을 만들었습니다. 죽는 지점은 방식마다 가장 위험한 곳에 두었습니다. 트랜잭션 안 호출은 "API 호출 뒤, 커밋 전", 커밋 뒤 호출은 "커밋 뒤, API 호출 전"입니다. 연결을 강제로 끊으면 PostgreSQL은 열린 트랜잭션을 롤백합니다.

```js
// 트랜잭션 안에서 호출
await api.call({ key: orderId });
maybeCrash(0.1);              // API는 불렀는데 커밋 전에 죽음
await q(c, 'commit');

// 커밋 뒤에 호출
await q(c, 'commit');
maybeCrash(0.1);              // 커밋은 했는데 API를 부르기 전에 죽음
await api.call({ key: orderId });
```

끝난 뒤 DB의 `orders`와 가짜 API가 받은 기록을 비교했습니다. 세 번 돌린 결과입니다.

| 방식 | 죽은 횟수 | DB에 남은 주문 | API가 받은 주문 | 유령(API만 앎) | 유실(DB만 앎) |
|---|---|---|---|---|---|
| 트랜잭션 안에서 호출 | 98~104 | 896~902 | 1,000 | 98~104 | 0 |
| 커밋 뒤에 호출 | 81~106 | 1,000 | 894~919 | 0 | 81~106 |

죽은 횟수가 그대로 어긋난 건수가 됐습니다. 트랜잭션 안에서 부르면 **존재하지 않는 주문의 알림**이 나가고, 커밋 뒤에 부르면 **알림이 빠진 주문**이 남습니다. 어느 쪽이든 순서를 바꾸는 것만으로는 해결되지 않습니다.

### 타임아웃이 끼면 더 헷갈린다

API가 느려져서 트랜잭션이 오래 열려 있으면 DB 쪽 타임아웃이 먼저 세션을 끊을 수도 있습니다. PostgreSQL의 `idle_in_transaction_session_timeout`은 트랜잭션을 연 채로 클라이언트의 다음 쿼리를 기다리는 시간이 정해진 값을 넘으면 세션을 종료하는 설정이고, 기본값 0은 꺼짐입니다. 이 값을 500ms로 두고 API가 1초 걸리게 해 봤습니다.

```js
await q(c, "set idle_in_transaction_session_timeout = '500ms'");
await q(c, 'begin');
await q(c, 'insert into orders ... returning id');
await api.call({ key: orderId });     // 1초 걸리는 동안 DB가 세션을 끊는다
const r = await c.query('commit');    // 오류 25P03
```

결과는 `terminating connection due to idle-in-transaction timeout`(오류 코드 25P03)이었습니다. API는 요청을 받았고 주문은 DB에 없었습니다. 이 설정은 잠금을 오래 쥐는 세션을 정리하는 데는 쓸모가 있지만, 트랜잭션 안에서 외부 API를 부르는 코드에서는 **유령 메시지를 만드는 또 하나의 경로**가 됩니다. 실험에 쓴 PostgreSQL 17 이미지에는 트랜잭션 전체 길이를 제한하는 `transaction_timeout` 설정도 있었고, 기본값은 역시 0이었습니다.

## 4. 해결: 아웃박스 패턴

아웃박스 패턴의 핵심은 **외부로 보낼 메시지를 같은 DB의 테이블에 비즈니스 데이터와 같은 트랜잭션으로 저장하는 것**입니다. 실제 전송은 별도 프로세스(메시지 릴레이)가 나중에 합니다. 주문과 메시지가 같은 커밋에 묶이므로 "주문은 있는데 메시지는 없다"나 그 반대가 생기지 않습니다.

<img src="{{ site.baseurl }}/files/transactional-outbox-external-api/outbox-relay-flow.svg" alt="아웃박스 흐름 그림. PostgreSQL 안에서 주문 트랜잭션이 orders에 주문을, outbox에 event_id가 있는 이벤트를 함께 넣는다. DB 밖의 릴레이 프로세스가 sent_at이 비어 있는 행을 FOR UPDATE SKIP LOCKED LIMIT 20으로 폴링해 외부 API로 보내고, 보낸 뒤 sent_at을 기록한다. 기록 전에 죽으면 같은 이벤트를 다시 보내므로 외부 API는 event_id로 이미 처리했는지 확인해야 한다" style="max-width:100%;height:auto;">

### 아웃박스 테이블

```sql
create table outbox (
  id           bigserial primary key,
  event_id     uuid not null unique,     -- 받는 쪽이 중복을 거르는 키
  aggregate_id bigint not null,          -- 예: 주문 ID
  type         text not null,            -- 예: OrderPlaced
  payload      jsonb not null,
  sent_at      timestamptz               -- 릴레이가 보낸 시각, 아직이면 NULL
);
create index outbox_unsent on outbox (id) where sent_at is null;
```

보내지 않은 행만 빠르게 찾도록 부분 인덱스를 걸었습니다. CDC 도구인 Debezium의 Outbox Event Router 문서가 기본으로 기대하는 컬럼도 `id`, `aggregatetype`, `aggregateid`, `type`, `payload`로 비슷한 모양입니다.

### 주문 트랜잭션

```js
await q(c, 'begin');
const { data } = await q(c, 'insert into orders (product_id, qty) values (1, 1) returning id');
const orderId = data[0][0];
await q(c, `insert into outbox (event_id, aggregate_id, type, payload)
            values ('${randomUUID()}', ${orderId}, 'OrderPlaced', '{"orderId":${orderId}}')`);
await q(c, 'commit');            // 주문과 이벤트가 함께 저장되거나 함께 사라진다
```

예제라 SQL 문자열을 직접 이어 붙였지만, 실제 코드에서는 드라이버의 파라미터 바인딩을 써야 합니다.

### 릴레이: `FOR UPDATE SKIP LOCKED`로 나눠 가져가기

```js
await q(c, 'begin');
const { data } = await q(c, `select id, event_id, aggregate_id from outbox
  where sent_at is null order by id limit 20
  for update skip locked`);
for (const [id, eventId, orderId] of data) {
  await api.call({ key: orderId, eventId });
}
if (data.length) await q(c, `update outbox set sent_at = now() where id in (${data.map((r) => r[0]).join(',')})`);
await q(c, 'commit');
```

PostgreSQL 문서는 `SKIP LOCKED`를 쓰면 바로 잠글 수 없는 행은 건너뛴다고 설명합니다. 그래서 일반 조회에는 맞지 않지만, 여러 소비자가 큐 같은 테이블을 나눠 읽을 때 잠금 경쟁을 피하는 용도로 쓸 수 있다고 덧붙입니다. 릴레이 여러 개가 같은 행을 동시에 가져가지 않게 하는 것이 바로 이 용도입니다.

릴레이도 트랜잭션 안에서 API를 부르지만, 붙잡는 것은 아웃박스 행의 잠금과 릴레이 전용 연결뿐입니다. 주문 요청이 쓰는 재고 행이나 풀에는 영향이 없습니다.

### 같은 조건에서 다시 측정

주문 1,000건, 주문마다 10% 확률로 죽음, 릴레이 2개, 배치 20건, 보낼 것이 없으면 100ms 쉬는 조건입니다. 릴레이도 **이벤트 하나를 보낼 때마다 0.5% 확률로** `sent_at`을 기록하기 전에 죽게 했습니다.

| 방식 | 죽은 횟수(주문 / 릴레이) | DB에 남은 주문 | 유령 | 유실 | 중복 전송 |
|---|---|---|---|---|---|
| 아웃박스, 릴레이도 죽음 | 87~108 / 2~4 | 892~913 | 0 | 0 | 14~48 |
| 아웃박스, 릴레이는 안 죽음 | 99~114 / 0 | 886~901 | 0 | 0 | 0 |
| 아웃박스, `SKIP LOCKED` 없이 릴레이 2개 | 86~101 / 0 | 899~914 | 0 | 0 | 899~914 |

유령과 유실은 세 번 모두 0이었습니다. 주문이 롤백되면 이벤트도 함께 롤백되고, 커밋된 이벤트는 릴레이가 결국 보내기 때문입니다.

대신 **중복**이 생겼습니다. 릴레이가 이벤트를 보내고 `sent_at`을 기록하기 전에 죽으면, 그 배치는 다음 릴레이가 처음부터 다시 보냅니다. 릴레이가 2~4번 죽었을 때 중복이 14~48건 나온 것은, 죽은 배치에서 이미 보낸 이벤트 수만큼 다시 갔기 때문입니다. 배치가 클수록 한 번 죽을 때 중복도 늘어납니다.

`SKIP LOCKED`를 빼고 잠금 없이 조회하면 릴레이 두 개가 같은 행을 함께 읽어 **모든 이벤트가 정확히 두 번** 나갔습니다. 아무도 죽지 않았는데도 중복이 생긴 것입니다.

## 5. 받는 쪽은 반드시 멱등하게

microservices.io 문서는 릴레이가 같은 메시지를 두 번 이상 보낼 수 있으므로 소비자가 멱등해야 한다고 적고 있습니다. AWS 문서도 중복 메시지가 갈 수 있으니 처리한 메시지를 기록해 소비 서비스를 멱등하게 만들라고 권합니다. 아웃박스는 "최소 한 번(at-least-once)" 전달을 보장하는 장치이지, 정확히 한 번을 보장하지는 않습니다.

실험에서 API가 받은 요청을 중복 없이 세면(주문 하나에 이벤트 하나라 `event_id` 기준과 같습니다) 중복이 있던 회차도 DB의 주문 수와 정확히 같았습니다. 받는 쪽이 `event_id`를 고유 키로 저장하고 이미 있으면 건너뛰면 됩니다. 구현 방법은 [멱등성 키](/2026/12/04/idempotency-key-duplicate-payment/) 글과 [웹훅 중복·순서 역전 처리](/2026/12/05/webhook-duplicate-out-of-order/) 글에 정리했습니다.

```sql
-- 받는 쪽: 처리 기록과 실제 처리를 같은 트랜잭션에 넣는다
insert into processed_events (event_id) values ($1)
on conflict (event_id) do nothing;      -- 0행이면 이미 처리한 이벤트이므로 건너뛴다
```

외부 결제사처럼 받는 쪽을 내가 고칠 수 없다면, 그 API가 멱등성 키를 받는지 먼저 확인하고 `event_id`를 그 키로 넘깁니다.

## 6. 주의할 점과 한계

### 전달 지연: 릴레이 처리량이 주문 속도를 따라가야 한다

릴레이가 이벤트를 하나씩 순서대로 보내자, 주문 1,000건은 0.3~0.5초 만에 저장됐는데 전송이 끝나기까지 3.1~3.2초가 걸렸습니다. 주문 저장부터 API 도착까지의 지연은 p50 1,284~1,467ms, p99 2,647~2,863ms였습니다. 가짜 API가 5ms씩 걸리니 릴레이 하나가 순서대로 보낼 수 있는 양에 한계가 있었던 것입니다.

배치 안의 이벤트를 동시에 보내도록 바꾸자 같은 조건에서 지연이 p50 30~70ms, p99 52~116ms로 줄었고 전체 0.3~0.4초 만에 끝났습니다. 다만 동시에 보내면 배치 안의 순서는 보장되지 않습니다.

| 릴레이 전송 방식 | 지연 p50 | 지연 p99 | 전체 완료 |
|---|---|---|---|
| 하나씩 순서대로 | 1,284~1,467ms | 2,647~2,863ms | 3.1~3.2초 |
| 배치 안에서 동시에 | 30~70ms | 52~116ms | 0.3~0.4초 |

운영에서는 "보내지 않은 아웃박스 행 수"와 "가장 오래된 미전송 행의 나이"를 지표로 두고 알림을 거는 편이 좋습니다. 큐가 밀릴 때 다루는 방법은 [큐 백프레셔와 DLQ](/2026/12/06/queue-backpressure-dlq-redis-streams/) 글을 참고하세요.

### 순서

microservices.io는 애플리케이션이 저장한 순서대로 메시지를 보낼 수 있다는 점을 아웃박스의 장점으로 듭니다. 하지만 이 실험처럼 릴레이를 여러 개 두거나 배치를 동시에 보내면 전체 순서는 지켜지지 않습니다. 같은 주문의 이벤트 순서가 중요하다면 `aggregate_id`별로 한 릴레이가 맡게 나누거나, 받는 쪽이 버전·시각을 보고 오래된 이벤트를 버리게 해야 합니다. Debezium 문서도 `aggregateid`가 Kafka 파티션 안의 순서를 지키는 데 중요하다고 설명합니다.

### 아웃박스 테이블 정리

보낸 행을 지우지 않으면 테이블이 계속 커집니다. 주기적으로 오래된 `sent_at` 행을 지우거나, 날짜별 파티션을 두고 통째로 떼어 내는 방식을 씁니다. 릴레이를 폴링 대신 트랜잭션 로그를 읽는 방식(microservices.io의 Transaction log tailing, Debezium 같은 CDC 도구)으로 만들 수도 있습니다. 테이블을 주기적으로 조회하지 않는 대신 커넥터를 따로 운영해야 합니다. Debezium 문서는 아웃박스 테이블을 큐처럼 쓰고 행을 수정하지 않는다고 설명하며, 삭제 이벤트는 자동으로 걸러 낸다고 적고 있습니다.

### 실패한 이벤트

받는 쪽이 계속 오류를 돌려주면 그 이벤트가 앞을 막을 수 있습니다. 시도 횟수 컬럼을 두고 일정 횟수를 넘으면 실패 상태로 옮겨 따로 살펴보게 하고, 재시도 간격은 [지수 백오프와 지터](/2026/11/25/retry-backoff-jitter-budget/)로 흩습니다. 릴레이의 API 호출에도 [타임아웃](/2026/11/26/timeout-circuit-breaker-bulkhead/)을 반드시 겁니다.

### 실험의 한계

가짜 API는 항상 성공하고 응답 시간이 일정합니다. 서버가 죽는 상황은 연결을 끊어 흉내 냈을 뿐이고, 실제로 프로세스가 죽거나 네트워크가 끊길 때 생기는 다른 상태(응답을 못 받았지만 API는 처리한 경우 등)는 다루지 않았습니다. 그런 경우도 결국 재전송으로 이어지므로 받는 쪽 멱등 처리가 같은 답이 됩니다.

## 7. 어떤 방법을 고를까

| 상황 | 추천 |
|---|---|
| API 결과가 응답에 꼭 필요함(예: 결제 승인 결과를 바로 보여 줘야 함) | 트랜잭션 밖에서 먼저 호출하고 멱등성 키를 넘긴 뒤, 결과를 짧은 트랜잭션으로 저장 |
| 알림·통보처럼 나중에 보내도 됨 | 아웃박스 + 폴링 릴레이 |
| 이미 Kafka와 CDC를 운영 중 | 아웃박스 + CDC(예: Debezium Outbox Event Router) |
| 같은 엔터티의 이벤트 순서가 중요함 | `aggregate_id`별로 순서 유지, 받는 쪽 버전 확인 |
| 어떤 방법이든 | 받는 쪽은 `event_id`로 멱등 처리, 외부 API 호출을 DB 트랜잭션 안에 두지 않기 |

첫 줄처럼 결과를 바로 알아야 하는 호출은 아웃박스로 미룰 수 없습니다. 이때도 호출을 잠금을 쥔 트랜잭션 밖으로 빼고, 같은 요청을 다시 보내도 안전하도록 멱등성 키를 넘기는 것이 기본입니다.

## 마무리

- 외부 API 호출은 DB 트랜잭션과 함께 롤백되지 않습니다. 트랜잭션 안에서 부르면 **유령 메시지**, 커밋 뒤에 부르면 **메시지 유실**이 생기며, 예제에서는 죽은 횟수만큼 그대로 어긋났습니다.
- 트랜잭션 안에서 API를 기다리면 **행 잠금과 연결을 API 응답 시간만큼** 붙잡습니다. 예제에서 100ms API 하나로 주문 p99가 8.7~12.0초까지 늘었습니다.
- 아웃박스는 메시지를 **비즈니스 데이터와 같은 트랜잭션**으로 저장하고, 별도 릴레이가 보냅니다. 예제에서 유령·유실이 모두 0이었습니다.
- 릴레이는 같은 이벤트를 **두 번 이상 보낼 수 있습니다**. 받는 쪽은 `event_id`로 멱등 처리하고, 릴레이 여러 개는 `FOR UPDATE SKIP LOCKED`로 나눠 가져갑니다.
- 미전송 건수와 가장 오래된 미전송 이벤트의 나이를 지켜보고, 보낸 행은 주기적으로 정리합니다.

## 참고 자료

- Microservices.io (Chris Richardson), [Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- AWS Prescriptive Guidance, [Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- PostgreSQL Global Development Group, [SELECT (The Locking Clause)](https://www.postgresql.org/docs/current/sql-select.html)
- PostgreSQL Global Development Group, [Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- PostgreSQL Global Development Group, [Client Connection Defaults](https://www.postgresql.org/docs/current/runtime-config-client.html)
- Debezium, [Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
