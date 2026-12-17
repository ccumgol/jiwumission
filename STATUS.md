# STATUS — jiwumission
> 마지막 갱신: 2026-12-16 22:45 · 도메인 전환 완전히 끝. Search Console 등록·주소 변경까지 접수됨.

## 진행 중
- 없음 (전환 C·D단계 완료, 검증까지 끝)

## 남은 일 · 보류
- [ ] Hostinger 워드프레스를 남길지 내릴지 — 사용자 판단 대기
- [ ] 말씀카드 10건을 성경자료로 옮길지 — 사용자 판단 대기

## 이슈
- **23:30 자동 푸시(launchd `com.jiwumission.autopush`)가 2026-07-31 부터 돌지 않는다.** `launchctl list` 의 마지막 종료 코드 126(실행 불가), `~/.scripts/auto_push.log` 마지막 기록 2026-07-30, `chore: 일일 자동 생성 컨텐츠 추가` 커밋도 07-30 이 마지막. 07-31 20:36 에 `~/.scripts/auto_push.sh` 가 Desktop 안 파일을 가리키는 심볼릭 링크로 바뀐 시점과 맞아떨어진다 — launchd 에이전트의 Desktop 접근 권한(TCC) 문제로 보인다. 일일 원고 자체는 계속 생기고 커밋되고 있어 당장 콘텐츠 공백은 없다 (12-16 발견)
- jiwumission.org(apex) 의 robots.txt 가 아직 지운 옛 파일 68 bytes 를 준다 (www·pages.dev 는 복구됨). 캐시 비우기 2회로도 안 바뀜 — 7일 안에 자동 복구 예상, 다시 확인 필요 (12-16)
- **jiwumission.org 존에는 AI 크롤러 차단이 하나도 없다** (주석뿐). 옛 도메인 jesusiswith.us 존에는 ClaudeBot·GPTBot 등 약 30종 차단이 걸려 있다 — 메인이 바뀌었으니 같은 설정을 옮겨야 한다 (12-16 발견)
- robots.txt 에 `Sitemap:` 지시가 없다. 저장소에 넣으면 Cloudflare 관리본을 대체한다 — 선택지는 docs/domain-migration/README.md 2-5 (3) (12-16)
- canonical 태그가 아예 없다 (테마 기존 동작, 전환 전에도 0개). 도메인이 하나로 모여 급하진 않으나 넣는 편이 낫다 (12-16 확인)
- 로컬 `pnpm run build` 가 깨진다 — Homebrew Hugo 0.171.1 이 테마 상한 0.165.0 초과. CI(0.164.0)는 정상 (12-15 발견)
- GitHub Actions node20 deprecation 경고

## 최근 완료
- 12-16 사이트 검색 복구 — `include_sections` 가 사라진 `blog` 섹션을 가리켜 색인이 비어 있었다 (issue_report Issue 44)
- 12-16 jiwumission.org 존 AI 학습 크롤러 차단 (Training: Disallow)
- 12-16 Search Console 두 도메인 등록·사이트맵 2,130페이지 제출·주소 변경 접수
- 12-16 Hostinger .htaccess 의 JIWU-DIGEST-REDIRECT 블록 삭제 (서버에 백업 남김)
- 12-16 이관분 중복 5건 + 고아 이미지 21개 삭제 (사용자 승인)
- 12-16 jesusiswith.us 전체 301 → jiwumission.org (Cloudflare Single Redirect). 원인: `<base href>` + SRI/CORS 로 두 도메인 병행 불가
- 12-16 본문 없던 이관 글 2건 처리 — NotebookLM 썸네일 발행·프리젠테이션 글 삭제 (커밋 c9e704a)
- 12-16 사이트 기본 주소를 jiwumission.org 로 전환 (C단계, 커밋 a08f01c)
- 12-16 이관분 40건 섹션 관례 정리 + 전환 후 깨질 링크 정리 (커밋 ad40f92)
- 12-16 네임서버를 Cloudflare 로 교체 (B단계, 메일 수·발신 확인 완료, 커밋 aff16a2)
