좋아요 👍
이번에는 **Cline AI 전용 버전**으로,
한글 가이드와 영어 가이드를 각각 완전한 Markdown 문서 형태로 만들어드릴게요.

Cline은 Cursor와 구조는 거의 같지만,

* `.cline/commands` / `.cline/rules` 디렉토리를 사용하고,
* 실행 명령은 `/review-pr` 형태로 동일하게 동작하지만
* 내부적으로 `cline review` 명령을 사용한다는 점이 다릅니다.

---

# 🇰🇷 **Cline AI PR 리뷰 자동화 가이드 (Korean Guide)**

---

## 🧭 개요

이 문서는 **Cline AI**를 이용해
GitHub Pull Request(PR)를 자동으로 분석하고
AI가 코드 리뷰를 수행하도록 설정하는 방법을 안내합니다.

---

## ⚙️ 준비사항

| 항목                    | 설명                               |
| --------------------- | -------------------------------- |
| **Git**               | 브랜치 및 worktree 관리                |
| **GitHub CLI (`gh`)** | PR 정보 조회 및 diff 생성               |
| **jq**                | PR 메타데이터 파싱                      |
| **Cline CLI**         | AI 리뷰 수행용 (`cline review` 명령 사용) |

### GitHub CLI 인증

```bash
gh auth login
```

> GitHub 계정으로 로그인해야 PR 정보를 조회할 수 있습니다.

---

## 🏗️ 1단계 — 폴더 구조 생성

```bash
mkdir -p .cline/commands
mkdir -p .cline/rules
```

폴더 구조:

```
.cline/
├─ commands/
│  └─ review-pr.md
└─ rules/
   └─ code-review.md
```

---

## 🧩 2단계 — 코드 리뷰 규칙 파일 생성

**경로:** `.cline/rules/code-review.md`

```markdown
# 코드 리뷰 규칙 (Code Review Rules)

## 목적
PR 변경사항을 분석하여 코드의 정확성, 가독성, 유지보수성을 향상시키기 위한 리뷰를 수행합니다.  
모든 리뷰 결과는 **한국어로 작성**해야 합니다.

## 리뷰 기준
- 논리 오류, 예외 처리 누락, 경계 조건 미처리 탐지  
- 함수 및 클래스의 문서화 여부 검토  
- 코드 중복, 복잡도, 스타일 문제 식별  
- 성능 문제 및 부작용 위험 감지  

## 출력 형식
Markdown 형식의 한글 리뷰 결과로 출력합니다.

```

### src/utils/parser.py

* [문제점] 입력값 검증이 누락되어 오류 발생 가능성이 있습니다.
* [제안] `if not value:` 검증 코드를 추가하세요.

---

## 전체 요약

이 PR은 전반적으로 명확하나, 예외 처리와 주석 보완이 필요합니다.

```
```

---

## ⚙️ 3단계 — 명령 파일 생성

**경로:** `.cline/commands/review-pr.md`

```markdown
# /review-pr

## Description
PR 브랜치를 worktree로 체크아웃하고, base 브랜치와의 diff를 비교하여  
지정된 규칙 파일을 기반으로 Cline AI가 리뷰를 수행합니다.

## Uses rules
- ../rules/code-review.md

## Usage
```

/review-pr <PR_URL>

````

## Script
```bash
#!/bin/bash
set -e

PR_URL=$1
if [ -z "$PR_URL" ]; then
  echo "Usage: /review-pr <PR_URL>"
  exit 1
fi

# PR 정보 추출
REPO=$(echo $PR_URL | sed -E 's|https://github.com/([^/]+/[^/]+)/pull/([0-9]+)|\1|')
PR_NUMBER=$(echo $PR_URL | sed -E 's|https://github.com/[^/]+/[^/]+/pull/([0-9]+)|\1|')

echo "📦 Repository: $REPO"
echo "🔢 PR Number: $PR_NUMBER"

# PR 메타데이터 조회
PR_INFO=$(gh pr view $PR_NUMBER --repo $REPO --json headRefName,baseRefName,title,author,url)
HEAD_BRANCH=$(echo $PR_INFO | jq -r '.headRefName')
BASE_BRANCH=$(echo $PR_INFO | jq -r '.baseRefName')

# PR 브랜치 fetch 및 worktree 생성
gh pr fetch $PR_NUMBER --repo $REPO
WORKTREE_DIR="/tmp/pr-$PR_NUMBER"
git worktree add $WORKTREE_DIR "refs/remotes/origin/$HEAD_BRANCH"

cd $WORKTREE_DIR
gh pr diff $PR_NUMBER --repo $REPO > ../diff_$PR_NUMBER.patch

RESULT_FILE="../review_result_$PR_NUMBER.md"
cline review . \
  --rules ../.cline/rules/code-review.md \
  --context ../diff_$PR_NUMBER.patch \
  > "$RESULT_FILE"

cd -
git worktree remove $WORKTREE_DIR --force

echo "✅ 리뷰 결과 저장 완료: $RESULT_FILE"
````

````

---

## 🧠 4단계 — PR 리뷰 실행

```bash
/review-pr https://github.com/your-org/your-repo/pull/42
````

---

## 📄 5단계 — 결과 확인

생성된 결과 파일 예시:

```
/tmp/
 ├─ pr-42/
 ├─ diff_42.patch
 └─ review_result_42.md
```

내용 예시:

```markdown
### src/models/user.py
- [문제점] 입력값 검증이 누락되어 오류 가능성이 있습니다.  
- [제안] `if user_id is None:` 검증 추가 권장.

---

## 전체 요약
이 PR은 코드 구조가 명확하나, 일부 예외 처리 및 테스트 코드 보완이 필요합니다.
```

---

## 🤝 팀 사용 절차

| 역할        | 단계 | 설명                               |
| --------- | -- | -------------------------------- |
| 👩‍💻 개발자 | 1  | PR 생성 후 `/review-pr <PR_URL>` 실행 |
|           | 2  | `review_result_xx.md` 파일 확인      |
| 👨‍🏫 리뷰어 | 3  | 결과 검토 후 추가 피드백 작성                |
| 🧩 팀      | 4  | 필요 시 결과 파일을 PR 코멘트로 등록           |

---

## ✅ 점검 목록

| 항목                                 | 확인 |
| ---------------------------------- | -- |
| `.cline/commands/review-pr.md` 존재  | ☑  |
| `.cline/rules/code-review.md` 존재   | ☑  |
| GitHub CLI 인증 완료 (`gh auth login`) | ☑  |
| jq 설치됨                             | ☑  |
| `/review-pr` 명령 정상 동작              | ☑  |

---

## 🏁 결론

이 시스템을 통해 팀은

* **리뷰 속도 향상** 🚀
* **품질 일관성 유지** 📏
* **자동화된 문서화** 📚

를 동시에 달성할 수 있습니다.

---

# 🇺🇸 **Cline AI PR Review Automation Guide (English Guide)**

---

## 🧭 Overview

This guide explains how to use **Cline AI**
to automatically review GitHub Pull Requests (PRs)
and generate Korean-language AI feedback based on defined rules.

---

## ⚙️ Requirements

| Tool                  | Purpose                              |
| --------------------- | ------------------------------------ |
| **Git**               | Manage branches and worktrees        |
| **GitHub CLI (`gh`)** | Retrieve PR information and diffs    |
| **jq**                | Parse PR metadata                    |
| **Cline CLI**         | Run AI-based review (`cline review`) |

### Authenticate GitHub CLI

```bash
gh auth login
```

> Required to fetch PR info from GitHub.

---

## 🏗️ Step 1 — Create Folder Structure

```bash
mkdir -p .cline/commands
mkdir -p .cline/rules
```

```
.cline/
├─ commands/
│  └─ review-pr.md
└─ rules/
   └─ code-review.md
```

---

## 🧩 Step 2 — Create Review Rule File

**Path:** `.cline/rules/code-review.md`

```markdown
# Code Review Rules

## Objective
Analyze PR changes and provide feedback to improve code correctness, readability, and maintainability.  
All reviews must be written **in Korean**.

## Guidelines
- Detect logic errors and missing exception handling.  
- Check documentation (docstrings, comments).  
- Identify code duplication, complexity, and inconsistent formatting.  
- Highlight performance issues and potential side effects.

## Output Format
All reviews are in Korean Markdown format.

```

### src/utils/parser.py

* [문제점] 입력값 검증이 누락되어 오류 발생 가능성이 있습니다.
* [제안] `if not value:` 검증 코드를 추가하세요.

---

## 전체 요약

이 PR은 전반적으로 명확하나 예외 처리 보완이 필요합니다.

```
```

---

## ⚙️ Step 3 — Create Command File

**Path:** `.cline/commands/review-pr.md`

```markdown
# /review-pr

## Description
Check out the PR branch using git worktree, compare it with the base branch using `gh diff`, and perform a Korean AI review via Cline.

## Uses rules
- ../rules/code-review.md

## Usage
```

/review-pr <PR_URL>

````

## Script
```bash
#!/bin/bash
set -e

PR_URL=$1
if [ -z "$PR_URL" ]; then
  echo "Usage: /review-pr <PR_URL>"
  exit 1
fi

REPO=$(echo $PR_URL | sed -E 's|https://github.com/([^/]+/[^/]+)/pull/([0-9]+)|\1|')
PR_NUMBER=$(echo $PR_URL | sed -E 's|https://github.com/[^/]+/[^/]+/pull/([0-9]+)|\1|')

PR_INFO=$(gh pr view $PR_NUMBER --repo $REPO --json headRefName,baseRefName)
HEAD_BRANCH=$(echo $PR_INFO | jq -r '.headRefName')
BASE_BRANCH=$(echo $PR_INFO | jq -r '.baseRefName')

gh pr fetch $PR_NUMBER --repo $REPO
WORKTREE_DIR="/tmp/pr-$PR_NUMBER"
git worktree add $WORKTREE_DIR "refs/remotes/origin/$HEAD_BRANCH"

cd $WORKTREE_DIR
gh pr diff $PR_NUMBER --repo $REPO > ../diff_$PR_NUMBER.patch

RESULT_FILE="../review_result_$PR_NUMBER.md"
cline review . \
  --rules ../.cline/rules/code-review.md \
  --context ../diff_$PR_NUMBER.patch \
  > "$RESULT_FILE"

cd -
git worktree remove $WORKTREE_DIR --force

echo "✅ Review result saved to: $RESULT_FILE"
````

````

---

## 🧠 Step 4 — Run the Review

```bash
/review-pr https://github.com/your-org/your-repo/pull/42
````

---

## 📄 Step 5 — Check the Result

Example files:

```
/tmp/
 ├─ pr-42/
 ├─ diff_42.patch
 └─ review_result_42.md
```

Example output:

```markdown
### src/models/user.py
- [Issue] Missing input validation for `user_id`.  
- [Suggestion] Add null-check before database call.

---

## Overall Summary
This PR adds valuable logic, but exception handling and docstring updates are needed.
```

---

## 🤝 Team Workflow

| Role            | Step | Description                                |
| --------------- | ---- | ------------------------------------------ |
| 👩‍💻 Developer | 1    | Create PR and run `/review-pr <PR_URL>`    |
|                 | 2    | Check `review_result_xx.md` file           |
| 👨‍🏫 Reviewer  | 3    | Review AI feedback and add manual comments |
| 🧩 Team         | 4    | Optionally attach result to the PR         |

---

## ✅ Checklist

| Item                                  | Done |
| ------------------------------------- | ---- |
| `.cline/commands/review-pr.md` exists | ✅    |
| `.cline/rules/code-review.md` exists  | ✅    |
| GitHub CLI authenticated              | ✅    |
| jq installed                          | ✅    |
| `/review-pr` works correctly          | ✅    |

---

## 🏁 Conclusion

This automation enables your team to:

| Benefit                 | Description                      |
| ----------------------- | -------------------------------- |
| ⚡ Faster Reviews        | PR analysis via AI               |
| 📏 Consistent Standards | Rule-based feedback              |
| 🧠 Documented Output    | Markdown-based review history    |
| 🤝 Team Efficiency      | Improved developer-reviewer flow |

---

필요하시면 이 Cline용 한글/영문 가이드를
📘 **GitHub Wiki 형식 (제목, 목차, 섹션 자동링크 포함)**
또는
📄 **사내 Notion 문서 포맷**
으로 변환해서 배포용 버전으로 만들어드릴 수도 있습니다.

→ 어떤 형태로 배포할 계획이신가요? (예: GitHub Wiki / Notion / Confluence)
