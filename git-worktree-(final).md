# 🧩 Git Worktree

> **하나의 저장소에서 여러 브랜치를 동시에 작업**할 수 있게 해주는 Git의 고급 기능
> — 빠르고, 공간 절약적이며, 안전한 병렬 개발을 가능하게 합니다.

---

## 🧠 개념

`git worktree`는 **하나의 Git 저장소(`.git` 데이터)**를 여러 작업 디렉터리(working tree)에서 **공유**하는 기능입니다.

보통 Git은 한 저장소당 한 작업 디렉터리를 갖지만,
`git worktree`를 사용하면 **서로 다른 브랜치를 여러 폴더에 동시에 체크아웃**할 수 있습니다.

```bash
git worktree add ../feature-branch feature/login
```

이렇게 하면:

```
my-repo/           ← main 브랜치
my-repo-feature/   ← feature/login 브랜치
```

두 폴더는 같은 Git 히스토리를 공유하지만,
서로 다른 브랜치로 완전히 분리된 워킹 디렉터리입니다.

---

## ⚖️ `git clone` vs `git worktree` 비교

| 항목             | `git clone`          | `git worktree`                  |
| -------------- | -------------------- | ------------------------------- |
| **Git 데이터 저장** | 각 복제본마다 `.git` 폴더 존재 | 하나의 `.git` 공유                   |
| **디스크 용량**     | 중복 (전체 히스토리 포함)      | 가벼움 (히스토리 공유)                   |
| **생성 속도**      | 느림 (fetch 필요)        | 빠름 (로컬에서 즉시 생성)                 |
| **설정 일관성**     | 각각 독립된 설정            | 동일 `.git/config` 공유             |
| **브랜치 전환**     | 불편, stash 필요         | 각 브랜치 별도로 열 수 있음                |
| **관리 명령**      | 없음                   | `git worktree list / remove` 제공 |

---

## 💡 왜 사용하는가?

`git worktree`를 사용하면 다음과 같은 이점이 있습니다:

1. **여러 브랜치를 동시에 유지 가능**
   → 브랜치 전환 없이 두 가지 작업(예: 개발 + 핫픽스)을 병행할 수 있습니다.

2. **속도 및 공간 효율성**
   → 히스토리를 공유하므로, 대형 레포에서도 빠르고 가볍게 새 작업 디렉터리 생성.

3. **일관된 Git 설정**
   → 원격(remote), hook, ignore 규칙을 모든 작업 디렉터리가 공유.

4. **관리 용이성**
   → `git worktree list`, `git worktree remove` 명령으로 쉽게 관리 가능.

5. **CI / 자동화 / AI 에이전트에 적합**
   → 여러 브랜치를 병렬로 테스트하거나, AI 에이전트가 충돌 없이 병렬로 코드 수정 가능.

---

## 🧩 실제 사용 시나리오

### 🧱 시나리오 1 — 코드 리뷰용 브랜치 열기

#### 상황

* `main` 브랜치를 유지하면서
* 다른 사람이 만든 `feature/login` 브랜치를 동시에 테스트하고 싶을 때

#### 명령어

```bash
cd app-main
git fetch origin feature/login
git worktree add ../app-review feature/login
```

#### 폴더 구조

```
app-main/    ← main 브랜치
app-review/  ← feature/login 브랜치
```

#### 장점

* 두 브랜치를 나란히 비교/테스트 가능
* IDE에서 두 버전을 동시에 열 수 있음
* 중복 데이터 최소

---

### 🧠 시나리오 2 — 긴급 버그 수정 중, 기존 작업 유지

#### 상황

* `feature/payment` 브랜치에서 기능 개발 중
* `main`에서 긴급 버그 수정 요청 발생
* 브랜치를 바꾸면 작업이 덮어써질 위험이 있음

#### 명령어

```bash
# 현재 feature/payment 브랜치 작업 중
git worktree add ../app-hotfix main

cd ../app-hotfix
# 버그 수정 후 커밋 및 푸시
git commit -am "fix: urgent payment issue"
git push origin main
```

#### 폴더 구조

```
app-feature/  ← feature/payment 브랜치
app-hotfix/   ← main 브랜치 (핫픽스용)
```

#### 장점

* stash 없이 안전하게 병행 작업 가능
* 빠르게 긴급 수정 후 기존 개발로 복귀 가능

---

### 🧪 시나리오 3 — 여러 버전을 동시에 빌드/테스트

#### 상황

* `release/1.2`와 `release/2.0` 버전을 동시에 테스트/빌드해야 함

#### 명령어

```bash
git worktree add ../v1.2 release/1.2
git worktree add ../v2.0 release/2.0
```

#### 폴더 구조

```
project/     ← main 저장소
v1.2/        ← release/1.2 브랜치
v2.0/        ← release/2.0 브랜치
```

#### 장점

* 중복 없는 병렬 빌드 가능
* CI/CD 파이프라인 효율 극대화
* 빠른 전환과 테스트

---

## 🤖 Cursor AI 2.0 과의 연관성

`Cursor 2.0`은 **여러 AI 에이전트가 병렬로 코드 생성/수정**을 수행합니다.
이때 각 에이전트는 같은 저장소를 직접 수정하면 충돌이 발생하므로,
**`git worktree`를 사용해 각 에이전트별로 독립된 코드 복제본**을 만듭니다.

> 각 에이전트 = 하나의 worktree
> → 동일한 `.git` 히스토리를 공유
> → 각자 다른 폴더에서 독립적으로 코드 수정
> → 결과를 diff 비교 후 최적안 병합

이 구조 덕분에 Cursor 2.0은
“여러 AI가 동시에 하나의 레포를 작업하면서도 충돌하지 않는 병렬 코딩”을 구현할 수 있습니다.

---

## 🧰 주요 명령어 요약

| 명령어                                | 설명                                |
| ---------------------------------- | --------------------------------- |
| `git worktree add <path> <branch>` | 새 작업 디렉터리 생성                      |
| `git worktree list`                | 현재 연결된 worktree 목록 보기             |
| `git worktree remove <path>`       | 특정 worktree 제거                    |
| `git worktree prune`               | 존재하지 않는 worktree 정리               |
| `git fetch --all`                  | 원격 브랜치를 로컬로 가져오기 (worktree 전용 아님) |

---

## ⚠️ 주의 사항

| 항목                  | 설명                                     |
| ------------------- | -------------------------------------- |
| `.git` 디렉터리 삭제 금지   | 원본 저장소의 `.git`이 사라지면 모든 worktree가 무효화됨 |
| 독립성이 필요할 땐 clone 사용 | 완전히 분리된 저장소로 실험해야 한다면 `clone`이 더 적합    |
| 동일 원격 공유            | 모든 worktree는 동일한 원격(remote)과 설정을 공유함   |

---

## ✅ 정리

| 상황                  | 권장 방식          | 이유           |
| ------------------- | -------------- | ------------ |
| 완전히 독립된 실험용 저장소가 필요 | `git clone`    | 완전한 분리       |
| 여러 브랜치를 동시에 작업      | `git worktree` | 빠르고 가벼움      |
| 핫픽스와 기능 개발을 병행      | `git worktree` | 브랜치 전환 불필요   |
| 병렬 빌드/테스트           | `git worktree` | 대형 레포에서도 효율적 |
| AI/CI 자동화 환경        | `git worktree` | 충돌 없는 병렬 실행  |

---

## 📎 참고 자료

* [Git 공식 문서 – git-worktree](https://git-scm.com/docs/git-worktree)
* [Cursor 2.0: Multi-Agent Architecture (공식 블로그)](https://cursor.com/blog/2-0)
* [Cursor 2.0 Changelog](https://cursor.com/changelog/2-0)

---

> 📝 **요약 한 줄**
> `git worktree`는 여러 브랜치를 동시에 다루며, 충돌 없이 빠른 병렬 개발을 가능하게 하는 **가볍고 강력한 도구**입니다.

---

원하신다면 이 문서에 **“명령어 실행 로그 예시”**(예: `git worktree list` 출력 결과 등)를 포함한
실행형 튜토리얼 버전으로 확장해드릴 수도 있습니다.
그 버전도 만들어드릴까요?
