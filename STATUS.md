# STATUS — jiwumission
> 마지막 갱신: 2026-12-16 22:05 · 도메인 전환 끝. jiwumission.org 가 메인, jesusiswith.us 는 전체 301.

## 진행 중
- 없음 (전환 C·D단계 완료, 검증까지 끝)

## 남은 일 · 보류
- [ ] 이관분 중복 후보 5건 삭제 여부 — 사용자 판단 대기 (12-16부터, 목록은 docs/domain-migration/wp-import-20261216.md)
- [ ] Hostinger `.htaccess` 의 `JIWU-DIGEST-REDIRECT` 블록 삭제 — 전환으로 방향이 반대가 됨
- [ ] E단계: Search Console 에 jiwumission.org 등록·사이트맵 제출·주소 변경 도구
- [ ] Hostinger 워드프레스를 남길지 내릴지 — 사용자 판단 대기
- [ ] 말씀카드 10건을 성경자료로 옮길지 — 사용자 판단 대기

## 이슈
- canonical 태그가 아예 없다 (테마 기존 동작, 전환 전에도 0개). 도메인이 하나로 모여 급하진 않으나 넣는 편이 낫다 (12-16 확인)
- robots.txt 에 `Sitemap:` 지시가 없다 (12-16 확인)
- 로컬 `pnpm run build` 가 깨진다 — Homebrew Hugo 0.171.1 이 테마 상한 0.165.0 초과. CI(0.164.0)는 정상 (12-15 발견)
- GitHub Actions node20 deprecation 경고

## 최근 완료
- 12-16 jesusiswith.us 전체 301 → jiwumission.org (Cloudflare Single Redirect). 원인: `<base href>` + SRI/CORS 로 두 도메인 병행 불가
- 12-16 본문 없던 이관 글 2건 처리 — NotebookLM 썸네일 발행·프리젠테이션 글 삭제 (커밋 c9e704a)
- 12-16 사이트 기본 주소를 jiwumission.org 로 전환 (C단계, 커밋 a08f01c)
- 12-16 이관분 40건 섹션 관례 정리 + 전환 후 깨질 링크 정리 (커밋 ad40f92)
- 12-16 네임서버를 Cloudflare 로 교체 (B단계, 메일 수·발신 확인 완료, 커밋 aff16a2)
