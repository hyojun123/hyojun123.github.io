---
layout: post
title: 'LLM 스트리밍 답변 내보내기 전에 검사하기: 조각 경계에 걸친 전화번호·금지 표현 거르기'
author : 효준
date: 2026-12-31 17:00
tags: [ai]
image: /files/covers/solid-state-logic.jpg
---

## 조각마다 검사했는데 전화번호가 그대로 나갔다

챗봇 답변에서 전화번호를 가리는 정규식을 만들었습니다. 답을 한 번에 받을 때는 잘 동작했습니다. 그런데 스트리밍으로 바꾸고 조각마다 같은 정규식을 돌리자 `010-1234-5678`이 화면에 그대로 찍혔습니다.

모델이 번호를 `01`, `0-12`, `34-56`, `78`처럼 나눠 보냈기 때문입니다. 조각 하나하나는 전화번호가 아니므로 모두 통과하고, 화면에서 이어 붙으면 온전한 번호가 됩니다. 그렇다고 답이 끝날 때까지 모아서 검사하면 스트리밍을 쓰는 이유가 없어집니다.

이 글에서는 **위험할 수 있는 끝부분만 잠깐 붙잡는 버퍼**를 만듭니다. 전화번호는 가리고, 금지 표현이 나오면 답변을 멈춥니다. 답이 중간에 끊겼을 때의 처리와, 어디서 잘려도 결과가 같은지 확인하는 테스트까지 다룹니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, Python 3.15.2, Node.js 26.15.0에서 직접 돌려 본 것입니다. 추가 패키지는 쓰지 않았습니다. 주제가 모델의 답이 아니라 답을 거르는 코드라서 Ollama나 실제 LLM은 실행하지 않고, 정해 둔 조각을 차례로 내보내는 가짜 스트림을 썼습니다. 예제의 번호와 문장은 모두 가상이며, 결과는 환경에 따라 달라질 수 있습니다.

## 1. 문제를 먼저 재현하기

가장 흔한 실수는 받은 조각에 바로 `re.sub`를 거는 것입니다.

```python
chunks = ["담당자 번호는 01", "0-12", "34-56", "78입니다."]
print("".join(RULE.sub("[가림]", c) for c in chunks))
```

```
담당자 번호는 010-1234-5678입니다.
```

얼마나 자주 놓치는지도 세어 봤습니다. `담당자는 010-1234-5678입니다.`를 두 조각으로 나누는 방법은 21가지입니다. 이 가운데 **12가지**에서 조각별 검사가 번호를 놓쳤습니다. 번호 13글자 사이의 틈 12곳 중 어디가 잘려도 놓친 것입니다. 실제 스트림은 두 조각보다 훨씬 잘게 나뉘므로, 우연히 피하기를 기대할 수 없습니다.

최근 조각 몇 개를 함께 검사하는 것만으로도 부족합니다. 네 번째 조각에서 번호를 찾아내더라도 앞의 `010-1234-56`은 이미 화면에 나갔습니다. 핵심은 **넓게 보는 것**이 아니라 **판단이 끝날 때까지 내보내지 않는 것**입니다.

### 공식 문서가 말하는 두 가지 방식

이 선택은 상용 도구의 설정에도 그대로 나타납니다.

| 도구 | 검사하고 보내기 | 보내면서 검사하기 |
|---|---|---|
| Amazon Bedrock Guardrails | 동기 모드(기본값). 조각을 모아 검사한 뒤 전달하며 지연이 생김 | 비동기 모드. 조각을 바로 전달하고 뒤에서 검사. 민감 정보 가리기는 지원하지 않음 |
| NVIDIA NeMo Guardrails | `stream_first: False`. 사용자는 차단된 내용을 보지 않음 | `stream_first: True`(기본값). 차단되기 전의 토큰은 이미 전달됨 |

두 도구의 기본값이 서로 다르다는 점에 주의하세요. 도구를 켰다는 사실만으로는 "사용자에게 나가기 전에 검사한다"고 말할 수 없습니다. OpenAI 문서도 스트리밍 중에는 완성되지 않은 답을 평가해야 해서 내용 검사가 더 어려워질 수 있다고 안내합니다.

## 2. 얼마나 붙잡아야 할까

방법은 세 가지로 나눌 수 있습니다.

- **문장 단위**: 마침표가 나올 때까지 모았다가 내보냅니다. 구현이 쉽지만 글이 뚝뚝 끊겨 나옵니다.
- **고정 길이**: 가장 긴 패턴의 길이만큼 항상 뒤를 남깁니다. 전화번호라면 마지막 13글자입니다.
- **필요할 때만**: 끝부분이 패턴의 시작일 수 있을 때만 붙잡습니다.

이 글은 세 번째를 씁니다. `안내해 드립니다`로 끝난 글은 전화번호의 앞부분일 수 없으니 바로 보냅니다. `번호는 01`로 끝났다면 `01`만 붙잡습니다.

<img src="{{ site.baseurl }}/files/llm-stream-output-filter/hold-buffer-flow.svg" alt="스트리밍 버퍼 동작 그림. 모델이 '담당자 번호는 01', '0-12', '34-56', '78입니다.' 네 조각을 보내면 서버는 01, 010-12, 010-1234-56을 차례로 붙잡아 두고, 첫 조각에서는 '담당자 번호는'만, 네 번째 조각에서는 '[전화번호]입니다.'를 화면으로 내보낸다. 두 번째와 세 번째 조각에서는 아무것도 보내지 않는다." style="max-width:100%;height:auto;">

여기서 놓치기 쉬운 점이 하나 더 있습니다. `010-1234-5678`까지 받았어도 아직 확정이 아닙니다. 다음 글자가 `9`라면 전화번호가 아니라 더 긴 숫자열이기 때문입니다. 그래서 **번호 바로 뒤의 한 글자**까지 보거나, 답이 끝났다는 신호를 받아야 결정할 수 있습니다.

## 3. 필터 만들기

### 3-1. 규칙과 붙잡을 위치

`stream_filter.py`의 앞부분입니다.

```python
import re

PHONE = r"(?<![0-9])01[016789]-?[0-9]{3,4}-?[0-9]{4}(?![0-9])"
PHONE_MAX = 13                      # 010-1234-5678
BANNED = ["원금 보장", "원금보장", "무조건 환불"]

words = "|".join(re.escape(w) for w in sorted(BANNED, key=len, reverse=True))
RULE = re.compile(f"(?P<PHONE>{PHONE})|(?P<BANNED>{words})")


def hold_start(buf):
    """이 위치부터는 아직 판단할 수 없으므로 내보내지 않습니다."""
    # 끝에 이어진 숫자·하이픈은 전화번호의 앞부분일 수 있습니다.
    start = max(len(buf.rstrip("0123456789-")), len(buf) - PHONE_MAX)
    # 끝부분이 금지 표현의 앞부분과 같으면 거기부터 붙잡습니다.
    for word in BANNED:
        for n in range(min(len(word) - 1, len(buf)), 0, -1):
            if buf.endswith(word[:n]):
                start = min(start, len(buf) - n)
                break
    return start
```

전화번호는 "앞부분인지"를 엄밀하게 따지지 않고, 숫자와 하이픈이 이어지면 일단 붙잡습니다. 조금 더 붙잡는 실수는 약간의 지연으로 끝나지만, 덜 붙잡는 실수는 번호 노출로 이어집니다. 판단이 애매하면 **붙잡는 쪽**으로 기울이세요.

`PHONE_MAX`는 상한입니다. 숫자가 100자 이어져도 13글자만 붙잡습니다. 전화번호보다 앞에 있는 글자는 이미 판단이 끝났기 때문입니다. 규칙을 바꿀 때는 이 숫자도 함께 바꿔야 합니다.

### 3-2. 상태를 가진 필터

```python
class StreamFilter:
    def __init__(self):
        self.buf = ""        # 앞 글자 1개(문맥) + 아직 내보내지 않은 원문
        self.pos = 0         # buf에서 아직 내보내지 않은 첫 위치
        self.blocked = False
        self.masked = 0

    def feed(self, text):
        if self.blocked:
            return ""
        self.buf += text
        return self._drain(hold_start(self.buf))

    def finish(self):
        """답이 정상으로 끝났을 때만 부릅니다."""
        return "" if self.blocked else self._drain(len(self.buf))

    def _drain(self, cut):
        out, pos = [], self.pos
        for m in RULE.finditer(self.buf, pos):
            if m.start() >= cut:
                break
            out.append(self.buf[pos:m.start()])
            if m.lastgroup == "BANNED":
                self.blocked = True
                self.buf, self.pos = "", 0
                return "".join(out)
            out.append("[전화번호]")
            self.masked += 1
            pos = m.end()
        if pos < cut:
            out.append(self.buf[pos:cut])
            pos = cut
        keep = max(pos - 1, 0)          # (?<![0-9]) 검사에 쓸 앞 글자 1개
        self.buf, self.pos = self.buf[keep:], pos - keep
        return "".join(out)
```

이미 내보낸 글자 하나를 버퍼에 남겨 두는 부분이 중요합니다. 정규식의 `(?<![0-9])`는 "바로 앞이 숫자가 아닐 것"이라는 조건입니다. 앞 글자를 버리면 `2026010-1234-5678`처럼 숫자에 붙은 번호를 만났을 때, 어디서 잘렸는지에 따라 판단이 달라집니다.

필터는 대화 하나, 답변 하나마다 **새로 만들어야** 합니다. 버퍼를 전역 변수로 두면 다른 사용자의 답이 섞일 수 있습니다.

### 3-3. 글자가 깨지는 문제는 그 앞에서 해결하기

HTTP 응답을 바이트로 직접 읽는다면 필터보다 먼저 볼 것이 있습니다. 한글 한 글자는 UTF-8에서 3바이트라서, 바이트 조각의 경계가 글자 가운데에 올 수 있습니다. `안내`를 4바이트와 2바이트로 나눠 각각 해석한 결과와, 파이썬의 증분 디코더를 쓴 결과입니다.

```python
import codecs
data = "안내".encode()
print([data[:4].decode("utf-8", "replace"), data[4:].decode("utf-8", "replace")])

d = codecs.getincrementaldecoder("utf-8")()
print([d.decode(data[:4]), d.decode(data[4:]), d.decode(b"", final=True)])
```

```
['안�', '��']
['안', '내', '']
```

글자가 깨지면 금지 표현도 찾지 못합니다. 문자열 조각을 돌려주는 라이브러리를 쓴다면 이 단계는 필요 없습니다.

## 4. 끝나는 방식마다 다르게 처리하기

버퍼를 두면 "남은 글을 어떻게 할까"라는 문제가 생깁니다. 반복문이 끝날 때 무조건 비우는 코드가 흔하지만, 끝나는 이유에 따라 답이 다릅니다.

| 끝난 이유 | 붙잡아 둔 글 | 화면 처리 |
|---|---|---|
| 정상 종료 | 마지막 검사 후 내보냄 | 완료 표시 |
| 길이 제한으로 잘림 | 버림 | 중간에 끊겼다고 표시 |
| 연결 끊김 | 버림 | 중간에 끊겼다고 표시 |
| 금지 표현 발견 | 버림 | 이미 보인 앞부분까지 안내문으로 교체 |

예를 들어 `010-1234-56`까지 받고 연결이 끊겼다고 해 보겠습니다. 이 글은 전화번호 정규식에 걸리지 않으므로, 버퍼를 비우면 번호 대부분이 노출됩니다. **정상 종료를 확인했을 때만** 비우면 이 문제를 막을 수 있습니다.

```python
from contextlib import closing

from stream_filter import StreamFilter


def guard(upstream):
    """(종류, 글) 조각을 받아 검사한 이벤트만 내보냅니다."""
    f = StreamFilter()
    with closing(upstream):                  # 중간에 나가도 모델 쪽 스트림을 닫습니다
        try:
            for kind, text in upstream:
                if kind == "end":
                    if text != "stop":       # 길이 제한 등으로 잘린 답
                        yield "cut", ""      # 붙잡아 둔 글은 버립니다
                        return
                    tail = f.finish()
                    if tail:
                        yield "delta", tail
                    yield "done", ""
                    return
                safe = f.feed(text)
                if f.blocked:
                    yield "blocked", "안내할 수 없는 내용이 있어 답변을 멈췄습니다."
                    return
                if safe:
                    yield "delta", safe
        except ConnectionError:
            pass
        yield "cut", ""                      # 끝 신호 없이 끊김
```

`upstream`은 `("text", 조각)`을 내보내다가 마지막에 `("end", 종료 이유)`를 내보내는 제너레이터입니다. 종료 이유의 이름은 제공사마다 다릅니다. 정상 종료와 길이 제한이 OpenAI Chat Completions에서는 `stop`과 `length`, Claude API에서는 `end_turn`과 `max_tokens`입니다. 사용하는 라이브러리의 연결 오류도 `ConnectionError` 자리에 맞춰 바꾸세요.

가짜 스트림으로 다섯 가지 경우를 돌린 결과입니다.

```
[전화번호]
  ('delta', '담당자 번호는 ')
  ('delta', '[전화번호]입니다.')
  ('done', '')

[금지 표현]
  ('delta', '이 상품은 ')
  ('blocked', '안내할 수 없는 내용이 있어 답변을 멈췄습니다.')

[비슷한 말]
  ('delta', '원금 보호 제도를 ')
  ('delta', '안내합니다.')
  ('done', '')

[길이 제한]
  ('delta', '번호는 ')
  ('cut', '')

[연결 끊김]
  ('delta', '번호는 ')
  ('cut', '')
```

`[비슷한 말]`은 `원금 `, `보호 제도를 `, `안내합니다.`로 나눠 보낸 경우입니다. `원금 `까지는 금지 표현의 앞부분과 같아 붙잡았다가, `보호`가 오자 곧바로 풀어 줍니다.

`closing`은 금지 표현을 찾아 멈추거나 사용자가 창을 닫았을 때 모델 쪽 스트림도 닫는 역할입니다. 다섯 경우와 소비자가 중간에 나간 경우 모두 스트림이 닫히는 것을 확인했습니다. 연결을 닫았을 때 모델 서버의 생성까지 멈추는지는 [Ollama 스트리밍 답변 받기](/2026/11/28/ollama-streaming-cancel-ttft/)에서 다뤘습니다.

### 화면에서는 앞부분까지 바꾸기

금지 표현 자체는 나가지 않았지만 `이 상품은 `은 이미 화면에 있습니다. 여기에 안내문을 덧붙이면 이상한 문장이 되므로, 받은 글을 통째로 바꿉니다.

```javascript
export function apply(state, event) {
  if (event.kind === "delta") return { ...state, text: state.text + event.text };
  if (event.kind === "blocked") return { text: event.text, status: "blocked" };  // 앞부분까지 교체
  if (event.kind === "cut") return { ...state, status: "cut" };                  // "답이 중간에 끊겼습니다" 표시
  if (event.kind === "done") return { ...state, status: "done" };
  return state;
}
```

같은 원칙은 모델 쪽에서 답을 멈췄을 때도 필요합니다. Claude 문서는 스트리밍 도중 거절로 끝날 수 있으며, 이때 이미 보여 준 글을 버리고 거절된 차례를 대화 기록에서 빼라고 안내합니다. 직접 만든 필터가 막은 답도 다음 질문의 대화 기록에 그대로 넣지 마세요. 모델이 그 답을 이어서 쓸 수 있습니다.

## 5. 어디서 잘려도 같은지 테스트하기

이런 코드는 예시 몇 개로 확인하기 어렵습니다. 조각 경계가 하나만 달라져도 다른 길을 타기 때문입니다. 대신 좋은 기준이 있습니다. **어떻게 잘라 넣어도 전체를 한 번에 검사한 결과와 같아야 한다**는 것입니다.

```python
import itertools
import re
import unittest

from stream_filter import BANNED, PHONE, StreamFilter


def whole(text):
    """전체를 한 번에 검사한 정답: 스트림 필터와 따로 만든 기준"""
    hits = [text.find(w) for w in BANNED if w in text]
    blocked = bool(hits)
    if blocked:
        text = text[:min(hits)]
    return re.sub(PHONE, "[전화번호]", text), blocked


def stream(chunks):
    f = StreamFilter()
    out = "".join([f.feed(c) for c in chunks]) + f.finish()
    return out, f.blocked


class FilterTest(unittest.TestCase):
    def test_every_three_way_split(self):
        for text in TEXTS:
            for a, b in itertools.combinations_with_replacement(range(len(text) + 1), 2):
                with self.subTest(text=text, a=a, b=b):
                    self.assertEqual(stream([text[:a], text[a:b], text[b:]]), whole(text))

    def test_unsafe_text_is_never_sent_early(self):
        f = StreamFilter()
        self.assertEqual(f.feed("번호는 010-1234-567"), "번호는 ")
        self.assertEqual(f.feed("8"), "")
        self.assertEqual(f.feed("입"), "[전화번호]입")
```

`TEXTS`에는 까다로운 문장 10개를 넣었습니다. 번호 두 개, 앞이나 뒤에 숫자가 더 붙은 번호, 번호 뒤에 금지 표현이 오는 문장, `원금 원금 보장`처럼 앞부분이 반복되는 문장, 긴 하이픈 줄 등입니다. 이 문장들을 세 조각으로 나누는 3,556가지, 한 글자씩 넣기, 무작위 문장 20,000개가 모두 통과했습니다.

마지막 테스트도 꼭 필요합니다. 최종 결과만 비교하면, 답을 끝까지 모았다가 내보내는 코드도 통과합니다. 중간에 무엇이 나갔는지를 따로 확인해야 합니다.

테스트가 결함을 잡는지도 일부러 코드를 망가뜨려 확인했습니다. `PHONE_MAX`를 11로 줄이기, 아무것도 붙잡지 않기, 앞 글자 1개를 남기지 않기를 하나씩 적용하자 모두 실패했습니다. 특히 첫 번째는 규칙을 고치면서 상한을 잊는 실수와 같아서, 새 규칙을 넣을 때마다 `TEXTS`에 그 규칙의 예문도 추가하는 편이 좋습니다.

## 6. 답이 얼마나 늦어질까

전화번호가 하나 들어 있는 278자짜리 가상 답변을 1~4글자 조각 109개로 나눴습니다. 조각이 20ms마다 온다고 가정하고, 시계를 실제로 기다리지 않고 계산한 값입니다.

| 방식 | 첫 글자가 나온 시각 | 글자당 평균 추가 지연 | 가장 긴 지연 |
|---|---|---|---|
| 검사 안 함 | 20ms | 0ms | 0ms |
| 필요할 때만 붙잡기 | 20ms | 1.9ms | 80ms |
| 항상 13글자 남기기 | 120ms | 95.8ms | 180ms |
| 문장 단위 | 160ms | 148.2ms | 480ms |
| 끝까지 모으기 | 2,180ms | 1,097.6ms | 2,160ms |

필요할 때만 붙잡으면 번호가 나오는 구간에서만 잠깐 멈추고, 나머지는 거의 그대로 흐릅니다. 필터 자체의 계산 시간은 실제로 재 보니 조각당 중앙값 약 1µs였습니다. 규칙이 네 개뿐인 결과이므로, 금지 표현이 수천 개라면 다시 재야 합니다.

### 문맥을 봐야 하는 검사는 단위를 바꾸기

욕설의 뉘앙스나 잘못된 조언처럼 뜻을 봐야 하는 검사는 글자 몇 개만 붙잡아서는 판단할 수 없습니다. 이때는 문장이나 문단 단위로 모아 검사 모델에 보내는 방식이 맞습니다. NeMo Guardrails도 기본으로 200토큰씩 검사하고, 앞 조각의 50토큰을 문맥으로 이어 붙입니다.

실무에서는 두 층으로 나누면 다루기 쉽습니다. 형식이 정해진 값은 이 글의 필터로 항상 막고, 뜻을 보는 검사는 위험이 큰 기능에만 문단 단위로 더합니다. 의료·금융 안내처럼 잘못 나간 한 문장의 피해가 큰 화면이라면, 스트리밍을 포기하고 전체를 검사한 뒤 보여 주는 것도 좋은 선택입니다.

## 7. 한계와 주의할 점

이 필터는 정해 둔 모양만 찾습니다. 같은 규칙에 여러 표기를 넣어 봤습니다.

| 입력 | 결과 |
|---|---|
| `010-1234-5678`, `01012345678` | 찾음 |
| `010 1234 5678`, `010.1234.5678` | 놓침 |
| `+82-10-1234-5678`, 전각 숫자 `０１０-1234-5678` | 놓침 |
| `공일공 일이삼사 오육칠팔` | 놓침 |
| `원금을 보장`, 공백이 두 칸인 `원금  보장` | 놓침 |
| `주문번호 01012345678` | 잘못 찾음 |
| `원금 보장은 되지 않습니다` | 잘못 찾음 |

- **마지막 줄이 특히 위험합니다.** 꼭 필요한 주의 문구가 금지 표현으로 막혔습니다. 금지 목록을 켜기 전에 정상 답변을 모아 돌려 보고, 잘못 막는 문장이 없는지 확인하세요.
- **규칙을 넓히면 붙잡는 조건도 넓혀야 합니다.** 공백이 든 번호를 찾도록 정규식만 고치면, 공백에서 버퍼가 풀려 앞자리가 먼저 나갑니다. `PHONE`, `PHONE_MAX`, `hold_start`는 한 묶음입니다. 정규식을 넓힐 때 늘어나는 오탐은 [개인정보 가리기](/2026/12/09/llm-pii-masking-regex-restore/)에서 비교했습니다.
- **출력 필터는 마지막 방어선입니다.** 모델이 몰라도 되는 번호는 처음부터 입력에 넣지 않는 것이 먼저입니다. 다른 고객의 번호가 답에 나왔다면 필터보다 조회 권한을 고쳐야 합니다.
- **도구 호출에는 다른 기준이 필요합니다.** 화면에 보일 글이 아니라 실행할 인자라면, 조각마다 처리하지 말고 전체를 받아 검증한 뒤 실행하세요.
- **검사 전 원문을 로그에 남기지 마세요.** 화면에서 가린 번호가 로그에 쌓이면 노출 위치만 바뀝니다. 규칙 이름, 가린 횟수, 차단 여부, 프롬프트 버전 정도면 문제를 추적할 수 있습니다. 꼭 원문이 필요하면 접근 권한과 보관 기간을 사내 규정에 맞춰 따로 정하세요.

## 마무리

- 조각마다 따로 검사하면 경계에 걸친 값을 놓칩니다. 이미 내보낸 글은 되돌릴 수 없으므로 **판단이 끝날 때까지 붙잡아야** 합니다.
- 끝부분이 규칙의 시작일 수 있을 때만 붙잡으면 지연을 크게 줄일 수 있습니다.
- 버퍼는 **정상 종료일 때만** 비우고, 잘리거나 끊긴 답의 나머지는 버리세요.
- 차단했을 때는 화면의 앞부분까지 바꾸고, 막힌 답을 대화 기록에 넣지 마세요.
- "어떻게 잘라도 한 번에 검사한 결과와 같다"와 "위험한 글이 먼저 나가지 않는다"를 함께 테스트하세요.

이미 스트리밍 필터를 쓰고 있다면 전화번호 하나를 한 글자씩 넣어 보세요. 1분이면 경계 문제가 있는지 알 수 있습니다.

## 참고 자료

- OpenAI, [Streaming API responses](https://developers.openai.com/api/docs/guides/streaming-responses)
- OpenAI, [Chat Completions streaming events](https://developers.openai.com/api/reference/resources/chat/subresources/completions/streaming-events)
- Anthropic, [Streaming refusals](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals)
- Anthropic, [Stop reasons and fallback](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)
- AWS, [Configure streaming response behavior to filter content](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-streaming.html)
- NVIDIA, [Output Rail Streaming Configuration](https://docs.nvidia.com/nemo/guardrails/configure-guardrails/yaml-schema/streaming/output-rail-streaming)
- Python, [re — Regular expression operations](https://docs.python.org/3/library/re.html)
- Python, [codecs — Codec registry and base classes](https://docs.python.org/3/library/codecs.html)
