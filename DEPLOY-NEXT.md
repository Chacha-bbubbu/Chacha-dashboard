# 배포 완료 기록 (2026-12-16 01:04 KST)

- **실제 접속 주소**: https://chacha-bbubbu.github.io/Chacha-dashboard/ (HTTP 200)
  - ⚠️ 소문자 `…github.io/chacha-dashboard/`는 **404**. 저장소 이름이 `Chacha-dashboard`(대문자 C)로 만들어져 있어 대소문자를 맞춰야 열립니다.
- 저장소: https://github.com/Chacha-bbubbu/Chacha-dashboard (공개, main, Pages: main / root, https_enforced)
- 커밋: `4439f79` 초기 → `39846e5` 주소 표기 수정 → `7ac7f05` 카드 정렬 수정
- 파일: `index.html`(공개용, 47KB), `README.md`
- 검증: curl 200 · 브라우저 렌더링/탭 전환/할 일 추가·체크·삭제/메모 자동 저장·새로고침 후 유지 확인 · 스크린샷 `downloads/dashboard-live-top.png`, `-mid.png`, `-desk.png`

## Pages 활성화는 사용자가 직접 함 (앱 권한 밖)

```
gh api -X POST repos/Chacha-bbubbu/chacha-dashboard/pages … → 403 Resource not accessible by integration
```
→ 차차 님이 Settings → Pages 에서 `Deploy from a branch` / `main` / `/ (root)` 로 켬.

## 나중에 내용을 고칠 때

```bash
cd work/chacha-dashboard   # git 저장소, origin = https://github.com/Chacha-bbubbu/chacha-dashboard.git
# index.html 수정 후
git add -A && git commit -m "…" && git push origin main
# 30~90초 뒤 https://chacha-bbubbu.github.io/Chacha-dashboard/ 반영 (CDN 캐시로 최대 10분 지연 가능)
```

## 2026-12-16 03:00 추가 — '🎁 쌀먹 대장' 탭

- 커밋: `6639291` 탭·장부 추가 → `abf81f7` 넓은 화면 2열·KPI 문구
- 새 탭: `data-tab="ssalmeok"` · 섹션 `#sec-ssalmeok` · 데이터는 `index.html` 안 `SM_ITEMS` 배열(26건, 2026-12-16 확인 기준)
- 기능: KPI 5개(총 수집·응모 완료·당첨·수상·오늘 마감·임박 3일) · 검색 · 필터 칩(전체/응모완료/바로신청/응모제작/오늘마감/본인확인/제외) · 정렬(우선순/상금순/마감순) · D-day 자동 계산
- 검증: 라이브 페이지에서 탭 전환·필터(바로신청 8건, 응모완료 11건)·정렬(상금순 → 50만원 조세심판원 1위)·검색("커피" 4건) 확인 · 스크린샷 `downloads/dashboard-ssalmeok.png`, `downloads/dashboard-ssalmeok-done.png`
- 장부를 고칠 때: `SM_ITEMS`에 `{t:제목, o:기관, d:'YYYY-MM-DD', s:'done|go|diy|hold|no|win', p:혜택, v:대표금액, u:링크, m:메모}` 형식으로 넣고 `git push`. `s:'win'`이 당첨·수상 KPI에 잡힙니다.

## 2026-12-17 23:00 추가 — '💰 수익 현황' 탭

- 커밋: `7b24bc1` 탭·장부 추가 → `52f00ef` 금액 단위 여백 조정
- 새 탭: `data-tab="revenue"` · 섹션 `#sec-revenue` · 히어로 KPI 맨 앞에 '확인된 수익'
- 합계 규칙(반드시 유지): **실제로 적립·입금이 확인된 금액만** 더한다. 추정·예상 금액 금지, 구매 적립(캐시백)은 수익으로 세지 않음. 2026-12-17 기준 총 8,384원 = 네이버페이 리뷰 적립 6,900원(11/15 2,000 + 11/28 3,450 + 12/16 리뷰 12건 1,450) + 포인트 뽑기·클릭 적립 1,484원(12/01, 12/16 사이트 AI 참여 금지 조항으로 중단). 경품·디지털 상품·지원금은 0원.
- 숫자는 별도 스크립트 없이 `index.html` 안에 정적으로 적혀 있다. 금액을 바꿀 때는 ① 히어로 KPI ② 탭 배지 ③ `#sec-revenue`의 합계·구성 비율 막대(`width:82.3%` / `17.7%`) ④ 항목별 카드의 금액·'최근 갱신' ⑤ KPI 4칸을 함께 고친다.
- 검증: 라이브 페이지 200 · 탭 전환으로 다른 섹션 숨김 확인 · 스크린샷 `downloads/dashboard-revenue.png`
- 정기 작업(`scheduled-actions/🎁-매일-무료-경품-퀴즈-응모/action.md` 6단계)이 이 탭을 함께 갱신한다.

## 2026-12-17 23:06 추가 — 12/16 리뷰 적립 1,450원 반영

- 커밋: `e634821` 수익 현황: 12/16 네이버페이 리뷰 12건 +1,450원 반영 (총 6,934 → 8,384원)
- 빠져 있던 2026-12-16 네이버페이 적립 리뷰 12건(+1,450원, 잔액 9,895 → 11,345원 / `memory/episodes/2026-12-16-0944~2026-12-16-1001-쿠팡-접속-차단-확인과-네이버페이-적립-리뷰-12건(+1,450원)-완료.md` 확인분)을 반영.
- 수치: 리뷰 적립 5,450 → **6,900원**(11/15 2,000 + 11/28 3,450 + 12/16 1,450, 최근 갱신 `2026-12-16`) · 포인트 1,484원 유지 · 총 누적/순수익/히어로 KPI/탭 배지 6,934 → **8,384원** · 비율 막대 82.3% / 17.7% · KPI '리뷰·포인트 적립' 최근 12/16.
- 검증: `origin main` 푸시(`d4cd589..e634821`) · 라이브 페이지 HTTP 200에서 `8,384` 6곳·`6,900` 3곳·`82.3%`·`1,450` 확인, `6,934`·`5,450` 0곳 · 스크린샷 `downloads/dashboard-revenue.png`(히어로·탭·요약) / `downloads/dashboard-revenue-cards.png`(항목 카드: 6,900원·12/16 리뷰 12건 1,450원).
- 주의: GitHub Pages/CDN 캐시 때문에 브라우저는 이전 문서(6,934)를 보여 줄 수 있다. 확인할 때는 `?v=…` 같은 캐시 회피 쿼리를 붙여 연다.

## 주의

- 페이지의 KPI("가장 급한 마감 12/17")·D-day는 정적 값이라 날짜가 지나면 낡습니다. 정기 루틴(매일 14:00 경품 응모) 보고 때 함께 갱신하면 좋습니다.
- 공개 페이지이므로 이름·연락처·계정·기기 식별번호를 다시 넣지 마세요. `<meta name="robots" content="noindex, nofollow">` 로 검색 노출만 막아 둠(URL 접속은 그대로).
