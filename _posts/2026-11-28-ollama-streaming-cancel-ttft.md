---
layout: post
title: 'LLM 스트리밍 응답 구현하기: Ollama로 답을 나오는 대로 보여 주고, 중간 취소와 첫 글자 시간(TTFT) 재기'
author : 효준
date: 2026-11-28 17:00
tags: [ai]
image: /files/covers/python-in-ex-machina.jpg
---

## 답이 다 만들어질 때까지 기다려야 할까

챗봇 서비스를 써 보면 답이 한 글자씩 타자 치듯 나타납니다. 멋을 부린 연출이 아니라, 모델이 만든 조각을 만드는 즉시 보내 주는 **스트리밍(streaming)** 방식입니다. LLM은 답을 앞에서부터 차례로 만들기 때문에, 다 만들 때까지 기다렸다가 한꺼번에 보여 주면 사용자는 그동안 빈 화면만 보게 됩니다.

이 글에서는 로컬 모델로 스트리밍 응답을 직접 받아 보고, 세 가지를 확인합니다. 스트리밍 응답은 실제로 어떤 모양으로 오는지, 첫 글자가 나올 때까지 걸리는 시간은 얼마나 달라지는지, 그리고 사용자가 "그만"을 눌렀을 때 서버의 생성까지 멈추려면 어떻게 해야 하는지입니다.

[Ollama로 로컬 LLM 시작하기](/2026/11/24/ollama-local-llm-start/)에서 만든 환경을 그대로 씁니다. Ollama가 아직 없다면 그 글을 먼저 따라 해 주세요.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, Ollama 0.40.16, `gemma3:1b` 모델, Python 3.14, `ollama` 파이썬 라이브러리 0.6.3으로 직접 돌려 본 것입니다. 시간과 답변 내용은 컴퓨터 사양, 버전, 모델, 실행할 때마다 달라질 수 있습니다. 예제에 넣은 회의 메모는 지어낸 가상의 내용입니다.

## 1. 스트리밍은 무엇이고 왜 쓰나요

Ollama 공식 문서는 스트리밍을 모델이 만들어 내는 대로 텍스트를 화면에 그릴 수 있게 해 주는 기능이라고 소개합니다. 다른 API의 설명도 비슷합니다. OpenAI 문서는 기본 동작이 답 전체를 만든 뒤 보내는 것이고, 스트리밍을 쓰면 모델이 생성을 이어 가는 동안 앞부분부터 출력하거나 처리할 수 있다고 설명합니다. Google 문서도 기본값은 생성이 모두 끝난 뒤 응답하는 것이며, 더 매끄러운 상호작용을 위해 스트리밍을 쓰라고 안내합니다.

여기서 꼭 알아야 할 용어가 하나 있습니다. 요청을 보낸 뒤 **첫 글자(토큰)가 도착할 때까지 걸린 시간**을 흔히 TTFT(time to first token)라고 부릅니다. 스트리밍은 답 전체를 만드는 시간을 줄여 주지 않습니다. 줄어드는 것은 TTFT, 즉 사용자가 아무것도 못 보고 기다리는 시간입니다.

한 가지 헷갈리기 쉬운 점이 있습니다. Ollama 문서에 따르면 스트리밍은 REST API에서는 기본으로 켜져 있고, SDK(파이썬·자바스크립트 라이브러리)에서는 기본으로 꺼져 있습니다. 그래서 `curl`로 부르면 조각조각 오고, 파이썬 라이브러리로 부르면 한 번에 옵니다.

## 2. 스트리밍 응답을 날것으로 보기

라이브러리를 쓰기 전에, 응답이 실제로 어떤 모양인지 먼저 봅니다. 표준 라이브러리 `urllib`만으로 Chat API를 부르고 받은 줄을 그대로 찍는 `01_raw_ndjson.py`입니다. `stream` 항목을 넣지 않았으니 REST API의 기본값대로 스트리밍으로 옵니다.

```python
import json
import urllib.request

body = {
    "model": "gemma3:1b",
    "messages": [{"role": "user", "content": "HTTP가 뭔지 한 문장으로 알려 줘."}],
    "options": {"temperature": 0, "seed": 42},
}
req = urllib.request.Request(
    "http://localhost:11434/api/chat",
    data=json.dumps(body).encode(),
    headers={"Content-Type": "application/json"},
)
with urllib.request.urlopen(req) as resp:
    print("Content-Type:", resp.headers["Content-Type"])
    lines = [line.decode() for line in resp]  # 한 줄이 JSON 하나

print("줄 수:", len(lines))
for line in lines[:3]:
    print(line.strip())
print("...")
print(lines[-1].strip())
```

제 환경의 실행 결과입니다.

```text
Content-Type: application/x-ndjson
줄 수: 32
{"model":"gemma3:1b","created_at":"2026-11-28T08:14:28.929134Z","message":{"role":"assistant","content":"HTTP"},"done":false}
{"model":"gemma3:1b","created_at":"2026-11-28T08:14:28.936561Z","message":{"role":"assistant","content":"는"},"done":false}
{"model":"gemma3:1b","created_at":"2026-11-28T08:14:28.942101Z","message":{"role":"assistant","content":" 웹"},"done":false}
...
{"model":"gemma3:1b","created_at":"2026-11-28T08:14:29.101269Z","message":{"role":"assistant","content":""},"done":true,"done_reason":"stop","total_duration":1010207084,"load_duration":801227459,"prompt_eval_count":21,"prompt_eval_cached_count":0,"prompt_eval_duration":34783000,"eval_count":32,"eval_duration":172073000}
```

읽는 법은 간단합니다.

- 한 줄이 JSON 하나입니다. 이런 형식을 **NDJSON**(newline-delimited JSON)이라고 하고, Ollama 문서도 스트리밍 응답이 `application/x-ndjson` 형식이라고 밝힙니다.
- 각 줄의 `message.content`에는 답 전체가 아니라 **새로 나온 조각**만 들어 있습니다. 화면에 보여 줄 때는 이어 붙여야 합니다.
- 마지막 줄만 `done`이 `true`이고, 이 줄에 토큰 수와 걸린 시간 통계가 실려 왔습니다. 문서의 스트리밍 예시에는 마지막 줄에 `done`과 `done_reason`만 보이지만, 제 환경에서는 위처럼 통계도 함께 왔습니다.

조각이 글자 단위가 아니라는 점도 눈여겨보세요. "HTTP", "는", " 웹"처럼 모델이 한 번에 만드는 단위(토큰)로 나뉘어 옵니다. 토큰이 무엇인지는 [LLM은 다음 단어를 어떻게 고를까](/2026/11/26/llm-next-token-logprobs-temperature/)에서 다뤘습니다.

## 3. 파이썬 라이브러리로 스트리밍 받기

공식 파이썬 라이브러리에서는 `stream=True`만 넣으면 됩니다. 그러면 `chat()`이 완성된 응답 대신 조각을 하나씩 내주는 반복 객체를 돌려줍니다.

```python
from ollama import chat

stream = chat(
    model="gemma3:1b",
    messages=[{"role": "user", "content": "스트리밍이 뭔지 두 문장으로 알려 줘."}],
    stream=True,
)

answer = ""
for chunk in stream:
    print(chunk.message.content, end="", flush=True)
    answer += chunk.message.content  # 조각을 이어 붙여 전체 답을 만든다
print()
```

주의할 곳이 두 군데 있습니다. `print`에 `flush=True`를 주지 않으면 출력이 모였다가 한꺼번에 나와 스트리밍처럼 보이지 않을 수 있습니다. 그리고 대화를 이어 가려면 조각을 모아 둔 `answer`를 대화 기록에 넣어야 합니다. Ollama 문서도 대화 기록을 유지하려면 조각난 항목을 누적해야 한다고 안내합니다.

## 4. 첫 글자까지 걸리는 시간 재기

### 한 번에 받기와 스트리밍 비교

이제 숫자로 확인합니다. 같은 질문을 한 번에 받는 방식과 스트리밍 방식으로 5번씩 보내고, 첫 글자까지 걸린 시간과 전체 시간의 중앙값을 구하는 `02_ttft.py`의 핵심 부분입니다. 시간은 `time.perf_counter()`로 요청 직전부터 잽니다.

```python
MODEL = "gemma3:1b"
MESSAGES = [{"role": "user", "content": "REST API가 무엇인지 초보자에게 다섯 문장으로 설명해 줘."}]
OPTIONS = {"temperature": 0, "seed": 42}


def once_blocking():
    start = time.perf_counter()
    r = chat(model=MODEL, messages=MESSAGES, options=OPTIONS)
    total = time.perf_counter() - start
    return total, total, r.eval_count  # 답 전체가 와야 첫 글자를 볼 수 있다


def once_streaming():
    start = time.perf_counter()
    first = None
    last = None
    for chunk in chat(model=MODEL, messages=MESSAGES, options=OPTIONS, stream=True):
        if first is None and chunk.message.content:
            first = time.perf_counter() - start
        last = chunk
    return first, time.perf_counter() - start, last.eval_count
```

측정 전에 짧은 요청을 한 번 보내 모델을 메모리에 올려 두었습니다. 결과는 다음과 같습니다.

| 방식 | 첫 글자까지 | 전체 | 생성 토큰 |
|---|---|---|---|
| 한 번에 받기 | 0.976초 | 0.976초 | 172~177개 |
| 스트리밍 | 0.017초 | 0.990초 | 177개 |

전체 시간은 거의 같습니다. 달라진 것은 첫 글자가 보이는 시점으로, 0.976초에서 0.017초로 당겨졌습니다. 1B급 작은 모델이라 차이가 1초 안쪽이지만, 답이 길거나 모델이 느릴수록 "한 번에 받기"의 대기 시간은 전체 생성 시간만큼 늘어납니다. 참고로 `temperature`와 `seed`를 고정했는데도 생성 토큰 수가 172개인 실행과 177개인 실행이 섞여 있었습니다. 설정을 고정해도 결과가 매번 완전히 같다고 가정하면 안 된다는 뜻입니다.

### 첫 글자가 늦어지는 두 가지 이유

스트리밍을 켜도 첫 글자가 늦을 때가 있습니다. 마지막 조각에 실려 오는 통계를 보면 이유를 나눠 볼 수 있습니다. 공식 문서의 설명은 다음과 같고, 시간 값은 모두 나노초 단위입니다.

| 항목 | 뜻 |
|---|---|
| `load_duration` | 모델을 불러오는 데 쓴 시간 |
| `prompt_eval_count` | 프롬프트의 토큰 수 |
| `prompt_eval_duration` | 캐시되지 않은 프롬프트 토큰을 평가하는 데 쓴 시간 |
| `eval_count` | 응답으로 생성한 토큰 수 |
| `eval_duration` | 토큰을 생성하는 데 쓴 시간 |
| `total_duration` | 전체 시간 |

`03_cold_warm.py`는 `ollama stop gemma3:1b`로 모델을 메모리에서 내린 뒤, 네 가지 경우의 첫 글자 시간과 통계를 함께 찍습니다. 긴 입력은 가상의 회의 메모 한 줄을 150번 반복해 만들었습니다.

| 경우 | 첫 글자까지 | `load` | `prompt_eval` |
|---|---|---|---|
| 모델이 메모리에 없음, 짧은 질문 | 0.614초 | 0.546초 | 0.056초(23토큰) |
| 모델이 메모리에 있음, 짧은 질문 | 0.016초 | 0.001초 | 0.013초(23토큰) |
| 모델이 메모리에 있음, 긴 입력 | 0.927초 | 0.001초 | 0.919초(2,432토큰) |
| 같은 긴 입력을 다시 보냄 | 0.014초 | 0.001초 | 0.007초(2,432토큰) |

첫 글자 시간은 대략 `load_duration`과 `prompt_eval_duration`을 더한 값과 비슷했습니다. 즉 첫 글자가 늦어지는 이유는 크게 두 가지입니다.

- **모델 불러오기:** 모델이 메모리에 없으면 먼저 불러와야 합니다. Ollama FAQ에 따르면 모델은 기본으로 5분 동안 메모리에 머물다 내려가고, 이 시간은 `keep_alive`로 바꿀 수 있습니다. 빈 요청을 보내 모델을 미리 올려 두는 방법도 FAQ에 나와 있습니다.
- **입력 읽기:** 모델은 답을 시작하기 전에 입력 전체를 읽어야 합니다. 입력이 2,432토큰으로 늘자 첫 글자까지 0.927초가 걸렸습니다.

네 번째 줄이 흥미롭습니다. 똑같은 긴 입력을 다시 보내자 `prompt_eval` 시간이 0.007초로 줄었습니다. 문서가 이 항목을 "캐시되지 않은" 프롬프트 토큰의 평가 시간이라고 설명하고 캐시에서 읽은 토큰 수를 담는 항목(`prompt_eval_cached_count`)도 따로 두는 것으로 보아, 직전 요청과 겹치는 앞부분을 다시 계산하지 않은 것으로 해석했습니다. 이 부분은 문서의 항목 설명과 측정값을 바탕으로 한 제 해석입니다.

## 5. 중간에 그만 받기

### 반복문을 나오고 스트림 닫기

사용자가 "중지" 버튼을 누르거나 다른 화면으로 넘어가면 남은 답은 필요 없습니다. 이때 화면 출력만 멈추면 될까요. `04_cancel.py`는 600토큰짜리 긴 답을 요청한 뒤 100자를 받은 시점에 반복문을 빠져나오고 `stream.close()`로 스트림을 닫습니다.

```python
def run(limit_chars=None):
    start = time.perf_counter()
    text = ""
    chunks = 0
    done = False
    stream = chat(model=MODEL, messages=MESSAGES, options=OPTIONS, stream=True)
    try:
        for chunk in stream:
            text += chunk.message.content
            chunks += 1
            done = chunk.done
            if limit_chars and len(text) >= limit_chars:
                break  # 예: 사용자가 '중지' 버튼을 눌렀다
    finally:
        stream.close()  # 연결을 닫아 서버에 그만 받겠다고 알린다
    elapsed = time.perf_counter() - start
    print(f"받은 글자 {len(text)}자, 조각 {chunks}개, {elapsed:.2f}초, 마지막 조각 도착: {done}")
    return text
```

```text
[끝까지 받기]
받은 글자 910자, 조각 601개, 3.32초, 마지막 조각 도착: True
[100자에서 취소]
받은 글자 100자, 조각 71개, 0.40초, 마지막 조각 도착: False
```

끝까지 받으면 3.32초가 걸리는 요청이 0.40초에 끝났습니다. 서버도 정말 멈췄는지는 Ollama 서버 로그(macOS에서는 `~/.ollama/logs/server.log`)로 확인했습니다. 끝까지 받은 요청에는 `stop processing: n_tokens = 625`가, 취소한 요청에는 `cancel task`와 `stop processing: n_tokens = 98`이 남아 있었습니다. 연결이 닫히자 서버가 생성을 중단한 것입니다.

다만 이 동작은 제가 본 Ollama 공식 문서(스트리밍, Chat API, FAQ)에는 설명되어 있지 않았습니다. 이 버전에서 관찰한 결과이므로, 버전을 올린 뒤에는 같은 방법으로 다시 확인해 보시길 권합니다.

### 닫지 않으면 서버는 계속 일합니다

`stream.close()`를 빼면 어떻게 될까요. `04b_break_without_close.py`는 똑같이 100자에서 반복문을 빠져나오되, 스트림을 닫지 않은 채 5초 동안 다른 일을 합니다. 이번에는 서버 로그에 `cancel task`가 없었고, `n_tokens = 625`와 함께 3.34초 동안 끝까지 생성한 기록이 남았습니다.

화면에는 100자만 보였지만 모델은 아무도 읽지 않을 500여 토큰을 더 만든 셈입니다. 로컬에서는 그동안 컴퓨터가 헛일을 하고, 토큰 수로 요금을 매기는 API라면 비용과 이어질 수 있는 문제입니다. 그래서 반복문을 `try`로 감싸고 `finally`에서 닫는 습관을 권합니다. 예외가 나서 빠져나올 때도 닫히기 때문입니다.

취소했을 때 알아 둘 점이 하나 더 있습니다. 위 결과처럼 마지막 조각(`done: true`)이 오지 않으므로 `eval_count` 같은 통계도 받지 못합니다. 취소된 답의 길이를 기록해야 한다면 받은 조각을 직접 세어야 합니다.

### 제한 시간으로 끊기

"최대 몇 초까지만 기다린다"는 식으로 끊고 싶을 때는 비동기 클라이언트가 편합니다. 라이브러리의 `AsyncClient`는 `stream=True`일 때 비동기 반복 객체를 돌려주고, Python 3.11부터 쓸 수 있는 `asyncio.timeout()`은 제한 시간이 지나면 진행 중인 작업을 취소하고 `TimeoutError`를 일으킵니다. `05_async_timeout.py`의 핵심 부분입니다.

```python
text = ""
start = time.perf_counter()
try:
    async with asyncio.timeout(1.0):  # 1초가 지나면 이 블록 안의 작업을 취소한다
        async for chunk in await client.chat(model=MODEL, messages=MESSAGES, options=OPTIONS, stream=True):
            text += chunk.message.content
    print("제한 시간 안에 끝남")
except TimeoutError:
    print(f"제한 시간 초과: {time.perf_counter() - start:.2f}초에 중단, 그때까지 {len(text)}자 받음")
```

```text
제한 시간 초과: 1.00초에 중단, 그때까지 267자 받음
```

이 경우에도 서버 로그에 `cancel task`와 `n_tokens = 201`이 남아, 서버 쪽 생성이 함께 멈춘 것을 확인했습니다. 시간이 지나도 그때까지 받은 `text`는 남아 있으니, 버릴지 "여기까지만 생성됨"이라고 보여 줄지는 서비스 성격에 맞게 정하면 됩니다.

## 6. 브라우저까지 이어 주는 중계 서버

### 또 하나의 형식, SSE

실제 서비스에서는 브라우저가 모델 서버를 직접 부르지 않고 중간에 내 서버를 둡니다. 이때 브라우저로 스트리밍을 보내는 데 흔히 쓰는 형식이 **SSE**(server-sent events)입니다. OpenAI와 Anthropic의 문서도 자사 API의 스트리밍이 SSE로 온다고 설명합니다.

Ollama의 OpenAI 호환 주소(`/v1/chat/completions`)로 스트리밍을 요청해 응답을 그대로 찍어 보면(`06_sse_openai.py`) 형식의 차이가 보입니다. 긴 줄은 일부를 `…`로 줄였습니다.

```text
Content-Type: text/event-stream
data: {"id":"chatcmpl-588","object":"chat.completion.chunk",…,"choices":[{"index":0,"delta":{"role":"assistant","content":"HTTP"},"finish_reason":null}]}

data: {"id":"chatcmpl-588","object":"chat.completion.chunk",…,"choices":[{"index":0,"delta":{"content":"는"},"finish_reason":null}]}

...
data: {"id":"chatcmpl-588",…,"choices":[],"usage":{"prompt_tokens":21,…,"completion_tokens":32,"total_tokens":53},…}

data: [DONE]
```

MDN 문서에 따르면 SSE는 `text/event-stream` 형식으로 응답하고, 메시지 하나는 줄바꿈 두 번으로 끝나는 텍스트 블록이며, 내용은 `data:`로 시작하는 줄에 담습니다. 두 형식을 나란히 놓으면 이렇습니다.

| | Ollama 기본 API (`/api/chat`) | OpenAI 호환 주소 (`/v1/chat/completions`) |
|---|---|---|
| 형식 | NDJSON | SSE |
| Content-Type | `application/x-ndjson` | `text/event-stream` |
| 조각 구분 | 줄바꿈 한 번 | `data:` 줄 + 빈 줄 |
| 새 조각 위치 | `message.content` | `choices[0].delta.content` |
| 끝 표시 | `"done": true`인 줄 | `data: [DONE]` |
| 토큰 수 | 마지막 줄에 포함 | `stream_options`의 `include_usage`를 켜면 끝에 `usage` 조각 |

### 표준 라이브러리로 만든 중계 서버

Ollama에서 받은 조각을 SSE로 바꿔 브라우저에 흘려보내는 가장 작은 서버를 만들어 봅니다. 핵심은 **브라우저가 연결을 끊으면 Ollama 쪽 스트림도 닫는 것**입니다. `07_relay_server.py`입니다.

```python
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, urlparse

from ollama import chat

MODEL = "gemma3:1b"


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        question = parse_qs(urlparse(self.path).query).get("q", [""])[0]
        self.send_response(200)
        self.send_header("Content-Type", "text/event-stream; charset=utf-8")
        self.send_header("Cache-Control", "no-cache")
        self.end_headers()

        stream = chat(
            model=MODEL,
            messages=[{"role": "user", "content": question}],
            options={"num_predict": 600},
            stream=True,
        )
        sent = 0
        try:
            for chunk in stream:
                data = json.dumps({"text": chunk.message.content}, ensure_ascii=False)
                self.wfile.write(f"data: {data}\n\n".encode())
                self.wfile.flush()  # 모아 두지 않고 바로 보낸다
                sent += 1
            self.wfile.write(b"data: [DONE]\n\n")
            print(f"끝까지 보냄: 조각 {sent}개", flush=True)
        except (BrokenPipeError, ConnectionResetError):
            print(f"브라우저가 끊음: 조각 {sent}개 보낸 뒤 중단", flush=True)
        finally:
            stream.close()  # Ollama 쪽 생성도 멈춘다

    def log_message(self, *args):
        pass


ThreadingHTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```

서버를 띄우고 다른 터미널에서 `curl`로 시험합니다. `-N`은 받은 내용을 모으지 않고 바로 출력하는 옵션입니다.

```bash
curl -sN -G --data-urlencode "q=스트리밍이 뭔지 한 문장으로 알려 줘." http://127.0.0.1:8000/chat
```

```text
data: {"text": "스트"}

data: {"text": "리"}

data: {"text": "밍"}

...
data: [DONE]
```

이번에는 `--max-time 0.5`를 붙여, 0.5초 뒤에 브라우저가 창을 닫은 상황을 흉내 냅니다.

```bash
curl -sN --max-time 0.5 -G --data-urlencode "q=한국의 사계절을 주제로 아주 긴 수필을 써 줘." http://127.0.0.1:8000/chat
```

중계 서버의 출력입니다.

```text
끝까지 보냄: 조각 30개
브라우저가 끊음: 조각 83개 보낸 뒤 중단
```

두 번째 요청은 `curl`이 0.5초에 끊자 중계 서버가 쓰기 오류를 받고 스트림을 닫았습니다. Ollama 서버 로그에도 `cancel task`와 `n_tokens = 111`이 남아, 600토큰까지 가지 않고 멈춘 것을 확인했습니다. 실제 브라우저에서는 MDN이 설명하는 `AbortController`로 `fetch` 요청을 중단할 수 있고, 그러면 서버에서는 지금처럼 연결이 끊긴 것으로 보입니다.

이 서버는 원리를 보여 주는 예제입니다. 질문을 주소(쿼리 문자열)에 싣고 있는데, 주소는 서버 로그나 브라우저 기록에 남기 쉬우므로 실제 서비스에서는 POST 본문으로 받아야 합니다. 인증, 입력 길이 제한, 동시 요청 제한도 없습니다.

## 7. 한계와 주의할 점

- **스트리밍은 품질을 바꾸지 않습니다.** 빨라 보일 뿐 답의 내용은 같습니다. 취소 실험에서 받은 수필 앞부분에는 한국어 문장 한가운데에 뜻을 알 수 없는 외국어 글자가 섞여 있었습니다. 3번 예제의 "스트리밍이 뭔지 알려 줘"라는 질문에는 파일을 빠르게 내려받거나 올리는 기술이라는, 이 글의 스트리밍과는 거리가 먼 답을 했습니다. 작은 모델의 답은 스트리밍이든 아니든 확인하고 써야 합니다.
- **보여 준 글자는 되돌릴 수 없습니다.** 답을 다 받은 뒤 검사해서 걸러 내는 방식은 스트리밍에서는 그대로 쓸 수 없습니다. OpenAI 문서도 운영 환경에서 스트리밍하면 완성된 내용을 검수하기가 더 어려워진다고 주의를 줍니다. 형식 검증이 필요한 JSON 출력이라면 끝까지 받은 뒤 검증하는 편이 단순합니다.
- **도중에 실패할 수 있습니다.** 응답 코드 200을 받은 뒤에도 스트림 중간에 오류가 날 수 있습니다. Ollama 파이썬 라이브러리 문서는 스트리밍 중에 오류가 감지되면 예외를 일으킨다고 설명하고, Anthropic 문서도 이벤트 스트림 중간에 오류가 올 수 있다고 안내합니다. 절반만 받은 답을 어떻게 처리할지 미리 정해 두세요.
- **취소 동작은 직접 확인하세요.** 연결을 닫으면 생성이 멈춘다는 것은 이 글의 환경에서 로그로 관찰한 결과입니다. 다른 버전, 다른 API, 중간에 프록시가 있는 구성에서는 직접 확인해야 합니다.
- **숫자는 이 환경의 결과입니다.** 0.017초 같은 값은 작은 모델을 같은 컴퓨터에서 부른 경우입니다. 모델이 크거나 네트워크를 거치면 달라집니다.
- **라이선스와 규정:** `gemma3`는 Gemma Terms of Use를 따릅니다. 업무에 쓰기 전에 모델 라이선스와 사내 규정을 확인하세요. 중계 서버를 만들면 사용자의 질문이 내 서버를 지나가므로, 개인정보가 들어 있을 수 있는 질문과 답을 로그에 그대로 남기지 않도록 주의해야 합니다.

## 마무리

- 스트리밍은 전체 생성 시간을 줄이지 않고, 첫 글자가 보이기까지의 시간(TTFT)을 줄입니다. 제 환경에서는 0.976초가 0.017초가 됐습니다.
- Ollama의 기본 API는 NDJSON, OpenAI 호환 주소는 SSE로 조각을 보냅니다. 조각에는 새로 나온 부분만 들어 있으니 이어 붙여야 합니다.
- 첫 글자가 늦다면 마지막 조각의 `load_duration`(모델 불러오기)과 `prompt_eval_duration`(입력 읽기)을 먼저 보세요.
- 그만 받을 때는 반복문만 나오지 말고 스트림을 닫아야 합니다. 닫지 않았을 때는 서버가 끝까지 생성했습니다.
- 중계 서버는 브라우저 연결이 끊기면 모델 쪽 스트림도 함께 닫도록 만듭니다.

## 참고 자료

- Ollama, [Streaming (Capabilities)](https://docs.ollama.com/capabilities/streaming)
- Ollama, [Streaming (API)](https://docs.ollama.com/api/streaming)
- Ollama, [Generate a chat message](https://docs.ollama.com/api/chat)
- Ollama, [OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility)
- Ollama, [FAQ](https://docs.ollama.com/faq)
- Ollama, [ollama-python](https://github.com/ollama/ollama-python)
- OpenAI, [Streaming API responses](https://developers.openai.com/api/docs/guides/streaming-responses)
- Anthropic, [Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming)
- Google, [Text generation](https://ai.google.dev/gemini-api/docs/text-generation)
- MDN Web Docs, [Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events), 2026-09-03
- MDN Web Docs, [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController), 2025-09-17
- ndjson, [NDJSON - Newline delimited JSON](https://github.com/ndjson/ndjson-spec), 2014-10-19
- Python Software Foundation, [Coroutines and Tasks](https://docs.python.org/3/library/asyncio-task.html), 2026-11-27
- Google, [Gemma Terms of Use](https://ai.google.dev/gemma/terms)
