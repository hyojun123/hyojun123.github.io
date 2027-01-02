---
layout: post
title: '챗봇 대화 기록 DB 설계: 메시지 순서, 답 다시 만들기, 도구 호출, 삭제 요청까지 SQLite로'
author : 효준
date: 2027-01-02 17:00
tags: [ai]
image: /files/covers/neuron.jpg
---

## 대화 기록 테이블, 컬럼 네 개면 될까

챗봇을 만들 때 대화 기록 테이블은 보통 이렇게 시작합니다. 대화 ID, 역할, 내용, 작성 시각. 저장하고 시각순으로 읽어 LLM에 보내면 잘 동작합니다.

문제는 기능이 붙으면서 생깁니다. "답 다시 만들기"를 누르면 옛 답은 지워야 할까요? 탭 두 개에서 동시에 질문하면 어느 쪽이 다음 메시지일까요? 도구를 부르다 서버가 죽은 대화는 다시 이어 갈 수 있을까요? 사용자가 기록을 지워 달라고 하면 어디까지 지워야 할까요?

이 글에서는 이 네 가지를 처음부터 받아 낼 수 있는 SQLite 테이블을 만들고, 테스트로 확인합니다. 테이블은 작지만 나중에 바꾸기 어려운 결정이 몇 가지 들어 있습니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, Python 3.15.2, SQLite 3.54.1에서 직접 돌려 본 것입니다. 추가 패키지는 쓰지 않았습니다. 저장 방식이 주제라서 Ollama나 실제 LLM은 실행하지 않고 답을 미리 적어 두었습니다. 대화 내용은 모두 지어낸 것이고, 결과는 환경에 따라 달라질 수 있습니다.

## 1. 왜 서버가 기록을 갖고 있어야 할까

LLM은 앞 대화를 기억하지 않습니다. Anthropic 문서는 Messages API가 기본적으로 상태를 저장하지 않으므로 요청마다 대화 전체를 보내라고 설명합니다. Ollama의 채팅 API도 `messages` 배열로 대화 기록을 받습니다.

제공사가 대화를 대신 보관해 주는 기능도 있습니다. 다만 보관 기간은 기능마다 다릅니다. OpenAI 문서를 보면 응답 객체는 기본 30일 동안 저장되고, Conversations API의 항목에는 이 30일 제한이 적용되지 않습니다. 사용자에게 지난 대화를 보여 주고 삭제 요청까지 처리해야 한다면, 원본은 내 DB에 두는 편이 다루기 쉽습니다.

그래서 이 테이블은 두 가지 일을 합니다. 하나는 **화면에 보여 줄 기록**이고, 다른 하나는 **LLM에 다시 보낼 기록**입니다. 둘은 비슷하지만 같지 않습니다. 실패한 답이나 예전 버전의 답은 화면에는 필요해도 모델에 보내면 안 됩니다.

## 2. 시각으로 정렬하면 안 되는 이유

가장 흔한 방식은 `ORDER BY created_at`입니다. 그런데 질문과 답이 같은 시각으로 저장되면 순서를 정할 근거가 없습니다. 시각을 초 단위로 저장하고 ID를 무작위 문자열로 만든 경우를 재현했습니다.

```text
1) 같은 시각에 저장된 메시지를 시각으로 정렬
   ['답', '질문']
```

답이 질문보다 앞에 왔습니다. 서버가 여러 대면 시계 차이로도 같은 일이 생길 수 있습니다. 작성 시각은 화면에 표시하는 용도로만 쓰고, 순서는 따로 저장해야 합니다.

순번 컬럼(1, 2, 3…)을 두는 방법도 있습니다. 하지만 "답 다시 만들기"가 들어오는 순간 2번이 두 개가 됩니다. 그래서 여기서는 순번 대신 **바로 앞 메시지의 ID**를 저장합니다. 메시지마다 `parent_id`를 두고, 대화에는 지금 보고 있는 마지막 메시지를 `head_id`로 적어 둡니다.

<img src="{{ site.baseurl }}/files/chat-history-db-schema-sqlite/message-tree.svg" alt="답을 다시 만든 뒤의 메시지 연결 구조. 1번 질문 아래에 2번 첫 답과 5번 새 답이 나란히 달려 있다. 2번 아래로는 3번 이어서, 4번 이어진 답이 계속된다. 대화의 head_id는 5번을 가리키므로 LLM에는 1번과 5번만 보내고, 2·3·4번은 남아 있지만 보내지 않는다. 옛 답으로 돌아가면 head_id가 4로 바뀐다." style="max-width:100%;height:auto;">

`head_id`에서 부모를 따라 올라가면 지금 대화가 나옵니다. 옛 답은 지우지 않아도 자연스럽게 빠집니다.

## 3. 테이블 만들기

아래 코드 조각은 이어 붙이면 `chatdb.py` 파일 하나가 됩니다.

```python
import json
import sqlite3
import time

SCHEMA = """
CREATE TABLE IF NOT EXISTS conversations (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id    TEXT NOT NULL,
  head_id    INTEGER,
  created_at REAL NOT NULL
);
CREATE INDEX IF NOT EXISTS conv_user ON conversations(user_id);

CREATE TABLE IF NOT EXISTS messages (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  conversation_id INTEGER NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  parent_id       INTEGER,
  role            TEXT NOT NULL CHECK (role IN ('user','assistant')),
  content         TEXT NOT NULL DEFAULT '',
  status          TEXT NOT NULL CHECK (status IN ('streaming','complete','stopped','failed')),
  request_key     TEXT,
  model           TEXT,
  prompt_version  TEXT,
  created_at      REAL NOT NULL,
  UNIQUE (conversation_id, id),
  UNIQUE (conversation_id, request_key),
  FOREIGN KEY (conversation_id, parent_id) REFERENCES messages(conversation_id, id)
);
CREATE INDEX IF NOT EXISTS msg_parent ON messages(conversation_id, parent_id);
CREATE UNIQUE INDEX IF NOT EXISTS one_streaming
  ON messages(conversation_id) WHERE status = 'streaming';

CREATE TABLE IF NOT EXISTS tool_calls (
  message_id INTEGER NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
  call_id    TEXT NOT NULL,
  position   INTEGER NOT NULL,
  name       TEXT NOT NULL,
  args       TEXT NOT NULL,
  status     TEXT NOT NULL DEFAULT 'running' CHECK (status IN ('running','ok','error')),
  result     TEXT,
  PRIMARY KEY (message_id, call_id)
);

CREATE TABLE IF NOT EXISTS erasures (
  user_id   TEXT PRIMARY KEY,
  erased_at REAL NOT NULL
);
"""
```

눈여겨볼 곳은 다섯 군데입니다.

- **부모는 같은 대화 안에만**: 외래 키를 `(conversation_id, parent_id)` 두 컬럼으로 묶었습니다. 코드에 실수가 있어도 다른 사람의 대화에 메시지가 이어 붙지 않습니다.
- **`status`**: 답은 만들어지는 중(`streaming`), 완료, 사용자가 멈춤, 실패로 나뉩니다. 내용이 비었는지로 추측하지 않습니다.
- **`one_streaming`**: 대화마다 만들어지는 중인 답을 하나로 제한합니다. 조건에 맞는 행에만 유일성을 적용하는 부분 인덱스입니다.
- **`AUTOINCREMENT`**: 지운 메시지의 ID를 다시 쓰지 않게 합니다. ID가 재사용되면 삭제된 대화의 늦은 답이 엉뚱한 새 메시지에 저장될 수 있습니다.
- **`model`, `prompt_version`**: 이상한 답을 발견했을 때 무엇으로 만든 답인지 알 수 있습니다. 버전을 붙이는 방법은 [프롬프트를 코드에서 관리하기](/2026/12/16/prompt-files-version-template-validation/)에서 다뤘습니다.

시스템 프롬프트는 메시지로 저장하지 않았습니다. 대화마다 복사해 두면 규칙을 고쳐도 옛 대화에는 옛 규칙이 남습니다. 버전만 기록하고, 보낼 때 코드에서 앞에 붙이는 편이 관리하기 쉽습니다.

### 연결할 때마다 외래 키 켜기

```python
class Conflict(Exception):
    """화면이 보던 대화와 DB의 대화가 다르다"""


def connect(path):
    con = sqlite3.connect(path, isolation_level=None, timeout=5)
    con.row_factory = sqlite3.Row
    con.execute("PRAGMA foreign_keys = ON")     # 연결할 때마다 켠다
    con.execute("PRAGMA secure_delete = ON")    # 지운 자리를 0으로 덮는다
    con.executescript(SCHEMA)
    return con


class tx:
    """BEGIN IMMEDIATE로 시작해 성공하면 COMMIT, 예외가 나면 ROLLBACK"""
    def __init__(self, con):
        self.con = con

    def __enter__(self):
        self.con.execute("BEGIN IMMEDIATE")

    def __exit__(self, exc_type, *_):
        self.con.execute("ROLLBACK" if exc_type else "COMMIT")
```

SQLite는 하위 호환성 때문에 외래 키 검사를 **기본으로 꺼 둡니다**. 연결마다 따로 켜야 하고, 트랜잭션 도중에 켜면 오류 없이 무시됩니다. 켜지 않은 연결에서 대화를 지우면 이렇게 됩니다.

```text
2) 외래 키를 켜지 않은 연결에서 대화 삭제
   foreign_keys=0: 남은 메시지 2
   foreign_keys=1: 남은 메시지 0
```

대화 목록에서는 사라졌는데 질문과 답은 DB에 그대로 남았습니다. 오류도 나지 않으니 삭제 요청을 처리했다고 착각하기 쉽습니다. 관리용 스크립트나 DB 도구로 접속할 때도 마찬가지이므로, 연결은 반드시 `connect()` 한 곳에서만 만드세요.

## 4. 메시지 저장하기

사용자가 전송 버튼을 누르면 질문과 **빈 답**을 한 트랜잭션에 함께 저장합니다.

```python
def new_conversation(con, user_id):
    return con.execute("INSERT INTO conversations (user_id, created_at) VALUES (?,?)",
                       (user_id, time.time())).lastrowid


def _insert(con, conv, parent, role, status, content="", key=None, model=None, version=None):
    return con.execute(
        "INSERT INTO messages (conversation_id, parent_id, role, status, content,"
        " request_key, model, prompt_version, created_at) VALUES (?,?,?,?,?,?,?,?,?)",
        (conv, parent, role, status, content, key, model, version, time.time())).lastrowid


def _move_head(con, conv, old, new):
    done = con.execute("UPDATE conversations SET head_id=? WHERE id=? AND head_id IS ?",
                       (new, conv, old)).rowcount
    if not done:
        raise Conflict("다른 화면에서 대화가 먼저 바뀌었습니다")


def send(con, conv, head, text, key, model, version):
    """사용자 메시지와 빈 답을 함께 저장한다. (답 id, 새로 만들었는지)를 돌려준다"""
    with tx(con):
        old = con.execute(
            "SELECT a.id FROM messages u JOIN messages a"
            " ON a.conversation_id = u.conversation_id AND a.parent_id = u.id"
            " WHERE u.conversation_id=? AND u.request_key=? ORDER BY a.id LIMIT 1",
            (conv, key)).fetchone()
        if old:
            return old["id"], False             # 같은 전송이 두 번 온 경우
        user = _insert(con, conv, head, "user", "complete", text, key)
        answer = _insert(con, conv, user, "assistant", "streaming", model=model, version=version)
        _move_head(con, conv, head, answer)
        return answer, True


def finish(con, answer, content, status="complete", calls=()):
    """답을 확정한다. 그사이 대화가 지워졌거나 이미 확정됐으면 False"""
    with tx(con):
        done = con.execute("UPDATE messages SET content=?, status=? WHERE id=? AND status='streaming'",
                           (content, status, answer)).rowcount
        if done:
            con.executemany(
                "INSERT INTO tool_calls (message_id, call_id, position, name, args) VALUES (?,?,?,?,?)",
                [(answer, c["id"], i, c["name"], json.dumps(c["args"], ensure_ascii=False))
                 for i, c in enumerate(calls)])
        return bool(done)
```

`send()`가 막아 주는 일은 두 가지입니다.

**같은 전송이 두 번 온 경우.** 화면에서 전송할 때마다 만든 고유 값을 `request_key`로 받습니다. 네트워크 오류로 같은 요청이 다시 오면 새로 저장하지 않고 이미 있는 답의 ID를 돌려줍니다. 두 번째 반환값이 `False`면 LLM을 부르지 않고 기존 답의 상태를 보여 주면 됩니다.

**탭 두 개에서 동시에 질문한 경우.** 화면은 자기가 보고 있던 `head`를 함께 보냅니다. DB의 `head_id`와 다르면 `Conflict`가 나고, 저장하던 메시지까지 모두 취소됩니다. 화면에서는 "다른 곳에서 대화가 이어졌습니다. 새로 고쳐 주세요"라고 안내하면 됩니다.

LLM 호출은 `send()`와 `finish()` **사이**, 트랜잭션 밖에서 합니다. SQLite는 쓰기 트랜잭션이 하나뿐이라, 답을 기다리는 몇 초 동안 잡고 있으면 다른 사용자의 저장까지 밀립니다.

```python
answer, created = db.send(con, conv, head, text, request_key, "내-모델", "v3")
if created:
    try:
        reply = call_llm(db.history(con, conv, user))   # 트랜잭션 밖
        saved = db.finish(con, answer, reply)
    except Exception:
        db.finish(con, answer, "", status="failed")
        raise
```

`call_llm`은 여러분이 쓰는 호출 함수입니다. 사용자가 중간에 멈췄다면 그때까지 받은 글을 `status="stopped"`로 저장합니다. 그러면 다음 질문에서 모델도 사용자가 본 데까지를 알 수 있습니다.

## 5. 도구 호출은 결과와 짝을 맞춰 저장하기

도구 호출이 있는 대화는 규칙이 더 까다롭습니다. 호출 요청만 있고 결과가 없는 기록은 다시 보낼 때 문제가 됩니다. 제공사마다 형식도 다릅니다.

| API | 결과를 담는 곳 | 호출과 잇는 값 | 문서에 적힌 규칙 |
|---|---|---|---|
| Anthropic Messages | user 메시지 안의 `tool_result` | `tool_use_id` | 도구 호출 바로 다음에 와야 함 |
| OpenAI Responses | `function_call_output` 항목 | `call_id` | 대화를 이어 가려면 호출마다 결과를 돌려줌 |
| Ollama | role이 `tool`인 메시지 | `tool_name` | 예제에서 호출 메시지 뒤에 결과를 이어 붙임 |

그래서 결과를 별도 메시지로 저장하지 않고, **호출과 같은 행에** 적습니다. 행이 있는데 `result`가 비어 있으면 아직 안 끝난 호출입니다. 빠진 결과를 찾으려고 메시지를 뒤질 필요가 없습니다.

```python
def save_result(con, message, call_id, result, ok=True):
    con.execute("UPDATE tool_calls SET status=?, result=? WHERE message_id=? AND call_id=?"
                " AND status='running'", ("ok" if ok else "error", result, message, call_id))


def next_step(con, conv, head, model, version):
    """도구 결과를 받은 뒤 이어질 답의 자리를 만든다"""
    with tx(con):
        answer = _insert(con, conv, head, "assistant", "streaming", model=model, version=version)
        _move_head(con, conv, head, answer)
        return answer
```

제공사가 준 호출 ID가 있으면 그대로 쓰고, 없으면 서버에서 만들어 넣습니다. 도구 실행이 끝나면 `save_result()`로 결과를 적고, `next_step()`으로 이어질 답의 자리를 만듭니다.

이제 LLM에 보낼 모양은 읽을 때 만듭니다. 아래는 Ollama 형식입니다.

```python
PATH = """
WITH RECURSIVE path(id, parent_id, depth) AS (
  SELECT m.id, m.parent_id, 0 FROM conversations c
    JOIN messages m ON m.id = c.head_id AND m.conversation_id = c.id
   WHERE c.id = :conv AND c.user_id = :user
  UNION ALL
  SELECT m.id, m.parent_id, path.depth + 1
    FROM path JOIN messages m ON m.id = path.parent_id)
SELECT m.* FROM path JOIN messages m ON m.id = path.id ORDER BY path.depth DESC
"""


def history(con, conv, user):
    """지금 갈래의 메시지를 LLM에 보낼 모양(Ollama 형식)으로 만든다"""
    out = []
    for m in con.execute(PATH, {"conv": conv, "user": user}).fetchall():
        if m["status"] in ("streaming", "failed"):
            continue
        calls = con.execute("SELECT * FROM tool_calls WHERE message_id=? ORDER BY position",
                            (m["id"],)).fetchall()
        msg = {"role": m["role"], "content": m["content"]}
        if calls:
            msg["tool_calls"] = [{"function": {"name": c["name"], "arguments": json.loads(c["args"])}}
                                 for c in calls]
        out.append(msg)
        for c in calls:
            text = c["result"] if c["status"] != "running" else "오류: 중단되어 결과를 알 수 없음"
            out.append({"role": "tool", "tool_name": c["name"], "content": text})
    return out
```

주문 조회는 끝났지만 재고 조회 도중 서버가 멈춘 상황을 만들어 읽어 보면 이렇게 나옵니다.

```text
{"role": "user", "content": "1001번 주문 어디쯤 왔고 재고는 있나요?"}
{"role": "assistant", "content": "", "tool_calls": [{"function": {"name": "get_order", "arguments": {"no": 1001}}}, {"function": {"name": "get_stock", "arguments": {"no": 1001}}}]}
{"role": "tool", "tool_name": "get_order", "content": "배송 중"}
{"role": "tool", "tool_name": "get_stock", "content": "오류: 중단되어 결과를 알 수 없음"}
```

끝나지 않은 호출에도 결과 자리가 채워지므로 대화를 이어 갈 수 있습니다. "실패"가 아니라 "알 수 없음"이라고 쓴 것은 일부러입니다. 환불이나 메일 발송이었다면 실제로 처리됐을 수도 있습니다. 이런 도구를 한 번만 실행하는 방법은 [도구 호출 사람 승인 받기](/2026/12/29/llm-tool-approval-execute-once/)를 참고하세요.

다른 API로 바꿀 때는 `history()`와 짝이 되는 변환 함수만 새로 쓰면 됩니다. 반대로 특정 제공사의 요청 JSON을 통째로 저장하면 모델을 바꿀 때 옛 대화까지 변환해야 합니다. 다만 추론 모델의 추론 항목처럼 제공사가 그대로 돌려보내라고 요구하는 값은 이 표에 자리가 없으니, 쓴다면 원본을 담을 컬럼을 하나 더 두세요.

## 6. 답 다시 만들기와 되돌아가기

"다시 만들기"는 같은 질문 아래에 답을 하나 더 다는 일입니다.

```python
def regenerate(con, conv, head, answer, model, version):
    """answer와 같은 부모 아래에 새 답을 만든다. 옛 답은 지우지 않는다"""
    with tx(con):
        row = con.execute("SELECT parent_id FROM messages WHERE id=? AND conversation_id=?"
                          " AND role='assistant'", (answer, conv)).fetchone()
        if row is None:
            raise LookupError("이 대화의 답이 아닙니다")
        new = _insert(con, conv, row["parent_id"], "assistant", "streaming",
                      model=model, version=version)
        _move_head(con, conv, head, new)
        return new


def versions(con, conv, message):
    """같은 부모를 둔 답들. 화면의 '2/3' 표시에 쓴다"""
    return [r["id"] for r in con.execute(
        "SELECT id FROM messages WHERE conversation_id=:c AND role='assistant' AND parent_id ="
        " (SELECT parent_id FROM messages WHERE id=:m AND conversation_id=:c) ORDER BY id",
        {"c": conv, "m": message})]


def switch(con, conv, head, message):
    """message가 있는 갈래의 가장 최근 메시지로 head를 옮긴다"""
    with tx(con):
        leaf = con.execute("""
            WITH RECURSIVE down(id) AS (
              SELECT id FROM messages WHERE id=:m AND conversation_id=:c
              UNION ALL
              SELECT m.id FROM messages m JOIN down ON m.parent_id = down.id
              WHERE m.conversation_id=:c)
            SELECT max(id) AS id FROM down""", {"m": message, "c": conv}).fetchone()["id"]
        if leaf is None:
            raise LookupError("이 대화의 메시지가 아닙니다")
        _move_head(con, conv, head, leaf)
        return leaf
```

`versions()`는 화면에 "2/3"처럼 표시할 때 씁니다. `switch()`는 옛 답을 골랐을 때 그 답만이 아니라 **그 뒤로 이어졌던 대화까지** 되살립니다. 테스트에서는 첫 답 뒤로 대화를 더 이어 간 다음, 첫 답을 다시 만들고 되돌아가 봤습니다.

```python
    def test_regenerate_and_switch_back(self):
        a = self.ask("질문", "첫 답", "k1")
        self.ask("이어서", "이어진 답", "k2")
        b = db.regenerate(self.con, self.conv, self.head(), a, *M)
        db.finish(self.con, b, "새 답")
        self.assertEqual(self.texts(), ["질문", "새 답"])
        self.assertEqual(db.versions(self.con, self.conv, b), [a, b])
        db.switch(self.con, self.conv, b, a)
        self.assertEqual(self.texts(), ["질문", "첫 답", "이어서", "이어진 답"])
```

옛 답을 남겨 두면 좋은 점이 하나 더 있습니다. 사용자가 다시 만들기를 누른 답은 마음에 들지 않았을 가능성이 있는 답이라, 나중에 품질을 살펴볼 후보가 됩니다. 덮어쓰면 이 단서가 사라집니다.

질문을 고쳐서 다시 보내는 기능도 같은 구조로 됩니다. 고친 질문을 원래 질문과 같은 `parent_id`로 넣으면 새 갈래가 생깁니다. `send()`는 항상 `head` 뒤에 붙이므로, 이 기능에는 `regenerate()`처럼 부모를 따로 정하는 함수가 하나 더 필요합니다.

## 7. 삭제 요청 처리하기

서버가 다시 켜질 때의 정리와 사용자 삭제 함수입니다.

```python
def recover(con):
    """서버를 켤 때 한 번. 끊긴 답을 실패로 바꾼다"""
    return con.execute("UPDATE messages SET status='failed' WHERE status='streaming'").rowcount


def erase_user(con, user_id):
    with tx(con):
        con.execute("INSERT OR REPLACE INTO erasures VALUES (?,?)", (user_id, time.time()))
        return con.execute("DELETE FROM conversations WHERE user_id=?", (user_id,)).rowcount


def replay_erasures(con, erased_users):
    """백업을 되살린 DB에 삭제 기록을 다시 적용한다"""
    return sum(erase_user(con, u) for u in erased_users)
```

### 긴 대화에서만 실패하는 삭제

`parent_id`에도 `ON DELETE CASCADE`를 붙이고 싶어집니다. 그러면 짧은 대화로 하는 테스트는 통과하지만, 긴 대화에서 삭제가 막힙니다. 메시지 1,500개가 한 줄로 이어진 대화를 지워 봤습니다.

```text
3) 메시지 1,500개짜리 대화 삭제
   부모도 CASCADE: OperationalError: triggers nested too deep, 남은 메시지 1500
   이 글의 스키마: 삭제됨, 남은 메시지 0
```

부모를 지우면 자식을, 그 자식을 지우면 또 그 자식을 지우는 식으로 연쇄가 깊어지기 때문입니다. SQLite의 트리거 재귀 깊이 한도는 기본 1,000입니다. 이 글의 스키마는 **대화에서 메시지로만** 연쇄 삭제하므로 한 단계로 끝납니다.

### 지웠는데 파일에 남는 글자

행을 지워도 내용이 곧바로 디스크에서 사라지는 것은 아닙니다. SQLite 문서는 지운 공간이 재사용 대상으로 표시될 뿐이라, 지운 내용이 복구될 수 있다고 설명합니다. 가상의 문장을 저장하고 지운 뒤 파일에서 그 문장을 찾아봤습니다.

| 저널 모드 | `secure_delete` | 삭제 직후 | 체크포인트 뒤 | `VACUUM` 뒤 |
|---|---|---|---|---|
| DELETE | OFF | DB 파일에 남음 | 해당 없음 | 없음 |
| DELETE | ON | 없음 | 해당 없음 | 실행 안 함 |
| WAL | OFF | WAL 파일에 남음 | DB 파일에 남음 | 없음 |
| WAL | ON | WAL 파일에 남음 | 없음 | 실행 안 함 |

WAL 모드의 `VACUUM` 결과는 체크포인트를 한 번 더 실행한 뒤에 확인한 것입니다. 표에서 얻을 결론은 두 가지입니다.

1. `secure_delete`는 **지우기 전에** 켜 두어야 합니다. 켜지 않고 지웠다면 `VACUUM`을 실행합니다.
2. WAL 모드에서는 `secure_delete`를 켜도 WAL 파일에 옛 내용이 남을 수 있습니다. 삭제 작업 끝에 `PRAGMA wal_checkpoint(TRUNCATE)`를 실행하고, 첫 번째 결과 값이 0인지 확인하세요. 1이면 다른 연결에 막혀 끝내지 못한 것입니다.

이 실험은 파일 안의 글자만 찾아본 것입니다. 저장 장치나 파일 시스템 스냅숏에 남는 것까지 확인한 결과는 아닙니다.

### 백업을 되살리면 되살아나는 대화

삭제 전에 만든 백업에는 지운 대화가 들어 있습니다. 장애가 나서 백업을 복원하면 삭제 요청도 함께 없던 일이 됩니다. 그래서 `erasures`에 누구의 기록을 지웠는지 남기고, 복원한 직후 다시 적용합니다.

```text
5) 백업을 되살린 뒤 삭제 기록 다시 적용
   복원 직후 메시지 2
   다시 적용한 뒤 0
```

이 목록은 DB와 **다른 곳에도** 복사해 두어야 합니다. 같은 DB에만 있으면 복원할 때 목록도 옛날로 돌아갑니다. 이름이나 이메일 대신 내부 사용자 ID만 적고, 백업 보관 기간이 지나면 목록에서도 지우세요.

### 답을 만드는 중에 지워진 경우

LLM이 답을 만드는 사이에 삭제 요청이 처리될 수도 있습니다. 이때 늦게 도착한 `finish()`는 바꿀 행이 없어 `False`를 돌려주고, 아무것도 새로 저장하지 않습니다. `False`를 받은 쪽에서 답을 로그나 캐시에 따로 적지 않는 것까지가 삭제 처리입니다.

## 8. 테스트와 읽기 속도

테스트는 10개이고 모두 통과했습니다. 지금까지 본 것 외에 두 번 전송, 탭 충돌, 동시에 두 답 만들기, 남의 대화 읽기, 다른 대화에 끼어들기, 생성 중 삭제를 확인합니다.

```text
Ran 10 tests in 0.003s

OK
```

부모를 하나씩 따라 올라가는 방식이 느리지 않을까 걱정될 수 있습니다. 메시지 2,000개가 이어진 대화에서 `history()`를 20번 실행했더니 중앙값이 9.1ms였습니다. 이 환경의 결과일 뿐이지만, LLM 응답을 기다리는 시간에 비하면 작은 값입니다.

실제로는 2,000개를 모두 모델에 보낼 일도 거의 없습니다. 컨텍스트 창에 맞춰 앞부분을 자르거나 요약하는 방법은 [챗봇은 왜 앞 대화를 잊을까](/2026/11/29/llm-context-window-num-ctx-chat-history/)에서 비교했습니다. 자를 때는 도구 호출과 그 결과가 갈라지지 않게 함께 남기거나 함께 빼야 합니다.

## 9. 한계와 주의할 점

- **쓰기 함수에는 소유자 확인이 없습니다.** `history()`만 `user_id`를 확인합니다. `send()`, `regenerate()`, `switch()`를 부르기 전에 그 대화가 로그인한 사용자의 것인지 먼저 확인하세요.
- **`recover()`는 서버가 한 대일 때만 안전합니다.** 여러 대라면 다른 서버가 만들고 있는 답까지 실패로 바꿉니다. 일정 시간이 지난 답만 정리하도록 조건을 더하세요.
- **대화 밖의 복사본도 지워야 합니다.** 로그, 응답 캐시, 검색 색인, 분석용 DB, 제공사 쪽에 저장된 응답이 대표적입니다. 특히 대화 검색용으로 FTS5를 붙였다면 `secure_delete`만으로는 가상 테이블의 흔적까지 지워진다고 보장할 수 없다고 SQLite 문서가 밝힙니다.
- **얼마나 보관하고 무엇을 지울지는 코드가 정할 일이 아닙니다.** 법에 따라 보존해야 하는 기록이 있을 수 있으니, 보관 기간과 삭제 범위는 사내 개인정보 담당자와 먼저 정하세요.
- **저장 전에 줄이는 것이 가장 확실합니다.** 대화에 꼭 필요하지 않은 전화번호나 이메일은 [미리 가려서](/2026/12/09/llm-pii-masking-regex-restore/) 저장하는 방법도 있습니다.
- **다른 DB에서는 다시 확인하세요.** 외래 키 기본값, 연쇄 삭제 한도, 파일에 남는 내용은 SQLite에서 확인한 것입니다. 테이블 구조는 다른 관계형 DB에도 옮길 수 있지만 이 동작들은 다를 수 있습니다.

## 마무리

- 순서는 작성 시각이 아니라 `parent_id`와 `head_id`로 저장합니다.
- 답을 다시 만들 때는 덮어쓰지 않고 같은 질문 아래에 하나 더 답니다.
- 도구 호출과 결과는 한 행에 두고, 끝나지 않은 호출은 "알 수 없음"으로 채워 보냅니다.
- LLM 호출은 트랜잭션 밖에서 하고, 늦게 온 답이 저장됐는지 반환값으로 확인합니다.
- 삭제는 외래 키 켜기, 파일에 남는 내용, 백업 복원까지 확인해야 끝납니다.

이미 운영 중인 챗봇이 있다면 DB에 접속해 `PRAGMA foreign_keys`부터 확인해 보세요. 이 값은 연결마다 다르므로, 터미널이 아니라 **애플리케이션이 쓰는 연결**에서 확인해야 합니다.

## 참고 자료

- Anthropic, [Using the Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages)
- Anthropic, [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)
- OpenAI, [Conversation state](https://developers.openai.com/api/docs/guides/conversation-state)
- OpenAI, [Function calling](https://developers.openai.com/api/docs/guides/function-calling)
- Ollama, [Generate a chat message](https://docs.ollama.com/api/chat)
- Ollama, [Tool calling](https://docs.ollama.com/capabilities/tool-calling)
- SQLite, [SQLite Foreign Key Support](https://www.sqlite.org/foreignkeys.html), 2026-12-05
- SQLite, [Partial Indexes](https://www.sqlite.org/partialindex.html), 2022-04-18
- SQLite, [SQLite Autoincrement](https://www.sqlite.org/autoinc.html), 2024-02-22
- SQLite, [Transaction](https://www.sqlite.org/lang_transaction.html), 2026-02-18
- SQLite, [The WITH Clause](https://www.sqlite.org/lang_with.html), 2025-05-12
- SQLite, [Implementation Limits For SQLite](https://www.sqlite.org/limits.html), 2026-12-31
- SQLite, [PRAGMA Statements](https://www.sqlite.org/pragma.html), 2026-12-29
- SQLite, [VACUUM](https://www.sqlite.org/lang_vacuum.html), 2025-07-12
- SQLite, [Write-Ahead Logging](https://www.sqlite.org/wal.html), 2026-08-25
