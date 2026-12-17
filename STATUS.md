# STATUS — jiwumission
> 마지막 갱신: 2026-12-17 04:10 · 감사보고서 Critical 3건 + High 핵심 + 공유 썸네일까지 닫힘. 열린 것은 콘텐츠·디자인 판단 항목.

## 진행 중
- 없음

## 남은 일 · 보류
- [ ] Hostinger 워드프레스를 남길지 내릴지 — 사용자 판단 대기
- [ ] 말씀카드 10건을 성경자료로 옮길지 — 사용자 판단 대기

## 이슈
- 기본 공유 썸네일(`assets/images/og-image.png`)에 **옛 도메인 `jesusiswith.us`** 가 찍혀 있다. 1,961개 페이지가 이 이미지를 쓴다 (12-17 발견)
- QT 1,126건에 글별 대표 이미지가 없어 공유 썸네일이 전부 같다 (12-17 확인)
- 워드프레스 이관 잔재 `author: wp-connect` 36건 · `MyLibrary` 19건 — 사람 이름이 아니다. 스키마는 기관으로 우회했으나 원고는 그대로 (12-17 발견)
- `robots.txt` 에 `Sitemap:` 지시가 없다. 저장소에 넣으면 Cloudflare 관리본(AI 학습 크롤러 31종 차단)을 대체하므로 넣지 않았다. 사이트맵은 Search Console 에 직접 제출돼 있어 Google 에는 문제 없음 (12-17 최종 확인)
- 로컬 `pnpm run build` 가 깨진다 — Homebrew Hugo 0.171.1 이 테마 상한 0.165.0 초과. CI(0.164.0)는 정상. 검증은 CI 와 같은 판 바이너리로 하고 있다 (12-15 발견)
- `mainSections = ["blog"]` 도 사라진 섹션을 가리킨다. 실제 사용처는 검색 모듈의 fallback 3곳뿐이고 `include_sections` 를 명시해 두어 **타지 않는다** — 지금은 무해하지만 정리하면 좋다 (12-17 확인)
- GitHub Actions node20 deprecation 경고
- Cloudflare AI 정책의 `Agents` 항목이 두 존에서 다르다 (jiwumission.org "Allow" / jesusiswith.us "Block on pages with ads"). 광고가 없는 사이트라 실효 차이 없음

## 최근 완료
- 12-17 og:image 전면 보강 — 누락 455개 → 2개, JPEG 파생본·og:image:alt·og:type article·og:site_name·og:locale, twitter:creator 무효값 수정 (커밋 840da15)
- 12-17 JSON-LD 구조화 데이터 (Organization·WebSite·Article·Course·BreadcrumbList) — 감사보고서 H-1 해소, Schema.org validator 오류 0
- 12-17 www → apex 301 (Cloudflare Single Redirect) — 감사보고서 C-2 해소
- 12-17 canonical 태그 전면 적용 (self-referencing, 2,838개) — 감사보고서 최우선 항목 C-1 해소
- 12-16 23:30 자동 푸시 해제 — launchd 에이전트 내리고 plist 보관, CLAUDE.md·README·features·manual 서술 정정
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
