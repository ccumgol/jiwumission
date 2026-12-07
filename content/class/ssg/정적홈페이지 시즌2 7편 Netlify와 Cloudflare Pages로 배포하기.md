---
title: "정적홈페이지 시즌2 7편 Netlify와 Cloudflare Pages로 배포하기"
date: "2026-12-07T04:57:00.000Z"
author: "Gihyun Park"
lastmod: "2026-12-07"
summary: "Hugo 정적 홈페이지를 Netlify나 Cloudflare Pages에 배포하고, 도메인 연결과 검색 등록, 웹 편집기 설정까지 진행하는 방법을 안내합니다."
description: "Hugo 정적 홈페이지를 Netlify나 Cloudflare Pages에 배포하고, 도메인 연결과 검색 등록, 웹 편집기 설정까지 진행하는 방법을 안내합니다."
tags: ["정적홈페이지 시즌2"]
image: "images/정적홈페이지-시즌2-7편-Netlify와-Cloudflare-Pages로-배포하기.webp"
comments: false
notion_url: "https://app.notion.com/p/2-7-Netlify-Cloudflare-Pages-42f091c284f681b9933fce9faeb02067"
notion_id: "42f091c2-84f6-81b9-933f-ce9faeb02067"
categories: ["blog", "홈페이지"]
---

{{< youtube eHkgtShXU_4 >}}

> 🌱 **정적홈페이지 시즌2 · 7편** (전 10편: 서론, 1~8편, 부록)
GitHub에 올리면 자동으로 빌드되는 무료 호스팅으로 배포하고, 내 도메인 연결, 검색 등록, 웹 편집기 연결까지 마치는 단계

Hugo가 만든 `public/` 폴더를 인터넷에 올리는 단계입니다. 초보자에게는 **GitHub에 올리면 자동으로 다시 빌드되는 무료 호스팅**을 권합니다. 글을 고치고 저장만 하면 1~2분 뒤 사이트에 반영됩니다.

| 호스팅 | 장점 | 이런 때 추천 |
| --- | --- | --- |
| [Cloudflare Pages](https://developers.cloudflare.com/pages/framework-guides/deploy-a-hugo-site/) | 무료 플랜에서도 트래픽 걱정이 적고 전 세계 네트워크로 빠름. 풀 리퀘스트마다 미리보기 주소, 도메인 구입과 DNS, 방문 통계(Web Analytics)를 한 곳에서 | 대부분의 경우. 특히 도메인까지 한 곳에서 관리하고 싶을 때 |
| [Netlify](https://gohugo.io/host-and-deploy/host-on-netlify/) | 화면 안내가 쉬움, 폼 기능 내장(5-5 참고) | 별도 서비스 없이 문의 폼을 받고 싶은 홍보형 |
| [GitHub Pages](https://gohugo.io/host-and-deploy/host-on-github-pages/) | 계정 하나로 끝 | 도메인 없이 무료 주소로 가볍게 시작할 때 |

설정 방법은 자주 바뀝니다. 예를 들어 Cloudflare는 새 정적 사이트에 Workers 방식도 권하고 있고, Hugo 공식 문서의 Cloudflare 안내도 Workers 기준입니다. 그래서 프롬프트에서 AI가 **최신 공식 문서를 읽고** 설정하게 합니다.

**프롬프트 7-1A. Netlify로 배포**

```markdown
이 Hugo 사이트를 Netlify에 배포하고 싶어. 나는 초보자야.
1. gohugo.io의 "Host on Netlify" 최신 문서를 읽고, 그대로 필요한 설정 파일을 만들어 줘.
   내 컴퓨터의 Hugo 버전과 배포 환경의 버전이 같게 맞춰 줘
2. GitHub에 비공개 저장소를 만들어 올려 줘
3. Netlify 화면에서 내가 눌러야 할 버튼을 순서대로 아주 쉽게 안내해 줘
4. 배포가 끝나면 사이트 주소로 접속해서 주요 페이지가 뜨는지 확인해 줘
```

**프롬프트 7-1B. Cloudflare Pages로 배포**

Cloudflare Pages는 GitHub 저장소를 연결해 두면 올릴 때마다 자동으로 빌드합니다. 기본 설정은 빌드 명령 `hugo`, 출력 폴더 `public`, 환경 변수 `HUGO_VERSION`(내 컴퓨터의 Hugo 버전)입니다.

```markdown
이 Hugo 사이트를 Cloudflare Pages에 배포하고 싶어. 나는 초보자야.
1. developers.cloudflare.com의 "Deploy a Hugo site" 최신 문서를 읽고 내 프로젝트에 맞는지 확인해 줘
2. GitHub에 비공개 저장소를 만들어 올려 줘 (public/은 올리지 마)
3. Cloudflare 대시보드에서 Pages 프로젝트를 만들고 저장소를 연결하는 과정을 누를 버튼 순서대로 알려 줘
   - 빌드 명령, 출력 폴더, HUGO_VERSION 환경 변수에 넣을 값을 표로
   - HUGO_VERSION은 Production과 Preview 환경 모두에 넣어야 한다는 것도
   - 기본 주소(…pages.dev)에서 링크가 깨지지 않게 baseURL을 어떻게 처리할지
4. 배포가 끝나면 사이트 주소로 접속해서 주요 페이지, 이미지, Hairline 그림이 뜨는지 확인해 줘
5. 마지막으로 Web Analytics(방문 통계)를 켜는 방법도 알려 줘
폼이 있다면 Cloudflare에는 내장 폼이 없으니, 무료로 쓸 수 있는 대안을 비교해서 추천해 줘.
```

풀 리퀘스트를 올리면 미리보기 주소가 따로 생기므로, 큰 디자인 변경은 운영 사이트에 반영하기 전에 그 주소에서 먼저 확인할 수 있습니다. 도메인을 Cloudflare에서 사면 도메인 연결도 대시보드 안에서 끝납니다.

**프롬프트 7-2. 내 도메인 연결**

```markdown
sujin-flower.kr 도메인을 가비아에서 샀어. 이 도메인을 내 사이트(Netlify 또는 Cloudflare Pages)에 연결하고 싶어.
도메인 회사 관리 화면에서 바꿔야 할 값(DNS 레코드)을 표로 정리하고,
www가 있는 주소와 없는 주소가 모두 연결되고 HTTPS가 켜지는지까지 확인해 줘.
반영에 시간이 걸리면 얼마나 기다려야 하는지도 알려 줘.
```

**프롬프트 7-3. 검색에 노출되기**

```markdown
사이트가 네이버와 구글 검색에 나오도록 준비해 줘.
sitemap.xml과 robots.txt를 확인하고, 네이버 서치어드바이저와 구글 서치콘솔에
사이트를 등록하는 절차를 쉬운 말로 안내해 줘. 인증용 파일이나 태그가 필요하면 넣어 주고.
동네 가게처럼 위치가 중요한 홍보형이면 네이버 플레이스와 구글 비즈니스 프로필에 등록하고
홈페이지 주소를 연결하는 방법도 알려 줘. 가게 이름, 주소, 전화번호가 세 곳(홈페이지, 네이버, 구글)에서 똑같은지도 확인해 줘.
```

동네 가게는 홈페이지보다 네이버 지도와 구글 지도에서 먼저 찾아오는 경우가 많습니다. 두 곳에 등록하고 홈페이지를 연결해 두면 홈페이지가 훨씬 더 많이 쓰입니다.

**프롬프트 7-4. 웹 편집기 연결과 운영진 초대 (5-6을 한 경우)**

```markdown
5-8에서 만든 .pages.yml이 GitHub 저장소에 올라갔어. 이제 Pages CMS를 연결하고 싶어.
1. app.pagescms.org에 GitHub로 로그인하고 이 저장소를 열기까지 내가 누를 순서를 알려 줘
2. 운영진 3명을 이메일로 초대하는 방법과, 초대받은 사람이 처음 들어와서 할 일을 알려 줘
3. 테스트 글을 하나 저장해서 GitHub에 커밋이 생기고, 자동 배포 후 사이트에 나타나는지 확인해 줘
4. 확인이 끝나면 테스트 글은 지워 줘
```

## 용어해설

| 용어 | 뜻 |
| --- | --- |
| 배포 | 내 컴퓨터에서 만든 사이트를 인터넷에 올려 누구나 접속할 수 있게 하는 것. |
| 호스팅 | 사이트 파일을 보관하고 방문자에게 보내 주는 서비스. Netlify, Cloudflare Pages, GitHub Pages 등. |
| 빌드 | Hugo가 마크다운과 템플릿을 합쳐 public/ 폴더에 완성된 사이트 파일을 만드는 과정. |
| HUGO_VERSION | 배포 환경에서 쓸 Hugo 버전을 정하는 환경 변수. 내 컴퓨터와 같은 버전으로 맞춥니다. |
| baseURL | 사이트의 기본 주소. 잘못 설정하면 링크나 이미지가 깨집니다. |
| 풀 리퀘스트와 미리보기 주소 | 변경 사항을 바로 반영하지 않고 검토를 요청하는 GitHub 기능. Cloudflare Pages는 풀 리퀘스트마다 미리보기 주소를 만들어 줍니다. |
| DNS 레코드 | 도메인 이름을 실제 서버 주소에 연결해 주는 설정 값. |
| HTTPS | 주소창에 자물쇠가 표시되는 암호화 연결. 무료 호스팅에서 자동으로 켜집니다. |
| 사이트맵(sitemap.xml)과 robots.txt | 검색엔진에게 페이지 목록과 수집 규칙을 알려 주는 파일. Hugo가 자동으로 만들어 줍니다. |

## FAQ

**Q. Netlify와 Cloudflare Pages 중 무엇을 고르나요?**
A. 별도 서비스 없이 문의 폼을 받고 싶은 홍보형이면 Netlify, 도메인과 방문 통계까지 한곳에서 관리하고 싶다면 Cloudflare Pages가 편합니다. 대부분의 경우 Cloudflare Pages를 권합니다.

**Q. 내 컴퓨터에서는 되는데 배포에서 실패해요.**
A. 대개 Hugo 버전 차이입니다. HUGO_VERSION 환경 변수를 내 컴퓨터 버전과 맞추고, Cloudflare Pages라면 Production과 Preview 환경 모두에 넣었는지 확인하세요. 부록의 프롬프트 A-3을 쓰면 됩니다.

**Q. 도메인을 연결했는데 바로 안 열려요.**
A. DNS 변경은 반영에 몇 분에서 길게는 하루 정도 걸릴 수 있습니다. 프롬프트 7-2에서 AI에게 예상 대기 시간을 물어보세요.

**Q. 검색에 바로 나오나요?**
A. 등록 후에도 며칠에서 몇 주가 걸립니다. 동네 가게라면 네이버 플레이스와 구글 비즈니스 프로필 등록이 홈페이지 검색 노출보다 먼저 효과를 냅니다.

**Q. 공식 문서를 왜 매번 읽게 하나요?**
A. 호스팅 설정 방법은 자주 바뀝니다. 예를 들어 Cloudflare는 Workers 방식도 권하고 있습니다. AI가 최신 문서를 먼저 읽으면 오래된 방법으로 설정하는 실수를 줄일 수 있습니다.

---

이전 글: [정적홈페이지 시즌2 6편 Hallmark 감사와 Unslop으로 완성도 높이기](https://app.notion.com/p/42f091c284f6811c99c1c99f450473ab)
다음 글: [정적홈페이지 시즌2 8편 홈페이지 운영과 성공 기준 점검](https://app.notion.com/p/42f091c284f6813481f6c595781ec836)
시리즈 처음: [정적홈페이지 시즌2 서론 AI와 함께 만드는 첫 Hugo 홈페이지](https://app.notion.com/p/42f091c284f68117af94fc0776d9f8ff)

## 썸네일 프롬프트 (1:1 일러스트)

```
Square 1:1 thumbnail, flat editorial illustration with thin hand-drawn ink outlines, warm off-white paper background (#F6F1E7) with subtle paper grain, limited muted palette: sage green #8FA98A, terracotta #D9825B, deep navy #2F3B52, soft butter yellow #F2D48A. Generous negative space, calm and friendly mood for beginners.
Layout: top third holds a small label "정적홈페이지 시즌2" and a rounded episode badge "7편", then the large bold Korean title "Netlify와 Cloudflare Pages로 배포하기" in a clean modern sans-serif (Pretendard-like), high contrast and perfectly legible. Bottom two thirds show the scene below.
Recurring cast (keep identical across the series): a small round friendly AI helper robot with a speech-bubble shaped head; Sujin, a florist in a sage green apron; Minho, a book club leader with round glasses and a navy cardigan.
Scene: A small paper rocket shaped like a folded website page lifts off from a laptop, trailing a dotted line toward a globe with a few location pins. A signpost shows two arrows with simple abstract logos replaced by plain shapes (a teal diamond and an orange cloud, no brand logos). Sujin and Minho wave from below while the AI helper robot holds a domain name tag reading sujin-flower.kr.
Avoid: gradients, glow, neon, 3D render, photorealism, emoji, cluttered icons, extra or misspelled text.
```
