# 협력 보고서 (Collaboration Report)

> **언제 읽는가**: 작업을 시작할 때 **매번**. 지금 누가 무엇을 하는 중인지, 어디에
> 착수 기록을 쓸지가 여기 있습니다.
>
> **필수 규칙은 [CLAUDE.md](../CLAUDE.md) 입니다** (Claude Code 가 자동으로 읽습니다 ·
> 다른 도구는 저장소 뿌리의 `AGENTS.md` — 같은 파일을 가리키는 심볼릭 링크입니다).
>
> **관련 문서**: 사용법은 [manual.md](manual.md) · 적용된 기능은 [features.md](features.md) ·
> 문제 해결 이력은 [issue_report.md](issue_report.md) · 배포는 [github-actions-deploy.md](github-actions-deploy.md) ·
> 호스팅은 [cloudflare_build.md](cloudflare_build.md) · SEO 진단은 [감사보고서_20260904.md](감사보고서_20260904.md) ·
> 테마 커스터마이징은 [../JIWU_Hugo_Customization_Guide.md](../JIWU_Hugo_Customization_Guide.md).

**최근 갱신**: 2026-09-04 · 갱신자: Claude (Agent-C, Opus 5) · 기준 커밋: `f458773`

> 이 문서의 협업 규칙 틀은 다른 프로젝트(sermon-presentation)의 `collaboration-report.md`
> 에서 가져왔습니다. 0~1장의 협업 방식은 유지하고, **2장 이하는 이 프로젝트(Hugo 정적
> 사이트 · 라이브 서비스) 내용으로 다시 썼습니다.**

---

## 0. 이 문서 사용 규칙

**필수 규칙은 [CLAUDE.md](../CLAUDE.md) 에 있습니다** — 착수 기록, 23:30 자동 커밋 함정,
절대 하지 않는 것, 어디를 고치는가, 검증, 커밋. Claude Code 는 그 파일을 **자동으로
읽습니다.** 이 문서를 열기 전에 이미 읽었을 것입니다.

**이 문서는 "지금 누가 무엇을 하는 중인가" 를 담습니다.** 규칙이 아니라 상태입니다.

| 장 | 무엇 | 언제 |
|---|---|---|
| 4장 작업 보드 | 항목별 상태(🔴🟡🟢⚪)·담당·날짜 | **착수 전** 확인하고 `🟡` 로 바꾼다 |
| 5장 파일 점유 | 다른 Agent 가 만지는 파일 | 겹치면 6장에 메모를 남기고 조율 |
| 6장 인계 메모 | 다음 Agent 에게 넘길 것 · 이 프로젝트의 관례 | 중단·인계할 때 |
| **8장 진행 중 로그** | 착수 3줄 · 중단 지점 | **파일을 만지기 전에 쓴다** (필수) |

작업이 끝나면 4장을 `🟢 완료` 로 바꾸고 **7장에 한 줄로 남깁니다** — 무엇을·왜·
**어떻게 검증했는지**. 주장만 쓰지 않습니다.

### 0.1 규칙은 CLAUDE.md 로 옮겼습니다

이 문서가 **매번 읽는 문서**인데 규칙까지 담으면 정작 착수할 때 봐야 할 4장(보드)과
8장(진행 중 로그)이 뒤로 밀립니다. 그래서 **규칙은 [CLAUDE.md](../CLAUDE.md) 로,
상태는 이 문서로** 나눴습니다 (2026-09-04).

CLAUDE.md 에서 특히 확인할 것 — 요약만 옮겨 둡니다:

| 규칙 | 한 줄 |
|---|---|
| **착수 기록** (규칙 A·B·C) | 파일을 만지기 **전에** 8장에 3줄. 단계마다 `다음 단계:` 갱신 — 마지막 갱신 지점이 곧 중단 지점 |
| **★ 23:30 자동 커밋** | `auto_push.sh` 가 `git add -A` 로 **미완성 작업까지 매일 밤 라이브에 배포**한다. 마치기 전 `git status --short` |
| **절대 하지 않는 것** | `update-repos` 실행 · `content/` 일괄 덮어쓰기 · 테마 직접 수정 · 옛 URL 끊기 · 비밀값 커밋 |
| **검증** | `pnpm run build` — 정적 사이트라 이게 사실상 유일한 관문 |

### 0.4 협업 전제

| 항목 | 결정 |
|---|---|
| 실행 환경 | **모든 Agent 가 사용자의 같은 맥·같은 저장소**에서 작업 |
| 브랜치 | **`main` 직통 + 작게 자주 커밋** (0.3 때문에 더욱) |
| 커밋 메시지 | 일일 콘텐츠는 `20260904` 형식 · 그 외는 `feat:`·`fix:`·`docs:`·`style:` |
| Agent 명명 | **계정 이니셜** (`Agent-C` 등) |
| 저장소 | `github.com/ccumgol/jiwumission` · 공개 · `main` |

---

## 1. 참여자 및 역할 기록

### 협업의 취지 — 사용량 한도 이어달리기

이 프로젝트의 협업은 **다른 회사의 AI 가 아니라, 같은 Claude Code 의 다른 계정**입니다.
시간 한도·주간 한도에 걸리면 며칠 동안 작업이 멈추므로, **계정을 바꿔 이어서** 작업합니다.

그래서 이 문서의 목적은 "여러 AI 의 조율" 이 아니라 **이어달리기 배턴**입니다.
0.1 의 선행 기록(규칙 A)이 특히 중요합니다 — 한도는 예고 없이 걸립니다.

| 참여자 | 담당·기여 | 최근 작업일 |
|---|---|---|
| **사용자 (박기현 / 소유자)** | 사역 방향·우선순위 결정, 원고 집필(QT·강좌·잎새 소식지), 정책 판단(AI 크롤러·저작권), 실제 화면 검증 | 계속 |
| **Agent-C / Claude** (Opus 5) | SEO 종합 감사([감사보고서_20260904.md](감사보고서_20260904.md)) · 협업 문서 이식(이 문서) | 2026-09-04 |

> 이 프로젝트는 **라이브 사이트가 깨지는 것이 최악의 결과**입니다. 편의 기능이라도
> 빌드를 막거나 기존 URL 을 끊지 않는지 먼저 확인하고 넣습니다.

---

## 2. 프로젝트 현재 상태 요약

| 항목 | 상태 |
|---|---|
| 무엇인가 | JIWU Mission(Jesus Is With Us) 네트워크의 사역 홈페이지 **jesusiswith.us** — 오늘의 QT, 성경개론, 강좌, 일간 IT뉴스, 잎새 소식지 |
| 기술 | **Hugo Extended**(로컬 v0.164.0) · 테마 **Hugoplate**(Hugo Modules) · Tailwind CSS v4 · pnpm |
| 호스팅 | **Cloudflare Pages** + Cloudflare DNS. 커스텀 도메인 `jesusiswith.us` |
| 배포 | `main` push → **GitHub Actions**(`deploy-cloudflare.yml`)가 빌드 후 wrangler 로 업로드. 예전 방식인 Cloudflare 웹훅(`scheduled-publish.yml`)은 **수동 실행만** 남김(2026-07-31) |
| 콘텐츠 규모 | 마크다운 **876개** (bible 535 · digest 188 · class 142 · 기타 11) → 빌드 결과 HTML 1,420개 · sitemap **1,054 URL** |
| 자동화 | ① 예약 작업(AI)이 매일 밤 IT뉴스·QT 원고 작성 ② **매일 23:30 `auto_push.sh` 가 커밋·푸시**(0.3) ③ push 감지 배포 |
| 테스트 | **없음.** 정적 사이트라 `hugo` 빌드 성공 여부가 사실상의 유일한 관문 |
| 문서 | manual(사용법) · features(적용 기능) · issue_report(34건 해결 이력) · github-actions-deploy · cloudflare_build · plan-ai-workflow-series(기획 보류) · 감사보고서_20260904(SEO) + 저장소 뿌리의 커스터마이징 가이드·트러블슈팅 리포트 |
| 최근 진단 | **SEO Health Score 56/100** (2026-09-04). 콘텐츠 품질은 높은데 canonical·schema·meta 가 통째로 빠져 있음 → 4.1 |

### 이 프로젝트를 처음 만지는 Agent 가 먼저 알아야 할 것

```bash
pnpm install          # 또는 npm install
pnpm run dev          # themeGenerator + hugo server (초안 포함 미리보기)
pnpm run build        # 프로덕션 빌드 → public/  (배포와 같은 명령)
```

- **`pnpm run build` 가 통과하는지가 유일한 자동 검증입니다.** 레이아웃·설정·프론트매터를
  건드렸으면 반드시 돌립니다. 빌드가 깨지면 배포가 실패하고 사이트는 옛 판에 머뭅니다.
- **테마는 Hugo Module 입니다** — `themes/` 가 아니라 `config/_default/module.toml` 과
  `_vendor/` 를 통해 들어옵니다. 테마 파일을 직접 고치지 말고 `layouts/` 에서 덮어씁니다
  (Hugo 의 lookup order 가 프로젝트 `layouts/` 를 우선합니다).
- **디자인 토큰은 `data/theme.json`** 에서 나옵니다. `scripts/themeGenerator.js` 가
  `assets/css/generated-theme.css` 로 바꿔 줍니다. CSS 변수를 손으로 고치지 마세요
  (`.agent/hugoplate-best-practices/SKILL.md` — **`.gitignore` 대상이라 클론에는 없습니다**).
- **⚠️ 운영 설정은 저장소 뿌리의 `hugo.toml` 입니다.** README·manual 은
  `config/_default/hugo.toml` 이라고 적어 두었지만 **그런 파일은 없습니다**(실측).
  `config/_default/` 에 있는 것은 `params.toml`(테마 토글·정렬) · `menus.toml`(메뉴) ·
  `module.toml`(테마 모듈) · `languages.toml` · `security.toml` 뿐이고,
  `config/development/hugo.toml` 은 개발 서버 전용입니다.
- **`static/` 에 둔 것만 배포본에 그대로 실립니다** — `_redirects`(옛 주소 301) ·
  `_headers`(보안 헤더) · `CNAME` · `admin/`(브라우저 관리자 패널). `content/` 에 두면 안 됩니다.
- **`buildFuture = true`** 입니다. 미래 날짜 글도 지금 빌드·배포됩니다(12월 QT 스텁이
  이미 라이브인 이유 — 4.1 M-3).
- **타임존이 `America/New_York`** 입니다. 날짜 계산이 얽힌 화면을 고칠 때 KST 와
  어긋나 생긴 사고가 이미 있었습니다 ([issue_report.md](issue_report.md) Issue 30).

---

## 3. 완료된 작업

이 저장소는 **git 이력이 곧 작업 이력**입니다 (`git log --oneline`). 제작 과정에서
겪은 문제와 판단 근거는 별도 문서에 이미 쌓여 있습니다:

- [issue_report.md](issue_report.md) — 문제 34건의 원인·해결·맥락
- [../JIWU_Hugo_Customization_Guide.md](../JIWU_Hugo_Customization_Guide.md) — 커스터마이징 19건
- [features.md](features.md) §10 — 2026-07-31 점검 6건 조치 완료

**이 문서는 이력을 복제하지 않습니다.** 새 작업의 결과는 7장에 한 줄로 남기고,
자세한 내용은 위 문서 중 맞는 곳에 씁니다 (겹치는 문서를 새로 만들지 않습니다).

---

## 4. 작업 보드 (Work Board)

상태: 🔴 미착수 · 🟡 진행중 · 🟢 완료 · ⚪ 보류(의도적)

### 4.1 SEO 감사 조치 (SEO-AUDIT-2026-09-04, Agent-C)

근거: [감사보고서_20260904.md](감사보고서_20260904.md). sitemap 1,054 URL 구조 분석 +
152개 페이지 실측 크롤링. **아직 아무것도 고치지 않았습니다 — 전부 미착수입니다.**

> 순서에 의존 관계가 있습니다. **C-1(canonical) 이 C-2·C-3·H-1 의 선행 조건**입니다.
> canonical 이 없으면 스키마의 `@id` 에 쓸 정본 URL 자체가 없습니다.

| 순서 | ID | 항목 | 상태 | 담당 |
|---|---|---|---|---|
| 0 | **S-0** | **Search Console 등록** (`google-site-verification` 메타 없음) | 🔴 미착수 | — |
| 1 | **C-1** | **canonical 태그가 전 사이트에 0건** — Hugoplate canonical 파셜 비활성 | 🔴 미착수 | — |
| 2 | **C-2** | `www.jesusiswith.us` 가 전 사이트를 중복 서빙 (301 없음) → 최대 2,108 중복 URL | 🔴 미착수 | — |
| 3 | **C-3** | 오늘의 QT **366개**가 홈페이지 meta description 을 그대로 상속 | 🔴 미착수 | — |
| 4 | **H-4** | 허브 4곳(`/contact/`·`/bible/`·`/class/`·`/digest/`)에 `this is meta description` 플레이스홀더가 배포됨 | 🔴 미착수 | — |
| 5 | **H-5** | `robots.txt` 에 `Sitemap:` 지시문 없음 (한 줄) | 🔴 미착수 | — |
| 6 | **H-2** | robots.txt 는 AI 크롤러 전부 차단 · llms.txt 는 발행 중 → **모순** | ⚪ **사용자 정책 결정 대기** | 사용자 |
| 7 | **H-1** | JSON-LD 구조화 데이터 **0건** (Organization·Article·BreadcrumbList·Course) | 🔴 미착수 | — |
| 8 | **H-3** | 태그·카테고리 아카이브 **182개**가 홈 title/description 사용 | 🔴 미착수 | — |
| 9 | **M-1** | 모바일 홈 전체화면 인터스티셜 (매 방문 재노출) | 🔴 미착수 | — |
| 10 | **M-2** | LCP 배너 이미지 `width`/`height` 가 값 없이 비어 있음 → CLS | 🔴 미착수 | — |
| 11 | **M-3** | 얇은 콘텐츠 3군집 — 12월 QT 스텁 31개 · 이슬비카드 30/33 · 테마 데모 문구 잔존 | 🔴 미착수 | — |
| 12 | **M-7** | sitemap `lastmod` 에 미래 날짜 95건 | 🔴 미착수 | — |
| 13 | **M-8** | 저자·기관 소개 페이지 부재 (`/authors/gihyun-park/` 404 · `/about/` 404) | 🔴 미착수 | — |
| 14 | **M-4·M-5** | 이중 언어가 클라이언트 JS 토글뿐 → hreflang 0건 · H1 중복 | ⚪ **보류 (조건부)** | 영문 도달이 목표일 때만 |
| 15 | **M-6** | 해시 파일명 정적 자산 캐시가 4시간 (`immutable` 가능) | 🔴 미착수 | — |
| 16 | **L-\*** | og:image / twitter:card 전 페이지 부재 · `twitter:creator` 무효 핸들 · llms-full.txt 9.6MB · RSS 1.4MB · 테스트 페이지 색인 가능 | 🔴 미착수 | — |

**H-2 를 왜 사용자에게 넘겼나** — 세 선택지(A 도달 우선 · B 보호 우선 · C 현행 모순)
중 어느 쪽이든 **일관되기만 하면** 됩니다. 문서선교라는 목적만 보면 A 가 자연스럽지만,
성서유니온 매일성경 본문 재사용 권한이 얽혀 있어 **소유자의 결정 사항**입니다.

**⚠️ robots.txt 는 이 저장소에 없습니다** (실측: `static/`·`layouts/` 어디에도 없음).
지금 서빙되는 robots.txt 는 **Cloudflare 관리형 규칙이 자동 삽입한 것**입니다.
→ H-5·H-2 를 고치려면 저장소가 아니라 **Cloudflare 대시보드**를 봐야 합니다.
저장소에 `static/robots.txt` 를 만들면 어느 쪽이 이기는지 먼저 실측하세요.

### 4.2 콘텐츠 · 자동화

| ID | 항목 | 상태 | 비고 |
|---|---|---|---|
| A-1 | 예약 작업(AI) 일간 IT뉴스·QT 자동 생성 | 🟢 운영 중 | 원고 주체가 사람이 아님 (0.2) |
| A-2 | `auto_push.sh` 매일 23:30 커밋·푸시 | 🟢 운영 중 | **0.3 함정 확인 필수** |
| A-3 | GitHub Actions → Cloudflare Pages 배포 | 🟢 운영 중 | `deploy-cloudflare.yml` |
| A-4 | 06:00 KST 재빌드 | ⚪ **의도적 중단** | 불필요 확인 후 주석 처리 (2026-07-31, features.md §10-6) |
| A-5 | `updateRepos.js` | ⛔ **실행 금지** | 큐레이션 소실 위험 (0.2-3) |
| A-6 | `link_qt_to_overview.py` — 성경개론에 QT 링크 삽입 | 🟢 수동 실행 | QT 원고를 더 채운 뒤 재실행. 여러 번 돌려도 안전 |
| A-7 | 12월 QT 31개 "(작성 예정)" 스텁 | 🔴 원고 미작성 | `buildFuture=true` 라 이미 라이브·색인 가능 (M-3) |
| A-8 | 잎새 소식지 — Canva 연동 | 🟢 운영 중 | 47호까지 발행 (manual.md §17) |

### 4.3 품질 · 기술부채

| 항목 | 상태 | 비고 |
|---|---|---|
| **Hugo 판 어긋남 — 로컬 빌드가 깨져 있다** | 🔴 **미수정 (2026-12-13 실측)** | Homebrew 가 로컬 Hugo 를 **0.171.1** 로 올렸는데(BuildDate 2026-12-05) **테마 모듈이 0.165.0 까지만 지원**한다(`Module "project" is not compatible with this Hugo version: 0.158.0/0.165.0 extended`). 0.171 은 ① `security.exec.allow` 기본값에 `tailwindcss` 가 없고 ② 통과시켜도 tailwind 가 `/Library/Application Support/Apple/AssetCache/Data` 에서 permission denied 로 죽는다 → **`pnpm run build` 가 로컬에서 실패한다.** CI 는 0.164.0 을 내려받아 쓰므로 **배포는 정상**(12-13 배포 성공). 검증이 필요하면 CI 와 같은 판을 받아서 쓴다 — `gh release download v0.164.0 --repo gohugoio/hugo --pattern 'hugo_extended_0.164.0_darwin-universal.pkg'` → `pkgutil --expand-full <pkg> expanded` → `expanded/Payload/hugo`(설치하지 않음). **`security.toml` 에 `exec.allow` 를 손으로 넣지 말 것** — 기본 목록을 통째로 덮어써서 CI(0.164)의 sass·go·git·postcss 가 함께 막힐 수 있다 |
| 자동 테스트 | 🔴 없음 | 정적 사이트. `pnpm run build` 성공이 사실상의 유일한 관문 |
| lint | 🟡 부분 | `prettier` 는 devDependency 에 있고 `pnpm run format` 가능. `.markdownlint.json`·`.jshintrc` 존재하나 CI 에 물려 있지 않음 |
| CI 검사 | 🔴 없음 | Actions 는 **배포만** 한다. PR 빌드 검사·링크 검사 없음 |
| `image-optim` 브랜치 | ⚪ 정리 대상 | `main` 대비 앞선 커밋 없음 (실측 `git log main..image-optim` 0건) — 이미 병합된 잔여 브랜치 |
| **문서의 설정 파일 경로가 틀림** | 🔴 미수정 | README·manual 이 `config/_default/hugo.toml` 을 가리키지만 **그 파일은 없다.** 실제 운영 설정은 **저장소 뿌리의 `hugo.toml`** 이고, `config/_default/` 에는 `params`·`menus`·`module`·`languages`·`security` 만 있다 (`config/development/hugo.toml` 은 개발용) |
| `.agent/`·`.claude/` 가 `.gitignore` | ⚪ 확인함 | 그래서 `.agent/hugoplate-best-practices/SKILL.md` 는 **새로 클론한 Agent 에게는 없습니다.** 필요하면 사용자에게 받으세요 |

### 4.4 사용자 결정 대기

> 답이 정해지면 이 목록에서 지우고 해당 장에 반영해 주세요.

1. **AI 크롤러 정책** (H-2) — A 도달 우선 / B 보호 우선 / C 현행. 4.1 참조.
2. **영문 콘텐츠 도달** (M-4) — `/en/` 다국어 분리에 투자할지, 현 JS 토글 유지할지.
   유지하면 이미 쓴 영문 자산은 검색에서 회수되지 않습니다.
3. **이슬비카드 30장** (M-3) — 카드별 전도 활용 가이드 2~3문단을 붙일지, 색인에서 뺄지.
4. **CI 도입** — push 마다 `pnpm run build` 만 돌리는 검사를 넣을지 (배포 실패를 미리 잡음).
5. **`plan-ai-workflow-series.md`** — 집필 보류 중(2026-07-31). 재개할지.

---

## 5. 파일별 점유 현황 (충돌 방지)

같은 파일을 만질 때는 6장에 메모를 남기세요.

| 파일 | 주의 |
|---|---|
| **`hugo.toml` (저장소 뿌리)** | **운영 설정의 진짜 위치.** `baseURL`·`title`·`buildFuture`·`timeZone`·`outputs` 가 전부 여기 있다. 문서가 `config/_default/hugo.toml` 이라고 잘못 적어 두었으니 속지 말 것 (4.3) |
| `config/_default/params.toml`·`menus.toml`·`module.toml` | 테마 토글·정렬 · 메뉴 계층 · **테마 모듈 선언.** `module.toml` 을 고치면 테마 자체가 바뀐다 |
| `data/theme.json` | 디자인 토큰의 **유일한 원본**. CSS 변수를 손으로 고치면 다음 빌드에 덮인다 |
| `layouts/partials/basic-seo.html` | **canonical·og·schema 가 들어갈 자리** (4.1 C-1·H-1). 전 페이지가 지나간다 |
| `layouts/bible/daily-bible/` | QT 366개의 레이아웃. `single.dailybiblejson.txt` 는 팝업이 읽는 데이터 출력 |
| `static/_redirects` | **옛 주소 301.** 지우면 `/databank/*`·`/blog/*` 옛 링크가 전부 죽는다 |
| `static/_headers` | 보안 헤더. HSTS preload 가 걸려 있어 되돌리기가 어렵다 |
| `static/admin/` | 브라우저 관리자 패널. **여기서 커밋하면 로컬과 충돌한다** — 작업 전 `git pull` (issue_report Issue 16) |
| `scripts/auto_push.sh` | **유일한 원본.** `~/.scripts/auto_push.sh` 는 심볼릭 링크다. 여기만 고치면 된다 |
| `scripts/updateRepos.js` | ⛔ **실행 금지** (0.2-3) |
| `.github/workflows/deploy-cloudflare.yml` | 깨지면 배포가 멈춘다. `HUGO_VERSION` 은 4.3 참조 |
| `content/**` | **사용자 원고 + 예약 작업 산출물.** 일괄 치환·덮어쓰기 금지 |
| `README.md`·`docs/*` | 동작을 바꾸면 **문서도 같이** 갱신 (사실 불일치 주의) |

---

## 6. 인계 메모 / 다음 Agent 에게

### 바로 이어서 하기 좋은 작업 (권장 순서)

1. **S-0 Search Console 등록** — 이게 사실상 0단계입니다. 등록하지 않으면 아래 작업의
   효과를 볼 지표 자체가 없습니다. `layouts/partials/basic-seo.html` 에 메타 한 줄.
2. **C-1 canonical 파셜 활성화** — 나머지 중복 이슈의 선행 조건. 하루짜리 작업이고
   C-2·C-3 를 대부분 자동 완화합니다.
   검증: 배포 후 임의 20개 URL 에서 `curl -s <url> | grep canonical` 이 20/20 매칭.
3. **H-4 플레이스홀더 4건 + H-5 Sitemap 한 줄** — 각 5분. 즉시 효과.
   단, H-5 는 robots.txt 가 Cloudflare 관리형이라 대시보드를 봐야 합니다 (4.1 각주).
4. **C-3 QT description 템플릿** — 사이트의 35%(366 URL)의 스니펫이 한 번에 바뀝니다.
   콘텐츠 추가 작업 없이 front matter 템플릿 한 줄.
5. **H-1 스키마** — C-1 이후에. Organization → Article → BreadcrumbList 순.
   ⚠️ FAQPage 는 넣지 마세요 (Google 이 2026-05-07 폐지).

### 작업 시 지켜야 할 이 프로젝트의 관례

- **밤 11시 30분을 기억합니다.** 미완성 수정을 남겨 두면 자동으로 배포됩니다 (0.3).
  마치기 전 `git status --short` 로 잔여물을 확인합니다.
- **라이브를 먼저 재고 고칩니다.** 이 프로젝트의 판단은 실측에서 나와야 합니다 —
  감사보고서의 모든 숫자는 152개 페이지를 실제로 크롤링해서 나온 것입니다.
  "좋아 보인다" 로 정하지 마세요.
- **기존 URL 을 끊지 않습니다.** 폴더를 옮기면 `static/_redirects` 에 301 을 함께 넣습니다.
  이미 `/databank/*`·`/blog/*` 두 차례 개편의 부채가 거기 쌓여 있습니다.
- **테마를 직접 고치지 않습니다.** Hugo Module 이라 다음 `hugo mod get -u` 에 덮입니다.
  프로젝트 `layouts/` 에서 같은 경로로 덮어쓰세요.
- **검증은 빌드로**:
  ```bash
  pnpm run build            # 배포와 같은 명령. 여기서 깨지면 배포도 깨진다
  ```
- **화면 확인은 직접**: 사용자에게 "확인해 보세요" 라고 하지 말고, 로컬 서버
  (`pnpm run dev`) 나 라이브 URL 을 Agent 가 직접 열어 재고 결과로 보여 줍니다.
- **배포 반영을 기다립니다.** push 후 GitHub Actions 빌드 + Cloudflare 전파까지
  시간이 걸립니다. **HTML 은 `max-age=0, must-revalidate`** 라 새로고침이면 되지만,
  해시가 붙은 CSS/JS 는 최대 4시간 캐시됩니다 (4.3 M-6). "안 바뀐 것 같다" 의 흔한 원인.
- **문서 동시 갱신**: 동작을 바꾸면 README·features·manual 의 해당 문구도 고칩니다.
  지금도 Hugo 판 표기가 문서마다 어긋나 있습니다 (4.3).
- **비밀값은 GitHub Secrets 에.** `CLOUDFLARE_PAGES_DEPLOY_HOOK`·API 토큰을 저장소에
  넣지 않습니다. 과거에 Secret Scanning 경고가 실제로 났습니다 (issue_report Issue 23).

---

## 7. 변경 이력 (이 문서)

| 날짜 | 갱신자 | 내용 |
|---|---|---|
| 2026-12-31 | Agent-C | Hugo 테마 가이드 재수집 (315 → 350개, 신규 61·내려감 26). 썸네일 404 대비 원본 파일 대체 경로, 열리지 않는 데모 11개 표시, 표지 이미지 교체 |
| 2026-12-31 | Agent-C | Claude 강좌 목록 — MCP 문서 2건을 맨 뒤로 (`[course_tail]` 신설). 업데이트 → 매뉴얼 → 꼬리 3단 정렬 |
| 2026-12-31 | Agent-C | Gemini 매뉴얼 원문자(①~⑫) 정렬 교정 — Hugo 제목 정렬이 로케일 collation 이라 ①=1, ⑩=10 으로 읽혀 ① ⑩ ⑪ ⑫ ② … 순이 됐다. 정렬 키에서만 01~12 로 치환 |
| 2026-12-30 | Agent-C | 강좌 섹션 목록 정렬 — 업데이트 최신순 + 매뉴얼 장 순서로 분리 (`layouts/blog/list.html` 신설). `layouts/digest/list.html`·`[sorting.sections]` 가 죽은 코드임을 확인 |
| 2026-12-30 | Agent-C | Class 메뉴에 'Muse AI' 신설 — `content/class/Muse/` 의 「Muse 초보자 안내」 12편을 `/class/muse/` 로 발행 |
| 2026-12-30 | Agent-C | 메타 설명·제목 중복 해소 커밋·배포 (9caf11a) — 중복 설명 1,432→38, 중복 제목 442→11 |
| 2026-12-27 | Agent-C | 잎새 63호 — 쌓인 원고 46건 커밋·배포 (새 글 13건 + 강의 개정 13건) |
| 2026-12-17 | Agent-C | JSON-LD 구조화 데이터 추가 (Organization·Article·Course·BreadcrumbList) — 감사보고서 H-1 해소 |
| 2026-12-17 | Agent-C | www → apex 301 (Cloudflare Single Redirect) — 감사보고서 C-2 해소 |
| 2026-12-17 | Agent-C | canonical 태그 전면 적용 (self-referencing) — 감사보고서 C-1 해소 |
| 2026-12-16 | Agent-C | 23:30 자동 푸시 해제 + 관련 문서(CLAUDE·README·features·manual) 서술 정정 |
| 2026-12-16 | Agent-C | 사이트 검색 복구(`include_sections` 가 사라진 blog 섹션을 가리킴, issue_report Issue 44) · jiwumission.org 존 AI 학습 크롤러 차단 |
| 2026-12-16 | Agent-C | Hostinger .htaccess 의 JIWU-DIGEST-REDIRECT 블록 삭제(서버에 백업). Search Console 에 두 도메인을 도메인 속성으로 등록(TXT 직접 추가), 사이트맵 2,130페이지 제출, 주소 변경 도구 실행. static/robots.txt 신설 |
| 2026-12-16 | Agent-C | jesusiswith.us 전체 301 → jiwumission.org (D단계 앞당겨 실행). `<base href>` + SRI/CORS 때문에 두 도메인 병행이 불가능함을 브라우저 콘솔로 확인. 이관 글 2건 처리(NotebookLM 썸네일 발행·프리젠테이션 삭제). 중복 후보 5건 발견 |
| 2026-12-16 | Agent-C | 도메인 전환 C단계 완료 — jiwumission.org 가 Hugo 로 전환. Bulk Redirect 412건 활성화. jesusiswith.us 전체 301 은 미실행 |
| 2026-12-16 | Agent-C | 이관분 나머지 40건을 섹션 관례에 맞춤(author·categories·summary). 전환 후 깨질 PDF 링크 10개를 `static/pdf/` 로 내재화. 본문 빈 글 2건 draft 처리 |
| 2026-12-16 | Claude (**Agent-C**) | **자료실로 들여온 17건을 섹션 관례에 맞춰 정리.** 워드프레스에서 그대로 옮겨 와 구조가 어긋나 있었다 — `categories: ["blog"]` 라 **'자료실' 카테고리 페이지에 아예 나오지 않았고**, author 가 `wp-connect`, 요약은 본문을 180자에서 자른 토막글이었다. 넷을 고쳤다: categories 에 `"자료실"` 추가 · author `Gihyun Park` · 요약·설명을 글마다 한 문장으로 새로 씀(44~144자) · lastmod 추가. 본문 첫 줄에 제목이 h2 로 겹치던 3건도 제거. 결과: 자료실 29건이 `/categories/자료실/` 목록(6~8페이지)에 들어왔다. **주의 — `자료실` 은 섹션 전용 분류가 아니다**: 성경개론 66건도 `["성경개론", "자료실"]` 로 같은 분류를 쓰고 있어 그 목록은 총 96건·8페이지다. 빌드 4,681페이지, 라이브 일치 확인 |
| 2026-12-16 | Claude (**Agent-C**) | **이관한 81건 중 중복 24건 삭제**(사용자 지시) — 이슬비카드 11 · Affinity 7 · 세컨드브레인 5 · 컴초보 1. 새로 들여온 쪽만 지우려고 각 파일이 이관 커밋 67fbda5 가 추가한 것인지 확인한 뒤 삭제했고, 그 글만 쓰던 이미지 42개(7.2MB)도 함께 지웠다(공유 이미지 0). 원본 전부 무사 확인. 빌드 4,681페이지. **최종 57건 추가** |
| 2026-12-16 | Claude (**Agent-C**) | **워드프레스 미매칭 81건을 Hugo 로 이관.** 도메인 전환 후 404 가 될 글들을 워드프레스가 살아 있을 때 옮겼다. WP REST API 로 본문 수집 → HTML→Markdown → 이미지 128개 webp 변환(긴 변 1600px, 12MB). 분류: 자료실 17 · 성경자료 14 · AI다루기 11 · 이슬비카드 10 · 세컨드브레인 10 · Affinity 7 · 나머지 12. **이미지 한 장짜리 말씀 카드 10건은 같은 종류가 모여 있는 이슬비카드로 보냈다.** 수집 중 두 가지 함정: 제목이 NFD(자모 분리) 유니코드라 분류가 빗나갔고, 이미지 URL 에 한글이 있어 40건이 내려받기 실패했다 — 둘 다 고쳤다. **중복 후보 24건(이슬비카드 11 · Affinity 7 · 세컨드브레인 5)은 지우지 않고 목록만 남겼다** — 워드프레스와 Hugo 의 번호 체계가 달라 자동 대조에서 빠져 있던 것들이다. 검증: hugo 0.164.0 빌드 성공, 페이지 4,729개, 깨진 이미지 링크 0건. 목록: docs/domain-migration/wp-import-20261216.md (커밋 67fbda5) |
| 2026-12-16 | Claude (**Agent-C**) | **도메인 전환 A단계 완료 — Cloudflare 존 추가·DNS 가져오기.** 먼저 계정을 바로잡았다 — ccumgol 계정에는 jesusiswith.us 도 `jiwumission` Pages 도 없었다. 맞는 계정에서 Free 로 존을 만들고 자동 스캔 대신 `cloudflare-import.zone` 을 업로드했다. **가져오기 직후 두 가지가 망가져 있었다**: ① BIND 상대이름 해석으로 MX 가 `SMTP.GOOGLE.COM.jiwumission.org` 가 됐다 — 그대로 NS 를 바꿨으면 **메일 전멸**. ② Cloudflare 가 CNAME 9개를 전부 프록시로 만들어 DKIM 3개·autodiscover·autoconfig·Google 소유확인 2개가 깨질 상태였다. 둘 다 고쳤다(MX `smtp.google.com`, 프록시 0개). Bulk Redirects 목록 `wp_to_hugo_20261216` 에 412건을 올렸고 **규칙은 만들지 않았다** — C단계 전에 켜면 워드프레스 404 로 보내게 된다. 검증: Hostinger 권위 NS 와 Cloudflare NS 응답을 MX·TXT·CAA·A·CNAME 전 항목 대조해 **불일치 0건** — 네임서버 교체가 무해함을 실측으로 확인. zone status 는 여전히 `pending` 이라 라이브는 안 바뀌었다. 다음은 12/17(목) 오전 B단계(NS 교체 → 메일 검증) |
| 2026-12-16 | Claude (**Agent-C**) | **도메인 전환 2단계 — DNS·리다이렉트 사전 준비.** 조치 ① jiwumission.org 존을 hPanel Export 로 전수 확보(26개). `dig` 로는 안 보이던 **Google 소유확인 CNAME 2개(`66094324`·`66146959` → google.com)** 와 hostingermail DKIM `-b`·`-c` 를 발견 — 빠뜨렸으면 Search Console 소유권을 잃을 뻔했다. ② 워드프레스 글 493개를 REST API 로 수집하고 Hugo 0.164.0 로컬 빌드(2,737 leaf 페이지)와 제목·슬러그·유사도·포함 4단계로 대조해 **412개(84%) 리다이렉트 지도** 작성. ③ 이를 `static/_redirects` 에 넣었다가 **철회** — Cloudflare Pages 무료 플랜 상한이 100개라 468개 중 101번째까지만 적용되고 367개가 **오류 없이 무시**됐다(이분 탐색으로 #101/#102 경계 실측). 대신 Bulk Redirects(무료 10,000개, 진짜 301)용 CSV 로 전환. ④ 중간에 `_redirects` 가 전혀 안 먹던 원인도 규명 — Cloudflare 가 들어오는 URL 의 퍼센트 인코딩을 **대문자로 정규화**하는데 워드프레스 출력은 소문자였다. 검증: DNSSEC 두 도메인 모두 unsigned(교체 안전), 목적지 표본 30/30 → 200, 출발 경로 412개와 기존 URL 충돌 0건. 산출물은 `docs/domain-migration/` |
| 2026-12-16 | Claude (**Agent-C**) | **도메인 전환 1단계 — 영상·소식지 안내 주소를 jiwumission.org 로.** 배경: `jesusiswith.us` 는 소리로 전달될 때 깨진다(듣고 치는 `jesusiswithus.com` 은 **도메인 판매 페이지**, `.org` 는 남의 사이트 — 실측). PPT 표지·슬라이드 링크는 영상 프레임에 박혀 **나중에 못 고친다.** 조치 — ① 예약작업 지침 6곳(`daily-ai-tech-briefing` L94·231·249·300, `weekly-ai-report-sunday` L53, `skills/sns-publish` L30)을 jiwumission.org 로. **다른 맥(info@ 계정, Thunderbolt 파일공유 마운트)과 이 맥 사본 양쪽** 적용. ② 그 주소가 404 나지 않게 Hostinger `public_html/.htaccess` **맨 위**에 `RewriteRule ^digest/(.*)$ https://jesusiswith.us/digest/$1 [R=301,L]` 추가. `RedirectMatch` 가 아닌 이유 — .htaccess 에서는 mod_rewrite 가 mod_alias 보다 먼저 돌아 WordPress 캐치올(`RewriteRule . /index.php [L]`)이 먼저 가져간다. **DNS·MX 는 건드리지 않았다**(메일 위험 0). 검증 — `/digest/*` 3종 **301 → 최종 200**, 쿼리스트링 보존, `/`·`/class/`·`/blog/`·`/databank/`·`/내-소개/` 모두 200(워드프레스 무사), 원본 72줄 그대로 보존(백업 보유). ※ SSH 가 꺼져 있어 hPanel 터미널은 사용 불가 — 임의로 켜지 않았다 |
| 2026-12-16 | Claude (**Agent-C**) | **배포 파일 수·저장소 용량 줄이기 (Cloudflare·GitHub 한계 대비).** 원인 — `public/` 7,392파일은 이미지(16%)가 아니라 **출력 형식**이 주원인이었다(`[outputs]` 가 page 마다 HTML+RSS+md 3벌). 저장소 196MB 쪽은 반대로 **이미지가 89%**. 조치 — ① `hugo.toml` 에서 `page` 의 `RSS` 제거(글 단위 피드는 실사용 없음) ② gif 4개(21.7MB)를 ffmpeg 로 mp4(1.14MB)로 변환해 **20.5MB 회수**. 원고는 nobsync 동기화 대상이라 본문 `![image](...gif)` 를 **고치지 않고**, `layouts/_default/_markup/render-image.html` 에서 .gif 참조 시 같은 이름 .mp4 가 있으면 `<video autoplay loop muted playsinline>` 로 내보내게 했다(mp4 없으면 기존 동작으로 폴백). 참고로 테마 `partials/image.html` 은 원래 gif 를 처리 없이 통과시키고 있었다. 검증 — 0.164.0 전체 재빌드 성공. **배포 파일 7,392→6,468(-924, -12%)**, xml 1,333→409, **html 2,750 그대로(콘텐츠 손실 없음)**, 용량 427→403MB, 추적 파일 231→211MB, Cloudflare 무료 한계 사용률 37%→32%. `<video>` 2개 문서에 정상 출력, gif 0개·mp4 4개, 홈·섹션 RSS·sitemap·llms.txt 생존 확인. **배포 검증** — 커밋 `c3b0c53`, run 49907826369 성공. 라이브에서 글 단위 RSS 404(의도), 홈·섹션 RSS·sitemap·llms.txt 200, mp4 4개 200(ftyp 헤더 확인), `<video>` 4개가 브라우저에서 자동 재생(오류 0, 해상도 정상) |
| 2026-12-13 | Claude (**Agent-C**) | **Class 재분류 마무리.** ① 섹션 제목 '청출어람'→'AI 다루기' (이제 **9개 강좌 전부 메뉴명과 페이지 제목이 일치**한다) ② 메뉴에서 Google AI 를 3번째로 (AI 다루기 4번째, 이하 한 칸씩 밀림) ③ **노션 문서허브 `path` 교정 2건** — 「구글 AI 연결하기 - 부록」 `class, ai-study-guide`→`class, gemini`, 「Claude 스킬 한국어 안내서」→`class, Claude`. 이로써 nobsync 가 Ready 때 옛 폴더에 되살릴 위험이 사라졌다. ④ 「나의 공부법 - Notebook LM으로 Suno AI」·「로컬 AI의 심장 Ollama & Gemma4」는 AI 다루기 유지(사용자 결정, 파일 이동 없음). 검증 — 0.164.0 빌드 성공(5,463쪽), 생성 HTML 메뉴 순서·섹션 제목 3곳 확인, 노션 재조회로 `class, gemini` 13건·`class, Claude` 15건·`class, ai-study-guide` 3건 확인 |
| 2026-12-13 | Claude (**Agent-C**) | **Class 강좌 재분류 — 'Gemini 활용'→'Google AI' 개명 + 10편 이동.** 구글 AI 글 9편을 `ai-study-guide`→`gemini`, 「Claude 스킬 한국어 안내서」 1편을 →`Claude` 로 `git mv`(이미지 `images/` 포함). 결과 Google AI 17편 · AI 다루기 15편 · 클로드 12편. **URL 이 바뀌므로 `static/_redirects` 에 301 을 10줄 추가**(46→58줄, 기존 퍼센트 인코딩 형식). 폴더는 `gemini` 그대로 두어 **기존 `/class/gemini-canvas|gemini-gems|notebook-lm/*` 와일드카드 3줄이 그대로 산다**. 덤 — 「구글 AI 올인원 성찬」의 썸네일이 **이동 전부터 깨져 있었다**(`image:` 는 `images/…jpg` 인데 실파일은 `content/digest/weekly-ai-trends/images/` 에만 있었다). 복사해서 복구. 전제 — nobsync(노션 문서허브 `path` 속성으로 폴더 결정)에서 사용자가 `gemini` 옵션을 만들고 시리즈 ①~⑫를 `class, gemini` 로 바꿔 둔 것을 실측 확인. **남은 것: 「구글 AI 연결하기 - 부록」(= 이미지 생성 프롬프트 매뉴얼)과 「Claude 스킬 한국어 안내서」의 노션 `path` 가 아직 `class, ai-study-guide` 다** — Ready 로 바뀌면 옛 폴더에 되살아난다. 검증 — `public/` 을 비우고 0.164.0 으로 전체 재빌드 성공(5,415쪽), 10편 전부 새 위치에 있고 옛 위치는 비었음을 파일로 확인, `public/_redirects` 에 301 53건 |
| 2026-12-13 | Claude (**Agent-C**) | **Class 메뉴 '청출어람' → 'AI 다루기' 개명 + 3번째로 이동.** `menus.toml` 만 고쳤고 **url `/class/ai-study-guide/` 는 그대로라 URL·리다이렉트 영향 없음**. Affinity~컴퓨터 기초를 4~8 로 밀었다(Gemini 활용 9 유지). 함께 갱신 — `JIWU_Hugo_Customization_Guide.md` 의 Class 메뉴 표(낡아 있었다). **건드리지 않은 것**: ① `content/_index.md` 의 '청출어람 **모임**' 카드(줌 월 19:30·오프라인 목 15:30 모임이라 메뉴와 별개) ② `site-story.md`·`사이트 제작기 2부` 의 '청출어람'(지난 기록) ③ `content/class/ai-study-guide/_index.md` 의 페이지 제목 '청출어람' — 이 사이트는 메뉴명과 페이지 제목이 다른 전례가 이미 있다(노션(Notion)/Notion · 방송·음향/방송·미디어). 검증 — 0.164.0 빌드 성공(5,415쪽), 생성 HTML 에서 3번째 'AI 다루기' 확인 |
| 2026-12-13 | Claude (**Agent-C**) | **Class 메뉴에 '클로드 (Claude)' 2번째로 추가 + 「처음 만나는 Claude」 11장 게시.** `content/class/Claude/`(11장 + 이미지 11개)가 미커밋으로 있던 것을 섹션 인덱스 `_index.md` 를 새로 붙여 게시 (다른 강좌 폴더는 전부 `_index.md` 가 있다). `menus.toml` 에 weight 2 로 넣고 Affinity 이하를 3~9 로 밀었다. **폴더명은 대문자 `Claude` 지만 Hugo 가 경로를 소문자로 바꿔 URL 은 `/class/claude/`** 이므로 메뉴 url 도 소문자로 적었다. 검증 — 로컬 Hugo 0.171.1 은 테마와 안 맞아 빌드가 깨져서(4.3 참고) **CI 와 같은 0.164.0 을 따로 받아** 빌드 성공(5,415쪽), `/class/claude/` 아래 11장 + 인덱스 + 이미지 11개 생성·메뉴 2번째 확인. **`content/class/ai-study-guide/` 의 미커밋 3건(구글 AI 연결하기 ①③④)은 내 것이 아니라 커밋에 넣지 않았다** |
| 2026-11-17 | Claude (**Agent-C**) | **노션 기초 영상 강좌에 PART 06 9편 + 합본 PART 06 추가 (82편 → 92편).** `add_notion_video.py` 9항목 + `--compilation 06`, parts 에 PART 06 이름, 강좌 글에 PART 06 한 줄. 검증 — `pnpm run build` 성공, 생성 HTML 카드 7·목록 85줄 |
| 2026-11-16 | Claude (**Agent-C**) | **노션 기초 영상 강좌에 PART 05 13편 + 합본 PART 05 추가 (68편 → 82편).** `add_notion_video.py` 13항목 + `--compilation 05`, parts 에 PART 05 이름, 강좌 글에 PART 05 한 줄. 검증 — `pnpm run build` 성공, 생성 HTML 에서 카드 6·목록 76줄 |
| 2026-11-16 | Claude (**Agent-C**) | **노션 기초 영상 강좌 개편 (30편 → 68편).** 위쪽 = 입문 특강 + 파트 합본 4편 썸네일 카드, 아래 = PART 01~04 단원 63편 썸네일 없는 목록(▶ 줄 아래 재생). 합본은 `add_notion_video.py --compilation NN`(kind: compilation). 검증 — `pnpm run build` 성공, 로컬·라이브에서 카드 5·목록 63줄, 커밋 955b25e 배포 성공 |
| 2026-11-15 | Claude (**Agent-C**) | **노션 기초 영상 강좌에 02-024 ~ 02-028 영상 5편 추가 (25편 → 30편).** `scripts/add_notion_video.py` 로 다섯 항목. 검증 — `pnpm run build` 성공(4,911쪽), 썸네일 5개 200, 커밋 6814ce5 배포 성공 후 라이브 페이지에 다섯 ID 확인 |
| 2026-11-15 | Claude (**Agent-C**) | **노션 기초 영상 강좌에 02-019 · 02-020 · 02-021(+022) · 02-023 영상 추가 (21편 → 25편).** `scripts/add_notion_video.py` 로 네 항목. 검증 — `pnpm run build` 성공(4,911쪽), 썸네일 4개 200, 커밋 e237621 배포 성공 후 라이브 페이지에 네 ID 확인 |
| 2026-11-14 | Claude (**Agent-C**) | **노션 기초 영상 강좌에 02-018 슬래시(/) 명령어 영상 추가 (20편 → 21편).** `python3 scripts/add_notion_video.py 02-018` → `data/notion_videos.yaml` 한 항목(kd8Wr2NWeZI, 1:54). 검증 — `pnpm run build` 성공(4,911쪽), 썸네일 200, 커밋 4a73592 배포 성공 후 라이브 페이지에 새 ID 확인 |
| 2026-11-13 | Claude (**Agent-C**) | **`/class/notion/` 에 '노션 기초 영상 강좌' 페이지 추가.** 데이터 `data/notion_videos.yaml`(18편: 입문 특강 + PART 01 7편 + PART 02 10편) → 숏코드 `notion_videos`(썸네일만 먼저, 클릭 시 youtube-nocookie iframe) → 글 `content/class/notion/노션 기초 영상 강좌.md`. 새 영상은 `python3 scripts/add_notion_video.py <unit> [id]` 한 줄로 추가(제목·설명·길이를 단위 폴더에서 읽음, PyYAML 불필요). **주의**: 숏코드 안에서 `.Page.Scratch` 로 '스크립트 한 번만' 처리하면 본문이 두 번 렌더링될 때 플래그가 먼저 소모돼 스크립트가 빠진다 → 매번 출력하고 JS 쪽 `window` 플래그로 막음. 검증 — `pnpm run build` 성공(4,872쪽), 1280px 3열·375px 1열·다크 모드 확인, 18편 썸네일·oEmbed 200 |
| 2026-10-02 | Claude (**Agent-C**) | **배포 Hugo 0.158.0→0.164.0, og:image 복구, 비권장 키 정리.** ① 로컬/CI 버전 불일치 해소 — 0.158 과 0.164 로 각각 빌드해 산출물을 통째로 비교(파일 5111개 동일, HTML 구조 0건 차이)한 뒤 브랜치에서 머지. **주의: 맥에서는 이미지 `_hu_` 해시가 바뀌었으나 실제 CI(linux)에서는 그대로였다 — 그 해시는 버전이 아니라 빌드 플랫폼에 좌우된다.** ② **og:image 가 전 페이지에서 누락**돼 있던 것을 복구 — `params.toml` 의 image 가 `assets/images/og-image.png` 라 basic-seo 가 `assets/assets/...` 를 찾다 실패했음 (2026-07-21 `fe58f32` 에 섞여 들어간 회귀). `images/og-image.png` 로 수정. ③ `languageCode→locale`·`languageName→label` 로 비권장 경고 3건 제거. **※ `layouts/digest/single.html` 의 관련글 `shuffle` 때문에 같은 설정으로 두 번 빌드해도 digest 하위 135개 파일이 달라진다 — 산출물 비교 시 이 점을 감안할 것.** `chore/hugo-0.164` 브랜치는 머지 후 삭제(커밋 `5e87909` 는 main 이력에 보존) |
| 2026-10-02 | Claude (**Agent-G**) | **Hugo 테마 가이드 전면 재수집 (275개 → 315개).** 원인 — 2026-07-25 수집본이라 두 달 사이에 ① 공식 등록 테마가 **275 → 315개**(신규 60, 목록에서 내려감 20) ② themes.gohugo.io 가 재빌드되면서 Hugo 이미지 처리 해시가 바뀌어 **공통 255개 중 239개의 썸네일 URL 이 404**(브라우저 네트워크로 실측: 옛 `hugo-book/tn-featured_hu_ca3c2a4a…png` → 404, 새 `…_hu_fbdf98e3…png` → 200) ③ 별점·최종 업데이트일이 전반적으로 변동. 조치 — 315개 상세 페이지를 전부 재수집(설명·별점·업데이트일·라이선스·태그·데모/저장소), 신규 60개만 한국어 분류를 새로 붙이고 기존 255개 분류는 재사용, `static/tools/hugo-theme-guide/index.html` 의 데이터·기준일 교체, 본문 md 의 분류표·필터 수치·기준일 갱신 + 재수집 안내(notice) 추가. 파일명을 판 번호 없는 이름으로 바꿈(`slug: hugo-theme-guide` 고정이라 **URL 불변**). 검증 — `pnpm run build` 성공(3638 pages), 로컬 1399 포트에서 두 페이지 모두 200·화면 확인, 새 썸네일 표본 4건 HTTP 200 |
| 2026-09-27 | Claude (**Agent-C**) | **블로그 게시판 1페이지 표시 글 수를 12개로 통일.** 실측해 보니 값이 세 갈래였다 — 섹션 게시판(`type:"blog"` → 테마 `blog/list.html`)은 `pagerSize`=**10**, `/digest/` 와 분류(term) 페이지는 레이아웃에 하드코딩된 **9**. 조치 — `hugo.toml` `pagerSize` 10→12, `layouts/digest/list.html`·`layouts/term.html` 의 `.Paginate $pages 9`→`12`. 테마 파일은 건드리지 않고 `pagerSize` 로 제어. 검증 — 빌드 0, IT뉴스 85개÷12=8페이지(마지막 1개)·각 페이지 12개, 섹션/분류 게시판 모두 12개. **남은 것**: `/digest/` 만 `post-list-row` CSS 반응형 상한(모바일 6·태블릿 8)이 걸려 있어 작은 화면에서는 12개가 다 보이지 않는다(기존 설계) |
| 2026-09-18 | Claude (**Agent-C**) | **자료실 '추천 GitHub 리포' 분류 9개 404 해결 + 자료실 등록.** 원인 둘 — ① 허브의 분류 링크가 **상대경로**(`github-repos-ai-agents/`)였는데 이 사이트는 `<base href>` 가 **그 페이지 자신**을 가리켜 `/extra/pds/github-repos/github-repos-ai-agents/` 로 해석돼 404(실제 페이지는 `/extra/pds/github-repos-ai-agents/` 에 200으로 존재) ② frontmatter 의 `_build:` 는 **Hugo 0.145 에서 제거된 키**라 로컬 0.164 에서 `pnpm run build` 가 ERROR 로 실패했고(CI 0.158 은 경고만) `list: never` 로 자료실 목록에도 안 떴음. 조치 — `_build` 블록 제거(기본값과 동일), 허브·본문 링크를 모두 절대경로로. 검증 — 빌드 종료코드 0·ERROR 0건, 분류 9개 전부 HTTP 200, 자료실 목록에 9개+허브 노출 |
| 2026-09-04 | Claude (**Agent-C**) | **`CLAUDE.md`·`AGENTS.md` 신설** — 규칙을 이 문서에서 떼어내 자동으로 읽히는 곳으로 옮김. 특히 **23:30 자동 커밋 함정**은 매번 자동으로 읽히는 편이 안전하다(이 문서를 안 열고 작업을 시작하면 놓친다). `AGENTS.md` 는 `CLAUDE.md` 를 가리키는 심볼릭 링크 |
| 2026-09-04 | Claude (**Agent-C**) | **협업 문서 신설.** sermon-presentation 의 `collaboration-report.md` 틀을 이식하고 2장 이하를 이 프로젝트로 다시 씀. 저장소 실측으로 확인한 것: ① `auto_push.sh` 가 `git add -A` 로 **미완성 작업까지 매일 23:30 배포**한다는 함정(0.3) ② robots.txt 가 **저장소에 없고** Cloudflare 관리형이라는 것(4.1) ③ **Hugo 판이 로컬 0.164.0 / CI 0.158.0 으로 어긋난** 것(4.3) ④ `image-optim` 브랜치가 `main` 대비 앞선 커밋 0건인 잔여 브랜치라는 것 ⑤ **README·manual 이 가리키는 `config/_default/hugo.toml` 이 실재하지 않고** 운영 설정은 저장소 뿌리의 `hugo.toml` 이라는 것. 4.1 은 [감사보고서_20260904.md](감사보고서_20260904.md) 를 보드로 옮긴 것이며 **코드는 아무것도 고치지 않았다** |

---

## 8. 진행 중 작업 로그 (Live Work Log) ★중단 대비

> **왜 있는가**: Agent 작업은 사용량 소진·세션 만료·크래시로 언제든 끊깁니다.
> 쓰는 규칙은 0.1 (규칙 A·B·C).

### 현재 진행 중
```
- [완료 2027-01-01 / Claude Code] 「교회 홈페이지 제작을 맡기기 전 7가지」 워드프레스 시절 주소 301 (사용자 요청)
  조치: `static/_redirects` 에 6줄 추가 — 워드프레스 주소 4형태, 기존 한글 주소의 소문자 인코딩 2형태.
        **Cloudflare 는 `%EA` 와 `%ea` 를 다른 주소로 본다**(실측: 대문자 301, 소문자 404).
        한글 주소의 301 은 소문자·대문자를 모두 적어야 한다.
  검증: Hugo 0.164.0 빌드 성공, 규칙 중복 없음. 배포 뒤 라이브에서 6형태를 각각 curl 로 확인한다.

- [완료 2027-01-01 / Agent-C] 노션 원본 맞추기 — 제목 9건 반영, 날짜는 노션에서 고칠 수 없음
  조치: 문서 허브(collection://1ed091c2-84f6-80f9-8857-000b0df5b00b) 의 꿈골닷넷 9편 Title 을
        「꿈골닷넷 - N …」으로 고쳤다. 4편은 본문 구분선이 하이픈이라 저장소와 같은 em dash 로,
        1편은 제목 속 [ccumgol.net](http://ccumgol.net) 링크를 그대로 두었다.
  검증: 같은 데이터소스를 다시 조회해 9편 전부 새 제목인 것을 확인.
  남은 문제 ① Gemini 12.22판 date 는 **노션에서 고칠 수 없다.** NobSync 는 Hugo `date` 를
        페이지의 created_time(생성 일시)에서 가져오는데(src/notion_fetcher.py:144,196-200)
        노션의 생성 시각은 읽기 전용이다. 그 페이지는 2026-12-12T15:19 에 만들어졌다.
  남은 문제 ② **제목을 바꾸면 다음 동기화에서 파일이 하나 더 생긴다.** NobSync 는 파일 이름을
        제목에서 만들고(src/file_writer.py:176) 이름이 다르면 새로 쓸 뿐 옛 파일을 지우거나
        옮기지 않는다(_resolve_output_path). 같은 글이 두 벌이 되고 주소도 새로 생긴다.
        1·2·4편은 이번 변경 전에도 이미 파일 이름과 노션 제목이 어긋나 있었다.
  다음 단계: 사용자 판단 대기 — ⓐ 저장소 파일 9개를 새 제목으로 바꾸고 301 을 넣는다
        (주소가 바뀌지만 끊기지 않는다) ⓑ NobSync 가 notion_id 로 기존 파일을 찾아 덮어쓰도록
        고친다 (주소 그대로, 다른 저장소를 손댄다) ⓒ 그냥 둔다 (다시 동기화하면 어긋난다)

- [완료(미커밋) 2027-01-01 / Agent-C] 강좌 목록 정렬 + 첫 페이지 8주 강좌 카드 (사용자 요청)
  조치: ① `[course_updates]` 신설 — 적힌 섹션은 "업데이트" 를 정규식으로 집고, 매뉴얼·꼬리에
           안 걸린 나머지가 꼬리(업로드순)로 내려간다. 기본 동작(안 적은 섹션)은 그대로.
           /class/gemini/ 에 `"영상 이후"` 를 걸어 업데이트 3 → 시리즈 12 → 나머지 14 로 세웠다.
        ② Muse 는 손대지 않았다 — 12편 전부 매뉴얼 정규식에 걸려 있어, 토요일 업데이트가
           「Muse 초보자 안내 」로 시작하지만 않으면 저절로 맨 앞(최신순)에 선다. 실측 확인.
        ③ 12.22판 date 가 12.18판과 같아(2026-12-12T15:19) 최신순이 뒤집혀 있었다 →
           12.22판을 2026-12-22T15:19 로 고쳤다. **노션 원본도 고쳐야 다음 동기화에 안 되돌아간다.**
        ④ image_card 에 `cta_link`·`cta_label` 추가(없으면 예전과 똑같이 동작). 첫 페이지 한국어
           블록 4번째 칸의 노션 영상 강좌 카드를 8주 강좌 포스터 카드로 교체 —
           포스터·본문 링크는 강좌 글, 버튼 「강좌 신청」은 구글 폼. 영문 블록은 노션 카드 그대로.
  검증: Hugo 0.164.0 빌드 5,033페이지 성공. 목록 734개를 기준·수정본·재빌드 2회로 대조해
        실제 변경이 /class/gemini/ 3쪽뿐임을 확인(재빌드 노이즈 243 제외). 로컬 서버 화면 확인,
        카드 링크 3개 모두 의도한 주소로 감.
  다음 단계: 커밋·푸시는 사용자 요청 대기. 이어서 /class/ssg/ 44편 시리즈 정리 계획을 세웠다(아래).

- [완료 2027-01-01 / Agent-C] /class/ssg/(정적홈페이지) 44편을 시리즈별로 정리 — 안 A 채택
  조치: `[[course_groups."<섹션 URL>"]]` 과 `layouts/partials/components/course-groups.html` 신설.
        적힌 섹션은 한 쪽에 전부 싣고 맨 위에 시리즈 칩을 단다(누르면 그 묶음만, 주소에 #키).
        묶음별 order = seq(제목 속 번호) / date / -date. 제목 자체에 숫자가 든 시리즈
        ("정적홈페이지 시즌2 1편")는 첫 숫자를 집으면 틀리므로 묶음마다 `seq` 정규식을 적었다.
        꿈골닷넷 9편 제목을 「꿈골닷넷 - N …」으로 통일(사용자 요청). URL 은 파일명에서 나오므로
        **주소는 그대로**다. 다만 **노션 원본 제목도 고쳐야** 다음 동기화에 되돌아가지 않는다.
        한 쪽에 모으면서 /class/ssg/page/2~4 가 사라져 `static/_redirects` 에 splat 301 을 넣었다.
  검증: Hugo 0.164.0 빌드 5,033페이지 성공. 목록 734개를 기준 빌드 2회·수정본 3회로 대조해
        실제 변경이 /class/ssg/ 와 사라진 page/2~4 뿐임을 확인(남은 1건은 '관련 글' 위젯의
        빌드 비결정성 — 기준 빌드 두 번이 서로 달라 확정). 로컬 화면에서 칩 동작 확인.
        목록 HTML 238KB(12편짜리 섹션 181KB), 썸네일 39장은 lazy 라 보이는 것만 받는다.
        묶음 배정은 사용자가 확인했다. 시즌1 7편은 날짜가 아니라 **소식지 「잎새」 호수순**
        (order="leaf", 39 → 41 → 42 → 43)으로 세운다 — 41호가 39호 마지막 편보다 먼저
        올라가 있어 날짜로는 뒤집혔다.
  다음 단계: 없음. 배포 후 라이브 확인까지 마치면 끝.

- [완료 2026-12-31 / Claude Code] 「교회 홈페이지 제작을 맡기기 전 알아야 할 7가지」 글 개정 (사용자 요청)
  조치: 개인정보(한국·미국)·비밀번호 조언 정정, 맞춤법, 유지비·저작권·이전 항목과 내부 링크 4건 추가,
        전용 썸네일 추가, 제목 변경. 소제목은 이 글에서만 h3 → h4 로 낮췄다(크기 축소 요청).
        slug 를 `church-website-checklist` 로 지정해 주소를 줄이고 `static/_redirects` 에 옛 주소 301 을 넣었다.
  검증: Hugo 0.164.0 빌드 성공, 데스크톱·모바일 화면 확인.
  남긴 것: 함께 미커밋이던 Claude 강좌 정렬(params.toml·layouts/blog/list.html)은 이 커밋에 넣지 않았다.

- [완료 2026-12-31 / Agent-C] Hugo 테마 가이드 재수집 (315 → 350개)
  결과: 신규 61 · 내려감 26. 분류·설명은 신규 61개와 공식 소개가 바뀐 9개만 새로 썼다.
        썸네일이 404 면 해시 없는 원본(`tn-featured.png`)으로 한 번 더 시도한다(`retryThumb`).
        데모 275개를 접속해 안 열리는 11개에 표시. 403 5개는 봇 차단일 수 있어 제외.
  검증: Hugo 0.164.0 빌드 5,010페이지 성공, 썸네일 350개 전부 HTTP 200, 필터·검색 확인.

- [완료 2026-12-31 / Agent-C] Claude 강좌 — MCP 문서 2건을 목록 맨 뒤로 (사용자 요청)
  대상: 「Claude Desktop MCP 서버 설치 및 사용 매뉴얼」·「Model Context Protocol (MCP) 쉽게 이해하기」
        '업데이트' 묶음에 섞여 7·8번째에 있었다(2025-04 글이라 날짜순 꼴찌).
  조치: `[course_tail]` 을 params.toml 에 신설. `layouts/blog/list.html` 이
        업데이트(최신순) → 매뉴얼(장 번호) → **꼬리**(날짜 오름차순) 순으로 잇는다.
        정규식은 제목의 `MCP` — 실측: 전 섹션을 통틀어 이 2건만 걸린다.
  결과: /class/claude/page/2/ 끝에 이해하기(04-25) → 설치 매뉴얼(04-26) 순으로 선다.
        덤으로 매뉴얼 01~06장이 1쪽으로 올라왔다(업데이트 묶음에서 2건이 빠져서).
  검증: 빌드 5,010페이지 성공. 목록 732개 전수 대조 → 노이즈 제외 실제 변경은
        /class/claude/ · page/2/ 2개뿐. Gemini·Muse 는 변동 없음.
  ★ 덧붙임: '관련 글' 위젯은 **순서뿐 아니라 고르는 글 자체가** 빌드마다 다르다.
    같은 코드로 기준 빌드를 두 번 돌려도 묶음이 바뀐다. 대조 때 반드시 빼야 한다.

- [완료 2026-12-31 / Agent-C] Gemini 매뉴얼 원문자(①~⑫) 정렬 교정
  증상: 1039174 배포 후 라이브 /class/gemini/ 가 ① ⑩ ⑪ ⑫ ② ③ … 순으로 나왔다.
        Claude(01장~11장)·Muse(00~10장)는 0 패딩 두 자리라 정상이었다.
  원인: Hugo `sort` 의 제목 비교가 로케일 collation 이라 원문자를 숫자로 본다
        (① = "1", ⑩ = "10") → 사전식으로 1, 10, 11, 12, 2, 3 … 이 된다.
  조치: `layouts/blog/list.html` 에서 정렬 "키" 에서만 ①~⑫ 를 01~12 로 치환한다.
        제목·파일명·URL 은 건드리지 않았다 — 원문자는 슬러그에서 빠지므로
        제목을 고치면 기존 URL 이 끊긴다.
  검증: 빌드 5,010페이지 성공. 목록 732개 전수 대조 → 실제 변경은
        /class/gemini/page/2/·page/3/ 2개뿐, ①~⑫ 가 차례로 선다.
  ★ 알아낸 것(다음 Agent 용): **이 저장소의 빌드는 결정적이지 않다.**
    같은 코드로 두 번 빌드해도 단일 글 240개의 '관련 글' 위젯 순서가 달라진다
    (동점 처리). 빌드 산출물을 대조할 때는 같은 코드로 2~3회 빌드해 노이즈를
    먼저 빼야 한다. 그러지 않으면 241개가 바뀐 것처럼 보인다.

- [완료 2026-12-30 / Agent-C] 강좌 섹션 목록 정렬 — 매뉴얼은 장 순서, 업데이트는 최신순 (사용자 요청)
  배경: Claude·Google AI·Muse 는 순차 매뉴얼을 한 번에 올린 뒤 매주 변경점을 덧붙인다.
        매뉴얼 각 장의 `date` 가 전부 같아 날짜순으로는 장 순서가 뒤섞이고,
        제목순으로 하면 최신 업데이트가 뒤로 밀린다.
  발견: `layouts/digest/list.html` 과 `params.toml` 의 `[sorting.sections]` 는 **죽은 코드**다.
        프론트매터 `type: "blog"` 가 섹션 이름 조회를 이겨 테마 `blog/list.html` 이 그려진다.
        `/digest/daily-it-news/` 도 마찬가지 — 빌드본의 CSS 클래스(lg:col-8)로 확인했다.
  계획: ① `config/_default/params.toml` 에 `[course_manual]` — 섹션 URL → 매뉴얼 제목 정규식
        ② `layouts/blog/list.html` 신설(테마 override). 정규식에 걸리는 글은 제목순,
           나머지는 날짜 역순. **업데이트를 먼저, 매뉴얼을 뒤에** 이어 붙인다 (사용자 선택).
        ③ 정규식이 없는 섹션은 기존 동작 그대로 — type:blog 섹션 24개가 이 레이아웃을 쓴다
  주의: 라이브 사이트의 공용 목록 레이아웃이다. 미설정 섹션의 출력이 바뀌지 않는지 꼭 대조한다.
  검증: 빌드 4,990페이지 성공(페이지 수 변동 없음, 새 경고 없음).
        목록 페이지 49개의 글 순서를 수정 전후로 전수 대조 → **바뀐 것은 딱 3개**
        (/class/claude/ · /class/gemini/ · /class/muse/). 나머지 46개는 순서 동일.
        화면 확인: Claude 는 변경점·신기능이 먼저 나오고 그 뒤 01장→02장→03장→04장.
        Muse 는 00→01→…→10→부록 이 한 쪽에 그대로.
  남은 문제: pagerSize=12 라 매뉴얼이 쪽을 넘어간다. Claude 05~11장은 2쪽,
        Gemini ①~⑫ 는 2~3쪽에 있다. 업데이트가 매주 쌓이면 매뉴얼이 더 뒤로 밀린다.
        강좌 섹션만 한 쪽에 다 보이게 할 수 있으나 `/class/*/page/2/` 가 사라진다 — 사용자 판단 대기.

- [완료 2026-12-30 / Agent-C] Class 메뉴에 'Muse AI' 신설 + content/class/Muse 연결 (사용자 요청)
  계획: ① `content/class/Muse/_index.md` 를 만들어 섹션 제목을 "Muse AI" 로 둔다
        ② `config/_default/menus.toml` 의 Class 하위에 `/class/muse/` 항목을 넣는다 (Google AI 다음, weight 4)
        ③ 빌드해서 URL 이 소문자 `/class/muse/` 인지, 원고 12편이 목록에 뜨는지 실측
  상황: 사용자가 방금 `content/class/Muse/` 에 「Muse 초보자 안내」 12편 + images 를 넣었다 (전부 untracked).
        프론트매터는 노션 동기화본이라 description·image 가 이미 다 있다. 원고는 건드리지 않는다.
  주의: `content/class/ai-study-guide/Muse, 처음 쓰는 사람을 위한 안내서.md` 가 따로 있다.
        옮기면 기존 URL 이 끊기므로 임의로 옮기지 않고 사용자에게 묻는다.
  검증: 빌드 4,973페이지 성공(+27, 새 경고 없음) · `/class/muse/` 생성 · 사이트맵 13건 등재 ·
        12편 전부 1쪽에 표시 · 드롭다운에 "Muse AI" 노출 · og:image·canonical·description 정상.
  남은 판단: ① 장 순서가 섞인다(부록→08→09→10→04…). 날짜가 12편 모두 같아서다.
        Claude·Gemini 섹션도 같은 동작이라 신규 문제는 아니다. 고치려면 목록 레이아웃을 손봐야 한다.
        ② `content/class/ai-study-guide/Muse, 처음 쓰는 사람을 위한 안내서.md` 를 옮길지.
        옮기면 301 이 필요하다. 둘 다 사용자 판단 대기.

- [완료 2026-12-28 / Agent-C] SEO 재감사 1~3번 수정 (커밋 9caf11a, 2026-12-30 푸시·배포 success)
  조치: `layouts/partials/basic-seo.html` 한 곳(+21줄)과 `content/{bible,class,digest,contact}/_index.md` 4줄.
        ① description 의 사이트 기본값을 마지막 수단으로 내리고 `.Summary` 를 되살림
        ② QT 730건은 `passage`+날짜로 전용 문구 생성 (본문 첫 줄이 성경 링크라 Summary 품질이 낮다)
        ③ `.Kind` 가 term·taxonomy 인 페이지에 제목·설명 생성 (site.Title 은 " | " 로 쪼개 앞부분만 사용)
        ④ 허브 4곳 플레이스홀더를 섹션 실제 내용으로 교체
  검증(사이트맵 색인 대상 2,226개 기준): 중복 설명 1,432→38 · 중복 제목 442→11 · 플레이스홀더 31→0 ·
        고유 설명 793→2,202. 빌드 4,929페이지 성공(새 경고 없음), 내부링크 1,100개 중 깨짐 0.
        og:description·twitter:description 도 같은 변수라 함께 고쳐졌다.
  남은 11건: 홈 · /tags/ /categories/ /authors/ /pages/ /sections/ 같은 빈 시스템 목록 ·
        `/digest/presentation/테스트/` · `/digest/daily-it-news/2026/2026-08-20-sns/` · `/bible/daily-bible/`.
        성격이 다른 별건(색인 제외 또는 원고 정리)이라 손대지 않았다.
  완료: 사용자 승인 후 푸시. 재빌드 4,946페이지 성공, Actions success.

- [완료 2026-12-28 / Agent-C] 사이트 SEO·AEO·GEO 재감사 (사용자 요청, 미커밋)
  결과: `docs/감사보고서_20260904.md` 끝에 「2026-12-28 재감사」 절로 기록.
  핵심: description 중복 1,412건의 단일 원인이 `layouts/partials/basic-seo.html:20-27` 의
        `else if site.Params.metadata.description` — 항상 참이라 `.Summary` 가 죽는다. 1줄로 고쳐진다.
        태그·카테고리 442개 제목이 전부 홈 제목. 플레이스홀더 31건.
  GEO: 9월의 robots/llms 모순은 해소됐다 — UA 실측으로 GPTBot 403, 검색·인용봇 200 확인.
  다음 단계: 사용자가 고칠 범위를 정하면 1~3번(템플릿 3곳)부터. 코드는 아직 건드리지 않았다.

- [완료 2026-12-27 / Agent-C] 노션 책장 글의 만료되는 첨부 링크 2곳 교체 (사용자 요청, 커밋 bc5e75f)
  조치: Code.gs·내레이션 대본을 static/files/notion-bookshelf/ 에 두고 본문 링크를 그 주소로 바꿨다.
  검증: Actions 성공 · 라이브에서 유튜브 임베드 1, 두 파일 200(원본과 동일), 서명 주소 0.
  주의: 노션 원본에는 파일 첨부가 그대로다. 이 글을 다시 동기화하면 만료되는 주소로 되돌아간다.

- [완료 2026-12-27 / Agent-C] 잎새 63호 커밋·푸시 (사용자 요청, 커밋 b788868)
  조치: `git pull --rebase --autostash` 로 다른 맥의 매일IT 4건·PDS 목록을 먼저 받았다 (겹치는 파일 0).
        쌓여 있던 46개 파일을 관례대로 `잎새 63호` 한 커밋으로 묶어 push.
  검증: Hugo 0.164.0 + Node 24 빌드 4,928페이지 성공(새 경고 없음), Actions success,
        라이브 4건 200 확인 — 12월 4주차 리포트·므낫세·방송입문⑨·IT속사정 06.
  메모: 원문자(⑨)·가운뎃점(·)은 슬러그에서 빠지고 섹션 `class/Claude` 의 URL 은 소문자 `/class/claude/` 다.

- [완료 2026-12-23 / Agent-C] 주간 AI 리포트 영문 제목 3건을 한국어로 되돌림 (사용자 요청, 커밋 b72c1ac)
  조치: 10월 4주차·11월 1주차·11월 2주차의 `title` 을 다른 주차와 같은 한국어 문구로. 파일명은 그대로 두어
        짧은 영문 URL 을 유지했다. 노션 문서 3건의 제목도 같이 한국어로 바꿨다 — 안 바꾸면 다음 동기화에
        영문으로 되돌아간다.
  확인된 동작: 이 사이트 URL 은 `slug` 가 없으면 **파일명** 기준이라 title 을 바꿔도 주소가 바뀌지 않는다.
        동기화 프로그램은 `notion_id` 로 기존 파일을 찾아 내용·title 만 갱신하고 파일명은 바꾸지 않는다
        (10월 3주차가 선례: 노션 제목 한국어 + 저장소 파일명 `2026-October-3rd.md` 유지).
  검증: 라이브 `/digest/weekly-ai-trends/2026-october-4th/` 등 3개 주소 그대로 200, title 한국어.
        노션 3건 제목도 한국어로 확인.
- [완료 2026-12-23 / Agent-C] 11월 4주차 주간 AI 리포트 폴더 이동 (사용자 요청, 커밋 59e29cc)
  조치: content/weekly-ai-trends/ → content/digest/weekly-ai-trends/ 로 git mv (글 1·이미지 1),
        공개된 옛 주소가 끊기지 않게 static/_redirects 에 301 한 줄 추가.
  검증: 새 주소 200, 옛 주소 301 → 새 주소(최종 200), 목록에 노출됨.
- [완료 2026-12-23 / Agent-C] digest/ai-study-guide 섹션 소개 파일 추가 (사용자 요청, 커밋 987a39c)
  조치: 다른 digest 폴더와 같은 형식의 _index.md 추가 (제목 "AI 특집"). 메뉴는 건드리지 않음.
  검증: Actions 성공 · 라이브 목록 200, 글 3편 노출 · og:image 3/3 글별 고유 이미지(200 image/jpeg).
- [완료 2026-12-23 / Agent-C] AI 특집 글 3편 배포 (사용자 요청, 커밋 5b7475b)
  조치: 노션 동기화로 들어온 content/digest/ai-study-guide/ (글 3·이미지 3)를 커밋·푸시.
        같은 시점의 다른 미커밋 원고(content/class/Claude 위젯 글·이미지)는 건드리지 않았다.
  검증: Actions 배포 성공 · 라이브 3개 주소 200, 영상 임베드 3/3, /digest/ 목록에 노출.
        로컬 빌드는 Hugo 0.171.1 문제(STATUS 이슈)로 하지 못했고 12-22 21:00 빌드본으로 대신 확인.
  이후: _index.md 가 없어 생긴 목록 404·기본 og:image 는 위 항목에서 해소.
- [완료 2026-12-17 / Agent-C] og:image 전면 보강 (감사보고서 Low)
  실측: 감사보고서의 "og:image 전 페이지 부재"는 사실과 달랐다 — 태그는 있었고
        빌드본 2,428개(별칭 제외) 중 455개에 없었다.
  원인: ① basic-seo.html 이 섹션 리소스를 못 찾았다. 원고 644개가
        `image: "images/foo.webp"` 로 섹션 폴더 이미지를 가리키는데, 공용
        image.html 에 있는 `.Parent.Resources` 분기가 빠져 있었다.
        ② 못 찾으면 태그를 통째로 생략했다. ③ og:image:type 이 `image/.png`.
  조치: 해석 순서 static/CDN → 페이지 리소스 → 섹션 리소스 → assets,
        실패·SVG·200px 미만이면 기본 이미지 폴백(전 페이지 보장),
        JPEG 파생본(긴 변 1200 이하 q85), og:image:alt 추가, MIME 수정.
        같은 블록: og:type article(+발행·수정 시각·섹션), og:site_name,
        og:locale, twitter:creator 무효값 "@JIWU Mission" → @ccumgol.
  검증: Hugo 0.164.0 빌드 4,686p 새 경고 없음 · 누락 455 → 2(static 원본 HTML) ·
        2,426개 전부 og 이미지 메타 완비, 465개가 글별 고유 이미지 ·
        라이브 무작위 20개 og:image 20/20, 이미지 URL 20/20 `200 image/jpeg` ·
        기본·글별 이미지 두 장 직접 열어 화질 확인.
  비용: 콜드 빌드 11초 → 24초, CI 전체 100초대 → 210초 (이미지 561 → 1,026).
  남은 것: 기본 썸네일에 옛 도메인 jesusiswith.us 가 찍혀 있다(1,961개 사용).
        QT 1,126건은 글별 이미지가 없어 전부 같은 썸네일. 둘 다 사용자 판단.
- [완료 2026-12-17 / Agent-C] JSON-LD 구조화 데이터 (감사보고서 H-1)
  조치: layouts/partials/schema-jsonld.html 신설(167줄), basic-seo.html 끝에서 호출.
        Organization·WebSite(전 페이지) / Article 1,708 / BreadcrumbList 2,425 / Course 9.
        dict+jsonify 로 생성(한글·따옴표 안전), <script> 안이라 safeJS 필수.
  검증: 빌드 4,686p 새 경고 없음 · 2,426 블록 전부 JSON 파싱 성공 · 빈 @id 참조 0 ·
        Schema.org validator 라이브 3개 totalNumErrors 0.
  부수 발견: content 에 author "wp-connect" 36 · "MyLibrary" 19 (워드프레스 잔재).
        스키마에서는 기관으로 우회, 원고는 손대지 않음.
- [완료 2026-12-17 / Agent-C] www.jiwumission.org → apex 301 (감사보고서 C-2)
  조치: Cloudflare jiwumission.org 존 Single Redirect `www.jiwumission.org -> jiwumission.org (301)`.
        템플릿 "Redirect from WWW to root", 매칭 `https://www.*` → `https://${1}`, 301, 쿼리 보존 켬.
        기존 규칙 0개라 충돌 없음(1/10 사용). static/_redirects 는 경로만 매칭해 쓸 수 없다.
        배포 시 "www 가 프록시되지 않을 수 있다" 경고 → DNS 는 건드리지 않고 규칙만 배포 후 실측 확인.
  검증: www 전부 301 → apex (경로·쿼리 보존), apex 는 200 그대로, http://www 는 2단계로 apex 도달.
        옛 도메인 jesusiswith.us·www 도 여전히 301 → apex 200.
- [완료 2026-12-17 / Agent-C] canonical 태그 전면 적용 (감사보고서 C-1)
  원인: basic-seo.html 의 canonical 블록이 `{{ with .Params.canonical }}` 로 감싸여 있어
        프론트매터에 canonical: 을 적은 글에만 나왔다. 그런 글이 하나도 없어 전 사이트 0건.
  조치: .Permalink 를 기본값으로 삼는 self-referencing canonical. 프론트매터 값이 있으면 우선.
  검증: 빌드 2,838/2,840 삽입 · 표본 400개 자기 주소 대조 400/400 일치 · 라이브 20개 확인.
  남음: C-2 www→apex 301 (canonical 로 신호는 잡혔으나 301 이 더 깨끗하다).
- [완료 2026-12-16 / Agent-C] 23:30 자동 푸시 해제 (사용자 지시 — "필요에 따라 커밋 푸시하고 있어")
  결과: `launchctl bootout gui/$(id -u)/com.jiwumission.autopush` 로 내리고, plist 를
        `~/.scripts/com.jiwumission.autopush.plist.disabled-20261216` 으로 옮겼다 (삭제 아님).
        `~/Library/LaunchAgents/` 에 없으므로 로그인해도 다시 등록되지 않는다. crontab 에도 없음.
        `scripts/auto_push.sh` 는 저장소에 남겼다 — 되살릴 때 쓸 원본이다.
  문서: CLAUDE.md 의 「★ 밤 11시 30분 — 가장 중요한 사실」 절을 「커밋은 사람이 한다」로 교체.
        README 1)·features(머메이드·시계표·§2·§7·§8·§10)·manual(자동 푸시 절) 도 함께 정정.
        content/ 의 사이트 제작기 글들은 당시 기록이므로 건드리지 않았다.
- [완료 2026-12-16 / Agent-C] jiwumission.org 존 AI 학습 크롤러 차단 + 사이트 검색 복구
  결과: Cloudflare jiwumission.org → Security → AI Crawler and Agent access policies 에서
        Training 을 Allow → **Disallow** 로 바꿈 (jesusiswith.us 와 동일). Search 는 Allow 유지.
        Agents 는 두 존이 다름 — jesusiswith.us "Block on pages with ads" / jiwumission.org "Allow".
        광고가 없는 사이트라 실효 차이가 없어 그대로 뒀다. 맞추려면 같은 화면에서 바꾼다.
  곁가지 발견: 23:30 자동 푸시가 2026-07-31 부터 멈춰 있다 (exit 126). CLAUDE.md 가 "가장 중요한
        사실" 로 적어 둔 '밤 11시 반에 작업 트리 전체가 자동 커밋·배포된다' 가 지금은 사실이 아니다.
        고치려면 launchd 에이전트에 Desktop 접근 권한을 줘야 한다 — 사용자 작업.
  결과2: 검색이 0건이던 원인은 `[search] include_sections = ["blog"]` — 사라진 섹션.
        실제 섹션으로 교체하고 색인 본문을 800자로 잘랐다 (issue_report Issue 44).
- [완료 2026-12-16 / Agent-C] 전환 마무리 — .htaccess 정리 + Search Console
  .htaccess: JIWU-DIGEST-REDIRECT 9줄 삭제. 지우기 전 서버에 .htaccess.bak-20261216 백업.
            Hostinger 는 저장 후 Deploy 를 따로 눌러야 반영된다.
            검증: 원본 IP 로 /digest/* 404(리다이렉트 없음), / 200(문법 오류면 500).
  Search Console: 로그인된 Google 계정 세 곳 모두에 jesusiswith.us 속성이 없었다.
            Cloudflare 와 같은 계정에 두 도메인을 도메인 속성으로 등록했다
            (Cloudflare OAuth 승인 대신 TXT 직접 추가).
            사이트맵 2,130페이지 제출 성공. 주소 변경 도구 이동 확인(시작일 12/17).
  robots.txt: 저장소에 없고 Cloudflare Content Signals 가 내보내던 것 — Sitemap 지시가 없었다.
            static/robots.txt 신설. 배포 후 Cloudflare 가 어떻게 합치는지 확인 필요.
  다음 단계: 배포 확인 후 라이브 robots.txt 재확인
```

### 사용자에게 남은 것 (읽고 지우세요)
```
① ★ AI 크롤러 정책 결정 (4.1 H-2) — robots.txt 는 GPTBot·ClaudeBot 등을 전부
   막는데 llms.txt(328KB)·llms-full.txt(9.6MB)는 발행 중입니다. 지금은 양쪽 다
   손해입니다. A(도달 우선) / B(보호 우선) 중 하나를 정해 주세요.
   ※ 성서유니온 매일성경 본문 재사용 권한이 얽혀 있어 소유자 결정 사항입니다.

② Search Console 이 미설정으로 보입니다 (홈에 google-site-verification 메타 없음).
   SEO 작업의 효과를 볼 지표가 여기서 나오므로 사실상 0단계입니다.

③ 12월 QT 31개가 "(작성 예정)" 스텁인 채로 이미 라이브·색인 가능합니다
   (buildFuture=true). 원고를 채우실 계획이면 그대로 두고, 아니면 noindex 로
   가릴지 정해 주세요.

④ 영문 콘텐츠 — 지금은 같은 HTML 에 한/영이 함께 들어가고 JS 로 표시만
   바꿉니다. hreflang 0건 · /en/ 404 라서 **영문은 검색에서 전혀 회수되지
   않습니다.** 영문 도달이 목표인지 알려 주세요 (분기 단위 작업입니다).

⑤ image-optim 브랜치는 main 대비 앞선 커밋이 없습니다. 지워도 되는지 확인 부탁드립니다.
```

### 남은 로드맵
```
- SEO 감사 조치 C-1 → C-2 → C-3 → H-4·H-5 → H-1 → H-3  (4.1 순서표)
- 저자·기관 소개 페이지 (M-8) — H-1 스키마와 복리로 작동
- 홈 인터스티셜 완화 (M-1) · LCP 이미지 (M-2)
- CI 에 빌드 검사 추가 (배포 실패를 push 전에 잡기)
- Hugo 판 통일 (로컬 0.164.0 / CI 0.158.0)
- /en/ 다국어 분리 + hreflang (M-4) — 영문 도달이 목표일 때만
```

### 작성 예시 (복사해서 쓰세요)
```
- [시작 2026-09-05 14:30 / Agent-C] C-1 canonical 파셜 활성화
  계획: layouts/partials/basic-seo.html 에 canonical 추가.
        Hugoplate 테마 파셜을 덮어쓰는 방식(테마 직접 수정 금지).
        페이지 종류별(single/list/taxonomy/paginated)로 .Permalink 가
        무엇이 되는지 먼저 로컬에서 잰다.
  다음 단계: 로컬 빌드 후 public/ 에서 20개 URL 표본 확인 → 커밋 → 배포 후 재확인
```

### 중단·인계 기록 (Interrupted / Handed over)
> 중단이 확인되면 여기에 남깁니다(규칙 C). 이어받은 Agent 도 여기에 이어서 적습니다.

```
(없음)
```

---

## 8.1 중단된 작업을 이어받는 절차

### 판정 — 추측하지 말고 실제 상태를 본다

`🟡 진행중` 인데 담당자가 오래 응답이 없다면 **아래 근거로 직접 확인**하세요.

```bash
# 1) 미커밋 변경 = 진행 중이던 흔적
git status --short
git diff

# 2) 파일 수정 시각 = 마지막 활동 시점
ls -lt layouts/**/*.html config/_default/*.toml scripts/* docs/*.md | head

# 3) 남은 잔여물
git stash list
git branch --no-merged main

# 4) 빌드가 되는 상태인지 (반쯤 고친 상태일 수 있음)
pnpm run build

# 5) ★ 자동 커밋이 이미 밀어 넣었는지 확인 (0.3)
git log --oneline -5
tail -30 ~/.scripts/auto_push.log
```

**5번이 이 프로젝트만의 항목입니다.** 다른 Agent 가 중단한 미완성 작업이
**23:30 자동 커밋으로 이미 라이브에 나가 있을 수 있습니다.** `git status` 가
깨끗하다고 해서 "아무 일도 없었다" 로 판단하면 안 됩니다.

**판정 기준**

| 상황 | 판정 | 조치 |
|---|---|---|
| 미커밋 변경 있음 + 파일 수정이 **수 시간 이상 전** | 중단됨 | 8장 로그를 읽고 이어받기. 상태를 `🟡 진행중(인계: 본인)` 으로 |
| 미커밋 변경 없음 + 보드만 `🟡` | 착수 직후 중단 **또는 자동 커밋됨** | `git log` 로 `chore: 일일 자동 생성 컨텐츠` 커밋 안에 코드 변경이 섞였는지 확인 |
| `pnpm run build` 실패 | **반쯤 고친 상태** | 먼저 완성하거나 되돌린 뒤 진행 (사용자에게 보고) |
| 라이브 화면이 이상함 | **미완성이 배포됨** | 되돌림 커밋을 즉시 push. 사용자에게 알림 |
| 판단이 애매함 | — | **사용자에게 확인** (임의로 되돌리지 말 것) |

### 사용자가 할 수 있는 최소 조치

Agent 가 갑자기 멈췄을 때 사용자는 다음 한 줄만 남겨도 충분합니다.

```
- [중단 2026-09-05 15:10] Agent-C 사용량 만료로 중단. 위 항목 이어받을 Agent 필요.
```
