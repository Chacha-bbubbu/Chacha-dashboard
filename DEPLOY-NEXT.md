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

## 주의

- 페이지의 KPI("가장 급한 마감 12/17")·D-day는 정적 값이라 날짜가 지나면 낡습니다. 정기 루틴(매일 14:00 경품 응모) 보고 때 함께 갱신하면 좋습니다.
- 공개 페이지이므로 이름·연락처·계정·기기 식별번호를 다시 넣지 마세요. `<meta name="robots" content="noindex, nofollow">` 로 검색 노출만 막아 둠(URL 접속은 그대로).
