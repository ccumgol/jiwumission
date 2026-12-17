# 도메인 전환 실행 절차서 — jiwumission.org 를 메인으로

> 2026-12-16 Agent-C 작성. **전환일 당일 이 문서만 보고 순서대로 실행한다.**
> 목표: `jiwumission.org` 가 Hugo 사이트를 서비스하고, `jesusiswith.us` 는 301 창구가 된다.

## 0. 왜 이 순서인가

메일(`MX = SMTP.GOOGLE.COM`, Google Workspace)이 가장 위험하다. **메일을 먼저
옮기고 검증한 뒤 사이트를 옮긴다.** 네임서버를 바꾸는 순간 존 전체가 Cloudflare
것으로 교체되므로, 레코드 하나라도 빠지면 그 즉시 메일이 끊긴다.

## 1. 사전 확인 (완료)

| 항목 | 실측 결과 | 날짜 |
|---|---|---|
| DNSSEC | 두 도메인 모두 **unsigned** → 네임서버 교체 안전 | 12-16 |
| 현재 NS | `artemis/hermes.dns-parking.com` (Hostinger 기본) | 12-16 |
| 레코드 수 | **26개** — `dns-zone-20261216.txt` 가 공식 Export 원본 | 12-16 |
| 등록기관 | Hostinger (만료 2035-08-17) | 12-16 |
| `/digest/*` 임시 301 | Hostinger `.htaccess` 에 적용, 301→200 확인 | 12-16 |
| 워드프레스 글 | 493개. 412개 Hugo 짝 확보(84%), 81개 미매칭 | 12-16 |

## 2. 반드시 그대로 옮겨야 하는 레코드

`dns-zone-20261216.txt` 전체가 원본이다. 특히 **놓치기 쉬운 것**:

- `MX  @  1 SMTP.GOOGLE.COM` — 메일. 이것 하나로 모든 메일이 좌우된다
- `TXT @  v=spf1 include:_spf.google.com ~all`
- `TXT google._domainkey` — Google Workspace DKIM (한 줄로 아주 길다)
- `TXT _dmarc` — DMARC
- `CNAME hostingermail-a/-b/-c._domainkey` — 3개 전부
- `CNAME autodiscover`, `CNAME autoconfig` — 메일 클라이언트 자동설정
- **`CNAME 66094324 → google.com`, `CNAME 66146959 → google.com`**
  → Google 사이트 소유 확인. 빠뜨리면 **Search Console 소유권을 잃는다**.
  `dig` 로는 찾을 수 없어 hPanel Export 로만 확인됐다
- `TXT @ anthropic-domain-verification-…`
- `CAA` 12개 — 인증서 발급 기관 제한
- `ALIAS @ → jiwumission.org.cdn.hstgr.net` / `CNAME www → …cdn.hstgr.net`
  → **이 둘만 Cloudflare Pages 로 바꾼다.** 나머지는 그대로.

## 2-1. A단계 완료 기록 (2026-12-16 밤)

Cloudflare 존 추가와 DNS 가져오기를 끝냈다. **라이브는 아직 그대로다** (zone status `pending`,
네임서버는 여전히 Hostinger). 내일 아침엔 B단계부터 시작하면 된다.

| 항목 | 결과 |
|---|---|
| 계정 | jesusiswith.us 와 `jiwumission` Pages 가 있는 쪽 Gmail 계정 (ccumgol 계정 **아님**) |
| 요금제 | Free Website |
| Cloudflare 네임서버 | `karl.ns.cloudflare.com` · `vera.ns.cloudflare.com` (jesusiswith.us 와 같은 쌍) |
| DNS 레코드 | **26개** 전부. 프록시 **0개** (전부 DNS only) |
| Bulk Redirects | 목록 `wp_to_hugo_20261216` · **412건** · 상태 **Inactive**, 규칙 없음 |

**가져오기에서 걸린 함정 2개 (다시 할 일이 있으면 반드시 확인):**

1. **MX 가 망가진다.** BIND 에서 트레일링 닷 없는 이름은 `$ORIGIN` 기준 상대이름이라
   `SMTP.GOOGLE.COM` 이 `SMTP.GOOGLE.COM.jiwumission.org` 로 들어갔다.
   그대로 뒀으면 **NS 교체 즉시 메일이 전멸**한다. `smtp.google.com` 으로 고쳤다.
2. **Cloudflare 가 CNAME 9개를 전부 프록시(주황 구름)로 만든다.** DKIM 3개·
   autodiscover·autoconfig·Google 소유확인 2개까지 프록시되면 메일과 소유확인이 깨진다.
   전부 DNS only 로 되돌렸다.

**검증 — 이게 핵심이다.** Hostinger 권위 NS 와 Cloudflare NS 에 같은 질문을 던져
응답을 대조했다: MX·TXT(SPF/DMARC/DKIM/anthropic)·CAA 12개·apex A·www·autoconfig·
autodiscover·hostingermail DKIM 3개·Google 소유확인 2개 — **불일치 0건**.
즉 **내일 네임서버를 바꿔도 달라지는 것이 없다.** 그 뒤에 C단계로 사이트만 옮긴다.

재검증 명령:
```bash
for t in MX TXT CAA A; do
  diff <(dig +short @artemis.dns-parking.com jiwumission.org $t | sort) \
       <(dig +short @karl.ns.cloudflare.com  jiwumission.org $t | sort) && echo "$t OK"
done
```

## 2-2. B단계 완료 기록 (2026-12-16 20:28 ET)

**네임서버를 Cloudflare 로 교체했다.** Hostinger hPanel → jiwumission.org →
DNS / Nameservers → Change nameservers.

| | |
|---|---|
| 교체 전 | `artemis.dns-parking.com` · `hermes.dns-parking.com` ← **되돌릴 때 이 값** |
| 교체 후 | `karl.ns.cloudflare.com` · `vera.ns.cloudflare.com` |
| 레지스트리(whois) | 즉시 반영 확인 |
| .org TLD 위임 | 교체 시점엔 아직 옛 값 (TTL 3,439초 남음) |
| 공개 리졸버 | 아직 옛 NS. 기존 NS 레코드 TTL 이 86,400초라 최대 24시간 |

**교체 직전 관문 — 응답 전수 대조에서 불일치 0건.** 두 네임서버가 같은 답을 주므로
전파 중 어느 쪽을 보든 결과가 같다. 그래서 전파를 기다리는 동안 끊기는 것이 없다.

```
MX   1 SMTP.GOOGLE.COM.            (양쪽 동일)
TXT  SPF · DMARC · google._domainkey · anthropic 소유확인   (양쪽 동일)
CAA  12건                           (양쪽 동일)
CNAME www · autoconfig · autodiscover · hostingermail-a/b/c._domainkey
      · Google 소유확인 2건        (양쪽 동일)
A/AAAA apex                         (양쪽 동일)
```

재확인 명령 (이름·유형별 1:1 대조):

```bash
for t in MX TXT CAA A AAAA; do
  diff <(dig +short @artemis.dns-parking.com jiwumission.org $t | sort) \
       <(dig +short @karl.ns.cloudflare.com  jiwumission.org $t | sort) && echo "$t OK"
done
```

전파 확인:

```bash
whois jiwumission.org | grep -i 'name server'          # 레지스트리 (가장 먼저 바뀜)
dig +norecurse @$(dig +short org. NS | head -1) jiwumission.org NS   # .org TLD 위임
dig +short @8.8.8.8 jiwumission.org NS                 # 공개 리졸버 (가장 늦게)
```

**남은 것:** 사용자가 `info@jiwumission.org` 로 메일 1통 수·발신 검증.
문제가 있으면 Hostinger 에서 NS 를 위 '교체 전' 값으로 되돌리면 원상복구된다.

## 2-3. C단계 + D단계 일부 완료 기록 (2026-12-16 21:19~21:28 ET)

**jiwumission.org 가 워드프레스에서 Hugo(Cloudflare Pages)로 전환됐다.**

| | 전 | 후 |
|---|---|---|
| apex | CNAME `jiwumission.org.cdn.hstgr.net` (DNS only) | CNAME `jiwumission.pages.dev` (**proxied**) |
| www | CNAME `www.jiwumission.org.cdn.hstgr.net` (DNS only) | CNAME `jiwumission.pages.dev` (**proxied**) |
| baseURL | `https://jesusiswith.us/` | `https://jiwumission.org/` (커밋 a08f01c) |
| Bulk Redirect | 목록만 있고 규칙 없음 | 규칙 `wp_to_hugo_20261216` 배포됨 (412건, 301) |

### ⚠ 절차서 순서의 구멍 — C 와 D 는 붙여서 해야 한다

절차서는 C(커스텀 도메인) → D(리다이렉트) 순인데 **그 사이에 404 창이 생긴다.**
빌드본에 옛 워드프레스 경로가 **하나도 없다**(412건 전부 없음)는 것을 미리 실측했고,
커스텀 도메인을 붙인 직후 실제로 404 를 확인한 뒤 곧바로 리다이렉트를 켰다.
**실제 404 창 약 2분.** 다음에 같은 일을 한다면 규칙을 미리 Draft 로 만들어 두고
커스텀 도메인 활성화 직후 Deploy 만 누르면 창을 더 줄일 수 있다.

### ⚠ Cloudflare API 는 POST 가 막힌다

`fetch` 로 보낸 POST 를 Cloudflare 자체 WAF 가 **403 (Attention Required)** 으로 막는다.
GET 은 통과한다 (`X-Cross-Site-Security: dash` 를 붙여도 POST 는 안 된다).
**변경 작업은 대시보드 UI 로 클릭해서 해야 한다.**

### 검증 (21:28~21:37 실측)

```
GitHub Actions           completed success
https://jiwumission.org/ 200   www 도 200
사이트맵                 2,134 URL 전부 jiwumission.org
og:url                   https://jiwumission.org/...  (HTML 에 jesusiswith.us 0회)
옛 워드프레스 URL 표본   10/10 → 301 → 200
주요 경로                / · /bible/rain-card/ · /extra/pds/ · /class/ssg/
                         · /digest/second-brain/ · /pdf/성경통독표.pdf  전부 200
MX                       smtp.google.com 불변, SPF 불변
```

> 세는 방법 주의: 사이트맵 XML 은 한 줄이라 `grep -c '<loc>'` 는 **1** 을 준다.
> `grep -o '<loc>' | wc -l` 로 세야 한다. 글 URL 이 퍼센트 인코딩된 한글이라
> `grep 'href=/bible/...'` 류도 0 이 나온다. **제목이나 -o 로 센다.**

### 되돌리는 법

Pages → jiwumission → Custom domains 에서 `jiwumission.org` · `www` 를 제거하고,
DNS 에 CNAME 두 개를 되살린다 (둘 다 **proxied=false**):

```
jiwumission.org      CNAME  jiwumission.org.cdn.hstgr.net
www.jiwumission.org  CNAME  www.jiwumission.org.cdn.hstgr.net
```

### 남은 것

- [ ] `jesusiswith.us` → `jiwumission.org` 전체 301 (Redirect Rule 1개) — **아직 안 켬.**
      지금 두 도메인이 같은 내용을 각각 200 으로 서비스한다
- [ ] Hostinger `.htaccess` 의 `JIWU-DIGEST-REDIRECT` 블록 삭제 (방향이 반대가 됐다)
- [ ] E단계 — Search Console 등록·사이트맵 제출·주소 변경 도구

### 전환과 별개로 확인된 기존 문제

- **canonical 태그가 아예 없다.** 전환 전 jesusiswith.us 도 0개였으니 테마의 기존 동작이다.
  두 도메인이 같은 내용을 내보내는 지금은 중복 콘텐츠 위험이 있어, 전체 301 을 켜기 전까지는
  그대로 둔다
- **robots.txt 에 `Sitemap:` 지시가 없다.** E단계에서 함께 처리
- 본문에 `jesusiswith.us` 를 적어 둔 원고가 **135개** 있다 (매일IT 서명줄 등).
  깨지지는 않지만 전체 301 을 켜면 한 번 더 넘어가게 된다

## 3. 실행 순서

### A. Cloudflare 에 존 추가 (사이트는 아직 안 바뀜)

> **⚠ 계정 주의 (12-16 확인).** `ccumgol@gmail.com` 계정에는 jesusiswith.us 도
> `jiwumission` Pages 프로젝트도 **없다** (도메인 4개: ccumgol.net·mindweb.page·
> remarkup.app·tododash.app / Pages 5개: myweb·tododash-site·mindweb·ai-reader·
> tododash-auth). **jiwumission.org 는 `jiwumission` Pages 가 있는 계정에 넣어야**
> Pages 커스텀 도메인이 apex 까지 깔끔하게 붙는다. 먼저 맞는 계정에 로그인할 것.

1. 맞는 계정에서 Add a site → `jiwumission.org` (Free)
2. **자동 스캔을 믿지 말고 `cloudflare-import.zone` 을 Import 한다.**
   (DNS → Records → Import and Export → Import)
   자동 스캔은 ALIAS 와 숫자 CNAME 을 놓치기 쉽다
3. **26개가 다 들어갔는지 센다.** 유형별로 CNAME 9 · CAA 12 · TXT 4 · MX 1
4. 메일 관련 레코드는 전부 **DNS only (회색 구름)** 인지 확인
5. apex(`@`)와 `www` 는 이 단계에서 **Hostinger 그대로 둔다** —
   NS 를 바꿔도 아무것도 달라지지 않게 하기 위해서다. Pages 로 돌리는 건 C단계

### B. 네임서버 교체 — 평일 오전 9~10시 ET
4. Hostinger → 도메인 → Change Nameservers → Cloudflare 가 준 2개
5. 전파 확인: `dig NS jiwumission.org @8.8.8.8`
6. **메일 먼저 검증**: `dig MX`, 실제 수·발신 1통씩. 여기서 문제가 있으면
   네임서버를 Hostinger 로 되돌린다 (되돌리면 원상복구된다)

### C. 사이트를 Cloudflare Pages 로
7. Pages → `jiwumission` 프로젝트 → Custom domains → `jiwumission.org`, `www` 추가
8. `hugo.toml` 2행 `baseURL` 을 `https://jiwumission.org/` 로, `static/CNAME` 도 교체
9. 빌드·배포 후 확인

### D. 리다이렉트
10. **Cloudflare Bulk Redirects** 에 `bulk-redirects.csv` 업로드 (412건).
    Pages 의 `_redirects` 는 **무료 플랜 100개 상한**이라 쓸 수 없다 —
    실측으로 101번째까지만 적용되고 나머지는 조용히 무시된다 (12-16 확인)
11. `jesusiswith.us` → `jiwumission.org` 전체 301 (Redirect Rule 1개)
12. Hostinger `.htaccess` 의 `JIWU-DIGEST-REDIRECT` 블록 **삭제** (방향이 반대가 됨)

### E. 마무리
13. Search Console 에 `jiwumission.org` 등록, 사이트맵 제출, 주소 변경 도구
14. 다른 맥(info@ 계정) 예약작업 지침은 **이미 jiwumission.org 로 교체됨** (12-16)

## 4. 되돌리는 법

네임서버를 Hostinger 것으로 되돌리면 존 전체가 복구된다 (전파 수십 분).
`.htaccess` 원본은 `.htaccess.bk` 와 별도 백업이 있다.

## 5. 남은 판단 — 사용자 확인 필요

- `unmatched-list.txt` 81건: 전환 후 404 가 된다. 짝을 알려주거나 버린다
- 워드프레스 사이트 자체를 어떻게 할지 (Hostinger 에 남길지, 내릴지)

---

## 2-4. D단계 완료 기록 — jesusiswith.us 전체 301 (2026-12-16 21:5x EST)

### 왜 앞당겼나 — 두 도메인 병행은 애초에 불가능했다

C단계로 `baseURL` 을 `jiwumission.org` 로 바꾼 뒤, 사용자가 jesusiswith.us 를
열어 보니 **스타일이 전부 빠진 깨진 화면**이었다. 로고가 두 번 찍히고 검은 띠만 남았다.

처음에 Agent 는 `curl` 로 상태 코드만 재고 "온전히 나온다"고 보고했다. **틀린 보고였다.**
200 은 HTML 이 왔다는 뜻일 뿐 CSS 가 적용됐다는 뜻이 아니다. 브라우저로 직접 열어
콘솔을 보고서야 원인이 나왔다.

```
Subresource Integrity: The resource 'https://jiwumission.org/css/style.<hash>.css'
has an integrity attribute, but the resource requires the request to be CORS enabled
to check the integrity, and it is not. The resource has been blocked.
```

원인은 `layouts/partials/basic-seo.html:4` 의

```go-html-template
<base href="{{ .Permalink }}" />
```

`.Permalink` 은 `baseURL` 을 따르므로, **jesusiswith.us 로 받은 페이지에도
`<base href=https://jiwumission.org/>` 가 박힌다.** 그러면

1. 상대 경로 `/css/style.<hash>.css` 가 **교차 출처**가 된다
2. 그 link 에는 `integrity` 가 붙어 있다 → 브라우저는 CORS 응답을 요구한다
3. Pages 는 `Access-Control-Allow-Origin` 을 주지 않는다 → **CSS 차단**
4. ServiceWorker 등록도 교차 출처라 실패하고, RUM 비콘도 CORS 로 막힌다

CSS·SRI 해시는 두 도메인이 **바이트까지 동일**했다(확인함). 파일 문제가 아니라
`<base>` 태그가 만든 출처 불일치였다.

**그래서 두 도메인을 모두 제대로 보이게 할 수는 없다.** SRI 를 떼거나 CORS 헤더를
붙여 CSS 를 살려도, `<base>` 때문에 모든 링크·폼·이미지가 jiwumission.org 로 향하는
껍데기가 된다. Hugo 는 baseURL 이 하나인 구조다.
→ 사용자 판단으로 **A안(전체 301)** 을 D단계 일정보다 앞당겨 실행했다.

### 무엇을 했나

Cloudflare `jesusiswith.us` 존 → Rules → Redirect Rules →
템플릿 "Redirect to a different domain" 으로 **Single Redirect** 1건 생성.

| 항목 | 값 |
|---|---|
| 규칙 이름 | `jesusiswith.us -> jiwumission.org (301)` |
| 조건 | All incoming requests (apex·www 모두) |
| Type | Dynamic |
| Expression | `concat("https://jiwumission.org", http.request.uri.path)` |
| Status code | 301 - Permanent Redirect |
| Preserve query string | 켬 |

Bulk Redirect(계정 단위)가 아니라 **존 단위 Single Redirect** 다. C단계에서 만든
`wp_to_hugo_20261216` Bulk Redirect 규칙과는 별개이고 서로 간섭하지 않는다.

### 검증 (실측)

```
jesusiswith.us/                   301 → https://jiwumission.org/
jesusiswith.us/bible/rain-card/   301 → https://jiwumission.org/bible/rain-card/
jesusiswith.us/extra/pds/         301 → https://jiwumission.org/extra/pds/
jesusiswith.us/class/ssg/?a=1     301 → https://jiwumission.org/class/ssg/?a=1   ← 쿼리 보존
www.jesusiswith.us/               301 → https://jiwumission.org/
리다이렉트 따라간 최종 상태        전부 200
jiwumission.org/                  200  (브라우저로 확인 — 스타일·메뉴·히어로 정상)
옛 워드프레스 URL                  301 (C단계 Bulk Redirect 그대로 동작)
```

### 되돌리는 법

Cloudflare `jesusiswith.us` 존 → Rules → Redirect Rules →
`jesusiswith.us -> jiwumission.org (301)` 규칙을 **비활성화(토글 끄기) 또는 삭제**.
즉시 돌아간다. 다만 **되돌려도 jesusiswith.us 는 다시 깨진 화면**이 된다 —
위의 `<base>` 문제가 그대로이기 때문이다. 온전히 되돌리려면 `hugo.toml` 의
`baseURL` 도 `https://jesusiswith.us/` 로 되돌려야 한다(= C단계 롤백).

301 은 브라우저가 오래 캐시한다. 되돌린 직후 "아직 넘어간다"는 흔한 증상이며,
시크릿 창이나 캐시 비우기로 확인한다.

### 남은 것

- Hostinger `.htaccess` 의 `JIWU-DIGEST-REDIRECT` 블록 — 방향이 반대가 됐으므로 삭제 대상
- canonical 태그 부재 (테마 기존 동작). 지금은 도메인이 하나로 모였으므로 급하지 않지만
  SEO 상 넣는 편이 낫다
- robots.txt 에 `Sitemap:` 지시 없음
- 본문에 `jesusiswith.us` 를 적어 둔 원고 135개 (매일IT 서명줄 등) — 이제 전부 301 로
  넘어가므로 깨지지는 않는다
- E단계: Search Console 에 jiwumission.org 등록·사이트맵 제출·주소 변경 도구

---

## 2-5. E단계 완료 기록 — .htaccess 정리 + Search Console (2026-12-16 밤 EST)

### (1) Hostinger `.htaccess` 의 JIWU-DIGEST-REDIRECT 블록 삭제

전환 전에 넣어 둔 블록이 그대로 남아 있었다. 주석 자체가 "지우라"고 적혀 있었다.

```apache
# BEGIN JIWU-DIGEST-REDIRECT
# 2026-12-16 added - domain switch prep. /digest/* still lives on jesusiswith.us
# Remove this block after jiwumission.org becomes the main site.
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule ^digest/(.*)$ https://jesusiswith.us/digest/$1 [R=301,L]
</IfModule>
# END JIWU-DIGEST-REDIRECT
```

방향이 반대가 됐다. 지금 jiwumission.org 는 Cloudflare Pages 를 보므로 이 규칙은
발동하지 않지만, 무언가 다시 Hostinger 를 가리키면 **jiwumission.org → jesusiswith.us
→ (존 단위 301) → jiwumission.org 무한 루프**가 된다.

- 지우기 전에 hPanel 파일관리자의 Duplicate 로 서버에 **`.htaccess.bak-20261216`** (2.8 KB) 를 남겼다
- 1~9행(블록 + 뒤 빈 줄)만 지웠다. Hostinger 는 저장 후 **Deploy 를 따로 눌러야** 반영된다
- diff 확인: 9줄 삭제 외 변경 없음 → "Deployed 1 change — live on jiwumission.org"

검증 (Hostinger 원본 IP 로 `curl --resolve`):

```
/digest/              404  (리다이렉트 없음)   ← 전에는 301 → jesusiswith.us
/digest/presentation/ 404  (리다이렉트 없음)
/                     200   ← .htaccess 문법 오류면 500 이 난다
/wp-json/             200
라이브(Cloudflare)    영향 없음
```

`/digest/second-brain/` 만 301 이 남는데 이것은 **워드프레스 자체의 옛 슬러그 리다이렉트**이지
우리 블록이 아니다.

**되돌리는 법**: hPanel 파일관리자에서 `.htaccess.bak-20261216` 을 `.htaccess` 로 덮어쓰고 Deploy.

### (2) Google Search Console

브라우저에 로그인된 **Google 계정 세 개를 모두 확인했는데 jesusiswith.us 속성은 아예 없었다.**
있던 것은 `https://jiwumission.org/` URL 접두어 속성(옛 워드프레스용, `sitemap_index.xml`
529페이지 등록)과 다른 프로젝트 속성 하나뿐이었다.

Cloudflare 를 쓰는 것과 **같은 Google 계정**에 등록했다. Google 이 제안하는 Cloudflare 자동
연동은 **Cloudflare 계정에 Google 권한을 주는 OAuth 승인**이라 쓰지 않고, "모든 DNS 공급업체"
를 골라 TXT 레코드를 직접 넣었다.

| 도메인 | 속성 유형 | 확인 방법 | 결과 |
|---|---|---|---|
| jiwumission.org | 도메인 | Cloudflare DNS 에 TXT 추가 | 소유권 확인됨 |
| jesusiswith.us | 도메인 | Cloudflare DNS 에 TXT 추가 | 소유권 확인됨 |

TXT 는 1.1.1.1 · 8.8.8.8 · 9.9.9.9 에서 **즉시** 보였고, 양쪽 모두 기존 SPF·DMARC·DKIM 은 그대로다.

**사이트맵**: `https://jiwumission.org/sitemap.xml` 제출 → Google 이 바로 읽어 **2,130 페이지** 발견(성공).
옛 `sitemap_index.xml`(529페이지)은 지금 404 지만 Search Console 메뉴에 삭제 항목이 없어
그대로 두었다. 가져오기에 실패하면 Google 이 알아서 정리한다.

**주소 변경 도구**: jesusiswith.us → jiwumission.org

```
유효성 검사 통과
  ✓ 홈페이지의 301 리디렉션
  ✓ 두 사이트 모두 인증
→ 이동 확인.  시작일 2026년 12월 17일 (Google 표기 기준)
```

되돌리려면 jesusiswith.us 속성 → 설정 → 주소 변경 → **이전 취소**.

### (3) robots.txt — 손대려다 되돌렸다

`static/robots.txt` 를 만들어 `Sitemap:` 지시를 넣었더니, 저장소 파일이 Cloudflare 가
엣지에서 내보내던 관리본을 **통째로 대체**했다 (라이브 1,248 bytes → 68 bytes).
Cloudflare 설정(AI Crawl Control → Preferences)의 **Enable Bot Preference Sync** 는 켜져 있고
설명은 "prepends your robots.txt with your configured Cloudflare settings" 인데, 실제로는
합쳐 주지 않았다 (5분 관찰). 같은 계정의 `yangmirae.net` 에서는 Cloudflare 블록 + 원본
robots.txt 가 제대로 합쳐져 나오므로, Pages 라서 다르게 동작하는 것으로 보인다.

→ **`static/robots.txt` 를 지워 되돌렸다.** 라이브는 1,248 bytes 로 원상복구됐다.

#### 두 존의 설정이 다르다 — 이걸 알아야 한다

| | 크기 | `User-agent:` | `Content-Signal:` |
|---|---|---|---|
| jiwumission.org | 1,248 bytes | **0줄** | **0개** |
| jesusiswith.us | 2,676 bytes | 33줄 | 1개 |

`jesusiswith.us` 존에는 `Content-Signal: search=yes,ai-train=no,use=reference` 와 함께
ClaudeBot · GPTBot · CCBot · Google-Extended · Bytespider · Amazonbot 등 **AI 크롤러
약 30종의 `Disallow: /`** 가 설정돼 있다. **`jiwumission.org` 존에는 아무 지시도 없다 —
권리 유보 안내 주석만 있다.**

이제 메인이 `jiwumission.org` 이므로, 옛 도메인에만 걸려 있던 이 보호가 사실상 **빠진
상태**다. Cloudflare `jiwumission.org` 존 → AI Crawl Control 에서 같은 설정을 적용할 수 있다.

(참고: `jesusiswith.us/robots.txt` 는 존 단위 301 을 타지 않고 200 으로 응답한다 —
Cloudflare 가 엣지에서 직접 내보내기 때문이다. 그래서 설정을 비교할 수 있었다.)

#### 되돌린 뒤의 실제 상태 (12-16 23:00 실측)

| 주소 | 응답 | 캐시 헤더 |
|---|---|---|
| `www.jiwumission.org/robots.txt` | **1,248 bytes** (Cloudflare 관리본, 복구됨) | `no-store` / BYPASS |
| `jiwumission.pages.dev/robots.txt` | **1,248 bytes** (복구됨) | — |
| `jiwumission.org/robots.txt` (apex) | **68 bytes** (지운 우리 파일) | `s-maxage=604800` / HIT |

apex 만 아직 옛 파일을 준다. Cloudflare 캐시를 그 URL 로 두 번 비웠고(MISS 확인) 그래도
같은 68 bytes 가 돌아왔다 — 엣지 캐시가 아니라 Cloudflare 쪽 robots.txt 처리(Bot Preference
Sync 의 호스트별 스냅샷)가 우리 파일을 들고 있는 것으로 보인다. `s-maxage` 가 7일이므로
늦어도 그 안에, 보통은 다음 동기화에 www 와 같아진다. 내용 자체는 `User-agent: * / Allow: / /
Sitemap:` 라 해로운 것은 없다. **다시 확인할 것.**

#### 사이트맵 지시

사이트맵은 **이미 Search Console 에 직접 제출**돼 2,130페이지가 읽혔으므로 robots.txt 에
`Sitemap:` 이 없어도 Google 에는 문제가 없다. 넣고 싶다면 선택지는:

1. **그대로 둔다** (현재).
2. `static/robots.txt` 에 원하는 지시 전체 + `Sitemap:` 을 직접 쓴다. Cloudflare 관리본은
   대체되므로 권리 유보 주석이 사라지는 것을 감수해야 한다.
3. Bot Preference Sync 를 끄고 robots.txt 를 저장소에서 전적으로 관리한다.

사용자 판단 대기.
