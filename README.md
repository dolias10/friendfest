# FriendFest GitHub Pages 배포

## 파일 배치

GitHub 저장소의 최상위 폴더에 `index.html`, `CNAME`, `assets/`가 함께 있어야 합니다.

`assets/README.txt`에 적힌 이미지 12개를 해당 폴더에 넣어 주세요. 파일명과 대소문자를 바꾸지 말고 원본 PNG를 그대로 사용합니다.

## GitHub Pages 게시

1. GitHub에서 새 저장소를 만들고, 이 폴더 안의 `index.html`, `CNAME`, `assets/`를 저장소 최상위에 올립니다.
2. 저장소의 Settings → Pages로 이동합니다.
3. Build and deployment에서 Deploy from a branch를 선택하고, `main` 브랜치의 `/(root)`를 선택해 저장합니다.
4. Custom domain에 `friendfest.kro.kr`를 입력하고 저장합니다.

## 도메인 DNS

도메인 DNS 관리 화면에서 다음 CNAME 레코드를 추가합니다.

- 유형: `CNAME`
- 이름/호스트: `friendfest`
- 대상/값: `<GitHub 사용자명>.github.io`

`<GitHub 사용자명>`은 실제 GitHub 계정 이름으로 바꿉니다. 저장소 이름이나 `/repository` 경로는 대상 값에 넣지 않습니다. DNS 업체마다 이름/호스트 입력 방식이 다를 수 있습니다.

DNS가 반영되면 GitHub 저장소 Settings → Pages에서 HTTPS 사용(Enforce HTTPS)을 켭니다.
