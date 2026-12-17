# 배포 완료 기록 (2026-12-16 01:04 KST)

- **실제 접속 주소**: https://chacha-bbubbu.github.io/Chacha-dashboard/ (HTTP 200)
  - ⚠️ 소문자 `…github.io/chacha-dashboard/`는 **404**. 저장소 이름이 `Chacha-dashboard`(대문자 C)로 만들어져 있어 대소문자를 맞춰야 열립니다.
- 저장소: https://github.com/Chacha-bbubbu/Chacha-dashboard (공개, main, Pages: main / root, https_enforced)
- 커밋: `4439f79` 초기 → `39846e5` 주소 표기 수정 → `7ac7f05` 카드 정렬 수정
- 파일: `index.html`(공개용), `README.md`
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

---

## 2026-12-17 23:30 — 순수 부수입 전용으로 전면 재구성 (현재 구조)

- 지시: 차차 님 "비서실 대시보드에서 부수입과 관련없는 건 다 빼줘" (2026-12-17 23:14).
- 파일: `index.html` 단일 파일 · 외부 라이브러리 없음 · `<meta name="robots" content="noindex, nofollow">` 유지.
- **탭 3개 구조** (탭 하나만 보이는 방식, 기본 선택은 ①):

| 탭 | `data-tab` | 섹션 id | 내용 |
|---|---|---|---|
| ① 💰 수익 현황 | `revenue` | `#sec-revenue` | 부수입 3축(경품 당첨·디지털 상품·지원금·기타) + 당첨 발표 일정 |
| ② 🎁 쌀먹 대장 | `ssalmeok` | `#sec-ssalmeok` | 무료 경품·퀴즈 장부 61건(응모 완료 38건) · 검색·필터·정렬·D-day |
| ③ 🛠️ 부수입 파이프라인 | `pipeline` | `#sec-pipeline` | 4대 트랙(2027 캘린더·플래너 / 지원금 전수 조사 / AI 전자책 / 라인 이모티콘) + 쇼츠·달러 설문 + 쪼꼬·꼬미 협업 + 차차 님 손 필요 단계 + 다음 할 일 |

- 헤더 KPI 5칸: 확인된 수익 0원 · 쌀먹 응모 완료 38건(`#heroDone`, 스크립트가 장부에서 자동 계산) · 부수입 트랙 4개 · 첫 당첨 발표 12/21(D-day 자동) · 판매 등록 0건(승인 대기).
- **지운 것**: 전체/지금 할 일/정기 루틴/작업 기록 탭, 크리스마스·주말 나들이, 어린이박물관·입화산, 국가건강검진, 가족 대리 통화, 아이 어린이집 사진, iPad 기기 정보 카드, 쇼핑몰 리뷰 적립 카드, '연락처 · 비서실 원칙' 섹션, 오늘의 메모. 아침 브리핑·주말 나들이 루틴 설명도 제거하고, 14:00 경품 응모 루틴은 쌀먹 대장 탭의 한 줄 안내로만 남김.
- **남긴 상호작용**: 쌀먹 대장 검색·필터·정렬, 쇼츠 첫 편 주제 선택(5후보), '다음 할 일' 체크리스트(새 저장 키 `chacha-side-income-v1`, 시드 5개). 옛 개인 할 일 데이터는 키가 달라 화면에 나오지 않음.
- 개인정보: 본명·연락처·생년월일·주소·계정 없음. 장부 메모에 있던 '30대·여성' 같은 응답자 속성 표기도 삭제.
- `scheduled-actions/🎁-매일-무료-경품-퀴즈-응모/action.md` 6단계와 충돌 없음 — 같은 `#sec-ssalmeok`(`SM_ITEMS`)·`#sec-revenue`·히어로 KPI·탭 배지를 그대로 갱신하면 된다. 바뀐 점은 탭 순서(수익 현황이 첫 탭)와 '전체' 탭이 없다는 것뿐.

### 금액·수치를 고칠 때

- 히어로 KPI `확인된 수익`(숫자) · 탭 배지 `💰 수익 현황`의 `0원` · `#sec-revenue`의 `.amt`/`.formula`/`.rows` · KPI 3칸 · 항목 카드의 `.rev-money`·'최근' 날짜를 함께 고친다.
- 합계 규칙: **당첨·판매·입금이 확인된 금액만**. 추정·예상 금지, 구매 적립(캐시백) 제외, **쇼핑몰 리뷰·네이버페이 포인트 적립 제외**(2026-12-17 지시).
- 장부: 스크립트의 `SM_ITEMS`에 `{t:제목, o:기관, d:'YYYY-MM-DD', s:'done|go|diy|hold|no|win', p:혜택, v:대표금액, u:링크, m:메모}` 형식으로 넣는다. `s:'win'`은 당첨 KPI에 잡힌다.
- 쌀먹 응모 완료 수·탭 배지는 스크립트가 `SM_ITEMS`에서 계산하므로, 상단 히어로 KPI 문구(12/17 등)만 손으로 맞추면 된다.

### 이력 (지금 화면과 다름)

- 2026-12-17 23:00 `💰 수익 현황` 탭 추가(`7b24bc1`). 당시 네이버페이 리뷰 6,900원 + 포인트 1,484원 = 8,384원으로 집계(`e634821`).
- 2026-12-17 23:15 리뷰·포인트 적립 제외 → 수익 0원·3축(`97e38f0`).
- 2026-12-17 23:30 이 문서의 구조로 전면 재구성.

## 주의

- 히어로 KPI의 '12/17'·판매 등록·트랙 단계 문구는 정적 값이라 날짜가 지나면 낡습니다. 매일 14:00 응모 보고나 부수입 협업 보고 때 함께 갱신하세요.
- 공개 페이지이므로 이름·연락처·계정·기기 식별번호를 다시 넣지 마세요. `noindex, nofollow`는 검색 노출만 막고 URL 접속은 그대로 열립니다.
