---
title: "처음 만나는 Claude — 2026.12.26 변경점"
date: "2026-12-26T12:10:00.000Z"
author: "Gihyun Park"
lastmod: "2026-12-27"
summary: "2026년 12월 20~26일 Claude 업데이트에는 새 모델 Sonnet 5.6·Opus 5.6, 3D Builds와 프로젝트 간 메시지 기능, 프로젝트 이전 안내, 유료 플랜 사용량 두 배 혜택, Claude Code 어드바이저 종료 예고 및 데스크톱 앱 수정이 포함되어 있습니다."
description: "2026년 12월 20~26일 Claude 업데이트에는 새 모델 Sonnet 5.6·Opus 5.6, 3D Builds와 프로젝트 간 메시지 기능, 프로젝트 이전 안내, 유료 플랜 사용량 두 배 혜택, Claude Code 어드바이저 종료 예고 및 데스크톱 앱 수정이 포함되어 있습니다."
tags: ["잎새 63호"]
image: "images/처음-만나는-Claude-—-2026.12.26-변경점.webp"
comments: false
notion_url: "https://app.notion.com/p/Claude-2026-12-26-442091c284f6817992afdc88f4fdc417"
notion_id: "442091c2-84f6-8179-92af-dc88f4fdc417"
categories: ["blog", "Claude"]
참고내용: "조사 범위 2026-12-20~12-26(12-18 항목 일부 포함) · 출처 claude.com/changelog · Claude Desktop changelog · Claude Code changelog · support.claude.com · anthropic.com · Duet 변경은 제외(별도 문서)"
---

{{< youtube Wh6e1j0P-hk >}}

> 📌 조사 범위: 2026-12-20 ~ 12-26 공식 자료([claude.com/changelog](https://claude.com/changelog), Claude Desktop changelog, Claude Code changelog, [support.claude.com](https://support.claude.com/) 도움말, [anthropic.com](https://www.anthropic.com/news)). [확인] = 공식 문서에 있음, [추정] = 날짜·대상이 모호함. 지난 글에서 빠진 12-18 항목도 함께 넣었고, Duet은 따로 정리한 문서가 있어서 뺐어요.

## 한눈에 보기

- **새 모델 Sonnet 5.6과 Opus 5.6이 나왔어요 — 무료 플랜은 Sonnet 5.6이 기본이에요.**
- **말로 물건을 설계하는 3D Builds(베타)가 Pro 이상에 생겼어요.**
- **쓰던 프로젝트를 새 버전으로 옮기는 일이 시작됐어요 — 원래 프로젝트는 지우지 마세요.**
- **1월 3일까지 유료 플랜의 사용량이 두 배예요.**
- **Claude Code의 어드바이저(/advisor)는 2027년 1월 5일에 꺼져요.**

## A. 바뀐 것

1. **Sonnet 5.6·Opus 5.6 출시 (12-21)** [확인] — 유료 플랜은 앱과 Claude Code에서 둘 다 쓰고, 무료 플랜은 Sonnet 5.6이 기본이에요(Opus는 유료). 5.5 모델도 아직 쓸 수 있어요. Enterprise는 기본으로 꺼져 있고 소유자가 켜요. [변경 기록](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6) · [발표 글](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
  - Claude Code의 기본 모델은 Opus 5.6이 됐어요(Pro·Max·Ultra·Team). 사용량을 아끼려면 `/model`로 Sonnet 5.6을 골라요. [출처](https://code.claude.com/docs/en/model-config)
  - 생물학·암호·사이버 보안 같은 주제의 일부 요청은 안전장치 때문에 이전 모델이 대신 답하고, 화면에 알림이 떠요. 고장이 아니에요.
2. **프로젝트를 새 버전으로 옮기기 시작** [확인 / 날짜는 추정] — 일부 Pro·Max·Ultra 사용자부터 쓰던 프로젝트가 새 버전으로 옮겨져요. 지침·파일·대화·예약 작업이 함께 옮겨지고, 최근 30일 안에 쓴 프로젝트가 있으면 먼저 메일로 알려 줘요. **옮긴 뒤에도 원래 프로젝트는 지우지 마세요.** 지우면 그 안의 대화가 새 프로젝트에서도 사라져요. [도움말](https://support.claude.com/en/articles/9517075)
3. **Claude Code 어드바이저 종료 예고 (2027-01-05)** [확인] — 더 센 모델에게 조언을 받던 실험 기능이에요. 새 모델이 좋아져서 대부분의 일에는 필요 없어졌다는 설명이에요. 당분간은 환경 변수로 다시 켤 수 있어요. [변경 기록](https://claude.com/changelog/claude-code-advisor-turns-off-by-default) · [문서](https://code.claude.com/docs/en/advisor)
4. **데스크톱 앱 수정 (12-22)** [확인] — [출처](https://claude.com/docs/cowork/changelog)
  - 맥에서 한글을 입력한 바로 뒤에 ⌘V·⌘A·⌘Z가 첫 번째에 안 먹던 문제를 고쳤어요
  - 작업이 시작되지 못했을 때 보낸 메시지가 사라지던 문제를 고쳤어요
  - 맥에서 만든 zip에, 내려받지 않은 iCloud·구글 드라이브·원드라이브 파일이 빈 파일로 들어가던 문제를 고쳤어요

## B. 새로 생긴 기능

| 기능 | 날짜 | 누가 | 어디서/어떻게 |
| --- | --- | --- | --- |
| [3D Builds](https://claude.com/changelog/design-3d-parts-in-claude) (베타) — 말로 물건 설계하기 | 12-21 | Pro·Max·Ultra | 채팅에서 "3D Builds로 만들어 줘" 또는 사이드바 Your library(내 라이브러리)의 + → 3D Builds. 설정 → Capabilities(기능)에서 클라우드 코드 실행·파일 만들기를 켜야 해요. 고치기(Change), 시험(Try it), 만들기(Build it), 내보내기(STL·3MF·STEP). 강도 시험은 추정치예요. 사용량은 보통 채팅보다 많아요. [도움말](https://support.claude.com/en/articles/19151300) |
| [프로젝트끼리 메시지](https://claude.com/changelog/projects-can-message-each-other) (베타) | 12-22 | Pro·Max·Ultra(새 프로젝트) | 한 프로젝트가 다른 프로젝트에 결정·질문·일을 전해요. 처음 보낼 때 Allow once(한 번만)·Always allow(계속)·Deny(거절)로 물어요. 프로젝트 설정에서 끌 수 있어요 |
| [연말 사용량 2배](https://support.claude.com/en/articles/19096155) (기간 한정) | 12-21~1-3 | Pro·Max·Ultra·Team·좌석형 Enterprise | 미국 태평양 시간 1월 3일 오후 4시까지 자동 적용. 쓴 양이 5시간·주간 한도에 절반만 계산돼요. 개인 계정은 12-21 오전 10시(태평양 시간) 전에 만든 계정만. 무료 플랜과 API·사용 크레딧은 제외 |
| [Personal Finance 프라이버시 모드](https://claude.com/changelog/personal-finance-privacy-mode) (베타) | 12-18 | 미국 Pro·Max·Ultra | 재정 화면의 잔액을 가려요(채팅은 안 가려져요). 웹·데스크톱: Personal Finance → 점 3개 메뉴 → Turn on privacy mode. 휴대폰: Personal Finance → Settings → Privacy mode |
| Claude Code에서 커넥터로 파일 주고받기 | 12-21 | Claude Code 사용자(Team·Enterprise는 소유자가 켬) | 내 컴퓨터 파일을 커넥터로 보내고 받아요. 앱마다 처음 보낼 때 물어요. [출처](https://code.claude.com/docs/en/changelog) |
| 개발자·관리자용 소식 | 12-18~12-21 | API·관리자 | Sonnet 5.6은 생각하기가 항상 켜짐, 구조화 출력이 스키마 일치를 보장하지 않음. Auto 모드는 2027-02-16부터 서버 쪽 안전 검사가 필수라 [앱 업데이트](https://claude.com/changelog/auto-mode-changes-february-16)가 필요해요 |

## C. 그대로인 것·확인 안 된 것

- **그대로** [확인]: 내 라이브러리(Your library), Sheets·Whiteboards 정식 출시, 음성 언어 수(받아쓰기 60·음성 모드 50).
- **확인 안 됨**: 유료 플랜 채팅의 기본 모델, 모델 메뉴에서 5.5가 놓이는 자리, 기존 예약 작업의 모델이 5.6으로 저절로 바뀌는지. 내 화면에서 한 번 확인해 주세요.

## 바로 해 둘 일

- [ ] 입력창 아래 **모델 메뉴**에서 Sonnet 5.6이 보이는지 확인하기
- [ ] **예약 작업**이 어떤 모델로 도는지 하나씩 열어 보기
- [ ] 프로젝트가 새 버전으로 옮겨졌다면 **원래 프로젝트는 지우지 않기**
- [ ] 미뤄 둔 큰 정리 작업이 있다면 1월 3일 전에 해 보기(유료 플랜)

## 이번에 고친 장

11개 장 가운데 6개 장에 최신 정보를 반영했어요. 고친 문서 맨 끝에 🔄 반영 메모가 있어요.

- [처음 만나는 Claude 01장. 시작·계정·요금제](https://app.notion.com/p/435091c284f681358ba3e729a7f0b6d6) — 무료 플랜 기본 모델 Sonnet 5.6
- [처음 만나는 Claude 04장. 나에게 맞추기](https://app.notion.com/p/435091c284f6816da85ffcaa57ea3a40) — 프로젝트 옮기기(원래 프로젝트 지우지 않기), 프로젝트끼리 메시지
- [처음 만나는 Claude 05장. 결과물 만들기](https://app.notion.com/p/435091c284f6813e98b6ee82136ba78d) — 3D Builds 추가
- [처음 만나는 Claude 08장. 일 맡기기(Cowork)](https://app.notion.com/p/435091c284f681d094c6eb21d4eb94c4) — 예약 작업에서 바꿔 둘 모델 이름을 Sonnet 5.6으로
- [처음 만나는 Claude 10장. Code 맛보기](https://app.notion.com/p/435091c284f681bf976ef5e832eac0ce) — Code 기본 모델 Opus 5.6
- [처음 만나는 Claude 11장. 안전과 비용](https://app.notion.com/p/435091c284f681fdbcd5f2461b506aa4) — 모델 고르기를 5.6 기준으로, 어드바이저 종료 예고

## 출처

- [Claude Opus 5.6 and Claude Sonnet 5.6](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6) · [발표 글](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [Claude Code 모델 설정](https://code.claude.com/docs/en/model-config)
- [Introducing Claude 3D Builds](https://claude.com/changelog/design-3d-parts-in-claude) · [3D Builds 도움말](https://support.claude.com/en/articles/19151300)
- [Projects can now message each other](https://claude.com/changelog/projects-can-message-each-other) · [프로젝트 도움말](https://support.claude.com/en/articles/9517075)
- [Holiday 2026 usage promotion](https://support.claude.com/en/articles/19096155)
- [The experimental advisor turns off in January](https://claude.com/changelog/claude-code-advisor-turns-off-by-default)
- [Privacy mode for Personal Finance](https://claude.com/changelog/personal-finance-privacy-mode)
- [Auto mode changes on February 16, 2027](https://claude.com/changelog/auto-mode-changes-february-16)
- [Claude Desktop 변경 기록](https://claude.com/docs/cowork/changelog) · [Claude Code 변경 기록](https://code.claude.com/docs/en/changelog)
