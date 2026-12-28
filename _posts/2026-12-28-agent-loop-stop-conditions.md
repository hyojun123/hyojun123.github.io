---
layout: post
title: 'AI 에이전트 무한 반복 막기: 최대 단계·토큰·시간 예산과 같은 도구 호출 감지, 중간 결과 돌려주기'
author : 효준
date: 2026-12-28 17:00
tags: [ai]
image: /files/covers/code-festival.jpg
---

## 답은 안 나오는데 요금만 올라가는 에이전트

에이전트는 LLM이 도구를 부르고, 그 결과를 보고 다음 도구를 고르는 일을 되풀이하는 프로그램입니다. 언제 끝낼지도 보통 모델이 정합니다. 더 부를 도구가 없으면 답을 쓰고 끝납니다. 문제는 모델이 "이제 됐다"고 판단하지 못할 때입니다. 결과가 비어 있는 검색을 검색어만 바꿔 계속하거나, 같은 주문을 몇 번이고 다시 조회합니다.

"최대 10번"이라는 상한만 걸어도 끝없이 도는 일은 막을 수 있습니다. 하지만 그것만으로는 세 가지가 남습니다. 2번째부터 헛돌고 있었는데 10번을 다 채우고, 멈춘 뒤에는 오류만 남아 그동안 확인한 내용이 사라지고, 중간에 환불 같은 작업이 실행됐는지 사용자가 알 수 없습니다.

이 글에서는 예산으로 멈추기, 반복을 알아채고 일찍 멈추기, 멈출 때 중간 결과를 돌려주기를 하나의 파이썬 루프에 넣어 봅니다. 프레임워크를 쓰더라도 무엇을 설정하고 무엇을 직접 만들어야 하는지 가늠하는 기준이 됩니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, Python 3.15.2에서 직접 돌려 본 것입니다. 주제가 "모델이 이상하게 굴 때 루프가 어떻게 멈추는가"라서 Ollama나 실제 LLM은 실행하지 않고, 정해 둔 순서대로 도구를 부르는 가짜 LLM 함수를 썼습니다. 실제 모델에서 반복이 얼마나 자주, 어떤 모양으로 나는지는 모델과 환경에 따라 달라질 수 있습니다. 주문 번호와 상품은 모두 지어낸 것입니다.

## 1. 멈추는 조건은 누가 정하나

Anthropic의 에이전트 설계 글은 작업이 끝나면 루프도 끝나는 것이 보통이지만, 통제를 유지하려고 최대 반복 횟수 같은 정지 조건을 함께 두는 일도 흔하다고 설명합니다. 그런데 이 상한의 기본값은 도구마다 다릅니다. 2026년 12월 28일에 공식 문서를 열어 확인한 내용입니다.

| 도구 | 단계 상한 기본값 | 상한에 닿으면 |
|---|---|---|
| Claude Agent SDK | 없음(`max_turns`로 지정) | `error_max_turns` 결과를 돌려줌 |
| OpenAI Agents SDK(Python) | 10(`max_turns`) | `MaxTurnsExceeded` 예외 |
| Vercel AI SDK `ToolLoopAgent` | 20 | 루프를 멈춤 |

직접 만든 루프는 더 조심해야 합니다. Ollama의 도구 호출 문서에 나오는 예제처럼 `while True`로 돌리면서 도구 요청이 없을 때만 빠져나오면, 모델이 계속 도구를 부르는 한 끝나지 않습니다. 쓰고 있는 도구의 기본값부터 확인하고, 상한은 코드에 직접 적어 두는 편이 안전합니다.

## 2. 단계 수만 세면 놓치는 비용

단계마다 드는 비용은 같지 않습니다. 대화 기록을 매번 통째로 다시 보내는 방식이라면, 앞 단계의 도구 호출과 결과가 다음 입력에 계속 쌓이기 때문입니다. 가짜 LLM으로 짧은 조회 두 개를 번갈아 12번 부르게 하고, 토큰 대신 글자 수를 세어 봤습니다.

| 단계 | 이번 호출의 입력(글자) | 누적 입력+출력(글자) |
|---:|---:|---:|
| 1 | 51 | 104 |
| 2 | 238 | 391 |
| 4 | 611 | 1,528 |
| 8 | 1,357 | 6,040 |
| 12 | 2,103 | 13,536 |

8단계에서 12단계로 1.5배 늘었는데 누적은 2.2배가 됐습니다. 도구 결과가 긴 문서라면 차이는 더 벌어집니다. 그래서 단계 수와 별도로 **실행 전체의 누적 토큰**에 상한을 둡니다. 프롬프트 캐싱을 쓰면 실제 요금은 이 비율과 다를 수 있습니다.

시간도 따로 셉니다. AWS의 생성형 AI 설계 지침은 에이전트가 끝나는 데 걸릴 최대 시간을 추정할 때 모델 응답 시간, 도구 실행 시간, 네트워크 지연을 모두 넣으라고 권합니다. 단계가 3번뿐이어도 도구 하나가 1분씩 걸리면 사용자는 이미 떠났을 수 있습니다.

## 3. 루프 안에서 멈추는 지점

확인하는 곳은 세 군데입니다. LLM을 부르기 전, 도구를 실행하기 전, 도구를 실행한 뒤입니다. 어디서 멈추든 같은 모양의 결과를 돌려줍니다.

<img src="{{ site.baseurl }}/files/agent-loop-stop-conditions/loop-stop-points.svg" alt="에이전트 루프 흐름도. 호출 전 예산 확인, LLM 호출, 도구 실행 전 확인, 도구 실행 후 반복 확인 순서로 돌고, 도구 요청이 없으면 정상 종료한다. 예산 없음, 상한 도달, 반복 감지 중 하나면 중간에 멈추고 멈춘 이유, 확인한 내용, 이미 요청한 작업을 돌려준다." style="max-width:100%;height:auto;">

먼저 자료형입니다. `agent_loop.py`로 저장합니다. `Limits`의 숫자는 예제용이며, 정하는 방법은 7장에서 다룹니다.

```python
import json
import time
from collections import Counter
from dataclasses import dataclass, field
from typing import Callable


@dataclass
class Call:
    name: str
    args: dict


@dataclass
class Reply:                      # LLM 응답에서 루프가 쓰는 것만 추린 모양
    text: str = ""
    calls: list[Call] = field(default_factory=list)
    tokens: int = 0               # 이번 호출의 입력 + 출력 토큰


@dataclass
class Tool:
    run: Callable
    writes: bool = False          # 환불·발송처럼 바깥 상태를 바꾸는가
    volatile: tuple = ()          # 비교할 때 뺄 결과 필드(조회 시각 등)


@dataclass
class Limits:
    max_steps: int = 8            # LLM 호출 횟수
    max_tool_calls: int = 20
    max_tokens: int = 20_000      # 실행 전체의 누적
    max_seconds: float = 30.0
    max_same: int = 3             # 같은 호출이 같은 결과를 낸 횟수
    max_stale_steps: int = 3      # 새 정보가 없는 단계가 이어진 횟수


@dataclass
class Result:
    status: str                   # "done" 또는 "stopped"
    reason: str
    answer: str
    steps: int
    tokens: int
    facts: list                   # 조회로 알아낸 것
    actions: list                 # 이미 실행된 변경 작업
```

`Tool`에 붙인 표시 두 개가 뒤에서 중요합니다. `writes`는 환불이나 발송처럼 바깥 상태를 바꾸는 도구라는 뜻이고, `volatile`은 조회 시각처럼 부를 때마다 달라지지만 의미는 없는 결과 필드입니다.

이제 루프의 앞부분입니다. 같은 파일에 이어서 씁니다.

```python
def canon(value):
    return json.dumps(value, ensure_ascii=False, sort_keys=True)


def run_agent(llm, tools, question, limits=Limits(), clock=time.monotonic):
    messages = [{"role": "user", "content": question}]
    deadline = clock() + limits.max_seconds
    steps = tokens = last_tokens = tool_calls = stale_steps = 0
    same, seen, write_results = Counter(), set(), {}
    facts, actions = [], []

    def finish(status, reason, answer=""):
        return Result(status, reason, answer, steps, tokens, facts, actions)

    while True:
        # 1) 부르기 전에 예산을 확인한다
        if clock() >= deadline:
            return finish("stopped", "time")
        if tokens + last_tokens > limits.max_tokens:
            return finish("stopped", "tokens")

        try:
            reply = llm(messages, timeout=deadline - clock())
        except TimeoutError:
            return finish("stopped", "time")
        steps += 1
        tokens += reply.tokens
        last_tokens = reply.tokens

        if not reply.calls:
            return finish("done", "answered", reply.text)
        # 2) 결과를 읽어 줄 다음 호출이 없으면 도구도 실행하지 않는다
        if steps >= limits.max_steps:
            return finish("stopped", "steps")
```

눈여겨볼 곳은 세 군데입니다.

- **토큰은 부르기 전에 막습니다.** 다음 호출은 적어도 직전 호출만큼 든다고 보고, 그만큼이 남지 않으면 시작하지 않습니다. 누적 3,000으로 제한한 시험에서는 5번 부르고 2,325에서 멈췄습니다. 다만 추정이라서, 직전 도구 결과가 아주 길면 예산을 조금 넘길 수 있습니다.
- **남은 시간을 LLM에 넘깁니다.** 파이썬 함수는 밖에서 안전하게 강제로 끝내기 어렵습니다. 전체 제한이 30초인데 호출 하나의 타임아웃이 60초면 제한이 소용없으므로, 남은 시간을 그 호출의 타임아웃으로 씁니다.
- **마지막 단계에서 요청한 도구는 실행하지 않습니다.** 결과를 읽어 줄 다음 호출이 없기 때문입니다. 조회라면 낭비로 끝나지만 환불이라면 "실행은 됐는데 아무도 말해 주지 않은 작업"이 됩니다.

Claude Agent SDK 문서도 도구를 쓰는 차례 수에 마지막 답변용 한 번을 더해 상한을 잡으라고 안내합니다. 도구를 최대 7번 쓰는 작업이라면 이 루프에서도 `max_steps`는 8이어야 합니다.

## 4. 같은 호출인지 볼까, 같은 결과인지 볼까

예산은 마지막 안전장치입니다. 헛도는 것이 분명하면 예산을 다 쓰기 전에 멈추는 편이 낫습니다. 가장 먼저 떠오르는 방법은 "도구 이름과 인자가 같은 호출이 3번 나오면 멈춤"입니다. 이 방법이 충분한지 여섯 가지 상황에 대 봤습니다.

| 상황 | 기대 | 연속 3번 같은 호출 | 누적 3번 같은 호출 | 결과까지 비교(이 글) |
|---|---|---|---|---|
| 같은 조회 반복 | 멈춤 | 3단계 | 3단계 | 3단계 |
| 두 도구를 번갈아 호출 | 멈춤 | **못 잡음** | 5단계 | 5단계 |
| 검색어만 바꾸는데 계속 빈 결과 | 멈춤 | **못 잡음** | **못 잡음** | 4단계 |
| 결과에서 조회 시각만 바뀜 | 멈춤 | 3단계 | 3단계 | 3단계 |
| 진행률 확인(25→50→75→100%) | 완료 | **잘못 멈춤** | **잘못 멈춤** | 완료 |
| 주문 5건에 차례로 태그 달기 | 완료 | 완료 | 완료 | 완료 |

호출만 보면 양쪽으로 틀립니다. 검색어를 조금씩 바꾸는 헛수고는 놓치고, 결과가 달라지고 있는 진행률 확인은 끊어 버립니다. 그래서 이 글에서는 결과까지 보고 두 가지를 셉니다.

1. **같은 호출이 같은 결과를 낸 횟수**: 이름·인자·결과가 모두 같은 일이 3번이면 멈춥니다. 연속이 아니라 누적으로 세므로 번갈아 부르는 경우도 잡힙니다.
2. **새 정보가 없는 단계가 이어진 횟수**: 인자가 달라도 그 도구에서 이미 본 결과만 나온 단계가 3번 이어지면 멈춥니다.

루프의 나머지 부분입니다. 앞 코드의 `while True:` 안쪽에 그대로 이어집니다.

```python
        messages.append({"role": "assistant", "calls": [vars(c) for c in reply.calls]})
        new_info = False
        for call in reply.calls:
            if tool_calls >= limits.max_tool_calls:
                return finish("stopped", "tool_calls")
            if clock() >= deadline:
                return finish("stopped", "time")
            tool_calls += 1
            tool = tools.get(call.name)
            call_key = (call.name, canon(call.args))

            if tool is None:
                output = {"error": f"없는 도구: {call.name}"}
            elif call_key in write_results:      # 3) 같은 변경은 두 번 실행하지 않는다
                output = write_results[call_key]
            else:
                try:
                    output = tool.run(**call.args)
                except Exception as exc:
                    output = {"error": f"{type(exc).__name__}: {exc}"}
                if tool.writes:
                    write_results[call_key] = output
                    actions.append({"tool": call.name, "args": call.args, "output": output})
                    new_info = True

            # 4) 같은 호출이 같은 결과를 냈는지, 처음 보는 결과인지 센다
            skip = tool.volatile if tool else ()
            compare = canon({k: v for k, v in output.items() if k not in skip})
            same[(call_key, compare)] += 1
            count = same[(call_key, compare)]
            if (call.name, compare) not in seen:
                seen.add((call.name, compare))
                new_info = True
            if count == 1 and tool and not tool.writes and "error" not in output:
                facts.append({"tool": call.name, "args": call.args, "output": output})

            content = canon(output)
            if count == limits.max_same - 1:
                content += "\n[안내] 같은 호출에 같은 결과입니다. 다른 방법을 쓰거나 지금까지의 정보로 답하세요."
            messages.append({"role": "tool", "name": call.name, "content": content})
            if count >= limits.max_same:
                return finish("stopped", "same_call")

        stale_steps = 0 if new_info else stale_steps + 1
        if stale_steps >= limits.max_stale_steps:
            return finish("stopped", "no_progress")
```

인자와 결과는 `sort_keys=True`로 직렬화해 비교합니다. 모델이 `order_id`와 `amount`의 순서를 바꿔 내보내도 같은 호출로 봐야 하기 때문입니다. 도구의 결과는 모두 `dict`라고 가정했습니다.

도구에서 난 예외는 루프를 죽이지 않고 `error` 결과로 바꿔 모델에게 보여 줍니다. 모델이 인자를 고쳐 다시 부를 기회를 주되, 같은 오류가 되풀이되면 위의 감지에 걸립니다.

### 멈추기 전에 한 번 알려 주기

같은 결과가 2번째 나오면 바로 멈추지 않고 도구 결과 끝에 안내 한 줄을 붙입니다. 모델이 이 안내를 보고 답을 마무리하면 사용자는 중간에 끊긴 답 대신 완성된 답을 받습니다. 가짜 LLM이 안내를 보면 답하도록 만든 시험에서는 3번째 호출에서 정상 종료했습니다. 실제 모델이 안내를 따른다는 보장은 없으므로, 3번째에는 코드가 멈춥니다.

### 정상 작업을 반복으로 오해하는 경우

두 번째 기준에는 약점이 있습니다. 상품 5개의 재고를 차례로 조회했는데 결과가 모두 `{"stock": 0}`이면, 서로 다른 상품인데도 "이미 본 결과"가 됩니다. 실제로 시험해 보니 4번째 조회 뒤에 `no_progress`로 멈췄습니다.

해결은 도구 쪽에서 합니다. 결과에 `{"item": "상품1", "stock": 0}`처럼 **무엇을 조회했는지**를 넣으면 5건 모두 정상으로 끝납니다. 반대로 결과가 없는 검색은 `{"hits": []}`처럼 검색어를 빼고 돌려줘야 감지됩니다. 도구 결과의 모양이 곧 감지 기준이 되는 셈입니다.

## 5. 변경 작업은 반복 감지보다 먼저 막기

조회는 3번 하고 멈춰도 손해가 작습니다. 환불은 다릅니다. 앞의 감지는 실행한 뒤에 세므로, 3번째에 멈췄다면 이미 3번 환불된 뒤입니다. 그래서 `writes=True`인 도구는 같은 인자로 다시 요청하면 **실행하지 않고 처음 결과를 돌려줍니다**. 이 동작과 마지막 단계의 도구를 실행하지 않는 동작은 테스트로 고정했습니다.

```python
    def test_마지막_단계에서_요청한_도구는_실행하지_않는다(self):
        r = self.run_script([GET, REFUND], Limits(max_steps=2))
        self.assertEqual((r.reason, self.state["refunds"], r.actions), ("steps", 0, []))

    def test_같은_환불을_두_번_요청해도_한_번만_실행한다(self):
        r = self.run_script([REFUND, REFUND, "환불했습니다."])
        self.assertEqual((r.status, self.state["refunds"], len(r.actions)), ("done", 1, 1))
```

실패한 변경도 다시 실행하지 않습니다. 타임아웃이 났을 때 상대 서버에서는 처리가 끝났을 수도 있어, 루프가 마음대로 재시도하면 위험하기 때문입니다.

이 보호는 한 번의 실행 안에서만 통합니다. 사용자가 같은 요청을 다시 보내면 새 실행이 시작되므로, 결제나 환불 API에는 [멱등키](/2026/12/04/idempotency-key-duplicate-payment/)를 함께 써야 합니다. 금액만 1원 바꿔 다시 부르는 경우도 막지 못합니다. 되돌릴 수 없는 작업은 사람의 승인을 거치는 편이 맞습니다.

## 6. 멈췄을 때 돌려줄 것

예산을 다 쓰고 "오류가 발생했습니다"만 보여 주면 그동안 쓴 비용이 모두 버려집니다. 루프는 어떤 이유로 멈추든 `facts`(조회로 알아낸 것)와 `actions`(이미 요청한 변경)를 돌려줍니다. 이를 안내문으로 바꾸는 함수입니다. `MESSAGES`는 멈춘 이유별 첫 문장을 담은 사전입니다.

```python
MESSAGES = {
    "steps": "확인할 단계가 많아 끝까지 처리하지 못했습니다.",
    "tool_calls": "확인할 단계가 많아 끝까지 처리하지 못했습니다.",
    "tokens": "확인할 내용이 많아 끝까지 처리하지 못했습니다.",
    "time": "시간이 오래 걸려 중간에 멈췄습니다.",
    "same_call": "같은 확인을 되풀이하고 있어 중간에 멈췄습니다.",
    "no_progress": "더 찾아도 새로운 정보가 나오지 않아 멈췄습니다.",
}


def to_user_text(result):
    if result.status == "done":
        return result.answer
    lines = [MESSAGES[result.reason]]
    if result.facts:
        lines.append("지금까지 확인한 내용:")
        lines += [f"- {f['tool']}({canon(f['args'])}): {canon(f['output'])}" for f in result.facts]
    if result.actions:
        lines.append("이미 요청한 작업(다시 요청하지 마세요):")
        lines += [f"- {a['tool']}({canon(a['args'])}): {canon(a['output'])}" for a in result.actions]
    return "\n".join(lines)
```

"배송비를 환불하고 관세 규정도 알려 주세요"라는 가상 문의에서, 주문 조회와 환불은 됐지만 규정 검색이 계속 비어 있는 상황을 돌린 결과입니다.

```text
더 찾아도 새로운 정보가 나오지 않아 멈췄습니다.
지금까지 확인한 내용:
- get_order({"order_id": "A-1001"}): {"item": "무선 키보드", "status": "배송 중"}
- search_policy({"query": "해외 배송 관세"}): {"hits": []}
- search_policy({"query": "관세 부담"}): {"hits": []}
- search_policy({"query": "수입 세금 누가"}): {"hits": []}
- search_policy({"query": "통관 비용"}): {"hits": []}
이미 요청한 작업(다시 요청하지 마세요):
- refund({"amount": 3000, "order_id": "A-1001"}): {"ok": true, "refund_no": 1}
```

가장 중요한 줄은 마지막입니다. 이 줄이 없으면 사용자는 실패한 줄 알고 환불을 다시 요청합니다. OpenAI Agents SDK 문서도 차례 상한에 걸려 답을 못 했더라도 도구는 이미 끝났을 수 있으니, 재시도하기 전에 어떤 작업이 일어났는지 확인하라고 안내합니다. 이 SDK에서는 예외의 `run_data.new_items`에서 도구 결과를 꺼낼 수 있습니다.

실제 화면에는 JSON 대신 도구별로 준비한 문장을 보여 주세요. 도구 이름과 내부 필드가 그대로 드러나면 읽기도 어렵고 감춰야 할 정보가 섞일 수 있습니다.

### 마지막 정리를 모델에게 맡긴다면

도구 없이 "지금까지의 내용으로 답하라"고 한 번 더 부르는 방법도 있습니다. 문장은 자연스러워지지만 비용이 한 번 더 들고, 그 호출도 실패할 수 있습니다. 이 방법을 쓴다면 정리용 토큰과 시간을 처음부터 예산에서 떼어 두고, 실패하면 위의 코드 안내문으로 돌아가세요. `actions` 목록은 모델이 빠뜨릴 수 있으니 어느 쪽이든 코드가 붙이는 편이 안전합니다.

## 7. 상한은 얼마로 잡을까

정답인 숫자는 없습니다. 다음 순서로 정하면 근거를 남길 수 있습니다.

1. **정상 실행을 먼저 잽니다.** 대표 요청을 돌려 끝난 실행의 단계 수, 토큰, 시간을 기록합니다.
2. **정상 실행의 가장 큰 쪽보다 조금 위에 둡니다.** 평균에 맞추면 어려운 요청이 모두 끊깁니다.
3. **기능마다 따로 둡니다.** 주문 조회 챗봇과 문서 조사 에이전트가 같은 상한을 쓸 이유가 없습니다.
4. **`reason`을 기록하고 비율을 봅니다.** 이유마다 고칠 곳이 다릅니다.

| 늘어난 이유 | 먼저 볼 곳 |
|---|---|
| `same_call` | 도구 결과가 모델에게 알아보기 쉬운지, 오류 문구에 고칠 방법이 있는지 |
| `no_progress` | 검색 대상에 정말 답이 있는지, "없음"을 답해도 된다고 알려 줬는지 |
| `steps`, `tool_calls` | 요청이 너무 넓은지, 여러 도구를 하나로 묶을 수 있는지 |
| `tokens` | 도구 결과가 너무 긴지, 필요한 필드만 돌려주는지 |
| `time` | 느린 도구, 도구별 타임아웃 |

상한을 올리는 것은 이 표를 다 확인한 다음입니다. LangGraph의 오류 문서도 단계가 많을 것으로 예상하지 않았는데 상한에 걸렸다면 순환이 있는지부터 살펴보라고 안내합니다.

진행률 확인처럼 기다리는 일은 모델에게 맡기지 않는 것이 좋습니다. 도구 안의 코드가 끝날 때까지 기다리거나, [작업 접수와 상태 조회를 분리한 API](/2026/12/21/llm-long-job-async-api/)로 빼면 LLM 호출 횟수가 줄고 반복 감지와 부딪힐 일도 없습니다.

## 8. 한계와 주의할 점

- **가짜 LLM의 결과입니다.** 테스트 12개가 모두 통과했고 방어 코드를 하나씩 빼면 테스트가 실패하는 것도 10가지로 확인했지만, 증명한 것은 루프의 동작입니다. 실제 모델이 얼마나 자주 반복하는지, 안내 문구를 따르는지는 쓰는 모델로 따로 재야 합니다.
- **도구 실행은 중간에 끊지 못합니다.** 시간은 도구를 부르기 전후에만 확인합니다. 외부 API를 부르는 도구에는 저마다 타임아웃을 두세요.
- **뜻이 같은 결과는 못 알아봅니다.** 문장이 조금 다른 검색 결과나 순서만 바뀐 목록은 새 정보로 셉니다. 이런 반복은 예산이 막습니다.
- **LLM 호출 오류는 타임아웃만 다룹니다.** 호출 제한이나 서버 오류의 재시도는 [LLM 호출 실패 대응](/2026/12/12/llm-call-failure-handling/)에서 다룬 함수를 `llm` 자리에 넣되, 재시도에 쓴 시간과 토큰도 예산에 들어가게 하세요.
- **실행 한 번의 예산일 뿐입니다.** 한 사용자가 실행을 여러 번 하는 것은 [사용자별 사용량 한도](/2026/12/20/llm-usage-quota-ledger/)로 막아야 합니다.
- **중간 결과에도 개인정보가 있습니다.** `facts`와 `actions`에는 조회한 주문 정보가 들어갑니다. 로그에는 이유와 횟수 위주로 남기고, 원문을 남길 때는 사내 보관 기준과 접근 권한을 확인하세요.

## 마무리

- 단계 수만으로는 부족합니다. 누적 토큰, 시간, 도구 호출 수를 함께 제한하고, 쓰는 도구의 기본 상한을 확인하세요.
- 예산은 호출하기 **전**에 확인하고, 마지막 단계에서 요청한 도구는 실행하지 마세요.
- 반복은 호출이 아니라 **결과까지** 비교해 판단하세요. 그래야 헛검색은 잡고 정상적인 진행률 확인은 살립니다.
- 변경 작업은 같은 인자로 두 번 실행되지 않게 따로 막으세요.
- 멈출 때는 이유, 확인한 내용, 이미 요청한 작업을 돌려주세요. 특히 마지막 항목이 중복 요청을 줄여 줍니다.

이미 에이전트를 운영하고 있다면 루프를 끝내는 `reason`부터 기록해 보세요. 어디를 고쳐야 할지가 숫자로 보이기 시작합니다. 테스트를 붙이는 방법은 [가짜 LLM 서버로 테스트하기](/2026/12/19/fake-llm-server-unittest/)를, 도구 호출의 기본은 [LLM 도구 호출](/2026/12/04/llm-tool-calling-structured-output/) 글을 참고하세요.

## 참고 자료

- Anthropic, [Building effective AI agents](https://www.anthropic.com/engineering/building-effective-agents), 2024-12-19
- Anthropic, [How the agent loop works](https://code.claude.com/docs/en/agent-sdk/agent-loop)
- OpenAI, [Running agents - OpenAI Agents SDK](https://openai.github.io/openai-agents-python/running_agents/)
- Vercel, [Loop Control - AI SDK](https://ai-sdk.dev/docs/agents/loop-control)
- AWS, [GENCOST05-BP01 Create stopping conditions to control long-running workflows](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/gencost05-bp01.html)
- LangChain, [GRAPH_RECURSION_LIMIT](https://docs.langchain.com/oss/python/langgraph/errors/GRAPH_RECURSION_LIMIT)
- Ollama, [Tool calling](https://docs.ollama.com/capabilities/tool-calling)
