# 수업자료 저장소

> 미림마이스터고 뉴미디어소프트웨어과 수업자료 모음

이 저장소는 수업에서 사용한 자료를 하위 디렉토리 단위로 보관합니다.
각 디렉토리는 독립된 정적 사이트(Docsify)로 구성되어 있어, GitHub Pages에서 바로 열람할 수 있습니다.

## 📚 수업자료 목록

| 자료 | 설명 | 바로가기 |
|------|------|---------|
| [githubstudentpack](./githubstudentpack/) | GitHub 원격 저장소 연동과 주요 기능 | [열기](./githubstudentpack/) |

## 🌐 웹페이지로 보기

GitHub Pages가 활성화되어 있다면 아래 주소에서 전체 목록을 볼 수 있습니다.

```
https://<사용자명>.github.io/<저장소명>/
```

루트의 `index.html`이 각 수업자료로 이동하는 링크를 보여주고,
각 하위 디렉토리는 자체 Docsify 사이트로 동작합니다.

## ➕ 새 수업자료 추가하기

1. 루트에 새 디렉토리를 만듭니다. (예: `webbasics/`)
2. 그 안에 `index.html`, `README.md`, `_sidebar.md`, `_coverpage.md`, `.nojekyll`을 배치합니다.
   - 기존 `githubstudentpack/` 폴더를 복사해 내용을 바꾸는 방법이 가장 빠릅니다.
3. 루트의 `index.html`과 이 `README.md`의 목록에 새 항목을 추가합니다.
4. 커밋·푸시하면 GitHub Pages가 자동 반영합니다.

## 🛠️ 로컬에서 미리보기

```bash
# Node가 있으면
npx docsify-cli@latest serve .

# 또는 파이썬 한 줄
python -m http.server 3000
```

브라우저에서 `http://localhost:3000` 접속.
