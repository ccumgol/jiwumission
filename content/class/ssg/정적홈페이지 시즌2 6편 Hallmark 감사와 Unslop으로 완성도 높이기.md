---
title: "정적홈페이지 시즌2 6편 Hallmark 감사와 Unslop으로 완성도 높이기"
date: "2026-12-07T04:57:00.000Z"
author: "Gihyun Park"
lastmod: "2026-12-07"
summary: "Hallmark 감사로 사이트 구조의 문제를 점검하고 Unslop으로 디자인을 다듬은 뒤, 출시 전 품질과 개인정보처리방침을 확인하는 방법을 안내합니다."
description: "Hallmark 감사로 사이트 구조의 문제를 점검하고 Unslop으로 디자인을 다듬은 뒤, 출시 전 품질과 개인정보처리방침을 확인하는 방법을 안내합니다."
tags: ["정적홈페이지 시즌2"]
image: "images/정적홈페이지-시즌2-6편-Hallmark-감사와-Unslop으로-완성도-높이기.webp"
comments: false
notion_url: "https://app.notion.com/p/2-6-Hallmark-Unslop-42f091c284f6811c99c1c99f450473ab"
notion_id: "42f091c2-84f6-811c-99c1-c99f450473ab"
categories: ["blog", "홈페이지"]
---

{{< youtube P6xa-DkXSuY >}}

> 🌱 **정적홈페이지 시즌2 · 6편** (전 10편: 서론, 1~8편, 부록)
돌아가는 사이트를 출시해도 되는 사이트로 만드는 단계. Hallmark 감사로 구조를, Unslop으로 표면을 다듬고 출시 전 점검과 개인정보처리방침을 준비한다

돌아가는 사이트를 "출시해도 되는 사이트"로 만드는 단계입니다. 두 도구는 잘 잡는 문제가 다르므로 순서대로 돌립니다.

- **Hallmark 감사**: 구조의 AI 티. 모든 제목 위의 작은 라벨, 제목 안 한 단어만 색칠, 페이지마다 붙는 이메일 구독, 첫 화면에 다 안 들어오는 히어로, 실제로 보내지도 않고 "감사합니다"만 띄우는 폼
- **Unslop**: 표면의 AI 티. 보라색 그라디언트, 글로우, 이모지 라벨, 과장된 문구, 들쭉날쭉한 간격. 간격 → 색 → 아이콘 → 문구 → 타이포 → 레이아웃 → 디테일 → 비주얼 → 모션 순서로 고칩니다.

**프롬프트 6-1. 구조 감사 (보고서만)**

```markdown
hugo server를 띄운 상태에서 /hallmark audit 으로 모든 페이지 유형(홈, 목록, 글 본문, 소개)을 검사해 줘.
데스크톱과 모바일(390px) 둘 다 확인하고, 문제를 심각도 순으로 표에 정리해 줘.
각 문제마다 고칠 파일 경로를 적고, 코드는 아직 고치지 마.
```

**프롬프트 6-2. 고치기**

```markdown
표의 문제를 고쳐 줘. 고치기 전에 sloplint --before로 링크와 폼을 기록하고,
끝나면 --kept로 빠진 게 없는지 확인해 줘.
```

**프롬프트 6-3. 마감 다듬기 (Unslop)**

```markdown
/unslop 홈 화면 (layouts/home.html과 partials/home/)
- 시각 방향은 design.md를 따르고 새 색이나 글꼴을 추가하지 말 것
- 문구는 존댓말로 통일하고, 과장된 표현은 구체적인 사실로
- 단계가 끝날 때마다 무엇을 바꿨는지 한 줄씩 알려 줘
```

나머지 페이지도 하나씩 같은 방식으로 돌립니다. Playwright와 ffmpeg가 있으면 `/unslop ... 스토리 영상도 만들어 줘`로 전후 비교 영상을 만들 수 있어 강의 자료로 좋습니다.

**프롬프트 6-4. 출시 전 점검**

```markdown
출시 전 점검을 해 줘. 문제는 표로 보여 주고, 내가 승인하면 고쳐 줘.
- Lighthouse(모바일) 성능, 접근성, SEO 각 90점 이상인지
- 모든 이미지의 대체 텍스트(alt), 제목 순서, 글자와 배경의 색 대비
- 이미지는 Hugo 이미지 처리로 WebP 변환과 크기 조절
- 한글 웹폰트는 font-display: swap과 필요한 굵기만
- 페이지별 title, description, 공유용 이미지(OG), 파비콘, 404 페이지
- 깨진 링크, [확인 필요]가 남아 있는 문구
- 폼을 실제로 제출해서 내게 도착하는지
- 폼으로 개인정보를 받는다면 개인정보처리방침 페이지가 있고 푸터에 연결돼 있는지
- 사진과 글꼴의 사용 조건(출처 표기 등)을 지켰는지
```

**프롬프트 6-5. 개인정보처리방침 페이지 (폼이 있는 경우)**

문의나 신청 폼으로 이름과 연락처를 받는다면, 무엇을 왜 얼마나 보관하는지 알리는 개인정보처리방침을 공개해야 합니다. 작은 가게나 모임이라도 마찬가지입니다.

```markdown
내 사이트의 폼을 기준으로 개인정보처리방침 페이지(content/privacy.md)를 만들어 줘.
- 실제 폼의 항목만 수집 항목으로 적고, 수집 목적, 보관 기간, 파기 방법, 문의처를 넣어
- 폼 데이터를 보관하는 서비스(예: Netlify)가 있으면 그 사실도 적어
- 방문 통계 도구를 쓴다면 그것도 포함
- 내가 확인해야 할 부분(책임자 이름, 연락처, 보관 기간)은 [확인 필요]로 비워 둬
- 푸터와 폼의 동의 체크박스 옆에 이 페이지 링크를 달아 줘
작성한 뒤 개인정보보호위원회의 처리방침 작성 안내와 비교해서 빠진 항목이 있는지 알려 줘.
```

AI가 쓴 방침은 초안입니다. 수집 항목이 많거나 민감한 정보를 받는다면 전문가의 확인을 받으세요.

## 용어해설

| 용어 | 뜻 |
| --- | --- |
| 감사(audit) | 사이트를 검사해 문제를 심각도 순으로 표로 정리하는 작업. 이 단계에서는 보고서를 먼저 받고 나중에 고칩니다. |
| AI 티 (slop) | 보라색 그라디언트, 글로우, 이모지 라벨, 과장된 문구처럼 AI가 만든 화면에 흔히 보이는 특징. |
| Unslop | 간격, 색, 아이콘, 문구, 타이포, 레이아웃, 디테일, 비주얼, 모션 순서로 AI 티를 다듬는 스킬. |
| sloplint | Hallmark에 포함된 검사 도구. --before로 링크와 폼을 기록하고 --kept로 수정 후 빠진 것이 없는지 확인합니다. |
| Lighthouse | 크롬에 들어 있는 사이트 품질 측정 도구. 성능, 접근성, SEO를 점수로 보여 줍니다. |
| 대체 텍스트(alt) | 이미지를 볼 수 없는 사람과 검색엔진을 위해 이미지마다 붙이는 설명. |
| OG 이미지 | 카카오톡이나 SNS에 링크를 공유할 때 미리보기로 뜨는 이미지. |
| 개인정보처리방침 | 무엇을 왜 얼마나 보관하는지 알리는 공개 문서. 폼으로 이름과 연락처를 받으면 필요합니다. |

## FAQ

**Q. Hallmark 감사와 Unslop은 무엇이 다른가요?**
A. Hallmark 감사는 구조의 AI 티(제목 위 작은 라벨, 실제로 보내지 않는 폼 등)를, Unslop은 표면의 AI 티(색, 간격, 문구 등)를 잘 잡습니다. 감사 먼저, Unslop 나중 순서로 돌립니다.

**Q. 감사 결과를 바로 고치게 하면 안 되나요?**
A. 보고서를 먼저 보고 사람이 우선순위를 정해야 불필요한 변경이 줄어듭니다. 프롬프트 6-1은 일부러 '코드는 아직 고치지 마'라고 적었습니다.

**Q. Lighthouse 90점을 꼭 넘어야 하나요?**
A. 절대 기준은 아니지만 성능, 접근성, SEO가 90점 이상이면 초보자 사이트로는 충분히 좋은 상태입니다. 낮다면 이미지 용량과 웹폰트부터 확인하세요.

**Q. 작은 가게도 개인정보처리방침이 필요한가요?**
A. 폼으로 이름과 연락처를 받는다면 규모와 상관없이 공개하는 것이 원칙입니다. AI가 쓴 방침은 초안이므로 민감한 정보를 받는다면 전문가 확인을 받으세요.

---

이전 글: [정적홈페이지 시즌2 5편 Hugo와 Hairline으로 홈페이지 제작하기](https://app.notion.com/p/42f091c284f6814793ddfe16aadd4293)
다음 글: [정적홈페이지 시즌2 7편 Netlify와 Cloudflare Pages로 배포하기](https://app.notion.com/p/42f091c284f681b9933fce9faeb02067)
시리즈 처음: [정적홈페이지 시즌2 서론 AI와 함께 만드는 첫 Hugo 홈페이지](https://app.notion.com/p/42f091c284f68117af94fc0776d9f8ff)

## 썸네일 프롬프트 (1:1 일러스트)

```
Square 1:1 thumbnail, flat editorial illustration with thin hand-drawn ink outlines, warm off-white paper background (#F6F1E7) with subtle paper grain, limited muted palette: sage green #8FA98A, terracotta #D9825B, deep navy #2F3B52, soft butter yellow #F2D48A. Generous negative space, calm and friendly mood for beginners.
Layout: top third holds a small label "정적홈페이지 시즌2" and a rounded episode badge "6편", then the large bold Korean title "Hallmark 감사와 Unslop으로 완성하기" in a clean modern sans-serif (Pretendard-like), high contrast and perfectly legible. Bottom two thirds show the scene below.
Recurring cast (keep identical across the series): a small round friendly AI helper robot with a speech-bubble shaped head; Sujin, a florist in a sage green apron; Minho, a book club leader with round glasses and a navy cardigan.
Scene: The AI helper robot inspects a large website page with a magnifying glass, marking small issues with tiny check and cross marks on a clipboard table. Next to it, a second panel shows the same page being tidied with a fine brush, spacing lines and alignment guides drawn in thin navy lines. A small shield-shaped document labeled privacy sits at the bottom corner.
Avoid: gradients, glow, neon, 3D render, photorealism, emoji, cluttered icons, extra or misspelled text.
```
