# STATUS — jiwumission (jesusiswith.us)
> 마지막 갱신: 2026-12-16 19:30 · 파일 수 12% 감축 배포 완료. 도메인 전환 1단계(영상·소식지 주소 교체) 완료. DNS 이전은 평일 오전 대기.

## 진행 중
- 도메인 통합 — **jiwumission.org 를 메인, jesusiswith.us 를 301** 로 방향 확정(12-16). 실행 전 단계.
  경로가 동일해 와일드카드 301 1줄이면 되고, 워드프레스 493글은 버리기로 함.
  최대 위험은 메일(MX=SMTP.GOOGLE.COM) — 네임서버 변경 시 MX·SPF·DKIM 보존 필수.

## 남은 일 · 보류
- [ ] 이관한 81건 중 **중복 후보 24건** 삭제 여부 — 사용자 확인 대기 (12-16부터)
- [ ] **12/17(목) 오전 9~10시 ET** — 네임서버 교체(B단계) 후 메일 검증, 이어서 C~E단계
      ⚠️ MX=SMTP.GOOGLE.COM · SPF/DKIM 보존 필수. 메일 검증 먼저, 사이트 전환은 그 뒤
- [ ] 전환 완료 후 Hostinger `.htaccess` 의 `JIWU-DIGEST-REDIRECT` 블록 제거
- [ ] 도메인 전환 A단계 — Search Console 두 도메인 등록·소유확인 (전환의 전제조건)
- [ ] jiwumission.org(WordPress+Kadence, Hostinger) 처리 방향 — 301 창구 / Hugo 이전 / 현상 유지
- [ ] Hostinger 플랜 용량 확인 — 다른 기관 홈페이지들과 공유하는 공간, 배포본 403MB 수용 가능한지
- [ ] 로컬 Hugo 0.171.1 이 테마 상한 0.165.0 과 안 맞아 `pnpm run build` 실패 — 0.164.0 고정 또는 테마 갱신 필요
- [ ] 「구글 AI 연결하기 ③」의 `[SKILL.md](http://skill.md/)` 자동 링크 2곳 — 되돌릴지 확인 대기

## 이슈
- 두 사이트에 같은 글이 중복 발행됨(노션 `Status`→WordPress, `Obsidian_status`→Hugo). 검색 중복 콘텐츠 (12-16 확인)

## 최근 완료
- 12-16 워드프레스 미매칭 81건 Hugo 이관 — 이미지 128개 webp, 중복 후보 24건 목록화 (커밋 67fbda5)
- 12-16 도메인 전환 A단계 완료 — Cloudflare 존·DNS 26개·Bulk Redirects 412건. NS 교체 무해 확인(불일치 0)
- 12-16 도메인 전환 2단계 준비 — DNS 존 26개 전수 확보 + 워드프레스 412개 리다이렉트 지도 (docs/domain-migration/)
- 12-16 영상·소식지 안내 주소를 jiwumission.org 로 교체(양쪽 맥 6곳) + Hostinger /digest/* 301 추가, 301→200 검증
- 12-16 배포 파일 7,392→6,468(-12%), gif 4개→mp4 로 20.5MB 회수 (커밋 c3b0c53, 배포 성공)
- 12-14 Class 재분류 마무리 — 섹션 제목·메뉴 순서·노션 path 정리 (커밋 5fb3542)
- 12-13 Class 강좌 재분류 — 'Google AI' 개명 + 10편 이동 (커밋 64aaa25)
- 12-13 「처음 만나는 Claude」 11장 게시 + 메뉴 추가 (커밋 74a8c3c)
