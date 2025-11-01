좋아요 👍
팀 배포용으로 깔끔하게 **한글 가이드**와 **영문 가이드**를 **별도 문서**로 정리해드릴게요.
두 파일은 그대로 GitHub Docs나 Wiki에 올려서 바로 사용할 수 있습니다.

---

# 🇰🇷 **Cursor AI PR 리뷰 자동화 가이드 (Korean Guide)**

---

## 🧭 개요

이 문서는 **Cursor AI**를 이용해
GitHub Pull Request(PR)를 자동으로 분석하고,
AI가 코드 리뷰 결과를 생성하도록 설정하는 방법을 단계별로 안내합니다.

---

## ⚙️ 준비사항

| 항목                    | 설명                        |
| --------------------- | ------------------------- |
| **Git**               | 코드 checkout 및 worktree 관리 |
| **GitHub CLI (`gh`)** | PR 정보 조회 및 diff 생성        |
| **jq**                | PR JSON 데이터 파싱            |
| **Cursor**            | AI 리뷰 실행 (v2.0 이상 권장)     |

### GitHub CLI 인증

```bash
gh auth login
```

> GitHub 계정으로 로그인해야 PR 정보를 조회할 수 있습니다.

---

## 🏗️ 1단계 — 폴더 구조 생성

```bash
mkdir -p .cursor/commands
mkdir -p .cursor/rules
```

구조 예시:

```
.cursor/
├─ commands/
│  └─ review-pr.md
└─ rules/
   └─ code-review.md
```

---

## 🧩 2단계 — 리뷰 규칙 파일 생성

**경로:** `.cursor/rules/code-review.md`

```markdown
# 코드 리뷰 규칙 (Code Review Rules)

## 목적
PR 변경사항을 분석하여 코드의 정확성, 가독성, 유지보수성을 향상시키기 위한 리뷰를 수행합니다.  
결과는 반드시 **한국어**로 작성해야 합니다.

## 리뷰 기준
- 논리 오류, 예외 처리 누락, 경계 조건 미처리 탐지  
- 함수 및 클래스 문서화 검증  
- 코드 중복, 복잡도, 스타일 문제 분석  
- 성능 문제 및 부작용 경고

## 출력 형식
Markdown 형식의 한글 리뷰 결과로 작성합니다.

```

### src/utils/parser.py

* [문제점] 입력값 검증이 누락되어 오류가 발생할 수 있습니다.
* [제안] `if not value:` 형태의 검증 추가 권장.

---

## 전체 요약

이 PR은 구조가 명확하나 예외 처리와 주석 보완이 필요합니다.

```
```

---

## ⚙️ 3단계 — 명령 파일 생성

**경로:** `.cursor/commands/review-pr.md`

```markdown
# /review-pr

## Description
GitHub PR 브랜치를 worktree로 가져와 base 브랜치와 비교(diff)하고  
지정된 리뷰 규칙에 따라 AI가 자동으로 리뷰를 수행합니다.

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

# PR 메타데이터 조회
PR_INFO=$(gh pr view $PR_NUMBER --repo $REPO --json headRefName,baseRefName)
HEAD_BRANCH=$(echo $PR_INFO | jq -r '.headRefName')
BASE_BRANCH=$(echo $PR_INFO | jq -r '.baseRefName')

# PR 브랜치 fetch 및 worktree 생성
gh pr fetch $PR_NUMBER --repo $REPO
WORKTREE_DIR="/tmp/pr-$PR_NUMBER"
git worktree add $WORKTREE_DIR "refs/remotes/origin/$HEAD_BRANCH"

cd $WORKTREE_DIR
gh pr diff $PR_NUMBER --repo $REPO > ../diff_$PR_NUMBER.patch

RESULT_FILE="../review_result_$PR_NUMBER.md"
cursor review . \
  --rules ../.cursor/rules/code-review.md \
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
이 PR은 코드 구조가 명확하나, 예외 처리와 주석 보완이 필요합니다.
```

---

## 🤝 팀 사용 절차

| 역할        | 단계 | 설명                                |
| --------- | -- | --------------------------------- |
| 👩‍💻 개발자 | 1  | PR 생성 후 `/review-pr <PR_URL>` 실행  |
|           | 2  | 생성된 `review_result_xx.md` 확인 후 수정 |
| 👨‍🏫 리뷰어 | 3  | 결과 검토 및 추가 코멘트 작성                 |
| 🧩 팀      | 4  | 필요 시 결과 파일을 PR에 첨부                |

---

## ✅ 최종 점검

| 항목                                 | 확인 |
| ---------------------------------- | -- |
| `.cursor/commands/review-pr.md` 존재 | ☑  |
| `.cursor/rules/code-review.md` 존재  | ☑  |
| GitHub CLI 인증 완료 (`gh auth login`) | ☑  |
| jq 설치됨                             | ☑  |
| `/review-pr` 명령 정상 동작              | ☑  |

---

## 🏁 결론

이 시스템을 통해 팀은

* **리뷰 속도 향상** 🚀
* **일관된 품질 관리** 📏
* **자동화된 문서화** 🗂️

를 동시에 달성할 수 있습니다.

---

# 🇺🇸 **Cursor AI PR Review Automation Guide (English Guide)**

---

## 🧭 Overview

This document explains how to use **Cursor AI** to automatically review GitHub Pull Requests (PRs)
and generate AI-based feedback according to a shared rule set.

---

## ⚙️ Prerequisites

| Tool                  | Purpose                                 |
| --------------------- | --------------------------------------- |
| **Git**               | Worktree creation and branch management |
| **GitHub CLI (`gh`)** | Fetch PR metadata and diffs             |
| **jq**                | Parse PR JSON data                      |
| **Cursor (v2.0+)**    | Run AI-based code review                |

### Authenticate GitHub CLI

```bash
gh auth login
```

> You must log in with your GitHub account to access PR info.

---

## 🏗️ Step 1 — Create Folder Structure

```bash
mkdir -p .cursor/commands
mkdir -p .cursor/rules
```

```
.cursor/
├─ commands/
│  └─ review-pr.md
└─ rules/
   └─ code-review.md
```

---

## 🧩 Step 2 — Create Review Rule File

**Path:** `.cursor/rules/code-review.md`

```markdown
# Code Review Rules

## Objective
Review PR changes to identify logical errors, improve readability and maintainability, and suggest improvements.  
All results must be written **in Korean**.

## Guidelines
- Detect logical errors, missing exception handling, and boundary conditions.  
- Verify function and class documentation consistency.  
- Identify code duplication and style issues.  
- Flag performance concerns or unintended side effects.

## Output Format
All reviews should be in Korean Markdown format.

```

### src/utils/parser.py

* [Issue] Missing validation for empty input values.
* [Suggestion] Add `if not value:` check to prevent runtime errors.

---

## Overall Summary

This PR has clear structure but lacks input validation and consistent docstrings.

```
```

---

## ⚙️ Step 3 — Create Review Command File

**Path:** `.cursor/commands/review-pr.md`

```markdown
# /review-pr

## Description
Check out the PR branch as a temporary worktree, compare it with the base branch using `gh diff`, and generate an AI review based on defined rules.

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
cursor review . \
  --rules ../.cursor/rules/code-review.md \
  --context ../diff_$PR_NUMBER.patch \
  > "$RESULT_FILE"

cd -
git worktree remove $WORKTREE_DIR --force

echo "✅ Review result saved to: $RESULT_FILE"
````

````

---

## 🧠 Step 4 — Run a Test Review

```bash
/review-pr https://github.com/your-org/your-repo/pull/42
````

---

## 📄 Step 5 — Check Output

```
/tmp/
 ├─ pr-42/
 ├─ diff_42.patch
 └─ review_result_42.md
```

Example content:

```markdown
### src/models/user.py
- [Issue] Missing input validation in `get_user()`.  
- [Suggestion] Add a null-check before accessing `user_id`.

---

## Overall Summary
This PR adds useful functionality but requires better validation and test coverage.
```

---

## 🤝 Team Workflow

| Role            | Step | Description                                        |
| --------------- | ---- | -------------------------------------------------- |
| 👩‍💻 Developer | 1    | Create a PR and run `/review-pr <PR_URL>`          |
|                 | 2    | Check the generated `review_result_xx.md`          |
| 👨‍🏫 Reviewer  | 3    | Review AI output and add manual comments if needed |
| 🧩 Team         | 4    | (Optional) Attach the result file to PR discussion |

---

## ✅ Checklist

| Item                                   | Status |
| -------------------------------------- | ------ |
| `.cursor/commands/review-pr.md` exists | ✅      |
| `.cursor/rules/code-review.md` exists  | ✅      |
| GitHub CLI authenticated               | ✅      |
| jq installed                           | ✅      |
| `/review-pr` command runs              | ✅      |

---

## 🏁 Conclusion

With this setup, your team achieves:

| Benefit                   | Description                          |
| ------------------------- | ------------------------------------ |
| ⚡ Faster reviews          | AI reviews PRs instantly             |
| 📏 Consistent quality     | Based on defined rules               |
| 🗂️ Documented feedback   | Stored as Markdown files             |
| 🤝 Collaborative workflow | Developers + AI + reviewers together |

---

필요하다면 이 두 문서를

* 📘 GitHub Wiki 버전
* 🧱 Notion 페이지 버전
  으로 변환해서 시각적으로 정리된 형태로 만들어드릴 수도 있습니다.

어떤 형태로 배포 예정이신가요?
(GitHub repo 내부 / Wiki / Notion 등)
