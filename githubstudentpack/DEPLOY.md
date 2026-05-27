# 배포 방법

이 폴더는 **빌드 과정이 필요 없는** Docsify 정적 사이트입니다.
GitHub에 푸시하고 GitHub Pages만 켜면 바로 배포됩니다.

## 1) 처음 배포할 때

```bash
# 이 폴더 안에서 실행
git init
git branch -M main
git add .
git commit -m "first deploy"

# GitHub에서 빈 저장소(예: github-class) 만든 뒤
git remote add origin https://github.com/사용자명/github-class.git
git push -u origin main
```

## 2) GitHub Pages 켜기

1. GitHub 저장소 → **Settings** → **Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `main` / **Folder**: `/ (root)` → **Save**
4. 1~2분 후 `https://사용자명.github.io/github-class/` 접속

## 3) 로컬 미리보기 (선택)

```bash
# Node가 있으면
npx docsify-cli@latest serve .
# 또는 파이썬 한 줄
python3 -m http.server 3000
```

브라우저에서 `http://localhost:3000` 접속.

## 4) 내용 수정

- `README.md` → 본문(홈) 내용
- `_sidebar.md` → 좌측 메뉴
- `_coverpage.md` → 첫 화면(랜딩)
- `index.html` → 테마 색·폰트 (네이비 `#1a2856`, 골드 `#c9a961`)

수정 후 push만 하면 GitHub Pages가 자동 반영합니다.

```bash
git add .
git commit -m "update content"
git push
```
