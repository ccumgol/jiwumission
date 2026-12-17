# STATUS — jiwumission
> 마지막 갱신: 2026-12-16 21:40 · jiwumission.org 가 Hugo 로 전환 완료, 마무리 단계 남음

## 진행 중
- 도메인 전환: C단계까지 끝났다. jiwumission.org 가 Hugo 를 서비스하고 옛 URL 412건은 301 로 넘어간다

## 남은 일 · 보류
- [ ] jesusiswith.us → jiwumission.org 전체 301 — 사용자 확인 대기 (12-16부터)
- [ ] Hostinger .htaccess 의 JIWU-DIGEST-REDIRECT 블록 삭제 (방향이 반대가 됐다)
- [ ] E단계 — Search Console 등록·사이트맵 제출·주소 변경 도구
- [ ] 본문이 빈 글 2건(draft 처리됨) — 지울지 새로 쓸지 사용자 판단 (12-16부터)
- [ ] 전환 후 Hostinger 워드프레스를 남길지 내릴지 (12-16부터)

## 이슈
- 로컬 `pnpm run build` 깨짐 — Homebrew Hugo 0.171.1 이 테마 상한 0.165.0 초과.
  검증은 0.164.0 바이너리를 따로 받아 쓰고 있다 (CI 와 같은 판)

## 최근 완료
- 12-16 C단계 — jiwumission.org 를 Hugo 로 전환, Bulk Redirect 412건 (커밋 a08f01c)
- 12-16 이관분 40건 섹션 관례 정리 + PDF 5종 내재화 + 빈 글 2건 draft
- 12-16 도메인 전환 B단계 — 네임서버 교체, 응답 전수 대조 불일치 0건 (커밋 aff16a2)
- 12-16 자료실 17건 구조 정리 (커밋 5c95a7c)
- 12-16 중복 24건 삭제 (커밋 8976436)
- 12-16 워드프레스 미매칭 81건을 Hugo 로 이관, 이미지 128개 webp (커밋 67fbda5)
