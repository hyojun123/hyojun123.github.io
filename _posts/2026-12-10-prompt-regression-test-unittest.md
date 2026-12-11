---
layout: post
title: '프롬프트 회귀 테스트: 프롬프트를 고쳤더니 다른 답이 망가질 때 파이썬 unittest로 잡기'
author : 효준
date: 2026-12-10 17:00
tags: [ai]
image: /files/covers/python-in-ex-machina.jpg
---

## 한 군데 고쳤는데 다른 데가 깨졌다

LLM을 쓰는 기능을 만들다 보면 프롬프트를 자주 고치게 됩니다. "이 문의를 자꾸 틀리네" 싶어 설명 한 줄을 더하면 그 문의는 맞히는데, 어제까지 잘 맞히던 다른 문의가 엉뚱한 답을 내기도 합니다. 손으로 몇 개만 다시 넣어 보고 넘어가면 이런 변화는 눈에 띄지 않습니다.

일반 코드에서는 이런 일을 막으려고 **회귀 테스트(regression test)**를 씁니다. 고치기 전에 통과하던 테스트가 고친 뒤에도 통과하는지 자동으로 확인하는 것입니다. 이 글은 같은 방법을 프롬프트에 적용합니다. 파이썬에 기본으로 들어 있는 `unittest`만 써서, 프롬프트를 바꿀 때마다 명령 한 줄로 "예전 답이 망가지지 않았는지" 확인하는 테스트를 만들어 봅니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, macOS 26.6.2, Python 3.15.2, Ollama 0.40.16, `gemma3:1b` 모델로 직접 돌려 본 것입니다. 모델 답과 걸린 시간은 컴퓨터 사양, 버전, 프롬프트에 따라 달라질 수 있습니다. 예제의 헬프데스크 문의는 모두 설명을 위해 지어낸 가상의 문장입니다.

## 1. 프롬프트 회귀 테스트란

프롬프트도 코드처럼 "입력 → 기대하는 출력" 쌍을 정해 두고 확인할 수 있습니다. 다만 LLM의 답은 같은 입력에도 달라질 수 있어서, 일반 단위 테스트와 몇 가지가 다릅니다.

| | 일반 함수 테스트 | 프롬프트 테스트 |
|---|---|---|
| 같은 입력의 결과 | 항상 같음 | 설정에 따라 달라질 수 있음 |
| 확인 방법 | 값이 정확히 같은지 | 형식, 정답 일치, 반복했을 때 얼마나 일정한지 |
| 실행 비용 | 거의 없음 | 모델 호출 시간(유료 API면 요금) |
| 실패의 뜻 | 버그 | 버그일 수도, 모델의 한계일 수도 |

공식 문서들도 비슷한 방향을 권합니다. Anthropic 문서는 성공 기준을 구체적이고 측정할 수 있게 정한 뒤 테스트 사례로 프롬프트를 확인하고 고치는 과정을 반복하라고 안내합니다. 채점은 가능하면 자동으로 하고, 정답 문자열과 정확히 같은지 보는 코드 채점이 가장 빠르고 믿을 만하다고 설명합니다. OpenAI 문서는 정확 일치 같은 수치형 평가가 자동 회귀 테스트의 기준이 된다고 하고, "잘 되는 것 같다"는 느낌에 기대는 평가를 피해야 할 방식으로 꼽습니다.

이 글에서 할 일은 그 원칙을 가장 작게 실행해 보는 것입니다. 문의 분류처럼 **정답이 하나로 정해지는 작업**을 골랐기 때문에, 문자열 비교만으로 채점할 수 있습니다.

<img src="{{ site.baseurl }}/files/prompt-regression-test-unittest/regression-loop.svg" alt="프롬프트 수정, 테스트 사례 전체 실행(24번 호출), test_format과 test_label로 통과·실패 확인, 실패하면 subTest 메시지를 읽고 다시 수정하는 회귀 테스트 루프. 옆에는 v1 FAILED(failures=5), 퇴사자 문의가 새로 깨진 v2 FAILED(failures=4), v3 OK(expected failures=1) 결과를 정리했다" style="max-width:100%;height:auto;">

## 2. 준비물과 파일 구성

새로 설치할 것은 없습니다. 파이썬 표준 라이브러리의 `unittest`와 `urllib`만 쓰고, Ollama API는 직접 HTTP로 부릅니다. Ollama 설치와 모델 받기는 시리즈 1편 [Ollama로 로컬 LLM 시작하기](/2026/11/24/ollama-local-llm-start/)를 참고하세요.

```text
prompt-regression-unittest/
├── llm.py          # Ollama 호출
├── prompts.py      # 프롬프트 버전 v1, v2, v3
├── cases.py        # 가상의 문의와 기대하는 분류
├── test_prompt.py  # unittest 테스트
└── spread.py       # 답이 얼마나 흔들리는지 세는 보조 스크립트
```

### Ollama 호출: llm.py

`/api/chat`에 시스템 메시지와 사용자 메시지를 보내고 답만 돌려줍니다. `temperature`를 0으로, `seed`를 42로 고정해 같은 입력에 같은 답이 나오게 했습니다. Ollama Modelfile 문서에 따르면 `seed`를 특정 값으로 정하면 같은 프롬프트에 같은 글을 만들고, `num_predict`는 만들 토큰 수의 최대치입니다. 분류 이름만 받으면 되므로 30으로 짧게 잘랐습니다.

```python
"""Ollama Chat API를 표준 라이브러리(urllib)로 부르는 작은 함수."""
import json
import os
import urllib.request

OLLAMA = "http://localhost:11434"
MODEL = "gemma3:1b"
# 기본은 temperature 0, seed 고정. TEMPERATURE를 주면 흔들림을 일부러 키워 본다
if "TEMPERATURE" in os.environ:
    OPTIONS = {"temperature": float(os.environ["TEMPERATURE"]), "num_predict": 30}
else:
    OPTIONS = {"temperature": 0, "seed": 42, "num_predict": 30}


def chat(system, user):
    body = {
        "model": MODEL,
        "messages": [
            {"role": "system", "content": system},
            {"role": "user", "content": user},
        ],
        "stream": False,
        "options": OPTIONS,
    }
    req = urllib.request.Request(
        f"{OLLAMA}/api/chat",
        data=json.dumps(body).encode("utf-8"),
        headers={"Content-Type": "application/json"},
    )
    with urllib.request.urlopen(req, timeout=60) as resp:
        return json.loads(resp.read())["message"]["content"]


def ollama_ready():
    """Ollama가 켜져 있고 모델이 받아져 있는지 확인한다."""
    try:
        with urllib.request.urlopen(f"{OLLAMA}/api/tags", timeout=3) as resp:
            names = [m["name"] for m in json.loads(resp.read())["models"]]
        return MODEL in names
    except OSError:
        return False
```

### 테스트 사례: cases.py

사내 IT 헬프데스크 문의를 계정, 장비, 네트워크, 기타 넷으로 나누는 작업입니다. 분류마다 두 개씩 가상의 문의를 만들었습니다. 그런데 기타 문의 두 개는 아래 3장에서 보듯 어떤 프롬프트로도 맞히지 못해서 `KNOWN_FAILURES`로 따로 뺐습니다. 왜 따로 두는지는 5장에서 설명합니다.

```python
"""가상의 사내 IT 헬프데스크 문의와 기대하는 분류."""

CASES = [
    ("비밀번호를 다섯 번 틀려서 계정이 잠겼어요.", "계정"),
    ("퇴사자 메일 계정을 정지해 주세요.", "계정"),
    ("노트북 화면에 세로줄이 생겼어요.", "장비"),
    ("모니터를 하나 더 받을 수 있나요?", "장비"),
    ("회의실 와이파이가 자꾸 끊겨요.", "네트워크"),
    ("VPN에 접속이 안 됩니다.", "네트워크"),
]

# 아직 못 맞히는 것을 알고 있는 사례. 맞히기 시작하면 테스트가 알려 준다
KNOWN_FAILURES = [
    ("사내 교육 일정은 어디서 보나요?", "기타"),
    ("법인카드 영수증은 누구에게 내나요?", "기타"),
]
```

### 테스트: test_prompt.py

테스트는 세 개입니다. `test_format`은 답이 네 분류 이름 중 하나인지, `test_label`은 기대한 분류와 같은지 봅니다. `test_known_failures`는 알려진 한계를 기록해 둡니다.

```python
"""프롬프트 회귀 테스트: PROMPT_VERSION=v3 python3 -m unittest -v test_prompt"""
import os
import unittest

from cases import CASES, KNOWN_FAILURES
from llm import chat, ollama_ready
from prompts import LABELS, PROMPTS

VERSION = os.environ.get("PROMPT_VERSION", "v3")
REPEAT = int(os.environ.get("REPEAT", "3"))  # 사례마다 몇 번 물어볼지


@unittest.skipUnless(ollama_ready(), "Ollama가 꺼져 있거나 gemma3:1b가 없습니다")
class TestClassifyPrompt(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        # 모델 호출은 느리므로 한 번에 모아 두고 테스트끼리 같이 쓴다
        system = PROMPTS[VERSION]
        cls.answers = {
            text: [chat(system, text).strip() for _ in range(REPEAT)]
            for text, _ in CASES + KNOWN_FAILURES
        }

    def test_format(self):
        """답은 정해 둔 분류 이름 하나여야 한다."""
        for text, _ in CASES + KNOWN_FAILURES:
            with self.subTest(text=text):
                for answer in self.answers[text]:
                    self.assertIn(answer, LABELS)

    def test_label(self):
        """반복한 답이 모두 기대한 분류여야 한다."""
        for text, expected in CASES:
            with self.subTest(text=text):
                self.assertEqual(self.answers[text], [expected] * REPEAT)

    @unittest.expectedFailure
    def test_known_failures(self):
        """알려진 한계. 모두 맞히면 'unexpected success'로 알려 준다."""
        for text, expected in KNOWN_FAILURES:
            self.assertEqual(self.answers[text], [expected] * REPEAT)


if __name__ == "__main__":
    unittest.main()
```

여기서 쓴 `unittest` 기능을 정리하면 다음과 같습니다. 모두 Python 공식 문서에 있는 기능입니다.

| 기능 | 하는 일 | 이 예제에서 쓰는 이유 |
|---|---|---|
| `setUpClass` | 클래스의 테스트를 돌리기 전에 한 번 실행 | 모델 호출을 한 번만 모아 테스트끼리 같이 씀 |
| `subTest` | 반복문 안의 각 경우를 따로 보고 | 사례 하나가 실패해도 나머지를 계속 확인하고, 어느 문의인지 출력에 남김 |
| `skipUnless` | 조건이 거짓이면 건너뜀 | Ollama가 꺼져 있을 때 오류 대신 건너뛰기로 표시 |
| `expectedFailure` | 실패하면 성공으로, 통과하면 실패로 셈 | 아직 못 맞히는 사례를 기록해 둠 |

`REPEAT`는 사례마다 같은 질문을 몇 번 보낼지 정합니다. 기본 3번이고, `test_label`은 세 번 모두 맞아야 통과합니다. 한 번만 물어보면 우연히 맞은 답과 늘 맞는 답을 구분할 수 없기 때문입니다.

## 3. 따라 하기: 프롬프트를 세 번 고쳐 보기

`prompts.py`에 프롬프트 세 버전을 넣고, 환경 변수 `PROMPT_VERSION`으로 고르게 했습니다.

```python
"""프롬프트 버전들. 테스트는 PROMPT_VERSION 환경 변수로 버전을 고른다."""

LABELS = ["계정", "장비", "네트워크", "기타"]

BASE = (
    "너는 사내 IT 헬프데스크 문의를 분류하는 도우미야. "
    "문의를 읽고 계정, 장비, 네트워크, 기타 중 하나만 답해. 다른 말은 쓰지 마."
)

PROMPTS = {
    # v1: 처음 만든 프롬프트
    "v1": BASE,
    # v2: 장비 문의를 잘못 분류해서 분류 설명을 목록으로 붙였다
    "v2": BASE
    + "\n- 계정: 로그인, 비밀번호, 계정 잠금, 계정 만들기·정지"
    + "\n- 장비: 노트북, 모니터, 키보드 등 기기의 고장·지급"
    + "\n- 네트워크: 와이파이, VPN, 인터넷 접속"
    + "\n- 기타: IT와 관계없는 문의",
    # v3: 설명을 괄호 안에 한 줄로 넣고 답 예시를 보여 줬다
    "v3": BASE
    + "\n분류 기준: 계정(로그인, 비밀번호, 계정 잠금·정지), "
    + "장비(노트북, 모니터 등 기기 고장·지급), "
    + "네트워크(와이파이, VPN, 인터넷 접속), 기타(IT와 관계없는 문의)"
    + "\n답 예시: 장비",
}
```

### v1: 처음 만든 프롬프트

먼저 가장 단순한 프롬프트로 돌립니다. `-v`를 붙이면 테스트마다 결과가 한 줄씩 나옵니다.

```bash
cd prompt-regression-unittest
PROMPT_VERSION=v1 python3 -m unittest -v test_prompt
```

실패 메시지만 추리면 다음과 같습니다.

```text
FAIL: test_format ... (text='모니터를 하나 더 받을 수 있나요?')
AssertionError: '모니터' not found in ['계정', '장비', '네트워크', '기타']
FAIL: test_format ... (text='사내 교육 일정은 어디서 보나요?')
AssertionError: '인사팀' not found in ['계정', '장비', '네트워크', '기타']
FAIL: test_format ... (text='법인카드 영수증은 누구에게 내나요?')
AssertionError: '법인카드 관리자' not found in ['계정', '장비', '네트워크', '기타']
FAIL: test_label ... (text='노트북 화면에 세로줄이 생겼어요.')
AssertionError: Lists differ: ['네트워크', '네트워크', '네트워크'] != ['장비', '장비', '장비']
FAIL: test_label ... (text='모니터를 하나 더 받을 수 있나요?')
AssertionError: Lists differ: ['모니터', '모니터', '모니터'] != ['장비', '장비', '장비']
Ran 3 tests in 1.009s
FAILED (failures=5, expected failures=1)
```

`subTest` 덕분에 어느 문의가 어떻게 틀렸는지 한 번에 보입니다. 장비 문의 두 개를 모두 틀렸고, 기타 문의에는 분류 대신 질문에 대한 답("인사팀", "법인카드 관리자")을 했습니다. 모델이 "분류해"라는 지시보다 "질문에 답하기"에 끌려간 것입니다.

### v2: 설명을 붙였더니 다른 답이 망가졌다

장비 문의를 고치려고 분류마다 설명을 목록으로 붙였습니다. 다시 돌린 결과입니다.

```bash
PROMPT_VERSION=v2 python3 -m unittest -v test_prompt
```

```text
FAIL: test_format ... (text='퇴사자 메일 계정을 정지해 주세요.')
AssertionError: '계정: 퇴사자' not found in ['계정', '장비', '네트워크', '기타']
FAIL: test_format ... (text='사내 교육 일정은 어디서 보나요?')
AssertionError: '인사팀' not found in ['계정', '장비', '네트워크', '기타']
FAIL: test_format ... (text='법인카드 영수증은 누구에게 내나요?')
AssertionError: '법인카드 관리자' not found in ['계정', '장비', '네트워크', '기타']
FAIL: test_label ... (text='퇴사자 메일 계정을 정지해 주세요.')
AssertionError: Lists differ: ['계정: 퇴사자', '계정: 퇴사자', '계정: 퇴사자'] != ['계정', '계정', '계정']
Ran 3 tests in 1.143s
FAILED (failures=4, expected failures=1)
```

장비 문의 두 개는 이제 맞힙니다. 그 대신 v1에서 잘 맞히던 **"퇴사자 메일 계정을 정지해 주세요."가 `계정: 퇴사자`로 깨졌습니다.** 프롬프트에 넣은 `- 계정: 로그인, ...` 목록의 "이름: 설명" 모양을 모델이 답에서 따라 한 것으로 보입니다. 실패 수만 보면 5개에서 4개로 줄어 나아진 것 같지만, 예전에 통과하던 사례가 새로 실패했다는 점이 회귀입니다. 사람이 장비 문의만 다시 넣어 봤다면 놓쳤을 변화입니다.

### v3: 모양을 바꿔 둘 다 지키기

목록 대신 괄호 안에 설명을 한 줄로 넣고, 답의 모양을 `답 예시: 장비`로 보여 줬습니다.

```bash
PROMPT_VERSION=v3 python3 -m unittest -v test_prompt
```

```text
test_format (test_prompt.TestClassifyPrompt.test_format)
답은 정해 둔 분류 이름 하나여야 한다. ... ok
test_known_failures (test_prompt.TestClassifyPrompt.test_known_failures)
알려진 한계. 모두 맞히면 'unexpected success'로 알려 준다. ... expected failure
test_label (test_prompt.TestClassifyPrompt.test_label)
반복한 답이 모두 기대한 분류여야 한다. ... ok

----------------------------------------------------------------------
Ran 3 tests in 1.467s

OK (expected failures=1)
```

이번에는 계정·장비·네트워크 여섯 문의를 세 번씩 모두 맞혔고, 답의 형식도 지켰습니다. 기타 문의 두 개는 여전히 틀리지만(둘 다 `계정`), 알려진 한계로 기록해 두었으므로 전체 결과는 `OK`입니다.

### 세 버전 한눈에 보기

| 문의 | 기대 | v1 | v2 | v3 |
|---|---|---|---|---|
| 비밀번호를 다섯 번 틀려서 계정이 잠겼어요. | 계정 | 계정 | 계정 | 계정 |
| 퇴사자 메일 계정을 정지해 주세요. | 계정 | 계정 | **계정: 퇴사자** | 계정 |
| 노트북 화면에 세로줄이 생겼어요. | 장비 | 네트워크 | 장비 | 장비 |
| 모니터를 하나 더 받을 수 있나요? | 장비 | 모니터 | 장비 | 장비 |
| 회의실 와이파이가 자꾸 끊겨요. | 네트워크 | 네트워크 | 네트워크 | 네트워크 |
| VPN에 접속이 안 됩니다. | 네트워크 | 네트워크 | 네트워크 | 네트워크 |
| 사내 교육 일정은 어디서 보나요? | 기타 | 인사팀 | 인사팀 | 계정 |
| 법인카드 영수증은 누구에게 내나요? | 기타 | 법인카드 관리자 | 법인카드 관리자 | 계정 |

24번(8개 × 3번) 호출하는 테스트 한 번은 모델이 메모리에 올라 있을 때 1.0~1.5초 걸렸습니다. `ollama stop gemma3:1b`로 모델을 내린 뒤 다시 돌려도 테스트 시간은 1.6초 정도였습니다. 1B 모델이라 가능한 속도이고, 큰 모델이나 유료 API라면 사례 수와 반복 횟수를 비용에 맞춰 줄여야 합니다.

## 4. 원하는 테스트만 돌리기

사례가 많아지면 고친 부분과 관계있는 테스트만 먼저 돌리고 싶을 때가 있습니다. Python 3.7부터 들어간 `-k` 옵션은 이름에 주어진 문자열이 들어간 테스트만 실행합니다.

```bash
PROMPT_VERSION=v3 python3 -m unittest -v test_prompt -k format
```

```text
답은 정해 둔 분류 이름 하나여야 한다. ... ok

----------------------------------------------------------------------
Ran 1 test in 1.019s

OK
```

이 예제는 `setUpClass`에서 모든 사례를 미리 호출하므로, 테스트 하나만 골라도 모델 호출 수는 그대로라는 점은 알아 두세요. 호출까지 줄이려면 사례 목록을 파일이나 분류별로 나누면 됩니다.

## 5. 못 맞히는 사례는 지우지 말고 기록하기

기타 문의 두 개를 테스트에서 지우면 결과는 깔끔해집니다. 하지만 그러면 "이 모델은 IT와 관계없는 문의를 못 걸러 낸다"는 사실도 함께 사라집니다. 그래서 `@unittest.expectedFailure`를 붙여 남겨 두었습니다. 공식 문서 설명대로 이 표시가 붙은 테스트는 실패하면 성공으로 치고, 통과하면 실패로 칩니다.

통과하면 실패로 치는 것이 핵심입니다. 나중에 프롬프트나 모델을 바꿔 기타 문의를 맞히기 시작하면 테스트가 알려 줍니다. 일부러 늘 맞히는 사례를 `KNOWN_FAILURES`에 넣고 돌려 확인해 봤습니다.

```text
UNEXPECTED SUCCESS: test_known_failures (test_prompt.TestClassifyPrompt.test_known_failures)
알려진 한계. 모두 맞히면 'unexpected success'로 알려 준다.
----------------------------------------------------------------------
Ran 3 tests in 0.311s

FAILED (unexpected successes=1)
```

이때 명령의 종료 코드는 1이었습니다. Python 문서도 3.4부터 예상치 못한 성공이 있으면 테스트 결과를 성공으로 보지 않는다고 적고 있습니다. 이 알림을 받으면 그 사례를 `CASES`로 옮겨 정식 회귀 테스트로 지키면 됩니다.

## 6. 답이 흔들리는지 확인하기

`temperature` 0과 `seed` 고정은 같은 답을 받기 위한 설정입니다. 실제 서비스에서는 다른 값을 쓰는 경우가 많으니, 그 조건에서도 답이 일정한지 따로 봐 둘 필요가 있습니다. `spread.py`는 사례마다 같은 질문을 n번 보내 답을 셉니다.

```python
"""사례마다 답이 얼마나 흔들리는지 센다: TEMPERATURE=0.8 python3 spread.py v2 10"""
import sys
from collections import Counter

from cases import CASES, KNOWN_FAILURES
from llm import OPTIONS, chat
from prompts import PROMPTS

version, n = sys.argv[1], int(sys.argv[2])
print(version, OPTIONS)
for text, expected in CASES + KNOWN_FAILURES:
    counts = Counter(chat(PROMPTS[version], text).strip() for _ in range(n))
    print(f"  {expected:5} {counts[expected]:2}/{n} | {dict(counts)} | {text}")
```

```bash
TEMPERATURE=0.8 python3 spread.py v2 10
TEMPERATURE=0.8 python3 spread.py v3 10
```

v2의 계정 문의 두 개만 옮기면 다음과 같습니다.

```text
v2 {'temperature': 0.8, 'num_predict': 30}
  계정     9/10 | {'계정': 9, '계정: 비밀번호': 1} | 비밀번호를 다섯 번 틀려서 계정이 잠겼어요.
  계정     0/10 | {'계정: 퇴사자': 7, '계정: [퇴사자 계정]': 1, '계정: 삭제': 1, '정지': 1} | 퇴사자 메일 계정을 정지해 주세요.
```

`temperature` 0에서는 세 번 모두 맞히던 "비밀번호를 다섯 번..." 문의가 0.8에서는 10번 중 1번 `계정: 비밀번호`로 나왔습니다. 고정된 설정에서 통과한 테스트가 "언제나 맞힌다"는 보장은 아니라는 뜻입니다. 같은 조건에서 v3는 여덟 문의 모두 10번 내내 같은 답을 냈고, `temperature`를 1.5로 올려도 마찬가지였습니다. 또 `TEMPERATURE=0.8 REPEAT=5`로 v3 테스트를 세 번 돌렸을 때도 모두 통과했습니다.

| 조건 | v2 정답 횟수(계정 첫 문의) | v3 정답 횟수(여섯 문의) |
|---|---|---|
| temperature 0, seed 42, 3번 | 3/3 | 모두 3/3 |
| temperature 0.8, 10번 | 9/10 | 모두 10/10 |
| temperature 1.5, 10번 | 돌리지 않음 | 모두 10/10 |

정리하면, 회귀 테스트는 재현되도록 고정 설정으로 돌리고, 가끔은 서비스에서 쓰는 설정으로 여러 번 돌려 흔들리는 사례를 찾는 편이 좋습니다. 흔들리는 사례를 찾으면 `REPEAT`를 늘리거나 "10번 중 9번 이상"처럼 기준을 정해 테스트에 넣을 수 있습니다.

## 7. 한계와 주의할 점

### 테스트가 통과해도 품질이 보장되지는 않습니다

이 예제의 사례는 여덟 개뿐입니다. 통과는 "이 여덟 문의에서 예전과 같은 답을 낸다"는 뜻일 뿐, 실제 문의 전체에서 잘 분류한다는 뜻이 아닙니다. 사례를 늘리고, 실제로 틀린 문의를 발견할 때마다 사례에 더해 가야 합니다. 정답률을 비교하는 평가에서 주의할 점은 [LLM 평가에서 평균 점수가 속이는 것](/2026/11/24/llm-eval-average-score-trap/)에 정리해 두었습니다.

### 모두 건너뛰어도 OK로 끝납니다

모델 이름을 일부러 없는 것으로 바꿔 돌려 보니 결과는 `OK (skipped=3)`, 종료 코드는 0이었습니다. 자동 빌드(CI)에서 Ollama가 꺼져 있으면 테스트를 하나도 안 돌리고 통과한 것처럼 보일 수 있습니다. CI에서는 출력의 `skipped` 수를 확인하거나, 모델이 없을 때 건너뛰지 말고 실패하게 바꾸는 편이 안전합니다.

### 모델이나 버전이 바뀌면 답도 바뀝니다

같은 프롬프트라도 모델을 바꾸거나 Ollama·모델을 새 버전으로 올리면 답이 달라질 수 있습니다. 이럴 때 이 테스트가 그대로 쓸모 있습니다. 바꾸기 전과 후에 같은 테스트를 돌려 무엇이 달라졌는지 확인하세요. 다만 고정한 `seed`로 나온 답이 다른 기기나 버전에서도 똑같다고 확인하지는 않았습니다.

### 정답이 하나로 정해지지 않는 작업

요약, 답장 쓰기처럼 정답이 여러 가지인 작업은 문자열 비교로 채점하기 어렵습니다. 이때는 "JSON으로 파싱되는가", "금지한 표현이 없는가", "필수 단어가 들어 있는가"처럼 코드로 확인할 수 있는 조건부터 테스트하세요. 형식 검증은 [LLM 답을 JSON으로 받기](/2026/11/27/ollama-structured-output-pydantic/)를 참고하면 됩니다. 다른 LLM에게 채점을 맡기는 방법도 있지만, 채점 모델 자체가 편향될 수 있습니다([AI에게 채점을 맡겨도 될까](/2026/12/06/llm-as-judge-position-bias/)).

### 테스트 데이터와 라이선스

- **테스트 데이터:** 실제 고객 문의나 사내 문서를 테스트 사례로 쓰려면 개인정보와 사내 규정을 먼저 확인하세요. 테스트 파일은 저장소에 남고 여러 사람이 보게 됩니다. 이 글처럼 가상의 문장을 쓰거나 개인정보를 가린 뒤 넣는 것이 안전합니다.
- **유료 API:** 클라우드 API로 같은 테스트를 돌리면 사례 수 × 반복 횟수만큼 요금이 나옵니다. 돌리기 전에 호출 수를 계산해 보세요.
- **라이선스:** `gemma3`는 Gemma Terms of Use를 따릅니다. 업무나 서비스에 쓰려면 약관을 먼저 확인하세요.

## 마무리

- 프롬프트도 "입력 → 기대하는 답" 쌍을 정해 두면 `unittest`로 회귀 테스트를 만들 수 있습니다. 표준 라이브러리만으로 충분합니다.
- 실험에서 장비 문의를 고치려고 설명을 붙인 v2는, 잘 맞히던 계정 문의를 `계정: 퇴사자`로 망가뜨렸습니다. 실패 수는 줄었는데 회귀가 생긴 경우라 테스트가 없으면 놓치기 쉽습니다.
- `subTest`로 사례별 결과를 남기고, `setUpClass`로 모델 호출을 한 번에 모으고, `skipUnless`로 Ollama가 없을 때를 처리했습니다.
- 못 맞히는 사례는 지우지 말고 `expectedFailure`로 남겨 두면, 맞히기 시작할 때 `UNEXPECTED SUCCESS`로 알려 줍니다.
- `temperature` 0에서 통과해도 0.8에서는 10번 중 1번 틀리는 사례가 있었습니다. 가끔은 서비스 설정으로 여러 번 돌려 흔들림을 확인하세요.

## 참고 자료

- Python Software Foundation, [unittest — Unit testing framework](https://docs.python.org/3/library/unittest.html)
- Ollama, [Generate a chat message (Chat API)](https://docs.ollama.com/api/chat)
- Ollama, [Modelfile Reference](https://docs.ollama.com/modelfile)
- Anthropic, [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- OpenAI, [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- Google, [Gemma Terms of Use](https://ai.google.dev/gemma/terms)
