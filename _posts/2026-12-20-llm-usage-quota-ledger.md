---
layout: post
title: '사용자별 LLM 사용량 한도 걸기: 호출 전에 토큰을 예약하고 실제 사용량으로 정산하는 SQLite 장부'
author : 효준
date: 2026-12-20 17:00
tags: [ai]
image: /files/covers/neuron.jpg
---

## 한도를 걸었는데 왜 넘어갈까요

LLM 기능을 서비스에 붙이면 곧 "한 사람이 하루에 얼마까지 쓰게 할까"를 정해야 합니다. 한 명이 긴 문서를 반복해서 넣으면 비용이 한쪽으로 쏠리고, 제공사가 정한 조직 전체 한도까지 먼저 써 버릴 수 있습니다. OpenAI의 속도 제한 안내도 자동화된 대량 오용을 막으려면 일·주·월 같은 기간을 정해 **개별 사용자에게 사용량 한도**를 두라고 권합니다.

가장 먼저 떠오르는 방법은 "오늘 쓴 양을 보고, 한도 아래면 호출하고, 끝나면 기록한다"입니다. 그런데 LLM 호출은 몇 초씩 걸리고, 몇 토큰을 쓸지는 **끝나야** 알 수 있습니다. 그 사이에 들어온 요청은 모두 "아직 한도 아래"라고 판단합니다.

이 글에서는 호출 전에 최대치를 **예약**하고, 끝나면 실제 사용량으로 **정산**하는 장부를 만듭니다. 파이썬 표준 라이브러리와 SQLite만 쓰고, 타임아웃이나 서버 종료로 사용량을 알 수 없게 된 요청까지 처리합니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, macOS 26.6.2, Python 3.15.2, SQLite 3.54.1에서 직접 돌려 본 것입니다. LLM은 정해진 `usage` 값을 돌려주는 **가짜 함수**로 대신했습니다. 글에 나오는 토큰 수와 한도는 설명을 위해 정한 값이며, 실제 모델의 사용량이 아닙니다. 걸린 시간 같은 결과는 환경에 따라 달라질 수 있습니다.

## 1. 확인하고 나중에 기록하면 생기는 일

하루 한도가 10,000토큰인 사용자가 요청 20개를 동시에 보내는 상황을 만들었습니다. 가짜 LLM은 0.3초 뒤에 입력 500, 출력 400토큰을 썼다고 답합니다. 먼저 "확인 → 호출 → 기록" 순서의 코드입니다.

```python
def check_then_record(ledger, i, max_tokens):
    day = datetime.now(KST).date().isoformat()
    if ledger.used("kim", day) >= LIMIT:
        raise QuotaExceeded(0)
    _, usage = fake_llm("질문", max_tokens)
    ledger.reserve(f"r{i}", "kim", sum(usage.values()), limit=10**9)  # 끝난 뒤 기록
```

```text
check_then_record  max_tokens=1500  통과 20 거절  0 사용 18,000 / 10,000
```

20개가 모두 통과해 한도의 1.8배를 썼습니다. 모든 요청이 사용량 0을 보고 출발했기 때문입니다. 저장소를 더 빠른 것으로 바꿔도 해결되지 않습니다. 확인과 기록 사이에 LLM 호출이 통째로 들어 있는 **순서**가 문제입니다.

요청 횟수만 제한한다면 [토큰 버킷과 슬라이딩 윈도](/2026/11/27/rate-limit-token-bucket-sliding-window-redis/)로 충분합니다. 횟수는 요청이 들어올 때 이미 1로 정해져 있으니까요. LLM 토큰은 요청이 끝나야 정해지므로 한 단계가 더 필요합니다.

## 2. 예약하고 정산하기

호출 전에는 실제 사용량을 모르지만 **상한**은 어느 정도 알 수 있습니다. 입력 토큰 수에 최대 출력 토큰 수를 더한 값입니다. 이만큼을 먼저 한도에서 빼 두고, 끝나면 실제 값으로 바꿉니다.

<img src="{{ site.baseurl }}/files/llm-usage-quota-ledger/reserve-settle-flow.svg" alt="예약과 정산 흐름도. 입력 500과 최대 출력 1,500을 더해 2,000토큰을 예약하고, 한도가 부족하면 모델을 부르지 않고 거절한다. 트랜잭션 밖에서 LLM을 호출한 뒤 usage를 받으면 900으로 정산하고, 시작하지 않은 것이 확실하면 0으로 반환하고, 타임아웃이나 끊김처럼 사용량을 모르면 2,000을 그대로 유지한다." style="max-width:100%;height:auto;">

끝나는 모양은 세 가지입니다.

| 상태 | 언제 | 한도에서 빠지는 양 |
|---|---|---|
| `settled` | `usage`를 받았다 | 실제 사용량 |
| `released` | 모델이 시작하지 않은 것이 확실하다 | 0 |
| `unknown` | 타임아웃, 연결 끊김, 서버 종료로 알 수 없다 | 예약한 만큼 그대로 |

실패하면 무조건 돌려주는 구현을 흔히 떠올리지만, `unknown`을 따로 두는 것이 중요합니다. 우리 쪽에서 타임아웃이 났다고 해서 모델이 일을 안 했다는 뜻은 아닙니다. 이때 예약을 돌려주면, 긴 요청을 보내고 중간에 끊기를 반복하는 사용자는 한도에 걸리지 않습니다.

## 3. 장부 만들기

요청 하나가 한 줄입니다. 사용자별 합계 칸을 따로 두지 않고 `charged`를 더해서 구하므로, 합계와 내역이 어긋날 일이 없습니다.

```python
# ledger.py
import sqlite3
from contextlib import contextmanager
from datetime import datetime, timedelta, timezone

KST = timezone(timedelta(hours=9))

SCHEMA = """
CREATE TABLE IF NOT EXISTS llm_usage (
    request_id TEXT PRIMARY KEY,
    user_id    TEXT NOT NULL,
    day        TEXT NOT NULL,     -- 예약한 날짜(KST)
    state      TEXT NOT NULL,     -- reserved / settled / released / unknown
    reserved   INTEGER NOT NULL,  -- 처음 잡아 둔 토큰
    charged    INTEGER NOT NULL,  -- 지금 한도에서 빠져 있는 토큰
    expires_at REAL NOT NULL
);
CREATE INDEX IF NOT EXISTS llm_usage_user_day ON llm_usage (user_id, day);
"""


class QuotaExceeded(Exception):
    def __init__(self, remaining):
        super().__init__(f"남은 토큰 {remaining}")
        self.remaining = remaining


class DuplicateRequest(Exception):
    pass


class Ledger:
    def __init__(self, path):
        # autocommit=True: 트랜잭션을 BEGIN으로 직접 연다 (Python 3.12 이상)
        self.db = sqlite3.connect(path, timeout=5, autocommit=True)
        self.db.execute("PRAGMA journal_mode=WAL")
        self.db.executescript(SCHEMA)

    @contextmanager
    def _write(self):
        self.db.execute("BEGIN IMMEDIATE")
        try:
            yield
            self.db.execute("COMMIT")
        except BaseException:
            self.db.execute("ROLLBACK")
            raise

    def used(self, user_id, day):
        sql = "SELECT COALESCE(SUM(charged), 0) FROM llm_usage WHERE user_id=? AND day=?"
        return self.db.execute(sql, (user_id, day)).fetchone()[0]

    def reserve(self, request_id, user_id, tokens, limit, ttl=120, now=None):
        now = now or datetime.now(KST)
        day = now.astimezone(KST).date().isoformat()
        with self._write():
            if self.db.execute("SELECT 1 FROM llm_usage WHERE request_id=?",
                               (request_id,)).fetchone():
                raise DuplicateRequest(request_id)
            remaining = limit - self.used(user_id, day)
            if tokens > remaining:
                raise QuotaExceeded(max(remaining, 0))
            self.db.execute(
                "INSERT INTO llm_usage VALUES (?, ?, ?, 'reserved', ?, ?, ?)",
                (request_id, user_id, day, tokens, tokens, now.timestamp() + ttl))

    def settle(self, request_id, actual):
        """실제 사용량으로 바꾼다. 두 번 불러도 처음 값만 남는다."""
        return self._finish(request_id, "settled", actual, ("reserved", "unknown"))

    def release(self, request_id):
        """모델이 일을 시작하지 않은 것이 확실할 때만 쓴다."""
        return self._finish(request_id, "released", 0, ("reserved",))

    def mark_unknown(self, request_id):
        """사용량을 모를 때. 예약한 만큼 쓴 것으로 남겨 둔다."""
        return self._finish(request_id, "unknown", None, ("reserved",))

    def _finish(self, request_id, state, charged, allowed):
        marks = ",".join("?" * len(allowed))
        cur = self.db.execute(
            f"UPDATE llm_usage SET state=?, charged=COALESCE(?, charged) "
            f"WHERE request_id=? AND state IN ({marks})",
            (state, charged, request_id, *allowed))
        return cur.rowcount == 1

    def sweep(self, now=None):
        """서버가 죽어 정산되지 못한 예약을 찾아 unknown으로 옮긴다."""
        now = now or datetime.now(KST)
        cur = self.db.execute(
            "UPDATE llm_usage SET state='unknown' WHERE state='reserved' AND expires_at < ?",
            (now.timestamp(),))
        return cur.rowcount
```

눈여겨볼 부분은 세 곳입니다.

**`charged` 한 칸으로 계산합니다.** 예약할 때는 예약량이, 정산한 뒤에는 실제 사용량이 들어갑니다. 한도 확인은 언제나 `SUM(charged)` 하나입니다. `reserved`는 나중에 예약이 얼마나 넉넉했는지 비교하려고 남겨 둡니다.

**상태 조건을 건 `UPDATE`로 끝냅니다.** `_finish`는 허용된 상태일 때만 값을 바꿉니다. 정산이 두 번 불려도 두 번째는 0줄을 바꾸고 `False`를 돌려줍니다.

**LLM 호출은 트랜잭션 밖에 있습니다.** `reserve`는 짧게 쓰고 바로 커밋합니다. SQLite는 한 번에 하나의 쓰기 트랜잭션만 허용하므로, 트랜잭션을 연 채로 몇 초짜리 호출을 기다리면 다른 사용자의 예약까지 모두 멈춥니다.

## 4. `BEGIN IMMEDIATE`를 쓰는 이유

`reserve`는 합계를 읽고 나서 줄을 추가합니다. 그냥 `BEGIN`으로 열면 SQLite의 기본값인 `DEFERRED`가 되어, 첫 `SELECT`에서는 읽기 트랜잭션으로 시작하고 `INSERT`에서 쓰기로 올라갑니다. SQLite 문서에 따르면 그 사이 다른 연결이 데이터를 바꿨다면 올라가지 못하고 `SQLITE_BUSY`로 실패합니다.

두 연결로 이 상황을 만들어 봤습니다. 둘 다 대기 시간(`timeout`)은 1초입니다.

```text
DEFERRED  b의 INSERT에서 SQLITE_BUSY_SNAPSHOT (0.00초 뒤)
IMMEDIATE b의 BEGIN에서 SQLITE_BUSY (1.10초 뒤)
```

`DEFERRED`는 대기 시간을 줬는데도 **기다리지 않고 바로** 실패했습니다. 이미 읽은 합계가 옛날 값이 되었으니 기다려도 소용이 없고, 트랜잭션을 처음부터 다시 해야 합니다. `IMMEDIATE`는 시작할 때 쓰기 자리를 잡으므로 앞사람이 끝나기를 기다립니다. 이 실험에서는 앞 연결이 일부러 끝내지 않아 약 1초 뒤 포기했지만, 실제 예약은 짧아서 보통 차례가 돌아옵니다.

PostgreSQL이나 MySQL로 옮긴다면 이 부분을 그 데이터베이스에 맞게 바꿔야 합니다. 사용자 한 명의 예약이 차례대로 처리되도록 사용자 행을 잠그는 방법이 있고, 잠금과 조건부 갱신의 차이는 [재고 초과 판매 막기](/2026/12/02/inventory-oversell-lock-conditional-update/) 글에서 다뤘습니다.

## 5. LLM 호출에 붙이기

호출하는 쪽은 실패를 두 종류로 나누기만 하면 됩니다.

```python
# service.py
class NotStarted(Exception):
    """연결 거부처럼 모델이 일을 시작하지 않은 것이 확실한 실패"""


def ask_with_quota(ledger, call, *, request_id, user_id, prompt,
                   input_tokens, max_tokens, limit):
    ledger.reserve(request_id, user_id, input_tokens + max_tokens, limit)
    try:
        text, usage = call(prompt, max_tokens)
    except NotStarted:
        ledger.release(request_id)
        raise
    except Exception:
        ledger.mark_unknown(request_id)
        raise
    if usage is None:
        ledger.mark_unknown(request_id)
    else:
        ledger.settle(request_id, usage["input_tokens"] + usage["output_tokens"])
    return text
```

`call`은 우리 서비스의 LLM 호출 함수입니다. 그 안에서 연결이 아예 거부된 경우처럼 **모델이 시작하지 않은 것이 확실할 때만** `NotStarted`로 바꿔 던집니다. 판단이 애매하면 다른 예외로 두어 `unknown`이 되게 합니다. 어떤 실패를 다시 시도할지는 [LLM 호출 실패 처리](/2026/12/12/llm-call-failure-handling/) 글을 참고하세요.

같은 20개 요청을 이 방식으로 보냈습니다. 요청마다 실제로 쓰는 양은 900토큰으로 같고, `max_tokens`만 바꿨습니다.

```text
reserve_first      max_tokens=4000  통과  2 거절 18 사용  1,800 / 10,000
reserve_first      max_tokens=1500  통과  5 거절 15 사용  4,500 / 10,000
reserve_first      max_tokens=500   통과 10 거절 10 사용  9,000 / 10,000
```

이제 한도를 넘지 않습니다. 대신 `max_tokens`를 4,000으로 넉넉히 잡으면 실제로는 1,800토큰만 쓰면서 18개를 거절합니다. 예약 방식에서 **`max_tokens`는 안전장치이면서 동시에 통과시킬 수 있는 요청 수**를 정합니다.

실무에서는 기능마다 값을 따로 둡니다. 정산된 줄의 `reserved`와 `charged`를 비교해 차이가 계속 크면 `max_tokens`를 줄입니다. 다만 너무 줄이면 답이 중간에 잘리므로, 잘린 답의 비율도 함께 봐야 합니다. 거절된 요청이 모두 영영 막히는 것은 아닙니다. 앞 요청이 정산되어 자리가 나면 다음 요청은 통과할 수 있습니다.

## 6. 예약할 토큰 수는 어디서 얻나요

입력 토큰을 글자 수로 어림하면 실제 값과 어긋날 수 있습니다. OpenAI와 Anthropic은 호출 전에 입력 토큰을 세는 API를 따로 제공합니다. OpenAI 문서는 `글자 수 / 4` 같은 어림이 이미지와 파일에서 정확하지 않다고 설명하고, Anthropic 문서는 세어 준 값도 **추정치**라 실제와 조금 다를 수 있다고 밝힙니다.

정산에 쓸 값은 응답에 들어 있습니다. 이름과 범위가 API마다 다르니 호출 함수 안에서 하나로 맞춰 두세요.

| API | 입력 | 출력 |
|---|---|---|
| Anthropic Messages | `input_tokens` + `cache_creation_input_tokens` + `cache_read_input_tokens` | `output_tokens` |
| OpenAI Chat Completions | `prompt_tokens` | `completion_tokens` |
| Ollama | `prompt_eval_count` | `eval_count` |

놓치기 쉬운 점이 세 가지 있습니다.

- Anthropic의 `input_tokens`만 읽으면 캐시에서 읽거나 캐시에 쓴 토큰이 빠집니다. 문서는 세 값을 더한 것이 전체 입력이라고 설명합니다.
- OpenAI의 출력 사용량에는 화면에 보이지 않는 토큰도 포함됩니다. 답의 글자 수로 사용량을 거꾸로 계산하면 안 됩니다.
- Anthropic 문서에 따르면 서버 도구를 쓰는 요청은 모델을 여러 번 부를 수 있어, `output_tokens`가 `max_tokens`보다 **커질 수 있습니다.** 이런 기능은 예약이 완전한 상한이 아닙니다.

그래서 `settle`은 실제 값이 예약보다 커도 잘라 내지 않고 그대로 적습니다. 한도를 조금 넘을 수는 있지만, 장부가 사실과 달라지는 것보다 낫습니다. 넘긴 뒤의 다음 요청은 거절됩니다.

### 스트리밍은 사용량이 마지막에 옵니다

OpenAI Chat Completions는 `stream_options`에 `include_usage`를 켜면 마지막 조각에 전체 사용량을 담아 줍니다. 문서는 스트림이 끊기거나 취소되면 이 조각을 **받지 못할 수 있다**고 안내합니다. 사용자가 중지 버튼을 누른 요청이 바로 이 경우이므로 `unknown`으로 처리합니다.

Anthropic 스트림의 `message_delta`에 든 사용량은 **누적값**입니다. 이벤트마다 더하지 말고 마지막 값을 쓰면 됩니다.

## 7. 곤란한 경우를 테스트로 고정하기

장부 코드는 평소에는 잘 도는 것처럼 보여서, 드문 경우를 테스트로 남겨 두는 편이 안전합니다. 그중 세 개입니다.

```python
    def test_second_settle_is_ignored(self):
        self.reserve("a")
        self.assertTrue(self.led.settle("a", 900))
        self.assertFalse(self.led.settle("a", 100))
        self.assertEqual(self.led.used("kim", DAY), 900)

    def test_settle_after_midnight_stays_on_reserved_day(self):
        self.reserve("a", now=datetime(2026, 12, 20, 23, 59, 50, tzinfo=KST))
        self.led.settle("a", 900)
        self.assertEqual(self.led.used("kim", DAY), 900)
        self.assertEqual(self.led.used("kim", "2026-12-21"), 0)

    def test_crashed_request_keeps_charge_until_late_settle(self):
        self.reserve("a")
        self.assertEqual(self.led.sweep(NOON + timedelta(seconds=60)), 0)
        self.assertEqual(self.led.sweep(NOON + timedelta(seconds=121)), 1)
        self.assertEqual(self.led.used("kim", DAY), 2000)
        self.assertTrue(self.led.settle("a", 900))
        self.assertEqual(self.led.used("kim", DAY), 900)
```

- **정산이 두 번 불리면** 처음 값만 남습니다.
- **자정을 넘긴 요청**은 예약한 날에 정산됩니다. 날짜를 예약할 때 한 번만 정하므로, 20일의 예약이 남은 채 21일 사용량으로 적히는 일이 없습니다.
- **서버가 중간에 죽은 요청**은 `reserved`로 남습니다. 기한이 지나면 `sweep`이 `unknown`으로 옮기고, 뒤늦게 사용량을 알게 되면 그때 정산할 수 있습니다.

나머지는 한도 초과, 다른 사용자와의 분리, 같은 요청 번호, 예약보다 큰 실제 사용량, 그리고 5번의 실패 처리입니다.

```text
Ran 11 tests in 0.019s

OK
```

`sweep`은 1분에 한 번 정도 주기 작업으로 돌리면 됩니다. 예약 기한(`ttl`)은 LLM 호출의 전체 시간 제한보다 길게 잡으세요. 짧으면 아직 진행 중인 요청이 `unknown`으로 바뀝니다. 이 예제에서는 그래도 나중에 정산되지만, `unknown` 수를 장애 신호로 쓰기 어려워집니다.

## 8. 운영할 때 정해 둘 것

**요청 번호는 호출 한 번마다 하나입니다.** 버튼을 두 번 눌러 같은 번호가 오면 `DuplicateRequest`로 막힙니다. 반면 실패한 뒤의 재시도는 토큰을 새로 쓰는 별개의 호출이므로 `주문번호-1`, `주문번호-2`처럼 번호를 새로 붙여 따로 예약합니다.

**거절할 때는 이유를 알려 줍니다.** `QuotaExceeded`에 남은 토큰이 들어 있으니 "오늘 사용량을 거의 다 썼습니다. 내일 0시에 초기화됩니다"처럼 안내할 수 있습니다. 남은 양이 있는데 요청이 커서 막힌 경우라면 글을 줄여 달라고 안내하는 편이 낫습니다.

**`unknown`의 비율을 지켜봅니다.** 갑자기 늘면 타임아웃이나 배포 중 종료를 의심할 수 있습니다. 우리 쪽 장애로 생긴 `unknown`이 확인되면 사용자에게 돌려줄지도 미리 정해 두세요.

```sql
SELECT state, COUNT(*), SUM(reserved), SUM(charged)
FROM llm_usage
WHERE day = '2026-12-20'
GROUP BY state;
```

## 9. 한계와 주의할 점

### 토큰 수는 비용이 아닙니다

이 예제는 입력과 출력을 똑같이 1토큰으로 셉니다. 실제 요금은 모델, 입력·출력, 캐시 여부에 따라 단가가 다릅니다. 비용으로 한도를 걸려면 토큰 대신 금액을 **정수 단위**로 바꿔 예약하고 정산하세요. 계산 방법은 [Claude API 토큰 비용](/2026/11/24/claude-api-token-cost/) 글에 정리했습니다.

### 제공사 쪽 지출 한도도 함께 겁니다

이 장부는 우리 코드를 거친 호출만 압니다. 배치 작업이나 다른 서버가 장부를 거치지 않고 호출하면 잡히지 않습니다. OpenAI와 Anthropic은 콘솔에서 조직의 지출 한도를 설정하는 기능을 제공하니, 마지막 안전망으로 같이 쓰세요.

### 서버가 여러 대면 SQLite로는 부족합니다

SQLite의 WAL 모드는 모든 프로세스가 **같은 컴퓨터**에 있어야 하고 네트워크 파일 시스템에서는 동작하지 않습니다. 서버가 여러 대라면 함께 쓰는 데이터베이스로 옮겨야 합니다. 예약·정산·모름이라는 상태 구조는 그대로 쓸 수 있습니다.

### 사용 기록도 개인정보가 될 수 있습니다

누가 언제 얼마나 썼는지는 그 자체로 민감할 수 있습니다. 예제 표에는 질문과 답을 넣지 않았습니다. 사용자 번호도 이메일 대신 내부 번호를 쓰고, 보관 기간은 회사 규정에 맞춰 정하세요.

## 마무리

- "확인 → 호출 → 기록" 순서는 동시에 들어온 요청을 막지 못합니다. 호출 전에 최대치를 예약하세요.
- 예약은 `BEGIN IMMEDIATE`로 짧게 끝내고, LLM 호출은 트랜잭션 밖에서 합니다.
- 끝나는 모양은 정산·반환·모름 세 가지로 나눕니다. 사용량을 모르면 예약을 돌려주지 않습니다.
- `max_tokens`를 너무 크게 잡으면 실제로는 적게 쓰면서도 많은 요청을 거절합니다. `reserved`와 `charged`를 비교해 조정하세요.
- 정산은 예약한 날짜에, 한 번만, 실제 값 그대로 적습니다.

이미 사용량을 기록하고 있다면 기록하는 위치부터 확인해 보세요. LLM 호출 **뒤에만** 기록한다면, 동시에 들어온 요청에는 한도가 걸리지 않는 상태입니다.

## 참고 자료

- OpenAI, [Rate limits](https://developers.openai.com/api/docs/guides/rate-limits)
- OpenAI, [Counting tokens](https://developers.openai.com/api/docs/guides/token-counting)
- OpenAI, [Chat Completions streaming events](https://developers.openai.com/api/reference/resources/chat/subresources/completions/streaming-events/)
- Anthropic, [Token counting](https://platform.claude.com/docs/en/build-with-claude/token-counting)
- Anthropic, [Create a Message](https://platform.claude.com/docs/en/api/messages/create)
- Anthropic, [Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming)
- Anthropic, [Rate limits](https://platform.claude.com/docs/en/api/rate-limits)
- Ollama, [Usage](https://docs.ollama.com/api/usage)
- SQLite, [Transaction](https://www.sqlite.org/lang_transaction.html), 2026-02-18
- SQLite, [Result and Error Codes](https://www.sqlite.org/rescode.html)
- SQLite, [Write-Ahead Logging](https://www.sqlite.org/wal.html)
- Python Software Foundation, [sqlite3 — DB-API 2.0 interface for SQLite databases](https://docs.python.org/3/library/sqlite3.html), 2026-12-20
