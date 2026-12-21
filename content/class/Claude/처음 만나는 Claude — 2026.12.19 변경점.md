---
title: "처음 만나는 Claude — 2026.12.19 변경점"
date: "2026-12-19T15:24:00.000Z"
author: "Gihyun Park"
lastmod: "2026-12-20"
summary: "2026년 12월 8일부터 19일까지의 Claude 공식 변경 사항을 정리해 사이드바·Sheets·Whiteboards·프로젝트·모델·음성 기능의 변화와 새 기능, 종료된 서비스 및 확인할 사항을 안내합니다."
description: "2026년 12월 8일부터 19일까지의 Claude 공식 변경 사항을 정리해 사이드바·Sheets·Whiteboards·프로젝트·모델·음성 기능의 변화와 새 기능, 종료된 서비스 및 확인할 사항을 안내합니다."
tags: ["잎새 62호"]
image: "images/처음-만나는-Claude-—-2026.12.19-변경점.webp"
comments: false
notion_url: "https://app.notion.com/p/Claude-2026-12-19-43b091c284f68101b1b2e59bcfe325df"
notion_id: "43b091c2-84f6-8101-b1b2-e59bcfe325df"
categories: ["blog", "Claude"]
참고내용: "조사 범위 2026-12-08~12-19 · 출처 claude.com/changelog · Claude Desktop changelog · Claude Code changelog · support.claude.com · Duet·Explore 제외(별도 문서)"
---

{{< youtube ytXaDW1T9y4 >}}

> 📌 조사 범위: 2026-12-08 ~ 12-19 공식 자료([claude.com/changelog](http://claude.com/changelog), Claude Desktop changelog, Claude Code changelog, [support.claude.com](http://support.claude.com/) 도움말, [claude.com/resources](http://claude.com/resources), [anthropic.com/news](http://anthropic.com/news)). [확인] = 공식 문서에 있음, [추정] = 날짜·대상이 모호함. Duet·Explore는 따로 정리한 문서가 있어서 이번 글에서는 뺐어요.

## 한눈에 보기

- **사이드바 '아티팩트(Artifacts)'가 '내 라이브러리(Your library)'로 바뀌었어요 — 채팅과 아티팩트를 한곳에서 찾아요.**
- **Sheets·Whiteboards가 베타를 끝내고 정식 출시됐어요 — Free 플랜도 써요.**
- **새 프로젝트(베타)가 Team·Enterprise만이 아니라 Pro·Max·Ultra에도 차례로 열려요.**
- **소넷 4.6이 Claude Code에서도 빠져서, 개인 플랜에서는 완전히 물러났어요.**
- **음성 기능이 크게 늘었어요 — 받아쓰기 60개·음성 모드 50개 언어, Quick write, 실시간 통역.**

## A. 바뀐 것

1. **사이드바 '아티팩트(Artifacts)' → '내 라이브러리(Your library)' (12-14)** [확인] — 채팅과 아티팩트를 한곳에 모아 보여 줘요. 위치는 프로젝트와 예약됨 사이예요. Free·Pro·Max·Ultra의 웹·데스크톱에만 해당하고, Team·Enterprise와 모바일 앱은 '아티팩트' 그대로예요. [출처](https://claude.com/changelog/your-library)
2. **Sheets 정식 출시 (12-17)** [확인] — 베타가 끝나고 Free를 포함한 모든 플랜에 배포 중이에요. 시트 하나에 채워진 셀이 최대 100만 개까지 돼요(예전 '50만 개 이상'을 바꿔요). 새 기능: Connected sheets(커넥터 데이터로 탭을 채우고 새로고침), Dynamic sheets(슬라이더로 시나리오 보기), Custom visuals(말한 대로 차트 배치), Walkthroughs(큰 시트를 단계별로 안내), 피벗 테이블·필터 보기. 웹·데스크톱·iOS·Android(Claude Code 제외). [변경 기록](https://claude.com/changelog/claude-sheets-is-generally-available) · [도움말](https://support.claude.com/en/articles/18324300)
3. **Whiteboards 정식 출시 (12-17)** [확인] — 베타가 끝나고 Free부터 Enterprise까지 써요. 단 Free는 링크·초대로 공유할 수 없어요. [출처](https://claude.com/changelog/claude-whiteboards-is-now-generally-available)
4. **Claude Design 완전 통합, ****`claude.ai/design`**** 종료 (12-14)** [확인] — 옛 주소는 Claude로 열려요. 디자인은 아무 채팅·Claude Code·내 라이브러리 페이지에서 시작하면 전체 캔버스로 열려요. 모든 플랜. 옛 사이트의 채팅·댓글은 더 읽을 수 없고, 옛 프로젝트는 도움말대로 옮기거나 내려받아야 해요(이후 삭제). [출처](https://claude.com/changelog/claude-design-built-into-claude)
5. **새 프로젝트(베타)가 Pro·Max·Ultra에도 차례로 (대기자 명단)** [확인 / 날짜는 추정] — 12-08 글의 "Team·Enterprise 전용"을 고쳐요. 12-14에는 Move to project(프로젝트로 옮기기) 베타가 나왔어요: 채팅 옵션 메뉴 → Move to project. 되돌릴 수 없고, 새 프로젝트가 열린 Pro·Max·Ultra에서만 돼요. [변경 기록](https://claude.com/changelog/move-chats-into-projects) · [도움말](https://support.claude.com/en/articles/9517075)
6. **소넷 4.6, Claude Code에서도 빠짐 (12-17)** [확인] — Pro·Max·Ultra의 Code 모델 목록에서 없어졌어요(12-08 채팅·Cowork에 이어). 기존 세션은 /model로 Sonnet 5.5로 바꾸면 돼요. Team·Enterprise·API는 그대로예요. [출처](https://support.claude.com/en/articles/18537562)
7. **커넥터로 파일 주고받기 정식 출시 (12-18)** [확인] — 파일을 지원하는 커넥터로 파일을 보내고, 그쪽 파일을 저장할 수 있어요. 앱마다 처음 보낼 때 허락을 물어요. Pro·Max·Ultra는 켜져 있고, Free는 채팅에서만(배포 중), Team·Enterprise는 소유자가 켜요. [출처](https://claude.com/changelog/files-now-work-with-connectors)
8. **음성 언어 확대 (12-17)** [확인] — 받아쓰기 23개 → 60개 언어, 음성 모드 15개 → 50개 언어(영어 외는 베타). 설정 → Capabilities(기능) → Voice(음성) → Spoken language(말하는 언어). 모든 플랜. [출처](https://claude.com/changelog/more-voice-and-dictation-languages)
9. **Cowork Dispatch 종료 (12-11)** [확인] — 대신 클라우드 Cowork나 프로젝트(베타)를 써요. 남은 자료는 설정 → Desktop app(데스크톱 앱)에서 내려받을 수 있어요(최소 30일). [출처](https://claude.com/changelog/dispatch-is-now-retired)
10. **Claude Science 독립 앱 종료 (12-16, Enterprise는 2027-01-08)** [확인] — 이제 `claude.ai/science`에서 켜고, 자료는 `claude.ai/move-claude-science`에서 옮겨요. [출처](https://claude.com/resources/articles/claude-science-easier-to-use-and-share)
11. **데스크톱 동작 변경** [확인]
  - 끊긴 작업·예약 실행이 24시간 안에 이어서 진행돼요(앱 종료·업데이트·충돌 뒤). 그만두려면 Stop(중지) (12-17)
  - 작업 중 보낸 메시지가 사라지지 않고 Retry(다시 시도)와 함께 남아요(12-17). 앱 종료·오프라인 때 보낸 메시지는 되돌아와서 다시 보낼 수 있어요(12-15)
  - Code: /clear 뒤 Undo clear·Redo clear로 대화 복구(12-10), Accept edits 모드에서 mv(파일 옮기기) 전에 물어봄(12-09), 사라진 세션 찾기 Find missing sessions(12-17)

## B. 새로 생긴 기능

| 기능 | 날짜 | 누가 | 어디서/어떻게 |
| --- | --- | --- | --- |
| [Quick write](https://claude.com/changelog/dictate-with-quick-write) (베타) — 다른 앱에서도 받아쓰기 | 12-17 | Free~Ultra | 맥·윈도·리눅스. 설정 → Desktop app → Quick write → Dictate anywhere(어디서나 받아쓰기). 오른쪽 Command(맥)/오른쪽 Ctrl(윈도·리눅스)을 누른 채 말하기. Clean up dictation(받아쓰기 다듬기) 기본 켜짐 |
| [실시간 통역](https://claude.com/changelog/claude-translates-face-to-face-conversations) (베타) | 12-17 | Pro 이상 | iPhone·Android. 휴대폰 하나로 두 사람 대화를 소리 내어 통역, 50개 언어 |
| [음성 모드로 일 맡기기](https://claude.com/changelog/request-work-in-voice-mode) (베타) | 12-11 | Pro·Max·Ultra·Team | 휴대폰·데스크톱·웹·CarPlay. 말로 문서·슬라이드·시트 작업을 맡기고 대화를 계속 |
| [Claude Code 음성 대화](https://claude.com/changelog/voice-conversations-in-claude-code) (베타) | 12-15 | Pro 이상 | 웹·데스크톱. 세션에서 Talk to Claude |
| [홈 화면 위젯 만들기](https://claude.com/changelog/home-screen-widgets-from-claude) (베타) | 12-14 | Pro 이상 | iOS·iPadOS 26.4 이상, Android 12 이상. Claude에게 위젯을 만들어 달라고 요청. 쓸 때마다 사용량에 포함 |
| [Google 계정 여러 개 연결](https://claude.com/changelog/connect-multiple-google-accounts) (베타) | 12-16 | Free·Pro·Max | Gmail·캘린더·드라이브 커넥터에서 Add another account(다른 계정 추가) |
| [Claude 계정으로 플러그인 로그인](https://claude.com/changelog/sign-in-with-claude-is-now-available) (베타) | 12-16 | Free~Team | Sign in with Claude. Airtable, Lucid, [monday.com](http://monday.com/), [WordPress.com](http://wordpress.com/), Zapier 등 22개 플러그인 |
| [브라우저 작업 로그인 저장](https://claude.com/changelog/saved-logins-for-browser-tasks) (베타) | 12-18 | 미국 Pro 이상 | 클라우드 브라우저. Save for next time(다음에도 쓰기), 패스키로 잠금, 매번 승인(Always allow 선택 가능). 은행 대부분·SSO는 제외 |
| [인증 코드 찾아 입력](https://claude.com/changelog/claude-finds-verification-codes) | Team 12-18 (Pro 이상은 이미) | Pro 이상·Team | 연결된 메일 등에서 2단계 인증 코드를 찾아 승인 후 입력(Dismiss / Type it instead / Fill in) |
| [PIN·API 키 보안 입력 양식](https://claude.com/changelog/secure-form-pins-and-api-keys) | 12-18 | — | Cowork 내장 브라우저·Claude in Chrome·클라우드 브라우저. 채팅에 치지 않고 양식에 입력 |
| [Claude 프로필 Max로 확대](https://claude.com/changelog/claude-profiles-on-max-plans) (베타) | 12-15 | Max | 왼쪽 아래 이름 → Create Claude profile(프로필 만들기), 주소는 `claude.ai/u/아이디` |
| PowerPoint·Word용 Claude 개선 | 12-16 | PowerPoint 기능은 Pro 이상 | PowerPoint: 슬라이드 여러 장 동시 생성, 템플릿 스타일 유지. Word: 상대방 수정본에 대한 편집을 추적 변경 하나로 |
| 팀·기업용 소식 | 12-08~12-17 | Team·Enterprise | Motion 정식(12-17), Data 인증 쿼리·실시간 공유 정식(12-17), Auto 모델 라우터 베타(Enterprise, 12-14), Salesforce 정식(12-15), Claude Tag in Slack 정식(12-08) |

## C. 그대로인 것·확인 안 된 것

- **그대로** [확인]: 사이드바 '플러그인(Plugins)'(예전 사용자 지정), 메모리는 설정 → Your Claude, 월간 돌아보기는 설정 → Wellbeing(웰빙) → Reflect, Meetings는 Team·Enterprise, 앱으로 설치(베타), Apple Watch용 Claude.
- **확인 안 됨**: 승인 카드 단축키(Cmd+Enter/Esc), 모델 선택기 위치, Free·Pro 기본 모델. 문서에 이미 있으면 "(앱 버전에 따라 다를 수 있어요)"를 그대로 둬요.

## 바로 해 둘 일

- [ ] 사이드바 **내 라이브러리(Your library)**에서 지난 아티팩트가 잘 보이는지 찾아보기
- [ ] Claude Code 세션이 소넷 4.6이었다면 **/model**로 Sonnet 5.5로 바꾸기
- [ ] Dispatch를 썼다면 설정 → **Desktop app(데스크톱 앱)**에서 자료 내려받기(최소 30일 보관)
- [ ] 설정 → **Capabilities(기능) → Voice(음성)**에서 말하는 언어가 한국어인지 확인하기

## 이번에 고친 장

11개 장 가운데 10개 장에 최신 정보를 반영했어요(02장은 바뀐 내용이 없어요). 고친 문장과 새로 넣은 문장에는 "(2026-12 추가)" 같은 표시가 붙어 있고, 각 문서 맨 끝에 🔄 반영 메모가 있어요.

- [처음 만나는 Claude 01장. 시작·계정·요금제](https://app.notion.com/p/435091c284f681358ba3e729a7f0b6d6) — 무료/유료 표에 Sheets·Whiteboards 정식 출시·무료 플랜 사용(화이트보드 공유는 유료) 추가
- [처음 만나는 Claude 02장. 말 거는 법](https://app.notion.com/p/435091c284f6816ea1c2f5a788fe63f4) — 변경 없음(말 거는 요령이라 이번 변경과 겹치지 않아요)
- [처음 만나는 Claude 03장. 파일·사진·음성](https://app.notion.com/p/435091c284f6813a8953e4cc538a07fb) — 음성 언어 수(받아쓰기 60, 음성 모드 50), Quick write, 실시간 통역, 음성으로 일 맡기기, 커넥터로 파일 보내기 정식
- [처음 만나는 Claude 04장. 나에게 맞추기](https://app.notion.com/p/435091c284f6816da85ffcaa57ea3a40) — 새 프로젝트가 Pro에도 차례로, Move to project. 설정 경로는 그대로
- [처음 만나는 Claude 05장. 결과물 만들기](https://app.notion.com/p/435091c284f6813e98b6ee82136ba78d) — 사이드바 '내 라이브러리', Sheets·Whiteboards 정식·Free, 셀 100만 개, Design 통합 완료·사이트 종료
- [처음 만나는 Claude 06장. 연결하기](https://app.notion.com/p/435091c284f6810a9eefdb6ff757e1b9) — 커넥터 파일 주고받기 정식, Google 계정 여러 개, Sign in with Claude
- [처음 만나는 Claude 07장. 찾아보기](https://app.notion.com/p/435091c284f681e4b748cadab7e50496) — 브라우저 작업: 로그인 저장, 인증 코드, 보안 입력 양식
- [처음 만나는 Claude 08장. 일 맡기기(Cowork)](https://app.notion.com/p/435091c284f681d094c6eb21d4eb94c4) — 예약 작업 표에 '끊긴 실행은 24시간 안에 이어서 진행' 추가
- [처음 만나는 Claude 09장. 스킬](https://app.notion.com/p/435091c284f6815089c0d6ec47f8420a) — Claude Science 앱 종료(플러그인으로), Sign in with Claude
- [처음 만나는 Claude 10장. Code 맛보기](https://app.notion.com/p/435091c284f681bf976ef5e832eac0ce) — 소넷 4.6 Code에서도 제거, 음성 대화, Undo clear, mv 확인
- [처음 만나는 Claude 11장. 안전과 비용](https://app.notion.com/p/435091c284f681fdbcd5f2461b506aa4) — 모델 고르기(소넷 4.6 완전 퇴장), 보안 입력 양식·로그인 저장(비밀번호 주의)

## 출처

- [Your library](https://claude.com/changelog/your-library)
- [Claude Sheets is generally available](https://claude.com/changelog/claude-sheets-is-generally-available) · [Sheets 도움말](https://support.claude.com/en/articles/18324300)
- [Claude Whiteboards is now generally available](https://claude.com/changelog/claude-whiteboards-is-now-generally-available)
- [Claude Design built into Claude](https://claude.com/changelog/claude-design-built-into-claude)
- [Move chats into projects](https://claude.com/changelog/move-chats-into-projects) · [프로젝트 도움말](https://support.claude.com/en/articles/9517075)
- [Sonnet 4.6 모델 변경 도움말](https://support.claude.com/en/articles/18537562)
- [Files now work with connectors](https://claude.com/changelog/files-now-work-with-connectors)
- [More voice and dictation languages](https://claude.com/changelog/more-voice-and-dictation-languages)
- [Dispatch is now retired](https://claude.com/changelog/dispatch-is-now-retired)
- [Claude Science, easier to use and share](https://claude.com/resources/articles/claude-science-easier-to-use-and-share)
- [Dictate with Quick write](https://claude.com/changelog/dictate-with-quick-write)
- [Claude translates face-to-face conversations](https://claude.com/changelog/claude-translates-face-to-face-conversations)
- [Request work in voice mode](https://claude.com/changelog/request-work-in-voice-mode)
- [Voice conversations in Claude Code](https://claude.com/changelog/voice-conversations-in-claude-code)
- [Home screen widgets from Claude](https://claude.com/changelog/home-screen-widgets-from-claude)
- [Connect multiple Google accounts](https://claude.com/changelog/connect-multiple-google-accounts)
- [Sign in with Claude is now available](https://claude.com/changelog/sign-in-with-claude-is-now-available)
- [Saved logins for browser tasks](https://claude.com/changelog/saved-logins-for-browser-tasks)
- [Claude finds verification codes](https://claude.com/changelog/claude-finds-verification-codes)
- [Secure form for PINs and API keys](https://claude.com/changelog/secure-form-pins-and-api-keys)
- [Claude profiles on Max plans](https://claude.com/changelog/claude-profiles-on-max-plans)
- Claude Desktop changelog · Claude Code changelog(데스크톱 동작 변경)
