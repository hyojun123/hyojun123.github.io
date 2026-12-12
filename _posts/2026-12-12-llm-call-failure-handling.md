---
layout: post
title: 'LLM 호출 실패 대응: 타임아웃·재시도·빈 답·형식 오류를 한 함수에서 처리하기'
author : 효준
date: 2026-12-12 17:00
tags: [ai]
image: /files/covers/railway-switch.jpg
---

## LLM 호출은 생각보다 자주, 여러 모양으로 실패합니다

LLM 기능을 처음 붙일 때는 보통 `requests.post()` 한 줄과 `json.loads()` 한 줄로 시작합니다. 개발 환경에서는 잘 돌다가, 서비스에 올리면 응답이 오지 않거나, 서버가 바쁘다고 거절하거나, 200은 왔는데 답이 비어 있거나, JSON이 중간에 끊긴 채로 오는 일이 생깁니다. 이 실패들은 원인도 다르고, 다시 보내면 되는 것과 다시 보내도 소용없는 것이 섞여 있습니다.

이 글은 이런 실패를 **한 호출 함수 안에서** 나눠 처리하는 방법을 정리합니다. Ollama·Anthropic·OpenAI 공식 문서가 오류를 어떻게 설명하는지 먼저 보고, 실패를 일부러 만들어 내는 작은 가짜 서버로 각 경우를 재현합니다. 마지막으로 형식 검증에 실패했을 때 "오류를 알려 주고 다시 요청"하는 방법이 실제로 얼마나 통하는지 재 봅니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, macOS 26.6.2, Python 3.14.0, httpx 0.28.1, Pydantic 2.14.4, Ollama 0.40.16, `gemma3:1b` 모델로 직접 돌려 본 것입니다. 시간과 모델 답은 컴퓨터 사양, 버전, 실행할 때마다 달라질 수 있습니다. 예제의 서점과 고객 문의는 모두 설명을 위해 지어낸 가상의 내용입니다.

## 1. LLM 호출 실패는 세 갈래로 나뉩니다

공식 문서들을 보면 오류를 처리하는 기준은 비슷합니다. 핵심은 **다시 보내서 나아질 수 있는 실패인지**를 먼저 가르는 것입니다.

<img src="{{ site.baseurl }}/files/llm-call-failure-handling/failure-kinds.svg" alt="call_llm 한 번 호출이 세 갈래로 나뉘는 그림. 첫째는 HTTP 400·404와 기한 초과처럼 바로 실패로 돌려주는 경우, 둘째는 연결 실패·타임아웃과 HTTP 429·500·502·503처럼 기다렸다가 다시 시도하는 경우, 셋째는 잘림·빈 답·형식 검증 실패처럼 200인데 쓸 수 없는 답이다. 아래에는 형식을 통과해도 라벨이 맞는지나 지어낸 내용은 호출 함수가 알 수 없어 업무 규칙 검증·사람 검수·대체 응답으로 넘긴다는 설명이 있다." style="max-width:100%;height:auto;">

| 갈래 | 예 | 처리 |
|---|---|---|
| 다시 보내도 같은 실패 | 400(잘못된 요청), 401·403(인증·권한), 404(없는 모델) | 재시도하지 않고 바로 오류로 돌려줌 |
| 잠시 뒤면 될 수 있는 실패 | 연결 실패, 타임아웃, 429, 500, 502, 503 | 기다렸다가 횟수를 정해 재시도 |
| 200인데 쓸 수 없는 답 | 출력 한도에서 잘림, 빈 답, JSON 형식·검증 실패 | 원인에 맞게 고쳐서 다시 요청하거나 실패 처리 |

### 공식 문서가 말하는 것

**Ollama** 오류 문서는 400, 404, 429, 500, 502, 503 등을 설명하고, 오류 본문은 `{"error": "..."}` 모양이라고 적습니다. 로컬 서버는 요청 대기열이 가득 차면 503을 돌려주고, 대기열 크기(`OLLAMA_MAX_QUEUE`)의 기본값은 512라고 FAQ에 나와 있습니다. 또 생성이 시작되기 전에 요청이 취소되면 표준이 아닌 499를 돌려준다고 합니다.

스트리밍에서는 주의할 점이 하나 더 있습니다. Ollama 문서에 따르면 응답이 이미 시작된 뒤에 오류가 나면 상태 코드는 바뀌지 않고, 스트림 안에 `error` 필드가 있는 줄이 들어옵니다. 그리고 `/api/chat`과 `/api/generate`에서 `done: true` 없이 끝난 스트림은 HTTP 200이어도 완료되지 않은 것으로 봐야 한다고 적혀 있습니다. 스트리밍 구현은 [LLM 스트리밍 응답 구현하기](/2026/11/28/ollama-streaming-cancel-ttft/)에서 다뤘습니다.

**Anthropic** 오류 문서는 429(요청 한도), 500, 504(처리 중 시간 초과), 529(일시적 과부하) 등을 설명합니다. 공식 SDK는 실패한 요청을 기본으로 최대 두 번 더(모두 세 번) 보내고, 연결 오류·타임아웃·408·409·429·500 이상을 재시도한다고 적혀 있습니다. `retry-after` 헤더가 있으면 그 값을 따르고, 없으면 0.5초에서 8초 사이의 지수 백오프를 쓴다고 합니다. 단, 월 지출 한도에 걸린 429는 `retry-after` 없이 접근이 풀릴 때까지 계속 실패한다고 따로 적어 두었습니다.

**OpenAI** 오류 코드 문서도 429를 여러 종류로 나눕니다. 요청 속도 제한은 `Retry-After`를 따라 속도를 늦추면 되지만, 크레딧 소진이나 지출 한도 초과는 다시 보내도 접근이 돌아오지 않는다고 설명합니다. 같은 429라도 **오류 본문의 코드를 봐야** 재시도 여부를 정할 수 있다는 뜻입니다. 공식 파이썬 SDK README에는 기본 타임아웃이 10분, 기본 재시도가 2번이라고 나와 있습니다.

## 2. 호출 함수를 만들기 전에 정할 것 세 가지

### 타임아웃은 연결과 읽기를 나눕니다

HTTPX 문서는 타임아웃을 connect(연결), read(응답 조각 받기), write(요청 조각 보내기), pool(연결 풀에서 연결 얻기) 네 가지로 나누고, 기본값은 네트워크가 5초 동안 조용하면 `TimeoutException`을 내는 것이라고 설명합니다. LLM 호출에서는 연결은 짧게(몇 초), 읽기는 모델이 답을 다 만드는 시간보다 넉넉하게 잡는 것이 기본입니다. 스트리밍을 쓰지 않으면 모델이 답을 다 만들 때까지 아무것도 오지 않으므로, 읽기 타임아웃이 곧 "답 하나를 기다리는 최대 시간"이 됩니다.

### 재시도 횟수보다 전체 기한이 먼저입니다

"3번 재시도"만 정해 두면, 읽기 타임아웃 20초짜리 호출이 세 번 실패할 때 사용자는 1분 넘게 기다립니다. 그래서 호출 함수에는 **전체 기한(deadline)** 을 주고, 매 시도의 읽기 타임아웃을 남은 시간 이하로 줄이고, 기다릴 시간이 남은 시간보다 길면 바로 멈추게 합니다. 재시도가 장애를 키우는 이유와 재시도 예산은 [재시도 폭풍](/2026/11/25/retry-backoff-jitter-budget/) 글에서, 타임아웃 값을 정하는 방법은 [타임아웃·서킷 브레이커·벌크헤드](/2026/11/26/timeout-circuit-breaker-bulkhead/) 글에서 자세히 다뤘습니다.

### SDK의 재시도와 겹치지 않게 합니다

OpenAI·Anthropic SDK는 이미 기본으로 재시도를 합니다. 그 위에 내 코드에서 또 3번 재시도를 감싸면 최악의 경우 3 × 3 = 9번 요청이 나갑니다. SDK를 쓴다면 SDK의 재시도는 네트워크·상태 코드 오류에 맡기고, 내 함수는 SDK가 모르는 실패(빈 답, 잘림, 형식 오류)만 처리하거나, 반대로 SDK의 `max_retries`를 0으로 두고 내 함수 한곳에서 처리하는 식으로 **한 층에서만** 재시도하는 편이 좋습니다.

## 3. 따라 하기: 실패를 나눠 처리하는 호출 함수

예제는 Ollama의 `/api/chat`을 httpx로 부르고, 답을 Pydantic 모델로 검증합니다. 가상의 서점 고객 문의를 `label`(배송·환불·계정·기타)과 `summary`(30자 이내)로 나누는 작업입니다.

```python
from typing import Literal
from pydantic import BaseModel, Field

class Ticket(BaseModel):
    label: Literal["배송", "환불", "계정", "기타"]
    summary: str = Field(min_length=1, max_length=30)
```

### 호출 함수 전체

```python
import random, time
import httpx
from pydantic import BaseModel, ValidationError

OLLAMA_CHAT = "http://localhost:11434/api/chat"
RETRY_STATUS = {429, 500, 502, 503}       # 잠시 뒤 다시 하면 될 수 있는 상태 코드


class LLMCallError(Exception):
    def __init__(self, kind, detail, attempts):
        super().__init__(f"{kind} after {attempts} attempt(s): {detail}")
        self.kind, self.detail, self.attempts = kind, detail, attempts


def backoff(attempt, base=0.5, cap=8.0):
    """지수 백오프 + 전체 지터: 0 ~ min(cap, base * 2^attempt) 사이 무작위."""
    return random.uniform(0, min(cap, base * 2 ** attempt))


def call_llm(messages, schema: type[BaseModel], *, model="gemma3:1b", url=OLLAMA_CHAT,
             deadline_s=30.0, max_attempts=3, read_timeout=20.0, num_predict=256,
             temperature=0.0, seed=None, fmt="schema", log=print):
    start = time.monotonic()
    msgs = list(messages)
    last = None
    for attempt in range(1, max_attempts + 1):
        remaining = deadline_s - (time.monotonic() - start)
        if remaining <= 0:
            raise LLMCallError("deadline", last, attempt - 1)
        timeout = httpx.Timeout(connect=2.0, read=min(read_timeout, remaining), write=5.0, pool=2.0)
        options = {"temperature": temperature, "num_predict": num_predict}
        if seed is not None:
            options["seed"] = seed
        body = {"model": model, "messages": msgs, "stream": False,
                "format": schema.model_json_schema() if fmt == "schema" else "json",
                "options": options}
        retry_after = None
        t0 = time.monotonic()
        try:
            r = httpx.post(url, json=body, timeout=timeout)
        except httpx.ConnectError as e:
            kind, last = "connect_error", str(e)
        except httpx.TimeoutException as e:
            kind, last = type(e).__name__, str(e) or "timeout"
        else:
            if r.status_code in RETRY_STATUS:
                kind, last = f"http_{r.status_code}", r.text[:200]
                retry_after = r.headers.get("Retry-After")
            elif r.status_code != 200:            # 400·404 등: 다시 보내도 같은 결과
                raise LLMCallError(f"http_{r.status_code}", r.text[:200], attempt)
            else:
                data = r.json()
                content = data.get("message", {}).get("content", "")
                if "error" in data:
                    kind, last = "error_body", data["error"]
                elif data.get("done_reason") == "length":
                    kind, last = "truncated", content[-60:]
                    num_predict *= 2              # 같은 한도로 다시 하면 또 잘린다
                elif not content.strip():
                    kind, last = "empty", repr(content)
                else:
                    try:
                        result = schema.model_validate_json(content)
                        log(f"  try {attempt}: ok ({time.monotonic() - t0:.2f}s)")
                        return result, {"attempts": attempt,
                                        "elapsed_s": round(time.monotonic() - start, 2)}
                    except ValidationError as e:
                        kind = "invalid"
                        last = "; ".join(f"{'.'.join(map(str, err['loc']))}: {err['msg']}"
                                         for err in e.errors())
                        # 무엇이 틀렸는지 알려 주고 다시 요청한다(원래 대화는 그대로 둔다)
                        msgs = list(messages) + [
                            {"role": "assistant", "content": content},
                            {"role": "user", "content": f"앞 답이 형식 규칙에 맞지 않습니다: {last}. 규칙에 맞게 JSON만 다시 출력하세요."}]
        log(f"  try {attempt}: {kind} ({time.monotonic() - t0:.2f}s) {str(last)[:80]}")
        if attempt == max_attempts:
            break
        wait = float(retry_after) if retry_after else backoff(attempt)
        if time.monotonic() - start + wait >= deadline_s:
            raise LLMCallError("deadline", last, attempt)
        time.sleep(wait)
    raise LLMCallError(kind, last, max_attempts)
```

코드에서 눈여겨볼 곳은 네 군데입니다.

- **실패 종류(`kind`)를 문자열로 남깁니다.** 호출하는 쪽은 `LLMCallError.kind`를 보고 "없는 모델"인지 "기한 초과"인지 구분해 다른 대체 응답을 고를 수 있습니다. 로그와 지표에도 이 값을 그대로 남기면 어떤 실패가 늘었는지 바로 보입니다.
- **잘렸을 때는 한도를 늘립니다.** Ollama 응답의 `done_reason`이 `"length"`이면 `num_predict` 한도에서 멈춘 것입니다. 같은 설정, 특히 `temperature` 0으로 다시 보내면 같은 자리에서 또 잘리므로 한도를 바꿔야 의미가 있습니다. 실무에서는 늘리는 상한도 함께 정해 둡니다.
- **200이어도 본문의 `error`를 봅니다.** Ollama 문서가 설명한 대로 오류가 본문 안에 들어올 수 있기 때문입니다.
- **형식 오류는 무엇이 틀렸는지 알려 주고 다시 요청합니다.** 다만 이 방법이 실제로 통하는지는 아래 실험에서 따로 확인합니다.

## 4. 실패를 일부러 만들어 확인하기

503, 빈 답, 응답 없는 서버는 정상 Ollama에서는 재현하기 어렵습니다. 그래서 `127.0.0.1`에서만 여는 작은 가짜 서버를 만들어, 경로에 따라 실패를 흉내 낸 뒤 나머지는 진짜 Ollama로 넘겼습니다.

```python
# fake_server.py 의 핵심 (전체는 표준 라이브러리 http.server 로 약 60줄)
if self.path == "/busy/api/chat" and n <= 2:          # 큐가 찬 서버 흉내
    return self.send(503, {"error": "server busy"}, {"Retry-After": "1"})
if self.path == "/empty/api/chat" and n <= 1:         # 200인데 빈 답
    return self.send(200, {"message": {"role": "assistant", "content": ""},
                           "done": True, "done_reason": "stop"})
if self.path == "/hang/api/chat":                      # 응답이 오지 않는 서버
    time.sleep(60)
raw = forward(body)                                     # 나머지는 진짜 Ollama로
```

```bash
python3 run.py basic cold fake
```

실험은 두 번 돌렸고, 시간은 두 번의 범위로 적었습니다.

| 경우 | 시도별 결과 | 최종 | 걸린 시간 |
|---|---|---|---|
| 1. 없는 모델 이름 | 404 | 바로 실패(1번) | 0.06초 |
| 2. 서버가 꺼져 있음 | 연결 거부 ×3 | 실패(3번) | 0.74~1.11초 |
| 3. 정상 호출 | ok | 성공(1번) | 1.05~1.13초 |
| 4. `num_predict=8` | 잘림 → 잘림 → ok (8 → 16 → 32) | 성공(3번) | 1.24~2.80초 |
| 5. 모델이 내려간 상태 + 읽기 타임아웃 0.5초 | ReadTimeout ×3 | 실패(3번) | 2.32~3.07초 |
| 6. 503 + `Retry-After: 1` 두 번 | 503 → 503 → ok | 성공(3번) | 2.85~3.19초 |
| 7. 200인데 빈 답 한 번 | empty → ok | 성공(2번) | 0.26~1.04초 |
| 8. 응답 없는 서버, 읽기 3초, 기한 8초 | ReadTimeout ×2(1회차) / ×3(2회차) | 실패 | 6.35~8.02초 |

### 결과에서 읽을 것

**바로 실패해야 할 것은 바로 실패했습니다.** 404는 0.06초 만에 끝났습니다. 없는 모델 이름을 백오프하며 세 번 보내 봐야 사용자 대기 시간만 늘어납니다. 반대로 서버가 꺼진 경우(2번)는 연결 오류라 재시도했지만, 세 번 모두 거부됐습니다. 서버 재시작처럼 잠깐 끊긴 경우라면 재시도로 살아나지만, 아예 꺼져 있으면 재시도로는 해결되지 않으므로 이런 실패가 반복되면 [서킷 브레이커](/2026/11/26/timeout-circuit-breaker-bulkhead/)로 호출 자체를 멈추는 편이 낫습니다.

**타임아웃이 정상 응답 시간보다 짧으면 재시도는 시간만 씁니다.** 5번에서 읽기 타임아웃을 0.5초로 두자 세 번 모두 실패했습니다. 같은 실행에서 Ollama가 돌려준 `load_duration`을 보면 모델을 메모리에 올리는 데 0.54~0.55초가 걸렸고, 모델이 올라간 뒤에도 스키마를 준 호출은 0.23~1.16초가 걸렸습니다. 즉 이 값은 "모델이 처음 뜰 때"만이 아니라 평소에도 모자란 값이었습니다. 읽기 타임아웃은 평소 응답 시간을 재 보고 정해야 하고, 모델이 처음 뜨는 시간이 문제라면 타임아웃을 줄이기보다 미리 올려 두는 편이 맞습니다. Ollama FAQ는 모델 이름만 담은 빈 요청으로 모델을 미리 올릴 수 있고, 기본으로 모델을 5분 동안 메모리에 둔다고 설명합니다. 로딩 시간과 `keep_alive`는 [로컬 LLM 속도 재기](/2026/12/07/ollama-local-llm-speed-ttft-keep-alive/)에서 자세히 다뤘습니다.

**`Retry-After`를 따르면 서버가 정한 간격으로 다시 보냅니다.** 6번은 1초씩 두 번 기다린 뒤 세 번째에 성공했습니다. 이 헤더가 있을 때 임의의 짧은 백오프로 더 자주 두드리면, 바쁜 서버에 부하만 더 얹게 됩니다.

**전체 기한이 사용자 대기 시간의 상한이 됩니다.** 8번은 읽기 3초 × 3번이면 9초를 넘길 수 있는 설정이었지만, 첫 실행에서는 두 번째 실패 뒤 기다릴 시간이 기한을 넘기자 6.35초에 멈췄고, 두 번째 실행에서는 세 번째 시도의 읽기 타임아웃을 남은 1.77초로 줄여 8.02초에 끝났습니다. 두 번 모두 기한 8초 언저리에서 멈췄습니다.

## 5. 형식 오류에 "다시 요청"은 얼마나 통할까

형식 검증에 실패하면 Pydantic 오류를 모델에게 알려 주고 다시 요청하는 방법을 많이 씁니다. 이것이 실제로 얼마나 고쳐지는지 보려고, 가상의 문의 8개를 `temperature` 0.7, `seed` 1~3으로 모두 24번 호출했습니다. 한 번은 Ollama `format`에 JSON 스키마를 넘겼고(스키마 강제), 한 번은 `format: "json"`으로 JSON이라는 것만 지정했습니다.

```bash
python3 run.py validate json
```

| 방식 | 첫 시도에 검증 통과 | 재요청으로 고쳐짐 | 끝까지 실패 | 라벨이 맞음 |
|---|---|---|---|---|
| 스키마 강제 | 24/24 | — | 0/24 | 18/24 |
| `format: "json"`만 | 7/24 | 0/17 | 17/24 | 7/7 (통과한 것 중) |

### 스키마 없이: 재요청으로 하나도 고쳐지지 않았습니다

`format: "json"`만 준 경우 24번 중 17번이 검증에 실패했고, 오류를 알려 주고 두 번 더 요청했지만 **17번 모두 끝까지 고쳐지지 않았습니다.** 틀린 모양은 세 가지였습니다.

- 정해진 라벨 밖의 값: 비밀번호 문의에 `{"label": "로그인", ...}`처럼 목록에 없는 라벨을 썼습니다.
- 길이 초과: 요약이 30자를 넘었습니다.
- 아예 다른 구조: 날씨 질문에는 `{"날짜": "2024년 5월 16일", "서울 날씨": "맑음"}`처럼 요구한 필드 없이 엉뚱한 JSON을 만들었습니다.

1B 크기의 작은 모델 하나로 얻은 결과라 큰 모델에서도 같다고 말할 수는 없습니다. 다만 실무에서 가져갈 점은 분명합니다. **재요청은 공짜가 아니고, 고쳐진다는 보장도 없습니다.** 형식 재요청은 1번 정도로 제한하고, 그래도 실패하면 오류로 돌려주는 편이 사용자 대기 시간과 비용을 아낍니다. 앞서 [LLM 답을 JSON으로 받기](/2026/11/27/ollama-structured-output-pydantic/) 글의 실험에서는 재요청으로 검증을 통과한 경우가 있었지만, 맞던 합계를 틀린 값으로 바꿔 통과하는 등 정답은 하나도 나오지 않았습니다. 재요청은 검증을 통과하게 만들 수는 있어도 답을 맞게 만들어 주지는 않습니다.

### 스키마 강제: 형식은 지켰지만 다른 문제가 생겼습니다

스키마를 넘기자 24번 모두 첫 시도에 검증을 통과했습니다. 그런데 통과한 결과를 열어 보면 문제가 남아 있습니다.

- **라벨이 틀렸습니다.** 비밀번호 문의 3번은 `환불`·`기타`·`환불`, 회원 탈퇴 문의 3번은 모두 `환불`로 나왔습니다. 24번 중 6번이 틀렸고, 검증은 모두 통과했습니다.
- **요약이 30자에서 잘렸습니다.** 24개 중 12개가 정확히 30자였고, `내일 서울 날씨는 맑음. 최고 기온은 28도, 최저 기`처럼 단어 중간에서 끊긴 것도 많았습니다. 스키마의 길이 제한을 지키느라 문장이 끝나기 전에 멈춘 것으로 보입니다.
- **없는 정보를 지어냈습니다.** 날씨 질문의 요약에는 모델이 알 수 없는 기온이 들어 있었습니다.

이 세 가지는 호출 함수가 알 수 없습니다. 형식 검증은 "쓸 수 있는 모양인가"만 확인하고, "맞는 답인가"는 업무 규칙 검증, 표본 검수, 사람 확인처럼 다른 층에서 봐야 합니다. 요약 길이처럼 잘리면 곤란한 값은 스키마 상한을 여유 있게 두고, 프롬프트로 길이를 요청한 뒤 코드에서 따로 확인하는 편이 안전합니다.

## 6. 실무 적용 점검 목록

| 점검 | 이유 |
|---|---|
| 연결·읽기 타임아웃을 따로 두고, 읽기는 평소 응답 시간을 재서 정했는가 | 너무 짧으면 정상 요청도 실패하고 재시도가 시간만 씀 |
| 전체 기한이 있는가 | 재시도 횟수만으로는 사용자 대기 시간을 제한할 수 없음 |
| 400·401·403·404는 재시도하지 않는가 | 다시 보내도 같은 결과 |
| 429는 오류 코드까지 보는가 | 속도 제한은 기다리면 되지만 지출 한도·크레딧 소진은 기다려도 안 됨 |
| `Retry-After`를 따르는가 | 서버가 알려 준 간격보다 자주 두드리면 부하만 늘어남 |
| 재시도가 한 층에서만 일어나는가 | SDK 재시도 × 내 재시도 = 요청 수가 곱으로 늘어남 |
| `done_reason`과 빈 답을 확인하는가 | 200이어도 쓸 수 없는 답이 있음 |
| 형식 재요청 횟수를 제한했는가 | 이 실험에서는 재요청으로 고쳐진 경우가 없었음 |
| 실패 종류를 로그·지표에 남기는가 | 어떤 실패가 늘었는지 알아야 대응할 수 있음 |
| 최종 실패 때 보여 줄 대체 응답이 있는가 | "잠시 후 다시 시도해 주세요"라도 정해 두기 |

실패 종류를 남길 때는 요청 ID도 함께 남겨 두면 추적이 쉽습니다. Anthropic 문서는 모든 응답에 `request-id` 헤더가 있고, 오류 본문에도 같은 값이 `request_id`로 들어 있다고 설명합니다. 요청 ID를 로그에 남기는 방법은 [요청 ID 전파와 구조화 로그](/2026/12/09/request-id-propagation-structured-logging/) 글을 참고하세요.

## 7. 한계와 주의할 점

### 실험 범위

이 글의 시간과 결과는 로컬 Ollama, `gemma3:1b` 한 모델, 가상 문의 8개로 얻은 것입니다. 클라우드 API는 네트워크 지연과 요청 한도가 더해지므로 타임아웃과 재시도 간격을 따로 재서 정해야 합니다. 503·빈 답·응답 없음은 가짜 서버로 흉내 낸 것이고, 실제 서비스에서 이런 실패가 얼마나 자주 나는지를 보여 주는 숫자가 아닙니다.

### 재시도해도 되는 요청인지

LLM 호출 자체는 다시 보내도 대개 문제가 없지만, 호출 결과로 메일을 보내거나 결제를 하는 등 다른 동작이 이어지는 경우에는 재시도가 중복 실행으로 이어질 수 있습니다. 재시도는 "LLM에 묻는 부분"까지만 두고, 그 뒤의 동작은 한 번만 실행되게 나누는 편이 안전합니다. 또 유료 API에서는 재시도한 만큼 요청 수가 늘어나므로, 재시도 횟수는 비용 상한이기도 합니다.

### 개인정보와 로그

실패를 추적하려고 프롬프트와 응답 원문을 로그에 남기면 고객 개인정보가 함께 쌓일 수 있습니다. 로그에는 실패 종류, 시도 횟수, 시간, 요청 ID를 기본으로 남기고, 원문은 회사 규정이 허용하는 범위에서 가린 뒤 남기세요. 마스킹 방법은 [LLM 개인정보 마스킹](/2026/12/09/llm-pii-masking-regex-restore/)에서 다뤘습니다.

### 라이선스

`gemma3`는 Gemma Terms of Use를 따릅니다. 업무나 서비스에 쓰려면 약관을 먼저 확인하세요.

## 마무리

- LLM 호출 실패는 **바로 실패할 것**(400·404 등), **기다렸다 다시 할 것**(연결 실패·타임아웃·429·5xx), **200인데 쓸 수 없는 답**(잘림·빈 답·형식 오류) 세 갈래로 나눠 처리합니다.
- 재시도 횟수보다 **전체 기한**을 먼저 정합니다. 이 실험에서 응답 없는 서버를 만나도 호출은 기한 8초 언저리에서 멈췄습니다.
- 읽기 타임아웃은 평소 응답 시간을 재서 정합니다. 0.5초로 두자 세 번의 재시도가 모두 시간만 썼습니다.
- 형식 오류 재요청은 이 실험에서 17번 중 한 번도 고치지 못했습니다. 횟수를 1번 정도로 제한하고, 스키마 강제를 먼저 씁니다.
- 스키마를 통과해도 라벨이 틀리거나 요약이 잘리거나 내용을 지어낼 수 있습니다. 형식 검증과 내용 검증은 다른 층에서 합니다.

## 참고 자료

- Ollama, [Errors](https://docs.ollama.com/api/errors)
- Ollama, [Generate a chat message](https://docs.ollama.com/api/chat)
- Ollama, [Local FAQ](https://docs.ollama.com/faq)
- Anthropic, [Claude API errors](https://platform.claude.com/docs/en/api/errors)
- OpenAI, [Error codes](https://developers.openai.com/api/docs/guides/error-codes)
- OpenAI, [openai-python (README: Retries, Timeouts)](https://github.com/openai/openai-python)
- HTTPX, [Timeouts](https://www.python-httpx.org/advanced/timeouts/)
- Google, [Gemma Terms of Use](https://ai.google.dev/gemma/terms)
