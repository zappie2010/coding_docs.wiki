# 🧩 Git Worktree

> **여러 브랜치를 동시에 안전하게 다루는 Git의 고급 기능**
> — 빠르고, 공간 효율적이며, 병렬 개발과 자동화에 강력합니다.

---

## 🧠 개념

`git worktree`는 **하나의 Git 저장소의 `.git` 데이터를 공유**하면서,
여러 개의 독립된 **작업 디렉터리(working tree)**를 동시에 운영할 수 있게 해줍니다.

보통은 한 저장소에 하나의 워킹 디렉터리만 존재하지만,
`git worktree`를 쓰면 브랜치마다 별도의 폴더를 만들어
**브랜치 전환 없이 병렬 작업**이 가능합니다.

---

## ⚖️ `git clone` vs `git worktree`

| 항목      | `git clone`       | `git worktree`             |
| ------- | ----------------- | -------------------------- |
| Git 데이터 | 각 복제본마다 `.git` 존재 | 하나의 `.git` 공유              |
| 디스크 용량  | 중복 발생             | 히스토리 공유로 가벼움               |
| 생성 속도   | 느림 (fetch 필요)     | 매우 빠름                      |
| 설정 일관성  | 각 clone 별도 설정     | `.git/config` 공유           |
| 브랜치 전환  | 필요                | 불필요                        |
| 병렬 브랜치  | 불편                | 매우 용이                      |
| 관리 명령   | 없음                | `git worktree list/remove` |

---

## 🚀 실습 예제 1 — 코드 리뷰용 브랜치 열기

### 📍 상황

* `main` 브랜치를 유지하면서
* 리뷰용 브랜치(`feature/login`)를 동시에 테스트하고 싶음.

### 📂 현재 구조

```
app-main/
├── .git/
├── src/
└── README.md
```

### 🧩 명령어 실행

```bash
cd app-main
git fetch origin feature/login
git worktree add ../app-review feature/login
```

### 🧾 실행 로그 예시

```
Preparing worktree (checking out 'feature/login')
HEAD is now at a12b345 add login form
```

### 📁 결과 구조

```
app-main/     ← main 브랜치
app-review/   ← feature/login 브랜치
```

### ✅ 확인

```bash
git worktree list
```

출력 예시:

```
/home/user/app-main     123abc [main]
/home/user/app-review   a12b345 [feature/login]
```

> **효과:**
>
> * 두 브랜치를 동시에 열고 테스트 가능
> * 브랜치 전환/충돌 걱정 없음
> * IDE에서 나란히 띄워 코드 비교 가능

---

## 🧠 실습 예제 2 — 긴급 버그 수정 중 기존 작업 유지

### 📍 상황

* `feature/payment` 개발 중
* `main`에서 긴급 핫픽스 요청 발생

### 📂 현재 구조

```
app-feature/  ← feature/payment 브랜치
```

### 🧩 명령어 실행

```bash
# feature/payment 작업 중
git worktree add ../app-hotfix main
cd ../app-hotfix

# 수정 및 커밋
vim src/payments/api.py
git commit -am "fix: urgent payment issue"
git push origin main
```

### 🧾 실행 로그 예시

```
Preparing worktree (checking out 'main')
HEAD is now at f0a1b2c fix typo in payments
[main abc1234] fix: urgent payment issue
 1 file changed, 2 insertions(+), 1 deletion(-)
```

### ✅ 확인

```bash
git worktree list
```

```
/home/user/app-feature   d1e2f3 [feature/payment]
/home/user/app-hotfix    abc1234 [main]
```

> **효과:**
>
> * 브랜치 전환 없이 병렬 수정
> * `stash` 불필요, 충돌 위험 없음
> * 핫픽스 완료 후 즉시 기존 브랜치로 복귀 가능

---

## 🧪 실습 예제 3 — 여러 버전을 동시에 빌드/테스트

### 📍 상황

* `release/1.2`와 `release/2.0` 버전을 병렬로 빌드해야 함.

### 🧩 명령어 실행

```bash
git worktree add ../build-1.2 release/1.2
git worktree add ../build-2.0 release/2.0
```

### 🧾 실행 로그 예시

```
Preparing worktree (checking out 'release/1.2')
HEAD is now at 1a2b3c4 stable build for v1.2
Preparing worktree (checking out 'release/2.0')
HEAD is now at 5d6e7f8 release candidate build for v2.0
```

### 📁 결과 구조

```
project/        ← main 저장소
build-1.2/      ← release/1.2 브랜치
build-2.0/      ← release/2.0 브랜치
```

> **효과:**
>
> * 대형 레포에서도 중복 없이 병렬 빌드 가능
> * CI/CD 파이프라인 효율 상승
> * 여러 버전을 동시에 테스트 가능

---

## 🤖 Cursor 2.0 과의 연관성

**Cursor 2.0**은 여러 AI 에이전트가 동시에 코드를 생성·수정할 수 있습니다.
이때 각 에이전트가 동일 저장소를 직접 건드리면 충돌이 발생하기 때문에
**`git worktree`를 사용해 독립된 코드 사본을 생성**합니다.

### 🔧 구조 예시

```
repo/                ← 원본 저장소 (.git)
repo/agents/agent-1  ← worktree #1
repo/agents/agent-2  ← worktree #2
repo/agents/agent-3  ← worktree #3
```

각 에이전트는 자신의 worktree에서 코드 변경을 수행하고,
Cursor는 최종적으로 diff를 비교하여 최적안을 병합합니다.

> 💡 **결과:**
> 충돌 없는 병렬 AI 코딩 구현
> (각 에이전트가 독립된 브랜치/폴더에서 작업)

---

## 🧰 주요 명령어 요약

| 명령어                                | 설명                  | 예시                                         |
| ---------------------------------- | ------------------- | ------------------------------------------ |
| `git worktree add <path> <branch>` | 새 작업 디렉터리 추가        | `git worktree add ../review feature/login` |
| `git worktree list`                | 연결된 worktree 목록 보기  | `git worktree list`                        |
| `git worktree remove <path>`       | worktree 제거         | `git worktree remove ../review`            |
| `git worktree prune`               | 유효하지 않은 worktree 정리 | `git worktree prune`                       |

---

## ⚠️ 주의 사항

| 항목           | 설명                                     |
| ------------ | -------------------------------------- |
| `.git` 삭제 금지 | 원본 저장소의 `.git`이 사라지면 모든 worktree가 무효화됨 |
| 완전 분리 필요 시   | 독립적인 저장소 실험엔 `git clone`이 더 적합         |
| 원격 공유        | 모든 worktree는 동일한 origin 및 remote 설정 사용 |

---

## ✅ 정리

| 상황                | 권장 방식          | 이유          |
| ----------------- | -------------- | ----------- |
| 완전 독립된 실험용 저장소    | `git clone`    | 완전한 분리      |
| 여러 브랜치를 동시에 작업    | `git worktree` | 빠르고 안전      |
| 긴급 핫픽스 + 기존 작업 병행 | `git worktree` | 브랜치 전환 불필요  |
| 여러 버전 빌드/테스트      | `git worktree` | 중복 최소화      |
| AI/CI 자동화 환경      | `git worktree` | 충돌 없는 병렬 실행 |

---

## 📎 참고 자료

* [Git 공식 문서 – git-worktree](https://git-scm.com/docs/git-worktree)
* [Cursor 2.0: Multi-Agent Architecture](https://cursor.com/blog/2-0)
* [Cursor 2.0 Changelog](https://cursor.com/changelog/2-0)

---

> 📝 **요약 한 줄**
> `git worktree`는 브랜치 전환 없이 동시에 여러 작업을 처리하고,
> 대규모 협업·자동화 환경에서 충돌 없이 효율적인 개발을 가능하게 하는 **필수 Git 기능**입니다.

