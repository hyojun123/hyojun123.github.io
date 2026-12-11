# 블로그 글 설명 이미지 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 글쓰기 프롬프트에 이미지 생성 규칙을 넣고, 최근 AI 글 10편에 개념 SVG를 1장씩 넣는다.

**Architecture:** 코드 없음. `blog-prompt.md` 규칙 수정 + 글마다 `files/<슬러그>/` 에 SVG 추가 + 본문에 `<img>` 삽입.

**Tech Stack:** Jekyll(GitHub Pages), 손으로 쓴 SVG, `agy`(실사 필요 시)

**Spec:** `docs/superpowers/specs/2026-12-11-blog-post-images-design.md`

## Global Constraints
- 삽입 형식: `<img src="{{ site.baseurl }}/files/<슬러그>/<이름>.svg" alt="<설명>" style="max-width:100%;height:auto;">`
- SVG: `width="760"`, viewBox 동일 비율, 흰 배경 rect 포함, 글꼴 `-apple-system, 'Apple SD Gothic Neo', 'Malgun Gothic', 'Noto Sans KR', sans-serif`
- 그림 속 용어·숫자는 글 본문 표기와 일치

## Review Focus
- 그림 속 숫자/용어가 본문과 다름 → 본문과 대조
- 한글이 Windows/모바일에서 깨짐 → 폰트 fallback 목록 확인
- 좁은 화면에서 넘침 → max-width 스타일 확인
- Liquid `{{ site.baseurl }}` 가 코드블록 안이 아닌 본문에 들어갔는지
- SVG XML 문법 오류 → `xmllint --noout`

---

### Task 1: `blog-prompt.md` 이미지 규칙
**Files:** Modify `blog-prompt.md` (3-5 "이미지 제안" 항목)
- [ ] 위치 제안 문구를 "직접 만들어 넣기" 규칙(실사 → `agy` 절대경로·파일 존재 확인, 도식 → SVG, 저장 위치·삽입 형식, 필요 없으면 넣지 않음)으로 교체
- [ ] Commit `docs: 블로그 프롬프트에 이미지 생성 규칙 추가`

### Task 2: 글 10편에 SVG 추가
글마다: 관련 섹션 읽기 → SVG 작성 → `xmllint --noout` 통과 → PNG로 렌더링해 눈으로 확인 → 해당 섹션 설명 직후에 `<img>` 삽입.

| 글(슬러그) | 파일 | 넣을 섹션 |
|---|---|---|
| embedding-cosine-similarity-similar-inquiries | cosine-angle.svg | 1 |
| rag-chunk-size-overlap | chunk-overlap.svg | 개념 섹션 |
| rag-retrieval-recall-mrr | recall-mrr.svg | 개념 섹션 |
| llm-tool-calling-structured-output | tool-calling-flow.svg | 1 |
| prompt-injection-hidden-instructions-defense | injection-path.svg | 1 |
| llm-as-judge-position-bias | position-swap.svg | 1 또는 2 |
| ollama-local-llm-speed-ttft-keep-alive | latency-timeline.svg | 1 |
| llm-response-cache-exact-semantic | cache-flow.svg | 1 |
| llm-pii-masking-regex-restore | mask-restore-flow.svg | 1 |
| prompt-regression-test-unittest | regression-loop.svg | 1 |

- [ ] 10편 모두 렌더링 확인 후 Commit `feat: 최근 AI 글에 설명 그림 추가`

### Task 3: 푸시와 실제 페이지 확인
- [ ] push, Pages 빌드 후 1~2편 실제 URL에서 이미지 로드 확인
