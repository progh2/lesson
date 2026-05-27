# GitHub 원격 저장소 연동과 주요 기능

> 미림마이스터고 뉴미디어소프트웨어과 수업자료

---

## 학습 목표

- GitHub에서 원격 저장소를 만들 수 있다.
- 지역(로컬) 저장소를 원격 저장소와 연동할 수 있다.
- GitHub의 주요 기능(Code, Issues, Milestones, Projects, Actions)을 이해하고 사용할 수 있다.

---

## 1. GitHub이란?

- **Git**: 소스코드 버전을 기록·관리하는 도구
- **GitHub**: Git 저장소를 클라우드에 호스팅하고 협업할 수 있는 플랫폼

### 용어 정리

| 용어 | 설명 |
|------|------|
| 지역(로컬) 저장소 | 내 컴퓨터에 있는 Git 저장소 |
| 원격(리모트) 저장소 | GitHub 같은 서버에 있는 저장소 |
| 커밋(commit) | 변경 사항을 기록하는 단위 |
| 푸시(push) | 지역 → 원격으로 변경 사항 올리기 |
| 풀(pull) | 원격 → 지역으로 변경 사항 가져오기 |
| 클론(clone) | 원격 저장소를 처음으로 통째로 받아오기 |

---

## 2. 원격 저장소 만들기

### 만드는 절차

1. GitHub 로그인 → 우측 상단 `+` → **New repository**
2. **Repository name** 입력 (영문, 하이픈 권장: `my-first-repo`)
3. **Description** 입력 (선택)
4. **Public / Private** 선택
   - Public: 누구나 볼 수 있음 (오픈소스)
   - Private: 초대한 사람만 볼 수 있음
5. 초기화 옵션 (선택)
   - `Add a README file`
   - `.gitignore` (언어별 템플릿 선택)
   - `License` (오픈소스 라이선스 선택)
6. **Create repository** 클릭

> ⚠️ 초기화 옵션을 모두 켜면 첫 커밋이 자동 생성된다. 이미 작업 중인 지역 저장소를 연결할 때는 충돌이 날 수 있으니 **빈 저장소**로 만드는 편이 안전하다.

---

## 3. 지역 저장소와 원격 저장소 연동

상황에 따라 두 가지 방법이 있다.

### 시나리오 A. 원격 저장소를 먼저 만든 경우

```bash
# 1. 원격 저장소를 그대로 받아오기
git clone https://github.com/사용자명/저장소명.git

# 2. 폴더로 이동
cd 저장소명

# 3. 파일을 수정하고 커밋·푸시
git add .
git commit -m "first commit"
git push origin main
```

---

### 시나리오 B. 지역 저장소가 먼저 있는 경우

```bash
# 1. 지역 저장소 초기화 (이미 했다면 생략)
git init

# 2. 기본 브랜치 이름을 main으로 설정
git branch -M main

# 3. 파일 추가 및 첫 커밋
git add .
git commit -m "first commit"

# 4. 원격 저장소 연결
git remote add origin https://github.com/사용자명/저장소명.git

# 5. 원격으로 푸시 ( -u : 이후 git push만으로 동작하도록 추적 설정 )
git push -u origin main
```

---

### 원격 저장소 확인·수정 명령

```bash
# 연결된 원격 저장소 확인
git remote -v

# 원격 저장소 주소 변경
git remote set-url origin <새-주소>

# 원격 저장소 제거
git remote remove origin
```

---

## 4. 기본 협업 워크플로우

```
[작업]
   │
   ▼
git add  ──►  git commit  ──►  git push
                                    │
                                    ▼
                              원격 저장소
                                    │
            ◄────────── git pull ──┘
```

```bash
# 변경 사항 확인
git status

# 스테이징
git add <파일>     # 특정 파일
git add .          # 전체

# 커밋
git commit -m "변경 내용 요약"

# 동기화
git push   # 올리기
git pull   # 받아오기
```

---

## 5. GitHub 저장소의 주요 기능

저장소 상단 메뉴에 핵심 기능이 모두 모여 있다.

```
<> Code  |  Issues  |  Pull requests  |  Actions  |  Projects  |  Wiki  |  Security  |  Insights  |  Settings
```

---

### 5-1. Code

> 소스코드를 저장하고 열람하는 **저장소의 메인 화면**

- 파일/폴더 트리 보기, 코드 검색
- **브랜치(branch)** 전환·생성으로 작업 흐름 분리
- **릴리즈(Release)·태그(tag)**: 특정 버전을 배포 단위로 관리
- **README.md**: 첫 화면에 자동으로 표시되는 프로젝트 안내문

---

### 5-2. Issues

> "할 일", "버그", "질문"을 기록·관리하는 **프로젝트 게시판**

- **라벨(Label)**: `bug`, `enhancement`, `question` 등으로 분류
- **담당자(Assignee)**: 작업 책임자 지정
- **마일스톤(Milestone)**: 목표 기간 그룹에 묶기
- **댓글·@멘션**: 팀원과 토론, 알림

활용 예
- 버그 보고
- 기능 제안
- 팀 프로젝트의 작업 분배·진행 관리

---

### 5-3. Milestones

> 여러 이슈를 **하나의 목표·기한**으로 묶어 관리하는 기능

- 마감일(Due date) 설정
- 묶인 이슈가 닫히면 **진행률(%)이 자동 표시**
- 스프린트·프로젝트 단계 관리에 유용

활용 예
- `v1.0 시연` — 마감 10/15
- `최종 발표` — 마감 11/30

---

### 5-4. Projects

> GitHub의 **칸반 보드** (Trello·Notion 보드 같은 협업 도구)

- **Table / Board / Roadmap** 세 가지 뷰 지원
- Issues·Pull requests를 카드로 자동 연결
- 상태 컬럼(`Todo` · `In Progress` · `Done`)으로 진행 시각화
- 우선순위·담당자·일정 등 커스텀 필드 추가 가능

활용 예
- 팀 프로젝트의 작업 흐름 시각화
- 학기 단위 작업 로드맵 관리

---

### 5-5. Actions

> 코드가 푸시되거나 PR이 열릴 때 **자동으로 실행되는 워크플로우** (CI/CD)

- 작업 내용을 YAML 파일로 정의 → `.github/workflows/이름.yml`
- 자동 빌드 / 테스트 / 배포
- GitHub Pages, Vercel, AWS 등으로 자동 배포 가능

기본 구조

```yaml
name: CI
on: [push]
jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run a script
        run: echo "Hello, GitHub Actions!"
```

활용 예
- 푸시할 때마다 자동 테스트
- `main` 브랜치 푸시 시 GitHub Pages로 자동 배포

---

## 6. 실습 미션

1. GitHub에 `git-practice` 저장소를 새로 만든다.
2. 지역에 폴더를 만들고 `README.md` 작성 → 첫 커밋.
3. 원격 저장소에 연결하고 `push` 한다.
4. Issue 1개를 만들고 **라벨·담당자**를 지정한다.
5. Milestone을 만들고 위 Issue를 연결한다.
6. Projects 보드를 만들고 Issue를 카드로 추가한다.
7. 간단한 Actions 워크플로우를 추가해 푸시 시 메시지를 출력시킨다.

---

## 7. 정리

| 기능 | 한 줄 요약 |
|------|-----------|
| Code | 코드 호스팅·브랜치·릴리즈 관리 |
| Issues | 할 일·버그·질문 기록 |
| Milestones | 이슈를 목표·기한으로 묶기 |
| Projects | 칸반 보드로 작업 흐름 시각화 |
| Actions | 푸시 시 자동 실행되는 워크플로우 |

> **핵심**: GitHub은 단순한 코드 저장소가 아니라,  
> **이슈 → 마일스톤 → 프로젝트 → 자동화**로 이어지는 **협업 플랫폼**이다.
