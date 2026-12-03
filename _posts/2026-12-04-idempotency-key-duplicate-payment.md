---
layout: post
title: '멱등성 키(Idempotency-Key): 결제 버튼을 두 번 눌러도 한 번만 결제되게 만드는 법'
author : 효준
date: 2026-12-04 01:00
tags: [backend]
image: /files/covers/openapi.png
---

## 결제가 두 번 됐다는 문의는 왜 생길까

사용자가 결제 버튼을 누른 뒤 화면이 멈춘 것 같아 한 번 더 누릅니다. 모바일 앱은 응답이 늦자 같은 요청을 자동으로 다시 보냅니다. 서버 입장에서는 둘 다 정상적인 "결제해 주세요" 요청이라 둘 다 처리하고, 고객 카드에서는 돈이 두 번 빠져나갑니다.

[재시도 글](/2026/11/25/retry-backoff-jitter-budget/)에서 결제·주문처럼 부작용이 있는 호출은 **멱등성을 보장한 뒤에만** 재시도하라고 했습니다. 이 글은 그 "멱등성 보장"을 실제로 어떻게 만드는지 다룹니다. 클라이언트가 요청마다 고유한 **멱등성 키(idempotency key)**를 붙이고, 서버는 같은 키의 요청을 한 번만 처리하고 결과를 다시 돌려주는 방식입니다.

Node.js와 Redis, PostgreSQL로 중복 결제를 직접 재현하고, 흔히 쓰는 "먼저 조회하고 없으면 처리" 방식이 왜 부족한지, 키를 원자적으로 선점하면 어떻게 달라지는지 같은 조건으로 측정했습니다.

<!--more-->

글의 숫자는 노트북에서 Docker로 띄운 Redis 7.4(`redis:7`)와 PostgreSQL 17.11(`public.ecr.aws/supabase/postgres:17.11.0.018`)로 측정한 예제 결과입니다. 결제 대행사(PG) 호출은 **300ms 뒤 성공하는 가짜 함수**로 대신했고, 실제 결제는 일어나지 않습니다. 실제 서비스의 수치가 아니며, 환경에 따라 달라질 수 있습니다.

## 1. 왜 같은 결제가 두 번 처리되나

HTTP 표준(RFC 9110)은 같은 요청을 여러 번 보내도 서버에 의도한 효과가 한 번 보낸 것과 같은 메서드를 멱등(idempotent)하다고 정의합니다. 표준 메서드 중에서는 PUT, DELETE와 GET 같은 안전한 메서드가 멱등합니다. 결제 생성에 주로 쓰는 POST는 이 목록에 없고, RFC 9110은 멱등하지 않은 메서드의 요청을 클라이언트가 자동으로 재시도하면 안 된다고(SHOULD NOT) 적고 있습니다.

문제는 클라이언트가 **요청이 처리됐는지 알 수 없는 순간**이 반드시 생긴다는 점입니다. 타임아웃은 "서버가 처리하지 않았다"는 뜻이 아니라 "응답을 받지 못했다"는 뜻일 뿐입니다. 서버는 이미 결제를 끝냈는데 응답이 네트워크에서 사라졌을 수도 있습니다.

그래서 해결은 서버 쪽에 있어야 합니다. 클라이언트는 "이건 아까 그 요청이다"라는 표시를 붙이고, 서버는 그 표시를 보고 중복을 걸러 냅니다. AWS Builders' Library의 멱등 API 글은 이 표시를 호출자가 넣는 고유한 클라이언트 요청 식별자라고 부르고, EC2 API에서는 `ClientToken`이라는 이름으로 쓴다고 설명합니다.

### 멱등성 키 헤더의 표준화 현황

IETF httpapi 워킹 그룹은 이 방식을 `Idempotency-Key` HTTP 헤더로 표준화하는 문서를 만들고 있습니다. 2026-11-21에 나온 09판도 아직 **인터넷 초안(Internet-Draft)**이라 RFC는 아닙니다. 다만 초안의 권장 사항은 구현 기준으로 삼기에 좋습니다.

| 상황 | 초안의 권장 응답 |
|---|---|
| 멱등성 키가 필요한 작업에 키가 없음 | 400 Bad Request |
| 같은 키로 처음과 다른 요청 본문이 옴 | 422 |
| 처음 요청이 아직 처리 중인데 같은 키로 또 옴 | 409 Conflict |

키 값으로는 UUID 같은 무작위 식별자를 권장하고, 키를 언제 지울지(만료 정책)는 서버가 정해서 문서에 밝히라고 합니다. Stripe 결제 API도 같은 이름의 헤더를 쓰는데, 키는 최대 255자이고 V4 UUID처럼 충돌하지 않을 만큼 무작위한 문자열을 권한다고 문서에 적혀 있습니다.

## 2. 재현: 결제 200건에 같은 요청이 두 번씩

Node.js로 결제 API 서버를 띄우고 세 가지 상황을 만들었습니다.

- **더블 클릭:** 주문 200건마다 같은 키로 요청 2개를 동시에(0ms 간격), 또는 100ms 간격으로 보냅니다.
- **타임아웃 재시도:** 클라이언트 타임아웃을 200ms로 두고, 타임아웃이 나면 같은 키로 최대 6번 다시 보냅니다. 가짜 PG가 300ms 걸리므로 첫 시도는 반드시 타임아웃이 납니다.
- **키 재사용:** 같은 키로 15,000원 결제 뒤 99,000원 결제를 보냅니다.

서버의 결제 처리 방식은 세 가지로 바꿔 가며 같은 조건에서 세 번씩 돌렸습니다.

| 방법 | 더블 클릭(동시) 결제 횟수 | 더블 클릭(100ms 간격) | 타임아웃 재시도 | 같은 키, 다른 금액 |
|---|---|---|---|---|
| 대비 없음 | 400회 / 주문 200건 | 400회 | 1,352~1,396회 | 두 번 다 결제(201, 201) |
| 방법 1: 조회 후 처리 | 400회 | 400회 | 400~578회 | 첫 결과를 그냥 돌려줌(201, 200) |
| 방법 2: 키 원자적 선점 | **200회** | **200회** | **200회** | **422로 거부** |

대비가 없으면 주문마다 정확히 두 번씩 결제됐습니다. 타임아웃 재시도에서는 상황이 훨씬 나빠서, 주문 하나에 평균 7번 가까이 결제됐습니다. 클라이언트는 매번 타임아웃만 보고 "결제가 안 됐다"고 판단했지만, 서버는 그 요청을 모두 끝까지 처리했기 때문입니다.

## 3. 방법 1: 먼저 조회하고 없으면 처리하기

가장 먼저 떠오르는 구현은 키로 저장된 결과가 있는지 보고, 없으면 결제한 뒤 결과를 저장하는 것입니다.

```js
async function handleCheckThenAct(key, body) {
  const saved = await redis.get(`idem1:${key}`);
  if (saved) return { status: 200, body: JSON.parse(saved), replay: true };
  const result = await chargeGateway(body.orderId, body.amount);   // 300ms
  await redis.set(`idem1:${key}`, JSON.stringify(result), { EX: 86400 });
  return { status: 201, body: result };
}
```

이 코드는 결제가 **끝난 뒤에** 들어온 재요청만 막습니다. 결과를 저장하기 전, 결제가 진행 중인 300ms 동안 들어온 요청은 저장된 값을 찾지 못하고 다시 결제합니다. 그래서 더블 클릭은 0ms든 100ms든 하나도 막지 못했습니다.

타임아웃 재시도에서는 400~578회로 대비 없음보다 줄었습니다. 두 번째 시도는 첫 결제가 끝나기 전에 도착해 또 결제했고, 세 번째 시도부터는 저장된 결과를 받았기 때문입니다. 실행마다 숫자가 흔들린 것은 재시도 시점이 첫 결제 완료 시점과 얼마나 겹치는지가 매번 달랐기 때문입니다. 같은 키에 다른 금액이 와도 첫 결과를 조용히 돌려줘서, 클라이언트는 99,000원이 결제된 줄 알게 됩니다.

[재고 동시성 글](/2026/12/02/inventory-oversell-lock-conditional-update/)에서 본 것과 같은 문제입니다. "확인"과 "행동" 사이에 틈이 있으면, 그 틈에 다른 요청이 끼어듭니다.

## 4. 방법 2: Redis `SET NX`로 키를 먼저 선점하기

틈을 없애려면 결제하기 **전에** 키를 원자적으로 차지해야 합니다. Redis `SET`의 `NX` 옵션은 키가 없을 때만 값을 저장하고, `EX`는 만료 시간을 초 단위로 정합니다. 한 명령으로 확인과 저장이 함께 일어나므로, 같은 키로 동시에 들어온 요청 중 하나만 성공합니다.

```js
const fingerprint = (body) =>
  createHash('sha256').update(JSON.stringify({ orderId: body.orderId, amount: body.amount })).digest('hex');

async function handleAtomic(key, body) {
  const fp = fingerprint(body);
  const rk = `idem2:${key}`;
  const claimed = await redis.set(rk, JSON.stringify({ state: 'processing', fp }), { NX: true, EX: 60 });
  if (!claimed) {
    const rec = JSON.parse((await redis.get(rk)) || 'null');
    if (!rec) return { status: 409, body: { error: 'retry' } };
    if (rec.fp !== fp) return { status: 422, body: { error: 'key reused with different payload' } };
    if (rec.state === 'processing') return { status: 409, body: { error: 'in progress' } };
    return { status: rec.status, body: rec.body, replay: true };   // 저장된 응답을 그대로
  }
  let result;
  try {
    result = await chargeGateway(body.orderId, body.amount);
  } catch (e) {
    await redis.del(rk);          // 결제 전에 실패했으면 다시 시도할 수 있게 지운다
    throw e;
  }
  await redis.set(rk, JSON.stringify({ state: 'done', fp, status: 201, body: result }), { EX: 86400 });
  return { status: 201, body: result };
}
```

핵심은 세 가지입니다.

- **처리 중 상태를 먼저 기록:** 키를 차지한 요청만 결제합니다. 늦게 온 요청은 409를 받고, 클라이언트는 잠시 뒤 같은 키로 다시 묻습니다.
- **요청 지문(fingerprint) 비교:** 결제에 영향을 주는 값(주문 번호, 금액)의 해시를 함께 저장합니다. IETF 초안도 요청 본문의 지문을 계산해 비교할 수 있다고(MAY) 설명합니다. 지문이 다르면 422로 거부합니다.
- **완료된 응답을 저장해 재사용:** 상태 코드와 본문을 함께 저장하고, 재요청에는 같은 응답을 돌려줍니다. Stripe 문서도 API v1 기준으로 첫 요청의 상태 코드와 본문을 저장하고, 같은 키의 재시도에는 500 오류까지 포함해 저장된 응답을 돌려준다고 설명합니다.

결과는 세 상황 모두 주문당 정확히 1회 결제였습니다. 더블 클릭의 두 번째 요청은 모두 409를 받았고, 타임아웃 재시도는 409를 몇 번 받은 뒤 결국 저장된 201 응답을 받았습니다.

| 측정(요청 30건씩, 중앙값) | 대비 없음 | 방법 1 | 방법 2 |
|---|---|---|---|
| 첫 요청 응답 시간 | 307~311ms | 316~319ms | 310~314ms |
| 같은 키 재요청 응답 시간 | 해당 없음 | 2.8~5.4ms | 4.6~6.5ms |

키를 선점하고 결과를 저장하는 비용은 Redis 왕복 몇 번이라, 300ms짜리 결제 처리에 비하면 눈에 띄지 않았습니다. 재요청은 결제를 다시 하지 않으므로 몇 ms 안에 끝났습니다.

### 409를 받은 클라이언트는 어떻게 해야 하나

409는 "실패"가 아니라 "아직 처리 중"입니다. 클라이언트는 사용자에게 오류를 보여 주지 말고, 같은 키로 잠시 뒤 다시 물어야 합니다. 예제 클라이언트는 409를 받으면 150ms 쉬고 다시 보냈습니다.

```js
if (r.status === 409 && attempt < retries) { await sleep(150); continue; }
```

키는 **사용자의 의도 하나**마다 한 번 만듭니다. 결제 화면을 열 때 만들어 두고, 버튼을 몇 번 누르든 같은 키를 씁니다. 버튼을 누를 때마다 새 키를 만들면 서버는 서로 다른 결제로 봅니다.

## 5. 방법 2의 빈틈: 결제 후 결과 저장 전에 서버가 죽으면

방법 2에도 약점이 있습니다. 결제는 끝났는데 `done`을 저장하기 전에 서버 프로세스가 죽으면, Redis에는 `processing` 상태가 남습니다. 이 상태가 만료되면 다음 재시도는 키를 새로 차지하고 **다시 결제합니다.**

처리 중 표시의 만료를 2초로 줄이고, 첫 요청에서 결제 직후 서버가 죽은 것처럼 만들어 확인했습니다.

| 시점 | 응답 | 누적 결제 |
|---|---|---|
| 첫 요청(결제 후 결과 저장 전에 중단) | 500 | 1회 |
| 바로 재시도 | 409(처리 중) | 1회 |
| 2.5초 뒤 재시도(처리 중 표시 만료) | 201 | **2회** |

만료를 길게 잡으면 이런 사고는 줄지만, 대신 서버가 죽은 주문은 만료될 때까지 409만 받고 진행되지 않습니다. 결국 "결제 기록"과 "멱등성 키 기록"이 서로 다른 저장소에 따로 쓰이는 한, 그 사이의 틈은 남습니다.

AWS 글이 이 부분을 짚습니다. 요청 식별자와 그 결과(리소스 생성)는 원자성·일관성·격리성·지속성(ACID)을 갖춘 하나의 작업으로 기록해야 한다는 것입니다.

## 6. 방법 3: 같은 DB 트랜잭션에 키와 결제 기록을 함께

결제 기록이 PostgreSQL에 있다면, 멱등성 키도 같은 DB에 두고 **한 트랜잭션으로** 쓰면 됩니다. 키 테이블의 기본 키가 중복을 막고, 트랜잭션이 둘을 함께 커밋하거나 함께 되돌립니다.

```sql
CREATE TABLE idempotency_keys (
  key text PRIMARY KEY,
  fingerprint text NOT NULL,
  response jsonb,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE OR REPLACE FUNCTION pay_atomic(p_key text, p_order text, p_amount int) RETURNS text AS $$
DECLARE fp text := md5(p_order || ':' || p_amount); rec idempotency_keys; pid bigint;
BEGIN
  INSERT INTO idempotency_keys(key, fingerprint) VALUES (p_key, fp)
  ON CONFLICT (key) DO NOTHING;
  IF NOT FOUND THEN                              -- 이미 누가 커밋한 키
    SELECT * INTO rec FROM idempotency_keys WHERE key = p_key;
    IF rec.fingerprint <> fp THEN RETURN 'mismatch'; END IF;
    RETURN 'replay';
  END IF;
  PERFORM pg_sleep(0.3);                         -- 결제 처리 시간 흉내
  INSERT INTO payments(order_id, amount) VALUES (p_order, p_amount) RETURNING id INTO pid;
  UPDATE idempotency_keys SET response = jsonb_build_object('payment_id', pid) WHERE key = p_key;
  RETURN 'created';
END $$ LANGUAGE plpgsql;
```

`ON CONFLICT DO NOTHING`은 충돌하면 행을 넣지 않고 넘어갑니다. 비교용으로 키 테이블에 유니크 제약 없이 "조회 후 처리"하는 함수도 만들어, 주문 30건마다 같은 키로 두 세션을 동시에 호출했습니다. 세 번 반복한 결과입니다.

| 방법 | 결제 기록 수 / 주문 30건 | 중복 결제된 주문 |
|---|---|---|
| 조회 후 처리(유니크 제약 없음) | 59~60건 | 29~30건 |
| 키 기본 키 + 같은 트랜잭션 | **30건** | **0건** |

### 두 번째 요청은 409 대신 기다린다

Redis 방식과 다른 점이 하나 있습니다. PostgreSQL 문서는 아직 커밋되지 않은 트랜잭션이 같은 키를 넣었다면, 뒤에 넣으려는 쪽은 그 트랜잭션이 커밋되는지 기다려야 한다고 설명합니다. 실제로 같은 키로 두 세션을 동시에 호출하면, 늦은 쪽은 409를 받지 않고 앞선 트랜잭션이 커밋될 때까지 기다렸다가 `replay`를 돌려받았습니다.

| 세 번 반복(함수 안에서 잰 시간) | 결제한 쪽 | 기다린 쪽 |
|---|---|---|
| 결과 | `created` 715~743ms | `replay` 728~1,169ms |

가짜 결제는 300ms인데 두 배 넘게 걸린 것은, 측정 당시 이 노트북에 다른 컨테이너가 많이 떠 있어 DB가 느렸기 때문으로 보입니다. 절대값보다는 **늦은 쪽이 앞선 쪽 직후에 끝났다**는 순서를 보면 됩니다. 클라이언트 입장에서는 409 처리 없이 바로 같은 응답을 받으니 편하지만, 기다리는 동안 DB 커넥션과 서버 스레드를 붙잡고 있다는 뜻이기도 합니다. 처리가 오래 걸리는 작업이라면 [커넥션 풀 고갈](/2026/11/29/connection-pool-exhaustion/)로 이어질 수 있으니 대기 시간에 상한을 두는 편이 안전합니다.

### 중간에 죽어도 함께 사라진다

결제 기록까지 쓴 트랜잭션을 커밋하기 전에 세션을 강제로 끊었습니다(`pg_terminate_backend`).

| 시점 | 결과 |
|---|---|
| 커밋 전 세션 강제 종료 직후 | 결제 기록 0건, 멱등성 키 0건 |
| 같은 키로 재시도 | `created`(결제 1건) |
| 한 번 더 재시도 | `replay` |
| 같은 키, 다른 금액 | `mismatch` |
| 최종 결제 기록 | 1건 |

키와 결제 기록이 함께 되돌려졌기 때문에, Redis에서처럼 "처리 중 표시만 남는" 상태가 생기지 않았습니다.

## 7. 주의할 점과 한계

**외부 결제 호출은 트랜잭션으로 되돌릴 수 없습니다.** 예제의 방법 3은 결제를 DB 행 하나로 흉내 냈습니다. 실제 PG 호출은 DB 롤백과 상관없이 이미 일어난 일입니다. 그래서 PG가 멱등성 키를 지원한다면 **내가 받은 키(또는 거기서 만든 키)를 PG 호출에도 그대로 넘겨야** 합니다. 그래야 내 서버가 결제 후 죽어서 다시 호출해도 PG 쪽에서 중복을 막아 줍니다.

**무엇을 저장할지 정해야 합니다.** Stripe API v1은 엔드포인트 실행이 시작된 뒤에만 결과를 저장하고, 요청 값 검증에 실패했거나 동시에 실행 중인 다른 요청과 충돌한 경우에는 저장하지 않는다고 밝힙니다. 실행 전에 끝난 실패는 같은 키로 고쳐서 다시 보낼 수 있게 두라는 뜻입니다. 예제의 `catch`에서 키를 지운 것도 같은 이유입니다.

**키를 언제 지울지 정해야 합니다.** Stripe는 API v1 기준으로 24시간 이상 지난 키는 자동으로 지울 수 있다고 안내합니다. AWS 글은 EC2를 예로 들어 기간을 리소스의 수명에 맞춰 제한한다고 설명합니다. 클라이언트가 재시도할 수 있는 최대 시간보다는 길게 잡아야 합니다.

**키의 범위를 사용자별로 나눕니다.** 키를 전역으로 두면 다른 사용자가 같은 키를 보냈을 때 남의 응답을 돌려받을 수 있습니다. 저장 키를 `사용자ID:멱등성키`처럼 만들거나, 지문에 사용자 ID를 넣습니다.

**GET, DELETE에는 필요 없습니다.** Stripe 문서는 GET과 DELETE는 정의상 멱등하므로 키를 보내도 효과가 없다고 설명합니다. 멱등성 키는 POST처럼 부작용이 있는 생성 요청에 씁니다.

**늦게 도착한 요청도 생각합니다.** AWS 글은 분산 시스템에서 요청이 늦게 도착할 때 멱등 처리에 미묘한 문제가 생길 수 있다고 짚습니다. 키가 만료된 뒤에 오래된 재시도가 도착하면 새 요청으로 처리될 수 있으므로, 만료 시간과 클라이언트 재시도 시간을 함께 설계해야 합니다.

## 8. 어떤 방법을 고를까

| 상황 | 추천 |
|---|---|
| 프런트엔드에서 버튼 중복 클릭만 막고 싶음 | 버튼 비활성화는 보조 수단일 뿐, 서버에도 멱등성 키 필요 |
| 결제·주문 기록이 RDB에 있음 | 방법 3: 키 테이블을 같은 DB에 두고 한 트랜잭션으로 |
| 여러 저장소에 걸친 작업, DB 트랜잭션으로 묶기 어려움 | 방법 2: Redis `SET NX` 선점 + 지문 + 응답 저장, 처리 중 표시가 남는 경우를 따로 점검 |
| 외부 PG·외부 API를 호출함 | 어느 방법이든 외부 API에도 멱등성 키를 넘김 |
| 처리 시간이 김(수 초 이상) | 기다리게 하지 말고 409나 202로 돌려준 뒤 같은 키로 상태 조회 |

"조회 후 처리"만으로 끝내는 것은 피해야 합니다. 예제에서 이 방식은 동시에 들어온 중복을 하나도 막지 못했고, 금액이 다른 요청에 첫 결과를 돌려주는 더 나쁜 동작도 보였습니다.

## 마무리

- 타임아웃은 "처리 안 됨"이 아니라 "응답 못 받음"입니다. 그래서 중복 요청은 반드시 생기고, 막는 일은 서버가 해야 합니다.
- 클라이언트는 **사용자의 의도 하나마다** 멱등성 키를 한 번 만들고, 재시도할 때 같은 키를 씁니다.
- "먼저 조회하고 없으면 처리"는 처리 중에 들어온 중복을 막지 못합니다. 키는 결제 **전에 원자적으로** 선점해야 합니다.
- 키와 함께 요청 지문을 저장해 다른 내용의 재사용은 422로 거부하고, 완료된 응답을 저장해 그대로 돌려줍니다.
- 가능하면 키와 결제 기록을 **같은 DB 트랜잭션**으로 묶고, 외부 PG 호출에도 키를 넘깁니다.

예제는 Node.js 24, `redis` npm 패키지 4.7, Docker의 `redis:7`과 PostgreSQL 17 이미지로 실행했습니다. 가짜 PG 함수의 지연 시간과 재시도 간격을 바꿔 보면 "조회 후 처리"가 언제 뚫리는지 직접 확인할 수 있습니다.

## 참고 자료

- IETF (R. Fielding, M. Nottingham, J. Reschke 편), [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html#name-idempotent-methods), 2022-06
- IETF httpapi WG (J. Jena, S. Dalal, D. Tishkin), [The Idempotency-Key HTTP Header Field (draft-ietf-httpapi-idempotency-key-header)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/), 2026-11-21
- AWS Builders' Library (Malcolm Featonby), [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- Stripe, [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- Redis, [SET 명령 문서](https://redis.io/docs/latest/commands/set/)
- PostgreSQL, [INSERT (PostgreSQL 17 문서)](https://www.postgresql.org/docs/17/sql-insert.html)
- PostgreSQL, [62.5. Index Uniqueness Checks (PostgreSQL 17 문서)](https://www.postgresql.org/docs/17/index-unique-checks.html)
