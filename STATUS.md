# STATUS — jiwumission (jesusiswith.us)

> 마지막 갱신: 2026-12-13 · Class 강좌 재분류 완료(커밋까지). Google AI 17 · AI 다루기 15 · 클로드 12편

## 진행 중
- 없음

## 남은 일 · 보류
- [ ] **로컬 Hugo 가 테마와 안 맞아 `pnpm run build` 가 깨진다** — Homebrew 가 0.171.1 로 올렸는데 테마 모듈은 0.165.0 까지만 지원. CI(0.164.0) 는 정상이라 배포는 영향 없음. 되돌릴지(0.164 고정) 테마를 올릴지 사용자 판단 대기 (12-13부터)
- [ ] GitHub Actions 의 node20 지원 종료 경고 — 액션 태그 올리기(checkout v5 / setup-node v5 / setup-go v6 / pnpm-action-setup v5). 설명만 했고 미적용 (11-04부터)
- [ ] SEO 감사 잔여 항목 — canonical 없음, JSON-LD 0건, robots.txt 가 Cloudflare 관리형이라 저장소 밖에서 고쳐야 함
- [ ] 사용자 결정 대기 — AI 크롤러 정책 · Search Console 등록 · 영문 `/en/` 여부 · `image-optim` 잔여 브랜치 삭제

## 이슈
- 노션 `path` 미정리 2건: 「구글 AI 연결하기 - 부록」과 「Claude 스킬 한국어 안내서」가 아직 `class, ai-study-guide` — Ready 로 바뀌면 nobsync 가 옛 폴더에 되살린다 (12-13 발견)
- **로컬 빌드 실패** (12-13 발견): Hugo 0.171.1 에서 `security.exec.allow` 가 tailwindcss 를 막고, 풀어 줘도 tailwind 가 `/Library/.../AssetCache/Data` 에서 permission denied. 검증이 필요하면 CI 와 같은 0.164.0 을 따로 받아 쓴다 (`gh release download v0.164.0` → `pkgutil --expand-full` → `expanded/Payload/hugo`). `security.toml` 에 `exec.allow` 를 손으로 넣으면 기본 목록을 덮어써 CI 가 깨질 수 있으니 금지
- `content/class/ai-study-guide/` 3개 파일에 미커밋 변경이 남아 있다 (구글 AI 연결하기 ①③④, 노션 재내보내기로 보임). 내 작업이 아니라 손대지 않았다 — **23:30 자동 커밋에 그대로 딸려 나간다**. ③편의 `[SKILL.md](http://skill.md/)` 는 노션이 파일명을 자동 링크로 바꾼 것으로 보여 확인 필요

## 최근 완료
- 12-13 Class 재분류 — 'Google AI' 개명 + 구글 AI 9편·Claude 1편 이동, 301 10줄 (커밋 대기)
- 12-13 Class 메뉴 '청출어람' → 'AI 다루기' 개명 + 3번째로 이동 (URL 불변)
- 12-13 Class 메뉴 '클로드 (Claude)' 2번째 추가 + 「처음 만나는 Claude」 11장 게시 (커밋 74a8c3c, 배포 성공)
- 11-19 Typing Warrior 맥 App Store 링크 추가 (커밋 06ba50c)
- 11-19 Class 메뉴 'Notion' → '노션(Notion)' 개명·최상위 이동 (커밋 992094d)
- 11-04 Typing Warrior 내려받기 주소를 윈도우즈/맥 목록으로 교체 (커밋 d52741a)
- 09-04 CLAUDE.md · AGENTS.md · docs/collaboration-report.md 신설 (커밋 a585d94, 3b4dee4)
