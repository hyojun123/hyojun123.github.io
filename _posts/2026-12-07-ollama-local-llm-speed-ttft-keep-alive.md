---
layout: post
title: '로컬 LLM 속도 재기: Ollama로 모델 로딩·첫 토큰·초당 토큰을 나눠 보고 keep_alive와 동시 요청 영향 확인하기'
author : 효준
date: 2026-12-07 17:00
tags: [ai]
image: /files/covers/shard.jpg
---

## "느리다"를 숫자로 나눠 보기

로컬 LLM을 서비스에 붙여 보면 "가끔 첫 답이 유난히 늦다", "사람이 몰리면 답이 안 온다" 같은 말을 듣게 됩니다. 그런데 느리다는 말 하나에는 서로 다른 원인이 섞여 있습니다. 모델을 메모리에 올리는 시간, 입력을 읽는 시간, 답을 한 토큰씩 만드는 시간, 앞 요청이 끝나기를 기다리는 시간이 모두 다릅니다.

이 글에서는 Ollama가 응답에 담아 주는 시간 정보를 이용해 응답 시간을 **모델 로딩, 첫 토큰, 초당 토큰** 세 부분으로 나눠 재 봅니다. 이어서 모델을 메모리에 얼마나 남길지 정하는 `keep_alive`와, 요청 여러 개를 한꺼번에 보냈을 때 무슨 일이 생기는지도 직접 확인합니다.

[스트리밍 응답 글](/2026/11/28/ollama-streaming-cancel-ttft/)에서 첫 글자 시간(TTFT)을 잠깐 다뤘다면, 이번에는 측정 범위를 넓혀 "어디서 시간이 새는지"를 찾는 방법에 집중합니다. Ollama 설치가 처음이라면 [Ollama로 로컬 LLM 시작하기](/2026/11/24/ollama-local-llm-start/)를 먼저 보고 오세요.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, macOS 26.6.2, Ollama 0.40.16, `gemma3:1b`(Q4_K_M 양자화) 모델로 직접 돌려 본 것입니다. 속도는 기기 사양, Ollama 버전, 그 순간 다른 프로그램이 쓰는 자원에 따라 크게 달라질 수 있으니 숫자 자체보다 **비교와 측정 방법**을 참고해 주세요.

## 1. 응답 시간은 세 부분으로 나뉩니다

Ollama의 `/api/chat`, `/api/generate`는 답이 끝나면 사용량 정보를 함께 돌려줍니다. 스트리밍으로 받을 때는 마지막 조각(`done: true`)에 들어 있습니다. 공식 문서의 Usage 페이지가 설명하는 항목은 다음과 같고, 시간 값의 단위는 모두 **나노초**입니다.

| 항목 | 뜻 |
|---|---|
| `total_duration` | 응답을 만드는 데 걸린 전체 시간 |
| `load_duration` | 모델을 불러오는 데 걸린 시간 |
| `prompt_eval_count` | 입력 토큰 수 |
| `prompt_eval_cached_count` | 캐시에서 읽은 입력 토큰 수 |
| `prompt_eval_duration` | 캐시되지 않은 입력 토큰을 처리하는 데 걸린 시간 |
| `eval_count` | 출력 토큰 수 |
| `eval_duration` | 출력 토큰을 만드는 데 걸린 시간 |

이 값으로 응답 시간을 세 덩어리로 볼 수 있습니다.

- **모델 로딩(`load_duration`)**: 모델이 메모리에 없을 때만 크게 나옵니다.
- **첫 토큰까지(TTFT)**: 로딩 시간과 입력 처리 시간(`prompt_eval_duration`)이 대부분을 차지합니다. Anthropic의 지연 시간 문서도 TTFT를 "요청을 보낸 뒤 첫 토큰이 만들어지기까지의 시간"으로 정의하고, 스트리밍을 쓸 때 특히 중요하다고 설명합니다.
- **초당 토큰(tokens/s)**: 답을 만드는 속도입니다. `eval_count`를 `eval_duration`(초 단위로 바꾼 값)으로 나누면 됩니다.

나노초를 초로 바꾸려면 10억(1e9)으로 나눕니다. 예를 들어 `eval_count`가 200이고 `eval_duration`이 1,150,000,000이면 1.15초에 200토큰이니 약 174 tokens/s입니다.

<img src="{{ site.baseurl }}/files/ollama-local-llm-speed-ttft-keep-alive/latency-timeline.svg" alt="응답 시간을 모델 로딩(load_duration), 입력 처리(prompt_eval_duration), 토큰 생성(eval_duration) 막대로 나눈 타임라인. 처음(콜드)은 로딩 0.543초와 입력 처리 0.075초로 첫 토큰까지 0.622초, 전체 1.75초이고, 모델이 올라간 뒤에는 로딩 0.000초, 입력 처리 0.014초로 첫 토큰까지 0.016초, 전체 1.14초다" style="max-width:100%;height:auto;">

## 2. 가장 빠른 확인: `--verbose`

코드를 짜기 전에 터미널에서 바로 볼 수도 있습니다. `ollama run --help`에 나오는 `--verbose` 옵션을 붙이면 답 아래에 시간 정보를 보여 줍니다.

```bash
ollama run gemma3:1b --verbose "로컬 LLM을 한 문장으로 설명해 줘."
```

이 Mac에서 나온 시간 정보 부분은 다음과 같습니다(모델이 이미 메모리에 올라가 있던 상태).

```text
total duration:       301.69425ms
load duration:        1.213ms
prompt eval count:    23 token(s)
prompt eval duration: 52.21ms
prompt eval rate:     440.53 tokens/s
eval count:           45 token(s)
eval duration:        245.336ms
eval rate:            183.42 tokens/s
```

`eval rate`가 초당 토큰, `prompt eval rate`가 입력을 읽는 속도입니다. 다만 한 번 돌린 숫자는 흔들림이 크고, 첫 토큰이 화면에 뜨는 시각은 따로 보여 주지 않습니다. 그래서 아래에서는 짧은 파이썬 스크립트로 여러 번 재고 비교합니다.

## 3. 측정 스크립트 만들기

추가 패키지 없이 파이썬 표준 라이브러리(`urllib`, `threading`)만 씁니다. 스트리밍으로 요청해서 **첫 내용이 담긴 조각이 도착한 시각**을 클라이언트에서 직접 재고, 마지막 조각에서 서버가 알려 준 통계를 꺼냅니다.

```python
import json
import time
import urllib.request

BASE = "http://localhost:11434"
MODEL = "gemma3:1b"
# 비교가 흔들리지 않도록 출력 길이와 무작위성을 고정
OPTIONS = {"temperature": 0, "seed": 42, "num_predict": 200}


def post(path, body):
    req = urllib.request.Request(
        BASE + path, data=json.dumps(body).encode(),
        headers={"Content-Type": "application/json"},
    )
    return urllib.request.urlopen(req, timeout=300)


def measure(prompt, keep_alive=None, options=OPTIONS):
    body = {"model": MODEL, "messages": [{"role": "user", "content": prompt}],
            "stream": True, "options": options}
    if keep_alive is not None:
        body["keep_alive"] = keep_alive
    start = time.perf_counter()
    ttft, last = None, None
    with post("/api/chat", body) as r:
        for line in r:                      # 한 줄에 JSON 조각 하나
            chunk = json.loads(line)
            if ttft is None and chunk.get("message", {}).get("content"):
                ttft = time.perf_counter() - start
            if chunk.get("done"):
                last = chunk                # 통계는 마지막 조각에
    ns = 1e9
    return {
        "wall": time.perf_counter() - start,
        "ttft": ttft,
        "load": last["load_duration"] / ns,
        "prompt_tokens": last["prompt_eval_count"],
        "prompt_cached": last.get("prompt_eval_cached_count", 0),
        "prompt_sec": last["prompt_eval_duration"] / ns,
        "out_tokens": last["eval_count"],
        "eval_sec": last["eval_duration"] / ns,
        "tok_per_sec": last["eval_count"] / (last["eval_duration"] / ns),
    }
```

`num_predict: 200`은 출력 토큰 수의 상한입니다. 답 길이가 매번 달라지면 전체 시간을 비교하기 어려우므로 상한을 정하고 `temperature: 0`, `seed`로 답을 최대한 비슷하게 만들었습니다. 전체 코드는 실험별 함수와 결과 출력까지 포함해 100줄 남짓입니다.

## 4. 처음 부를 때와 이어서 부를 때

먼저 모델을 메모리에서 내린 뒤 같은 질문을 네 번 연속으로 보냈습니다. 모델을 내리는 방법은 공식 FAQ에 나온 대로 `keep_alive: 0`인 빈 요청을 보내는 것입니다(터미널에서는 `ollama stop gemma3:1b`).

```python
post("/api/generate", {"model": MODEL, "keep_alive": 0}).read()
```

결과는 다음과 같습니다. 입력은 37토큰짜리 짧은 질문입니다.

| 회차 | 전체 | 첫 토큰 | 로딩 | 입력 처리(캐시) | 출력 | 초당 토큰 |
|---|---|---|---|---|---|---|
| 처음(콜드) | 1.75초 | 0.622초 | 0.543초 | 0.075초 (0) | 200토큰 | 177.4 |
| 이어서 1 | 1.14초 | 0.016초 | 0.000초 | 0.014초 (32) | 200토큰 | 178.5 |
| 이어서 2 | 1.18초 | 0.015초 | 0.000초 | 0.013초 (32) | 200토큰 | 172.4 |
| 이어서 3 | 1.19초 | 0.015초 | 0.000초 | 0.013초 (32) | 200토큰 | 170.3 |

여기서 세 가지를 읽을 수 있습니다.

1. **첫 토큰 시간 차이는 거의 다 로딩 시간입니다.** 처음 부를 때 0.622초 중 0.543초가 로딩이었고, 모델이 올라간 뒤에는 첫 토큰이 0.016초 안팎으로 줄었습니다.
2. **초당 토큰은 콜드와 웜이 비슷합니다.** 170~178 tokens/s 사이로, 한 번 올라간 뒤의 생성 속도는 로딩과 관계가 없습니다.
3. **같은 앞부분은 캐시됩니다.** 두 번째부터는 37토큰 중 32토큰을 캐시에서 읽었다고 나옵니다.

같은 실험을 한 번 더 돌렸을 때는 콜드 로딩이 0.793초로 나왔습니다. 로딩 시간은 디스크·메모리 상황에 따라 흔들리니 여러 번 재서 범위로 보는 편이 안전합니다.

## 5. 입력이 길면 첫 토큰이 늦어집니다

다음은 입력 길이를 바꿔 본 결과입니다. 긴 입력은 같은 문장을 120번 반복한 가상의 사내 공지(1,835토큰)를 넣고 한 문장으로 요약해 달라고 했습니다.

| 입력 | 첫 토큰 | 입력 처리 시간 | 캐시된 입력 | 출력 |
|---|---|---|---|---|
| 짧은 입력(37토큰) | 0.016초 | 0.013초 | 32 | 200토큰 |
| 긴 입력(1,835토큰) 처음 | 0.496초 | 0.489초 | 0 | 12토큰 |
| 긴 입력(1,835토큰) 다시 | 0.013초 | 0.007초 | 1,834 | 12토큰 |

긴 입력을 처음 보낼 때는 모델이 이미 올라가 있었는데도 첫 토큰이 0.5초 가까이 걸렸습니다. 이때 시간은 로딩이 아니라 입력 처리(`prompt_eval_duration`)에서 나왔습니다. 똑같은 입력을 다시 보내자 1,834토큰을 캐시에서 읽었고 입력 처리 시간이 0.007초로 줄었습니다.

실무에서 이 차이는 중요합니다. RAG처럼 매번 검색한 문서를 길게 붙이는 구조라면, 모델을 계속 띄워 둬도 첫 토큰은 입력 길이만큼 늦어집니다. 반대로 시스템 프롬프트처럼 매번 같은 앞부분은 캐시 덕을 볼 수 있습니다. 입력이 길어질 때 컨텍스트 창이 어떻게 차는지는 [컨텍스트 창 글](/2026/11/29/llm-context-window-num-ctx-chat-history/)에서 다뤘습니다.

## 6. keep_alive: 모델을 얼마나 메모리에 둘까

### 문서에 나온 규칙

공식 FAQ에 따르면 모델은 기본으로 **5분** 동안 메모리에 머물다 내려갑니다. `/api/generate`와 `/api/chat`의 `keep_alive` 값으로 이 시간을 바꿀 수 있습니다.

| `keep_alive` 값 | 동작 |
|---|---|
| `"10m"`, `"24h"` 같은 기간 문자열 | 그 시간만큼 유지 |
| `3600` 같은 숫자 | 초 단위로 유지 |
| `-1`, `"-1m"` 같은 음수 | 계속 유지 |
| `0` | 답을 만든 뒤 바로 내림 |

서버 전체 기본값은 서버를 시작할 때 `OLLAMA_KEEP_ALIVE` 환경 변수로 바꿀 수 있고, 요청에 넣은 `keep_alive`가 이 환경 변수보다 우선한다고 FAQ에 나와 있습니다. 지금 메모리에 무엇이 올라가 있고 언제 내려갈지는 `/api/ps`(터미널에서는 `ollama ps`)의 `expires_at`으로 확인합니다.

### 직접 확인하기

`keep_alive`를 10초로 주고 요청한 뒤 `/api/ps`를 보고, 15초를 기다렸다가 다시 봤습니다.

```python
def running():
    with urllib.request.urlopen(BASE + "/api/ps") as r:
        return [(m["name"], m["expires_at"]) for m in json.load(r)["models"]]

measure(PROMPT, keep_alive="10s")
print(running())   # 10초 뒤로 예약된 expires_at
time.sleep(15)
print(running())   # 빈 목록
```

```text
10s 요청 직후 /api/ps: [('gemma3:1b', '2026-12-07T17:14:23.210968+09:00', ...)]
15초 뒤 /api/ps: []
다시 부르기  전체 1.77s | 첫 토큰 0.618s | 로딩 0.543s | ...
```

예정대로 15초 뒤에는 목록이 비었고, 다시 부르자 로딩 0.543초가 다시 붙었습니다. `keep_alive: 0`으로 요청하면 1초 뒤 목록이 이미 비어 있었고, `-1`로 요청하면 `expires_at`이 2319년으로 찍혔습니다. 사실상 내리지 않는다는 뜻입니다.

### 문서와 다르게 보인 부분

하나는 문서만 읽고 예상한 것과 달랐습니다. `keep_alive: -1`로 요청한 다음 **`keep_alive` 없이** 다시 요청했더니, 기본값 5분으로 돌아가지 않고 `expires_at`이 여전히 2319년이었습니다. 이어서 `"5m"`을 명시해 보내자 그제야 5분 뒤로 바뀌었습니다.

```text
keep_alive=-1 요청 뒤:        expires_at 2319-03-19T17:01:50...
keep_alive 없이 다시 요청한 뒤: expires_at 2319-03-19T17:01:51...
keep_alive='5m' 지정 뒤:      expires_at 2026-12-07T17:19:43...
```

FAQ의 "기본 5분"은 맞지만, 이 환경(Ollama 0.40.16)에서는 한 번 바꾼 유지 시간이 값을 생략한 다음 요청에서 그대로 이어졌습니다. 이 동작의 이유는 문서에서 확인하지 못했습니다. 그러니 유지 시간이 중요하다면 **요청마다 `keep_alive`를 명시**하고 `ollama ps`로 결과를 확인하는 편이 안전합니다.

### 어떤 값을 고를까

정답은 없고 메모리와 첫 응답 속도를 맞바꾸는 문제입니다.

- 사람이 가끔 쓰는 개인용 도구라면 기본 5분이 무난합니다.
- 요청이 드문드문 오는데 첫 응답이 늦으면 안 되는 서비스라면 유지 시간을 늘리거나, FAQ에 나온 대로 빈 요청(`{"model": "gemma3:1b"}`)을 보내 미리 올려 둘 수 있습니다.
- 메모리가 빠듯해서 다른 작업과 나눠 써야 한다면 짧게 두거나 `0`으로 바로 내립니다.

이 실험에서 `gemma3:1b`는 `/api/ps` 기준으로 약 975MB(974,693,334바이트)를 차지했고 `ollama ps`에는 `100% GPU`로 표시됐습니다. 모델이 클수록 계속 띄워 둘 때의 부담도 커집니다.

## 7. 요청을 한꺼번에 보내면

### 실험

모델을 미리 올려 둔 뒤 같은 질문을 1개, 2개, 4개, 8개씩 스레드로 동시에 보냈습니다. 각 요청의 첫 토큰 시간과 요청별 초당 토큰, 그리고 전체 출력 토큰을 걸린 시간으로 나눈 "합계 처리량"을 봤습니다.

```python
import threading

for n in (1, 2, 4, 8):
    results = [None] * n
    def work(i):
        results[i] = measure(PROMPT)
    start = time.perf_counter()
    threads = [threading.Thread(target=work, args=(i,)) for i in range(n)]
    for t in threads: t.start()
    for t in threads: t.join()
    total = time.perf_counter() - start
    # 첫 토큰 최소·최대, 요청별 tok/s, 합계 처리량을 출력
```

| 동시 요청 | 전체 시간 | 첫 토큰(가장 빠른 요청) | 첫 토큰(가장 늦은 요청) | 요청별 초당 토큰 | 합계 처리량 |
|---|---|---|---|---|---|
| 1개 | 1.13초 | 0.016초 | 0.016초 | 179.3 | 176.8 tok/s |
| 2개 | 2.26초 | 0.016초 | 1.153초 | 178.0~181.1 | 177.1 tok/s |
| 4개 | 4.56초 | 0.019초 | 3.446초 | 174.4~180.0 | 175.5 tok/s |
| 8개 | 9.03초 | 0.017초 | 7.890초 | 175.4~182.0 | 177.2 tok/s |

### 읽는 법

요청 수가 두 배가 될 때마다 전체 시간도 거의 두 배가 됐고, 합계 처리량은 177 tok/s 근처에서 그대로였습니다. 요청별 생성 속도도 혼자 보낼 때와 같았습니다. 반면 가장 늦은 요청의 첫 토큰 시간은 1.2초, 3.4초, 7.9초로 늘었습니다. 요청이 **동시에 처리된 게 아니라 한 줄로 서서 하나씩** 처리된 모양입니다.

공식 FAQ는 한 모델이 동시에 처리하는 요청 수를 `OLLAMA_NUM_PARALLEL`로 정한다고 설명합니다. 값을 정하지 않으면 Metal에서 도는 MLX는 사용 가능한 메모리를 보고 보수적인 값을 고르고, **다른 백엔드는 1**이 기본입니다. 이 실험에서 `ollama ps`의 `RUNNER` 칸에는 `llamacpp`가 표시됐고 서버에 해당 환경 변수를 따로 정하지 않았으므로, 결과는 문서의 "기본 1"과 맞아떨어집니다.

FAQ에는 이 밖에도 알아 둘 설정이 있습니다.

- `OLLAMA_NUM_PARALLEL`을 늘리면 병렬 요청 수만큼 컨텍스트가 커져 메모리를 더 씁니다. 문서 예시로는 2K 컨텍스트에 병렬 4개면 8K가 됩니다.
- `OLLAMA_MAX_QUEUE`는 바쁠 때 줄 세울 수 있는 요청 수이며 기본 512입니다. 넘치면 서버가 `503`으로 거절합니다.
- `OLLAMA_MAX_LOADED_MODELS`는 동시에 올릴 수 있는 모델 수입니다.

이 글에서는 다른 작업에 영향을 주지 않으려고 서버 설정을 바꾸지 않았습니다. 따라서 `OLLAMA_NUM_PARALLEL`을 늘렸을 때 이 Mac에서 처리량이 얼마나 오르는지는 확인하지 않았습니다. 바꿔 보려면 서버를 해당 환경 변수와 함께 다시 시작해야 하고, 늘린 만큼 메모리 사용도 함께 재 봐야 합니다.

### 서비스에서 뜻하는 것

줄 서기 구조에서는 사용자가 체감하는 첫 토큰 시간이 "앞에 선 요청들이 답을 다 만드는 시간"만큼 늘어납니다. 8명이 동시에 200토큰짜리 답을 요청하면 마지막 사람은 첫 글자를 보기까지 8초 가까이 기다립니다. 그래서 평균만 보지 말고 **가장 늦은 요청(또는 상위 백분위)의 첫 토큰 시간**을 따로 기록해야 합니다.

OpenAI의 지연 시간 최적화 문서가 꼽는 원칙 중 "토큰을 덜 생성하기", "입력 토큰을 덜 쓰기"는 로컬 LLM에도 그대로 통합니다. 이 실험에 대입하면 답 길이 상한(`num_predict`)을 줄이는 것만으로 줄 선 요청 하나하나가 빨리 끝나, 뒤에 선 요청의 대기도 함께 줄어듭니다.

## 8. 한계와 주의할 점

**속도는 품질이 아닙니다.** `--verbose` 예시에서 모델은 로컬 LLM을 "컴퓨터에게 직접 학습시킨 텍스트를 활용"하는 모델이라고 설명했는데, 로컬 실행이라는 핵심과는 거리가 있는 설명입니다. 1B 모델은 빠른 대신 이런 부정확한 답을 자주 낼 수 있으니, 모델을 고를 때는 속도와 별개로 실제 업무 질문으로 답을 확인해야 합니다.

**측정값은 이 환경의 숫자입니다.** 같은 Mac에서도 반복할 때마다 로딩 시간이 0.54초에서 0.79초까지 흔들렸습니다. 다른 앱이 GPU나 메모리를 쓰고 있으면 결과가 달라지고, 모델 크기·양자화·Ollama 버전이 바뀌면 숫자가 크게 달라집니다. 비교할 때는 같은 조건에서 여러 번 재고 중간값과 최댓값을 함께 보세요.

**클라이언트 측정과 서버 통계는 다릅니다.** 서버가 알려 주는 `eval_duration`에는 네트워크와 대기 시간이 들어가지 않습니다. 동시 요청 실험에서 요청별 tokens/s는 그대로였지만 사용자가 기다린 시간은 크게 늘었던 것처럼, 사용자 경험은 반드시 클라이언트에서 따로 재야 합니다.

**라이선스를 확인하세요.** `gemma3` 모델은 Ollama 모델 페이지와 `ollama show` 결과에 Gemma Terms of Use가 적용된다고 나옵니다. 서비스에 넣기 전에는 해당 약관을 직접 읽어 보세요.

**개인정보와 사내 규정도 챙기세요.** 로컬 모델은 입력이 외부로 나가지 않는다는 장점이 있지만, 측정용 로그에 실제 사용자 입력을 그대로 남기면 그 로그가 새로운 유출 경로가 됩니다. 이 글의 예제처럼 가상의 질문으로 측정하고, 실제 트래픽으로 잴 때는 시간 값만 남기는 것이 좋습니다. 회사 장비에 모델을 띄울 때는 사내 보안 규정도 먼저 확인하세요.

## 마무리

- 응답 시간은 **로딩(`load_duration`) + 입력 처리(`prompt_eval_duration`) + 생성(`eval_duration`)**으로 나눠 보고, 초당 토큰은 `eval_count / eval_duration`으로 계산합니다(시간 단위는 나노초).
- 이 환경에서 첫 토큰 시간 차이의 대부분은 모델 로딩(약 0.5~0.8초)이었고, 모델이 올라간 뒤에는 0.016초 안팎이었습니다.
- 입력이 길면 모델이 떠 있어도 첫 토큰이 늦어지고(1,835토큰에 약 0.5초), 같은 앞부분은 캐시되어 빨라집니다.
- `keep_alive`로 메모리 유지 시간을 정할 수 있지만, 이 환경에서는 한 번 바꾼 값이 생략한 다음 요청에도 이어졌으니 요청마다 명시하고 `ollama ps`로 확인하세요.
- 기본 설정에서 동시 요청은 한 줄로 처리되어 합계 처리량은 그대로이고 늦게 온 요청의 첫 토큰만 늘었습니다. 평균보다 가장 늦은 요청의 시간을 보세요.

로컬 LLM 앞에 캐시를 두면 같은 질문은 모델을 아예 부르지 않고 답할 수도 있습니다. 다음 글에서는 똑같은 질문 캐시와 비슷한 질문 캐시를 만들어 보고, 캐시가 엉뚱한 답을 돌려주는 위험까지 살펴보겠습니다.

## 참고 자료

- Ollama, [Usage](https://docs.ollama.com/api/usage)
- Ollama, [FAQ](https://docs.ollama.com/faq)
- Ollama, [List running models](https://docs.ollama.com/api/ps)
- Ollama, [Generate a chat message](https://docs.ollama.com/api/chat)
- Ollama, [Generate a response](https://docs.ollama.com/api/generate)
- Ollama, [gemma3](https://ollama.com/library/gemma3) 모델 페이지
- Anthropic, [Reducing latency](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-latency)
- OpenAI, [Latency optimization](https://developers.openai.com/api/docs/guides/latency-optimization)
- Google, [Gemma Terms of Use](https://ai.google.dev/gemma/terms)
