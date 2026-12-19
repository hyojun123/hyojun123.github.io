---
layout: post
title: '가짜 LLM 서버로 테스트하기: 모델 없이 지연·스트림 끊김·형식 오류를 파이썬으로 재현하는 법'
author : 효준
date: 2026-12-19 17:00
tags: [ai]
image: /files/covers/openapi.png
---

## "모델이 이상하게 답하면 어떻게 되나요?"에 테스트로 답하기

LLM 기능을 만들고 나면 정상 답은 쉽게 확인합니다. 몇 번 불러 보고 화면에 잘 나오면 됩니다. 그런데 응답이 도중에 멈추면, 스트림이 중간에 끊기면, JSON 대신 인사말이 오면 우리 코드가 어떻게 되는지는 좀처럼 확인하지 못합니다. 진짜 모델에게 "이번에는 세 글자만 보내고 끊어 주세요"라고 부탁할 수 없기 때문입니다.

그래서 이 글에서는 **시킨 대로 실패해 주는 가짜 LLM 서버**를 만듭니다. 파이썬 표준 라이브러리만 쓰고, 테스트마다 "이번에는 느리게", "이번에는 끊기게"를 예약합니다. 모델도 API 키도 필요 없어서 CI에서도 그대로 돌아갑니다.

가짜 서버로 볼 수 있는 것은 **우리 코드의 동작**이지 모델의 답 품질이 아닙니다. 품질은 진짜 모델로 따로 확인해야 하고, 그 방법은 [프롬프트 회귀 테스트](/2026/12/10/prompt-regression-test-unittest/) 글에서 다뤘습니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, macOS 26.6.2, Python 3.15.2, Ollama 0.40.22에서 직접 돌려 본 것입니다. 이 Mac의 Ollama에는 내려받은 모델이 없는 상태였고, 모델이 만든 답은 이 글에 나오지 않습니다. 걸린 시간은 환경에 따라 달라질 수 있습니다. 예제의 공지는 지어낸 내용입니다.

## 1. 함수를 바꿔치기하면 놓치는 것

LLM 호출을 테스트하는 가장 간단한 방법은 호출 함수를 가짜로 바꾸는 것입니다. `ask()`가 항상 정해진 문자열을 돌려주게 하면 그 뒤의 파싱과 화면 처리를 확인할 수 있습니다. 빠르고 간단하니 이런 테스트도 계속 쓰면 됩니다.

다만 이렇게 하면 `ask()` **안쪽**은 한 줄도 실행되지 않습니다. 타임아웃 설정, 스트림을 한 줄씩 읽는 반복문, 상태 코드 처리처럼 장애 때 문제가 되는 코드가 바로 그 안에 있습니다. 가짜 서버는 진짜 HTTP로 응답하므로 이 부분까지 함께 실행됩니다.

| | 함수 바꿔치기 | 가짜 서버 | 진짜 모델 |
|---|---|---|---|
| 파싱·대체 화면 | 확인됨 | 확인됨 | 확인됨 |
| 타임아웃·스트림·상태 코드 처리 | 실행 안 됨 | 확인됨 | 원하는 때 재현하기 어려움 |
| 답의 품질 | 알 수 없음 | 알 수 없음 | 확인됨 |
| 모델·키 필요 | 없음 | 없음 | 필요 |

## 2. 무엇을 흉내 낼지 공식 문서에서 정하기

가짜 서버는 상상으로 만들면 안 됩니다. 진짜가 하지 않는 실패를 흉내 내면 테스트는 통과해도 의미가 없습니다. 예제는 Ollama의 `/api/chat`을 기준으로 하고, Ollama 문서에서 다음 내용을 가져왔습니다.

- 스트리밍 응답은 한 줄에 JSON 하나씩 담는 `application/x-ndjson` 형식입니다.
- 시작하기 전에 실패하면 404나 503 같은 상태 코드와 `{"error": "..."}` 본문이 옵니다.
- 응답이 시작된 뒤에 실패하면 **상태 코드는 200 그대로**이고, 스트림 안에 `error`가 든 줄이 옵니다.
- 오류 줄도 없이 끝날 수 있습니다. `done: true` 없이 끝난 스트림은 200이어도 **완성되지 않은 답**입니다.

마지막 두 가지가 특히 놓치기 쉽습니다. 상태 코드만 보는 코드는 둘 다 성공으로 여깁니다.

## 3. 테스트할 기능: 공지에서 할 일 뽑기

사내 공지를 넣으면 제목과 할 일을 JSON으로 뽑아 주는 기능을 예로 듭니다. 실패하면 오류 화면 대신 공지 원문을 그대로 보여 주기로 합니다. 먼저 모델을 부르는 부분입니다.

```python
# notice.py
import json, os, time
import urllib.error, urllib.request

BASE_URL = os.environ.get("LLM_BASE_URL", "http://localhost:11434")
MODEL = os.environ.get("LLM_MODEL", "gemma3:1b")
RETRY_KINDS = {"busy", "cut"}          # 다시 보내면 나아질 수 있는 실패


class LLMError(Exception):
    def __init__(self, kind, detail=""):
        super().__init__(f"{kind}: {detail}")
        self.kind = kind


def ask(prompt, base_url=None, idle_timeout=10, total_timeout=60):
    """답을 스트리밍으로 받아 한 문자열로 돌려준다. 실패하면 LLMError."""
    body = {"model": MODEL, "stream": True, "format": "json",
            "messages": [{"role": "user", "content": prompt}]}
    req = urllib.request.Request((base_url or BASE_URL) + "/api/chat",
                                 json.dumps(body).encode(),
                                 {"Content-Type": "application/json"})
    deadline = time.monotonic() + total_timeout
    parts = []
    try:
        with urllib.request.urlopen(req, timeout=idle_timeout) as resp:
            for line in resp:
                if time.monotonic() > deadline:
                    raise LLMError("timeout", "전체 기한 초과")
                chunk = json.loads(line)
                if "error" in chunk:
                    raise LLMError("server", chunk["error"])
                parts.append(chunk["message"]["content"])
                if chunk["done"]:
                    if chunk.get("done_reason") == "length":
                        raise LLMError("length", "출력 한도에서 잘림")
                    return "".join(parts)
    except urllib.error.HTTPError as e:
        with e:
            detail = e.read().decode(errors="replace")
        raise LLMError("busy" if e.code in (429, 503) else "server",
                       f"{e.code} {detail}") from e
    except TimeoutError as e:
        raise LLMError("timeout", "응답이 멈춤") from e
    except (OSError, json.JSONDecodeError) as e:
        raise LLMError("cut", repr(e)) from e
    raise LLMError("cut", "done: true 없이 끝남")
```

가짜 서버를 붙이기 위해 서비스 코드에 필요한 것은 **서버 주소를 밖에서 바꿀 수 있게 하는 것** 하나입니다. `if 테스트중:` 같은 분기는 넣지 않습니다. 그런 분기가 생기면 테스트하는 코드와 실제로 도는 코드가 달라집니다.

시간 제한은 두 개입니다. `urlopen`의 `timeout`은 공식 문서 설명대로 연결 시도 같은 **막히는 작업 하나하나**에 걸리는 제한입니다. 조각이 조금씩이라도 계속 오면 전체가 아무리 길어져도 걸리지 않으므로, 전체 기한(`deadline`)을 따로 확인합니다.

다음은 이 함수를 쓰는 기능 쪽입니다.

```python
def extract_notice(text, retries=1, **kw):
    """공지에서 제목과 할 일을 뽑는다. 못 뽑으면 원문을 그대로 보여 준다."""
    prompt = ('다음 공지에서 제목과 할 일을 뽑아 {"title": "...", "todos": ["..."]} '
              f"모양의 JSON으로만 답하세요.\n\n{text}")
    for attempt in range(retries + 1):
        try:
            data = json.loads(ask(prompt, **kw))
            if not (isinstance(data, dict) and isinstance(data.get("title"), str)
                    and isinstance(data.get("todos"), list)):
                raise LLMError("format", "필드가 없거나 형식이 다름")
            return {"ok": True, "title": data["title"], "todos": data["todos"]}
        except json.JSONDecodeError:
            kind = "format"
        except LLMError as e:
            kind = e.kind
        if kind not in RETRY_KINDS:
            break
    return {"ok": False, "reason": kind, "original": text}
```

실패의 종류를 이름(`kind`)으로 나눠 두면 테스트가 쉬워집니다. "실패했다"가 아니라 "`cut`이라서 한 번 더 불렀다"까지 확인할 수 있습니다. 실무에서 쓸 때 대기 시간을 둔 재시도나 오류별 처리 기준은 [LLM 호출 실패 대응](/2026/12/12/llm-call-failure-handling/) 글을 참고하세요. 여기서는 예제를 줄이려고 대기 없이 한 번만 다시 부릅니다.

## 4. 가짜 LLM 서버 만들기

구조는 다음과 같습니다. 테스트가 시나리오를 예약하고, 서비스 코드는 평소처럼 HTTP로 부르고, 가짜 서버는 예약된 시나리오를 하나씩 꺼내 응답합니다.

<img src="{{ site.baseurl }}/files/fake-llm-server-unittest/fake-llm-structure.svg" alt="가짜 LLM 서버 테스트 구조. 테스트(test_notice.py)가 ① will로 시나리오를 예약하고 ② 서비스 코드(notice.py)를 호출한다. 서비스 코드는 ③ 진짜 HTTP로 가짜 LLM 서버(fake_llm.py)를 부르고, 서버는 plan에서 ok, slow, ends_early, drops, error_midway, status, too_long 시나리오를 꺼내 ④ 조각으로 응답하며 받은 요청을 requests에 기록한다. 테스트는 ⑤ 결과와 요청을 확인한다. 점선으로 표시한 진짜 LLM 서버(Ollama)는 운영과 계약 테스트에서만 쓴다." style="max-width:100%;height:auto;">

### 시나리오는 "할 일 목록"으로 표현합니다

실패 종류마다 서버 코드에 `if`를 추가하면 금방 복잡해집니다. 대신 서버가 할 수 있는 동작을 보내기(`send`), 쉬기(`sleep`), 끊기(`drop`), 거절하기(`status`) 네 가지로 줄이고, 시나리오는 이 동작을 늘어놓은 목록으로 만듭니다.

```python
# fake_llm.py
import json, threading
from collections import deque
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer


def answer(text, size=8, done_reason="stop"):
    """텍스트를 Ollama /api/chat 스트림 모양의 조각 목록으로 바꾼다."""
    pieces = [text[i:i + size] for i in range(0, len(text), size)]
    chunks = [{"message": {"role": "assistant", "content": p}, "done": False}
              for p in pieces]
    chunks.append({"message": {"role": "assistant", "content": ""}, "done": True,
                   "done_reason": done_reason,
                   "prompt_eval_count": 20, "eval_count": len(pieces)})
    return chunks


# 시나리오 = 서버가 순서대로 할 일의 목록
def ok(text):
    return [("send", c) for c in answer(text)]

def slow(text, gap):                      # 조각마다 gap초씩 쉬고 보냄
    return [step for c in answer(text) for step in (("sleep", gap), ("send", c))]

def ends_early(text, keep=2):             # 정상 종료처럼 끝나지만 done: true가 없음
    return [("send", c) for c in answer(text)[:keep]]

def drops(text, keep=2):                  # 보내다가 연결이 뚝 끊김
    return ends_early(text, keep) + [("drop", None)]

def error_midway(text, message, keep=2):  # 200으로 시작한 뒤 오류 줄을 보냄
    return ends_early(text, keep) + [("send", {"error": message})]

def too_long(text):                       # 출력 한도에서 잘림
    return [("send", c) for c in answer(text, done_reason="length")]

def status(code, message):                # 시작도 못 하고 거절
    return [("status", (code, {"error": message}))]
```

마지막 조각의 `done_reason`, `prompt_eval_count`, `eval_count`는 Ollama 응답에 실제로 들어 있는 필드입니다. 서비스 코드가 읽는 필드만 흉내 내면 충분하고, 토큰 수는 임의의 값입니다.

### 서버 본체

```python
class FakeLLM:
    def __init__(self):
        self.plan = deque()       # 앞으로 돌려줄 시나리오
        self.requests = []        # 받은 요청 본문
        self.unexpected = 0       # 계획에 없던 호출 수
        self._stop = threading.Event()
        fake = self

        class Handler(BaseHTTPRequestHandler):
            protocol_version = "HTTP/1.1"

            def log_message(self, *args):
                pass

            def do_POST(self):
                raw = self.rfile.read(int(self.headers["Content-Length"]))
                fake.requests.append({"path": self.path, "body": json.loads(raw)})
                if not fake.plan:
                    fake.unexpected += 1
                    return self._json(500, {"error": "fake: 준비한 시나리오가 없음"})
                try:
                    self._play(fake.plan.popleft())
                except (BrokenPipeError, ConnectionResetError):
                    self.close_connection = True     # 클라이언트가 먼저 끊음

            def _json(self, code, obj):
                data = json.dumps(obj, ensure_ascii=False).encode()
                self.send_response(code)
                self.send_header("Content-Type", "application/json")
                self.send_header("Content-Length", str(len(data)))
                self.end_headers()
                self.wfile.write(data)

            def _play(self, steps):
                if steps[0][0] == "status":
                    return self._json(*steps[0][1])
                self.send_response(200)
                self.send_header("Content-Type", "application/x-ndjson")
                self.send_header("Transfer-Encoding", "chunked")
                self.end_headers()
                for action, value in steps:
                    if action == "sleep":
                        fake._stop.wait(value)
                    elif action == "drop":
                        self.close_connection = True
                        return
                    else:
                        line = json.dumps(value, ensure_ascii=False).encode() + b"\n"
                        self.wfile.write(b"%x\r\n%s\r\n" % (len(line), line))
                self.wfile.write(b"0\r\n\r\n")       # 청크 전송의 정상 종료 표시

        self._server = ThreadingHTTPServer(("127.0.0.1", 0), Handler)
        self.url = f"http://127.0.0.1:{self._server.server_port}"
        threading.Thread(target=self._server.serve_forever,
                         kwargs={"poll_interval": 0.01}, daemon=True).start()

    def will(self, *scenarios):
        self.plan.extend(scenarios)

    def close(self):
        self._stop.set()
        self._server.shutdown()
        self._server.server_close()
```

짧지만 실무에서 자주 걸리는 부분이 몇 군데 있습니다.

- **포트는 0으로 엽니다.** 운영체제가 빈 포트를 골라 주므로 개발 중인 서버나 동시에 도는 다른 테스트와 부딪히지 않습니다. 실제 번호는 `server_port`로 읽습니다.
- **`127.0.0.1`에만 엽니다.** 파이썬 문서는 `http.server`가 기본적인 보안 검사만 하므로 운영 환경에는 권하지 않는다고 경고합니다. 테스트 안에서만 쓰세요.
- **스레드 서버를 씁니다.** `ThreadingHTTPServer`는 요청을 스레드로 처리합니다. 앞 요청이 일부러 쉬고 있는 동안에도 재시도 요청을 받을 수 있습니다.
- **`time.sleep` 대신 `Event.wait`로 쉽니다.** 5초 쉬는 시나리오라도 테스트가 끝나면 `close()`가 바로 깨웁니다.
- **청크 전송을 직접 씁니다.** 마지막 `0\r\n\r\n`을 보내면 정상 종료, 보내지 않고 닫으면 도중에 끊긴 연결입니다. 두 경우를 나눠 재현하려고 이렇게 했습니다.

## 5. 테스트 쓰기

```python
# test_notice.py
import json, time, unittest

import fake_llm as f
from notice import extract_notice

NOTICE = "12월 23일 18시부터 사내 위키 점검이 있습니다. 작성 중인 글은 미리 저장해 주세요."
GOOD = json.dumps({"title": "사내 위키 점검", "todos": ["작성 중인 글 저장"]},
                  ensure_ascii=False)


class NoticeTest(unittest.TestCase):
    def setUp(self):
        self.llm = f.FakeLLM()
        self.addCleanup(self.llm.close)

    def tearDown(self):
        self.assertEqual(self.llm.unexpected, 0, "계획에 없던 LLM 호출이 있음")
        self.assertEqual(len(self.llm.plan), 0, "쓰지 않은 시나리오가 남음")

    def run_notice(self, **kw):
        kw = {"idle_timeout": 0.3, "total_timeout": 1} | kw
        return extract_notice(NOTICE, base_url=self.llm.url, **kw)

    def assertFallback(self, result, reason):
        self.assertEqual(result, {"ok": False, "reason": reason, "original": NOTICE})

    def test_정상(self):
        self.llm.will(f.ok(GOOD))
        self.assertEqual(self.run_notice()["title"], "사내 위키 점검")
        sent = self.llm.requests[0]
        self.assertEqual(sent["path"], "/api/chat")
        self.assertIn(NOTICE, sent["body"]["messages"][0]["content"])

    def test_조금_느려도_기다린다(self):
        self.llm.will(f.slow(GOOD, gap=0.02))
        self.assertTrue(self.run_notice()["ok"])

    def test_응답이_멈추면_기다리지_않는다(self):
        self.llm.will(f.slow(GOOD, gap=5))
        start = time.monotonic()
        self.assertFallback(self.run_notice(), "timeout")
        self.assertLess(time.monotonic() - start, 1)

    def test_찔끔찔끔_오면_전체_기한에서_멈춘다(self):
        self.llm.will(f.slow(GOOD * 20, gap=0.1))
        start = time.monotonic()
        self.assertFallback(self.run_notice(total_timeout=0.5), "timeout")
        self.assertLess(time.monotonic() - start, 1)

    def test_done_없이_끝나면_한_번_더_부른다(self):
        self.llm.will(f.ends_early(GOOD), f.ok(GOOD))
        self.assertTrue(self.run_notice()["ok"])
        self.assertEqual(len(self.llm.requests), 2)

    def test_글자는_다_왔는데_done만_없어도_끊긴_것이다(self):
        whole = len(f.answer(GOOD)) - 1          # 마지막 done 줄만 뺌
        self.llm.will(f.ends_early(GOOD, keep=whole))
        self.assertFallback(self.run_notice(retries=0), "cut")

    def test_연결이_두_번_끊기면_원문을_보여_준다(self):
        self.llm.will(f.drops(GOOD), f.drops(GOOD))
        self.assertFallback(self.run_notice(), "cut")

    def test_바쁘면_한_번_더_부른다(self):
        self.llm.will(f.status(503, "server busy"), f.ok(GOOD))
        self.assertTrue(self.run_notice()["ok"])

    def test_다시_불러도_소용없는_실패(self):
        cases = {
            "모델 없음": (f.status(404, "model not found"), "server"),
            "도중 오류": (f.error_midway(GOOD, "model runner stopped"), "server"),
            "출력 한도": (f.too_long(GOOD[:20]), "length"),
            "JSON 아님": (f.ok("네, 정리해 드릴게요!"), "format"),
            "필드 없음": (f.ok('{"title": "사내 위키 점검"}'), "format"),
        }
        for name, (scenario, reason) in cases.items():
            with self.subTest(name):
                before = len(self.llm.requests)
                self.llm.will(scenario)
                self.assertFallback(self.run_notice(), reason)
                self.assertEqual(len(self.llm.requests) - before, 1)


if __name__ == "__main__":
    unittest.main()
```

### 예약이 남거나 모자라면 실패시킵니다

`tearDown`의 두 줄이 중요합니다. 예약하지 않은 호출이 오면 "LLM을 생각보다 많이 부른다"는 뜻이고, 예약이 남으면 "재시도할 줄 알았는데 안 했다"는 뜻입니다. LLM 호출은 횟수가 곧 비용과 대기 시간이라, 결과가 맞더라도 **호출 횟수가 다르면 실패**로 보는 편이 안전합니다.

### 시간 제한은 테스트에서만 짧게 줍니다

멈춤 테스트에서 서버는 조각마다 5초를 쉬지만, 클라이언트의 제한은 0.3초라 금방 끝납니다. 제한 시간을 함수 인자로 받게 해 둔 덕분입니다. 너무 짧게 잡으면 느린 CI 서버에서 정상 테스트까지 실패할 수 있으니 여유를 두세요.

### 실행 결과

```bash
python3 -m unittest test_notice
```

```
----------------------------------------------------------------------
Ran 9 tests in 1.165s

OK
```

30번 반복해서 돌렸을 때도 실패한 적은 없었습니다. 테스트 이름은 한글로 써도 됩니다. 실패했을 때 무엇이 깨졌는지 바로 읽힙니다.

## 6. 끊긴 스트림은 예외가 나지 않을 수 있습니다

가짜 서버를 만들면서 확인한 것 중 가장 조심할 부분입니다. 두 조각만 보내고 끝나는 두 시나리오를 `urlopen`으로 읽어 보았습니다.

| 시나리오 | `for line in resp` | `resp.read()` |
|---|---|---|
| `ends_early` (정상 종료 표시 있음, `done` 없음) | 2줄, 예외 없음 | 예외 없음 |
| `drops` (종료 표시 없이 연결 끊김) | 2줄, **예외 없음** | `IncompleteRead` |

연결이 뚝 끊겨도 **줄 단위로 읽는 반복문은 조용히 끝났습니다.** "끊기면 예외가 나겠지"라고 믿고 `try`만 둘러 두면, 반쪽짜리 답을 완성된 답으로 처리하게 됩니다. 이 글의 환경에서 `urllib`로 확인한 결과이고, 다른 HTTP 라이브러리는 다르게 동작할 수 있으니 쓰는 라이브러리로 직접 확인해 보세요.

어떤 라이브러리를 쓰든 통하는 방법은 `done: true`를 받았을 때만 성공으로 처리하는 것입니다. `ask()`가 반복문 안에서만 `return`하고, 반복문을 빠져나오면 무조건 `cut` 오류를 내는 이유입니다.

## 7. 테스트가 정말 잡아내는지 확인하기

통과하는 테스트가 쓸모 있는 테스트라는 보장은 없습니다. 그래서 서비스 코드의 방어 코드를 하나씩 일부러 망가뜨리고 테스트가 실패하는지 보았습니다.

| 망가뜨린 곳 | 실패한 테스트 |
|---|---|
| `done: true` 없이 끝나도 성공으로 처리 | 끊김 관련 3개 |
| 전체 기한 확인 삭제 | 찔끔찔끔 오는 경우 |
| 조각 사이 타임아웃 삭제 | 응답이 멈춘 경우 |
| 스트림 안의 `error` 확인 삭제 | 도중 오류 |
| `done_reason: length` 확인 삭제 | 출력 한도 |
| 모든 실패를 재시도 | 멈춤·기한 초과와 '소용없는 실패' |

여섯 가지 모두 잡혔습니다. 특히 `test_글자는_다_왔는데_done만_없어도_끊긴_것이다`는 일부러 넣은 사례입니다. 이 경우 JSON이 완전해서 형식 검사는 통과합니다. `done` 확인이 없으면 성공으로 넘어가 버리니, 형식 검사만으로는 잡을 수 없습니다.

새 방어 코드를 넣을 때마다 이렇게 한 번 지워 보고, 테스트가 빨갛게 바뀌는지 보는 습관을 권합니다.

## 8. 가짜가 진짜와 달라지지 않게: 계약 테스트

가짜 서버의 약점은 **진짜가 바뀌어도 모른다**는 것입니다. 그래서 같은 요청을 가짜와 진짜에 보내 모양이 같은지 비교하는 작은 테스트를 따로 둡니다. 평소에는 건너뛰고, 주소를 줄 때만 돕니다.

```python
# test_contract.py
import json, os, unittest
import urllib.error, urllib.request

import fake_llm as f

REAL = os.environ.get("LLM_CONTRACT_URL")    # 예: http://localhost:11434


def post(base, body):
    req = urllib.request.Request(base + "/api/chat", json.dumps(body).encode(),
                                 {"Content-Type": "application/json"})
    try:
        with urllib.request.urlopen(req, timeout=60) as r:
            return r.status, r.headers, [json.loads(line) for line in r]
    except urllib.error.HTTPError as e:
        with e:
            return e.code, e.headers, [json.loads(e.read())]


@unittest.skipUnless(REAL, "LLM_CONTRACT_URL이 없어 건너뜀")
class ContractTest(unittest.TestCase):
    def setUp(self):
        self.fake = f.FakeLLM()
        self.addCleanup(self.fake.close)

    def test_없는_모델이면_404와_error(self):
        self.fake.will(f.status(404, "model not found"))
        body = {"model": "no-such-model", "messages": []}
        for base in (self.fake.url, REAL):
            with self.subTest(base):
                code, headers, lines = post(base, body)
                self.assertEqual(code, 404)
                self.assertIn("application/json", headers["Content-Type"])
                self.assertIsInstance(lines[0]["error"], str)

    def test_가짜_조각의_필드가_진짜에도_있다(self):
        model = os.environ.get("LLM_MODEL", "gemma3:1b")
        code, headers, real = post(REAL, {"model": model, "messages": [
            {"role": "user", "content": "한 단어로 인사해 주세요."}]})
        if code == 404:
            self.skipTest(f"{model} 모델이 없음")
        fake = f.answer("안녕하세요")
        self.assertIn("application/x-ndjson", headers["Content-Type"])
        self.assertLessEqual(fake[0].keys(), real[0].keys())
        self.assertLessEqual(fake[-1].keys(), real[-1].keys())


if __name__ == "__main__":
    unittest.main()
```

값이 아니라 **상태 코드, 형식, 필드 이름**만 비교합니다. 모델의 답은 매번 달라질 수 있어 비교 대상이 아닙니다.

```bash
LLM_CONTRACT_URL=http://localhost:11434 python3 -m unittest -v test_contract
```

```
test_가짜_조각의_필드가_진짜에도_있다 ... skipped 'gemma3:1b 모델이 없음'
test_없는_모델이면_404와_error ... ok

Ran 2 tests in 0.028s

OK (skipped=1)
```

없는 모델을 부르는 테스트는 모델을 내려받지 않아도 돌릴 수 있고, 실제 Ollama도 404와 `{"error":"model 'no-such-model' not found"}`를 돌려주었습니다. 반면 조각의 필드를 비교하는 테스트는 **이번 환경에 모델이 없어 건너뛰었습니다.** 건너뛴 테스트가 있어도 `OK`로 끝나니, 계약 테스트를 돌릴 때는 `skipped` 숫자를 꼭 보세요.

운영할 때는 커밋마다 가짜 서버 테스트를 돌리고, 계약 테스트는 하루 한 번이나 Ollama·모델을 올리기 전에 돌리는 식으로 나누면 됩니다.

## 9. 한계와 주의할 점

### 답이 맞는지는 알 수 없습니다

가짜 서버 테스트가 모두 통과해도 프롬프트가 좋은지, 모델이 할 일을 빠뜨리지 않는지는 전혀 알 수 없습니다. 확인한 것은 "답이 이상하게 와도 서비스가 정해 둔 대로 움직인다"까지입니다.

### 전체 기한은 줄이 올 때만 확인합니다

예제의 `deadline`은 새 줄이 도착했을 때 검사합니다. 기한 직전에 조각이 오고 그 뒤로 멈추면, 조각 사이 타임아웃만큼 더 기다릴 수 있습니다. 최대 대기 시간을 안내할 때는 두 값을 더해서 생각하세요.

### 다른 API는 모양이 다릅니다

이 서버는 Ollama의 `/api/chat` 모양만 흉내 냅니다. Ollama 문서에 따르면 OpenAI 호환·Anthropic 호환 스트림은 서버 전송 이벤트(`text/event-stream`)를 쓰고 오류 모양도 다릅니다. 동작 목록과 예약 방식은 그대로 두고, 조각을 만드는 `answer()`와 전송 형식을 해당 API 문서에 맞춰 바꾸면 됩니다.

### 실제 응답을 그대로 저장해 쓰지 마세요

운영 로그의 답을 복사해 시나리오로 쓰면 편하지만, 고객 이름이나 사내 정보가 코드 저장소에 남을 수 있습니다. 문제가 된 **모양**만 남기고 내용은 지어낸 문장으로 바꾸세요. 회사에 테스트 데이터 규정이 있다면 그 규정을 따릅니다.

## 마무리

- 함수를 바꿔치기하면 타임아웃과 스트림 처리 코드는 실행되지 않습니다. 가짜 서버를 쓰면 그 안쪽까지 테스트됩니다.
- 서비스 코드에는 테스트용 분기를 넣지 말고, 서버 주소와 시간 제한만 밖에서 바꿀 수 있게 합니다.
- 시나리오는 보내기·쉬기·끊기·거절하기의 목록으로 만들고, 예약이 남거나 모자라면 실패시킵니다.
- 연결이 끊겨도 예외가 나지 않을 수 있습니다. `done: true`를 받았을 때만 성공으로 처리하세요.
- 방어 코드를 일부러 지워 테스트가 실패하는지 확인하고, 진짜 서버와 모양이 같은지는 계약 테스트로 가끔 확인합니다.

먼저 지금 서비스의 LLM 호출에 `ends_early` 시나리오 하나만 붙여 보세요. 반쪽짜리 답을 성공으로 처리하고 있는지 바로 알 수 있습니다.

## 참고 자료

- Ollama, [Errors](https://docs.ollama.com/api/errors)
- Ollama, [Streaming](https://docs.ollama.com/api/streaming)
- Ollama, [Generate a chat message](https://docs.ollama.com/api/chat)
- Python Software Foundation, [http.server — HTTP servers](https://docs.python.org/3/library/http.server.html), 2026-12-18
- Python Software Foundation, [socketserver — A framework for network servers](https://docs.python.org/3/library/socketserver.html), 2026-12-18
- Python Software Foundation, [urllib.request — Extensible library for opening URLs](https://docs.python.org/3/library/urllib.request.html), 2026-12-18
- Python Software Foundation, [unittest — Unit testing framework](https://docs.python.org/3/library/unittest.html), 2026-12-18
