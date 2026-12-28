---
title: "새 AI 모델 총정리 (2026년 12월) — Gemini · GPT · Claude, 무엇이 바뀌고 얼마인가"
date: "2026-12-22T21:13:00.000Z"
author: "Gihyun Park"
lastmod: "2026-12-28"
summary: "이 문서는 2026년 12월 기준으로 Gemini·GPT·Claude의 최신 모델과 성능, 요금제를 비교하고 용도에 맞는 선택 방법을 안내합니다."
description: "이 문서는 2026년 12월 기준으로 Gemini·GPT·Claude의 최신 모델과 성능, 요금제를 비교하고 용도에 맞는 선택 방법을 안내합니다."
tags: ["잎새 63호"]
image: "images/새-AI-모델-총정리-(2026년-12월)-—-Gemini-·-GPT-·-Claude,-무엇이-바뀌고-얼마인가.webp"
comments: false
notion_url: "https://app.notion.com/p/AI-2026-12-Gemini-GPT-Claude-43e091c284f681fca6b8f1ee029ec70b"
notion_id: "43e091c2-84f6-81fc-a6b8-f1ee029ec70b"
주최: ["Google", "Open AI", "Anthropic"]
categories: ["AI & Tech"]
Category: "3_Resource"
---

{{< youtube N1Np_Yo5esg >}}

> 📌 **2026년 12월 22일 기준**입니다. GPT-5.6 종료 소식만 12월 25일에 확인해 반영했습니다. 가격은 모두 미국 달러이고 세금은 별도입니다. AI 모델과 요금은 몇 주 만에도 바뀌므로, 결제하기 전에 맨 아래 공식 페이지를 한 번 더 확인하세요.

- [1. 먼저 결론](#1-먼저-결론)
- [2. 이름 읽는 법](#2-이름-읽는-법)
- [3. 기존 모델에서 새 모델로](#3-기존-모델에서-새-모델로)
- [4. 새 모델의 특징](#4-새-모델의-특징)
- [5. 성능 비교](#5-성능-비교)
- [6. 비용](#6-비용)
- [7. 무엇을 고를까](#7-무엇을-고를까)
- [8. 그 밖의 회사](#8-그-밖의-회사)
- [9. 헷갈리기 쉬운 이름](#9-헷갈리기-쉬운-이름)
- [10. 기간이 정해진 소식](#10-기간이-정해진-소식)
- [11. 확인하지 못한 것](#11-확인하지-못한-것)
- [12. 참고한 곳](#12-참고한-곳)

## 1. 먼저 결론

- **이름은 두 부분으로 읽습니다.** 숫자는 세대, 별명은 등급입니다. GPT-6.2 Sol은 "6.2세대의 Sol 등급"입니다.
- **최신 모델이 가장 강한 모델은 아닙니다.** Gemini Helium은 구글에서 가장 최근에 나왔지만, 빠르고 저렴한 등급입니다.
- **모든 시험에서 1등인 모델은 없습니다.** 시험마다 1위가 다르고, 선두권의 차이도 작습니다.
- **일상 용도라면 무료나 월 20달러 요금제로 시작해도 충분합니다.** 부족한 점이 분명해졌을 때 올리면 됩니다.

| 회사 (앱) | 무료로 쓰는 모델 | 월 20달러 요금제에서 쓰는 모델 | 가장 높은 등급 |
| --- | --- | --- | --- |
| 구글 (Gemini) | Auto (Helium 또는 가벼운 모델을 자동 선택) | Helium, Neon | Carbon |
| OpenAI (ChatGPT) | GPT-6 Luna | 채팅은 GPT-6.2, Work·Codex에서 GPT-6.3 Astra | GPT-6.3 Astra |
| Anthropic (Claude) | Sonnet 5.6, Haiku 5.5 | Opus 5.6, Sonnet 5.6, Haiku 5.5 | Fable 5.2 |

## 2. 이름 읽는 법

세 회사 모두 "강한 모델 하나"가 아니라 "크기가 다른 모델 여러 개"를 내놓습니다. 자동차의 소형·중형·대형과 비슷합니다.

| 등급 | 구글 | OpenAI | Anthropic |
| --- | --- | --- | --- |
| 가장 강함 | Carbon | GPT-6.3 Astra | Fable 5.2 |
| 강력함 | Neon | GPT-6.2 Sol | Opus 5.6 |
| 균형·일상 | Helium | GPT-6.1 Terra | Sonnet 5.6 |
| 가장 저렴 | Flash-Lite 계열 | GPT-6 Luna | Haiku 5.5 |

이 표는 각 회사 안에서의 순서입니다. 같은 줄에 있다고 성능이 같다는 뜻은 아닙니다.

- **등급마다 따로 업데이트됩니다.** 그래서 OpenAI의 최신 번호는 6.3, 6.2, 6.1, 6으로 제각각입니다. GPT-6 Luna는 번호가 낮아도 Luna 등급에서는 최신입니다.
- **구글은 원소 이름을 씁니다.** 원소 번호 순서와 성능 순서는 관계가 없습니다. Helium부터는 이름에서 숫자 4도 뺐습니다.

## 3. 기존 모델에서 새 모델로

### 구글 Gemini

| 날짜 (2026년) | 나온 모델 | 달라진 점 | 지금 상태 |
| --- | --- | --- | --- |
| 10월 13일 | Gemini 4 Argon | Gemini 4 세대의 첫 모델 | 앱 모델 표에서 빠짐. API 요청은 Carbon으로 연결 |
| 11월 10일 | Gemini 4 Carbon | 새 최상위 모델 | **현재 모델** |
| 11월 12일 | Gemini 4 Hydrogen | 모든 사용자용 일상 모델 | 앱에서 Helium으로 교체. API에는 남아 있음 |
| 11월 18일 | Gemini 4 Neon | 깊은 분석용 상위 모델 | **현재 모델** |
| 12월 18일 | Gemini Helium | Hydrogen을 잇는 일상 모델 | **현재 모델, 최신** |

옛 글이나 영상에 나오는 Hydrogen과 Argon이 앱에서 보이지 않는 것은 정상입니다.

### OpenAI ChatGPT

| 날짜 (2026년) | 나온 모델 | 달라진 점 | 지금 상태 |
| --- | --- | --- | --- |
| 7월 9일 | GPT-5.6 Sol·Terra·Luna | 별명을 처음 붙임 | Sol·Terra는 12월 23일 ChatGPT에서 종료. API는 유지 |
| 9월 3일 | GPT-6 Astra | Sol 위에 새 최상위 등급이 생김 | 6.3 Astra로 이어짐 |
| 9월 22일 | GPT-6 Sol·Luna | Sol은 1주 뒤 6.1로 이어짐 | **Luna는 현재 모델** |
| 10월 26일 | GPT-6.1 Terra | 빠른 일상 업무용 | **현재 모델** |
| 11월 17일 | GPT-6.2 Sol (6.2 Astra도 함께) | 유료 채팅에는 11월 23일부터 적용 | **Sol은 현재 모델** |
| 12월 11일 | GPT-6.3 Astra | 소리와 영상 이해 추가 | **현재 모델, 최신** |

GPT-6.3 Sol이나 GPT-6.3 Luna는 공식 목록에 없습니다.

### Anthropic Claude

| 날짜 (2026년) | 나온 모델 | 달라진 점 | 지금 상태 |
| --- | --- | --- | --- |
| 6월 9일 | Fable 5 | Opus 위에 새 최상위 등급이 생김 | 5.2로 이어짐 |
| 9월 22일·28일 | Opus 5.5, Sonnet 5.5 | Opus의 API 가격을 20% 내림 | 5.6으로 이어짐 |
| 10월 7일 | Haiku 5.5 | API 단가를 10분의 1로 내림 (프롬프트 10만 토큰 이하) | **현재 모델** |
| 11월 9일 | Fable 5.2 | API 가격을 20% 내림 | **현재 모델** |
| 12월 21일 | Opus 5.6, Sonnet 5.6 | 가격은 그대로, 성능 개선 | **현재 모델, 최신** |

Mythos 5.2는 Fable 5.2와 같은 모델이지만 안전장치 수준이 다릅니다. 검증된 기관만 쓸 수 있습니다.

## 4. 새 모델의 특징

### 구글

- **Helium**: 빠르고 저렴합니다. 일상 질문, 정리, 반복 업무에 맞습니다. 구글은 Hydrogen보다 긴 글을 훨씬 잘 다룬다고 발표했습니다(GraphWalks 시험 58.5% → 86.8%).
- **Neon**: 긴 보고서 분석이나 여러 자료를 대조하는 일에 맞습니다.
- **Carbon**: 구글이 "가장 강한 모델"로 소개합니다. 큰 코딩 작업과 오래 걸리는 문제용입니다.

### OpenAI

- **GPT-6.3 Astra**: 가장 어려운 프로젝트용입니다. ChatGPT에서는 Work와 Codex에서 소리와 영상도 이해합니다. 독립 측정에서 환각률은 6.2 Astra의 59%보다 높은 64%로 나왔습니다.
- **GPT-6.2 Sol**: 일상 업무와 코딩용입니다. 성능에 비해 작업 비용이 낮은 것이 장점입니다.
- **GPT-6.1 Terra**: 빠른 일상 업무용입니다.
- **GPT-6 Luna**: 단순하고 양이 많은 일에 맞고, 무료 채팅의 기본 모델입니다.

### Anthropic

- **Fable 5.2**: 며칠씩 걸리는 작업과 연구용입니다. 아래 비교표의 모델 가운데 가장 느리고 비쌉니다.
- **Opus 5.6**: 복잡한 코딩과 업무용입니다. 등급은 Fable보다 아래지만, 최근에 나와 여러 시험에서 점수가 더 높고 API 단가는 절반입니다.
- **Sonnet 5.6**: 일상 업무용이고, 무료 앱의 기본 모델입니다. 코딩 시험 하나(Terminal-Bench 4.1)에서는 이전 모델보다 0.9점 낮습니다.
- **Haiku 5.5**: 요약과 분류처럼 짧고 많은 일에 맞습니다.
- **제한**: 생물·보안 등 민감한 주제의 질문은 이전 모델로 자동 전환될 수 있습니다. 이미지를 만드는 전용 모델은 없습니다.

## 5. 성능 비교

> ℹ️ **이해관계 안내**: 이 문서의 조사와 정리는 Anthropic의 AI인 Claude가 도왔습니다. 아래 표에서 Claude가 1위인 항목이 있으므로, 회사 발표가 아닌 독립 측정 결과를 쓰고 원본 링크를 함께 적었습니다.

### 종합 점수와 비용

[Artificial Analysis](https://artificialanalysis.ai/leaderboards/models)가 업무·코딩·과학·일반 지식 시험 9개를 합친 점수입니다(v5.1). 모델마다 가장 높은 설정으로 잰 값입니다.

| 모델 | 종합 점수 | 과제당 비용 | 과제당 시간 |
| --- | --- | --- | --- |
| Claude Opus 5.6 | 65 | $11.56 | 25.9분 |
| Claude Fable 5.2 | 62 | $32.63 | 51.5분 |
| GPT-6.3 Astra | 61 | $8.06 | 16.8분 |
| Claude Sonnet 5.6 | 59 | $7.89 | 21.8분 |
| Gemini Neon | 59 | $7.52 | 20.2분 |
| Gemini Carbon | 55 | $8.80 | 24.0분 |
| Gemini Helium | 55 | $3.80 | 11.6분 |
| GPT-6.2 Sol | 54 | $1.14 | 11.5분 |
| GPT-6.1 Terra | 47 | $1.08 | 18.3분 |
| Claude Haiku 5.5 | 34 | $2.28 | 18.4분 |
| GPT-6 Luna | 24 | $0.27 | 10.6분 |

"과제당 비용"은 시험 문제 하나를 푸는 데 든 API 비용입니다. 월 구독료와는 다릅니다.

### 시험이 바뀌면 1위도 바뀝니다

| 시험 | 무엇을 재나 | 1위 |
| --- | --- | --- |
| [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models) | 여러 분야 종합 | Claude Opus 5.6 (65) |
| [LiveBench](https://livebench.ai/) | 보고서·앱 같은 실제 결과물 | Claude Opus 5.6 (87.4) |
| [Vals Index](https://www.vals.ai/benchmarks/vals_index) | 금융·법률·세무·코딩 업무 | GPT-6.3 Astra (71.74%) |
| [Arena 글](https://arena.ai/leaderboard/text) | 사람이 더 마음에 든 답에 투표 | GPT-6.3 Astra (1,552) |
| [Arena 에이전트](https://arena.ai/leaderboard/agent) | 도구를 써서 여러 단계 일하기 | Claude Fable 5.2 (1,449) |

업무 자동화 시험(AutomationBench)에서는 Gemini Neon이 71%로 Claude Opus 5.6의 63%보다 높았습니다. Anthropic이 직접 발표한 표에 나오는 수치입니다.

### 점수를 읽을 때 주의할 점

1. **1~3점 차이로 우열을 단정하지 않습니다.** 이 정도 차이는 실제 사용에서 느끼기 어려울 수 있습니다.
2. **앱에서는 이 점수가 그대로 나오지 않을 수 있습니다.** Helium의 55점은 xhigh 설정의 점수인데, 앱에서 고를 수 있는 가장 높은 단계는 High(50점)입니다.
3. **생각 수준을 낮추면 비용이 크게 줄어듭니다.** Opus 5.6은 Low에서 59점에 $1.4, Max에서 65점에 $11.6입니다.
4. **날짜가 다른 점수는 비교하지 않습니다.** 시험이 새 버전으로 바뀌면 같은 모델도 점수가 달라집니다.

## 6. 비용

### 개인 요금제 (월)

| 가격대 | 구글 | OpenAI | Anthropic |
| --- | --- | --- | --- |
| 무료 | Auto만 | GPT-6 Luna 채팅 (광고가 나올 수 있음) | Sonnet, Haiku |
| 10달러 이하 | AI Plus $4.99: Helium 직접 선택 | Go $8: Luna, 더 넉넉한 한도 (광고가 나올 수 있음) | 없음 |
| 약 20달러 | AI Pro $19.99: Neon 추가 | Plus $20: GPT-6.2 채팅, 6.3 Astra | Pro $20 (연간 결제 시 월 $17): Opus 추가 |
| 약 100달러 | AI Ultra $99.99: Carbon 추가 | Pro $100 | Max $100: Fable 포함 |
| 약 200달러 | AI Ultra 20x $199.99 | Pro $200 | Ultra $200: Fable 포함 |
| 그 이상 | 없음 | Pro $500 | 없음 |

- Claude Max와 Ultra에서 Fable은 주간 한도의 절반까지 쓸 수 있습니다. Claude Pro에서는 크레딧을 따로 사야 합니다.
- 세 회사 모두 정확한 메시지 수를 약속하지 않습니다. 강한 모델을 쓰거나 생각 수준을 높이면 한도가 더 빨리 줄어듭니다.
- 무료 ChatGPT는 글 채팅에 횟수 제한이 없습니다(악용 방지 제한은 있음). 파일, 이미지, 음성은 따로 제한됩니다.

### 약 20달러 요금제에서 함께 받는 것

| 항목 | Google AI Pro | ChatGPT Plus | Claude Pro |
| --- | --- | --- | --- |
| 이미지 생성 | 가능 | 가능 | 전용 모델 없음 |
| 영상 생성 | 가능 (Plus부터) | 현재 모델 목록에 없음 | 전용 모델 없음 |
| 코딩 도구 | Antigravity | Codex | Claude Code |
| 눈에 띄는 혜택 | 저장공간 5TB, Docs·Sheets 안의 Gemini, YouTube Premium Lite (일부 국가) | 실시간 영상이 되는 음성 대화 | Microsoft 365와 Chrome에서 사용 |

### 개발자용 API (100만 토큰당)

API는 프로그램에 AI를 연결할 때 쓰는 만큼 내는 요금입니다. 앱만 쓴다면 이 표는 건너뛰어도 됩니다.

| 모델 | 입력 | 출력 |
| --- | --- | --- |
| Gemini Carbon | $4 | $20 |
| Gemini Neon | $3 | $15 |
| Gemini Helium | $1.50 | $7.50 |
| GPT-6.3 Astra | $8 | $40 |
| GPT-6.2 Sol | $2 | $10 |
| GPT-6.1 Terra | $1 | $5 |
| GPT-6 Luna | $0.10 | $0.50 |
| Claude Fable 5.2 | $8 | $40 |
| Claude Opus 5.6 | $4 | $20 |
| Claude Sonnet 5.6 | $2 | $10 |
| Claude Haiku 5.5 | $0.10 | $0.50 |

긴 프롬프트에는 더 비싼 요금이 붙는 모델이 있습니다. Haiku 5.5는 10만 토큰, GPT-6.3 Astra는 27만 2천 토큰을 넘을 때입니다.

**단가가 같아도 실제 비용은 다릅니다.** GPT-6.2 Sol과 Claude Sonnet 5.6은 단가가 같지만, 위 시험의 과제당 비용은 $1.14와 $7.89였습니다. 문제를 푸는 데 쓰는 토큰의 양이 다르기 때문입니다.

## 7. 무엇을 고를까

| 이런 분이라면 | 먼저 써 볼 것 | 이유 |
| --- | --- | --- |
| AI가 처음이다 | 세 앱의 무료 버전 | 같은 질문을 넣어 보면 나에게 맞는 답을 고를 수 있음 |
| 무료로 글 채팅을 많이 한다 | ChatGPT 무료 | 글 채팅에 횟수 제한이 없음 |
| Gmail·Docs·Drive를 매일 쓴다 | Google AI Pro | 쓰던 앱 안에서 바로 쓰고 저장공간도 늘어남 |
| 이미지나 영상을 만든다 | Gemini (영상은 Plus부터) | 이미지는 무료부터, 영상은 월 $4.99부터 |
| 긴 문서 작업이나 코딩을 한다 | Claude Pro 또는 ChatGPT Plus | 둘 다 코딩 도구가 들어 있고 종합 점수 상위 모델을 쓸 수 있음 |
| 프로그램에 AI를 싸게 연결한다 | GPT-6.2 Sol, Gemini Helium | 점수에 비해 과제당 비용이 낮음 |

한 번에 한 서비스만 한 달 결제해 보고, 한도가 자주 부족할 때만 더 높은 요금제로 올리는 것을 권합니다.

## 8. 그 밖의 회사

| 회사 | 기억할 모델 | 개인 요금제 | 알아 둘 점 |
| --- | --- | --- | --- |
| Meta | Muse Wonder, Spark 1.3 | 무료, $20, $100 | Muse는 앱 이름이자 모델 이름 |
| SpaceXAI (옛 xAI) | Grok 4.7 | $8, $30, $100, $200 | 9월 이후 새 주력 모델은 찾지 못함 |
| Microsoft | Copilot | 무료, $9.99부터 | 모델이 아니라 여러 회사 모델을 쓰는 서비스 |
| DeepSeek | V4.1 Flash 1214 | 확인 못 함 | 모델 파일을 공개 (MIT 라이선스) |
| Alibaba | Qwen4-Max, Qwen4-35B | 확인 못 함 | Max는 비공개, 35B는 공개 |
| Mistral | Mistral 5 Flash·Nano (미리보기) | 무료, $14.99, $74.99 | 모델 파일을 공개 (큰 회사는 조건 있음) |
| Moonshot | Kimi K3.1 Pro | 무료, $19부터 | 모델 파일을 공개 (자체 라이선스) |

"모델 파일 공개"는 내려받아 자기 컴퓨터나 서버에서 돌릴 수 있다는 뜻입니다. 큰 모델은 보통 PC에서 돌아가지 않습니다.

## 9. 헷갈리기 쉬운 이름

1. **ChatGPT, Gemini, Claude, Copilot은 앱 이름이기도 합니다.** 그 안에서 여러 모델이 돌아갑니다.
2. **ChatGPT의 Pro는 뜻이 여러 가지입니다.** 구독 이름이면서, 생각 수준의 가장 높은 단계이기도 합니다.
3. **Claude의 Max도 두 가지입니다.** 월 100달러 요금제 이름이면서 생각 수준의 단계 이름입니다.
4. **Ultra는 회사마다 다릅니다.** Google AI Ultra는 월 $99.99부터이고, Claude Ultra는 월 $200입니다.
5. **GPT-5.6과 Opus 5.6은 관계가 없습니다.** 회사가 다르고 숫자만 같습니다.
6. **뉴스에 나와도 일반인이 쓸 수 없는 모델이 있습니다.** GPT-Ada, Gemini Titanium, Claude Mythos 5.2, 이름에 Cyber가 붙은 OpenAI 모델이 그렇습니다.

## 10. 기간이 정해진 소식

- **12월 23일**: ChatGPT에서 GPT-5.6 Sol과 Terra가 종료되었습니다(12월 25일 공식 안내 확인). Codex에서 쓰던 대화는 다음 메시지를 보낼 때 각각 GPT-6.2 Sol과 GPT-6.1 Terra로 자동 전환됩니다. 일부 기관 계정은 예외이고, API는 그대로 쓸 수 있습니다.
- **12월 31일**: 개인용 Microsoft Copilot 사용자는 이날까지 새 앱에 로그인해야 옛 대화가 옮겨집니다.
- **2027년 1월 3일**: Claude 유료 요금제의 사용량을 두 배로 늘려 주는 연말 행사가 끝납니다. 12월 21일 이전에 만든 계정이 대상입니다.

## 11. 확인하지 못한 것

- 세 회사 요금제의 정확한 메시지 수와 주간 한도
- Gemini의 Auto가 쓰는 "가벼운 모델"의 정확한 이름
- 개인용 Copilot과 Muse 앱에서 실제로 돌아가는 모델
- 한국어 실력만 따로 비교한 점수
- Opus 5.6과 Sonnet 5.6은 나온 지 하루밖에 되지 않아 실제 사용자 평가가 아직 적습니다.

## 12. 참고한 곳

**구글**

- [Gemini 모델 안내](https://support.google.com/gemini/answer/18648722?hl=en)
- [Google AI 요금제](https://gemini.google/subscriptions/)
- [Gemini API 가격](https://aistudio.google.com/docs/pricing)
- [Gemini Helium 발표](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

**OpenAI**

- [ChatGPT 요금제](https://chatgpt.com/pricing)
- [ChatGPT 모델 안내](https://help.openai.com/en/articles/11909943-gpt-6-in-chatgpt)
- [모델 릴리스 노트](https://help.openai.com/en/articles/9624314-model-release-notes)
- [Codex 모델 안내](https://learn.chatgpt.com/docs/models)
- [OpenAI API 가격](https://developers.openai.com/api/docs/pricing)
- [GPT-6.3 Astra 발표](https://openai.com/index/introducing-gpt-6-3-astra/)

**Anthropic**

- [Claude 요금제](https://claude.com/pricing)
- [Claude 모델 개요](https://platform.claude.com/docs/en/models/overview)
- [Claude API 가격](https://platform.claude.com/docs/en/about-claude/pricing)
- [Opus 5.6·Sonnet 5.6 발표](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

**독립 측정과 그 밖의 회사**

- [Artificial Analysis: GPT-6.3 Astra 분석](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)
- [Meta Muse 요금제](https://www.meta.com/help/subscriptions/1021145227643680/)
- [Grok 요금제](https://grok.com/plans)
- [Microsoft 365 요금 비교](https://www.microsoft.com/en-us/microsoft-365/buy/compare-all-microsoft-365-products)
- [Mistral 요금제](https://mistral.ai/pricing)
- [Kimi 요금제](https://www.kimi.com/membership/pricing)
