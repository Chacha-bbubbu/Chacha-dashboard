# 배포 남은 단계 (2026-12-16 00:5x 기준)

`index.html`은 개인정보 제거·최신화를 마치고 아래 폴더에서 커밋까지 끝난 상태입니다.

- 폴더: `work/chacha-dashboard/` (git, main 브랜치, 커밋 `4439f79`)
- 파일: `index.html` (42KB, 외부 의존성 없음), `README.md`

## 막힌 지점 (GitHub 앱 권한)

```
$ gh repo create chacha-dashboard --public --source=. --remote=origin --push
GraphQL: Chacha-bbubbu does not have the correct permissions to execute `CreateRepository` (createRepository)

$ gh api -X POST /user/repos -f name=chacha-dashboard -F private=false
{"message":"Resource not accessible by integration","status":403}
```

→ Pickle의 GitHub 연결 토큰은 저장소 **생성** 권한이 없습니다(App 설치 권한 범위 밖). 우회하지 않았습니다.

## 저장소가 준비된 뒤 실행할 명령

```bash
cd work/chacha-dashboard
git remote add origin https://github.com/Chacha-bbubbu/chacha-dashboard.git   # 이미 있으면 생략
git push -u origin main

# GitHub Pages 활성화 (main 브랜치 root)
gh api -X POST repos/Chacha-bbubbu/chacha-dashboard/pages \
  -f 'source[branch]=main' -f 'source[path]=/'

# 배포 상태 확인
gh api repos/Chacha-bbubbu/chacha-dashboard/pages --jq '.status,.html_url'
curl -s -o /dev/null -w '%{http_code}\n' https://chacha-bbubbu.github.io/chacha-dashboard/
```

Pages API도 권한이 막히면 저장소 → Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `/ (root)` → Save (사용자 3클릭).

## 배포 후 확인

1. `curl` 200 확인 + 브라우저로 실제 렌더링·탭 전환·할 일 추가·메모 저장 동작 확인
2. 대시보드의 `이 대시보드` 카드에 적힌 주소(`chacha-bbubbu.github.io/chacha-dashboard`)와 실제 주소가 같은지 확인
