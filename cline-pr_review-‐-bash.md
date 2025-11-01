좋아요 👍
아래는 **Cline AI에서 실제 동작 가능한 완성형 명령 구조**입니다.
즉시 `.cline/commands` 와 `.cline/rules` 폴더에 복사해서 사용할 수 있습니다.

---

# 🧩 디렉토리 구조

```
.cine/
├─ commands/
│  └─ review-pr.md
└─ rules/
   └─ code-review.md
```

---

## 🧠 `.cline/rules/code-review.md`

> 리뷰의 **기준(rule)** 을 정의하는 파일입니다.
> Cline이 “어떤 관점으로 PR을 리뷰할지” 여기에 명시되어 있습니다.

```markdown
# Code Review Rules

## Objective
Perform a structured, high-quality review of pull request changes to identify potential improvements in logic, style, and maintainability.

## Scope
These rules apply to code changes detected in a PR checkout (worktree).  
The AI should focus on evaluating only the changed or newly added code.

## Review Guidelines

### 🧩 Code Correctness
- Detect logical or runtime errors.
- Identify incorrect assumptions, missing edge-case handling, or silent failure risks.
- Verify that new logic aligns with the intended behavior of the system.

### 📚 Documentation & Naming
- Ensure all new public functions, methods, and classes include meaningful docstrings.
- Flag mismatches between code behavior and comments.
- Check that variable, function, and class names are consistent and self-descriptive.

### 🧹 Code Quality
- Identify redundant type casts, dead code, and outdated patterns.
- Detect duplicate or overly complex logic (suggest refactoring if needed).
- Check for unnecessary logging or commented-out code.

### 🧠 Readability & Maintainability
- Recommend improvements for structure, clarity, and readability.
- Ensure consistent indentation and style with project conventions.
- Highlight potential readability issues or unclear function responsibilities.

### ⚡ Performance & Side Effects
- Point out inefficient loops, unnecessary data copies, or repeated computation.
- Warn if side effects are introduced unintentionally (e.g., mutation in loops or closures).

---

## Output Format

The AI should output:

1. **File-by-file feedback**:
   - Each file section should start with the file path.
   - Bullet points describing findings.

2. **Overall Summary**:
   - Section titled **"Overall Assessment"** with:
     - Key issues found.
     - Suggestions for improvement.
     - Strengths or well-written parts.

---

## Example Output Format

```

### src/utils/parser.py

* [Issue] Missing input validation for empty strings.
* [Suggestion] Consider adding explicit type checks for clarity.

### src/models/user.py

* [Good] Code is modular and readable.
* [Issue] Logging message is outdated compared to function behavior.

---

## Overall Assessment

The PR introduces meaningful changes with good structure, but a few functions lack error handling and docstrings.
Recommended to add input validation and update outdated log messages.

```
```

---

## ⚙️ `.cline/commands/review-pr.md`

> 실제로 **PR을 checkout → 분석 → 지정된 rule 파일로 리뷰 수행**하는 명령입니다.
> Cline에서는 이 파일을 `/review-pr` 슬래시 명령으로 실행할 수 있습니다.

```markdown
# /review-pr

## Description
Review a GitHub Pull Request by checking it out into a temporary git worktree and analyzing its changes based on the defined code review rules.

## Uses rules
- ../rules/code-review.md

## Usage
```

/review-pr <PR_URL>

```

Example:
```

/review-pr [https://github.com/username/repo/pull/42](https://github.com/username/repo/pull/42)

````

## Steps
1. Parse the PR URL to extract the repository and PR number.
2. Use GitHub CLI (`gh`) to fetch the PR branch.
3. Create a temporary git worktree for isolated analysis.
4. Run the code review with the specified rules.
5. Display summarized feedback and clean up the worktree.

## Script
```bash
#!/bin/bash
set -e

PR_URL=$1

if [ -z "$PR_URL" ]; then
  echo "Usage: /review-pr <PR_URL>"
  exit 1
fi

# Extract repo and PR number
REPO=$(echo $PR_URL | sed -E 's|https://github.com/([^/]+/[^/]+)/pull/([0-9]+)|\1|')
PR_NUMBER=$(echo $PR_URL | sed -E 's|https://github.com/[^/]+/[^/]+/pull/([0-9]+)|\1|')

echo "📦 Repository: $REPO"
echo "🔢 PR Number: $PR_NUMBER"

# Fetch the PR
gh pr fetch $PR_NUMBER --repo $REPO

# Create worktree
WORKTREE_DIR="/tmp/pr-$PR_NUMBER"
echo "🪄 Creating worktree at $WORKTREE_DIR"
git worktree add $WORKTREE_DIR FETCH_HEAD

cd $WORKTREE_DIR

# Run Cline AI review based on rules
echo "🧠 Running AI review using rules: ../.cline/rules/code-review.md"
cline review . --rules ../.cline/rules/code-review.md

cd -
echo "🧹 Cleaning up..."
git worktree remove $WORKTREE_DIR --force
````

```

---

## 🚀 사용 방법

1. `.cline/commands/review-pr.md` 와 `.cline/rules/code-review.md` 파일을 프로젝트에 추가  
2. GitHub CLI (`gh`) 로그인되어 있는지 확인  
3. Cline에서 입력:
```

/review-pr [https://github.com/username/repo/pull/42](https://github.com/username/repo/pull/42)

```
4. Cline이 자동으로:
- PR 브랜치를 가져옴  
- 임시 worktree 생성  
- 지정된 `code-review.md` 규칙으로 리뷰 수행  
- 결과를 출력  

---

원하신다면 이 구조를 **Cursor (cursor.com)** 의 커맨드 시스템에 맞게 변환한 버전도 만들어드릴 수 있습니다  
(`.cursor/commands/review-pr.md` + `.cursor/rules/code-review.md` 형태).  

➡️ 그 버전도 같이 만들어드릴까요? (Cline용이 아니라 Cursor용)
```
