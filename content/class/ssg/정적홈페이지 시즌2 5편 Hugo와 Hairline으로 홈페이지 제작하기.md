---
title: "정적홈페이지 시즌2 5편 Hugo와 Hairline으로 홈페이지 제작하기"
date: "2026-12-07T04:54:00.000Z"
author: "Gihyun Park"
lastmod: "2026-12-07"
summary: "이 글은 Hugo와 Hairline으로 정적 홈페이지를 제작하고 Netlify 문의 폼과 Pages CMS를 설정한 뒤 실제 휴대폰에서 확인하는 방법을 안내합니다."
description: "이 글은 Hugo와 Hairline으로 정적 홈페이지를 제작하고 Netlify 문의 폼과 Pages CMS를 설정한 뒤 실제 휴대폰에서 확인하는 방법을 안내합니다."
tags: ["정적홈페이지 시즌2"]
image: "images/정적홈페이지-시즌2-5편-Hugo와-Hairline으로-홈페이지-제작하기.webp"
comments: false
notion_url: "https://app.notion.com/p/2-5-Hugo-Hairline-42f091c284f6814793ddfe16aadd4293"
notion_id: "42f091c2-84f6-8147-93dd-fe16aadd4293"
categories: ["blog", "홈페이지"]
---

{{< youtube A9MBlotf46A >}}

> 🌱 **정적홈페이지 시즌2 · 5편** (전 10편: 서론, 1~8편, 부록)
고른 시안을 Hugo 템플릿으로 옮기고 Hairline 선화, 문의 폼(Netlify Forms), 웹 편집기(Pages CMS)를 붙인 뒤 실제 휴대폰으로 확인하는 단계

제작은 "골라 둔 시안을 Hugo 템플릿으로 옮기고, 문구를 마크다운 파일로 넣고, Hairline 그림을 얹는" 작업입니다. 외부 Hugo 테마를 받지 않고 시안으로 직접 만드는 이유는, 테마를 쓰면 디자인이 테마에 끌려가고 나중에 고치기 어렵기 때문입니다.

## 5-1. 프로젝트 만들기

**프롬프트 5-1. Hugo 프로젝트와 작업 규칙**

```markdown
이 폴더에 Hugo 프로젝트를 만들어 줘. 외부 테마는 쓰지 않고 layouts/를 직접 만들 거야.
- git 저장소로 초기화하고 public/과 resources/는 .gitignore에 넣어
- hugo.toml에 사이트 이름, 언어(ko), 메뉴(docs/plan.md 기준) 설정
- CLAUDE.md를 만들고 아래 규칙을 적어 줘
  1. 색, 글꼴, 간격은 design.md의 CSS 변수만 쓴다
  2. 문구는 content/와 data/에 두고 템플릿에 직접 쓰지 않는다
  3. 작업이 끝나면 hugo --gc --minify로 빌드 오류가 없는지 확인한다
  4. 단계가 끝날 때마다 git commit을 한다
  5. 작업을 마치면 docs/roadmap.md의 체크박스와 "현재 단계"를 갱신한다
```

## 5-2. 시안을 템플릿으로 옮기기

**프롬프트 5-2. 공통 틀과 홈 화면**

```markdown
design-drafts/의 선택한 시안을 Hugo 템플릿으로 옮겨 줘.
1. design.md의 변수를 assets/css/tokens.css로, 나머지 스타일을 assets/css/main.css로 만들고
   Hugo Pipes(resources.Get, minify, fingerprint)로 불러와
2. layouts/baseof.html, partials/header.html, partials/footer.html로 공통 틀을 만들어
3. 홈 화면 섹션은 partials/home/ 아래에 하나씩 나눠
4. 문구는 docs/copy.md에서 가져와 content/_index.md의 front matter와 data/ 파일에 넣어.
   나중에 내가 그 파일만 고치면 화면이 바뀌게
끝나면 hugo server를 띄우고 시안과 나란히 캡처해서 달라진 곳을 표로 알려 줘.
```

**프롬프트 5-3. 콘텐츠형 추가 작업**

```markdown
이 사이트는 콘텐츠가 계속 늘어나는 유형이야. 아래를 만들어 줘.
- content/reviews/(모임 후기)와 content/books/(책 추천) 섹션, 각각 목록과 본문 템플릿
- 분류(categories)와 태그(tags), 이전/다음 글, 대표 이미지, RSS
- archetypes/에 글 종류별 기본 틀 (제목, 날짜, 요약, 분류, 태그, 대표 이미지, 이미지 설명)
- docs/copy.md의 후기 3편을 실제 글로 넣고, 홈 화면에 최신 글 3개가 자동으로 나오게
- 글이 20편을 넘으면 페이지가 나뉘도록(pagination)
```

## 5-3. Hairline 그림 넣기

Hairline은 React 없이 함수형으로도 쓸 수 있어 Hugo와 잘 맞습니다. `npm i @lucasmarkes/hairline` 후 Hugo의 `js.Build`로 묶어 씁니다. 모든 섹션에 넣으면 산만해지므로 히어로 1개와 핵심 섹션 1~2개에만 씁니다.

**프롬프트 5-4. Hairline 연결**

```markdown
@lucasmarkes/hairline을 설치하고 Hugo에서 쓸 수 있게 해 줘.
- assets/js/hairline.js에서 data-hairline 속성이 있는 요소를 찾아 그림을 붙여
- Hugo js.Build로 묶고, 그림이 있는 페이지에서만 스크립트를 불러와
- 마크다운에서 `{{</* hairline figure="terrain" label="..." */>}}` 처럼 쓰는 숏코드도 만들어
- 색은 tokens.css 변수를 따르게
- 움직임 줄이기(prefers-reduced-motion) 설정이면 멈추고, 그림마다 스크린리더용 설명을 달아
기본 그림 33종 중 내 사이트 내용에 어울리는 것 3개를 추천해 줘.
```

**프롬프트 5-5. 나만의 그림 만들기 (hairline-create)**

```markdown
hairline-create 스킬로 히어로에 넣을 그림 컨셉을 2개 제안해 줘.
주제는 "유리병에 담긴 꽃다발"이고, 마우스를 올리면 꽃잎이 흔들리는 느낌이면 좋겠어.
각 안마다 무엇이 반응하는지 적어 주고, 고르면 HTML로 만들어서 확인시켜 줘.
```

로고가 SVG 파일로 있다면 `hairline-adopt` 스킬로 로고를 선화 그림으로 바꿀 수도 있습니다.

## 5-4. 정적 사이트에 없는 기능 붙이기

**프롬프트 5-6. 폼, 지도, 검색**

```markdown
docs/brief.md의 필수 기능을 정적 사이트에서 구현해 줘. 서버는 없어.
- 문의·신청 폼: 배포할 곳(Netlify나 Cloudflare)에서 무료로 쓸 수 있는 방법, 제출하면 실제로 내게 전달되는지까지
- 지도: 외부 지도 링크 버튼 또는 가벼운 삽입 방식 중 더 빠른 쪽
- 검색(콘텐츠형만): 빌드 때 색인을 만드는 정적 검색 도구
각 방법의 무료 한도와 개인정보 주의점도 알려 줘.
```

## 5-5. 문의·신청 폼 넣기 (Netlify Forms)

Hugo 사이트는 서버가 없어서 폼을 제출해도 받아 줄 곳이 없습니다. Netlify에 배포하면 **Netlify Forms**가 그 역할을 대신합니다. 폼 태그에 속성 하나만 더하면, 배포할 때 Netlify가 폼을 찾아 제출 내용을 모아 주고 메일로 알려 줍니다.

**작동 방식**

1. Hugo 템플릿의 `<form>`에 `name="예약문의"`(폼마다 다른 이름), `method="POST"`, `data-netlify="true"`를 넣습니다.
2. 스팸을 막기 위해 사람 눈에 안 보이는 함정 칸(`netlify-honeypot`)을 둡니다.
3. `action="/thanks/"`처럼 제출 후 보여 줄 감사 페이지를 지정합니다. 없으면 Netlify의 기본 안내 화면이 나옵니다.
4. Netlify 관리 화면 **Forms**에서 **Enable form detection**을 켭니다. 켠 뒤 다음 배포부터 폼을 인식합니다.
5. **Forms > Submission notifications**에서 알림 받을 이메일을 등록합니다.

**프롬프트 5-7. Netlify 폼 만들기**

```markdown
홈 화면 아래쪽에 꽃 예약 문의 폼을 넣어 줘. Netlify Forms로 받을 거야.
- docs.netlify.com의 Forms 설정 최신 문서를 먼저 읽고 그대로 만들어 줘
- 항목: 이름, 연락처, 픽업 희망일, 예산(선택지), 요청 사항
- 폼 이름은 "예약문의", data-netlify="true"와 함정 칸(netlify-honeypot)을 넣어
- 개인정보 수집 동의 체크박스와 보관 기간 안내 문구, 개인정보처리방침 페이지 링크를 넣어
- 제출하면 /thanks/ 페이지로 가고, 그 페이지에는 "언제까지 연락드린다"는 안내와 전화번호를
- 디자인은 design.md를 따르고, 라벨과 오류 메시지가 스크린리더로도 읽히게
배포한 뒤에 Netlify 화면에서 내가 켜야 할 설정(폼 감지, 이메일 알림)을 순서대로 알려 줘.
```

**폼 활용법**

- **알림**: 이메일 알림을 켜 두면 제출될 때마다 메일이 옵니다. HTTP 알림(웹훅)을 쓰면 슬랙, 구글 시트 같은 다른 서비스로 넘길 수도 있습니다.
- **모아보기**: Netlify **Forms** 화면에 제출 내역이 쌓이고, CSV로 내려받아 엑셀에서 정리할 수 있습니다.
- **용도별로 나누기**: 폼 이름을 다르게 하면(예약문의, 단체주문) 따로 모입니다. 독서모임이라면 "참여신청" 폼을 만들면 됩니다.
- **스팸 관리**: 스팸으로 분류된 제출은 따로 모이므로 가끔 확인합니다.
- **개인정보**: 필요한 항목만 받고, 처리가 끝난 내역은 주기적으로 지웁니다.
- **한도**: 무료 플랜의 월 제출 한도는 요금제에 따라 바뀌므로 Netlify 요금 페이지에서 확인합니다.

Cloudflare Pages에는 이런 내장 폼이 없습니다. Cloudflare로 배포한다면 Formspree, Tally, 구글 폼 같은 외부 폼 서비스를 연결하거나, Pages Functions로 직접 받는 방법을 AI에게 비교해 달라고 하세요.

## 5-6. 웹 편집기(CMS) 준비 (콘텐츠형, 여러 명이 글을 쓸 때)

웹 편집기는 코드를 모르는 사람도 브라우저에서 글을 쓰고 사진을 올리게 해 주는 도구입니다. Hugo 같은 정적 사이트에서는 **Git 기반 CMS**를 씁니다. 편집기에서 저장하면 GitHub에 마크다운 파일이 저장되고, 호스팅이 자동으로 다시 빌드해서 사이트에 반영됩니다. 별도 서버나 데이터베이스가 필요 없습니다.

여러 단계에 걸쳐 준비해야 제대로 동작합니다.

| 단계 | 할 일 |
| --- | --- |
| 2단계 유형 정하기 | 글 쓰는 사람이 여러 명이면 웹 편집기를 붙이기로 결정 |
| 3단계 기획 | 글 종류별 항목(제목, 날짜, 분류, 태그, 요약, 대표 이미지)을 확정. 이것이 편집기의 입력 칸이 됩니다 |
| 5단계 제작 | 편집기 설정 파일을 만들고 archetypes와 항목을 맞춤 (아래 프롬프트 5-8) |
| 7단계 배포 | GitHub에 올린 뒤 편집기를 저장소에 연결하고 운영진을 초대 |
| 8단계 운영 | 운영진이 편집기에서 글을 쓰고, 관리자는 가끔 검토 |

초보자에게는 [Pages CMS](https://pagescms.org/)를 권합니다. GitHub로 로그인하고, 저장소에 `.pages.yml` 설정 파일 하나만 두면 되며, 다른 사람을 이메일로 초대할 수 있고, 호스팅판은 무료입니다. Decap CMS나 Sveltia CMS도 있지만 로그인(인증) 설정이 더 필요합니다.

**프롬프트 5-8. 웹 편집기 설정 파일 만들기**

```markdown
운영진 3명이 코드 없이 브라우저에서 글을 쓸 수 있게 Pages CMS를 준비해 줘.
- pagescms.org의 최신 문서를 읽고 저장소에 .pages.yml을 만들어
- 편집 대상: content/reviews/(모임 후기), content/books/(책 추천)
- 입력 칸은 archetypes/의 front matter와 똑같이 (제목, 날짜, 요약, 분류, 태그, 대표 이미지, 이미지 설명)
- 분류는 정해진 목록에서 고르게 하고, 제목과 날짜는 필수로
- 사진은 static/images/ 아래에 올라가게
- 첫 화면에서 홈 문구(content/_index.md)는 관리자만 고치도록 목록에서 빼줘
설정이 끝나면 로컬에서 hugo server로 기존 글이 깨지지 않는지 확인해 줘.
```

편집기 연결과 운영진 초대는 GitHub에 올린 뒤(7단계, 프롬프트 7-4)에 합니다.

## 5-7. 실제 휴대폰으로 확인하기

브라우저의 모바일 보기와 실제 휴대폰 화면은 글꼴 크기, 터치 버튼, 주소창 높이 등에서 꽤 다릅니다. 방문자 대부분이 휴대폰으로 들어오므로 배포 전에 꼭 직접 확인합니다.

**프롬프트 5-9. 내 휴대폰에서 보기**

```markdown
내 휴대폰으로 로컬 사이트를 확인하고 싶어. 휴대폰과 컴퓨터는 같은 와이파이에 연결돼 있어.
- 휴대폰에서도 열리도록 hugo server를 띄우고, 휴대폰 브라우저에 입력할 주소를 알려 줘
- 안 열리면 방화벽 등 확인할 것을 쉬운 말로
- 휴대폰에서 확인할 목록도 만들어 줘: 글자 크기, 버튼 누르기 쉬운지, 전화 버튼이 바로 걸리는지,
  메뉴 열고 닫기, 사진과 Hairline 그림 크기, 가로 화면
내가 발견한 문제를 말하면 고쳐 줘.
```

## 용어해설

| 용어 | 뜻 |
| --- | --- |
| 템플릿(layouts) | 글 내용을 어떤 모양으로 보여 줄지 정한 틀. baseof.html이 모든 페이지의 공통 틀입니다. |
| partial | 머리글, 바닥글처럼 여러 페이지에서 재사용하는 템플릿 조각. |
| Hugo 테마 | 남이 만든 템플릿 묶음. 이 시리즈는 외부 테마 대신 Hallmark 시안으로 layouts/를 직접 만듭니다. |
| Hugo Pipes | CSS와 JS 파일을 줄이고(minify) 이름에 지문(fingerprint)을 붙이는 Hugo 내장 처리 기능. |
| archetype | 새 글을 만들 때 자동으로 채워지는 front matter 기본 틀. |
| 숏코드(shortcode) | 마크다운 안에서 `{{</* 이름 */>}}` 형태로 쓰는 작은 부품. Hairline 그림을 글에 넣을 때 씁니다. |
| Hairline | 마우스에 반응하는 선화 일러스트 33종과 새 그림을 만드는 스킬. React 없이도 쓸 수 있습니다. |
| Netlify Forms | Netlify에 배포한 사이트의 폼 제출을 대신 받아 모아 주고 메일로 알려 주는 기능. |
| 허니팟(honeypot) | 사람 눈에는 안 보이고 스팸 로봇만 채우는 함정 칸. 스팸 제출을 걸러 냅니다. |
| Pages CMS | GitHub로 로그인해 브라우저에서 Hugo 글을 쓰게 해 주는 무료 Git 기반 웹 편집기. .pages.yml 하나로 설정합니다. |
| hugo server | 내 컴퓨터에서 사이트를 미리 띄워 보는 명령. 파일을 고치면 화면이 바로 바뀝니다. |

## FAQ

**Q. Hugo 테마는 따로 고르지 않아도 되나요?**
A. 네. 4편에서 고른 Hallmark 시안이 테마 역할을 합니다. 기성 테마를 쓰면 처음엔 빠르지만 디자인이 테마에 끌려가고, 테마 업데이트 때 사이트가 깨지거나 고치기 어려워집니다. 시안을 layouts/로 직접 옮기면 `design.md` 기준대로 끝까지 관리할 수 있습니다.

**Q. 그래도 기성 테마로 빨리 시작하고 싶다면요?**
A. 가능은 합니다. 다만 테마마다 폴더 구조와 설정 방식이 달라 이 시리즈의 프롬프트를 그대로 쓰기 어렵고, Hallmark와 Unslop이 고친 내용이 테마 업데이트로 덮일 수 있습니다. 초보자에게는 시안을 옮기는 방식을 권합니다.

**Q. 시안과 Hugo 결과 화면이 다르게 보여요.**
A. 가장 흔한 문제입니다. 프롬프트 5-2처럼 hugo server 화면과 시안을 나란히 캡처해 달라진 곳을 표로 받으면 빨리 찾습니다.

**Q. Hairline 그림은 몇 개까지 넣어도 되나요?**
A. 히어로 1개와 핵심 섹션 1~2개를 권합니다. 콘텐츠형이라면 글 본문에는 넣지 않습니다.

**Q. Cloudflare Pages로 배포하면 폼은 어떻게 하나요?**
A. Cloudflare Pages에는 내장 폼이 없습니다. Formspree, Tally, 구글 폼 같은 외부 폼 서비스나 Pages Functions 중에서 AI에게 비교를 맡기세요.

**Q. 웹 편집기는 언제 연결하나요?**
A. 설정 파일(.pages.yml)은 5편에서 만들고, 실제 연결과 운영진 초대는 GitHub에 올린 뒤 7편의 프롬프트 7-4에서 합니다.

---

이전 글: [정적홈페이지 시즌2 4편 Hallmark로 디자인 방향 정하기](https://app.notion.com/p/42f091c284f681d982cbc1fc513647e5)
다음 글: [정적홈페이지 시즌2 6편 Hallmark 감사와 Unslop으로 완성도 높이기](https://app.notion.com/p/42f091c284f6811c99c1c99f450473ab)
시리즈 처음: [정적홈페이지 시즌2 서론 AI와 함께 만드는 첫 Hugo 홈페이지](https://app.notion.com/p/42f091c284f68117af94fc0776d9f8ff)

## 썸네일 프롬프트 (1:1 일러스트)

```
Square 1:1 thumbnail, flat editorial illustration with thin hand-drawn ink outlines, warm off-white paper background (#F6F1E7) with subtle paper grain, limited muted palette: sage green #8FA98A, terracotta #D9825B, deep navy #2F3B52, soft butter yellow #F2D48A. Generous negative space, calm and friendly mood for beginners.
Layout: top third holds a small label "정적홈페이지 시즌2" and a rounded episode badge "5편", then the large bold Korean title "Hugo와 Hairline으로 제작하기" in a clean modern sans-serif (Pretendard-like), high contrast and perfectly legible. Bottom two thirds show the scene below.
Recurring cast (keep identical across the series): a small round friendly AI helper robot with a speech-bubble shaped head; Sujin, a florist in a sage green apron; Minho, a book club leader with round glasses and a navy cardigan.
Scene: A cozy workbench where the AI helper robot assembles a website like building blocks: a header block, content blocks and a footer block snapping together on a laptop screen. A delicate line-art illustration of a flower bouquet in a glass jar rises from the screen with a few petals gently moving. Beside the laptop: a small paper form with checkboxes and a smartphone showing the same site.
Avoid: gradients, glow, neon, 3D render, photorealism, emoji, cluttered icons, extra or misspelled text.
```
