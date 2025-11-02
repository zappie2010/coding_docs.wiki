# 📘 2부 — Git Worktree 실습과 실제 시나리오

> **“이제 직접 만들어보자.”**
> Worktree는 이해보다 ‘직접 써보면’ 확실히 감이 오는 Git의 실무 기능입니다.
> 이 문서는 `git worktree`를 실제 환경에서 생성, 관리, 활용하는 모든 과정을 단계별로 안내합니다.

---

## 📚 목차

1️⃣ [Worktree 환경 준비](#1️⃣-worktree-환경-준비)
2️⃣ [Worktree 생성 및 브랜치 연결](#2️⃣-worktree-생성-및-브랜치-연결)
3️⃣ [Worktree 관리 및 삭제](#3️⃣-worktree-관리-및-삭제)
4️⃣ [실습 시나리오① 기능 개발 + 긴급 수정 병행](#4️⃣-실습-시나리오①--기능-개발--긴급-수정-병행)
5️⃣ [실습 시나리오② QA / 개발 환경 병행](#5️⃣-실습-시나리오②--qa--개발-환경-병행)
6️⃣ [실습 시나리오③ PR 검증 및 리뷰 자동화](#6️⃣-실습-시나리오③--pr-검증-및-리뷰-자동화)
7️⃣ [실습 시나리오④ 버전 병행 유지보수](#7️⃣-실습-시나리오④--버전-병행-유지보수)
8️⃣ [Worktree + 자동화 도구 연동](#8️⃣-worktree--자동화-도구-연동)
9️⃣ [Worktree 실습 문제집 (Workshop)](#9️⃣-worktree-실습-문제집-workshop)
🔟 [정리 및 확장](#🔟-정리-및-확장)

---

## 1️⃣ Worktree 환경 준비

### 1.1. Git 버전 확인

`git worktree`는 **Git 2.5 이상**에서 지원됩니다.

```bash
git --version
# git version 2.43.0
```

---

### 1.2. 샘플 저장소 생성

```bash
mkdir git-worktree-lab
cd git-worktree-lab
git init
```

```bash
echo "print('Hello Worktree')" > main.py
git add .
git commit -m "init: base project"
```

---

### 1.3. 브랜치 준비

```bash
git branch feature/login
git branch release/1.0
```

결과 확인:

```bash
git branch
# * main
#   feature/login
#   release/1.0
```

---

### 1.4. 기본 구조

```
git-worktree-lab/
 ├── .git/
 ├── main.py
 └── README.md
```

---

## 2️⃣ Worktree 생성 및 브랜치 연결

### 2.1. 기본 생성

```bash
git worktree add ../login-test feature/login
```

로그:

```
Preparing worktree (checking out 'feature/login')
HEAD is now at 8c4f22e add login form
```

---

### 2.2. 새 브랜치 생성과 동시에 worktree 추가

```bash
git worktree add ../feature-payment -b feature/payment
```

출력:

```
Preparing worktree (new branch 'feature/payment')
HEAD is now at a12b345 setup payment base
```

---

### 2.3. 현재 Worktree 목록 확인

```bash
git worktree list
```

예시 출력:

```
/home/user/git-worktree-lab             a12b345 [main]
/home/user/feature-login                8c4f22e [feature/login]
/home/user/feature-payment              b22c4d1 [feature/payment]
```

---

### 2.4. 폴더 구조 확인

```
~/projects/
 ├── git-worktree-lab/      ← main 브랜치
 ├── feature-login/         ← feature/login
 └── feature-payment/       ← feature/payment
```

> 모든 디렉터리는 `.git` 데이터를 공유하므로 **하나의 저장소처럼 동기화**됩니다.

---

## 3️⃣ Worktree 관리 및 삭제

### 3.1. Worktree 제거

```bash
git worktree remove ../feature-login
```

출력:

```
Preparing to remove worktree at ../feature-login
Worktree removed successfully
```

---

### 3.2. 수동 삭제 후 정리

만약 폴더를 직접 지웠다면 다음 명령으로 정리합니다.

```bash
git worktree prune
```

---

### 3.3. 삭제 방지

```bash
git worktree lock ../feature-payment
# 특정 디렉터리 잠금 설정

git worktree unlock ../feature-payment
# 다시 잠금 해제
```

---

### 3.4. 내부 구조 확인

`.git/worktrees/` 경로를 살펴보면 각 작업공간의 메타데이터가 저장되어 있습니다.

```
.git/worktrees/
 ├── feature-payment/
 │    ├── HEAD
 │    └── gitdir
 └── feature-login/
      ├── HEAD
      └── gitdir
```

---

## 4️⃣ 실습 시나리오① — 기능 개발 + 긴급 수정 병행

### 📍 상황

`feature/payment`를 개발 중인데, `main` 브랜치에서 **버그 수정**이 필요합니다.

---

### 🧩 명령 실행

```bash
cd git-worktree-lab
git worktree add ../hotfix main
```

```
Preparing worktree (checking out 'main')
HEAD is now at f0a1b2c fix typo in payment
```

---

### 📁 구조

```
git-worktree-lab/     ← feature/payment
hotfix/               ← main (hotfix 작업용)
```

---

### ✅ 테스트 후 커밋

```bash
cd ../hotfix
vim src/payment.py
git commit -am "fix: urgent payment issue"
git push origin main
```

이제 다시 `feature/payment` 브랜치로 복귀:

```bash
cd ../git-worktree-lab
```

> 💡 **장점:**
> stash나 임시 커밋 불필요, 전환 속도 0초, 충돌 없음.

---

## 5️⃣ 실습 시나리오② — QA / 개발 환경 병행

### 📍 상황

`develop` 브랜치에서 개발 중이고, QA 팀이 `release` 버전 테스트 중.

---

### 🧩 명령 실행

```bash
git worktree add ../build-dev develop
git worktree add ../build-qa release/1.0
```

---

### 📁 구조

```
project/
 ├── build-dev/   (develop)
 ├── build-qa/    (release/1.0)
```

> QA가 테스트 중에도 개발자는 자유롭게 기능을 추가할 수 있습니다.

---

## 6️⃣ 실습 시나리오③ — PR 검증 및 리뷰 자동화

### 📍 상황

GitHub PR을 받아서 로컬에서 바로 테스트하고 싶습니다.

---

### 🧩 명령 실행

```bash
git fetch origin feature/new-ui
git worktree add ../review-ui feature/new-ui
cd ../review-ui
npm install && npm run build
```

---

### 📁 구조

```
repo/
 ├── .git/
 ├── main/
 └── review-ui/   ← PR 브랜치
```

---

### ✅ 테스트 후 정리

```bash
git worktree remove ../review-ui
```

> 리뷰를 위해 브랜치를 전환하거나 stash 할 필요 없이,
> 독립된 폴더에서 안전하게 테스트 가능.

---

## 7️⃣ 실습 시나리오④ — 버전 병행 유지보수

### 📍 상황

`release/1.0`은 유지보수, `release/2.0`은 신규 기능 개발.

---

### 🧩 명령 실행

```bash
git worktree add ../release-1.0 release/1.0
git worktree add ../release-2.0 release/2.0
```

---

### 📁 구조

```
project/
 ├── release-1.0/
 └── release-2.0/
```

---

### ✅ 빌드 스크립트 예시

```bash
# build-1.0.sh
cd ../release-1.0
npm run build:stable

# build-2.0.sh
cd ../release-2.0
npm run build:next
```

---

## 8️⃣ Worktree + 자동화 도구 연동

### 8.1. Cursor / Cline과의 연동

* **Cursor 2.0**은 여러 AI Agent가 병렬로 코드를 다루기 위해
  내부적으로 `git worktree`를 활용합니다.
  예:

  ```
  C:\Users\<User>\.cursor\worktrees\<agent-id>\
  ```

* 각 에이전트는 독립된 worktree에서 수정 후 diff를 비교/병합.

---

### 8.2. CI/CD 파이프라인에서 병렬 작업 예시

GitHub Actions 예제:

```yaml
jobs:
  parallel-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Prepare worktrees
        run: |
          git worktree add ../release-1.0 release/1.0
          git worktree add ../release-2.0 release/2.0
      - name: Build all versions
        run: |
          cd ../release-1.0 && npm run build &
          cd ../release-2.0 && npm run build &
          wait
```

> Worktree를 활용하면 하나의 워크플로에서 다중 브랜치를 병렬로 빌드할 수 있습니다.

---

### 8.3. Python으로 Worktree 자동 생성

```python
import subprocess

branches = ["feature/ui", "feature/api"]
for b in branches:
    path = f"../{b.replace('/', '-')}"
    subprocess.run(["git", "worktree", "add", path, b])
```

---

## 9️⃣ Worktree 실습 문제집 (Workshop)

| 과제  | 목표                         | 힌트                                          |
| --- | -------------------------- | ------------------------------------------- |
| 1️⃣ | `main`에서 hotfix 작업을 병렬로 수행 | `git worktree add ../hotfix main`           |
| 2️⃣ | `release` 브랜치에서 QA용 빌드 생성  | `git worktree add ../qa release`            |
| 3️⃣ | PR 브랜치 `feature/new-ui` 검증 | `git worktree add ../review feature/new-ui` |
| 4️⃣ | worktree 목록 확인 및 제거        | `git worktree list` / `git worktree remove` |

---

## 🔟 정리 및 확장

| 주제     | 요약                                           |
| ------ | -------------------------------------------- |
| 핵심 개념  | Worktree는 하나의 `.git`으로 여러 브랜치를 병렬 운영         |
| 주요 장점  | 빠름, 충돌 없음, 중복 최소화                            |
| 실무 활용  | 핫픽스, QA, PR 검증, 다중 버전 병행, 자동화 환경             |
| 자동화 연동 | Cursor, Cline, GitHub Actions, Python Script |
| 관리 주의점 | `.git` 삭제 금지, prune 주기적 실행 필요                |

---

> 🧭 **한 줄 요약**
> `git worktree`는 실무에서 “브랜치 전환 없는 병렬 개발”을 가능하게 하는
> 가장 강력한 Git 기능입니다.
> 개발, QA, 자동화, AI 환경까지 — Worktree는 이제 선택이 아닌 **기본 전략**입니다.

