# STATUS — jiwumission
> 마지막 갱신: 2026-12-23 19:05 · 11월 4주차 리포트 복구 배포 완료, 주간 리포트 영문 제목 3건 한국어 복원. 감사보고서 Critical·High 는 이미 닫힘.

## 진행 중
- 없음

## 남은 일 · 보류
- [ ] Hostinger 워드프레스를 남길지 내릴지 — 사용자 판단 대기
- [ ] 말씀카드 10건을 성경자료로 옮길지 — 사용자 판단 대기

## 이슈
- 한국어 제목 글의 URL 이 퍼센트 인코딩으로 길어진다 (파일명에 한글이 든 글 776개). Hugo `slug:` 로 줄일 수 있고 저장소에 선례 5건(class/ssg)이 있으나, 노션 동기화 글은 **노션 데이터소스에 slug 속성이 없어** 지정할 방법이 없다. 소급 적용은 URL 이 전부 바뀌어 301 이 대량 필요 (12-23 확인)
- 기본 공유 썸네일(`assets/images/og-image.png`)에 **옛 도메인 `jesusiswith.us`** 가 찍혀 있다. 1,961개 페이지가 이 이미지를 쓴다 (12-17 발견)
- QT 1,126건에 글별 대표 이미지가 없어 공유 썸네일이 전부 같다 (12-17 확인)
- 워드프레스 이관 잔재 `author: wp-connect` 36건 · `MyLibrary` 19건 — 사람 이름이 아니다. 스키마는 기관으로 우회했으나 원고는 그대로 (12-17 발견)
- `robots.txt` 에 `Sitemap:` 지시가 없다. 저장소에 넣으면 Cloudflare 관리본(AI 학습 크롤러 31종 차단)을 대체하므로 넣지 않았다. 사이트맵은 Search Console 에 직접 제출돼 있어 Google 에는 문제 없음 (12-17 최종 확인)
- 로컬 `pnpm run build` 가 깨진다 — Homebrew Hugo 0.171.1 이 테마 상한 0.165.0 초과. CI(0.164.0)는 정상. 검증은 CI 와 같은 판 바이너리로 하고 있다 (12-15 발견)
- `mainSections = ["blog"]` 도 사라진 섹션을 가리킨다. 실제 사용처는 검색 모듈의 fallback 3곳뿐이고 `include_sections` 를 명시해 두어 **타지 않는다** — 지금은 무해하지만 정리하면 좋다 (12-17 확인)
- GitHub Actions node20 deprecation 경고
- Cloudflare AI 정책의 `Agents` 항목이 두 존에서 다르다 (jiwumission.org "Allow" / jesusiswith.us "Block on pages with ads"). 광고가 없는 사이트라 실효 차이 없음

## 최근 완료
- 12-23 주간 AI 리포트 영문 제목 3건을 한국어로 복원 (10월 4주차·11월 1·2주차). 파일명은 그대로 둬 짧은 영문 URL 유지, 노션 제목도 함께 수정 (커밋 b72c1ac)
- 12-23 11월 4주차 주간 AI 리포트를 digest/weekly-ai-trends 로 이동 — 잘못된 섹션에 있어 목록에 안 잡혔다. 옛 주소 301 추가, 새 주소 200 확인 (커밋 59e29cc)
- 12-23 AI 특집 글 3편 배포 — 새 AI 모델 총정리, 무료·유료 AI 에이전트. 라이브 3개 페이지와 영상 임베드 확인 · 섹션 소개 파일로 목록 404·기본 공유 이미지 해소 (커밋 5b7475b, 987a39c)
- 12-23 구글 AI 시리즈 1~12편 + 업데이트 문서에 유튜브 영상 임베드 — 노션에 넣고 동기화된 원고를 커밋. 라이브 13개 페이지에서 임베드 확인 (커밋 8cb77fc)
- 12-17 og:image 전면 보강 — 누락 455개 → 2개, JPEG 파생본·og:image:alt·og:type article·og:site_name·og:locale, twitter:creator 무효값 수정 (커밋 840da15)
