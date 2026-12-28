---
title: "ISBN만 넣으면 도서 정보가 채워지는 노션 책장 만들기"
date: "2026-12-27T20:58:00.000Z"
author: "Gihyun Park"
lastmod: "2026-12-28"
summary: "ISBN을 입력하거나 아이폰으로 바코드를 스캔하면 YES24 Open API와 Google Apps Script를 통해 책 정보와 표지를 자동으로 가져와 노션 책장에 저장하는 방법을 안내합니다."
description: "ISBN을 입력하거나 아이폰으로 바코드를 스캔하면 YES24 Open API와 Google Apps Script를 통해 책 정보와 표지를 자동으로 가져와 노션 책장에 저장하는 방법을 안내합니다."
tags: ["잎새 64호"]
image: "images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기.webp"
comments: false
notion_url: "https://app.notion.com/p/ISBN-443091c284f681129882e45d69b35fb0"
notion_id: "443091c2-84f6-8112-9882-e45d69b35fb0"
---

노션 표에 ISBN을 적거나 아이폰으로 책 바코드를 찍으면 제목·저자·출판사·쪽수·표지·소개·목차가 자동으로 채워지는 책장을 만드는 방법입니다.

- 완성된 책장: [나의 책장 (ISBN 자동)](https://app.notion.com/p/443091c284f681539550ed6a0d04609e)
- 만든 날: 2026년 12월 27일
- 준비물: 노션, 구글 계정, 예스24 계정, 아이폰(바코드 입력을 쓸 때만)

- [따라 만들기 영상](#따라-만들기-영상)
- [1. 전체 구조와 준비물](#1-전체-구조와-준비물)
- [2. 노션 책장 만들기](#2-노션-책장-만들기)
- [3. YES24 API 키 발급받기](#3-yes24-api-키-발급받기)
- [4. 노션 연결 만들기](#4-노션-연결-만들기)
- [5. 구글 앱스 스크립트 만들기](#5-구글-앱스-스크립트-만들기)
- [6. 스크립트 속성에 키 넣기](#6-스크립트-속성에-키-넣기)
- [7. setup 실행하기](#7-setup-실행하기)
- [8. ISBN 넣어 확인하기](#8-isbn-넣어-확인하기)
- [9. 웹 앱으로 배포하기](#9-웹-앱으로-배포하기)
- [10. 아이폰 단축어 만들기](#10-아이폰-단축어-만들기)
- [11. 바코드 스캔해 보기](#11-바코드-스캔해-보기)
- [12. 쓰는 방법과 주의할 점](#12-쓰는-방법과-주의할-점)
- [부록 A. 전체 스크립트 (Code.gs)](#부록-a-전체-스크립트-codegs)
- [부록 B. YES24 API로 가져올 수 있는 자료](#부록-b-yes24-api로-가져올-수-있는-자료)
- [부록 C. 영상 내레이션 대본](#부록-c-영상-내레이션-대본)

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-1.webp" caption="완성된 모습: 자동으로 채워진 표와 표지 책장" >}}

## 따라 만들기 영상

22분 55초입니다. 아래 1~12번은 영상의 장 번호와 같습니다. 키 화면, 구글 권한 창, 카메라 화면은 그림으로 대신했습니다.

[video](https://prod-files-secure.s3.us-west-2.amazonaws.com/68046b18-ba21-4ad4-9672-0fbf6e4e4664/f4c98ce8-13ef-438f-8d01-f8018429b912/bookshelf_tutorial.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SWLRZZT7%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T025349Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEdjsbpKcmNCtntt%2Bc1UMxcw9gIyCm3Wsd4q7G1Tc4VEAiEAzjXZuhD5iuucIETg0RoVKO4palkGvnRiGeTlCh3BmlQqlwQIs%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGg%2FF%2Bq51TA48%2Fyo9irrA51BvTlthtKFuSIwVfa16N6VoES5ZWdJ65K9xR5X6Fum1Zf7ak5Mxnl4ck%2F067mGHVYsRg6sbA273mIoBRRiE2hRZTKOAlzOKY%2BkCmXKRcVpdpVnIT3nQ5nMyypGGxwrBbATBORIpzjx96nznPaR3tRTeyezulqm1zNW0Ag51GtNn4Wd%2B3wSr3kvB13LvOjODO0kUoZalnnjO%2BTo8wDteG3fPM1q9lP11d4WbwL%2BeprMbCYoW51fKB7Tp3wLg9JNCFwxJCNYIQrGjiZx3xaUSbxfJxUTO%2BEc49ZWkeZoyeFkvydLst1v1jJSkXzn3kk3CYanzVZgUk51QtjRhTb2mOiH7tgkLhTwSz8%2FQYDX6KPnHP7aVi4oHbVQilOy9ME%2BlS4Z3e1KP%2BHdeRIQJVUh9GFd5HDRr6DpESaAVyqJnQmhblYc0C%2B%2F6wZB7b4XHjvV%2B04zs%2BuxCkmPWnXFKTvdET390WivMOYHmj4zRO%2FbmJIo1XFVBIQVXUxYre0FDTe126V7qdusMHYd9NGSk8KAorrQY5Xz7iCG7JfwJ8lceIW6O9EkB318mvTCPNFq5X7fLjf2xRrO1tJ3I84ytLWChPEzI0Mrau%2FOT0AUaKKrisYP%2BaeZcjMxMbAoSZLMSjVtQE6IySNK47sAb5U8MJz%2BxtkGOpYBo4oBuIW63xqaXUMOfEIHZCpYpDd5LJmkINrHAK9uteoD2ykjlejh4PFsDGGBzKK6POBHUAPoxM0XkZnj840AdcV5P9HGDHaZNyNrpVwAfezja2Mi24bAvSjhnEdclJQ6x1%2B5%2BEAZm6esIZdGeHc%2Bp9cGKWUgXQuU4%2F%2BYvST0UTEmjN11OveQTexVFOFM00%2Fewp7GL44a&X-Amz-Signature=8cb260d19c55d4347fc4656771cd7d8467b150138d42581d25b79fb7535461f9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=949dc760750f47be&x-notion-source=api)

| 시간 | 내용 |
| --- | --- |
| 0:00 | 여는 말 |
| 0:46 | 1. 전체 구조와 준비물 |
| 2:05 | 2. 노션 책장 만들기 |
| 4:37 | 3. YES24 API 키 발급받기 |
| 7:07 | 4. 노션 연결 만들기 |
| 8:46 | 5. 구글 앱스 스크립트 만들기 |
| 10:34 | 6. 스크립트 속성에 키 넣기 |
| 12:17 | 7. setup 실행하기 |
| 13:58 | 8. ISBN 넣어 확인하기 |
| 15:20 | 9. 웹 앱으로 배포하기 |
| 17:27 | 10. 아이폰 단축어 만들기 |
| 20:11 | 11. 바코드 스캔해 보기 |
| 21:31 | 12. 쓰는 방법과 주의할 점 |

## 1. 전체 구조와 준비물

```
노션에 ISBN 입력 ──(5분마다 확인)──┐
                                   ├─ Google Apps Script ──(조회)── YES24 Open API
아이폰 바코드 단축어 ──(즉시)──────┘          │
                                              └──(저장)── 노션 책장
```

Google Apps Script는 구글 서버에서 도는 작은 프로그램입니다. 내 컴퓨터가 꺼져 있어도 동작합니다.

책 한 권은 이 순서로 처리됩니다.

1. ISBN이 있고 `처리상태`가 비어 있는 책을 찾습니다.
2. ISBN 자릿수와 마지막 검사 숫자를 확인합니다. 10자리 ISBN은 13자리로 바꿉니다.
3. 이미 책장에 있는 책인지 확인합니다.
4. YES24에서 책 정보와 목차를 가져옵니다.
5. 표지를 이미지 파일로 올리고, 정보를 저장한 뒤 `완료`로 표시합니다.

## 2. 노션 책장 만들기

새 페이지에 `도서정보` 데이터베이스를 만듭니다. 속성 이름은 코드가 그대로 찾으므로 **띄어쓰기까지 똑같이** 적습니다.

### 2-1. '도서정보' 속성 구조

프로그램이 쓰는 속성은 13개이고, 직접 입력하는 것은 ISBN 하나입니다.

| 속성 이름 | 유형 | 담기는 내용 | 채우는 쪽 |
| --- | --- | --- | --- |
| 제목 | 제목 | 책 제목과 부제 | 자동 |
| ISBN | 텍스트 (숫자 유형 아님) | 책 뒷면의 13자리 번호 | **직접 입력** |
| 처리상태 | 선택 | 옵션 `완료`, `중복`, `오류`. 비어 있으면 대기 | 자동 |
| 처리메모 | 텍스트 | 오류나 중복의 이유 | 자동 |
| 저자 | 텍스트 | 지은이, 옮긴이 | 자동 |
| 출판사 | 텍스트 | 출판사 이름 | 자동 |
| 발행일 | 날짜 | 출간일 | 자동 |
| 분류 | 텍스트 | YES24 분야 이름 | 자동 |
| 쪽수 | 숫자 | 전체 쪽수 | 자동 |
| 링크 | URL | YES24 상품 페이지 | 자동 |
| 책표지 URL | 파일과 미디어 | 표지 그림 | 자동 |
| 내용 | 텍스트 | 책 소개 | 자동 |
| 목차 | 텍스트 | 목차 | 자동 |

아래는 개인 기록용으로 더할 수 있는 속성입니다. 없어도 되고, 코드가 건드리지 않습니다.

| 속성 이름 | 유형 | 쓰임 |
| --- | --- | --- |
| 간단제목 | 텍스트 | 짧게 부르는 제목 |
| 도서상태 | 상태 | 읽기 전, 읽는 중, 읽음 |
| 도서위치 | 다중 선택 | 책이 있는 곳 |
| 입고일, 완독일 | 날짜 | 들여온 날, 다 읽은 날 |
| 추가일시 | 생성 일시 | 책장에 넣은 시각 |

### 2-2. 방법 1: 직접 만들기

표의 맨 오른쪽 `+`를 누르고 ① 속성 이름을 적은 뒤 ② 유형을 고릅니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-2.webp" caption="속성 이름을 적고 유형을 고르는 화면" >}}

### 2-3. 방법 2: AI에게 맡기기

새 페이지에서 노션 AI를 열고 아래 프롬프트를 붙여넣어 실행합니다. 노션에 연결된 다른 AI 에이전트(Claude, ChatGPT 등)에도 쓸 수 있습니다. 노션 AI로 실행해 속성 13개와 보기 3개가 그대로 만들어지는 것을 확인했습니다.

```
이 페이지에 '도서정보' 데이터베이스를 만들어 줘. 속성 이름은 띄어쓰기까지 그대로, 유형도 정확히 맞춰 줘.

[필수 속성]
제목: 제목 유형
ISBN: 텍스트
처리상태: 선택(옵션 완료·중복·오류, 기본값 없이 비워 둘 것)
처리메모: 텍스트
저자: 텍스트
출판사: 텍스트
발행일: 날짜
분류: 텍스트
쪽수: 숫자
링크: URL
책표지 URL: 파일과 미디어
내용: 텍스트
목차: 텍스트

[보기]
① '입력·전체' 표: 전체 항목
② '책장' 갤러리: 카드 미리보기는 '책표지 URL', 처리상태가 '완료'인 것만, 저자 표시
③ '확인 필요' 표: 처리상태가 '오류' 또는 '중복'인 것만

예시 데이터는 넣지 말고, 만든 뒤 속성 이름과 유형을 표로 다시 보여 줘.
```

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-3.webp" caption="노션 AI에 프롬프트를 넣고 실행하는 화면" >}}

### 2-4. 보기 세 개

1. **입력·전체**(표): ISBN을 적고 모든 책을 보는 곳
2. **책장**(갤러리): 카드 미리보기를 `책표지 URL`로 설정하고 `완료`인 책만 표시
3. **확인 필요**(표): `처리상태`가 `오류` 또는 `중복`인 책만 표시

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-4.webp" caption="보기 세 개의 위치" >}}

## 3. YES24 API 키 발급받기

> 🔐 API 키와 비밀번호는 **스크립트 속성**에만 넣습니다. 코드, 노션 페이지, 채팅에는 적지 않습니다.

### 3-1. API와 API 키란?

- **API**는 프로그램끼리 정보를 주고받는 창구입니다. ISBN을 보내면 그 책의 정보를 정해진 모양으로 답해 줍니다.
- **API 키**는 그 창구의 출입증입니다. 사람마다 다른 긴 문자열이고, 알려지면 다른 사람이 내 이름으로 쓸 수 있으므로 비밀번호처럼 다룹니다.

책 정보 API로 많이 쓰이던 알라딘 API는 2026년 10월 30일에 [지원이 끝났습니다](https://blog.aladin.co.kr/openapi/17486624). 여기서는 YES24 API를 씁니다.

### 3-2. 발급 순서

1. [developers.yes24.com](https://developers.yes24.com/)에서 예스24 계정으로 로그인합니다.
2. **API Key 신청하기**를 누르고 활용 목적(예: 개인 독서 기록 관리)을 적습니다.
3. 이용약관에 동의하면 키가 바로 발급됩니다. 키는 계정당 1개입니다.
4. 안전한 곳에 복사해 둡니다. 6번에서 씁니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-5.webp" caption="YES24 개발자센터의 로그인과 신청 버튼" >}}

### 3-3. 이 키로 가져올 수 있는 자료

| 묶음 | 이 책장이 쓰는 자료 | 더 가져올 수 있는 자료 |
| --- | --- | --- |
| 책 한 권의 기본 정보 | 제목, 부제, 저자, 출판사, 출간일, ISBN13, 분류 | 원제, 번역서 여부, ISBN10, 시리즈 이름 |
| 내용 | 책 소개, 목차 |  |
| 그림과 모양 | 앞표지, 쪽수 | 책등, 뒤표지, 무게, 크기, 판형 |
| 가격과 반응 |  | 정가, 판매가, YES포인트, 별점, 판매지수 |
| 판매와 링크 | 상품 페이지 | 판매 상태, 전자책 링크, 모바일 페이지 |
| 책 한 권 이외의 조회 |  | 검색, 작가 정보, 베스트셀러, 스테디셀러, 신상품, 분야 목록 |

조회 주소, 전체 항목, 사용 한도와 약관은 아래 [부록 B]에 있습니다.

## 4. 노션 연결 만들기

앱스 스크립트가 책장을 읽고 쓸 수 있도록 출입증을 만들고, 책장 페이지에 초대합니다.

### 4-1. 연결 만들고 토큰 복사하기

[노션 개발자 연결 화면](https://www.notion.so/my-integrations)을 열고 **신규 연결**을 누릅니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-6.webp" caption="개발자 연결 화면의 신규 연결 버튼" >}}

① 이름을 적고 ② 인증 방법은 **API 토큰**을 고른 뒤 ③ **연결 생성하기**를 누릅니다. 생긴 토큰을 복사해 둡니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-7.webp" caption="신규 연결 양식" >}}

### 4-2. 책장 페이지에 연결 추가하기

책장 페이지 오른쪽 위 `···` → **더 보기** → **연결**에서 방금 만든 연결을 고르고 확인합니다. 이 단계를 마쳐야 앱스 스크립트가 책장을 볼 수 있습니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-8.webp" caption="페이지 메뉴에서 연결을 추가하는 순서" >}}

### 4-3. 데이터베이스 ID 찾기

`도서정보`를 전체 페이지로 열고 주소를 봅니다. `?v=` 바로 앞의 32자리가 데이터베이스 ID입니다.

```
https://app.notion.com/p/0123456789abcdef0123456789abcdef?v=fedcba98...
                         └────────── 이 32자리 ──────────┘
```

## 5. 구글 앱스 스크립트 만들기

구글 앱스 스크립트는 구글 계정만 있으면 무료로 쓰는 코드 작업실입니다. 설치할 것 없이 브라우저에서 열리고, 정해 둔 시간마다 스스로 실행할 수 있습니다.

[script.google.com](https://script.google.com/)에 구글 계정으로 로그인하고 **새 프로젝트**를 누릅니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-9.webp" caption="새 프로젝트 버튼" >}}

① **제목 없는 프로젝트**를 눌러 이름을 바꿉니다(예: 노션 책장). ② 가운데 기본 코드는 지우고 쓸 것입니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-10.webp" caption="새 프로젝트의 이름과 편집기" >}}

1. 아래 [부록 A. 전체 스크립트]의 코드를 복사합니다.
2. 편집기 안쪽을 누르고 `⌘A`, `⌘V`로 바꿔 넣습니다. 윈도우는 `Ctrl` 키입니다.
3. 디스크 모양 아이콘을 눌러 저장합니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-11.webp" caption="코드를 붙여넣고 저장하는 위치" >}}

| 함수 이름 | 하는 일 | 실행되는 때 |
| --- | --- | --- |
| `setup` | 설정이 맞는지 확인하고 5분 예약을 만듦 | 처음 한 번, 직접 |
| `processPending` | 대기 중인 책을 찾아 정보를 채움 | 5분마다 자동 |
| `doPost` | 아이폰이 보낸 번호를 받아 바로 저장 | 바코드를 스캔할 때 |

## 6. 스크립트 속성에 키 넣기

스크립트 속성은 키를 이름과 짝지어 보관하는 곳입니다. 코드에는 키를 적지 않으므로 코드를 공유해도 키가 나가지 않습니다.

왼쪽 메뉴에서 톱니바퀴 **프로젝트 설정**을 누릅니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-12.webp" caption="왼쪽 메뉴의 프로젝트 설정" >}}

맨 아래까지 내려 **스크립트 속성 추가**를 누릅니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-13.webp" caption="설정 화면 맨 아래의 스크립트 속성 추가 버튼" >}}

왼쪽 **속성** 칸에 이름, 오른쪽 **값** 칸에 키를 넣습니다. 세 줄을 채우고 **스크립트 속성 저장**을 누릅니다.

| 속성 (이름) | 값 | 받은 곳 |
| --- | --- | --- |
| `NOTION_API_KEY` | 노션에서 복사한 토큰 | 4-1 |
| `NOTION_DATABASE_ID` | 주소의 32자리 | 4-3 |
| `YES24_API_KEY` | YES24에서 발급받은 키 | 3-2 |

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-14.webp" caption="세 가지 속성을 넣고 저장하는 화면" >}}

## 7. setup 실행하기

① 왼쪽 메뉴의 편집기로 돌아와 ② 디버그 옆 함수 이름을 누르고 ③ `setup`을 고릅니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-15.webp" caption="함수 목록에서 setup 고르기" >}}

함수 이름이 `setup`인지 확인하고 **실행**을 누릅니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-16.webp" caption="실행 버튼의 위치" >}}

처음 한 번은 승인 창이 나옵니다. **권한 검토**를 누릅니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-17.webp" caption="승인 필요 창의 권한 검토 버튼" >}}

1. 내 구글 계정을 고릅니다.
2. **확인하지 않은 앱** 안내가 나오면 **고급** → 아래의 **이동** 링크를 누릅니다. 구글 심사를 받지 않은 개인용 코드라는 뜻입니다. 직접 붙여넣은 코드가 아니라면 멈춥니다.
3. 외부 서비스 연결과 예약 실행 권한을 확인하고 **허용**을 누릅니다.

실행 로그에 `설정 완료. 5분마다 자동으로 실행됩니다.`가 나오면 끝입니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-18.webp" caption="실행 로그의 설정 완료 문구" >}}

다른 글이 나왔다면 아래를 확인하고 `setup`을 다시 실행합니다.

| 실행 로그에 나온 글 | 확인할 것 |
| --- | --- |
| 스크립트 속성이 비어 있습니다 | 6번의 속성 이름과 값 |
| 노션 데이터베이스에 없는 속성 | 2-1의 속성 이름과 띄어쓰기 |
| 노션 오류 (HTTP 404) | 4-2의 페이지 연결, 4-3의 데이터베이스 ID |
| 노션 오류 (HTTP 401) | 4-1의 노션 토큰 |

## 8. ISBN 넣어 확인하기

1. 책 뒷면 바코드 아래에서 978 또는 979로 시작하는 13자리 번호를 찾습니다. 줄표는 넣어도 되고 빼도 됩니다.
2. 책장에 새 페이지를 만들고 `ISBN` 칸에 번호만 적습니다. `처리상태`는 비워 둡니다.
3. 5분쯤 지나면 나머지 칸이 채워지고 `처리상태`가 `완료`로 바뀝니다. 바로 확인하려면 함수 `processPending`을 골라 실행합니다.

## 9. 웹 앱으로 배포하기

아이폰이 번호를 보낼 인터넷 주소를 만듭니다. 바코드 입력을 쓰지 않는다면 8번까지만 해도 됩니다.

오른쪽 위 **배포** → **새 배포**를 누르고, 유형 선택 톱니바퀴에서 **웹 앱**을 고릅니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-19.webp" caption="배포 메뉴와 웹 앱 유형 선택" >}}

① 실행은 **나**, ② 액세스 권한은 **모든 사용자**로 두고 ③ **배포**를 누릅니다. 단축어는 구글에 로그인하지 않으므로 이 설정이 필요하고, 대신 비밀번호가 맞아야만 저장됩니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-20.webp" caption="웹 앱 설정 확인" >}}

두 값을 복사해 아이폰으로 옮깁니다.

| 값 | 있는 곳 |
| --- | --- |
| 웹 앱 URL (`/exec`로 끝남) | 배포가 끝난 화면. 나중에는 배포 → 배포 관리 |
| 비밀번호 | 프로젝트 설정 → 스크립트 속성의 `SHORTCUT_SECRET`. `setup`이 자동으로 만듦 |

나중에 코드를 바꾸면 두 가지를 모두 합니다.

| 쓰는 쪽 | 사용하는 코드 | 할 일 |
| --- | --- | --- |
| 5분 자동 실행 | 편집기에 저장된 코드 | 저장 |
| 아이폰 단축어 | 배포된 코드 | 배포 → 배포 관리 → 연필(수정) → 새 버전 → 배포. URL은 그대로 |

## 10. 아이폰 단축어 만들기

단축어 앱에서 `+`를 눌러 새 단축어를 만듭니다. 설명 화면이 먼저 나오면 오른쪽 위 **편집**을 누릅니다. 검색창에서 동작 세 개를 차례로 찾아 넣습니다.

1. `바코드` 검색 → **QR 코드 또는 바코드 스캔**
2. `콘텐츠 가져오기` 검색 → **URL 콘텐츠 가져오기**
3. `결과` 검색 → **콘텐츠 보기** (버전에 따라 **결과 보기**)

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-21.webp" caption="동작 세 개를 검색하는 화면" >}}

두 번째 동작의 URL 칸에 웹 앱 URL을 붙여넣고, 화살표를 눌러 펼친 뒤 아래처럼 설정합니다.

| 항목 | 값 |
| --- | --- |
| 메소드 | `POST` |
| 본문 요청 | `JSON` |
| 새로운 필드 추가 → 텍스트 `secret` | `SHORTCUT_SECRET` 값 |
| 새로운 필드 추가 → 텍스트 `isbn` | 첫 번째 동작의 결과. 파란 칸 **QR 코드/바코드**로 보여야 함 |

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-22.webp" caption="보낼 내용 설정과 완성된 단축어" >}}

위쪽의 단축어 이름을 눌러 **이름 변경**에서 `책 바코드 추가`로 바꾸고, **홈 화면에 추가**를 누릅니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-23.webp" caption="이름 변경과 홈 화면에 추가" >}}

## 11. 바코드 스캔해 보기

1. 홈 화면의 **책 바코드 추가**를 누릅니다. 처음에는 카메라 사용을 허용합니다.
2. 책 뒷면 바코드를 비추면 저절로 읽습니다. 바코드가 두 개면 **978 또는 979로 시작하는 쪽**을 스캔합니다.
3. 처음 한 번은 구글 주소로 연결해도 되는지 묻습니다. **허용**을 누릅니다.
4. 책 제목이 나오면 저장된 것입니다.

{{< figure src="images/ISBN만-넣으면-도서-정보가-채워지는-노션-책장-만들기-24.webp" caption="홈 화면 아이콘과 저장된 결과" >}}

| 화면에 나온 답 | 뜻 | 할 일 |
| --- | --- | --- |
| ✅ 책 제목 | 저장 완료 | 없음 |
| 📚 이미 있는 책입니다 | 전에 저장한 책 | 없음 |
| ⏳ ISBN만 저장했습니다 | 책 정보를 바로 받지 못함 | 잠시 뒤 자동으로 채워짐 |
| ❌ 이유 | 비밀번호나 바코드가 맞지 않거나 YES24에 없는 책 | 이유를 보고 고친 뒤 다시 스캔 |

## 12. 쓰는 방법과 주의할 점

- **한 권**: 아이폰으로 바코드를 스캔합니다.
- **여러 권**: 노션 표에 ISBN만 줄줄이 적어 둡니다. 한 번에 20권씩 처리하므로 100권이면 약 25분 걸립니다.
- **가끔**: `확인 필요` 보기에서 오류가 난 책의 번호를 고칩니다.

| 처리상태 | 뜻 | 할 일 |
| --- | --- | --- |
| (빈칸) | 대기 중 | 기다리면 자동으로 채워짐 |
| 완료 | 정보를 채움 | 없음 |
| 중복 | 이미 책장에 있는 책 | 필요 없으면 행을 삭제 |
| 오류 | 번호가 틀렸거나 YES24에 없는 책. 이유는 `처리메모`에 표시 | 번호를 고치고 `처리상태`를 비움 |

`처리상태`를 비우면 정보를 다시 가져옵니다. 자동으로 채우는 칸은 덮어쓰고, 개인 기록용 속성은 그대로 둡니다.

**주의할 점**

- API 키, 노션 토큰, 웹 앱 URL, `SHORTCUT_SECRET`은 공유하지 않습니다.
- 책장 페이지에 YES24 출처 문구를 적고, `링크` 속성은 지우지 않습니다.
- 다른 사람도 쓰려면 YES24 키를 각자 발급받아야 합니다.
- YES24 자료에 따라 부제가 제목에 두 번 들어가거나, 책 소개가 비거나, 목차가 줄바꿈 없이 들어올 수 있습니다.

## 부록 A. 전체 스크립트 (`Code.gs`)

키가 들어 있지 않으므로 그대로 복사해서 써도 됩니다. 같은 내용의 파일도 붙여 두었습니다.

[Code.gs.txt](https://prod-files-secure.s3.us-west-2.amazonaws.com/68046b18-ba21-4ad4-9672-0fbf6e4e4664/b2e8d1a3-9038-4452-b121-7618bf66777b/Code.gs.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TPOLLADE%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T025351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDK37Fyoic7%2FrD0QV5IfsQulSo8srPL06eTjm6fEw93WwIhAJxkQHACrOiNxTFg2mGd2z1zgQjQd5AiAXP7ZL%2Bb4ZlPKpcECLP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igz%2BwXb1Y7FpJY9nBwcq6wO5nIc5q1OomFcfNBoW7ADQWE7CnZdxDwvr%2F4IXZOntp2Dy21VsxTLMf23EYw5rxouSOqm9%2BLaigwF6BOgouWIyjO%2B9CDMaC45Rhznhz3wInxIw97io2Udw4h8pIiv9qTAWIv1%2Bb%2BEMyuwW8NvOZhx%2Bb2Lg%2FY6d6eAJVQ%2FNCu%2BRj1rfboMAxvO0AFSN2NlUgPtnFPAujVECtFxbCMeVTEDIySFhfsfWE6s1YWgbdyVKxkinMHg50Jo%2Bew%2Fsx7lPhS0noquCQ1clf4jYaCnSi%2FeeTsrb2XqViOr5UAFMI8F2u4w7AGilwJHwQJgOoO%2FdTg%2FRR0RiblakheHvfdMlsRaQH3UwlRtPXvycIDsOuKESdAYJejbsnoiKunVQL6Fuf7NHBp3yPDlKEkw%2FkBLIPJYb1%2BUMYwNxH49%2FMpKcJW6kNexETChqjPnxx2T6N9Ez2JgqHwYpW1RtZLfg2bwS2T63bLyLTVvb6xk7DganNUWPhdbtasT%2FapThWIHSvZm0%2FeNn3LB%2B3iKnQ6SxVN9Qlfhb7d4SkHxnFt%2BWSgHEfr9IOMpfPhF4QBzdYL8RUoUU6jZs4ADZzFK6Z9WsfWMbUzke4bSYQmMNq0W3SM4dWp8fFq6xmvH8QZsz%2F0%2F2SmE7AQ1Uuy0nZb8XwMRGOzCYmMfZBjqVAVXmsSHr5%2BxBSNzTpgTSO5PyX89HICQXwq1N2xdiXxomQQ3kcsebLnS4UzSLPDhwCixlNl%2FDrD33N1YWa1P1lg71oOckgnhdN6zEPweJGv9TrLN%2BCwT%2F9JDuZPgQuuadZ9pqGVzRVjjbaDsJoG2qzl0pZw5sxpG3gZaroPUz7gvEhpdjyP5zlYB2UglaPkrHMjJyczuY&X-Amz-Signature=67ea8e52c44536266f300406633569ca16e9826bd631306464278ec77673dbdb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4b307debfa1f8275&x-notion-source=api)

```javascript
/**
 * Notion bookshelf auto-filler (Google Apps Script).
 *
 * - processPending(): runs every few minutes, fills Notion rows that have an ISBN
 *   but no processing status.
 * - doPost(): called by the iPhone barcode shortcut, adds one book immediately.
 * - setup(): run once by hand to validate settings and install the trigger.
 *
 * Book data source: YES24 Open API (https://developers.yes24.com).
 * Secrets live in Script Properties, never in this file.
 */

const YES24_BASE_URL = 'https://apis.yes24.com/v1/goods';
const NOTION_BASE_URL = 'https://api.notion.com/v1';
const NOTION_VERSION = '2022-06-28';

const TRIGGER_MINUTES = 5;
const MAX_ROWS_PER_RUN = 20;
const PAUSE_BETWEEN_BOOKS_MS = 500; // YES24 allows 5 requests per second
const MAX_ATTEMPTS = 3;
const MAX_RETRY_WAIT_SECONDS = 10;
const NOTION_TEXT_LIMIT = 2000; // per rich_text segment
const NOTION_MAX_SEGMENTS = 100; // per rich_text property

// Notion shows a picture only for real image files, so covers are uploaded.
const IMAGE_EXTENSIONS = {
  'image/jpeg': 'jpg', 'image/png': 'png', 'image/gif': 'gif', 'image/webp': 'webp',
};

const STATUS = { DONE: '완료', DUPLICATE: '중복', ERROR: '오류' };
const REQUIRED_KEYS = ['NOTION_API_KEY', 'NOTION_DATABASE_ID', 'YES24_API_KEY'];
const REQUIRED_COLUMNS = ['제목', 'ISBN', '처리상태', '처리메모', '저자', '출판사', '발행일',
  '분류', '쪽수', '링크', '책표지 URL', '내용', '목차'];

// ---------------------------------------------------------------- entry points

/** Run once by hand from the Apps Script editor. Safe to run again. */
function setup() {
  REQUIRED_KEYS.forEach(getSetting);

  const database = notionRequest('get', '/databases/' + getSetting('NOTION_DATABASE_ID'));
  const missing = REQUIRED_COLUMNS.filter((name) => !database.properties[name]);
  if (missing.length > 0) {
    throw new Error('노션 데이터베이스에 없는 속성: ' + missing.join(', '));
  }

  const properties = PropertiesService.getScriptProperties();
  if (!properties.getProperty('SHORTCUT_SECRET')) {
    properties.setProperty('SHORTCUT_SECRET', Utilities.getUuid());
  }

  ScriptApp.getProjectTriggers()
    .filter((trigger) => trigger.getHandlerFunction() === 'processPending')
    .forEach((trigger) => ScriptApp.deleteTrigger(trigger));
  ScriptApp.newTrigger('processPending').timeBased().everyMinutes(TRIGGER_MINUTES).create();

  console.log('설정 완료. ' + TRIGGER_MINUTES + '분마다 자동으로 실행됩니다.');
}

/** Time trigger: fill every row that has an ISBN and an empty 처리상태. */
function processPending() {
  const lock = LockService.getScriptLock();
  if (!lock.tryLock(1000)) return; // the previous run is still working

  try {
    const finished = new Set();
    const failures = [];
    findPendingRows().forEach((row) => {
      try {
        processRow(row, finished);
      } catch (error) {
        failures.push(error.message); // row stays pending; keep going with the others
      }
      Utilities.sleep(PAUSE_BETWEEN_BOOKS_MS);
    });
    // Failing the run makes Google email the owner about it.
    if (failures.length > 0) throw new Error(failures.length + '권 처리 실패: ' + failures[0]);
  } finally {
    lock.releaseLock();
  }
}

/** Web app endpoint for the iPhone shortcut. Replies with a plain message. */
function doPost(e) {
  return ContentService.createTextOutput(handleScan(e)).setMimeType(ContentService.MimeType.TEXT);
}

// ------------------------------------------------------------------- use cases

function processRow(row, finished) {
  const parsed = normalizeIsbn(readText(row.properties['ISBN']));
  if (!parsed.ok) {
    updateRow(row.id, statusProperties(STATUS.ERROR, parsed.reason));
    return;
  }

  if (finished.has(parsed.isbn) || findFinishedRow(parsed.isbn, row.id)) {
    updateRow(row.id, statusProperties(STATUS.DUPLICATE, '이미 책장에 있는 책입니다.'));
    return;
  }

  // Temporary failures throw here, so the row stays pending and is retried later.
  const book = fetchBook(parsed.isbn);
  if (!book) {
    updateRow(row.id, statusProperties(STATUS.ERROR, 'YES24에서 찾을 수 없는 ISBN입니다.'));
    return;
  }

  updateRow(row.id, bookProperties(book));
  finished.add(parsed.isbn);
}

function handleScan(e) {
  const request = parseRequest(e);
  const secret = PropertiesService.getScriptProperties().getProperty('SHORTCUT_SECRET');
  if (!secret || !request || request.secret !== secret) return '❌ 비밀번호가 맞지 않습니다.';

  const parsed = normalizeIsbn(request.isbn);
  if (!parsed.ok) return '❌ ' + parsed.reason;

  try {
    const existing = findFinishedRow(parsed.isbn);
    if (existing) return '📚 이미 있는 책입니다: ' + readText(existing.properties['제목']);
    return addScannedBook(parsed.isbn);
  } catch (error) {
    console.error(error);
    return '❌ 노션에 저장하지 못했습니다. 잠시 후 다시 스캔해 주세요.';
  }
}

function addScannedBook(isbn) {
  let book;
  try {
    book = fetchBook(isbn);
  } catch (error) {
    // Keep the ISBN: the row has no status, so the time trigger fills it later.
    console.error(error);
    createRow({ ISBN: richText(isbn) });
    return '⏳ ISBN만 저장했습니다. 도서 정보는 잠시 후 자동으로 채워집니다.';
  }

  if (!book) {
    const reason = 'YES24에서 찾을 수 없는 ISBN입니다.';
    createRow(Object.assign({ ISBN: richText(isbn) }, statusProperties(STATUS.ERROR, reason)));
    return '❌ ' + reason + ' (' + isbn + ')';
  }

  createRow(bookProperties(book));
  return '✅ ' + book.title;
}

function parseRequest(e) {
  try {
    return JSON.parse(e.postData.contents);
  } catch (error) {
    console.warn('요청 형식 오류: ' + error.message);
    return null;
  }
}

// ------------------------------------------------------------------------ ISBN

/** Accepts ISBN-10 or ISBN-13, with or without hyphens. Returns ISBN-13. */
function normalizeIsbn(raw) {
  const value = String(raw === null || raw === undefined ? '' : raw)
    .replace(/[^0-9Xx]/g, '').toUpperCase();

  if (/^\d{9}[\dX]$/.test(value)) {
    if (!isValidIsbn10(value)) return { ok: false, reason: 'ISBN 숫자가 잘못되었습니다 (검증 실패).' };
    const body = '978' + value.slice(0, 9);
    return { ok: true, isbn: body + isbn13CheckDigit(body) };
  }
  if (!/^\d{13}$/.test(value)) {
    return { ok: false, reason: 'ISBN은 10자리 또는 13자리여야 합니다 (현재 ' + value.length + '자리).' };
  }
  if (!/^97[89]/.test(value)) {
    return { ok: false, reason: '책 바코드가 아닙니다. 978 또는 979로 시작하는 바코드를 스캔하세요.' };
  }
  if (isbn13CheckDigit(value.slice(0, 12)) !== value[12]) {
    return { ok: false, reason: 'ISBN 숫자가 잘못되었습니다 (검증 실패).' };
  }
  return { ok: true, isbn: value };
}

function isbn13CheckDigit(first12) {
  const sum = first12.split('').reduce((total, digit, i) => total + Number(digit) * (i % 2 ? 3 : 1), 0);
  return String((10 - (sum % 10)) % 10);
}

function isValidIsbn10(value) {
  const sum = value.split('').reduce(
    (total, char, i) => total + (char === 'X' ? 10 : Number(char)) * (10 - i), 0);
  return sum % 11 === 0;
}

// ----------------------------------------------------------------------- YES24

/** Returns book data, or null when YES24 does not know the ISBN. */
function fetchBook(isbn) {
  const data = yes24Request('/itemDetail', isbn, '&detail=Y');
  const item = data && data.items && data.items[0];
  if (!item || !item.title) return null;

  const detail = item.contentDetail || {};
  return {
    isbn: isbn,
    title: cleanText(item.title) + (item.subTitle ? ' - ' + cleanText(item.subTitle) : ''),
    author: cleanText(item.author),
    publisher: cleanText(item.publisher),
    publishDate: normalizeDate(item.publishDate),
    category: cleanText(item.goodsSortNm),
    pages: item.pages > 0 ? item.pages : null,
    link: normalizeUrl(item.link),
    cover: largeCoverUrl(normalizeUrl(item.cover)),
    description: cleanText(detail.bookIntroduction || detail.bookSummary),
    toc: cleanText(detail.tableOfContents) || fetchToc(isbn),
  };
}

function fetchToc(isbn) {
  const data = yes24Request('/content', isbn, '');
  return cleanText(data && data.data && data.data.contents);
}

function yes24Request(path, isbn, extraQuery) {
  const url = YES24_BASE_URL + path + '?searchType=ISBN13&query=' + encodeURIComponent(isbn) + extraQuery;
  const response = fetchWithRetry(url, {
    method: 'get',
    headers: { 'X-Api-Key': getSetting('YES24_API_KEY') },
    muteHttpExceptions: true,
  });

  if (response.getResponseCode() === 404) return null;
  const body = parseResponse(response, 'YES24');
  if (!body.success) throw new Error('YES24 오류: ' + body.errorCode);
  return body.data;
}

function cleanText(value) {
  if (!value) return '';
  return String(value)
    .replace(/<br\s*\/?>|<\/p>|<\/div>|<\/li>/gi, '\n')
    .replace(/<\/?[a-z][^>]*>/gi, '')
    .replace(/&nbsp;/g, ' ')
    .replace(/&lt;/g, '<')
    .replace(/&gt;/g, '>')
    .replace(/&quot;/g, '"')
    .replace(/&#0?39;/g, "'")
    .replace(/&amp;/g, '&')
    .split(/\r?\n/)
    .map((line) => line.trim())
    .filter((line) => line !== '')
    .join('\n');
}

function normalizeDate(value) {
  const match = String(value || '').match(/^(\d{4})[-./]?(\d{2})[-./]?(\d{2})/);
  return match ? match[1] + '-' + match[2] + '-' + match[3] : null;
}

function normalizeUrl(value) {
  if (!value) return null;
  return String(value).replace(/&amp;/g, '&').replace(/^\/\//, 'https://').replace(/^http:\/\//, 'https://');
}

/** YES24 returns a 400px cover (.../L); the same address with XL is 1200px. */
function largeCoverUrl(url) {
  return url && url.replace(/(image\.yes24\.com\/goods\/\d+)\/[A-Z]+$/i, '$1/XL');
}

// ---------------------------------------------------------------------- Notion

function findPendingRows() {
  return queryDatabase({
    filter: {
      and: [
        { property: 'ISBN', rich_text: { is_not_empty: true } },
        { property: '처리상태', select: { is_empty: true } },
      ],
    },
    sorts: [{ timestamp: 'created_time', direction: 'ascending' }],
    page_size: MAX_ROWS_PER_RUN,
  });
}

function findFinishedRow(isbn, excludedId) {
  const rows = queryDatabase({
    filter: {
      and: [
        { property: 'ISBN', rich_text: { equals: isbn } },
        { property: '처리상태', select: { equals: STATUS.DONE } },
      ],
    },
    page_size: 2,
  });
  return rows.find((row) => row.id !== excludedId) || null;
}

function queryDatabase(query) {
  return notionRequest('post', '/databases/' + getSetting('NOTION_DATABASE_ID') + '/query', query).results;
}

function updateRow(pageId, properties) {
  notionRequest('patch', '/pages/' + pageId, { properties: properties });
}

function createRow(properties) {
  notionRequest('post', '/pages', {
    parent: { database_id: getSetting('NOTION_DATABASE_ID') },
    properties: properties,
  });
}

function bookProperties(book) {
  return Object.assign({
    '제목': { title: textSegments(book.title) },
    'ISBN': richText(book.isbn),
    '저자': richText(book.author),
    '출판사': richText(book.publisher),
    '발행일': { date: book.publishDate ? { start: book.publishDate } : null },
    '분류': richText(book.category),
    '쪽수': { number: book.pages },
    '링크': { url: book.link },
    '책표지 URL': { files: coverFiles(book) },
    '내용': richText(book.description),
    '목차': richText(book.toc),
  }, statusProperties(STATUS.DONE, ''));
}

/** A missing cover must not block the book, so a failed upload falls back to a link. */
function coverFiles(book) {
  if (!book.cover) return [];
  try {
    return [uploadCover(book)];
  } catch (error) {
    console.warn('표지 업로드 실패 (' + book.isbn + '): ' + error.message);
    return [{ name: '책표지', type: 'external', external: { url: book.cover } }];
  }
}

function uploadCover(book) {
  const image = fetchWithRetry(book.cover, { method: 'get', muteHttpExceptions: true });
  if (image.getResponseCode() !== 200) throw new Error('HTTP ' + image.getResponseCode());

  const blob = image.getBlob();
  const extension = IMAGE_EXTENSIONS[blob.getContentType()];
  if (!extension) throw new Error('이미지가 아닙니다: ' + blob.getContentType());

  const filename = book.isbn + '.' + extension;
  const upload = notionRequest('post', '/file_uploads', {
    filename: filename, content_type: blob.getContentType(),
  });
  // A Blob in the payload makes Apps Script send multipart/form-data, as Notion requires here.
  const sent = fetchWithRetry(NOTION_BASE_URL + '/file_uploads/' + upload.id + '/send', {
    method: 'post',
    headers: notionHeaders(),
    payload: { file: blob.setName(filename) },
    muteHttpExceptions: true,
  });
  parseResponse(sent, '노션 파일');
  return { name: filename, type: 'file_upload', file_upload: { id: upload.id } };
}

function statusProperties(status, memo) {
  return { '처리상태': { select: { name: status } }, '처리메모': richText(memo) };
}

function richText(value) {
  return { rich_text: textSegments(value) };
}

/** Notion rejects text over 2,000 characters, so long text is split up. */
function textSegments(value) {
  const chars = Array.from(value || ''); // keeps emoji intact
  const segments = [];
  let current = '';
  chars.forEach((char) => {
    if (current.length + char.length > NOTION_TEXT_LIMIT) {
      segments.push(current);
      current = '';
    }
    current += char;
  });
  if (current) segments.push(current);
  return segments.slice(0, NOTION_MAX_SEGMENTS).map((content) => ({ text: { content: content } }));
}

function readText(property) {
  const parts = (property && (property.rich_text || property.title)) || [];
  return parts.map((part) => part.plain_text).join('');
}

function notionRequest(method, path, payload) {
  const options = {
    method: method,
    headers: notionHeaders(),
    contentType: 'application/json',
    muteHttpExceptions: true,
  };
  const request = payload ? Object.assign({ payload: JSON.stringify(payload) }, options) : options;
  return parseResponse(fetchWithRetry(NOTION_BASE_URL + path, request), '노션');
}

function notionHeaders() {
  return {
    Authorization: 'Bearer ' + getSetting('NOTION_API_KEY'),
    'Notion-Version': NOTION_VERSION,
  };
}

// ---------------------------------------------------------------------- shared

function getSetting(key) {
  const value = PropertiesService.getScriptProperties().getProperty(key);
  if (!value) throw new Error('스크립트 속성이 비어 있습니다: ' + key);
  return value.trim();
}

/** Retries only "slow down" replies (429), where the request was not carried out. */
function fetchWithRetry(url, options) {
  for (let attempt = 1; ; attempt++) {
    const response = UrlFetchApp.fetch(url, options);
    if (response.getResponseCode() !== 429 || attempt === MAX_ATTEMPTS) return response;
    const headers = response.getHeaders();
    const seconds = Number(headers['Retry-After'] || headers['retry-after']) || attempt;
    Utilities.sleep(Math.min(seconds, MAX_RETRY_WAIT_SECONDS) * 1000);
  }
}

function parseResponse(response, serviceName) {
  const code = response.getResponseCode();
  const text = response.getContentText();
  if (code < 200 || code >= 300) {
    throw new Error(serviceName + ' 오류 (HTTP ' + code + '): ' + text.slice(0, 300));
  }
  return JSON.parse(text);
}
```

## 부록 B. YES24 API로 가져올 수 있는 자료

2026년 12월 27일에 [공식 문서](https://developers.yes24.com/docs)와 [공식 샘플 저장소](https://github.com/yes24-AX/yes24-openapi-samples)를 보고 정리했습니다. **지금 사용**은 이 책장이 저장하고 있는 항목입니다.

### B-1. 할 수 있는 조회

| 조회 | 주소 (`/v1` 뒤) | 내용 | 지금 사용 |
| --- | --- | --- | --- |
| 상품 상세 | `/goods/itemDetail` | ISBN13 또는 상품 번호로 한 권 조회 | ✅ |
| 상품 목차 | `/goods/content` | 목차 | ✅ |
| 상품 검색 | `/goods/itemList` | 검색어로 찾기. 국내도서·외국도서·전자책·음반·DVD 구분 |  |
| 작가 정보 | `/goods/author` | 작가 소개, 생년월일, 데뷔작, 작가 페이지 |  |
| 베스트셀러 | `/category/bestseller` | 종합 순위. 성별·연령대별 가능 |  |
| 실시간·일별·월별 순위 | `/category/bestsellerRealtime`, `bestsellerDaily`, `bestsellerMonthly` | 실시간은 상위 100위, 일별·월별은 날짜 지정 |  |
| 특가·스테디셀러 | `/category/bestsellerDeal`, `bestsellerSteady` | 특가 순위, 꾸준히 팔리는 책 |  |
| 신상품 | `/category/newproduct`, `newproductAttention` | 새 책, 편집 기준으로 고른 주목할 새 책 |  |
| 분야 목록 | `/category/list` | 순위·신상품 조회에 쓰는 분야 번호 |  |

분야 목록·순위·신상품은 주소 끝에 `/export`를 붙이면 엑셀 파일로도 받을 수 있습니다.

### B-2. 책 한 권에서 받을 수 있는 항목

| 묶음 | 항목 | 지금 사용 |
| --- | --- | --- |
| 기본 | 제목, 부제, 저자, 출판사, 출간일, ISBN13, 분류 | ✅ |
| 기본 | 원제, 번역서 여부, ISBN10, 상품 유형, 성인물 여부, 시리즈 이름 |  |
| 내용 | 책 소개(없으면 요약), 목차 | ✅ |
| 그림 | 앞표지 | ✅ |
| 그림 | 책등, 뒤표지 (등록되지 않은 책은 대체 그림) |  |
| 모양 | 쪽수 | ✅ |
| 모양 | 무게, 가로·세로·높이, 판형 |  |
| 가격 | 정가, 판매가, YES포인트, 도서정가제 여부 |  |
| 반응 | 별점, 판매지수, 순위 등락 |  |
| 판매 | 판매 상태(판매중 등), 연결된 전자책 링크 |  |
| 링크 | 상품 페이지 | ✅ |
| 링크 | 모바일 페이지, 애드온 수익 링크(신청한 경우) |  |

책에 따라 비어 있는 항목이 있습니다. 문서에는 독자 리뷰 본문이나 내 주문 내역을 가져오는 조회가 없습니다.

### B-3. 사용 한도와 약관

- **한도**: 개발자센터에는 기본 키가 하루 20,000회·초당 10회, 공식 샘플 저장소에는 하루 5,000회·초당 5회로 적혀 있습니다. 코드는 더 적은 쪽에 맞췄습니다. 실제 사용량은 개발자센터의 이용 현황에서 확인합니다.
- **표시 의무**: 책 정보를 보여 주는 화면에 YES24 출처와 상품 페이지 링크를 함께 둡니다.
- **금지**: 대량으로 모아 별도 데이터베이스를 만드는 일, 다른 사람에게 데이터를 나눠 주거나 파는 일, 키를 함께 쓰는 일.
- **가격처럼 바뀌는 정보**는 저장해 두면 금방 낡으므로, 쓰려면 정해진 주기에 맞춰 새로 고쳐야 합니다.

## 부록 C. 영상 내레이션 대본

[영상 대본](https://prod-files-secure.s3.us-west-2.amazonaws.com/68046b18-ba21-4ad4-9672-0fbf6e4e4664/e6addcda-92cb-4497-b024-6c1e3f2fea05/narration.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TPOLLADE%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T025351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDK37Fyoic7%2FrD0QV5IfsQulSo8srPL06eTjm6fEw93WwIhAJxkQHACrOiNxTFg2mGd2z1zgQjQd5AiAXP7ZL%2Bb4ZlPKpcECLP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igz%2BwXb1Y7FpJY9nBwcq6wO5nIc5q1OomFcfNBoW7ADQWE7CnZdxDwvr%2F4IXZOntp2Dy21VsxTLMf23EYw5rxouSOqm9%2BLaigwF6BOgouWIyjO%2B9CDMaC45Rhznhz3wInxIw97io2Udw4h8pIiv9qTAWIv1%2Bb%2BEMyuwW8NvOZhx%2Bb2Lg%2FY6d6eAJVQ%2FNCu%2BRj1rfboMAxvO0AFSN2NlUgPtnFPAujVECtFxbCMeVTEDIySFhfsfWE6s1YWgbdyVKxkinMHg50Jo%2Bew%2Fsx7lPhS0noquCQ1clf4jYaCnSi%2FeeTsrb2XqViOr5UAFMI8F2u4w7AGilwJHwQJgOoO%2FdTg%2FRR0RiblakheHvfdMlsRaQH3UwlRtPXvycIDsOuKESdAYJejbsnoiKunVQL6Fuf7NHBp3yPDlKEkw%2FkBLIPJYb1%2BUMYwNxH49%2FMpKcJW6kNexETChqjPnxx2T6N9Ez2JgqHwYpW1RtZLfg2bwS2T63bLyLTVvb6xk7DganNUWPhdbtasT%2FapThWIHSvZm0%2FeNn3LB%2B3iKnQ6SxVN9Qlfhb7d4SkHxnFt%2BWSgHEfr9IOMpfPhF4QBzdYL8RUoUU6jZs4ADZzFK6Z9WsfWMbUzke4bSYQmMNq0W3SM4dWp8fFq6xmvH8QZsz%2F0%2F2SmE7AQ1Uuy0nZb8XwMRGOzCYmMfZBjqVAVXmsSHr5%2BxBSNzTpgTSO5PyX89HICQXwq1N2xdiXxomQQ3kcsebLnS4UzSLPDhwCixlNl%2FDrD33N1YWa1P1lg71oOckgnhdN6zEPweJGv9TrLN%2BCwT%2F9JDuZPgQuuadZ9pqGVzRVjjbaDsJoG2qzl0pZw5sxpG3gZaroPUz7gvEhpdjyP5zlYB2UglaPkrHMjJyczuY&X-Amz-Signature=a5915550974adfa159ed408922f115ce263029f3d54f689da7fe621f2c5111a9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=aad6792d2c87580b&x-notion-source=api)
