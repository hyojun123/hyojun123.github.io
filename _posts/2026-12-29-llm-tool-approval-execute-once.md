---
layout: post
title: 'LLM 도구 호출 사람 승인 받기: 승인한 인자 그대로 한 번만 실행하는 SQLite 승인 대기 테이블'
author : 효준
date: 2026-12-29 17:00
tags: [ai]
image: /files/covers/openapi.png
---

## "승인" 버튼만 붙이면 끝일까

LLM이 주문을 조회하는 것과 환불하는 것은 무게가 다릅니다. 조회는 틀려도 다시 하면 되지만, 나간 돈과 보낸 메일은 되돌리기 어렵습니다. 그래서 환불이나 발송 같은 도구 앞에는 사람의 승인을 두곤 합니다.

그런데 승인 버튼을 붙이고 나면 새로운 질문이 생깁니다. 담당자가 본 금액과 실제로 환불된 금액이 같은가, 버튼을 두 번 누르거나 작업자가 여럿이면 몇 번 환불되는가, 점심을 먹고 와서 누른 승인이 아직 유효한가, 환불 직후 서버가 죽으면 다시 실행해도 되는가. 버튼이 아니라 그 뒤의 **저장과 실행**이 답해야 할 질문입니다.

이 글에서는 승인 요청을 SQLite 테이블 하나에 저장하고, 승인한 인자를 그대로, 한 작업자만 실행하는 코드를 만듭니다. 결과를 알 수 없을 때 어떻게 멈출지도 함께 다룹니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, Python 3.15.2에서 직접 돌려 본 것입니다. 추가 패키지는 쓰지 않았습니다. 주제가 "모델이 도구를 요청한 다음"이라 Ollama나 실제 LLM은 실행하지 않고, 정해 둔 값을 내놓는 가짜 LLM 함수를 썼습니다. 결과는 환경에 따라 달라질 수 있고, 주문과 담당자는 모두 지어낸 것입니다.

## 1. 무엇을 승인받을까

OWASP의 LLM 애플리케이션 위험 목록은 "과도한 권한(Excessive Agency)" 항목에서 영향이 큰 작업은 실행 전에 사람이 승인하게 하라고 권합니다. 그렇다고 모든 호출에 승인을 붙이면 곧 내용을 읽지 않고 누르게 됩니다. AWS의 에이전트 설계 지침도 위험도를 가리지 않고 전부 사람에게 보내는 것을 피해야 할 방식으로 꼽습니다.

같은 AWS 지침이 제시하는 기본선을 도구 예시와 함께 옮기면 이렇습니다.

| 작업 | 처리 | 도구 예시 |
|---|---|---|
| 읽기 전용 | 승인 없이 실행 | 주문 조회 |
| 위험이 낮은 쓰기 | 한 사람이 승인 | 문의에 태그 달기 |
| 금전 거래, 삭제, 외부 발송 | 더 엄격한 승인 | 환불, 고객 메일 |

이 구분은 모델이 아니라 **코드**에 적습니다. 모델에게 "위험하면 승인을 요청해"라고 맡기면, 문의 내용에 섞인 지시문이 그 판단까지 흔들 수 있기 때문입니다. AWS 지침도 위험 분류의 기준은 규칙 같은 결정적 로직이어야 한다고 설명합니다. 지시문이 섞여 드는 문제는 [프롬프트 인젝션 방어](/2026/12/05/prompt-injection-hidden-instructions-defense/)에서 다뤘습니다.

## 2. 가장 흔한 실수: "예"만 기억하기

대화 기록에 "승인됨"만 남기고 모델을 다시 불러 도구를 실행하게 하는 방식이 있습니다. 이러면 모델이 인자를 **다시 만들어 냅니다**. 처음에는 30,000원, 두 번째에는 33,000원을 내놓도록 정해 둔 가짜 LLM으로 두 방식을 비교했습니다.

```text
1) 다시 생성: 승인 화면 30000 / 실제 환불 33000
   저장한 인자: 승인 화면 30000 / 실제 환불 30000
```

일부러 다른 값을 내게 했으니 실제 모델이 얼마나 자주 이러는지를 보여 주는 결과는 아닙니다. 요점은 첫 번째 방식에 값이 달라져도 **막을 장치가 없다**는 것입니다. 승인은 "환불해도 된다"가 아니라 "A-1002 주문을 30,000원 환불해도 된다"여야 하고, 그러려면 승인받은 인자를 저장했다가 그대로 써야 합니다.

## 3. 승인 요청을 테이블에 저장하기

요청 한 건은 다음 상태를 거칩니다. 실선은 정상적인 진행이고, 점선은 나중에 사실을 확인했을 때만 지나는 길입니다.

<img src="{{ site.baseurl }}/files/llm-tool-approval-execute-once/approval-states.svg" alt="승인 요청의 상태 변화도. pending에서 승인하면 approved, 거절하면 rejected가 된다. approved를 작업자가 선점하면 running이 되고, 결과에 따라 succeeded, failed, unknown으로 나뉜다. pending과 approved는 기한이 지나면 expired가 된다. unknown은 같은 키로 조회해 처리된 것을 확인했을 때만 succeeded가 된다." style="max-width:100%;height:auto;">

`approvals.py`로 저장합니다.

```python
import json
import sqlite3
import time
import uuid

SCHEMA = """
CREATE TABLE IF NOT EXISTS approvals (
  id           TEXT PRIMARY KEY,
  run_id       TEXT NOT NULL,
  call_id      TEXT NOT NULL,
  requested_by TEXT NOT NULL,
  tool         TEXT NOT NULL,
  args         TEXT NOT NULL,
  status       TEXT NOT NULL DEFAULT 'pending' CHECK (status IN
    ('pending','approved','rejected','expired','running','succeeded','failed','unknown')),
  expires_at   REAL NOT NULL,
  decided_by   TEXT,
  decided_at   REAL,
  started_at   REAL,
  result       TEXT,
  UNIQUE (run_id, call_id)
);
CREATE TRIGGER IF NOT EXISTS approvals_frozen
BEFORE UPDATE OF id, run_id, call_id, requested_by, tool, args, expires_at ON approvals
BEGIN SELECT RAISE(ABORT, '승인 요청의 내용은 바꿀 수 없습니다'); END;
"""


class Rejected(Exception):
    """상대 시스템이 처리하지 않았다고 분명히 답한 경우"""


def connect(path):
    con = sqlite3.connect(path, isolation_level=None)   # 문장 하나가 곧 트랜잭션
    con.row_factory = sqlite3.Row
    con.executescript(SCHEMA)
    return con


def get(con, approval_id):
    return con.execute("SELECT * FROM approvals WHERE id=?", (approval_id,)).fetchone()
```

세 군데를 눈여겨봐 주세요.

- **`UNIQUE (run_id, call_id)`**: 에이전트가 같은 단계를 재시도해도 승인 요청이 두 개 생기지 않습니다.
- **트리거**: 도구, 인자, 기한은 저장한 뒤에 바꿀 수 없습니다. 담당자가 본 내용과 실행할 내용이 같다는 것을 DB가 지켜 줍니다. 금액을 고치고 싶으면 거절하고 새 요청을 만듭니다.
- **`isolation_level=None`**: 파이썬이 트랜잭션을 몰래 열지 않게 해서, `UPDATE` 한 문장이 곧바로 확정됩니다. 외부 API를 기다리는 동안 DB 잠금을 붙들지 않으려는 것입니다.

저장 함수는 형식과 업무 규칙부터 확인합니다. 주문 금액을 넘는 환불을 사람에게 보여 줄 이유가 없습니다.

```python
def propose(con, tools, run_id, call_id, user, tool, args, ttl=1800, now=time.time):
    tools[tool]["check"](**args)                        # 형식과 업무 규칙을 먼저 확인
    text = json.dumps(args, ensure_ascii=False, sort_keys=True)
    con.execute(
        "INSERT INTO approvals (id, run_id, call_id, requested_by, tool, args, expires_at)"
        " VALUES (?,?,?,?,?,?,?) ON CONFLICT (run_id, call_id) DO NOTHING",
        (str(uuid.uuid4()), run_id, call_id, user, tool, text, now() + ttl))
    row = con.execute("SELECT * FROM approvals WHERE run_id=? AND call_id=?",
                      (run_id, call_id)).fetchone()
    if (row["tool"], row["args"]) != (tool, text):
        raise ValueError("같은 call_id에 다른 내용이 들어왔습니다")
    return row["id"]
```

`tools`는 도구마다 함수를 묶은 사전입니다. `check`는 금액과 환불 가능 잔액 확인, `run`은 실제 실행, `lookup`은 처리 기록 조회, `can_approve`는 승인 권한 확인을 맡습니다.

## 4. 승인 화면과 결정 처리

승인 화면에는 **DB에 저장한 `args`를 코드가 읽어** 보여 줍니다. 모델이 쓴 "고객님께 배송비를 돌려드립니다" 같은 요약만 띄우면, 요약과 인자가 다를 때 담당자가 알 방법이 없습니다. 모델의 설명은 참고용으로 따로 표시하고, HTML로 그릴 때는 인자도 이스케이프하세요.

브라우저에서 서버로 돌아오는 것은 요청 ID와 승인 여부뿐입니다. 금액이나 도구 이름을 함께 받아 쓰면 안 됩니다. OpenAI Agents SDK 문서도 클라이언트가 보낸 대체 인자를 받지 말고, 승인자의 신원 역시 요청 본문이 아니라 세션에서 확인하라고 안내합니다.

```python
def decide(con, tools, approval_id, reviewer, approve, now=time.time):
    row = get(con, approval_id)
    if row is None or not tools[row["tool"]]["can_approve"](reviewer, row):
        raise PermissionError("이 요청을 결정할 권한이 없습니다")
    changed = con.execute(
        "UPDATE approvals SET status=?, decided_by=?, decided_at=?"
        " WHERE id=? AND status='pending' AND expires_at>?",
        ("approved" if approve else "rejected", reviewer, now(), approval_id, now())).rowcount
    return changed == 1
```

예제의 권한 규칙은 두 가지입니다. 요청한 본인은 승인할 수 없고, 담당자마다 승인할 수 있는 금액에 한도가 있습니다.

```python
LIMITS = {"minji": 50_000, "lead": 500_000}             # 담당자별 환불 승인 한도


def can_approve(reviewer, row):
    amount = json.loads(row["args"])["amount"]
    return reviewer != row["requested_by"] and amount <= LIMITS.get(reviewer, 0)
```

`WHERE status='pending'` 덕분에 두 담당자가 동시에 눌러도 먼저 처리된 결정 하나만 남습니다. `decide`가 `False`를 돌려주면 화면에는 "이미 처리됐거나 기한이 지난 요청입니다"라고 알려 주면 됩니다.

## 5. 한 작업자만 실행하기

실행에서 가장 중요한 것은 첫 문장입니다. 상태를 읽고 나서 바꾸는 대신, **조건을 건 `UPDATE` 하나로 선점**합니다.

```python
def execute(con, tools, approval_id, now=time.time):
    rows = con.execute(
        "UPDATE approvals SET status='running', started_at=?"
        " WHERE id=? AND status='approved' AND expires_at>? RETURNING tool, args",
        (now(), approval_id, now())).fetchall()
    if not rows:
        return None                                     # 다른 작업자가 가져갔거나 실행할 수 없음
    tool, args = tools[rows[0]["tool"]], json.loads(rows[0]["args"])
    try:
        tool["check"](**args)                           # 기다리는 동안 상황이 바뀌었는지
    except Exception as exc:                            # 아직 부르지 않았으니 실패가 확실하다
        finish(con, approval_id, "running", "failed", {"error": str(exc)})
        return "failed"
    try:
        status, result = "succeeded", tool["run"](**args, key=approval_id)
    except Rejected as exc:
        status, result = "failed", {"error": str(exc)}
    except Exception as exc:                            # 타임아웃 등: 처리됐는지 모른다
        status, result = "unknown", {"error": type(exc).__name__}
    finish(con, approval_id, "running", status, result)
    return status


def finish(con, approval_id, before, status, result):
    return con.execute(
        "UPDATE approvals SET status=?, result=? WHERE id=? AND status=?",
        (status, json.dumps(result, ensure_ascii=False), approval_id, before)).rowcount == 1
```

SQLite의 `RETURNING`은 3.35.0부터 쓸 수 있고, 바뀐 행을 바로 돌려줍니다. 그래서 선점과 인자 읽기가 한 문장으로 끝납니다. 작업자 8개가 같은 요청을 동시에 실행하는 상황을 20번씩 돌려 실행 횟수를 세어 봤습니다.

| 방식 | 요청 한 건이 실행된 횟수(20번 모두) |
|---|---:|
| `SELECT`로 확인한 뒤 `UPDATE` | 8번 |
| 조건을 건 `UPDATE` | 1번 |

첫 번째 방식은 틈이 잘 보이도록 확인과 변경 사이에 0.01초를 쉬게 했습니다. 실제로는 이보다 드물게 겹치겠지만, 드물다는 것은 테스트에서 놓치기 쉽다는 뜻이기도 합니다.

### 실행 직전에 한 번 더 확인하는 이유

승인을 기다리는 사이에 세상이 바뀝니다. 같은 주문에 환불 요청이 두 건 올라와 모두 승인됐다면, 두 번째를 실행할 때는 환불할 금액이 남아 있지 않습니다. LangGraph 문서도 오래 멈췄다가 이어 갈 때는 가격이나 재고 같은 외부 상태를 다시 읽고 나서 변경 작업을 하라고 권합니다.

그래서 `check`를 요청할 때와 실행 직전에 두 번 부릅니다. 테스트에서 두 번째 환불은 `failed`로 끝났고 환불은 1건만 남았습니다. 다만 확인과 실행 사이에도 짧은 틈은 있으니, 잔액 초과는 환불 시스템에서도 막아야 합니다.

## 6. 실행했는지 모를 때는 멈추기

외부 API에는 성공과 실패 말고 세 번째 결과가 있습니다. **모름**입니다. 타임아웃이 났을 때 상대는 이미 환불을 끝냈을 수도 있습니다. 그래서 `failed`는 상대가 처리하지 않았다고 분명히 답했거나 아직 부르지 않은 경우에만 쓰고, 나머지는 `unknown`으로 둡니다.

처음 짠 코드에서 저도 이 구분을 틀렸습니다. `check`와 `run`을 한 `try`에 넣고 `ValueError`를 모두 `failed`로 처리했는데, 파이썬의 JSON 해석 오류도 `ValueError`의 한 종류입니다. 환불은 됐는데 응답이 깨진 경우까지 "처리 안 됨"으로 기록될 뻔했습니다. 지금 코드가 `try`를 둘로 나눈 이유입니다.

작업자가 통째로 죽으면 예외조차 남지 않습니다. 이때는 `running`에 오래 머문 요청을 찾아 `unknown`으로 옮긴 뒤, 상대 시스템에 기록이 있는지 조회합니다.

```python
def sweep(con, stuck_after=300, now=time.time):
    con.execute("UPDATE approvals SET status='expired'"
                " WHERE status IN ('pending','approved') AND expires_at<=?", (now(),))
    con.execute("UPDATE approvals SET status='unknown'"
                " WHERE status='running' AND started_at<=?", (now() - stuck_after,))


def reconcile(con, tools, approval_id):
    row = get(con, approval_id)
    if row["status"] != "unknown":
        return row["status"]
    found = tools[row["tool"]]["lookup"](approval_id)   # 같은 키로 처리된 기록이 있는가
    if found is None:
        return "unknown"                                # 없다고 바로 재실행하지 않는다
    finish(con, approval_id, "unknown", "succeeded", found)
    return "succeeded"
```

환불 직후 프로세스를 강제로 끝낸 결과입니다.

```text
3) 종료 코드 9 / 상태 running / 환불 1 건
   다시 실행: None
   정리 뒤 상태: unknown
   조회 뒤 상태: succeeded / 환불 1 건
```

`running`을 `approved`로 되돌려 재시도했다면, 중복을 막아 주지 않는 API에서는 두 번 환불됐을 상황입니다.

### 승인 ID를 멱등키로 쓰기

`run`에 넘긴 `key=approval_id`가 마지막 안전장치입니다. 상대 API가 멱등키를 지원하면 승인 한 건은 그쪽에서도 한 건으로 처리됩니다. Stripe 문서는 연결 오류가 나면 같은 키로 요청을 안전하게 다시 보낼 수 있다고 설명하고, 키로는 V4 UUID를 권합니다. 승인 ID를 `uuid4`로 만든 이유입니다.

조회 기능이 없는 API라면 `reconcile`에서 조회하는 대신 같은 키로 다시 요청하는 방법이 있습니다. 이때는 키의 보관 기간을 확인하세요. Stripe API v1은 24시간이 지난 키를 지울 수 있고, 지워진 키로 보내면 새 요청으로 처리합니다. 자세한 내용은 [멱등키로 중복 결제 막기](/2026/12/04/idempotency-key-duplicate-payment/)에 정리했습니다.

메일처럼 멱등키도 조회도 없는 도구라면 `unknown`은 사람이 발송 기록을 보고 판단해야 합니다. 이 경우 "정확히 한 번"은 보장할 수 없고, **자동으로 두 번 보내지 않는 것**까지가 코드가 할 수 있는 일입니다.

## 7. 결과를 모델에게 돌려주기

승인은 몇 분이 걸릴 수도, 몇 시간이 걸릴 수도 있습니다. 그동안 프로세스가 기다릴 필요는 없습니다. 대화 기록을 `run_id`와 함께 저장하고 실행을 끝냈다가, 요청이 모두 정리되면 도구 결과를 붙여 모델을 다시 부릅니다.

```python
FINAL = {"rejected", "expired", "succeeded", "failed"}


def tool_results(con, run_id):
    rows = con.execute("SELECT * FROM approvals WHERE run_id=? ORDER BY rowid", (run_id,)).fetchall()
    if any(r["status"] not in FINAL for r in rows):
        return None                                     # 아직 모델을 다시 부를 때가 아니다
    return [{"role": "tool", "call_id": r["call_id"], "content": json.dumps(
        {"status": r["status"], "args": json.loads(r["args"]),
         "result": json.loads(r["result"] or "null")}, ensure_ascii=False)} for r in rows]
```

앞의 실험에서 모델에게 돌아갈 내용은 이렇습니다.

```json
{"status": "succeeded", "args": {"amount": 30000, "order_id": "A-1002"}, "result": {"refund_no": 1, "amount": 30000}}
```

여기서 모델이 하는 일은 **결과를 설명하는 것뿐**입니다. 도구는 이미 코드가 실행했습니다. 거절된 요청도 `rejected`라고 분명히 돌려줘야 모델이 "환불했습니다"라고 답할 여지가 줄어듭니다. 모델이 다시 환불을 요청하더라도 `call_id`가 새로 붙으므로 새 승인을 받아야 합니다. 거절 뒤 같은 요청을 되풀이하는 문제는 [에이전트 무한 반복 막기](/2026/12/28/agent-loop-stop-conditions/)의 방법으로 끊으세요.

## 8. 프레임워크를 쓴다면 확인할 것

이미 승인 기능이 있는 도구도 많습니다. 2026년 12월 29일에 공식 문서를 열어 확인한 내용입니다.

| 도구 | 승인을 거는 방법 | 오래 기다릴 때 |
|---|---|---|
| OpenAI Agents SDK(Python) | 도구에 `needs_approval` | `RunState`를 직렬화해 저장 |
| Claude Agent SDK | `canUseTool` 콜백 | `PreToolUse` 훅에서 `defer`를 돌려주고 나중에 재개 |
| LangChain | 사람 승인 미들웨어(`approve`, `edit`, `reject`, `respond`) | LangGraph의 `interrupt`로 멈췄다가 재개 |

어떤 것을 쓰든 다음은 직접 챙겨야 합니다.

1. **같은 승인으로 두 번 재개되지 않는가.** OpenAI Agents SDK 문서는 동시에 들어오거나 다시 보낸 결정이 같은 상태를 두 번 재개하지 못하도록 저장소에서 원자적으로 처리하라고 안내합니다. 5장의 조건부 `UPDATE`가 그 역할입니다.
2. **재개할 때 앞의 코드가 다시 도는가.** LangGraph는 `interrupt`를 부른 노드를 처음부터 다시 실행합니다. 메일 발송을 `interrupt` 앞에 두면 재개할 때 또 나갈 수 있습니다.
3. **승인하면서 인자를 고칠 수 있는가.** LangChain 문서는 인자를 크게 고치면 모델이 접근을 다시 판단해 도구를 여러 번 실행할 수 있다고 경고합니다. 고친 값은 검증도 다시 거쳐야 합니다.

## 9. 테스트로 고정할 것

승인 코드는 평소에는 잘 돌다가 드문 순간에 틀립니다. 그래서 하면 안 되는 일을 테스트로 적어 둡니다. 전체 13개 가운데 두 개입니다. `self.execute`와 `self.decide`는 앞의 함수에 가짜 시계를 넣어 부르는 도우미입니다.

```python
    def test_승인한_인자로_한_번만_실행한다(self):
        i = self.propose()
        self.assertTrue(self.decide(i))
        self.assertEqual([self.execute(i), self.execute(i)], ["succeeded", None])
        self.assertEqual(self.shop.lookup(i)["amount"], 30000)
        self.assertEqual(self.refunds(), 1)

    def test_기다리는_동안_환불됐으면_실행하지_않는다(self):
        a, b = self.propose("c1"), self.propose("c2")
        self.decide(a), self.decide(b)
        self.assertEqual([self.execute(a), self.execute(b)], ["succeeded", "failed"])
        self.assertEqual(self.refunds(), 1)
```

13개가 모두 통과했습니다. 테스트가 제 역할을 하는지도 보려고 상태 조건, 기한, 권한 확인, 트리거 같은 방어 코드를 하나씩 뺀 11가지 경우를 돌렸고, 모두 한 개 이상의 테스트가 실패했습니다. 자기 코드에 옮길 때도 `WHERE` 조건을 하나 지워 보고 테스트가 실패하는지 확인해 보세요.

## 10. 한계와 주의할 점

- **사람의 판단까지 보장하지는 않습니다.** 코드는 본 대로 실행되게 할 뿐, 담당자가 제대로 읽었는지는 알 수 없습니다. 승인까지 걸린 시간과 거절 비율을 보면서, 거의 읽지 않고 누르는 작업이라면 화면이나 승인 대상을 바꾸세요.
- **SQLite는 한 서버용 예제입니다.** 여러 서버가 함께 쓴다면 PostgreSQL 같은 DB 서버로 옮기세요. 조건부 `UPDATE` 방식은 그대로 쓸 수 있고, 대기 중인 작업을 꺼내는 방법은 [PostgreSQL 작업 큐](/2026/12/29/postgres-job-queue-skip-locked/)를 참고하세요.
- **트리거는 실수를 막는 장치입니다.** DB를 직접 고칠 권한이 있는 사람은 트리거도 지울 수 있습니다. 감사 기록이 필요하다면 별도로 남기고 접근 권한을 나누세요.
- **느린 작업자를 죽은 것으로 오해할 수 있습니다.** `stuck_after`는 도구의 타임아웃보다 넉넉히 길게 잡으세요. 예제의 300초와 승인 기한 30분은 기준값이 아니라 예시입니다.
- **승인 기록에도 개인정보가 있습니다.** 메일 주소나 본문이 `args`에 그대로 남습니다. 보관 기간과 볼 수 있는 사람은 사내 규정에 맞추고, 환불 승인 한도 같은 규칙도 담당 부서의 기준을 따르세요.

## 마무리

- 승인 여부가 아니라 **승인한 인자**를 저장하고, 모델에게 다시 만들게 하지 마세요.
- 승인 화면은 저장한 인자로 그리고, 클라이언트에서는 요청 ID와 결정만 받으세요.
- 실행은 `WHERE status='approved'`를 건 `UPDATE` 하나로 선점하세요.
- 기한을 두고, 실행 직전에 조건을 다시 확인하세요.
- 결과를 모르면 `unknown`으로 멈추고, 승인 ID를 멱등키로 써서 확인하세요.

이미 승인 버튼이 있다면 가장 먼저 "승인 뒤에 실행되는 인자는 어디서 오는가"를 따라가 보세요. 모델의 새 응답에서 온다면 그 부분부터 바꾸는 것이 좋습니다. 도구 호출의 기본은 [LLM 도구 호출](/2026/12/04/llm-tool-calling-structured-output/) 글에 있습니다.

## 참고 자료

- OWASP, [LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
- AWS, [AGENTSEC04-BP02 Human-in-the-loop for critical decisions](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentsec04-bp02.html)
- OpenAI, [Human-in-the-loop - OpenAI Agents SDK](https://openai.github.io/openai-agents-python/human_in_the_loop/)
- Anthropic, [Handle approvals and user input](https://code.claude.com/docs/en/agent-sdk/user-input)
- LangChain, [Human-in-the-loop](https://docs.langchain.com/oss/python/langchain/human-in-the-loop)
- LangChain, [Interrupts - LangGraph](https://docs.langchain.com/oss/python/langgraph/interrupts)
- Stripe, [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- SQLite, [RETURNING](https://www.sqlite.org/lang_returning.html)
