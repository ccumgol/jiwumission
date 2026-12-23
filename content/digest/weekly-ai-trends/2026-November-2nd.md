---
title: "2026년 11월 2주차 글로벌 AI 산업 지형도 및 트렌드 분석"
date: "2026-11-08T23:21:00.000Z"
author: "Gihyun Park"
lastmod: "2026-11-09"
summary: "이번 주 글로벌 AI 산업은 데이터센터 인허가와 주민 동의가 새 인프라 병목으로 떠오르고, 구매자의 비용 절감 압력과 보안·시장 리스크가 커지는 전환기를 맞았습니다."
description: "이번 주 글로벌 AI 산업은 데이터센터 인허가와 주민 동의가 새 인프라 병목으로 떠오르고, 구매자의 비용 절감 압력과 보안·시장 리스크가 커지는 전환기를 맞았습니다."
tags: ["잎새 56호"]
image: "images/2026-November-2nd.webp"
comments: false
notion_url: "https://app.notion.com/p/2026-November-2nd-412091c284f68154ae8fe5e8120913e6"
notion_id: "412091c2-84f6-8154-ae8f-e5e8120913e6"
categories: ["주간 AI 트렌드", "blog"]
---

{{< youtube Qysbjbcsuyk >}}

- **대상 기간**: 2026년 11월 2일(월) ~ 11월 8일(일)
- **작성일**: 2026년 11월 8일
- **프레임워크**: 6대 축(모델·LLM / 반도체·인프라 / 에이전트·피지컬AI / 데이터센터·에너지 / 거버넌스·보안 / 자본·시장) + 부상 관찰
- **환율 기준**: 1달러 ≈ 1,400원, 1위안 ≈ 196원, 1유로 ≈ 1,600원
- **참고 자료**: 웹 검색 14회 + 예약 작업 'Daily AI tech briefing'(매일의 IT뉴스) 10월 26일~11월 8일분
- **표기 원칙**: 확인하지 못한 수치는 "보도"·"전망"으로 표시했습니다. 지난주(11월 1주차)에 다룬 빅테크 현금흐름·메모리 실적·베이퍼 판다 해킹은 반복하지 않고, 이번 주 새로 나온 숫자만 이어서 다룹니다.

---

## Executive Delta Brief

이번 주 글로벌 AI 산업의 핵심 변화 5건입니다. 한 줄로 줄이면 **"AI 인프라의 병목이 칩과 전기에서 '투표함'으로 옮겨 갔고, AI를 사는 쪽이 처음으로 가격을 깎기 시작했다"**는 한 주였습니다.

1. **중간선거 다음 날, 'AI 거래'가 코로나 이후 최악의 하루를 맞았습니다 — 나스닥100 -6.4%, 반도체지수 -12%, 하루 2조 3천억 달러 증발.** 11월 3일 미국 중간선거에서 민주당이 상·하원을 모두 가져가고, 텍사스에서는 "모든 데이터센터 승인을 중단하겠다"고 공약한 민주당 지나 이노호사 후보가 57%로 주지사에 당선됐습니다. 이틀 뒤인 11월 5일 나스닥100은 **6.4%**, 필라델피아 반도체지수는 **12%** 떨어졌고, 나스닥100에서만 사상 최대인 **2조 3천억 달러(약 3,220조 원)**가 하루 만에 사라졌습니다. 엔비디아는 9.26% 내렸습니다. 10개 주 41건의 데이터센터 관련 지역 주민투표에서도 초기 집계 보도상 대부분 건설 제한 쪽이 이겼고, 제퍼리스는 텍사스에서만 발표된 프로젝트 약 **13GW**가 즉시 위험에 놓였다고 추정했습니다. ([Bloomberg](https://www.bloomberg.com/news/articles/2026-11-05/us-stock-futures-diverge-as-chip-selloff-extends-into-second-day), [WSJ](https://www.wsj.com/finance/stocks/wall-street-gets-2-5-trillion-ai-reality-check-with-historic-rout-of-tech-stocks-93985d7c), [Fox Business](https://www.foxbusiness.com/markets/stocks-nov-5-2026), [KSAT/Texas Tribune](https://www.ksat.com/news/texas/2026/11/04/gina-hinojosa-won-the-governors-race-what-happens-to-texas-data-centers-now/), [Ballotpedia](https://ballotpedia.org/Data_center-related_ballot_measures,_2026), [Heygotrade/NVDA](https://www.heygotrade.com/en/news/nvidia-nvda-stock-news-november-6-2026/))
2. **앤트로픽의 3분기 성적표가 공개됐습니다 — 매출 170억 달러로 1년 새 12배, 그러나 성장률은 꺾이고 다시 영업적자, 상장 몸값은 2조 달러에서 1조 달러대로.** 11월 2일 제출한 S-1 수정본에서 앤트로픽의 3분기 매출은 **약 170억 달러(약 24조 원)**로 전년 동기(14억 달러)의 12배였지만, 전 분기 대비 성장률은 47%로 앞 분기(144%)보다 크게 둔화했습니다. 영업비용이 292% 늘면서 2분기 영업흑자(9억 7,400만 달러)는 3분기 **5억 6,700만 달러 영업손실**로 돌아섰고, 순손실은 233억 달러(대부분 전환사채 평가손)였습니다. 연산·인프라 약정 지출은 약 **8,954억 달러**입니다. 신고서에는 "재귀적 자기개선(RSI) 단계에 곧 도달할 수 있다"는 위험 요인도 새로 들어갔습니다. 선거 뒤 폭락으로 일부 투자자는 기대 몸값을 **1조~1조 2,500억 달러**로 낮췄지만, 회사는 11월 9일 주간 로드쇼, 추수감사절 전 상장 계획을 유지하고 있습니다(FT 보도: 공모액 800억~1,000억 달러). ([Fortune](https://fortune.com/2026/11/02/anthropics-growth-slowed-and-costs-jumped-in-the-third-quarter-updated-ipo-filing-shows/), [TechCrunch](https://techcrunch.com/2026/11/02/anthropic-warns-that-its-very-close-to-rsi-capability-aka-self-building-ai/), [FT](https://www.ft.com/content/314e17df-e7af-4814-b208-70a0557cb452), [Axios](https://www.axios.com/2026/11/06/anthropicai-ipo-valuation-ai-trade), [Unite.AI/CNBC](https://www.unite.ai/anthropic-ipo-valuation-expectations-fall-after-technology-selloff/))
3. **칩을 '잇는' 기술이 칩만큼 비싸졌습니다 — 마벨이 광부품 업체 루멘텀을 1,150억 달러에 인수, AMD 데이터센터 매출은 1년 새 두 배.** 마벨은 11월 2일 루멘텀을 전액 주식 교환으로 **약 1,150억 달러(약 161조 원)**에 인수한다고 발표했습니다. AI 데이터센터에서 칩끼리 주고받는 신호가 전기에서 빛으로 바뀌는 흐름에 맞춰 칩 설계와 광부품을 한 회사로 묶어 브로드컴과 맞서겠다는 것입니다. 엔비디아는 올해 두 회사에 각각 20억 달러를 투자했습니다. 같은 주 AMD는 3분기 데이터센터 매출 **85억 달러(+97%)**를 기록하고 4분기 매출을 **170억 달러(전년 대비 약 +66%)**로 제시했으며, Arm은 자체 서버 칩 'AGI CPU'로 2년간 20억 달러 매출을 기대한다고 밝혔습니다. 반면 엔비디아 H200 **약 60만 개**는 중국 정부가 수입을 승인하지 않아 홍콩 창고에 묶여 있습니다. ([Marvell](https://investor.marvell.com/news-events/press-releases/detail/1040/marvell-and-lumentum-to-combine-creating-a-category-leader-in-ai-connectivity), [Reuters](https://www.reuters.com/legal/transactional/marvell-buy-lumentum-115-billion-deal-ai-data-center-bet-2026-11-02/), [AMD 8-K](https://www.sec.gov/Archives/edgar/data/0000002488/000000248826000188/q32026991.htm), [Reuters/Arm](https://www.reuters.com/business/arm-beats-second-quarter-revenue-estimates-ai-data-center-demand-2026-11-04/), [Reuters/H200](https://www.reuters.com/world/china/nvidia-chips-pile-up-hong-kong-china-withholds-import-approval-2026-11-05/))
4. **AI 보안 모델이 처음으로 '치명적' 등급을 받았고, 버그 공개부터 패치까지의 여유 시간이 하루로 줄었습니다.** 오픈AI는 11월 5일 보안 특화 모델 **GPT-6 Cyber**를 공개하며 자체 대비 프레임워크에서 사이버 위험 최고 등급인 **'치명적(Critical)'**을 매겼습니다. 이 모델은 파이어폭스에서 알려지지 않은 고위험 취약점 **81개**를 찾았고, 리눅스 커널 취약점 948개에 대해 실제로 작동하는 공격 코드를 만들었습니다(588개는 신규 발견). 그래서 일반 공개 대신 심사를 거친 보안 고객에게만 먼저 열었습니다. 같은 주 OpenSSH는 인증 우회 취약점 'SSHole'(CVSS 8.1)을 알게 된 지 **하루 만에** 패치했는데, 개발자는 "AI 에이전트가 몇 시간 만에 같은 버그를 다시 찾는 것을 여러 번 봤다"며 긴 비공개 기간은 공격자만 돕는다고 했습니다. 바이낸스는 63억 달러 해킹이 가짜 링크드인 면접 '과제 파일'과 가짜 홈브루 광고에서 시작됐다고 공개했습니다. ([OpenAI](https://openai.com/index/introducing-gpt-6-cyber/), [CSO Online](https://www.csoonline.com/article/4244911/openais-gpt-6-cyber-ups-the-ante-on-vulnerability-discovery.html), [SecurityWeek](https://www.securityweek.com/openssh-rushes-patches-for-sshole-authentication-bypass/), [Fortune/Binance](https://fortune.com/2026/11/03/binance-hack-details-linkedin/))
5. **AI를 사는 쪽이 계산기를 꺼냈습니다 — 애플은 엔지니어 AI 한도를 하루 300달러에서 200달러로, 레볼루트는 공개 모델로 코딩 비용 90% 절감, 마이크로소프트는 오라클 임대를 접습니다.** 블룸버그에 따르면 애플은 일부 엔지니어의 하루 AI 사용 한도를 **300달러에서 200달러**로 줄였고 일부 팀은 100달러까지 낮출 계획입니다. 영국 핀테크 레볼루트는 상용 코딩 도구 대신 중국 지푸 AI의 공개 모델 GLM을 엔비디아 B200 56개에 직접 올려 엔지니어 2,000명이 쓰게 했고, 추론 비용을 **약 90%** 줄였다고 밝혔습니다(100만 토큰당 약 0.3달러). 마이크로소프트는 2023년 맺은 오라클 AI 클라우드 임대를 구형 엔비디아 칩 탓에 갱신하지 않고 끄고 있으며, 새 네오클라우드 계약에도 신중해졌다고 블룸버그가 전했습니다. 수요는 여전하지만 **가격 협상력이 공급자에서 구매자로** 넘어가기 시작했다는 신호입니다. ([Bloomberg/Apple](https://www.bloomberg.com/news/articles/2026-11-04/apple-cuts-internal-ai-usage-budgets-in-move-to-reduce-spending), [The Register/Revolut](https://www.theregister.com/ai-and-ml/2026/11/03/british-fintech-revolut-slashes-ai-coding-costs-10x-by-cutting-out-claude-and-going-self-hosted/5307345), [Bloomberg/MS-Oracle](https://www.bloomberg.com/news/articles/2026-11-06/microsoft-is-winding-down-oracle-deal-to-rent-ai-cloud-capacity), [Bloomberg/neocloud](https://www.bloomberg.com/news/articles/2026-11-05/microsoft-sours-on-neoclouds-iren-nebius-nscale-on-delays-costs))

---

## 시대 키워드 유효성 검증

| 키워드 | 유효성 | 근거 (이번 주) | 변경 제안 |
| --- | --- | --- | --- |
| Ballot-Box Compute (신규) | 신규 제안 | 텍사스 주지사 '데이터센터 승인 중단' 공약 후보 당선, 41건 주민투표 대부분 제한 쪽 승리, 나스닥100 -6.4% | **이번 주 최상위 키워드로 신규 채택** |
| Token Austerity (신규) | 신규 제안 | 애플 AI 한도 300→200달러, 레볼루트 공개 모델로 90% 절감, 액센추어 직원당 지원 월 29달러 보도 | 신규 채택(상위) |
| Cash-Flow Reckoning | 유효 ↑ | 빅테크 CDS 2021년 이후 최고, 오라클 주식·채권 각 100억 달러, 알파벳 60억 유로 채권 | 유지 |
| Debt-Financed Compute | 유효 → | 오라클·알파벳 추가 조달, 마이크로소프트 네오클라우드 신중론 | 유지 |
| Capacity Sold Out | 약화 ↓ | 마이크로소프트가 구형 칩 임대 반납, IREN 인도 지연 | '구형 용량 과잉·신형 용량 부족'으로 분화 관찰 |
| Agentic Offense | 유효 ↑↑ | GPT-6 Cyber '치명적' 등급, SSHole 하루 패치, ARTEX 800여 개 노출 | 'Zero-Day Compression'과 묶어 상위 유지 |
| Optical Interconnect | 유효 ↑ | 마벨-루멘텀 1,150억 달러, TSMC 3D D램 검토 | 반도체 축 핵심 키워드로 승격 |
| Sovereign Compute | 유효 → | 아람코 휴메인 지분 49%, 푸틴 '데이터센터 10% 국가용', 중국 H200 수입 보류 | 유지 |
| Physical AI | 유효 ↑ | 집라인 215억 달러·월마트 300곳, 액손-스카이디오 12억 달러, 사이버트럭 단종→사이버캡 | 유지 |

---

## 축 1. 모델·LLM

### 개요

이번 주 모델 축의 숫자는 두 방향을 동시에 가리켰습니다. 한쪽은 **이용의 폭발**입니다. 오픈AI는 챗GPT 주간 이용자가 **12억 명**을 넘었고(10억→12억까지 약 60일), 검색성 질의량이 구글의 약 **20%**에 이르렀다고 밝혔습니다. 광고 사업은 시작 200일 만에 연 환산 매출 10억 달러를 넘었습니다. 다른 쪽은 **개발 속도의 자기 가속**입니다. AI 평가 비영리단체 METR은 앤트로픽 모델의 성능 향상 속도가 2024년 3월~2025년 10월 대비 **약 2배**로 빨라졌고, 그 가속의 약 80%가 회사 내부의 AI 활용 덕분이라고 추정했습니다. 앤트로픽 S-1 수정본의 'RSI 임박' 위험 요인, 앤트로픽 비공개 모델을 쓴 PSI가 18년 묵은 양자컴퓨팅 난제(애런슨-앰바이니스 추측)를 기계 검증 증명했다는 발표가 같은 맥락입니다.

동시에 **공개 모델의 가격 압박**이 커졌습니다. 텐센트는 중국 공개 모델 최상위권이라는 'Hy4'를 공개하고 가중치를 곧 풀겠다고 했고, 딥시크는 대화방을 지켜보다 먼저 나서는 코딩 에이전트 '슈퍼 에이전트'를 MIT 라이선스로 공개해 하루 만에 별 7,100개를 받았습니다. 레볼루트의 GLM 사례(Delta Brief 5)는 이런 공개 모델이 실제 대기업 업무를 떠받치기 시작했다는 증거입니다.

### 주도 기업

| 기업 | 이번 주 움직임 | 의미 |
| --- | --- | --- |
| 오픈AI | 챗GPT 주간 12억 명, 검색 질의 구글의 20%, 광고 연 10억 달러, GPT-6 Cyber 공개, 채팅·작업 탭 통합 | 소비자 규모로 구글의 '검색+광고' 모델 정면 겨냥 |
| 앤트로픽 | 3분기 매출 170억 달러, METR '개발 속도 2배', 클로드 개인 재무 기능 베타, 플래시프루브(출처 증명) 공개 | 성장은 빠르나 둔화 신호, 안전·검증 기술로 차별화 |
| 구글 | 제미나이 4 카본(지난주) 후속 없음, 학교용 AI 제한 기능 강화 예고 | 이번 주는 인프라(와이오밍)에 무게 |

([Big Technology](https://www.bigtechnology.com/p/openai-chatgpt-search-is-about-20), [METR](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/), [Anthropic/개인 재무](https://claude.com/resources/articles/introducing-personal-finance-in-claude), [Anthropic/Provable inference](https://www.anthropic.com/research/provable-inference), [TechCrunch/ChatGPT](https://techcrunch.com/2026/11/02/openai-is-finally-merging-chatgpts-chat-and-work-tabs/))

### 주목 기업

| 기업 | 이번 주 움직임 | 주목 이유 |
| --- | --- | --- |
| 텐센트 | 공개 모델 'Hy4' 발표, 경량 'Hy4 Flash' 예고 | 중국 공개 모델 경쟁에 빅테크 본격 참전 |
| 딥시크 | 코딩 에이전트 '슈퍼 에이전트' 오픈소스(MIT), 상장 전 약 1,000억 위안 투자 유치 보도 | 클로드 코드 겨냥 무료 대안 |
| 지푸 AI | GLM-5.3이 레볼루트 사내 기본 코딩 모델로 | 공개 모델의 기업 실전 채택 사례 |
| PSI | 앤트로픽 비공개 모델로 애런슨-앰바이니스 추측 증명 | 'AI가 수학·과학 난제를 푼다'는 실증 |

([Tencent](https://www.prnewswire.com/apac/news-releases/tencent-launches-hy4-joining-the-ranks-of-the-worlds-leading-open-source-ai-models-302929177.html), [Bloomberg/DeepSeek](https://www.bloomberg.com/news/articles/2026-11-01/deepseek-drops-enhanced-coding-agent-with-aim-to-rival-anthropic), [PSI](https://psi.inc/research/aaronson-ambainis/))

### 일반인 체감 신호

**"검색창 대신 챗봇 창"이 숫자로 확인됐습니다.** 챗GPT 주간 이용자 12억 명은 지구 인구 7명 중 1명꼴이고, 검색성 질문의 5분의 1이 이미 챗봇으로 가고 있습니다. 다만 워싱턴포스트 실험에서 챗봇 투표 안내문의 48%가 하원 선거구를 밝히지 못했고 밝힌 경우의 22%는 틀렸습니다. 일상 정보는 챗봇으로 빠르게, 투표·의료·금융 같은 중요한 정보는 공식 사이트로 확인하는 습관이 필요합니다. ([Washington Post](https://www.washingtonpost.com/technology/2026/10/30/how-an-obscure-website-became-force-americas-election-information-machine/))

### 병목 · 리스크 + 축 간 연결

- **수익화 압박**: 이용자는 늘지만 기업 고객은 토큰 단가를 깎기 시작했습니다(→ 축 6 상장 몸값, 축 3 코딩 에이전트 가격).
- **RSI 리스크 공시**: '스스로 개발을 가속하는 AI'가 상장 서류의 위험 요인이 되면서 규제 논의의 근거가 됩니다(→ 축 5, 오픈AI의 '선거 뒤 AI 속도 제한' 공론화 계획).
- **AI가 AI 출처를 인용하는 순환**: 챗봇이 AI로 만든 사이트를 다시 인용하는 구조가 확인됐습니다(→ 축 5 정보 신뢰).

---

## 축 2. 반도체·인프라

### 개요

이번 주 반도체 축의 키워드는 **'연결'과 '경쟁'**입니다. 마벨의 루멘텀 인수(1,150억 달러)는 반도체 역사상 손꼽히는 규모이며, AI 클러스터의 성능이 이제 칩 하나보다 **칩과 칩을 잇는 광 연결**에서 갈린다는 판단을 보여 줍니다. 두 회사는 연 10억 달러 이상 비용 절감과 5,500억 달러 규모의 공략 시장을 제시했고, 거래는 2028년 상반기 마무리 예정입니다. AMD는 데이터센터 매출이 1년 새 두 배(85억 달러)가 되고 4분기 170억 달러 전망을 내며 '엔비디아 1강' 구도에 균열을 냈습니다. 오픈AI는 AMD 랙 시스템 '헬리오스'의 첫 고객 가운데 하나입니다. Arm은 주요 클라우드 서버 칩 중 Arm 기반 비중이 2026년 말 60%를 넘을 것으로 봤습니다.

반대편에는 **지정학**이 있습니다. 엔비디아 H200 약 60만 개가 중국의 수입 보류로 홍콩에 쌓였고, 중국 내 H200 8장 서버 가격은 600만 위안을 넘어 1년 전의 약 3배가 됐습니다. 엔비디아는 클라우드 협력사에 "서비스의 51% 이상은 비중국 고객에게 팔라"고 구두 통보했다고 FT가 전했고, 오라클은 미국 정부 우려 속에 텐센트와의 약 70억 달러 칩 임대 계약을 철회했습니다. 그리고 11월 5일 반도체지수 -12%가 이 모든 것을 덮었습니다.

### 주도 기업

| 기업 | 이번 주 움직임 | 의미 |
| --- | --- | --- |
| 엔비디아 | 11/5 주가 -9.26%(181.60달러), H200 60만 개 홍콩 체류, 51% 비중국 판매 요구 보도, 11/17 실적 발표 예정 | 수요보다 정치·지정학이 주가 변수 |
| AMD | 3분기 매출 133억 8천만 달러(+45%), 데이터센터 85억 달러(+97%), 4분기 170억 달러 전망 | 'AI 칩 2강' 구도 본격화 |
| Arm | 2분기 매출 14억 4천만 달러, AGI CPU 2년 20억 달러 매출 기대, 서버 칩 Arm 비중 60% 전망 | 설계 회사→칩 판매 회사 전환 |
| TSMC | 엔비디아 요청으로 3D D램 생산 검토 보도 | 파운드리가 메모리 영역까지 넘봄 |

([CNBC/AMD](https://www.cnbc.com/2026/11/03/amd-amd-q3-earnings-report-2026-.html), [FT/Nvidia 51%](https://www.ft.com/content/1902df70-1380-4588-bad5-171352b575f2), [The Information/TSMC](https://www.theinformation.com/articles/tsmc-weighs-making-advanced-memory-chips-capture-ai-spending), [Unite.AI/H200](https://www.unite.ai/roughly-600-000-nvidia-h200s-idle-in-hong-kong-amid-beijings-import-hold/))

### 주목 기업

| 기업 | 이번 주 움직임 | 주목 이유 |
| --- | --- | --- |
| 마벨 | 루멘텀 1,150억 달러 전액 주식 인수(프리미엄 약 23.9%) | 광 연결 일괄 공급자로 브로드컴과 정면 승부 |
| 루멘텀 | 피인수(주주 지분 약 33%) | 광 트랜시버·레이저가 AI 핵심 부품으로 |
| 화웨이 | '100% 국산 부품' 하모니OS 데스크톱(기린 X90) 공개 | 중국 자급 생태계 확대 |
| 오라클 | 텐센트 70억 달러 칩 임대 철회 | '칩 임대'도 수출 통제 대상이 됨 |

([TechPowerUp](https://www.techpowerup.com/354410/marvell-acquires-lumentum-for-usd-115-billion-all-stock-deal), [SCMP/Huawei](https://www.scmp.com/tech/tech-trends/article/3373435/no-intel-no-qualcomm-huawei-unveils-desktop-built-entirely-china-made-components), [FT/Oracle-Tencent](https://www.ft.com/content/c5a6a738-cd78-4a8e-a814-57a7473ebb9c))

### 일반인 체감 신호

**태블릿·게임기 값이 메모리 부족을 먼저 말해 줍니다.** 옴디아에 따르면 3분기 세계 태블릿 출하는 3,200만 대로 23% 줄었고 아이패드는 27.5% 감소했습니다. 닌텐도는 메모리 등 부품값 상승으로 순이익이 16% 줄었습니다. AI 서버가 메모리를 빨아들이면서 소비자 기기 가격과 공급에 영향이 이어지고 있으며, 옴디아는 2028년 전에는 의미 있는 회복이 어렵다고 봤습니다. 기기 교체를 계획 중이라면 신제품 가격 인상과 재고 부족을 감안해야 합니다. ([Omdia](https://omdia.tech.informa.com/pr/2026/nov/global-tablet-shipments-fall-23percent-to-32-million-in-q3-2026), [Bloomberg/Nintendo](https://www.bloomberg.com/news/articles/2026-11-05/nintendo-profit-drops-after-memory-crunch-and-lack-of-big-debuts))

### 병목 · 리스크 + 축 간 연결

- **데이터센터 건설 지연 → 칩 수요 시점 이동**: 텍사스·조지아(미국 AI 데이터센터 투자의 약 3분의 1)의 정치 변수가 칩 출하 일정에 바로 연결됩니다(→ 축 4).
- **중국 시장 이중 봉쇄**: 미국은 수출을, 중국은 수입을 막습니다. 엔비디아의 H200 재고 손실 처리(4억 달러)가 반복될 수 있습니다(→ 축 5 수출 통제, 미 하원의 젠슨 황 비공개 브리핑 요청).
- **세대 교체 속도**: 마이크로소프트가 '구형 칩'을 이유로 오라클 임대를 반납했습니다. 칩 감가상각 기간이 짧아질수록 인프라 금융 위험이 커집니다(→ 축 6).

---

## 축 3. 에이전트·피지컬AI

### 개요

에이전트 축에서는 **"코딩 에이전트의 소유권 전쟁"**이 벌어졌습니다. 오픈AI는 AI가 만든 코드를 저장·관리하는 개발자 도구 스타트업 '피에르 컴퓨터'를 인수해 코덱스에 넣기로 했고(악시오스는 깃허브를 겨냥했다고 분석), 메타는 여러 코딩 에이전트를 동시에 돌리는 '컨덕터'를 인수해 초지능 연구소에 붙였습니다. 딥시크는 '먼저 나서는' 코딩 에이전트를 무료로 풀었고, 애플은 앱 인텐츠로 모든 앱을 '시리 AI'에 연결하는 개발자 프리뷰를 열었습니다. 에이전트가 일하는 '장소'(코드 저장소·운영체제·메신저)를 누가 쥐느냐의 싸움입니다.

피지컬 AI는 **기술주 폭락 당일에도 큰돈이 몰린** 유일한 영역이었습니다. 드론 배송 집라인은 11월 5일 15억 달러를 유치해 기업가치 **215억 달러**(1월 76억 달러의 약 3배)를 인정받았고, 월마트와 미국 내 배송 거점 **300곳**을 새로 여는 계약을 맺었습니다. 경찰 장비 회사 액손은 자율 비행 드론 스카이디오에 12억 달러를 넣는 '독점 동맹'을 맺었습니다. 테슬라는 사이버트럭 생산을 2027년 중반 끝내고 그 라인을 로보택시 '사이버캡'에 돌리겠다고 했고, 우버는 2027년 자율주행차를 2,000대 이상으로 늘릴 계획입니다.

### 주도 기업

| 기업 | 이번 주 움직임 | 의미 |
| --- | --- | --- |
| 오픈AI | 피에르 컴퓨터 인수, 챗GPT 채팅·작업 통합, 헬리오스 첫 고객 | 코딩 에이전트+코드 저장소 수직 통합 |
| 메타 | 코딩 스타트업 컨덕터 인수 | 멀티 에이전트 관리 역량 확보 |
| 애플 | 시리 AI 개발자 개방(iOS 27.3 베타), 약 1,000달러 탁상형 로봇 개발 보도 | 운영체제 차원의 에이전트 플랫폼화 |
| 테슬라 | 사이버트럭 2027년 중반 단종, 사이버캡 증산 | 자동차→로보택시·로봇 회사 전환 |

([Axios/Pierre](https://www.axios.com/2026/11/04/openai-pierre-computer-github), [Axios/Conductor](https://www.axios.com/2026/11/04/meta-acquires-ai-coding-startup-conductor), [Apple Developer](https://developer.apple.com/news/?id=gdk2umrf), [TechCrunch/Tesla](https://techcrunch.com/2026/11/06/tesla-will-stop-making-the-cybertruck-in-2027/), [The Information/Apple robot](https://www.theinformation.com/articles/inside-apples-slog-create-first-robot))

### 주목 기업

| 기업 | 이번 주 움직임 | 주목 이유 |
| --- | --- | --- |
| 집라인 | 15억 달러 유치, 기업가치 215억 달러, 월마트 거점 300곳 추가 | 드론 배송이 시범→전국망 단계로 |
| 스카이디오 | 액손이 12억 달러 투자(투자 전 가치 52억 달러), 미·캐나다 공공안전 독점 공급 | '최초 대응 드론' 시장 약 130억 달러 선점 |
| 딥시크 | 슈퍼 에이전트 오픈소스 | 무료 코딩 에이전트가 가격 기준선을 낮춤 |
| 루마릴 | 공장 최적화 AI, 기업가치 4억 달러에 6,600만 달러 | 기존 공장 제어 시스템에 붙는 산업 AI |

([TechCrunch/Zipline](https://techcrunch.com/2026/11/05/zipline-hits-21-5b-valuation-as-walmart-expands-bet-on-drone-delivery/), [Resilience Media/Axon](https://resiliencemedia.co/axon-invests-1-2bn-in-skydio-after-companies-reject-acquisition/), [WSJ/Lumaril](https://www.wsj.com/pro/venture-capital/ai-startup-lumaril-wants-to-make-factories-the-best-version-of-themselves-b65ea83d))

### 일반인 체감 신호

**하늘에서 오는 택배와 경찰 드론.** 월마트-집라인 거점이 21곳에서 300곳 넘게 늘면, 미국 교외에서는 생필품이 반경 16km 안에서 드론으로 오는 일이 흔해집니다(최대 약 3.6kg). 동시에 신고가 들어오면 경찰보다 드론이 먼저 현장에 날아가는 방식도 표준이 돼 가고 있어, 편리함과 함께 사생활 논쟁도 커질 것입니다. 한편 수세(직원 10%), 캔바(22%) 등 "AI 때문에" 감원을 밝힌 회사가 늘었습니다. ([Bloomberg/Zipline](https://www.bloomberg.com/news/articles/2026-11-05/zipline-tops-21-billion-valuation-adds-300-walmart-drone-sites), [The Register/SUSE](https://www.theregister.com/software/2026/11/02/suse-to-cut-one-in-ten-employees-because-of-ai/5306950), [The Age/Canva](https://www.theage.com.au/technology/canva-unveils-mass-job-cuts-in-hardest-moment-of-its-history-20261104-p61b62.html))

### 병목 · 리스크 + 축 간 연결

- **코딩 에이전트 가격 붕괴 위험**: 공개 모델+자체 호스팅(레볼루트)과 무료 에이전트(딥시크)가 유료 도구 단가를 끌어내립니다(→ 축 1·6).
- **개발 도구가 공격 통로**: 가짜 홈브루, 지난주 변조된 커서 확장처럼 에이전트·개발 도구가 침투 경로가 됩니다(→ 축 5).
- **드론·로보택시 규제**: 공공안전 드론과 로보택시 확대는 주·지방 정부의 허가 정치에 걸려 있습니다(→ 축 4·5).

---

## 축 4. 데이터센터·에너지

### 개요

이번 주 데이터센터는 처음으로 **투표용지 위에** 올랐습니다. 10개 주 41건의 지역 주민투표(28건은 제한, 13건은 촉진 방향) 가운데 초기 집계로 대부분 데이터센터에 불리한 쪽이 이겼고, 텍사스 주지사 당선자 지나 이노호사는 "법이 마련될 때까지 모든 데이터센터 승인을 중단하겠다"고 공약했습니다(취임 1월 19일). 블룸버그는 선거 결과로 미국 AI 데이터센터 건설 계획의 절반가량이 더 엄격한 검토를 받을 수 있다고 분석했습니다.

빅테크의 대응은 **"비용은 우리가 낸다"**였습니다. 구글은 11월 5일 와이오밍 래러미 카운티에 **170억 달러** 데이터센터를 발표하며 전력 요금을 100% 직접 부담하고, 물 대신 공기로 냉각하며, AEP와 **702MW** 연료전지 계약(탄소 포집·저장 포함)을 맺었다고 밝혔습니다. 같은 날 오픈AI도 데이터센터 계약에서 비밀유지계약(NDA)을 피하고 주민에게 전기요금을 떠넘기지 않겠다고 약속했습니다.

'대안 기지'도 흔들립니다. 가디언에 따르면 아태 지역 건설 중 데이터센터 용량의 약 50%가 동남아에 몰려 있는데, 태국은 9월 **49곳 공사 중단·117곳 승인 보류**를 결정했습니다. 말레이시아 조호르는 가동 용량이 2023년 94MW에서 2026년 1,110MW로 늘었습니다. 반면 중동은 가속합니다. 아람코는 사우디 AI 기업 휴메인 지분 49%(현금 약 26억 달러)를 인수했고, 휴메인은 2030년 3GW가 목표입니다.

### 주도 기업

| 기업 | 이번 주 움직임 | 의미 |
| --- | --- | --- |
| 구글 | 와이오밍 170억 달러, 전력 요금 100% 부담, AEP 702MW 연료전지+CCS | '주민 비용 제로' 약속이 새 표준으로 |
| 마이크로소프트 | 오라클 임대 축소, 네오클라우드 신중, 올해 설비투자 1,750억 달러 | 빌려 쓰는 용량부터 정리 |
| 오픈AI | 데이터센터 NDA 회피·요금 전가 금지 약속, 'AI 컴퓨트 캠퍼스' 개명 홍보 예고 | 선거 뒤 여론 대응 |
| 아람코·휴메인 | 지분 49% 인수 완료, 2030년 3GW 목표 | 오일머니의 AI 인프라 직접 투자 |

([Google](https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/wyoming-data-center/), [Reuters/Google](https://www.reuters.com/world/us/google-plans-17-billion-wyoming-data-center-amid-rising-threats-curbs-2026-11-05/), [Arab News](https://www.arabnews.com/finance/aramco-closes-26bn-deal-for-49-stake-in-humain-3009220), [Axios/OpenAI](https://www.axios.com/2026/11/01/scoop-openai-post-midterm-policy))

### 주목 기업

| 기업·지역 | 이번 주 움직임 | 주목 이유 |
| --- | --- | --- |
| 텍사스 | 이노호사 당선, 승인 중단 공약, 제퍼리스 '13GW 즉시 위험' | 미국 최대 AI 데이터센터 지역의 정책 전환 |
| 태국·말레이시아 | 태국 49곳 공사 중단·117곳 보류, 조호르 1,110MW | 동남아 '대안 기지'의 전력·물 한계 |
| IREN | 마이크로소프트용 텍사스 데이터센터 일부 인도 지연 | 네오클라우드의 실행 리스크 |
| 러시아 | 푸틴, 민간 데이터센터 용량 10%를 국가용으로 비워 두라 지시 | 데이터센터의 안보 자산화 |

([Bisnow](https://www.bisnow.com/news/dallas-ft-worth/data-center-development/13-gw-at-immediate-risk-as-texas-data-center-developers-face-new-power-struggle), [Guardian](https://www.theguardian.com/technology/2026/nov/07/datacentres-southeast-asia), [DCD/Thailand](https://www.datacenterdynamics.com/en/news/thailand-pauses-construction-on-49-data-centers-as-it-plans-new-regulations/), [Reuters/Putin](https://www.reuters.com/technology/putin-orders-private-data-centres-set-aside-10-capacity-support-it-2026-11-02/))

### 일반인 체감 신호

**전기요금 고지서가 투표를 바꿨습니다.** 미국 동부 전력망 PJM의 용량 경매는 7월 세 번 연속 상한가(MW·일당 325달러)로 끝났고, 시장 감시인은 데이터센터 증가가 세 차례 경매에서 230억 달러 넘는 비용을 더했다고 추정했습니다. 구글의 "전기요금은 100% 우리가 낸다"는 약속은 이 불만에 대한 답입니다. 앞으로 데이터센터 유치 지역에서는 '요금 전가 금지' 조항이 주민 협상의 기본 조건이 될 가능성이 큽니다. ([S&P Global/PJM](https://www.spglobal.com/energy/en/news-research/podcasts/energy-evolution/080426-grid-operator-pjm-juggles-reforms-as-power-auction-results-hit-price-cap-again), [Bloomberg/선거](https://www.bloomberg.com/news/articles/2026-11-04/ai-data-center-boom-is-set-for-upheaval-after-us-election-rout))

### 병목 · 리스크 + 축 간 연결

- **허가가 새 병목**: 구글 에너지 책임자는 "미국 전력 공급은 충분하지만 인허가가 느리다"고 했습니다. 선거 결과는 인허가를 더 느리게 만듭니다(→ 축 5 정책, 부상 관찰).
- **건설 지연 → 칩·금융 연쇄**: 건설이 늦어지면 칩 출하(축 2)와 인프라 대출 상환(축 6)이 함께 밀립니다.
- **자본의 지역 이동**: 미국·동남아가 막히는 사이 중동·와이오밍처럼 '반대가 적은 땅'으로 투자가 이동합니다.

---

## 축 5. 거버넌스·보안

### 개요

보안 축은 **"AI가 찾고, AI가 공격하고, 사람이 고칠 시간은 사라지는"** 구도가 선명해졌습니다. GPT-6 Cyber는 허용 범위 이탈 비율을 0.07%(이전 5.51%)로 낮췄다지만, 보안 업계는 대규모로 돌리면 0.07%도 사고가 되고, 찾은 취약점을 고치는 속도가 따라가지 못한다고 지적합니다. OpenSSH의 'SSHole'(musl 기반·PAM 비활성 리눅스에서 257~1,024자 아무 비밀번호로 로그인)은 하루 만에 패치됐고, 22번 포트가 열린 시스템은 약 2,200만 대입니다. 센시스는 중국산 AI 침투 도구 ARTEX가 인터넷에 800여 개 노출돼 있다고 밝혔습니다.

'사람'을 노린 공격도 커졌습니다. 바이낸스 해킹은 가짜 링크드인 면접의 과제 파일과 가짜 홈브루 광고 두 경로를 엮었고(스테이블코인 동결로 약 25억 달러 회수), 브라질 최대 거래소 메르카도 비트코인도 4,630만 달러를 털렸습니다. 미 법무부는 AI로 CEO·변호사를 흉내 내 1억 2,900만 달러를 빼돌린 혐의로 3명을 기소했습니다. 규제 쪽에서는 미 재무부 FinCEN이 거래소 MEXC를 '불법 자금 160억 달러'를 이유로 미국 금융망에서 차단하는 명령에 서명했고, EU는 틱톡 추천 알고리즘에 DSA 위반 예비 판단을 내렸습니다.

정치는 더 큰 변수가 됐습니다. 민주당 의회는 AI 인프라 관련 청문회·조사 가능성을 키웠고, 오픈AI는 선거 직후 '강력한 AI에 의무적 속도 제한'을 공론화할 계획입니다. 뉴욕타임스는 중국 국가안전부가 엔비디아 고객사 임원을 통해 젠슨 황에게 접근하려 했다는 미 정보당국 판단과, H200 승인을 받은 중국 업체 일부가 '빈 사무실'이었다는 탐사 보도를 냈습니다.

### 주도 기관·기업

| 주체 | 이번 주 움직임 | 의미 |
| --- | --- | --- |
| 오픈AI | GPT-6 Cyber '치명적' 등급, 심사 고객 한정 공개, 전 육군장관 영입 | '단계적 공개'가 업계 관행으로(지난주 구글에 이어) |
| OpenSSH | SSHole 하루 만에 패치 | AI 시대 '책임 있는 공개 기간'의 재정의 |
| 미 재무부 FinCEN | MEXC 미국 금융망 차단 명령(관보 게재 30일 후 발효) | OFAC 지정이 아닌 송금 차단 수단 |
| EU 집행위원회 | 틱톡 '토끼굴' 알고리즘 DSA 위반 예비 판단(최대 매출 6% 과징금) | 추천 알고리즘 책임 강화 |

([The Verge/GPT-6 Cyber](https://www.theverge.com/ai-artificial-intelligence/1027599/openai-gpt-6-cyber-launch), [BleepingComputer](https://www.bleepingcomputer.com/news/security/openssh-flaw-lets-attackers-log-into-password-disabled-linux-accounts/), [CoinDesk/MEXC](https://www.coindesk.com/business/2026/11/07/u-s-treasury-moves-to-cut-off-crypto-exchange-mexc-over-usd16-billion-in-alleged-illicit-flows), [European Commission](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_2361))

### 주목 이슈

| 이슈 | 내용 | 주목 이유 |
| --- | --- | --- |
| ARTEX 노출 | 중국산 AI 침투 도구 800여 개 공개 인터넷 노출 | 지난주 베이퍼 판다 공격 도구의 확산 |
| AI 사칭 사기 기소 | CEO·변호사 음성·문서 흉내로 1억 2,900만 달러 | 딥페이크 송금 사기의 대형화 |
| 앤트로픽 플래시프루브 | 응답이 약속한 모델에서 나왔는지 암호학적 증명 | 'AI 공급망' 검증 기술 |
| 젠슨 황 겨냥 첩보 | 하원 3개 위원회 비공개 브리핑 요청(11/18 전후) | 반도체 기업 경영진이 안보 표적 |

([TechCrunch/ARTEX](https://techcrunch.com/2026/11/06/hundreds-of-artex-ai-hacking-tools-found-publicly-exposed-to-the-web/), [미 법무부](https://www.justice.gov/usao-sdny/pr/three-foreign-nationals-arrested-and-charged-scheme-use-super-i), [The Verge/Nvidia](https://www.theverge.com/tech/1029338/nvidia-ceo-jensen-huang-china-spy), [NYT/H200](https://www.nytimes.com/2026/11/07/business/economy/nvidia-chips-chinese-firms.html))

### 일반인 체감 신호

**"채용 과제 파일"과 "개발 도구 광고"를 의심하세요.** 바이낸스는 최고 수준 보안을 갖추고도 가짜 면접 과제 파일 하나에 뚫렸습니다. 구직 중이라면 면접 과정에서 받은 실행 파일·압축 파일을 개인·회사 PC에서 바로 열지 말고, 검색 광고로 뜬 프로그램 설치 링크 대신 공식 사이트에서 내려받는 습관이 필요합니다. 집이나 사무실 공유기·나스(NAS) 같은 경량 리눅스 장비도 이번 SSHole 대상일 수 있으니 펌웨어 업데이트를 확인하세요.

### 병목 · 리스크 + 축 간 연결

- **패치 속도 격차**: AI가 취약점을 찾는 속도가 고치는 속도를 앞질렀습니다. 공개 모델·도구로 퍼지면 중소기업이 가장 먼저 피해를 봅니다(→ 축 1·3).
- **선거 → 규제 강도**: 민주당 의회의 청문회와 주 정부의 데이터센터 규제가 겹치면 인프라 일정이 늦어집니다(→ 축 4·6).
- **수출 통제의 집행 한계**: '빈 사무실' 업체 승인, 칩 임대 우회 등 집행 공백이 드러났습니다(→ 축 2).

---

## 축 6. 자본·시장

### 개요

자본·시장 축은 이번 주 **'AI 프리미엄의 재가격'**이 일어났습니다. 11월 5일 나스닥100 -6.4%, 반도체지수 -12%, 다우 약 1,833포인트(-3.4%), S&P500 -4.3%는 2020년 3월 이후 최대 낙폭이었고, 월스트리트저널은 "2조 5천억 달러짜리 AI 현실 점검"이라 불렀습니다. 비트코인도 약 5% 내려 7만 6천 달러 아래로 떨어졌고, 암호화폐 채굴주(대부분 AI 호스팅으로 사업 전환)는 15~20% 하락했습니다. 그 직전부터 빅테크 신용부도스와프(CDS) 비용은 2021년 이후 최고였고, 오라클은 데이터센터 자금으로 주식·채권 각 100억 달러 발행을 공시한 직후 주가가 5% 넘게 빠졌습니다. 알파벳도 60억 유로 채권을 냈습니다.

그러나 **실적은 강했습니다.** 팔란티어 매출 +96%(미국 민간 매출이 처음으로 정부 매출 추월), AMD 데이터센터 +97%, 클라우드플레어 +39%, 애플(존 터너스 CEO 첫 실적) 매출 1,145억 달러(+12%). '실적은 좋은데 주가는 빠지는' 괴리가 이번 주 시장의 본질입니다.

비상장 시장은 **선별적 대형 딜**이 이어졌습니다. 오픈AI는 기업가치 1조 2,500억 달러로 약 110억 달러를 확보했고(최대 200억 달러까지 확대 가능, 블룸버그), 생성 미디어 추론 기업 fal은 13억 달러를 받아 기업가치 160억 달러(반년 새 두 배), 집라인 215억 달러, 레볼루트 1,150억 달러(구주 매각, +53%), 세슘아스트로 7억 3천만 달러(45억 달러 이상), 중국 AI 영상 [Sand.ai](http://sand.ai/) 유니콘 진입이 있었습니다. 세쿼이아는 약 100억 달러를 새로 모으면서 액셀러레이터 'Arc'·스카우트 프로그램을 접고 런던에서 철수하는 '적게, 깊게' 전략으로 돌아섰습니다.

### 주도 기업·딜

| 기업·딜 | 규모 | 의미 |
| --- | --- | --- |
| 앤트로픽 IPO | 공모 800억~1,000억 달러 목표(FT), 기대 몸값 1조~1조 7,500억 달러 범위 | 11/9 주간 로드쇼, AI 투자 심리의 시험대 |
| 오픈AI 라운드 | 1조 2,500억 달러에 110억 달러(최대 200억 달러) | 목표 300억 달러 대비 축소 |
| 마벨-루멘텀 | 1,150억 달러 주식 교환 | 폭락 직전 성사된 반도체 메가딜 |
| 오라클 조달 | 주식 100억+채권 100억 달러 | 인프라 금융의 주주 희석 부담 |

([Bloomberg/OpenAI](https://www.bloomberg.com/news/articles/2026-11-06/openai-completes-11-billion-portion-of-funding-at-1-25-trillion-value), [TechCrunch/OpenAI](https://techcrunch.com/2026/11/06/openai-reportedly-raises-an-additional-11-billion-at-a-1-25-trillion-valuation/), [WSJ/Oracle](https://www.wsj.com/finance/oracle-looks-to-raise-20-billion-to-fund-ai-ambitions-582c814f), [Reuters/Alphabet bond](https://www.reuters.com/business/finance/alphabet-kicks-off-6-billion-bond-sale-tests-appetite-tech-debt-2026-11-02/), [WSJ/CDS](https://www.wsj.com/finance/stocks/ai-investors-are-racing-to-get-insurance-on-the-biggest-market-bet-in-history-a60e296f))

### 주목 기업·딜

| 기업 | 이번 주 움직임 | 주목 이유 |
| --- | --- | --- |
| fal | 13억 달러, 기업가치 160억 달러(베세머 주도, 엔비디아 참여) | 돈이 '학습'에서 '추론'으로 |
| 집라인 | 15억 달러, 215억 달러 | 폭락 당일 피지컬 AI 메가딜 |
| 세쿼이아 | 약 100억 달러 신규 조달, Arc·스카우트 폐지, 런던 철수 | 벤처 업계 '집중' 전환 |
| 팔란티어 | 3분기 매출 23억 1천만 달러(+96%), 연 전망 85억 3천만 달러로 상향 | 실적과 주가의 괴리 상징 |

([Bloomberg/fal](https://www.bloomberg.com/news/articles/2026-11-03/ai-inference-startup-fal-raises-capital-at-16-billion-valuation), [TechCrunch/Sequoia](https://techcrunch.com/2026/11/04/sequoia-hits-rewind-undoing-20-years-of-expansion/), [Fortune/Palantir](https://fortune.com/2026/11/02/palantir-q3-results-stock-ai-trade-selloff/), [TechCrunch/Revolut](https://techcrunch.com/2026/11/04/revoluts-valuation-jumps-53-to-115b-in-new-share-sale-as-it-prepares-to-launch-us-bank/))

### 일반인 체감 신호

**내 연금 계좌가 'AI 주식'에 얼마나 걸려 있는지 확인할 때입니다.** 나스닥100 하루 6.4% 하락은 미국 퇴직연금(401k)·한국의 해외 지수 펀드에 그대로 반영됐습니다. S&P500에서 AI 관련 대형주 비중이 커져, 지수 펀드만 들고 있어도 사실상 AI에 크게 베팅한 상태입니다. 앤트로픽 상장이 성사되면 지수 편입 논의로 이 쏠림은 더 커질 수 있습니다. (본 보고서는 투자 권유가 아닙니다.)

### 병목 · 리스크 + 축 간 연결

- **정치 리스크의 가격 반영**: 데이터센터 규제가 '실제 법'이 되기 전에 주가가 먼저 반응했습니다. 법안이 실제로 건설을 멈출지는 애널리스트도 회의적입니다(→ 축 4).
- **상장 창구 경색**: 앤트로픽 상장이 부진하면 오픈AI·딥시크 등 후속 대형 상장과 비상장 밸류에이션이 연쇄 조정됩니다(→ 축 1).
- **칩 감가상각·신용**: 구형 칩 임대 반납과 CDS 상승은 '인프라 담보 대출'의 가치를 흔듭니다(→ 축 2).

---

## 부상 관찰: 우주·궤도 데이터센터

### 이번 주 신호

- **땅이 막힐수록 하늘 이야기가 커진다**: 텍사스 승인 중단 공약, 태국 49곳 공사 중단 등 지상 데이터센터 반발이 커진 주에, 궤도 데이터센터 논의도 함께 늘었습니다. 뉴스페이스 이코노미 집계로는 11월 1일 기준 세계 53개 궤도 데이터센터 프로그램 가운데 21곳이 자체 연산·저장 장비를 우주에 띄워 본 경험이 있고, 상용 궤도 연산 서비스를 실제로 운영하는 곳은 케플러 커뮤니케이션즈뿐이라고 합니다(단일 출처, 확인 필요).
- **냉정한 비용 평가**: 구글 데이터센터 에너지 책임자는 디인포메이션 인터뷰에서 우주 데이터센터 비용이 지상의 **최대 100배**라고 말했습니다. 구글 '선캐처' 팀은 발사 비용이 kg당 200달러 아래로 내려와야 지상과 비슷해진다고 추정한 바 있습니다.
- **우주 통신망 자본 유입**: 위성 안테나·플랫폼 기업 세슘아스트로가 7억 3천만 달러(시리즈 D, 기업가치 45억 달러 이상)를 유치해 위성 737기 규모의 자체 저궤도 통신망을 구상합니다(블룸버그). 스페이스X는 퀄컴과 미국 전국 5G망 장비 계약을 맺고 에코스타의 '부스트 모바일' 인수를 협상 중입니다. 궤도 연산이 실현되려면 먼저 깔려야 하는 '우주-지상 데이터 고속도로'입니다.

([Newspace Economy](https://newspaceeconomy.ca/2026/11/04/orbital-data-center-market-landscape-2026/), [The Information/Google](https://www.theinformation.com/articles/google-energy-chief-space-data-centers-cost-100-times-earth), [Bloomberg/CesiumAstro](https://www.bloomberg.com/news/articles/2026-11-05/texas-satellite-maker-raises-730-million-to-launch-new-network), [CNBC/SpaceX-Qualcomm](https://www.cnbc.com/2026/11/04/spacex-strikes-deal-with-qualcomm-for-mobile-network-infrastructure.html), [Fierce Network](https://www.fierce-network.com/cloud/space-data-centers-starcloud-spacex-and-project-suncatcher-explained))

### 배경(이번 주 이전 정보)

스타클라우드는 2025년 11월 엔비디아 H100을 처음 우주에 띄웠고 8월 기업가치 23억 달러를 인정받았으며, 2027년 스타클라우드-2 위성 2기 발사를 계획 중입니다. 에테르플럭스는 2027년 1분기 첫 상용 노드를 목표로 합니다. 구글 선캐처는 2027년 초 플래닛 랩스와 TPU 탑재 시제품 위성 2기를 띄울 계획입니다. ([Runtimewire/Starcloud](https://runtimewire.com/article/starcloud-raises-250m-orbital-data-centers-launch-capacity), [The Register/Aetherflux](https://www.theregister.com/2025/12/10/aetherflux_space_datacenter_2027/))

### 왜 중요한가 (후보축 평가)

1. **정치적 탈출구 서사**: 지상 데이터센터의 병목이 '전력'에서 '허가·주민 동의'로 옮겨 가면서, 주민이 없는 궤도는 투자 서사로서 매력이 커집니다.
2. **그러나 경제성은 아직 멀다**: 구글 내부 평가 100배, 발사 kg당 200달러 조건, 상용 운영사 1곳. 2027년 시제품 단계 전까지는 '관찰' 단계가 적절합니다.
3. **선행 지표는 통신망**: 위성 통신 자본(세슘아스트로, 스페이스X 5G)이 먼저 움직이고 있습니다. 궤도 연산은 이 통신망 위에서 열립니다.
4. **판정**: 정식 7번째 축 승격은 보류. 다만 '지상 규제 강도'와 '발사 단가'를 두 개의 선행 지표로 매주 추적합니다.

---

## 종합 결론

### 결론 1. AI 인프라의 병목이 '칩·전기'에서 '허가·투표'로 이동했다

지난 2년 AI 인프라의 병목은 GPU, 그다음은 HBM, 그다음은 전력이었습니다. 이번 주 중간선거는 그다음 병목이 **정치적 동의**라는 것을 보여 줬습니다. 텍사스·조지아처럼 미국 AI 데이터센터 투자의 약 3분의 1을 차지하는 주에서 규제 공약 후보가 이기고, 41건 주민투표 대부분이 제한 쪽으로 기울자, 실제 법이 하나도 바뀌지 않았는데도 나스닥100에서 하루 2조 3천억 달러가 빠졌습니다. 구글이 "전기요금 100% 부담"을, 오픈AI가 "NDA 없는 계약"을 약속한 것은 이 병목에 대한 첫 대응입니다. 앞으로 데이터센터 경쟁력은 칩 확보 능력만큼 **'지역사회와의 계약 능력'**으로 갈릴 것입니다. 태국의 49곳 공사 중단은 이것이 미국만의 문제가 아님을 보여 줍니다.

### 결론 2. 수요는 살아 있지만, 가격 협상력이 구매자에게 넘어가기 시작했다

챗GPT 12억 명, 앤트로픽 분기 매출 170억 달러, AMD 데이터센터 +97%. 수요는 꺾이지 않았습니다. 그런데 이번 주 처음으로 **사는 쪽이 값을 깎는 장면**이 동시에 나왔습니다. 애플의 AI 한도 축소, 레볼루트의 공개 모델 전환(비용 90% 절감), 마이크로소프트의 구형 칩 임대 반납, 투자자들의 앤트로픽 몸값 하향 요구(2조→1조 달러대)가 그것입니다. 앤트로픽 성장률 둔화(144%→47%)와 영업적자 전환도 같은 맥락입니다. 'AI는 비싸도 산다'에서 'AI는 싸게, 필요한 만큼만 산다'로 넘어가는 **AI 디플레이션의 초입**이며, 이는 모델 기업에는 마진 압박, 공개 모델·추론 효율 기업(fal, 지푸 AI, AMD)에는 기회입니다.

---

## 전략 제언

### 투자자

- **'실적-주가 괴리' 구간 분리 대응**: 실적이 확인된 추론·연결(광부품)·서버 CPU 공급망과, 허가 리스크가 큰 데이터센터 개발·네오클라우드를 나눠 보십시오. 텍사스·조지아 노출도와 '요금 전가 금지' 조항 수용 여부가 새 실사 항목입니다.
- **앤트로픽 상장 가격을 업계 기준점으로**: 공모가가 1조 달러대 초반에서 정해지면 비상장 AI 밸류에이션 전반이 재조정될 수 있습니다. 11/17 엔비디아 실적과 함께 이 두 이벤트를 연말 심리의 분기점으로 보십시오.
- 본 제언은 산업 분석이며 개별 종목 투자 권유가 아닙니다.

### 정책 입안자

- **'승인 중단'보다 '조건부 승인' 표준을**: 전력 요금 100% 부담, 물 사용 공개, NDA 금지, 커뮤니티 협의회 같은 조건을 표준 조례로 만들면 주민 보호와 투자 유치를 함께 잡을 수 있습니다.
- **AI 보안 모델 접근 체계**: '치명적' 등급 모델의 심사 공개, 취약점 공개 기간 단축(SSHole 하루 패치)에 맞춰 공공·중소기업용 패치 지원 체계가 필요합니다.
- **한국 관점**: 메모리 수출 호황(지난주 삼성·SK)과 별개로, 국내 데이터센터 입지에도 같은 주민 수용성 문제가 올 것입니다. 전력망 비용 분담 원칙을 미리 정해 두는 것이 유리합니다.

### 사업자

- **AI 비용 거버넌스 즉시 도입**: 애플처럼 팀별 일일 한도, 작업별 모델 라우팅(싼 모델 우선, 필요할 때만 고급 모델), 공개 모델 자체 호스팅 검토를 시작하십시오. 레볼루트 사례는 대규모 개발 조직에서 90% 절감이 가능함을 보여 줍니다.
- **보안 위생**: 채용 과제 파일·광고 경유 개발 도구 설치를 금지하는 정책, 경량 리눅스 장비의 OpenSSH 10.6p2 업데이트를 이번 주 안에 점검하십시오.
- **피지컬 AI 파트너십**: 드론 배송·현장 대응 드론이 전국망으로 커지고 있습니다. 유통·물류·공공 서비스 사업자는 '마지막 1마일' 자동화 파트너를 지금 탐색할 시점입니다.

---

## 다음 주 관전 포인트

| 일정·이슈 | 내용 | 관전 이유 |
| --- | --- | --- |
| 11/9 주간 | 앤트로픽 IPO 로드쇼 시작(보도) | 공모가 범위와 수요가 AI 투자 심리의 시험대 |
| 11/17 | 엔비디아 3분기(회계) 실적 | 폭락 뒤 첫 'AI 대장주' 성적표, 중국 H200 재고 처리 |
| 11/18 전후 | 하원, 젠슨 황 비공개 브리핑 요청 | 중국 첩보·수출 통제 집행 논란 |
| 다음 주 | 오픈AI '선거 뒤 정책 공세'(AI 컴퓨트 캠퍼스, AI 속도 제한) | 민주당 의회와의 AI 규제 틀 선점 |
| 다음 주 | 텐센트 Hy4 가중치 공개 | 중국 공개 모델 경쟁과 가격 압박 |
| 진행 중 | 텍사스 당선자 인수위의 데이터센터 정책 구체화 | 13GW 프로젝트의 운명 |
| 12월 초 | MEXC 송금 차단 명령 발효(관보 게재 30일 후) | 해외 거래소 제재 회피 단속 강도 |
