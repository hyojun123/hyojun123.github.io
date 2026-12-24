---
layout: post
title: '운영 DB 데이터 직접 수정: 건수 확인부터 lock_timeout, 원본 보관까지 안전한 UPDATE 순서'
author : 효준
date: 2026-12-25 01:00
tags: [backend]
image: /files/covers/dashboard.jpg
---

## UPDATE 한 줄을 실행하기 전에

버그는 고쳐서 배포했는데, 버그가 살아 있던 여섯 시간 동안 잘못 저장된 데이터는 그대로 남아 있습니다. 관리자 화면에는 이 값을 고치는 기능이 없습니다. 결국 누군가 운영 DB에 접속해 `UPDATE`를 직접 실행해야 합니다.

이때 무서운 것은 문법 오류가 아닙니다. **문법은 맞는데 대상이 틀린 UPDATE**, 그리고 **내용은 맞는데 서비스를 멈추게 하는 UPDATE**입니다. 앞의 것은 조용히 성공하고, 뒤의 것은 확인하느라 잠깐 멈춘 사이에 벌어집니다.

이 글은 두 사고를 PostgreSQL에서 재현한 뒤, 건수 확인·잠금 제한·원본 보관을 한 파일에 묶은 스크립트로 같은 상황을 다시 돌려 본 결과를 정리합니다.

<!--more-->

실험은 노트북의 Docker에서 PostgreSQL 17.11(`public.ecr.aws/supabase/postgres:17.11.0.018` 이미지)로 했습니다. 주문 데이터는 모두 만들어 낸 것이고, 앱의 요청은 `pgbench`로 흉내 냈습니다. 글의 숫자는 예제 결과이며 실제 서비스 수치가 아닙니다.

## 1. 직접 수정이 위험한 이유

애플리케이션 코드로 데이터를 바꿀 때는 입력 검사, 테스트, 코드 리뷰를 거칩니다. DB에 직접 붙으면 이 단계가 한꺼번에 사라집니다. GitLab의 Rails 콘솔 문서도 콘솔에는 운영 데이터를 영구히 바꾸거나 망가뜨리는 일을 막아 줄 난간이 없다고 경고합니다.

그래서 절차로 난간을 대신합니다. GitLab의 변경 관리 핸드북은 운영 콘솔 서버에서 실행하는 SQL 스크립트를 변경 등급 C2로 다루고, 검토를 마친 되돌리기 계획을 준비하라고 안내합니다. 스크립트가 필요하면 실제로 반영하지 않는 연습 실행(dry-run) 기능을 넣는 것도 권합니다.

모든 팀이 같은 등급표를 쓸 필요는 없습니다. 다만 **건수, 잠금, 되돌리기** 세 가지는 팀 규모와 상관없이 SQL 파일 안에 넣어 둘 수 있습니다.

## 2. 실험 준비

주문 100만 건을 30일에 걸쳐 만들었습니다. `WELCOME10` 쿠폰을 쓴 주문은 10% 할인을 받아야 하는데, 12월 20일 10시부터 16시 사이 주문만 버그로 할인액이 0원으로 저장됐다고 가정했습니다. 고치기 전에 먼저 상태별로 세어 봅니다.

```sql
SELECT status, count(*), min(discount), max(discount) FROM orders
WHERE created_at >= '2026-12-20 10:00+09' AND created_at < '2026-12-20 16:00+09'
  AND coupon_code = 'WELCOME10' AND discount = 0
GROUP BY status ORDER BY status;
```

| 상태 | 건수 | 고칠 대상인가 |
|---|---|---|
| `PAID` | 1,333 | 예 |
| `PENDING` | 167 | 예 |
| `CANCELED` | 167 | 아니요(취소된 주문) |

고칠 대상은 1,333 + 167 = **1,500건**입니다. 전체 건수 하나만 세지 않고 상태별로 나눈 이유는, 이렇게 봐야 "취소된 주문도 고쳐야 하나?" 같은 질문이 실행 전에 나오기 때문입니다. 이 1,500이라는 숫자를 뒤에서 계속 씁니다.

## 3. 재현 1: 조용히 성공하는 잘못된 UPDATE

### 괄호 하나가 빠졌을 때

결제 완료와 대기 주문을 함께 고치려다 `OR`의 괄호를 빠뜨렸습니다.

```sql
UPDATE orders SET discount = amount / 10
WHERE created_at >= '2026-12-20 10:00+09' AND created_at < '2026-12-20 16:00+09'
  AND coupon_code = 'WELCOME10' AND status = 'PAID' OR status = 'PENDING';
```

`AND`가 `OR`보다 먼저 묶이므로, 이 조건은 "버그 시간대의 쿠폰 결제 주문" 또는 "**기간과 쿠폰에 상관없이 모든 대기 주문**"이 됩니다. 결과는 `UPDATE 101333`이었습니다. 쿠폰을 쓰지 않은 주문 80,000건에도 할인이 들어갔습니다.

psql은 기본적으로 문장마다 자동 커밋하므로, 101333이라는 숫자를 봤을 때는 이미 늦었습니다. 원래 값을 따로 보관하지 않았다면 어느 행이 얼마였는지 테이블만 보고 확신하기 어렵습니다.

### 백업이 실패했는데 UPDATE는 실행됐을 때

이번에는 원본을 먼저 보관하는 스크립트를 만들었는데, 백업 문장에 `discout`라는 오타가 있습니다. psql로 파일을 실행한 결과입니다.

```text
psql:b.sql:2: ERROR:  column "discout" does not exist
UPDATE 1667
(종료 코드 0)
```

백업은 실패했고, **UPDATE는 그대로 실행됐고, 종료 코드는 성공을 뜻하는 0**입니다. psql 문서에 따르면 기본 동작이 오류가 나도 다음 명령을 계속 처리하는 것이기 때문입니다. `ON_ERROR_STOP`을 켜고 같은 파일을 실행하면 첫 오류에서 멈추고 종료 코드 3을 돌려주며, 데이터는 바뀌지 않았습니다.

게다가 건수도 1,500이 아니라 1,667입니다. 상태 조건이 빠져 취소된 주문까지 고쳤지만, 예상 건수와 비교하는 장치가 없으니 아무도 알려 주지 않습니다.

## 4. 재현 2: 맞게 고쳤는데 앱이 멈추는 경우

"트랜잭션을 열고, 고치고, 눈으로 확인한 다음 커밋한다"는 흔한 조언입니다. 데이터에는 안전하지만 잠금에는 그렇지 않습니다. PostgreSQL 문서에 따르면 한번 잡은 잠금은 보통 트랜잭션이 끝날 때까지 유지됩니다. 행 잠금은 조회를 막지 않지만 **같은 행을 쓰려는 요청은 막습니다**.

고칠 대상 1,500건 중 아무 주문이나 골라 메모를 바꾸는 앱 요청을 초당 50건, 연결 20개로 15초 동안 보냈습니다. 그 사이에 네 가지 방식으로 데이터를 고치고, 방식마다 세 번씩 반복했습니다. 시간은 `pgbench`가 요청을 보내기로 예정한 시각부터 잰 값입니다.

| 고치는 방식 | 앱 쓰기 p99 | 앱 쓰기 최대 | 1초 넘게 걸린 요청 | 수정 완료까지 |
|---|---|---|---|---|
| 고치지 않음(기준) | 11~12ms | 16~19ms | 0건 | - |
| 열어 두고 8초간 눈으로 확인 | 7.8~7.9초 | 8.0초 | 328~365건 | 8.0초 |
| 확인까지 스크립트로 한 번에 | 12ms | 17~38ms | 0건 | 14~33ms |
| 다른 작업이 한 행을 8초간 잡음, 제한 없음 | 6.8~7.0초 | 7.0초 | 307~312건 | 8.0초 |
| 같은 상황, `lock_timeout` 300ms와 재시도 | 256~275ms | 295~305ms | 0건 | 8.9~9.0초 |

앱이 15초 동안 처리한 쓰기는 방식마다 715~772건이었습니다. 사람이 8초 확인하는 동안 그중 절반 가까이가 1초 넘게 기다린 셈입니다. 이 실험은 앱이 고칠 행만 골라 쓰게 한 **일부러 불리한 조건**이므로, 요청이 여러 행에 흩어진 환경에서는 덜 겹칩니다.

네 번째 줄이 더 까다롭습니다. 내 UPDATE는 빠른데도, 다른 트랜잭션이 대상 중 **마지막 한 행**을 잡고 있었습니다. 내 작업은 앞의 1,499건을 잠근 채로 그 한 행을 기다렸고, 앱은 그 1,499건 때문에 멈췄습니다.

## 5. 해결: 한 파일에 확인과 되돌리기를 함께 넣기

순서는 다음 그림과 같습니다. 사람이 판단할 일은 트랜잭션 밖에서 끝내고, 트랜잭션 안에서는 스크립트가 숫자만 비교합니다.

<img src="{{ site.baseurl }}/files/safe-manual-update/fix-flow.svg" alt="안전한 데이터 수정 흐름도. 먼저 SELECT로 예상 1,500건을 센 뒤, 트랜잭션 하나 안에서 대상 행을 잠그며 원본과 새 값을 보관하고, 보관한 id만 고치고, 건수를 비교한다. 일치하면 COMMIT하고, 연습 실행이거나 건수가 다르거나 잠금 대기가 300ms를 넘으면 ROLLBACK한다." style="max-width:100%;height:auto;">

아래는 실험에 쓴 `fix.sql` 전체입니다.

```sql
-- 사용법: psql -v expected=1500 -v apply=0 -f fix.sql   (apply=1 이면 실제 반영)
\set ON_ERROR_STOP on
BEGIN;
SET LOCAL lock_timeout = '300ms';
SET LOCAL statement_timeout = '10s';
SET LOCAL idle_in_transaction_session_timeout = '10s';

-- 1) 대상 행을 잠그면서 원본과 새 값을 함께 보관한다
CREATE TABLE orders_fix_20261225_backup AS
SELECT id, discount AS old_discount, amount / 10 AS new_discount, now() AS backed_up_at
FROM orders
WHERE created_at >= '2026-12-20 10:00+09' AND created_at < '2026-12-20 16:00+09'
  AND coupon_code = 'WELCOME10'
  AND status IN ('PAID', 'PENDING')
  AND discount = 0
ORDER BY id
FOR UPDATE;

-- 2) 보관한 id만 고친다
UPDATE orders o
SET discount = b.new_discount, updated_at = now()
FROM orders_fix_20261225_backup b
WHERE o.id = b.id;

-- 3) 건수가 예상과 다르면 오류를 내서 전부 되돌린다
SELECT set_config('fix.updated', :'ROW_COUNT', true) AS updated,
       set_config('fix.expected', :'expected', true) AS expected;
DO $$
BEGIN
  IF current_setting('fix.updated') <> current_setting('fix.expected') THEN
    RAISE EXCEPTION '건수 불일치: 예상 %, 실제 %',
      current_setting('fix.expected'), current_setting('fix.updated');
  END IF;
END $$;

-- 4) 바뀐 결과를 눈으로 볼 표본
SELECT o.id, o.status, o.amount, b.old_discount, o.discount
FROM (SELECT * FROM orders_fix_20261225_backup ORDER BY id LIMIT 3) b
JOIN orders o USING (id) ORDER BY o.id;

\if :apply
  COMMIT;
  \echo '반영함'
\else
  ROLLBACK;
  \echo '연습 실행: 되돌림'
\endif
```

### 핵심 장치 네 가지

- **대상을 잠그면서 보관합니다.** 보관용 `SELECT`에 `FOR UPDATE`를 붙이면, 보관한 뒤 UPDATE하기 전에 다른 요청이 값을 바꿀 틈이 없습니다. UPDATE는 조건을 다시 쓰지 않고 보관한 id만 고치므로, 보관한 행과 고친 행이 어긋나지 않습니다.
- **건수를 스크립트가 비교합니다.** psql의 `ROW_COUNT` 변수는 직전 SQL이 처리한 행 수를 담습니다. 예상과 다르면 `RAISE EXCEPTION`으로 오류를 내고, `ON_ERROR_STOP` 때문에 psql이 끝나면서 커밋되지 않은 변경은 사라집니다.
- **기다리는 시간을 제한합니다.** `lock_timeout`은 잠금을 얻으려고 기다리는 시간에만 적용됩니다. `SET LOCAL`로 걸면 이 트랜잭션에만 적용되고 다른 세션에는 영향이 없습니다.
- **연습 실행을 먼저 합니다.** `apply=0`으로 실행하면 실제와 똑같이 고친 뒤 `ROLLBACK`합니다. 보관 테이블 생성도 함께 취소됩니다.

### 같은 실수를 다시 해 본 결과

이 스크립트에 3절과 똑같은 괄호 실수를 넣고 `apply=1`로 실행했습니다.

```text
UPDATE 81500
ERROR:  건수 불일치: 예상 1500, 실제 81500
(종료 코드 3)
```

81,500건을 고쳤다가 전부 취소했고, 할인이 0원인 쿠폰 주문은 처음 그대로 1,667건 남아 있었습니다. 3절의 101,333건과 숫자가 다른 이유는 `discount = 0` 조건이 추가돼 이미 할인이 있던 대기 주문이 빠졌기 때문입니다.

조건을 바로잡고 연습 실행, 반영 순서로 돌리면 두 번 모두 1,500건으로 맞았습니다. 반영한 뒤 실수로 한 번 더 실행하면 `relation "orders_fix_20261225_backup" already exists` 오류로 멈춥니다. **보관 테이블 이름에 작업 날짜를 넣은 것이 중복 실행을 막는 장치**도 됩니다.

### 잠금을 못 잡으면 물러났다가 다시 시도

`lock_timeout`에 걸리면 작업 전체가 취소되므로, 처음부터 다시 실행하면 됩니다. 실험에서는 1초 간격으로 재시도했습니다.

```bash
for i in $(seq 1 20); do
  psql -X -q -v expected=1500 -v apply=1 -f fix.sql && break
  sleep 1
done
```

다른 작업이 행을 잡은 8초 동안 여섯 번 실패하고 일곱 번째에 성공했습니다. 수정이 끝난 시각은 기다리는 방식보다 1초쯤 늦었지만, 앱의 최대 대기는 7.0초에서 약 0.3초로 줄었습니다. 실제로 쓸 때는 **잠금 시간 초과일 때만 재시도**하세요. 위 반복문은 건수 불일치로 실패해도 다시 실행하므로, 데이터는 지켜도 원인을 늦게 알게 됩니다.

## 6. 되돌리기도 UPDATE다

반영한 뒤에 "사실 고치면 안 되는 주문이었다"는 연락이 올 수 있습니다. 보관 테이블이 있으니 원래 값을 그대로 덮어쓰면 될 것 같지만, 그 사이 데이터는 계속 바뀝니다.

반영 뒤 상담원이 40건의 할인을 1,000원씩 올려 준 상황을 만들고 두 방식을 비교했습니다.

| 되돌리는 방식 | 되돌린 행 | 상담원이 바꾼 40건 |
|---|---|---|
| 보관한 값으로 모두 덮어쓰기 | 1,500 | 모두 사라짐 |
| 내가 쓴 값 그대로인 행만 되돌리기 | 1,460 | 모두 유지 |

두 번째 방식이 `restore.sql`입니다. 원본뿐 아니라 **내가 쓴 새 값도 보관해 둔 이유**가 여기에 있습니다.

```sql
-- 고친 뒤 아무도 건드리지 않은 행만 되돌린다
\set ON_ERROR_STOP on
BEGIN;
SET LOCAL lock_timeout = '300ms';
UPDATE orders o
SET discount = b.old_discount, updated_at = now()
FROM orders_fix_20261225_backup b
WHERE o.id = b.id AND o.discount = b.new_discount;
\echo 되돌린 행: :ROW_COUNT
SELECT count(*) AS "건너뛴 행" FROM orders o
JOIN orders_fix_20261225_backup b USING (id)
WHERE o.discount <> b.old_discount;
COMMIT;
```

건너뛴 40건은 자동으로 정하지 말고 목록을 뽑아 담당자에게 확인받는 편이 안전합니다. 되돌리기 스크립트도 수정 스크립트와 함께 미리 작성하고, 복제한 환경에서 한 번 실행해 보세요.

## 7. 주의할 점과 한계

- **연습 실행도 잠금을 잡습니다.** 실제로 UPDATE한 뒤 취소하는 방식이라 그동안 같은 행의 쓰기를 막습니다. 복제 환경에서 먼저 돌리고, 운영에서는 짧게 끝나는 것을 확인한 뒤 쓰세요.
- **대상이 많으면 이 방식 그대로 쓰지 마세요.** 1,500건은 수십 ms에 끝났지만 수십만 건이면 잠금 시간도 길어집니다. id 구간으로 나눠 여러 번 커밋해야 하고, 나누는 요령은 [대량 삭제를 다룬 글](/2026/12/21/bulk-delete-partition/)과 같습니다.
- **앱이 하던 뒷일은 실행되지 않습니다.** GitLab 문서는 DB 쿼리로 직접 바꾸면 애플리케이션의 콜백이 실행되지 않는다고 설명합니다. 캐시, 검색 색인, 정산 이벤트처럼 함께 바뀌어야 할 것을 따로 챙기세요. 특히 캐시는 [옛 값이 남는 문제](/2026/12/23/cache-invalidation-race/)를 함께 확인해야 합니다.
- **건수가 맞아도 대상은 틀릴 수 있습니다.** 우연히 같은 건수의 다른 행일 수 있으니, 고친 표본의 원본과 새 값을 함께 봐야 합니다.
- **보관 테이블에도 운영 데이터가 있습니다.** 꼭 필요한 컬럼만 담고, 접근 권한과 지울 날짜를 정해 두세요. 전체 백업을 대신하지도 않으므로 [복구 연습](/2026/12/24/pg-backup-restore-drill/)은 별도로 해야 합니다.

터미널에서 직접 `BEGIN`을 입력했다가 자리를 비우는 경우도 있습니다. `idle_in_transaction_session_timeout`을 2초로 걸고 트랜잭션을 연 채 4초를 쉬었더니, 서버가 연결을 끊고 변경을 취소했습니다. 다만 이 설정은 다음 명령을 기다리며 **쉬고 있는** 세션에만 적용됩니다. 실행 중인 느린 쿼리는 `statement_timeout`으로 제한해야 합니다.

`RETURNING`으로 원본을 남기려 한다면 버전을 확인하세요. PostgreSQL 17의 `UPDATE ... RETURNING`은 바뀐 뒤의 값을 돌려줍니다. PostgreSQL 18 문서에는 `old.price`, `new.price`처럼 전후 값을 함께 돌려주는 문법이 있습니다.

## 8. 어떤 방법을 고를까

| 상황 | 권하는 방법 |
|---|---|
| 한두 건, 기본 키로 지정 | 트랜잭션 + 원본 기록 + 건수 확인. 그래도 파일로 남기기 |
| 수천 건 이하, 조건으로 지정 | 이 글의 스크립트: 연습 실행 → 반영 |
| 수십만 건 이상 | 보관 테이블을 먼저 만들고, 작은 묶음으로 나눠 커밋 |
| 다른 작업과 같은 행을 자주 다툼 | 짧은 `lock_timeout` + 횟수를 정한 재시도, 한가한 시간대 |
| 콜백·이벤트가 꼭 함께 실행돼야 함 | SQL 대신 애플리케이션 코드로 만든 일회성 작업 |
| 같은 수정이 되풀이됨 | 권한과 기록을 갖춘 관리자 기능으로 만들기 |

실행 전에는 다음 여섯 가지만 확인해도 큰 사고를 많이 줄일 수 있습니다.

1. 같은 조건의 `SELECT`로 상태별 건수를 세고, 업무 담당자와 숫자를 맞췄는가
2. 다른 사람이 SQL 파일을 읽었는가
3. 원본과 새 값을 같은 트랜잭션 안에서 보관하는가
4. 예상 건수와 다르면 자동으로 취소되는가
5. `lock_timeout`과 `ON_ERROR_STOP`이 켜져 있는가
6. 되돌리는 SQL을 이미 실행해 봤는가

## 마무리

- 잘못된 UPDATE는 오류 없이 성공합니다. 예제에서는 괄호 하나로 1,500건이 101,333건이 됐습니다.
- **예상 건수를 스크립트에 넘기고, 다르면 취소**하게 하면 같은 실수가 반영되지 않습니다.
- 트랜잭션을 열어 둔 채 눈으로 확인하지 마세요. 판단은 밖에서, 비교는 안에서 스크립트가 합니다.
- `lock_timeout`은 내 작업이 기다리는 동안 **앱까지 기다리게 하는 시간**을 줄여 줍니다.
- 원본과 새 값을 함께 보관하면, 그 뒤에 바뀐 데이터를 지우지 않고 되돌릴 수 있습니다.

## 참고 자료

- PostgreSQL Global Development Group, [PostgreSQL 17 문서: Client Connection Defaults (lock_timeout 등)](https://www.postgresql.org/docs/17/runtime-config-client.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: Explicit Locking](https://www.postgresql.org/docs/17/explicit-locking.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: psql](https://www.postgresql.org/docs/17/app-psql.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: Returning Data from Modified Rows](https://www.postgresql.org/docs/17/dml-returning.html)
- PostgreSQL Global Development Group, [PostgreSQL 18 문서: Returning Data from Modified Rows](https://www.postgresql.org/docs/18/dml-returning.html)
- GitLab, [Change Management 핸드북](https://handbook.gitlab.com/handbook/engineering/infrastructure-platforms/change-management/), 2026-12-16 수정
- GitLab, [Rails console 문서](https://docs.gitlab.com/administration/operations/rails_console/)
