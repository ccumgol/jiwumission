---
title: "정적홈페이지 시즌2 서론 AI와 함께 만드는 첫 Hugo 홈페이지"
date: "2026-12-07T04:50:00.000Z"
author: "Gihyun Park"
lastmod: "2026-12-07"
summary: "코딩 초보자가 AI와 대화하며 준비부터 인터뷰, 기획, 디자인, 제작, 배포, 운영까지 8단계로 Hugo 홈페이지를 만드는 방법과 도구, 준비물을 안내합니다."
description: "코딩 초보자가 AI와 대화하며 준비부터 인터뷰, 기획, 디자인, 제작, 배포, 운영까지 8단계로 Hugo 홈페이지를 만드는 방법과 도구, 준비물을 안내합니다."
tags: ["정적홈페이지 시즌2"]
image: "images/정적홈페이지-시즌2-서론-AI와-함께-만드는-첫-Hugo-홈페이지.webp"
comments: false
notion_url: "https://app.notion.com/p/2-AI-Hugo-42f091c284f68117af94fc0776d9f8ff"
notion_id: "42f091c2-84f6-8117-af94-fc0776d9f8ff"
categories: ["blog", "홈페이지"]
---

{{< youtube ndbGoX36oJY >}}

> 🌱 **정적홈페이지 시즌2 · 서론** (전 10편: 서론, 1~8편, 부록)
코딩을 몰라도 AI와 대화하며 인터뷰부터 배포까지 8단계로 Hugo 홈페이지를 만드는 시즌2의 안내와 준비물, 도구 소개

## 시리즈 목차

1. 서론 (지금 보는 글)
2. [정적홈페이지 시즌2 1편 인터뷰로 원하는 홈페이지 찾기](https://app.notion.com/p/42f091c284f68115b3d9c501075191ee)
3. [정적홈페이지 시즌2 2편 홍보형과 콘텐츠형 중 고르기](https://app.notion.com/p/42f091c284f68159988afd267b12131a)
4. [정적홈페이지 시즌2 3편 사이트맵과 문구와 로드맵 기획하기](https://app.notion.com/p/42f091c284f681e89bdee803f79a99ef)
5. [정적홈페이지 시즌2 4편 Hallmark로 디자인 방향 정하기](https://app.notion.com/p/42f091c284f681d982cbc1fc513647e5)
6. [정적홈페이지 시즌2 5편 Hugo와 Hairline으로 홈페이지 제작하기](https://app.notion.com/p/42f091c284f6814793ddfe16aadd4293)
7. [정적홈페이지 시즌2 6편 Hallmark 감사와 Unslop으로 완성도 높이기](https://app.notion.com/p/42f091c284f6811c99c1c99f450473ab)
8. [정적홈페이지 시즌2 7편 Netlify와 Cloudflare Pages로 배포하기](https://app.notion.com/p/42f091c284f681b9933fce9faeb02067)
9. [정적홈페이지 시즌2 8편 홈페이지 운영과 성공 기준 점검](https://app.notion.com/p/42f091c284f6813481f6c595781ec836)
10. [정적홈페이지 시즌2 부록 막혔을 때 쓰는 프롬프트와 주의사항](https://app.notion.com/p/42f091c284f681598ef9ced766d7be5b)

## 이 시리즈 사용법

코딩을 모르는 초보자가 Claude 같은 AI 에이전트와 대화하며 Hugo 홈페이지를 처음부터 끝까지 만드는 과정입니다. 단계마다 "무엇을 결정하는지, 어떤 도구가 돕는지, AI에게 뭐라고 말하면 되는지"를 적었습니다.

- **대상**: 홈페이지를 처음 만드는 개인, 소상공인, 단체, 교회 담당자
- **완성물**: 내 도메인으로 접속되고, 글을 마크다운 파일로 고치면 반영되는 Hugo 홈페이지
- **걸리는 시간**: 홍보형은 하루에서 이틀, 콘텐츠형은 3~5일 정도 (원고와 사진이 준비된 경우)
- **준비물**:
  - 컴퓨터(Mac 또는 Windows)와 Chrome 브라우저
  - Claude Code (또는 Codex, Cursor 등 스킬을 지원하는 AI 코딩 도구)
  - GitHub 계정, 배포용 Netlify 또는 Cloudflare 계정 (무료)
  - 도메인 (선택, 연 1~3만 원 수준)
  - 홈페이지에 들어갈 글과 사진 (가장 중요합니다)

### 누가 무엇을 돕나

| 도우미 | 한 줄 설명 | 주로 쓰는 단계 |
| --- | --- | --- |
| AI 에이전트 (Claude Code 등) | 인터뷰, 기획서 작성, 코드 작성, 설치와 배포를 대신 해 주는 동료 | 전 단계 |
| [Hugo](https://gohugo.io/) | 마크다운 글을 빠른 정적 홈페이지로 바꿔 주는 도구 | 5~8단계 |
| [Hallmark](https://github.com/nutlope/hallmark) | AI 티가 나지 않는 디자인 시안을 만들고 검사하는 스킬. 50개 테마 | 4단계 디자인, 6단계 감사 |
| [Hairline](https://github.com/lucasmarkes/hairline) | 마우스에 반응하는 선화 일러스트 33종과 새 그림을 만드는 스킬 | 5단계 제작 |
| [Unslop](https://github.com/heydamir/unslop) | AI스러운 화면을 간격부터 모션까지 9단계로 다듬는 스킬 | 6단계 완성 |

### 예제로 쓸 두 사람

단계마다 가상의 두 초보자를 따라갑니다. 자기 상황과 가까운 쪽을 참고하세요.

- **꽃집 사장 수진** (단순 홍보형): "동네 손님이 가게를 찾고 예약 전화를 걸게 하고 싶어요."
- **독서모임 리더 민호** (콘텐츠 업데이트형): "매달 모임 후기와 책 추천을 올리고 새 회원을 받고 싶어요."

### 도구 설치 (AI에게 맡겨도 됩니다)

**프롬프트 0. 작업 환경 준비**

```markdown
나는 코딩 초보야. Hugo로 홈페이지를 만들 거라 작업 환경을 준비하고 싶어.
내 컴퓨터에 아래가 설치돼 있는지 확인하고, 없는 것만 설치해 줘.
각 명령을 실행하기 전에 무엇을 하는 명령인지 한 줄로 설명해 줘.
- Git, Node.js 18 이상, Hugo 최신 표준판(standard)
- Hallmark 스킬: npx skills add nutlope/hallmark -g
- Hairline 스킬: npx skills add lucasmarkes/hairline
- Unslop 플러그인: claude plugin install unslop --marketplace heydamir/unslop
끝나면 버전을 표로 보여 줘.
```

Hugo는 Mac에서 `brew install hugo`, Windows에서 `winget install -e --id Hugo.Hugo`로 설치합니다. 예전 글에 나오는 "extended판"은 0.170 버전부터 표준판으로 합쳐졌습니다.

## 한눈에 보는 8단계

| 단계 | 하는 일 | 돕는 도구 | 남는 결과물 |
| --- | --- | --- | --- |
| 1. 인터뷰 | 목적, 방문자, 핵심 행동 정하기 | AI 에이전트 | `docs/brief.md` |
| 2. 유형 정하기 | 홍보형과 콘텐츠형 중 고르기, 웹 편집기 여부 | AI 에이전트 | `brief.md`의 유형 항목 |
| 3. 기획 | 사이트맵, 실제 문구, 작업 로드맵 | AI 에이전트 | `docs/plan.md`, `docs/copy.md`, `docs/roadmap.md` |
| 4. 디자인 방향 | 시안 3안 중 하나 고르고 기준 고정 | Hallmark | `design.md`, `design-drafts/` |
| 5. 제작 | 시안을 Hugo로 옮기고 그림, 폼, 웹 편집기 붙이기 | Hugo, Hairline | Hugo 프로젝트 |
| 6. 완성 | 구조 감사와 표면 다듬기, 출시 전 점검 | Hallmark 감사, Unslop | 감사 표, 개인정보처리방침 |
| 7. 배포 | 호스팅, 도메인, 검색 등록 | Netlify 또는 Cloudflare Pages | 내 주소로 열리는 사이트 |
| 8. 운영 | 내용 수정, 새 글, 분기 점검, 성공 기준 돌아보기 | 모든 도구 | `docs/audit-날짜.md`, `docs/review-날짜.md` |

1~3단계는 코드 없이 AI와 대화로 문서를 만드는 단계이고, 4단계부터 도구가 등장합니다. 각 단계는 다음 단계가 읽을 파일을 남기므로, 순서를 건너뛰지 않는 것이 중요합니다.

### 단계별 완료 조건

아래 파일이나 상태가 준비되면 다음 단계로 넘어갑니다. 수강생은 이 표로 자기가 어디까지 왔는지 스스로 확인할 수 있고, 3단계에서 만드는 작업 로드맵(3-3)의 뼈대가 됩니다.

| 단계 | 완료 조건 |
| --- | --- |
| 1. 인터뷰 | `docs/brief.md`가 있고, 핵심 행동이 하나로 적혀 있음 |
| 2. 유형 정하기 | `brief.md`에 "유형"(홍보형/콘텐츠형)과 웹 편집기 사용 여부가 적혀 있음 |
| 3. 기획 | `docs/plan.md`, `docs/copy.md`, `docs/roadmap.md`가 있고, [확인 필요]가 모두 채워짐 |
| 4. 디자인 방향 | `design.md`가 있고 시안 하나를 골랐음 |
| 5. 제작 | `hugo server`로 모든 페이지가 뜨고, 실제 휴대폰에서도 확인함 |
| 6. 완성 | 감사 표의 문제를 모두 처리하고 출시 전 점검(6-4)을 통과함 |
| 7. 배포 | 내 주소로 접속되고 HTTPS가 켜져 있으며, 폼이 실제로 도착함 |
| 8. 운영 | 운영 방법을 정했고, 3개월 뒤 성공 기준 점검(8-5) 날짜를 잡음 |

## 용어해설

| 용어 | 뜻 |
| --- | --- |
| 정적 홈페이지 | 미리 다 만들어 둔 페이지 파일을 그대로 보여 주는 홈페이지. 서버나 데이터베이스가 없어 빠르고 안전하며 무료 호스팅이 쉽습니다. |
| Hugo | 마크다운 글과 템플릿을 합쳐 정적 홈페이지 파일을 만들어 주는 정적 사이트 생성기(SSG). 빌드가 매우 빠릅니다. |
| 마크다운 | # 제목, - 목록처럼 간단한 기호로 서식을 적는 글쓰기 방식. 파일 확장자는 .md입니다. |
| AI 에이전트 | 대화로 지시하면 파일을 만들고 명령을 실행하는 등 실제 작업까지 해 주는 AI. Claude Code, Codex, Cursor 등이 있습니다. |
| 스킬 | AI 에이전트에 특정 작업 방법을 가르쳐 두는 설명서 묶음. Hallmark, Hairline이 스킬 형태로 설치됩니다. |
| 플러그인 | AI 에이전트에 스킬과 명령을 한꺼번에 추가하는 확장 기능. Unslop이 플러그인으로 설치됩니다. |
| GitHub | 코드와 파일의 변경 기록을 저장하는 온라인 저장소 서비스. 배포 서비스가 이곳의 파일을 가져가 사이트를 만듭니다. |
| Hugo 표준판과 extended판 | 예전에는 이미지 변환 등 기능이 더 있는 extended판을 따로 받아야 했지만 0.170 버전부터 표준판으로 합쳐졌습니다. |

## FAQ

**Q. 코딩을 전혀 몰라도 따라 할 수 있나요?**
A. 네. 이 시리즈는 AI에게 말할 프롬프트를 단계마다 제공합니다. 다만 AI가 보여 주는 결과를 읽고 맞는지 판단하는 것은 직접 해야 하므로, 각 단계의 완료 조건을 꼭 확인하세요.

**Q. Claude Code가 아니어도 되나요?**
A. 스킬을 지원하는 AI 코딩 도구(Codex, Cursor 등)라면 대부분 같은 흐름으로 진행할 수 있습니다. 설치 명령은 도구마다 조금 다를 수 있습니다.

**Q. 비용은 얼마나 드나요?**
A. Hugo, GitHub, Netlify나 Cloudflare Pages의 무료 플랜으로 0원에 시작할 수 있습니다. 내 도메인을 쓰려면 연 1~3만 원 정도가 듭니다. AI 도구 이용료는 별도입니다.

**Q. 8단계를 꼭 순서대로 해야 하나요?**
A. 네. 각 단계가 다음 단계가 읽을 파일(`brief.md`, `plan.md`, `design.md` 등)을 남기기 때문에, 건너뛰면 AI가 기준 없이 만들게 됩니다.

**Q. 왜 여러 도구 중 이 네 가지만 쓰나요?**
A. 초보자에게 비슷한 도구를 여러 개 고르게 하면 오히려 복잡해집니다. 이 시리즈는 Hugo + Hallmark + Hairline + Unslop 조합으로 고정해 한 가지 길을 끝까지 따라가게 했습니다.

## 출처

- [Hugo 공식 문서](https://gohugo.io/), [Windows 설치](https://gohugo.io/installation/windows/), [호스팅과 배포](https://gohugo.io/host-and-deploy/), [Cloudflare 배포](https://gohugo.io/host-and-deploy/host-on-cloudflare/)
- [Cloudflare Pages: Deploy a Hugo site](https://developers.cloudflare.com/pages/framework-guides/deploy-a-hugo-site/), [Netlify Forms 설정](https://docs.netlify.com/manage/forms/setup/), [Pages CMS 문서](https://pagescms.org/docs/)
- [Nutlope/hallmark](https://github.com/nutlope/hallmark)
- [lucasmarkes/hairline](https://github.com/lucasmarkes/hairline), [hairline-create 스킬](https://www.ui-skills.com/skills/lucasmarkes/hairline-create)
- [heydamir/unslop](https://github.com/heydamir/unslop)

## 썸네일 프롬프트 (1:1 일러스트)

```
Square 1:1 thumbnail, flat editorial illustration with thin hand-drawn ink outlines, warm off-white paper background (#F6F1E7) with subtle paper grain, limited muted palette: sage green #8FA98A, terracotta #D9825B, deep navy #2F3B52, soft butter yellow #F2D48A. Generous negative space, calm and friendly mood for beginners.
Layout: top third holds a small label "정적홈페이지 시즌2" and a rounded episode badge "서론", then the large bold Korean title "AI와 함께 만드는 첫 Hugo 홈페이지" in a clean modern sans-serif (Pretendard-like), high contrast and perfectly legible. Bottom two thirds show the scene below.
Recurring cast (keep identical across the series): a small round friendly AI helper robot with a speech-bubble shaped head; Sujin, a florist in a sage green apron; Minho, a book club leader with round glasses and a navy cardigan.
Scene: A winding path of eight stepping stones numbered 1 to 8 leading from a notebook labeled with a question mark to a small finished website on a laptop screen. The AI helper robot walks beside Sujin (holding a bouquet) and Minho (holding a book) at the start of the path. Tiny line icons along the path: a chat bubble, a sitemap, a color swatch, a code bracket, a sparkle brush, a rocket, a calendar.
Avoid: gradients, glow, neon, 3D render, photorealism, emoji, cluttered icons, extra or misspelled text.
```
