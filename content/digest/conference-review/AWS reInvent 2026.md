---
title: "AWS re:Invent 2026"
date: "2026-04-30T17:59:00.000Z"
author: "Gihyun Park"
lastmod: "2026-12-20"
summary: "AWS re:Invent 2026은 에이전트를 클라우드의 새 슈퍼 유저로 보고 자동 추론 기반 AWS Greenlight·오픈 웨이트 모델 Amazon Ergo·DuckDB 기반 Athena로 신뢰·비용·데이터를 다시 설계했지만, 핵심 서비스 다수는 아직 프리뷰라는 점을 보여주었습니다."
description: "AWS re:Invent 2026은 에이전트를 클라우드의 새 슈퍼 유저로 보고 자동 추론 기반 AWS Greenlight·오픈 웨이트 모델 Amazon Ergo·DuckDB 기반 Athena로 신뢰·비용·데이터를 다시 설계했지만, 핵심 서비스 다수는 아직 프리뷰라는 점을 보여주었습니다."
tags: ["잎새 62호"]
image: "images/AWS-reInvent-2026.webp"
comments: false
notion_url: "https://app.notion.com/p/AWS-re-Invent-2026-92d328bb6afd4a7084357e310eb1cb0a"
notion_id: "92d328bb-6afd-4a70-8435-7e310eb1cb0a"
기간: "2026-11-30"
주최: ["AWS"]
categories: ["blog", "컨퍼런스 리뷰"]
---

{{< youtube x1DXfOPOq34 >}}

> 2026.11.30–12.4 · 미국 라스베이거스 (Venetian·Caesars Forum·Caesars Palace·Encore·MGM Grand·Wynn 6개 행사장) + 온라인
> 작성 기준일: 2026-12-19 · 릴리스 상태는 AWS 공식 뉴스 브리핑(12/4 갱신)과 AWS 코리아 블로그 '주요 신규 서비스 출시 모음'(12/3 갱신) 표기를 따름
> ⚠️ = 2차 매체·애널리스트 단독 수치 또는 공식 미확인

---

## 1. 총평

re:Invent 2026은 AWS가 1년 전 re:Invent 2025에서 꺼낸 **"프론티어 에이전트"**를 실제 업무에 넣기 위한 조건, 즉 **신뢰·비용·데이터**를 정면으로 다룬 행사였습니다. 맷 가먼(Matt Garman) CEO는 에이전트를 클라우드의 새로운 **"슈퍼 유저(super user)"**로 규정하고, 칩부터 데이터, 모델, 거버넌스까지 그 슈퍼 유저에 맞춰 다시 짠 스택을 내놓았습니다.

키노트의 논리는 한 장의 계산으로 요약됩니다. "오류율 0.1%가 1,000번의 루프를 돌면 성공률은 약 35%"라는 것입니다. 에이전트가 길게 일할수록 작은 오류가 쌓이므로, AWS는 **수학적 증명(automated reasoning)**으로 에이전트를 울타리 안에 묶는 **AWS Greenlight**를 가장 앞에 세웠습니다. SiliconANGLE은 이를 "Proof beats promises(증명이 약속을 이긴다)"라고 정리했습니다.

**관통 주제 3가지**

- **신뢰를 수학으로** — Greenlight(프리뷰)·IAM for agents(프리뷰)·AWS Assurance(정식)를 "Trust in Depth"라는 층위로 묶고, 보안 서비스 AWS Continuum을 다른 클라우드의 에이전트까지 찾는 수준으로 넓혔습니다. 올해부터 보안 행사 re:Inforce의 내용도 re:Invent에 합쳤습니다.
- **"충분히 좋고, 빠르고, 싼" 자체 모델** — 1년 만의 자체 모델 **Amazon Ergo**를 오픈 웨이트로 공개했습니다. 최고 성능 대신 에이전트 작업당 비용을 겨냥했고, 입력 100만 토큰당 $1·출력 $3(⚠️ SiliconANGLE 보도)입니다.
- **에이전트용 데이터 기반** — Amazon Athena에 **DuckDB** 엔진을 넣고(프리뷰), 기업 데이터의 의미 지도인 **AWS Context**를 정식 출시하면서 그래프 생성·저장을 무료로 풀었습니다.

**한국 관점 핵심**: 정식 출시(GA)된 Ergo·AWS Context·AWS Assurance는 바로 시험할 수 있지만, 가장 중요한 Greenlight·Bedrock Gateway·Athena on DuckDB는 아직 **프리뷰**이고 **서울 리전 제공 여부는 공식 확인되지 않았습니다** ⚠️. AI 기본법(2026.1 시행) 이후 국내 기업이 요구받는 "AI가 규칙을 지켰다는 증거"를 Greenlight·Assurance가 어디까지 대신할 수 있는지가 국내 도입의 관건입니다.

---

## 2. 행사 기본 정보

| 항목 | 내용 |
| --- | --- |
| 일정 | 2026.11.30(월)–12.4(금), 5일 |
| 장소 | 라스베이거스 6개 행사장 (Venetian, Caesars Forum, Caesars Palace, Encore, MGM Grand, Wynn) |
| 규모 | 참가자 6만 명 이상, 세션 2,200개 이상, 엑스포 파트너 450곳 이상 (AWS·디지털데일리) |
| 키노트 5개 | ① 개발자 11.30 19:30 PT (Clare Liguori) ② **CEO 12.1 08:30 PT (Matt Garman, 2시간 15분)** ③ 데이터·AI 12.2 08:30 (Swami Sivasubramanian) ④ 파트너 12.2 오후 (Ruba Borno) ⑤ 기술 혁신 12.3 08:30 (Matt Wood) |
| CEO 키노트 게스트 | Peter DeSantis(AWS 수석부사장), Sam Altman(OpenAI CEO), Tony Xu(DoorDash CEO), Barbara Karuth-Zelle(Allianz COO), Hannes Mühleisen(DuckDB 공동 개발자) |
| 한국 시간 | CEO 키노트 12.2(화) 01:30 시작 |
| 신설·변경 | 보안 행사 re:Inforce 내용을 re:Invent에 통합 (SiliconANGLE) |
| 국내 후속 | AWS코리아 리캡 기자간담회 12.10 (윤석찬 수석 테크 에반젤리스트), Best of re:Invent 온라인 12.15 |

---

## 3. 주요 발표

### 3-1. 모델·인프라 — Amazon Ergo와 자체 칩

| 발표 | 상태 | 핵심 내용 / 정량 지표 | 경쟁 제품 |
| --- | --- | --- | --- |
| **Amazon Ergo** | **정식 (12.1)** — Bedrock, AgentCore Harness, Kiro, Hugging Face 다운로드 | 소프트웨어 엔지니어링·에이전트용 추론 모델, **오픈 웨이트**(Amazon Ergo Open-Weights License). 1.1조 파라미터 MoE·활성 550억, 컨텍스트 100만 토큰 ⚠️(CIO 코리아·InfoWorld). Bedrock에서 Trainium3로 초당 400토큰 이상. 입력 $1·출력 $3/100만 토큰 ⚠️ | OpenAI GPT-6.x, Claude, Microsoft MAI Code 2, 오픈 웨이트 모델들 |
| **Trainium3SR** | 발표 (가격·출시 시점 미공개) | Trainium3가 프리필, 새 **SRAM 기반 칩**이 디코드 담당. Ergo 출력 속도 초당 400 → 최대 **2,200토큰** | NVIDIA·Cerebras 프리필/디코드 분리 구성(같은 날 발표 ⚠️ InfoWorld) |
| **EC2 P7-VeraRubin UltraServers / P7-Rubin** | 출시 발표 | NVIDIA Vera Rubin NVL72, 72 GPU 단일 NVLink 도메인. P6e-GB300 대비 GPU 연산 **2.3배**, 메모리 대역폭 **2.4배** | Azure·Google Cloud의 Vera Rubin 인스턴스 |
| **Graviton5 인스턴스 6종 + Nitro v7** | C9gN 프리뷰, X9g·I9g 출시, T9g(11.20) | C9gN: 최대 600Gbps, C8GN 대비 패킷 성능 50%·연산 25% 향상. Nitro v7은 카드당 최대 1.6Tbps(이전 세대 4배) ⚠️(InfoWorld) | Azure Cobalt 200, Google Axion |
| Trainium4 | 2027년 출시 예정 | "성능 목표를 이미 넘어섰다" (AWS) | NVIDIA Rubin, Google TPU |

- **용량**: AI 칩을 **14초마다 하나씩** 설치, 향후 2년간 NVIDIA GPU **200만 개** 추가 배치 (가먼 키노트).
- **자체 칩 사업**: Trainium·Graviton·Nitro 합산 연 매출 환산 250억 달러 돌파(2026년 2분기) ⚠️ (HyperFRAME, InfoWorld 기고).
- DeSantis는 Ergo를 소개하며 "최신 폐쇄형 모델만큼 좋지는 않지만 가깝다"고 인정했습니다. AWS는 Ergo가 에이전트 코딩 벤치마크 4종에서 오픈 웨이트 모델 중 1위, 작업당 비용 1.64달러라고 밝혔습니다 ⚠️(AWS 주장, CIO 코리아).

### 3-2. 에이전트 신뢰·보안 — "Trust in Depth"

| 발표 | 상태 | 내용 |
| --- | --- | --- |
| **AWS Greenlight** | **프리뷰** | 자연어로 적은 규칙을 자동 추론으로 수학적 규칙으로 바꿔, 에이전트가 우회할 수 없게 실행 단계에서 강제. AgentCore Gateway·Strands Box를 통해 모델과 무관하게 적용 ⚠️(InfoWorld) |
| **AWS IAM for agents** | 프리뷰 | 에이전트·워크로드마다 검증 가능한 고유 ID. EKS(Pod Identity), AgentCore Runtime과 연동 |
| **AWS Assurance** | **정식** (60일 무료 평가판) | 감사 증거 수집을 자동화하는 AI 규정 준수 서비스 |
| **AWS Continuum** (구 Security Agent) | 침투 테스트 상시 제공 / 공급망 프리뷰 / 위협·웹앱·에이전트 제한 프리뷰 | AWS·**Azure·Google Cloud**의 섀도 에이전트까지 탐지. Anthropic Mythos·OpenAI GPT-6 Cyber 사용. OpenAI Daybreak 결과를 검증해 Codex 안에서 수정 |
| **GPT-6 Cyber·GPT-6 Sol·Luna on Bedrock** | 적격 고객 대상 | OpenAI 사이버 방어 이니셔티브 Daybreak. 적격 고객에 최대 2,500만 달러 AWS 크레딧 |
| Project C2 | 제한 프리뷰 | 에이전트 AI + 자동 추론으로 오픈소스 22개에서 버그 **800개 이상** 발견 |

- **보안 수치 (가먼)**: 2020년 한 해 신규 취약점 약 1만 8천 건 → 지금은 **한 달**에 그만큼. AWS 미끼 시스템에서 취약점 공개 후 **90초 만에** 공격 시도 관측.
- **MadPot 보고서**: 인터넷에 노출된 AI 시스템(자체 추론 서버·모델 게이트웨이·**MCP 서버**)이 가장 빠르게 늘어나는 공격 대상.
- Garman은 Greenlight가 Continuum 안에서 어떻게 맞물릴지는 "아직 정해지지 않았다"고 인정했습니다 ⚠️(InfoWorld).

### 3-3. 비용 통제 — Bedrock Gateway와 스마트 라우팅

| 발표 | 상태 | 내용 |
| --- | --- | --- |
| **Amazon Bedrock Gateway** | **제한 프리뷰** | 사용자·그룹·IAM 역할별 **달러 단위 지출 한도**. 한도에 닿으면 요청이 모델에 가기 전에 멈춤. 변경은 CloudTrail에 기록, 응답마다 남은 예산 표시. 외부 모델 공급자도 지원 |
| **Bedrock 스마트 라우팅** | 제한 프리뷰 | 같은 모델 계열 안에서 어려운 요청은 큰 모델로, 쉬운 요청은 작은 모델로. 최고 모델만 쓸 때와 비슷한 품질을 **최대 50% 낮은 비용**으로 (AWS 주장) |
| AgentCore 비용 가시성·결제(payments) | 발표 | 에이전트별 비용 추적, 에이전트 전자상거래 결제 |

- 가먼: "통제 불가능한 비용에 대한 두려움이 프로덕션 배포를 멈춰 세운다."
- **Bedrock 규모**: 추론 고객 **30만 곳 이상**, "AWS 역사상 가장 빠르게 성장한 수십억 달러 규모 서비스". AgentCore 고객은 2026년 3분기에 앞선 세 분기 합계의 2배에 달하는 에이전트를 배포.

### 3-4. 데이터 — DuckDB와 AWS Context

| 발표 | 상태 | 정량 지표 | 경쟁 |
| --- | --- | --- | --- |
| **Amazon Athena powered by DuckDB** | **프리뷰** | Athena v3 대비 100GB 이상 쿼리에서 최대 **2배 빠르고 50% 저렴**. 쿼리를 여러 노드로 나누는 "DuckDB Scales" 첫 적용 | Snowflake, Databricks SQL, BigQuery |
| DuckDB의 EMR·Redshift 확대 | 2027년 순차 | DuckDB SQL을 AWS 분석의 공통 언어로 | — |
| **AWS Context** | **정식 (12.1)** | 데이터·문서·업무 용어·정책을 잇는 컨텍스트 그래프. MCP로 에이전트가 조회. Aurora·RDS·DynamoDB·Athena·Redshift·S3 Tables에서 **생성·저장 무료**. Snowflake Horizon·Databricks Unity Catalog 검색 지원 | Microsoft IQ, Snowflake·Databricks 시맨틱 레이어 |
| Aurora PostgreSQL 브랜칭·S3 Tables 통합 | 프리뷰 | 개발자·에이전트별 격리 DB 브랜치, 운영 데이터를 몇 분 안에 Iceberg로 | Neon, Supabase |

- **BBVA 사례**: 대출 위험 평가에서 에이전트 정확도가 원본 데이터 54% → AWS Context 적용 89% → 전문가 교정 반영 시 최대 97%(테스트).
- AWS는 올해 초 DuckDB Labs를 인수했다고 SiliconANGLE이 전했습니다 ⚠️. DuckDB 공동 개발자 Hannes Mühleisen은 "분산 처리는 절대 안 한다"던 그간의 말을 뒤집고 DuckDB Scales를 소개했습니다.

### 3-5. 개발자 도구 — 코딩 도구 경쟁보다 '배포 입구'

| 발표 | 상태 | 내용 |
| --- | --- | --- |
| **새 AWS Amplify (Gen3)** | 출시 (무료로 시작, 정액제+지출 통제) | 호스팅·PostgreSQL·인증·데이터 API를 하나로. 코드에서 라이브 URL까지 1분 안에. **Kiro·Claude Code·Codex·Cursor**와 연동 |
| **shared Kiro Crew** | 발표 | 팀이 하나의 에이전트 '크루'를 공유. 한 사람의 교정이 팀 전체 스킬로. 코드 리뷰·의존성 갱신을 크루에 맡김. Kiro 웹·모바일 클라이언트 추가 |
| AWS Transform 메인프레임 빌드 에이전트, Cognition Devin 연동 | 발표 | 레거시 현대화 |
| EC2 M6·M5 Pro Mac | 제한 프리뷰 | AI 코딩 에이전트·CI/CD용 Apple 칩 인스턴스 |

- 개발자 키노트 시연에서 AWS는 자사 Kiro 대신 **Anthropic Claude Code**로 Amplify를 시연했습니다(이코노믹리뷰). 코드를 짜는 도구 경쟁에서는 한발 물러서고, 그 코드가 배포·실행·검증되는 단계를 쥐겠다는 전략으로 읽힙니다.
- TUI: 개발자 약 1,800명이 Kiro 사용, 생산성 약 30%(자체 에이전트 정의 시 60% 이상), 신규 입사자 온보딩 45일 → 최소 4일.

### 3-6. 업무 앱·파트너 — Quick, Anthropic, OpenAI

| 발표 | 상태 | 내용 |
| --- | --- | --- |
| **AWS Quick Docs / Sheets / Slides** | Docs 제한 프리뷰(12월), Sheets·Slides **2027년 1월 프리뷰** | 사람과 에이전트가 같은 파일에서 작업, 에이전트 편집 이력 추적. HP AI PC 탑재 2027년 |
| AWS Quick 산업별·법무 솔루션, Kiro 통합 라이선스 | 프리뷰 | 생명과학·통신·에너지·금융·자동차·법무 플러그인 |
| **AWS AI Factories의 Claude 온프레미스** | 발표 | Claude 추론을 **고객 데이터센터 안에서** 처음으로 실행 (Nitro v7로 격리) |
| **Claude Managed Agents for Amazon Bedrock** | 프리뷰 | Anthropic이 만든 에이전트 하네스를 고객 AWS 환경에서 실행 |
| AWS Ops Agent (구 DevOps Agent) | 브랜드 변경·확대 | 네트워킹·FinOps·Well-Architected 최적화까지 |
| Amazon Connect Customer 에이전트 기능 | 발표 | 문제 예측·끝까지 해결·사람 개입 시점 판단 |

- **고객 사례**: Allianz(직원 약 10만 명이 AllianzGPT로 에이전트 제작), 3M(Quick 3만 명), DoorDash(배달 로봇 Dot 5만 건 배달, 시나리오 550만 개 검증 2주 → 2.5일), MUFG(업무 90% 자동화, 2,500석 컨택센터), Delta(모든 에이전트에 사전 안전장치), Disney(Anzellans 로봇 캐릭터).
- **정리된 제품**: Chime·WorkDocs 종료, WorkMail은 2027년 종료 ⚠️(InfoWorld).

---

## 4. 키노트 분석

### 발언 요지

- **"0.1% × 1,000 루프 = 성공률 35%"** — 에이전트를 높은 위험의 업무에 자율로 맡기려면 확률이 아니라 증명이 필요하다는 논리. Greenlight의 근거.
- **"Demos are really easy, and scaling is incredibly hard."** — DoorDash CEO Tony Xu. 행사 전체의 문제의식.
- **"A prompt is not a control, but a policy is."** — Allianz COO Barbara Karuth-Zelle. 에이전트가 행동하기 전 물어야 할 두 질문: 무엇을 해도 되는가, 그것을 감사인에게 증명할 수 있는가.
- **"There has never been a more challenging or, frankly, expensive time to be managing your own infrastructure on-prem."** — 가먼. 칩·메모리 부족으로 온프레미스 서버 비용이 3배 가까이 올랐다고 언급.
- **"It's getting a little awkward."** — 마지막 모델 출시 후 1년이 지났다는 DeSantis의 자조로 Ergo 소개가 시작됐습니다.
- **Sam Altman**: 보안은 "지금 고객들의 단일 최대 관심사"라며 GPT-6 Cyber의 Bedrock 제공을 발표.

### 메시지 전략

1. **"지루할 만큼 믿을 수 있게"** — 화려한 데모 대신 수학(자동 추론)·ID·감사 증거·예산 한도. SiliconANGLE은 이를 "boring enough to trust"로 평했습니다.
2. **경쟁사까지 끌어안는 플랫폼** — OpenAI CEO를 무대에 세우고, Claude Code로 시연하고, Azure·GCP의 에이전트까지 Continuum으로 지킵니다. 모델·도구는 열어 두고 **배포·권한·검증 계층**을 쥐는 구도입니다.
3. **"Build vs Buy"의 재계산** — 공급망 부족과 온프레미스 비용 상승을 근거로 "지금은 직접 짓기 가장 비싼 때"라는 메시지. 동시에 Claude를 고객 데이터센터에 넣는 AI Factories로 '못 옮기는' 고객도 붙잡습니다.

### 무대 구성

개발자 키노트(11.30, Clare Liguori — Amplify·Kiro Crew·Project C2) → **CEO 키노트**(12.1, Garman — 인프라·Ergo(DeSantis)·Trust in Depth·데이터·보안(Altman)·고객 대담(DoorDash, Allianz)) → 데이터·AI(12.2, Swami Sivasubramanian — 에이전트를 실제 업무로 옮긴 사례) → 파트너(12.2, Ruba Borno — 성과 기반 가격, FDE 컴피턴시) → 기술 혁신(12.3, Matt Wood — 칩·네트워크·스토리지).

### 전년 대비 톤 변화

|  | re:Invent 2025 | re:Invent 2026 |
| --- | --- | --- |
| 키워드 | 프론티어 에이전트 (몇 시간·며칠 자율 작업) | 에이전트 = 슈퍼 유저, **Trust in Depth** |
| 화법 | "에이전트가 무엇을 할 수 있나" | "에이전트를 무엇으로 증명하고 얼마로 통제하나" |
| 모델 | Nova 2 패밀리·Nova Forge (자체 폐쇄형) | **Ergo (오픈 웨이트)**, 외부 모델(OpenAI·Anthropic) 전면 수용 |
| 보안 | Security Agent 발표 | Continuum으로 확대, re:Inforce 통합, 멀티클라우드 |

---

## 5. 전년 대비 비교

| 지표 | re:Invent 2025 | re:Invent 2026 | 해석 |
| --- | --- | --- | --- |
| 일정 | 2025.12.1–12.5 | 2026.11.30–12.4 | 같은 라스베이거스 |
| 참가자 | 약 6만 명 | 6만 명 이상 | 규모 유지 |
| 자체 모델 | Nova 2 (Lite 등 4종), Nova Forge | **Ergo** (오픈 웨이트, 1.1T MoE ⚠️) | 폐쇄형 → 오픈 웨이트, '작업당 비용' 경쟁 |
| AI 칩 | Trainium3 UltraServer (3nm, 최대 144칩, 4.4배) 출시, Trainium4 예고 | **Trainium3SR** (SRAM 디코드 칩), Trainium4 2027 | 학습 → **추론 속도** 중심 |
| 범용 CPU | Graviton5 발표 (192코어, M9g) | Graviton5 인스턴스 6종 + **Nitro v7** | 발표 → 라인업 확대 |
| 에이전트 | Kiro 자율 에이전트·Security Agent·DevOps Agent | shared Kiro Crew·**Continuum**·**Ops Agent** | 개인 에이전트 → 팀·조직 운영 |
| 거버넌스 | AgentCore 중심 | **Greenlight·IAM for agents·Assurance·Bedrock Gateway** | 새 축으로 등장 |
| 온프레미스 | AWS AI Factories 발표 | AI Factories에 **Claude 온프레미스** | 소버린·규제 산업 공략 구체화 |

**해석**: 2025년이 "에이전트가 무엇을 할 수 있는가"를 보여준 해였다면, 2026년은 **"에이전트를 믿고, 통제하고, 값을 치를 수 있는가"**에 답한 해입니다. 다만 그 답의 핵심(Greenlight·Bedrock Gateway·Athena on DuckDB)이 모두 프리뷰라는 점에서, 실제 성숙도는 2027년에 판가름 납니다.

---

## 6. 경쟁 포지셔닝

| 축 | AWS (re:Invent 2026) | 경쟁사 | 평가 |
| --- | --- | --- | --- |
| 에이전트 거버넌스 | Greenlight(자동 추론)·IAM for agents·Assurance | Microsoft Agent 365·Entra Agent ID, Google Agentspace, Salesforce Agentforce | **수학적 증명**이라는 차별점. 10년 넘게 쌓은 자동 추론 역량이 해자 |
| 컨텍스트 레이어 | AWS Context (무료 생성·저장) | Microsoft IQ, Snowflake·Databricks 시맨틱 레이어 | "비즈니스 맥락을 쥔 쪽이 에이전트를 쥔다" — 무료로 영토 선점 |
| 자체 모델 | Ergo (오픈 웨이트, 저가) | Microsoft MAI 7종, Google Gemini, Meta | 최고 성능 대신 가성비. 미국산 오픈 웨이트라는 위치 |
| AI 추론 칩 | Trainium3SR (프리필/디코드 분리) | NVIDIA, Cerebras, Google TPU | 디코드 시장이 3파전으로 갈라지는 중 ⚠️(InfoWorld) |
| 업무 앱 | Quick Docs·Sheets·Slides | Microsoft 365 Copilot, Google Workspace | 정면 승부보다 '에이전트가 일을 시작하는 층'을 노림 |
| 배포 플랫폼 | Amplify Gen3 | Vercel, Netlify, Supabase | 아이디어에서 시작하는 개발자를 겨냥한 새 영역 |
| 에이전트 보안 | Continuum (AWS·Azure·GCP 에이전트 탐지) | Microsoft Perception, CrowdStrike, Palo Alto | 마켓플레이스 파트너와 경쟁 관계가 짙어짐 |

**컨퍼런스 비교**: 2주 앞서 열린 Microsoft Ignite 2026이 **업무 앱(Copilot) + 조직 지식(Microsoft IQ) + 비용**을 내세웠다면, re:Invent 2026은 **인프라 + 수학적 검증 + 데이터 엔진**으로 같은 문제에 답했습니다. 두 회사 모두 "에이전트 운영"으로 무게를 옮겼지만 Microsoft는 사용자 접점에서, AWS는 플랫폼 바닥에서 출발합니다.

---

## 7. 한국 시장 시사점

### 지금 국내에서 검토할 것

- **Amazon Ergo (정식)** — Bedrock과 Hugging Face로 바로 쓸 수 있습니다. 입력 $1·출력 $3 ⚠️은 원화로 100만 토큰당 약 1,460원·4,380원 수준입니다. 오픈 웨이트라 사내 GPU에 직접 올릴 수 있어 망분리 환경의 코딩 에이전트 후보가 됩니다. 다만 **한국어 성능은 공개 자료에서 확인되지 않았습니다** ⚠️.
- **AWS Context (정식, 그래프 생성·저장 무료)** — Aurora·Redshift·S3 Tables를 쓰는 국내 기업은 추가 비용 없이 시험할 수 있습니다. 재무와 영업이 '활성 고객'을 다르게 정의하면 그래프도 틀린다는 점에서, 용어 정의 정리가 먼저입니다.
- **AWS Assurance (정식, 60일 무료)** — ISMS-P·전자금융감독규정 대응 증거 수집에 맞는지 시험해 볼 만합니다. 국내 인증 체계 지원 여부는 미확인 ⚠️.
- **프리뷰 서비스의 리전** — Greenlight·Bedrock Gateway·Athena on DuckDB·IAM for agents의 **서울 리전 제공 여부는 공식 자료에 없습니다** ⚠️. 국외 리전에서 시험할 때는 개인정보 국외 이전 요건을 함께 따져야 합니다.

### 규제·인프라 연결점

- **AI 기본법(2026.1 시행)** — 고영향 AI에 요구되는 위험 관리·설명 의무와 Greenlight의 "규칙 준수를 수학적으로 증명"이 맞닿습니다. 다만 SiliconANGLE이 짚었듯 Greenlight는 규칙을 지켰는지는 증명하지만 **일을 잘했는지는 증명하지 못합니다**.
- **망분리·공공 클라우드** — AI Factories의 Claude 온프레미스와 Ergo 오픈 웨이트는 데이터를 밖으로 내보내기 어려운 공공·금융에 새 선택지입니다. 국내 AI Factories 구축 계획은 발표되지 않았습니다 ⚠️.
- **환율·사용량 과금** — Bedrock Gateway의 달러 단위 한도는 원화 예산을 쓰는 국내 기업에 환율 변동을 감안한 여유분 설정이 필요합니다.

### 국내 맥락

- AWS코리아는 12월 10일 리캡 간담회에서 한국 IT 리더가 주목할 3가지로 **Ergo, DuckDB 기반 Athena, OpenAI·Anthropic 하네스를 쓰는 관리형 에이전트**를 꼽았습니다(CIO 코리아).
- 현장에는 국내 스타트업 ROAI·리얼월드(RLWRLD)가 피지컬 AI 체험 전시를, 퓨리오사AI가 데모 키오스크를 운영했고, LG CNS·메가존클라우드·트웰브랩스 임원진이 파트너 키노트의 국내 의미를 짚는 세션에 참여했습니다(디지털데일리).
- 이코노믹리뷰는 Trainium의 외부 판매(앤디 재시 CEO가 2027년 말 AWS 밖 판매 언급)와 OpenAI 협력을 관전 포인트로 다뤘습니다. 국내 AI 반도체(퓨리오사AI·리벨리온)에는 디코드 전용 칩 경쟁이 직접적인 신호입니다.
- 아시아 금융 사례로는 일본 MUFG가 무대에 올랐습니다. **국내 고객사의 키노트 등장은 확인되지 않았습니다** ⚠️.

---

## 8. 청중별 시사점

### 경영진 (CEO·CFO·CIO)

- 에이전트 투자의 질문을 "어떤 모델이 똑똑한가"에서 **"작업 하나를 끝까지 하는 데 얼마가 드는가"**로 바꿀 때입니다. Ergo·스마트 라우팅·Bedrock Gateway가 모두 이 질문을 향합니다.
- 프로덕션 승인 기준에 Allianz의 두 질문을 넣으십시오. "무엇을 해도 되는가, 그것을 감사인에게 증명할 수 있는가."
- 칩·모델·데이터·거버넌스가 한 회사 안에서 맞물릴수록 성능은 좋아지지만 **빠져나오기는 어려워집니다**. 컨텍스트 그래프의 이식성을 계약 단계에서 확인하십시오.

### 아키텍트 (클라우드·보안)

- **에이전트마다 고유 ID**부터. 가먼이 꼽은 가장 흔한 실수는 에이전트에 개인 자격 증명을 그대로 넘기는 것입니다. IAM for agents·EKS Pod Identity를 시험하십시오.
- MCP 서버·모델 게이트웨이를 인터넷에 노출하고 있다면 MadPot 보고서가 말하는 1순위 공격 대상입니다. 인벤토리부터 정리하십시오.
- Greenlight 규칙은 사람이 쓴 정책만큼만 정확합니다. 규칙 작성·검토 책임자를 정하십시오.
- Athena on DuckDB는 100GB 이상 쿼리에서 효과가 큽니다. 기존 Athena v3 쿼리와 비용을 같은 데이터로 비교해 보십시오.

### 개발자

- **Ergo**를 Kiro·Bedrock에서 기존 코딩 모델과 같은 저장소 작업으로 비교해 볼 만합니다. 자체 호스팅은 vLLM·SGLang으로 가능합니다 ⚠️(InfoWorld).
- **Amplify Gen3**는 Claude Code·Codex·Cursor에서 그대로 쓸 수 있습니다. 사이드 프로젝트를 1분 배포로 시험해 보십시오.
- Aurora PostgreSQL **브랜칭**으로 PR마다 격리 DB를 붙이는 워크플로를 만들 수 있습니다.

---

## 9. 액션 아이템

| 우선순위 | 대상 | 액션 | 시점 |
| --- | --- | --- | --- |
| 1 | 보안 | 사내 에이전트·MCP 서버 인벤토리 작성, 에이전트용 개인 자격 증명 사용 중단 | 12월 |
| 2 | 개발 | Amazon Ergo vs 기존 코딩 모델 A/B 비교 (한국어 주석·문서 포함) | 즉시 |
| 3 | 데이터 | AWS Context 무료 그래프로 핵심 업무 용어 10개 정의·시험 | 1월 |
| 4 | 재무·IT | Bedrock Gateway 제한 프리뷰 신청, 팀별 AI 예산 한도 설계 | 1월 |
| 5 | 아키텍처 | Greenlight 프리뷰로 고위험 업무 1건의 규칙 작성 시범 | 1분기 |
| 6 | 컴플라이언스 | AWS Assurance 60일 평가판으로 ISMS-P 증거 수집 범위 점검 | 1분기 |
| 7 | 인프라 | 프리뷰 서비스의 서울 리전 출시 일정 AWS 계정팀에 확인 | 12월 |
| 8 | 경영 | 컨텍스트 그래프·Greenlight 규칙의 이식성(내보내기) 조건 검토 | 계약 전 |

---

## 10. 종합 평가

**점수: ★★★★☆ (4.0 / 5)**

### 강점

- **문제 정의가 정확했습니다** — 0.1% × 1,000 루프 계산 하나로 "왜 증명이 필요한가"를 설득했고, 그 답(Greenlight)이 AWS의 10년 자동 추론 투자와 이어집니다.
- **스택 전 층의 일관성** — 칩(Trainium3SR)·모델(Ergo)·데이터(DuckDB·Context)·거버넌스(Greenlight·Gateway)·보안(Continuum)이 모두 "에이전트를 슈퍼 유저로" 한 방향을 가리켰습니다.
- **개방적인 태도** — OpenAI·Anthropic·Claude Code·Cursor를 무대에 올리고, 오픈 웨이트 모델과 무료 컨텍스트 그래프로 진입 장벽을 낮췄습니다.

### 한계

- **핵심이 모두 프리뷰** — Greenlight·Bedrock Gateway·스마트 라우팅·Athena on DuckDB·IAM for agents가 아직 프리뷰 또는 제한 프리뷰입니다.
- **가격 미공개** — Trainium3SR 가격과 출시 시점, Greenlight 과금이 공개되지 않았습니다.
- **통합 과제** — Forrester의 지적대로 "늘어난 포트폴리오를 프로덕션 플랫폼으로 착각하지 말라". Greenlight와 Continuum의 관계도 아직 정리되지 않았습니다.
- **잠금(lock-in) 우려** — 칩부터 거버넌스까지 맞물릴수록 이탈 비용이 커집니다.

### 다음 회차 관전 포인트

1. Greenlight·Bedrock Gateway의 정식 출시 시점과 과금 방식
2. Ergo의 후속 모델과 한국어 성능, 오픈 웨이트 생태계 반응
3. Trainium3SR 가격·출시, Trainium4(2027)와 외부 판매 본격화
4. DuckDB의 Redshift·EMR 적용과 Snowflake·Databricks와의 경쟁
5. 프리뷰 서비스의 서울 리전 출시, AI Factories 국내 구축 여부

---

## 11. 참고 자료

### 공식

- [2026 AWS re:Invent News Briefing: AI innovations, AWS news and launches (About Amazon)](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates)
- [AWS re:Invent 2026 주요 신규 서비스 출시 모음 (AWS 코리아 블로그, 윤석찬)](https://aws.amazon.com/ko/blogs/korea/top-announcements-of-aws-reinvent-2026/)
- [AWS re:Invent 2026 FAQ (일정·행사장)](https://aws.amazon.com/events/reinvent/faqs/)
- [AWS re:Invent 2026 Keynotes](https://aws.amazon.com/events/reinvent/sessions/keynotes/)
- [AWS re:Invent 2025 News Briefing (전년 비교용)](https://www.aboutamazon.com/news/aws/aws-re-invent-2025-ai-news-updates)

### 해외 분석·보도

- [Proof beats promises: Five takeaways from Matt Garman's AWS re:Invent keynote (SiliconANGLE)](https://siliconangle.com/2026/12/02/proof-beats-promises-five-takeaways-from-matt-garmans-aws-reinvent-keynote/)
- [AWS re:Invent 2026: Not every bet will land, but the ambition is real (InfoWorld, HyperFRAME Research)](https://www.infoworld.com/article/4260714/aws-reinvent-2026-not-every-bet-will-land-but-the-ambition-is-real.html)
- [AWS re:Invent 2026: AWS Is Building For An Agentic Future. Can Its Customers Keep Up? (Forrester)](https://www.forrester.com/blogs/aws-reinvent-2026-aws-is-building-for-an-agentic-future/)
- [AWS re:Invent 2026: My stream of consciousness takeaways (Constellation Research)](https://www.constellationr.com/insights/news/aws-reinvent-2026-my-stream-consciousness-takeaways)
- [AWS re:Invent 2026 wrap: AI agents get a home, a budget, a rulebook and a security guard (iTWire)](https://itwire.com/business-it-news/data/aws-re-invent-2026-wrap-ai-agents-get-a-home-a-budget-a-rulebook-and-a-security-guard)
- [All the biggest news from AWS re:Invent 2025 (TechCrunch, 전년 비교용)](https://techcrunch.com/2025/12/03/all-the-biggest-news-from-aws-big-tech-show-reinvent-2025/)

### 한국 매체

- [신기술 쏟아진 AWS 리인벤트 2026…한국 IT 리더가 주목할 3가지는? (CIO 코리아)](https://www.cio.com/article/4259480/%EC%8B%A0%EA%B8%B0%EC%88%A0-%EC%8F%9F%EC%95%84%EC%A7%84-aws-%EB%A6%AC%EC%9D%B8%EB%B2%A4%ED%8A%B8-2026%ED%95%9C%EA%B5%AD-it-%EB%A6%AC%EB%8D%94%EA%B0%80-%EC%A3%BC%EB%AA%A9%ED%95%A0-3%EA%B0%80.html)
- [AWS, '리인벤트 2026' 개최…AI 인프라부터 에이전트까지 신규 발표 예고 (디지털데일리)](https://www.ddaily.co.kr/page/view/2026112714462735423)
- [[AWS 리인벤트 2026] 코딩 도구 내주고 '울타리' 쥔다, AWS 전략의 속내 (이코노믹리뷰)](https://www.econovill.com/news/articleView.html?idxno=759104)
- [[AWS 리인벤트 2026] 자체 칩과 오픈AI·에이전트 신뢰 톺아보기 (이코노믹리뷰)](https://www.econovill.com/news/articleView.html?idxno=758974)
- [AWS, "에이전트는 클라우드의 새로운 수퍼유저"…AI 에이전트에 맞춘 신규 서비스 대거 공개 (디지털경제뉴스)](https://www.denews.co.kr/news/articleView.html?idxno=43401)
