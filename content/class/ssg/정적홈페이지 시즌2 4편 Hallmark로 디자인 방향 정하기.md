---
title: "정적홈페이지 시즌2 4편 Hallmark로 디자인 방향 정하기"
date: "2026-12-07T04:52:00.000Z"
author: "Gihyun Park"
lastmod: "2026-12-07"
summary: "Hallmark로 디자인 시안 세 가지를 비교·선택하고 색상, 글꼴, 간격 등의 기준을 design.md에 정리해 이후 페이지의 디자인을 일관되게 유지하는 단계입니다."
description: "Hallmark로 디자인 시안 세 가지를 비교·선택하고 색상, 글꼴, 간격 등의 기준을 design.md에 정리해 이후 페이지의 디자인을 일관되게 유지하는 단계입니다."
tags: ["정적홈페이지 시즌2"]
image: "images/정적홈페이지-시즌2-4편-Hallmark로-디자인-방향-정하기.webp"
comments: false
notion_url: "https://app.notion.com/p/2-4-Hallmark-42f091c284f681d982cbc1fc513647e5"
notion_id: "42f091c2-84f6-81d9-82cb-c1fc513647e5"
categories: ["blog", "홈페이지"]
---

{{< youtube NQqF0sfd_jU >}}

> 🌱 **정적홈페이지 시즌2 · 4편** (전 10편: 서론, 1~8편, 부록)
Hallmark 스킬로 50개 테마 중 3개 시안을 받아 고르고, 색과 글꼴과 간격을 `design.md` 디자인 기준서로 고정하는 단계

Hallmark는 50개 테마(종이 질감, 타이포, 색의 조합) 중 요청에 맞는 3개를 골라 실제 페이지 시안을 만들어 줍니다. 방문자의 핵심 행동(예약, 신청)을 중심으로 화면을 짜고, "AI가 만든 티"를 스스로 검사하는 것이 특징입니다. 시안은 독립된 HTML과 CSS로 나오며, 5단계에서 Hugo로 옮깁니다.

이 단계의 결과물은 **`design.md`****(디자인 기준서)** 하나입니다. 이 파일이 있어야 이후 AI가 페이지마다 다른 색과 글꼴을 쓰는 일을 막을 수 있습니다.

**프롬프트 4-1. 테마 3안 받기**

```markdown
/hallmark docs/brief.md와 docs/plan.md, docs/copy.md를 바탕으로 홈 화면 시안을 만들어 줘.
- 핵심 행동: 꽃 예약 전화 (brief.md 참고)
- 느낌: 따뜻하고 신선하고 정갈하게. 화려한 그라디언트는 피함
- 한국어 본문 기준. 글꼴은 무료 한글 웹폰트(예: Pretendard, 나눔명조)에서
- 문구는 docs/copy.md 그대로 쓰고 없는 내용은 만들지 말 것
- 시안은 design-drafts/ 폴더에 저장하고, 세 안을 나란히 비교할 수 있게 스크린샷도 만들어 줘
```

**프롬프트 4-2. 고르고 기준 고정하기**

```markdown
2번 시안으로 갈게. 다만 제목 글꼴은 1번 시안 것이 좋아.
이 결정을 design.md에 고정해 줘.
- 색(배경, 글자, 포인트, 구분선), 글꼴, 글자 크기 단계, 간격 단위, 모서리 둥글기
- 각 값에 CSS 변수 이름(--color-ink, --space-4 등)
- 하지 말아야 할 것 목록 (예: 그림자 남발, 이모지 아이콘)
```

**콘텐츠형이라면 추가로**

```markdown
/hallmark 같은 테마로 "모임 후기 목록"과 "후기 글 한 편" 화면 시안도 만들어 줘.
본문은 한 줄 40자 안팎, 줄 간격은 넓게, 긴 글도 편하게 읽히는 것이 기준이야.
예시 글은 docs/copy.md의 첫 후기를 써 줘.
```

강의에서는 같은 `brief.md`로 수강생마다 다른 테마를 고르게 하면, 같은 내용이 디자인에 따라 얼마나 다르게 보이는지 비교해 볼 수 있습니다. Hallmark에 테마 없이 처음부터 디자인하게 하려면 프롬프트에 "custom"이라고 적습니다.

## 용어해설

| 용어 | 뜻 |
| --- | --- |
| Hallmark | AI 티가 나지 않는 디자인 시안을 만들고 검사하는 스킬. 50개 테마(종이 질감, 타이포, 색의 조합)를 갖고 있습니다. |
| 시안 | 실제 문구를 넣어 만든 디자인 예시 화면. 이 시리즈에서는 독립된 HTML과 CSS 파일로 나옵니다. |
| `design.md` (디자인 기준서) | 고른 시안의 색, 글꼴, 글자 크기, 간격, 모서리 둥글기와 하지 말아야 할 것을 적은 파일. |
| CSS 변수 | --color-ink처럼 이름을 붙여 둔 색이나 크기 값. 한 곳만 바꾸면 사이트 전체에 반영됩니다. |
| 웹폰트 | 방문자 컴퓨터에 없어도 인터넷에서 받아 보여 주는 글꼴. 예: Pretendard, 나눔명조. |
| custom | Hallmark에 기존 테마 없이 처음부터 디자인하게 할 때 프롬프트에 적는 말. |

## FAQ

**Q. 시안 세 개가 다 마음에 안 들면요?**
A. 느낌 형용사나 참고 사이트를 바꿔서 다시 요청하거나, 프롬프트에 'custom'을 적어 테마 없이 처음부터 만들게 하세요.

**Q. 시안 두 개의 장점을 섞어도 되나요?**
A. 됩니다. 프롬프트 4-2처럼 '2번 시안으로 가되 제목 글꼴은 1번 것'처럼 구체적으로 말하고 결과를 `design.md`에 고정하면 됩니다.

**Q. **[**design.md**](http://design.md/)**를 꼭 만들어야 하나요?**
A. 네. 이 파일이 없으면 AI가 페이지마다 다른 색과 글꼴을 쓰기 쉽습니다. 이후 제작, 완성, 운영 단계가 모두 이 파일을 기준으로 삼습니다.

**Q. 콘텐츠형은 무엇을 더 봐야 하나요?**
A. 홈 화면보다 글 목록과 글 본문 화면이 더 중요합니다. 한 줄 40자 안팎, 넓은 줄 간격처럼 긴 글이 편하게 읽히는지를 기준으로 고르세요.

---

이전 글: [정적홈페이지 시즌2 3편 사이트맵과 문구와 로드맵 기획하기](https://app.notion.com/p/42f091c284f681e89bdee803f79a99ef)
다음 글: [정적홈페이지 시즌2 5편 Hugo와 Hairline으로 홈페이지 제작하기](https://app.notion.com/p/42f091c284f6814793ddfe16aadd4293)
시리즈 처음: [정적홈페이지 시즌2 서론 AI와 함께 만드는 첫 Hugo 홈페이지](https://app.notion.com/p/42f091c284f68117af94fc0776d9f8ff)

## 썸네일 프롬프트 (1:1 일러스트)

```
Square 1:1 thumbnail, flat editorial illustration with thin hand-drawn ink outlines, warm off-white paper background (#F6F1E7) with subtle paper grain, limited muted palette: sage green #8FA98A, terracotta #D9825B, deep navy #2F3B52, soft butter yellow #F2D48A. Generous negative space, calm and friendly mood for beginners.
Layout: top third holds a small label "정적홈페이지 시즌2" and a rounded episode badge "4편", then the large bold Korean title "Hallmark로 디자인 방향 정하기" in a clean modern sans-serif (Pretendard-like), high contrast and perfectly legible. Bottom two thirds show the scene below.
Recurring cast (keep identical across the series): a small round friendly AI helper robot with a speech-bubble shaped head; Sujin, a florist in a sage green apron; Minho, a book club leader with round glasses and a navy cardigan.
Scene: Three website mockup cards displayed side by side on easels like a small gallery, each with a different paper texture and typography style. Sujin points at the middle one. The AI helper robot holds a color swatch fan in sage, terracotta and navy, and a small booklet labeled design.md lies open on a stool.
Avoid: gradients, glow, neon, 3D render, photorealism, emoji, cluttered icons, extra or misspelled text.
```
