---
layout: post
title: '무중단 DB 스키마 변경: expand/contract 마이그레이션과 PostgreSQL 락 대기를 막는 법'
author : 효준
date: 2026-12-03 01:00
tags: [backend]
image: /files/covers/links.jpg
---

## 컬럼 하나 추가했을 뿐인데 API가 멈추는 이유

배포 파이프라인에 `ALTER TABLE orders ADD COLUMN memo text` 한 줄이 들어 있다고 해 봅시다. 기본값도 없는 컬럼 추가라 1초도 안 걸리는 작업입니다. 그런데 배포 직후 주문 조회 API가 몇 초 동안 전부 멈추고, 모니터링에는 DB 커넥션이 한꺼번에 차오르는 그래프가 찍힐 수 있습니다.

원인은 대부분 **명령 자체의 실행 시간이 아니라 락을 기다리는 시간**입니다. 또 하나의 함정은 컬럼 이름 변경이나 타입 변경처럼 옛 코드와 새 코드가 동시에 돌 수 없는 변경입니다. 롤링 배포 중에는 두 버전의 앱이 같은 DB를 함께 쓰기 때문입니다.

이 글은 PostgreSQL 17에서 락 대기로 서비스가 멈추는 상황을 직접 재현하고, `lock_timeout`과 재시도, 테이블을 다시 쓰지 않는 컬럼 추가, `NOT VALID` 제약, `CREATE INDEX CONCURRENTLY`, 그리고 이 모두를 묶는 expand/contract 순서를 실험한 결과를 정리합니다.

<!--more-->

실험은 이 Mac에서 Docker로 띄운 `public.ecr.aws/supabase/postgres:17.11.0.018` 이미지(PostgreSQL 17.11)로 했습니다. 테이블은 200만 행짜리 가짜 `orders` 테이블(약 173MB)이고, 부하는 컨테이너 안의 `pgbench`로 만들었습니다. **모든 숫자는 예제 환경의 결과이며 실제 서비스 수치가 아닙니다.** 특히 실험하는 동안 Mac의 load average가 170 안팎으로 매우 높아서 시간 측정이 크게 흔들렸습니다. 그래서 각 실험을 3번씩 돌려 범위로 적고, 시간보다 "테이블을 다시 썼는가", "다른 요청이 몇 초 막혔는가"처럼 부하에 덜 흔들리는 결과를 중심으로 봅니다.

## 1. 왜 짧은 DDL이 서비스를 멈추나

PostgreSQL 공식 문서에 따르면 `ALTER TABLE`은 따로 적힌 예외가 없으면 `ACCESS EXCLUSIVE` 락을 잡습니다. 이 락은 모든 락 모드와 충돌합니다. 문서는 일반 `SELECT`를 막는 락은 `ACCESS EXCLUSIVE`뿐이라고도 설명합니다. 즉 `ALTER TABLE`이 락을 쥐고 있는 동안에는 그 테이블을 읽는 쿼리조차 진행할 수 없습니다.

문제는 락을 **잡기 전**입니다. 누군가 `orders`를 읽는 트랜잭션을 열어 둔 채 오래 끝내지 않으면, 그 트랜잭션은 `ACCESS SHARE` 락을 쥐고 있으므로 `ALTER TABLE`은 기다려야 합니다. 문서대로 락은 보통 트랜잭션이 끝날 때까지 유지되니, 느린 리포트 쿼리나 커밋을 잊은 세션 하나가 있으면 대기가 길어집니다.

아래 실험에서 보듯, 이렇게 기다리는 `ALTER TABLE` 뒤에 새로 들어온 평범한 `SELECT`들도 줄을 서서 함께 기다렸습니다. 실행 시간이 몇 밀리초인 DDL이 "앞의 긴 트랜잭션이 끝날 때까지" 테이블 전체를 막는 문이 되는 것입니다. 커넥션 풀을 쓰는 앱이라면 막힌 요청이 커넥션을 쥔 채 기다리므로, [커넥션 풀 고갈](/2026/11/29/connection-pool-exhaustion/)로 이어지기 쉽습니다.

## 2. 재현: 6초짜리 트랜잭션 뒤에 선 ALTER TABLE

조건은 이렇습니다.

- `pgbench`로 기본 키 조회를 초당 50건, 클라이언트 10개로 계속 보냅니다.
- 다른 세션이 `orders`를 한 번 읽은 뒤 6초 동안 트랜잭션을 열어 둡니다(느린 리포트 쿼리 흉내).
- 그 사이에 `ALTER TABLE orders ADD COLUMN memo text`를 실행합니다.

```bash
# 6초 동안 열려 있는 트랜잭션: orders에 ACCESS SHARE 락을 쥐고 있다
psql -c "BEGIN" -c "SELECT count(*) FROM orders WHERE id < 10" \
     -c "SELECT pg_sleep(6)" -c "COMMIT" &
# 그 사이 마이그레이션 실행
psql -c "ALTER TABLE orders ADD COLUMN memo text"
```

`ALTER TABLE`을 시작하고 1.5초 뒤 `pg_stat_activity`에서 락을 기다리는 세션을 세어 보니, 세 번 모두 이렇게 나왔습니다.

```text
psql    | ALTER TABLE orders ADD CO | 1
pgbench | SELECT amount FROM orders | 10
```

`ALTER TABLE` 1개가 긴 트랜잭션을 기다리고, 조회 요청 10개 전부가 그 `ALTER TABLE` 뒤에서 기다리고 있습니다. 조회 응답 시간은 다음과 같았습니다(세 번 실행한 범위).

| 상황 | 조회 최대 응답 시간 | 500ms 넘은 조회 수 |
|---|---|---|
| 마이그레이션 없음 | 129~539ms | 0~2건 |
| 그냥 `ALTER TABLE` | 5,872~8,343ms | 276~411건 |

마이그레이션이 없을 때도 최대 응답이 0.5초 가까이 나온 것은 Mac 부하 때문입니다. 그 잡음을 감안해도, 그냥 `ALTER TABLE`을 실행하면 긴 트랜잭션이 끝날 때까지 **모든 조회가 6~8초 멈췄습니다**. 컬럼 추가 자체는 메타데이터만 바꾸는 가벼운 작업인데도 그렇습니다.

## 3. 해결 1: lock_timeout을 짧게 걸고 재시도하기

락을 오래 기다리는 것이 문제라면, **락을 빨리 못 잡으면 포기하고 나중에 다시 시도**하면 됩니다. PostgreSQL의 `lock_timeout`은 테이블·인덱스·행 등의 락을 얻으려고 지정한 시간보다 오래 기다리는 문장을 중단시킵니다. 문서에 따르면 이 제한은 락을 얻으려는 시도 하나하나에 따로 적용됩니다.

```sql
-- 락을 100ms 안에 못 잡으면 포기하고, 0.5초 쉬었다가 다시 시도한다
SET lock_timeout = '100ms';
DO $$
BEGIN
  FOR i IN 1..60 LOOP
    BEGIN
      ALTER TABLE orders ADD COLUMN memo text;
      RAISE NOTICE 'attempts=%', i;
      RETURN;
    EXCEPTION WHEN lock_not_available THEN
      PERFORM pg_sleep(0.5);
    END;
  END LOOP;
  RAISE EXCEPTION 'could not get lock';
END $$;
```

`BEGIN ... EXCEPTION` 블록 안에서 실패하면 그 블록 안에서 잡은 락이 풀립니다. 공식 문서는 세이브포인트 이후 얻은 락은 그 세이브포인트로 롤백하면 바로 풀리며, PL/pgSQL 예외 블록도 마찬가지라고 설명합니다. 그래서 실패한 시도가 락 대기열에 남아 다른 요청을 막지 않습니다.

같은 조건에서 결과는 이랬습니다.

| 상황 | 조회 최대 응답 시간 | 500ms 넘은 조회 수 | 시도 횟수 |
|---|---|---|---|
| 그냥 `ALTER TABLE` | 5,872~8,343ms | 276~411건 | 1회 |
| `lock_timeout` 100ms + 재시도 | 263~494ms | 0건 | 1~11회 |

조회가 막히는 시간이 시도마다 최대 100ms 정도로 줄었고, 결과는 마이그레이션이 없을 때와 구별되지 않는 수준이었습니다. 마이그레이션은 긴 트랜잭션이 끝난 뒤에야 성공하므로 전체 소요 시간은 줄지 않습니다. **"마이그레이션이 늦게 끝나는 것"과 "서비스가 멈추는 것"을 맞바꾸는** 셈입니다. 시도 횟수가 1회였던 실행은 Mac이 느려 psql 접속에만 몇 초가 걸리는 동안 긴 트랜잭션이 먼저 끝난 경우입니다.

적용할 때 기억할 점입니다.

- **마이그레이션 세션에만 거세요.** 공식 문서는 `postgresql.conf`에 `lock_timeout`을 거는 것을 권하지 않습니다. 모든 세션에 영향을 주기 때문입니다.
- **재시도에 상한과 간격을 두세요.** 무한 재시도는 그 자체로 부하가 됩니다. 간격과 횟수를 정하는 법은 [재시도 폭풍](/2026/11/25/retry-backoff-jitter-budget/) 글의 원칙이 그대로 적용됩니다.
- **긴 트랜잭션을 먼저 찾으세요.** 재시도가 계속 실패한다면 `pg_stat_activity`에서 `xact_start`가 오래된 세션이 있는지 봅니다.

## 4. 해결 2: 테이블을 다시 쓰는 변경을 피하기

락을 잡은 **뒤** 오래 걸리는 변경도 있습니다. 공식 문서에 따르면 휘발성이 아닌(non-volatile) `DEFAULT`로 컬럼을 추가하면 기본값을 그 시점에 한 번 계산해 테이블 메타데이터에 저장하고, 기존 행에는 그 값을 씁니다. 기본값이 없을 때도 마찬가지로 테이블을 다시 쓰지 않습니다. 반면 **휘발성 `DEFAULT`로 컬럼을 추가하거나 기존 컬럼의 타입을 바꾸면** 테이블과 인덱스 전체를 다시 써야 합니다(바이너리 호환 타입 등 예외는 있습니다).

200만 행 복사본에서 확인했습니다. 다시 썼는지는 테이블의 물리 파일 번호(`pg_relation_filenode`)가 바뀌는지로 판단했습니다.

| 변경 | 파일 번호 | 테이블 크기 | 걸린 시간(3회) |
|---|---|---|---|
| `ADD COLUMN c int DEFAULT 0` | 그대로 | 115MB → 115MB | 1~40ms |
| `ADD COLUMN c timestamptz DEFAULT now()` | 그대로 | 115MB → 115MB | 0.4~91ms |
| `ADD COLUMN c uuid DEFAULT gen_random_uuid()` | 바뀜 | 115MB → 162MB | 1.8~19.8초 |
| `ALTER COLUMN amount TYPE bigint` | 바뀜 | 162MB → 178MB | 2.0~18.8초 |

`now()`는 행마다 다른 값이 아니라 문장 시점 값 하나로 채워졌습니다. 실제로 `count(DISTINCT c_now)`는 1, `count(DISTINCT c_uuid)`는 200만이었습니다. 다시 쓰는 변경은 걸린 시간 범위가 넓지만, 그동안 `ACCESS EXCLUSIVE`를 쥐고 있으므로 테이블이 클수록 읽기·쓰기가 모두 멈춥니다.

그래서 무중단 마이그레이션에서는 이렇게 바꿔 씁니다.

- 행마다 다른 값이 필요한 컬럼은 **기본값 없이 추가**한 뒤, 기존 행은 나눠서 채우고(6장), 새 행은 앱이나 이후에 건 `DEFAULT`로 채웁니다.
- 타입 변경은 `ALTER COLUMN TYPE` 대신 **새 컬럼을 만들어 옮기는** expand/contract로 처리합니다.

## 5. 해결 3: NOT NULL은 CHECK NOT VALID를 거쳐서

`SET NOT NULL`도 함정입니다. 문서에 따르면 이 명령은 보통 테이블 전체를 스캔해 NULL이 없는지 확인합니다. 그동안 `ACCESS EXCLUSIVE`를 쥡니다. 단, NULL이 없음을 증명하는 **유효한 CHECK 제약이 이미 있으면 스캔을 건너뜁니다.**

여기에 `NOT VALID`를 조합합니다. `ADD CONSTRAINT ... NOT VALID`는 CHECK와 외래 키에만 쓸 수 있고, 기존 행 검사를 건너뛰되 이후 INSERT·UPDATE에는 제약을 적용합니다. 기존 행 검사는 나중에 `VALIDATE CONSTRAINT`로 하는데, 이 명령은 `SHARE UPDATE EXCLUSIVE` 락만 잡습니다. 이 락은 일반 읽기·쓰기가 잡는 `ACCESS SHARE`, `ROW EXCLUSIVE`와 충돌하지 않습니다.

```sql
-- 1) 새 행부터 검사, 기존 행 스캔은 건너뜀 (짧은 ACCESS EXCLUSIVE)
ALTER TABLE t ADD CONSTRAINT t_status_nn CHECK (status IS NOT NULL) NOT VALID;
-- 2) 기존 행 검사 (SHARE UPDATE EXCLUSIVE: 읽기·쓰기를 막지 않음)
ALTER TABLE t VALIDATE CONSTRAINT t_status_nn;
-- 3) 유효한 CHECK가 있으니 스캔 없이 NOT NULL 표시
ALTER TABLE t ALTER COLUMN status SET NOT NULL;
-- 4) 겹치는 CHECK 제약 제거
ALTER TABLE t DROP CONSTRAINT t_status_nn;
```

200만 행에서 3번 잰 결과입니다.

| 단계 | 잡는 락 | 걸린 시간 |
|---|---|---|
| 바로 `SET NOT NULL` | ACCESS EXCLUSIVE | 135~1,618ms |
| ① `CHECK ... NOT VALID` | ACCESS EXCLUSIVE | 1~100ms |
| ② `VALIDATE CONSTRAINT` | SHARE UPDATE EXCLUSIVE | 77~1,251ms |
| ③ `SET NOT NULL` | ACCESS EXCLUSIVE | 0.4~10ms |

스캔 시간 자체는 사라지지 않고 ②로 옮겨갑니다. 차이는 **그 스캔을 하는 동안 다른 요청을 막느냐**입니다. 테이블이 수억 행이면 바로 `SET NOT NULL`의 스캔은 몇 분이 될 수 있고, 그동안 테이블 전체가 멈춥니다. ①과 ③은 여전히 `ACCESS EXCLUSIVE`를 잠깐 잡으므로 3장의 `lock_timeout`과 재시도를 함께 써야 합니다.

## 6. 해결 4: 인덱스는 CONCURRENTLY로

공식 문서는 일반 `CREATE INDEX`가 끝날 때까지 테이블의 쓰기를 막는다고(읽기는 허용) 설명합니다. `CONCURRENTLY`를 붙이면 INSERT·UPDATE·DELETE를 막는 락 없이 인덱스를 만듭니다. 대신 테이블을 두 번 스캔하고 기존 트랜잭션이 끝나길 기다리므로 전체 작업량이 많고 더 오래 걸립니다.

INSERT를 초당 50건 보내면서 `orders(user_id)` 인덱스를 만들었습니다.

| 방법 | 인덱스 생성 시간 | INSERT 최대 응답 | 500ms 넘은 INSERT |
|---|---|---|---|
| `CREATE INDEX` | 0.7~16.3초 | 1,393~14,897ms | 45~769건 |
| `CREATE INDEX CONCURRENTLY` | 0.9~26.0초 | 268~434ms | 0건 |

생성 시간은 Mac 부하 때문에 두 방법 모두 범위가 넓어 비교하기 어려웠습니다. 하지만 INSERT가 막혔는지는 분명했습니다. 일반 `CREATE INDEX`는 인덱스를 만드는 내내 쓰기를 막아 최대 15초 가까이 멈췄고, `CONCURRENTLY`는 세 번 모두 500ms 넘는 INSERT가 없었습니다.

`CONCURRENTLY`가 중간에 실패하면 문서 말대로 **INVALID 상태의 인덱스가 남습니다**. 이 인덱스는 조회에 쓰이지 않으면서 쓰기 비용은 계속 듭니다. `\d 테이블`에서 INVALID가 보이면 지우고 다시 만들거나 `REINDEX INDEX CONCURRENTLY`로 다시 만듭니다.

## 7. 묶어서: expand/contract로 컬럼 바꾸기

이름이나 타입을 바꾸는 변경은 한 번의 DDL로 끝낼 수 없습니다. 롤링 배포 중에는 옛 앱과 새 앱이 동시에 돌기 때문입니다. martinfowler.com의 Parallel Change 글(Danilo Sato, 2014)은 이런 하위 호환이 깨지는 변경을 **expand(옛 것과 새 것을 함께 지원) → migrate(사용처를 새 것으로 옮김) → contract(옛 것 제거)** 세 단계로 나누는 패턴을 설명하고, 이를 expand and contract라고도 부른다고 소개합니다.

`orders.amount`(int)를 `total_amount`(bigint)로 바꾸는 과정을 실제로 돌렸습니다.

### 단계 1. expand: 새 컬럼과 동기화 트리거

```sql
SET lock_timeout = '2s';
ALTER TABLE orders ADD COLUMN total_amount bigint;   -- 기본값 없음: 다시 쓰지 않음

CREATE FUNCTION orders_sync_amount() RETURNS trigger AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    NEW.total_amount := COALESCE(NEW.total_amount, NEW.amount);
    NEW.amount       := COALESCE(NEW.amount, NEW.total_amount);
  ELSIF NEW.amount IS DISTINCT FROM OLD.amount
        AND NEW.total_amount IS NOT DISTINCT FROM OLD.total_amount THEN
    NEW.total_amount := NEW.amount;          -- 옛 앱이 amount만 바꿨다
  ELSIF NEW.total_amount IS DISTINCT FROM OLD.total_amount
        AND NEW.amount IS NOT DISTINCT FROM OLD.amount THEN
    NEW.amount := NEW.total_amount;          -- 새 앱이 total_amount만 바꿨다
  END IF;
  RETURN NEW;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER orders_sync_amount BEFORE INSERT OR UPDATE ON orders
  FOR EACH ROW EXECUTE FUNCTION orders_sync_amount();
```

트리거 대신 앱이 두 컬럼에 모두 쓰게(dual write) 해도 됩니다. 트리거는 앱 배포 순서와 상관없이 맞춰 준다는 장점이 있고, 앱 방식은 DB에 로직이 숨지 않는다는 장점이 있습니다. 컬럼 추가는 3.0ms에 끝났습니다.

### 단계 2. 기존 행을 나눠서 채우기

200만 행을 `UPDATE` 한 번으로 채우면 긴 트랜잭션 하나가 많은 행 락을 오래 쥡니다. 그 자체가 2장의 "긴 트랜잭션"이 됩니다. PostgreSQL은 `DO` 블록 안에서도 `COMMIT`을 허용하므로, 10만 행씩 끊어 커밋했습니다.

```sql
DO $$
DECLARE lo bigint := 1; hi bigint; maxid bigint;
BEGIN
  SELECT max(id) INTO maxid FROM orders;
  WHILE lo <= maxid LOOP
    hi := lo + 100000 - 1;
    UPDATE orders SET total_amount = amount
     WHERE id BETWEEN lo AND hi AND total_amount IS NULL;
    COMMIT;                                  -- 배치마다 락을 놓는다
    lo := hi + 1;
  END LOOP;
END $$;
```

21개 배치 중 가장 느린 배치가 0.63초였습니다. 한 번만 실행한 결과이며, 실제로는 배치 크기를 줄이거나 배치 사이에 잠깐 쉬어 복제 지연과 DB 부하를 살피며 조절합니다.

### 단계 3. 옛 앱과 새 앱이 섞여도 값이 맞는지 확인

```sql
INSERT INTO orders (user_id, amount, status) VALUES (1, 111, 'paid');        -- 옛 앱
INSERT INTO orders (user_id, total_amount, status) VALUES (2, 222, 'paid');  -- 새 앱
UPDATE orders SET amount = 333 WHERE id = 1;          -- 옛 앱의 수정
UPDATE orders SET total_amount = 444 WHERE id = 2;    -- 새 앱의 수정
```

네 경우 모두 두 컬럼 값이 같게 맞춰졌습니다(111/111, 222/222, 333/333, 444/444). 전체 행에서 `total_amount`가 NULL인 행과 두 값이 다른 행은 모두 0건이었습니다. 이 확인 쿼리를 contract 전에 반드시 돌려야 합니다.

### 단계 4. 새 컬럼에 NOT NULL, 그리고 contract

5장 순서대로 `NOT NULL`을 걸었습니다. 이 실행에서는 `SET NOT NULL`이 1.4초 걸렸는데, 같은 실행에서 `DROP FUNCTION` 같은 가벼운 명령도 0.3~0.5초가 걸렸습니다. 따로 3번 잰 5장 실험에서 같은 단계가 0.4~10ms였으므로 Mac 부하의 영향으로 봅니다.

모든 앱이 `total_amount`만 읽고 쓰도록 배포를 마친 **뒤에** contract를 합니다.

```sql
DROP TRIGGER orders_sync_amount ON orders;
DROP FUNCTION orders_sync_amount();
ALTER TABLE orders DROP COLUMN amount;
```

contract 단계는 되돌리기 어렵습니다. 옛 컬럼을 지우기 전에 옛 버전 앱이 하나도 남지 않았는지, 배치·리포트·다른 서비스가 그 컬럼을 읽지 않는지 확인해야 합니다.

## 8. 주의할 점과 한계

- **배포 순서를 마이그레이션과 맞추세요.** expand는 새 앱 배포 전에, contract는 옛 앱이 모두 사라진 뒤에 합니다. 한 번의 배포에 둘을 함께 넣으면 롤백할 때 옛 앱이 없는 컬럼을 찾게 됩니다.
- **`lock_timeout`은 대기를 줄일 뿐 원인을 없애지 않습니다.** 긴 트랜잭션이 습관적으로 생긴다면 [타임아웃](/2026/11/26/timeout-circuit-breaker-bulkhead/)과 `idle_in_transaction_session_timeout` 같은 설정으로 먼저 줄여야 합니다.
- **트리거는 쓰기마다 비용을 더합니다.** 이 실험에서는 트리거의 성능 영향을 따로 재지 않았습니다. 쓰기가 아주 많은 테이블이라면 앱 이중 쓰기와 비교해 보세요.
- **실험의 한계:** 단일 PostgreSQL 인스턴스, 200만 행, 부하가 심한 노트북에서 잰 결과입니다. 복제본, 논리 복제, 파티션 테이블, 외래 키가 얽힌 경우는 다루지 않았습니다. 특히 외래 키 추가는 `SHARE ROW EXCLUSIVE`를 참조되는 테이블에도 잡는다고 문서에 나와 있으니 별도로 확인하세요.

## 9. 어떤 방법을 고를까

| 하려는 변경 | 위험한 방법 | 무중단 방법 |
|---|---|---|
| 컬럼 추가(기본값 없음·상수·`now()`) | `lock_timeout` 없이 실행 | `lock_timeout` + 재시도 |
| 행마다 다른 기본값이 필요한 컬럼 | 휘발성 `DEFAULT`로 추가 | 기본값 없이 추가 → 나눠서 채우기 |
| 타입 변경, 이름 변경 | `ALTER COLUMN TYPE`, `RENAME` 한 번에 | expand/contract(새 컬럼 + 동기화 + 나눠서 채우기) |
| NOT NULL 추가 | 바로 `SET NOT NULL` | `CHECK NOT VALID` → `VALIDATE` → `SET NOT NULL` |
| 인덱스 추가 | `CREATE INDEX` | `CREATE INDEX CONCURRENTLY`, 실패 시 INVALID 정리 |
| 컬럼·테이블 삭제 | 새 앱 배포와 동시에 | 사용처가 0인지 확인한 뒤 contract |

## 마무리

- 짧은 DDL도 **락을 기다리는 동안** 뒤에 오는 조회까지 막을 수 있습니다. 예제에서는 6초짜리 트랜잭션 하나 때문에 모든 조회가 6~8초 멈췄습니다.
- 마이그레이션 세션에 **짧은 `lock_timeout`과 상한 있는 재시도**를 두면 조회가 막히는 시간을 시도당 100ms 정도로 묶을 수 있습니다.
- 휘발성 기본값 추가와 타입 변경은 **테이블 전체를 다시 씁니다**. 기본값 없이 추가하고 나눠서 채우세요.
- `NOT NULL`은 **`CHECK NOT VALID` → `VALIDATE`**로 스캔을 읽기·쓰기를 막지 않는 단계로 옮기고, 인덱스는 **`CONCURRENTLY`**로 만듭니다.
- 이름·타입 변경은 **expand → migrate → contract**로 나누고, 옛 컬럼은 사용처가 사라진 걸 확인한 뒤에만 지웁니다.

## 참고 자료

- PostgreSQL Global Development Group, [PostgreSQL 17 문서: ALTER TABLE](https://www.postgresql.org/docs/17/sql-altertable.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: Explicit Locking](https://www.postgresql.org/docs/17/explicit-locking.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: Client Connection Defaults (lock_timeout)](https://www.postgresql.org/docs/17/runtime-config-client.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: CREATE INDEX](https://www.postgresql.org/docs/17/sql-createindex.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: Transaction Management (PL/pgSQL)](https://www.postgresql.org/docs/17/plpgsql-transactions.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: pgbench](https://www.postgresql.org/docs/17/pgbench.html)
- martinfowler.com (Danilo Sato), [ParallelChange](https://martinfowler.com/bliki/ParallelChange.html), 2014-05-13
