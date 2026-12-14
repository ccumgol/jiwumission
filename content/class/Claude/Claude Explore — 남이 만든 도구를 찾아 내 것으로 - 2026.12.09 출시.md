---
title: "Claude Explore — 남이 만든 도구를 찾아 내 것으로 - 2026.12.09 출시"
date: "2026-12-13T06:17:00.000Z"
author: "Gihyun Park"
lastmod: "2026-12-14"
summary: "Claude Explore는 다른 사람들이 만든 아티팩트를 찾아 사용하고, 내 사본으로 만들어 말로 수정하거나 조직에 공유할 수 있는 기능이며, 공유 전에는 저장된 데이터와 권한을 확인해야 합니다."
description: "Claude Explore는 다른 사람들이 만든 아티팩트를 찾아 사용하고, 내 사본으로 만들어 말로 수정하거나 조직에 공유할 수 있는 기능이며, 공유 전에는 저장된 데이터와 권한을 확인해야 합니다."
tags: ["잎새 61호"]
image: "images/Claude-Explore-—-남이-만든-도구를-찾아-내-것으로---2026.12.09-출시.webp"
comments: false
notion_url: "https://app.notion.com/p/Claude-Explore-2026-12-09-435091c284f681149da3cb079b9ad993"
notion_id: "435091c2-84f6-8114-9da3-cb079b9ad993"
categories: ["blog", "Claude"]
참고내용: "처음 만나는 Claude · 새 기능 · 영상 https://youtu.be/P4CLCETMRV0"
---

{{< youtube P4CLCETMRV0 >}}

> **처음 만나는 Claude · 새 기능** · 2026년 12월 13일 기준
> 난이도: 초급 · 읽는 시간: 약 12분
> 이 글의 질문: 누군가 이미 만들어 둔 계산기나 대시보드가 있다면, 처음부터 다시 만들 필요가 있을까요?

> **한 줄 요약**
> Explore(익스플로어, 탐색)는 사람들이 Claude로 만든 **아티팩트**(대시보드, 계산기, 할 일 관리 같은 작은 도구)를 모아 보여 주는 페이지예요. 마음에 드는 것을 열어 써 보고, **Make your own**을 눌러 내 사본을 만든 뒤 Claude에게 말로 고쳐 달라고 하면 돼요. 2026년 12월 9일 웹과 데스크톱 앱에 베타로 나왔어요.

## 1. Explore란?

**아티팩트**는 Claude가 대화 중에 만들어 주는 작은 앱이나 문서예요. 예를 들어 "우리 모임 출석 체크표 만들어 줘"라고 하면 클릭해서 쓰는 체크표가 화면 옆에 생기죠. 지금까지는 이렇게 만든 도구가 만든 사람의 대화 속에만 있었어요.

Explore는 이 도구들을 **한곳에 모아 둔 진열대**예요.

- **찾아요**: 다른 사람이 만든 도구를 둘러보고 검색해요.
- **써 봐요**: 미리보기로 열어 실제로 눌러 봐요.
- **내 것으로 만들어요**: **Make your own**으로 내 사본을 만들고, "우리 단체 항목으로 바꿔 줘"처럼 말로 고쳐요. 코딩은 필요 없어요. 원본은 만든 사람의 것으로 그대로 남아요.

Anthropic은 Claude Code도 처음에는 한 엔지니어가 동료에게 보여 준 데모에서 시작했다며, "다시 만들지 말고 다시 쓰자"는 뜻으로 Explore를 소개했어요.

## 2. 두 개의 칸: Everyone과 Your org

| 칸 | 무엇이 보이나 | 누가 보나 |
| --- | --- | --- |
| **Everyone** | Anthropic이 고른 공개 아티팩트(Anthropic 직원·초대받은 제작자 작품) | 누구나. 로그인 안 해도 둘러보기 가능 |
| **Your org** | 우리 조직 사람들이 **Show on Explore**를 켜고 공유한 아티팩트, 관리자가 추천한 것 | Team·Enterprise 요금제의 같은 조직 사람 |

- 둘 다 있으면 위쪽 탭으로 바꿔 봐요. Your org 탭에는 조직 이름이 보여요.
- Explore는 **누가 열 수 있는지를 바꾸지 않아요.** 조직 안에서만 공유한 것은 바깥 사람에게 보이지 않아요.

## 3. 누가, 어디서 쓸 수 있나 (2026년 12월 13일 기준)

| 항목 | 내용 |
| --- | --- |
| 상태 | 베타 |
| 앱 | 웹(`claude.ai/explore`)과 Claude 데스크톱 앱. 모바일 앱에는 없음 |
| 둘러보기 | Everyone은 누구나, 로그인 없이도 가능 |
| 내 사본 만들기 | Claude 계정이 있으면 모든 요금제 가능. Team·Enterprise는 아티팩트 만들기 권한도 필요 |
| Team | 기본으로 켜짐 |
| Enterprise | 기본으로 꺼짐. 소유자가 조직 설정에서 켜야 함 |
| 지역 | 일부 지역은 제한되거나 안 됨(영국·EU의 공개 영역은 제외된다는 보도가 있음). HIPAA 준비 조직은 사용 불가 |

## 4. 시작하기 — 찾고, 써 보고, 내 것으로

### 찾기

1. 사이드바에서 **Explore**를 눌러요. 안 보이면 **More** 안에 있거나, 주소창에 `claude.ai/explore`를 입력해요.
2. 위쪽 **검색**(Mac은 Cmd+K, Windows는 Ctrl+K)으로 찾아요. 검색은 제목·설명·분류를 보고, 아티팩트 안의 내용까지는 찾지 않아요.
3. Your org에서는 필터(라벨·분류·커넥터·문서 종류)와 정렬(Trending·Most viewed·Newest)도 쓸 수 있어요.

### 써 보기

아티팩트를 고르면 미리보기가 열려요. Your org에서는 **Open**을 눌러 바로 써요. Everyone의 공개 아티팩트는 저장된 내용을 볼 수는 있지만 **바꿀 수는 없어요.** Claude에게 묻기, 연결 앱 쓰기, 파일 내려받기, 댓글도 안 돼요. 예를 들어 공개된 할 일 관리 도구는 저장된 할 일이 보이지만 추가·체크·삭제는 안 되고, 내 사본은 빈 상태로 시작해요.

### 내 것으로 만들기 — Make your own

```mermaid
flowchart LR
    A["Explore에서<br>도구 고르기"] --> B["Make your own<br>(Your org는 ⋯ 메뉴 안)"]
    B --> C{"조직 밖 작품?"}
    C -- "예" --> D["누가 만들었는지·<br>무엇을 쓰는지 확인 후 확인"]
    C -- "아니요" --> E["Chat 열기"]
    D --> E
    E --> F["'우리 항목으로 바꿔 줘'<br>말로 수정"]
    F --> G["내 비공개 사본 완성"]
```

![image](images/Claude-Explore-—-남이-만든-도구를-찾아-내-것으로---2026.12.09-출시-1.webp)

1. Explore에서 아티팩트를 골라요.
2. **Make your own**을 눌러요. Your org에서는 점 세 개(⋯) 메뉴 안에 있고, 아티팩트 페이지에서는 **Duplicate**를 눌러요.
3. 조직 밖에서 만든 것이라면, 누가 만들었는지와 무엇을 쓰는지 확인하고 넘어가요.
4. **Chat**을 누르고, 바꾸고 싶은 점을 말로 적어요.

내 사본은 원본 파일을 복사한 **비공개 사본**이에요. 댓글은 복사되지 않고, 올린 파일 일부도 빠질 수 있어요. 원본이 Explore에 있는 동안 내 사본에는 "Based on" 표시와 원본 링크가 붙을 수 있어요.

> ❓ **자주 묻는 질문**: 무료 플랜인데 Everyone의 도구를 내 것으로 만들 수 있어요?
> 네. 도움말에 따르면 Claude 계정만 있으면 어느 요금제든 내 사본을 만들 수 있어요. Your org 칸은 Team·Enterprise 전용이에요.

## 5. 알아 두면 편한 기능

- **Pin to sidebar**: 점 세 개 메뉴에서 고르면 사이드바에 고정돼요. 나만 보여요.
- **Copy link**: 동료에게 링크로 알려 줄 때 써요.
- **하트**: 마음에 드는 작품에 표시해요(조직에 따라 안 될 수 있어요).
- **Claude picks**(Your org 전용): "Claude picked for you" 칸에 내 일에 맞을 만한 도구를 하루에 한 번쯤 골라 줘요. 새로 고를 때마다 Claude 사용량이 조금 들어요. 원하지 않으면 내 사진(또는 점 세 개) 메뉴에서 **Turn off Claude picks**를 골라요.

## 6. 내 도구를 조직에 공유하기 (Team·Enterprise)

1. 내 아티팩트를 열고 **Share**를 눌러요.
2. **General access**에서 "Anyone at (조직 이름)" 또는 "Anyone with the link"를 골라요.
3. **Show on Explore**를 켜요.

내리고 싶으면 Show on Explore를 끄거나, Your org의 점 세 개 메뉴에서 **Remove from Explore**를 골라요. 특정 사람·폴더에만 공유한 것은 Explore에 나오지 않아요.

> 🔒 **공유 전 꼭 확인하세요.** 사본을 만드는 사람은 파일과 **자기가 볼 수 있는 저장 데이터**까지 함께 가져가요. 같은 조직에서 편집 권한(Contributor 이상)이 있는 사람은 저장 데이터를 바꿀 수도 있어요. 교인 명단, 후원 금액, 비밀번호, 공유할 권리가 없는 자료가 들어 있지 않은지 먼저 보세요.

## 7. 일상생활 워크플로우

### 예 1. 공개 도구로 우리 집 살림표 만들기

1. Everyone에서 계산기나 할 일 관리 같은 도구를 둘러봐요.
2. 마음에 드는 것을 미리보기로 눌러 보고 **Make your own**을 눌러요.
3. "항목을 식비, 아이 학원비, 교회 헌금, 기타로 바꾸고 달러로 표시해 줘"라고 말해요.
4. 완성된 사본을 **Pin to sidebar**로 고정해 두고 매주 열어요.

**완료 기준**: 사이드바에서 한 번에 열리고, 내 항목으로 입력이 되면 성공이에요.

### 예 2. 소그룹 모임 도구를 출발점으로

처음부터 "출석표 만들어 줘"라고 하는 것보다, 비슷한 도구를 찾아 사본을 만든 뒤 "이름 칸을 가족 단위로, 날짜를 매주 수요일로"처럼 고치는 편이 훨씬 빨라요. 공개 도구라면 만든 사람과 쓰는 기능을 먼저 확인하세요. Anthropic은 다른 사람이 만든 아티팩트를 검증하지 않는다고 안내해요.

## 8. 업무 워크플로우

### 예 1. 동료가 만든 대시보드를 우리 팀용으로

```mermaid
flowchart TD
    A["Your org에서 '예산' 검색"] --> B["재정팀 대시보드 발견"]
    B --> C["Open으로 써 보기"]
    C --> D["⋯ → Make your own"]
    D --> E["'우리 부서 항목과 분기 기준으로 바꿔 줘'"]
    E --> F["내 사본 → 필요하면 Show on Explore"]
```

![image](images/Claude-Explore-—-남이-만든-도구를-찾아-내-것으로---2026.12.09-출시-2.webp)

출시 보도(Verdict)에 소개된 사례로, 마케팅 회사 Klaviyo는 2026년에 아티팩트를 7,000개 넘게 만들었고 블랙프라이데이 실적 추적, 내부 계산 도구, 고객 문제 대응 안내서 같은 도구를 서로 찾아 쓰고 있다고 해요. 작은 교회나 단체도 같은 방식으로 "재정 보고 틀", "행사 체크리스트"를 한 사람이 만들고 모두 함께 쓸 수 있어요.

### 예 2. 새로 온 간사의 첫 주

1. Your org를 열어 **Trending**과 **Most viewed**를 훑어봐요. 조직에서 많이 쓰는 도구가 보여요.
2. 매주 쓸 도구(주보 체크리스트, 비품 신청표)를 **Pin to sidebar**로 고정해요.
3. Claude picks에 뜬 추천도 한 번씩 살펴봐요.

### 예 3. 내가 만든 도구를 공유하기 전 점검

1. 저장된 데이터에 실명·연락처·금액이 있는지 확인해요. 있다면 예시 값으로 바꾼 사본을 만들어 공유해요.
2. General access를 "Anyone at (조직 이름)"으로 고르면 조직 사람 모두가 열 수 있어요. 데이터를 함부로 바꾸지 않았으면 하면 권한을 따로 확인해요.
3. **Show on Explore**를 켜고, 제목과 설명을 알아보기 쉽게 고쳐요(Your org의 점 세 개 메뉴 → Edit details).

## 9. 조심할 점

- **남의 도구는 믿고 나서 입력하세요.** 도움말은 다른 사람이 만든 아티팩트를 Anthropic이 검증하지 않으니, 정보를 넣거나 앱을 연결하기 전에 믿을 만한지 확인하라고 안내해요.
- **열어 본 기록이 보일 수 있어요.** 동료의 아티팩트를 열면 만든 사람·편집자에게 내가 봤다는 표시가 보일 수 있어요(조직 소유자가 끌 수 있어요).
- **이상한 작품은 신고하세요.** Everyone에서는 **Report**, Your org에서는 점 세 개 메뉴의 Report를 눌러요.
- **메뉴 이름은 바뀔 수 있어요.** 베타 기능이라 화면 구성이 달라질 수 있어요.

## 한눈에 정리

| 질문 | 답 |
| --- | --- |
| Explore는 뭐예요? | Claude로 만든 도구(아티팩트)를 찾고, 써 보고, 내 것으로 만드는 페이지 |
| 어디 있어요? | 사이드바 Explore(또는 More 안), [claude.ai/explore](http://claude.ai/explore). 웹·데스크톱만 |
| 누가 써요? | Everyone은 누구나, Your org는 Team·Enterprise |
| 핵심 버튼은? | Make your own → Chat에서 말로 고치기 |
| 공유는? | Share → General access → Show on Explore 켜기 |
| 주의할 점은? | 남의 도구는 검증 안 됨, 공유 전 저장 데이터 확인 |

맡기되, 확인은 내가. Claude와 함께 일하는 습관을 만들어 보세요.

## 참고 자료

- [Use Explore to find and make your own artifacts](https://support.claude.com/en/articles/18944521) — Claude 도움말, 2026년 12월 13일 확인
- [Anthropic launches Explore for sharing Claude creations](https://9to5mac.com/2026/12/09/anthropic-launches-explore-for-sharing-claude-tools-at-work/) — 9to5Mac, 2026-12-09
- [Anthropic rolls out Claude Explore for workplace AI tool sharing](https://www.verdict.co.uk/anthropic-rolls-out-claude-explore/) — Verdict, 2026-12-11
- [Claude Explore: what it shows and who can see your artifacts](https://stacktr.ee/blog/what-is-claude-explore) — Stacktree, 2026-12-10(제3자 해설)
