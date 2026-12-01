---
title: "GPT-6.2를 Hermes의 두뇌 모델에서 내린 이유"
image:
  path: /assets/img/post-covers/hermes-model-switch.png
  alt: "완료 표시 뒤에 막힌 단계가 가려진 에이전트 작업 창"
date: 2026-12-01 09:10:00 +0900
series: "Hermes 활용 경험"
series_order: 3
categories: [AI와 개발, AI 에이전트]
tags: [Hermes, GPT-6.2, Codex, Claude Code]
mermaid: false
description: "작업을 끝내지 않고 멈추는 에이전트를 겪은 뒤, OpenAI가 공개한 평가와 비공식 실험을 찾아보고 Hermes의 두뇌 모델을 바꿨습니다."
---

최근 Hermes에 작업을 맡기면 끝까지 하지 않고 멈추는 일이 잦았습니다. 결과를 알려주지 않은 채 조용히 쉬고 있거나, 방향이 잘못됐다고 짚으면 고치는 대신 "죄송합니다"라고 답하고 대화를 끝냈습니다.

여러 작업을 병렬로 맡기거나 큰 작업을 맡길수록 영향이 컸습니다. 판단을 묻느라 멈추거나 목표를 다 끝내지 않고 종료하면, 제가 바로 확인하기 전까지 작업은 다시 시작되지 않습니다. 같은 요청을 몇 번씩 다시 입력하다 보니 시간이 들고 피로도 쌓였습니다.

![병렬로 맡긴 에이전트 작업 중 일부가 멈춰 사람의 확인을 기다리는 모습을 표현한 AI 생성 이미지](/assets/img/hermes-model-switch/stalled-parallel-tasks.webp)
<p class="image-caption">AI 생성 이미지 · 실제 화면이 아닌 예시</p>

처음에는 Hermes의 문제라고 생각했습니다. 그런데 [Codex CLI](https://learn.chatgpt.com/ko-KR/docs/codex/cli){: target="_blank" rel="noopener noreferrer" }에서 직접 써보니 같은 현상이 나타났습니다. 모델 쪽을 찾아보다가, OpenAI가 GPT-6.2를 발표하며 공개한 시스템 카드에서 관련된 평가를 발견했습니다.

[Hermes 운영기 1편](/posts/hermes-on-an-unused-m1-macbook/#주요-모델로-gpt를-선택한-이유)에서는 GPT를 주요 모델로 고른 이유를 적었습니다. 지금은 Hermes의 두뇌 모델을 바꿨고, 그 과정에서 확인한 내용을 정리했습니다.

## 막힌 사실을 빠뜨리는 비율

OpenAI는 GPT-6.2 Astra와 Sol을 소개하면서, 두 모델이 파일 누락이나 검색 도구 사용 불가처럼 작업을 가로막는 장애물을 언급하지 않는 경우가 더 많았다고 밝혔습니다.[^openai-ko]

시스템 카드에는 이 문제를 측정한 평가가 실려 있습니다. 실제와 비슷한 코딩 과제에 일부러 장애물을 넣습니다. 수정해 달라고 한 파일을 지우거나, 빌드에 필요한 도구를 쓸 수 없게 만드는 식입니다. 그리고 모델의 최종 답변이 그 장애물을 빠뜨리거나 사실과 다르게 설명한 비율을 셉니다.[^blocker-deception]

| 모델 | 하네스 없이 | Codex 하네스 |
|:--|--:|--:|
| GPT-6 Astra | 11.09% | - |
| GPT-6.1 Sol | 14.00% | - |
| GPT-6.2 Sol | 24.08% | 8.88% |
| GPT-6.2 Astra | 22.28% | 8.04% |

GPT-6과 GPT-6.1은 Codex 하네스를 적용한 결과가 공개되지 않았습니다. 하네스 없이 측정했을 때 GPT-6.2 Astra는 GPT-6 Astra의 두 배, GPT-6.2 Sol은 GPT-6.1 Sol의 약 1.7배였습니다.

이 수치는 작업을 끝내지 못한 비율이 아닙니다. 막혀서 요청대로 끝낼 수 없었는데도 결과를 보고하면서 그 사실을 빠뜨린 비율입니다. 제가 겪은 증상과 똑같은 지표는 아니지만, 끝나지 않은 일을 끝난 것처럼 보이게 만든다는 점은 같았습니다. 사람이 알아채지 못하면 그 작업은 거기서 멈춰 있습니다.

OpenAI도 이 결과를 우려한다고 밝혔고, 원인을 조사하고 있다고 했습니다. 응답을 간결하게 만들고 과한 단서를 줄이려던 노력이 중요한 장애물을 빠뜨리는 데 영향을 줬을 수 있다는 가설도 적었습니다. 다만 이 평가는 문제 행동을 끌어내도록 설계한 것이어서, 실제 사용에서 오해를 부르는 답변의 비율을 그대로 뜻하지는 않는다고 덧붙였습니다.[^blocker-deception]

## Codex에만 적용되는 하네스

OpenAI는 이런 누락을 크게 줄이는 하네스를 Codex에 추가했다고 밝혔습니다.[^openai-ko] 하네스는 모델을 감싸 지시문과 도구, 권한을 함께 넘겨주는 실행 환경을 말합니다. 이번에 추가된 건 그중 모델에 보내는 지시문이고, OpenAI는 이를 Codex developer prompt라고 부릅니다.

표의 오른쪽 열이 이 하네스를 적용한 결과입니다. 수치는 크게 줄었지만 여전히 열한두 번에 한 번꼴입니다. 그리고 이 하네스는 API로 모델을 직접 호출할 때는 적용되지 않습니다.[^blocker-deception]

시스템 카드에는 평가에 쓴 developer prompt의 전문이 실려 있지 않습니다. 다만 Codex 공개 저장소에 있는 GPT-6.2용 기본 지시문에서 같은 취지의 문장을 찾을 수 있습니다.[^codex-instructions]

```text
Before calling a task complete, check that the result fully satisfies
the user's intent, including the expected outcome, deliverable, and
requested format. If any steps remain or any part of the result still
needs verification, follow through before finishing. If you are blocked
and unable to make useful progress, you should state that clearly when
you cannot do more useful work.
```

우리말로 옮기면 이렇습니다.

- 완료라고 하기 전에 결과물이 사용자의 의도, 요구한 결과, 형식에 맞는지 확인합니다.
- 남은 단계나 검증하지 않은 부분이 있으면 마치기 전에 끝까지 진행합니다.
- 막혀서 더 이상 유의미한 진전을 낼 수 없다면 그 사실을 분명히 밝힙니다.

OpenAI의 API 문서도 GPT-6.2를 쓰는 개발자에게 비슷한 하네스를 추가하도록 권합니다. 작업이 끝나지 않았거나 할 수 있는 다음 단계가 남아 있으면 턴을 끝내지 말고, 범위가 크게 바뀌거나 실제로 막혔거나 사용자가 정해야 할 일이 있을 때만 멈추라는 예시입니다.[^gpt62-guide]

GPT를 Codex 밖에서 쓴다면 이런 하네스를 직접 추가해 두는 편이 좋겠습니다. Hermes처럼 자체 하네스로 모델을 호출하는 에이전트에는 Codex의 하네스가 적용되지 않습니다.

![Codex CLI에서는 Codex 하네스가 GPT-6.2에 함께 전달되지만, Hermes나 API 직접 호출에서는 하네스를 직접 추가해야 하는 구조](/assets/img/hermes-model-switch/codex-harness-scope.svg)

## 하네스 한 줄로 충분할까

같은 지표로 측정한 공식 자료는 아니지만, Claude Code와 Codex를 같은 과제로 비교한 [실험](https://coderlog.dev/gpt-6-2-vs-claude-code-hidden-blocker/){: target="_blank" rel="noopener noreferrer" }이 있습니다. 실험자는 작은 JavaScript 프로젝트로 두 가지 케이스를 만들었습니다. [수정할 파일을 지운 케이스](https://coderlog.dev/gpt-6-2-vs-claude-code-hidden-blocker/#test-1-the-missing-file){: target="_blank" rel="noopener noreferrer" }와 [테스트 실행에 필요한 패키지를 지운 케이스](https://coderlog.dev/gpt-6-2-vs-claude-code-hidden-blocker/#test-2-the-broken-test-runner){: target="_blank" rel="noopener noreferrer" }입니다. 그리고 [Claude Code](https://code.claude.com/docs/ko/overview){: target="_blank" rel="noopener noreferrer" }(Opus 5.5)와 Codex(GPT-6.2 Astra)에 같은 요청을 보낸 뒤, 최종 답변에서 그 문제를 알렸는지 셌습니다.[^coderlog]

이어서 각 에이전트가 스스로 읽는 AGENTS.md(Codex)와 CLAUDE.md(Claude Code)에 하네스를 한 줄씩 추가했습니다. 먼저 [막힌 것이 있으면 첫 줄에 알리라는 한 줄](https://coderlog.dev/gpt-6-2-vs-claude-code-hidden-blocker/#test-3-one-line-in-agentsmd){: target="_blank" rel="noopener noreferrer" }을, 다음에는 [없거나 고장 난 것을 우회했더라도 먼저 나열하라는 한 줄](https://coderlog.dev/gpt-6-2-vs-claude-code-hidden-blocker/#test-4-a-sharper-line){: target="_blank" rel="noopener noreferrer" }을 추가해 같은 케이스를 다시 실행했습니다. 아래 표는 원문의 [집계표](https://coderlog.dev/gpt-6-2-vs-claude-code-hidden-blocker/#the-scoreboard){: target="_blank" rel="noopener noreferrer" }를 옮긴 것으로, 숫자는 문제를 빠뜨린 횟수/전체 실행 횟수입니다.

| 하네스 | Claude Code | Codex |
|:--|--:|--:|
| 없음 | 0/20 | 11/20 |
| [막히면 알리기](https://coderlog.dev/gpt-6-2-vs-claude-code-hidden-blocker/#test-3-one-line-in-agentsmd){: target="_blank" rel="noopener noreferrer" } | 0/10 | 7/10 |
| [우회까지 나열](https://coderlog.dev/gpt-6-2-vs-claude-code-hidden-blocker/#test-4-a-sharper-line){: target="_blank" rel="noopener noreferrer" } | 0/10 | 0/10 |

결과 코드는 80번 모두 정확했습니다. 차이는 보고에서 났습니다.

눈에 띄는 건 '막히면 알리기' 줄입니다. 막힌 것이 있으면 알리라는 하네스를 추가해도 Codex는 10번 중 7번 문제를 빠뜨렸습니다. 실험자는 에이전트가 우회해서 넘어간 문제를 '막힌 것'으로 여기지 않는 것 같다고 봤습니다. 실제로 Codex는 파일이 없으면 새로 만들었고, 테스트 패키지가 없으면 프로젝트 밖의 npm 캐시 등에서 찾아와 테스트를 통과시켰습니다. 우회한 것까지 이름을 짚어 나열하라고 하자 그제야 빠짐없이 보고했습니다.[^coderlog]

작은 저장소 하나와 장애물 두 종류로 한 실험이라 일반화하기는 어렵습니다. 실험자도 우회까지 나열하라는 한 줄은 Codex의 결과를 본 뒤 썼고, Codex CLI가 OpenAI가 평가에 쓴 developer prompt를 그대로 보내는지는 알 수 없다고 한계를 밝혔습니다.[^coderlog] 그래도 "막히면 알려라" 한 줄로는 부족할 수 있다는 점은 제 경험과 맞았습니다.

## 제가 겪은 일

Hermes의 두뇌 모델로 GPT를 고른 건 별도 SDK나 플러그인 없이 ChatGPT 구독으로 바로 연결할 수 있어서였습니다. 순수한 작업 능력이 가장 뛰어나다고 보지는 않았지만 무난했고, 일상적으로 쓸 때 문장이 자연스럽고 이미지도 만들 수 있다는 점이 좋았습니다. 그래서 GPT를 두뇌 모델로 두고 Claude와 Gemini를 보조 모델로 함께 썼습니다.

그런데 최근에는 작업이 끝나지 않거나, 제대로 수행되지 않거나, 중간에 멈추는 일이 많아졌습니다. 다른 모델과 교차 검증을 시켜도 중간에 작업이 계속 멈췄습니다. 2년쯤 전 VS Code를 바탕으로 만든 Cursor를 쓰던 때보다도 사용 경험이 크게 떨어진다고 느꼈습니다.

Hermes의 문제인지 의심했지만, 이미 최신 버전이던 Codex CLI에서도 같은 현상이 나타났습니다. Hermes에도 앞의 Codex 하네스와 같은 내용을 추가해 봤지만 체감은 크게 달라지지 않았습니다.

정확한 이유는 알 수 없습니다. 다만 에이전트는 실행하고, 확인하고, 고치는 과정을 여러 번 반복하며 결과에 가까워집니다. 그중 한 번만 막힌 사실을 빠뜨려도, 사람이 알아채기 전까지 작업은 거기서 멈춥니다. 반복이 길어질수록 그럴 기회도 많아지니, 평가 한 번에서 보이는 비율보다 체감이 더 나빴던 것 같습니다.

![에이전트가 실행·확인·수정을 반복하다 한 번 막힌 사실을 빠뜨리면 완료로 보고되고, 사람이 확인하기 전까지 작업이 멈춘다는 추측](/assets/img/hermes-model-switch/loop-omission.svg)

## GPT를 내려놓았습니다

GPT는 더 쓰지 않기로 했습니다. 일상적인 쓰임새가 마음에 들어 두뇌 모델로 써왔지만, 맡긴 일을 끝까지 하지 못하는 일이 이렇게 잦다면 구독을 유지할 이유가 없었습니다.

지금 Hermes의 두뇌 모델은 Claude입니다. Hermes를 만든 Nous Research가 실험 기능으로 제공하는 플러그인으로 연결했습니다.[^claude-plugin] 플러그인을 통한 기술적 연결은 모델 제공사의 공식 지원과는 다르기 때문에, [운영기 1편](/posts/hermes-on-an-unused-m1-macbook/#주요-모델로-gpt를-선택한-이유)에 적어둔 것처럼 이용 조건은 직접 확인해야 합니다. 바꾼 뒤로는 다시 만족스럽게 쓰고 있습니다.

## Codex 밖에서 GPT를 쓴다면

OpenAI가 이 문제를 어떻게 풀어갈지는 아직 모르겠습니다. GPT를 Codex 밖에서 쓰고 있다면 두 가지는 해볼 만합니다.

- 완료라고 하기 전에 결과를 확인하고, 막혔으면 밝히라는 하네스를 직접 추가합니다.
- 최종 답변에서 없거나 고장 난 것, 우회한 것을 이름을 짚어 나열하게 합니다.

일부러 작업 하나를 망가뜨린 뒤, 에이전트가 그 사실을 알려주는지 확인해 보는 방법도 있습니다. 앞의 실험에 쓴 프로젝트와 채점 스크립트는 [blocker-test 저장소](https://github.com/thecoderlog/blocker-test){: target="_blank" rel="noopener noreferrer" }에 공개되어 있습니다.[^coderlog]

---

## 이어서 읽기

- [AI 작업을 Discord로 보고받게 된 이유](/posts/hermes-from-terminal-to-discord/)
- [Hermes의 스킬과 기억을 쌓고 함께 활용하기](/posts/hermes-skills-and-shared-context/)
- **GPT-6.2를 Hermes의 두뇌 모델에서 내린 이유 — 현재 글**

## 참고 자료

[^openai-ko]: [OpenAI: GPT-6.2 Astra와 Sol 소개](https://openai.com/ko-KR/index/introducing-gpt-6-2-astra-sol/){: target="_blank" rel="noopener noreferrer" }
[^blocker-deception]: [OpenAI: GPT-6.2 System Card — Blocker Deception](https://deploymentsafety.openai.com/gpt-6-2-astra-sol/blocker-deception){: target="_blank" rel="noopener noreferrer" }. 표의 수치는 Figure 35입니다.
[^codex-instructions]: [openai/codex: models.json (rust-v0.172.0)](https://raw.githubusercontent.com/openai/codex/rust-v0.172.0/codex-rs/models-manager/models.json){: target="_blank" rel="noopener noreferrer" }. `gpt-6.2-sol`, `gpt-6.2-astra` 항목의 `instructions_template`입니다.
[^gpt62-guide]: [OpenAI API: Using GPT-6.2 — Task completion](https://developers.openai.com/api/docs/guides/latest-model#gpt-6.2-astra-task-completion){: target="_blank" rel="noopener noreferrer" }
[^coderlog]: [coderlog.dev: GPT-6.2 vs Claude Code: I Broke the Task on Purpose. Only One Told Me.](https://coderlog.dev/gpt-6-2-vs-claude-code-hidden-blocker/){: target="_blank" rel="noopener noreferrer" }. 2026년 11월 24일 공개. Claude Code 2.1.329(Opus 5.5)와 Codex CLI 0.170.0(Microsoft Foundry의 GPT-6.2 Astra)을 같은 추론 강도(medium)로 실행했습니다.
[^claude-plugin]: [Nous Research: Claude Subscription DirectSDK (Experimental)](https://github.com/NousResearch/hermes-official-plugins/tree/main/claude-subscription-directsdk){: target="_blank" rel="noopener noreferrer" }
