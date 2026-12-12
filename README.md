# 개인 포트폴리오

`index.html`을 브라우저에서 열면 미리볼 수 있습니다.

## 내용 수정

- `index.html` 상단의 `title`, 문서 설명, 헤더의 사이트 이름을 바꿉니다.
- 소개와 연락처 문장을 공개할 내용으로 바꿉니다. 이메일 링크는 `<a href="mailto:hello@example.com">이메일</a>` 형식을 사용합니다.
- 프로젝트를 추가하려면 프로젝트 영역의 HTML 예시를 복사하고 제목, 링크, 설명을 바꿉니다.
- 색상은 `styles.css` 상단의 색상 변수에서 바꿀 수 있습니다.

## GitHub Pages 배포

1. GitHub에 `사용자이름.github.io`라는 공개 저장소를 만듭니다. 같은 이름으로 운영 중인 사이트가 있다면 `personal-site` 같은 새 저장소 이름을 사용합니다.
2. `index.html`, `styles.css`, `.nojekyll`, `README.md`를 저장소의 `main` 브랜치 루트에 올립니다.
3. 저장소의 **Settings → Pages**에서 **Deploy from a branch**, **main**, **/(root)**를 선택하고 저장합니다.
4. 배포가 끝나면 **Settings → Pages**에서 사이트 주소를 확인합니다. 이후 `main`에 수정 사항을 저장하면 GitHub Pages가 다시 배포합니다.

[GitHub Pages 배포 설정](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
