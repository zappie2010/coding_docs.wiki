완벽합니다 👍
이제 **worktree 기반 + 로컬 파일 저장형 `/review-pr` 명령**을 만들어드릴게요.

이 버전은 다음을 수행합니다 👇

1. 지정된 PR URL을 받아서
2. PR 브랜치를 **worktree로 체크아웃**
3. `.cline/rules/code-review.md` 기준으로 **AI 리뷰 수행**
4. 결과를 **`review_result.md` 파일로 저장**
5. 작업 후 **worktree 정리(cleanup)**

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

## ✅ `.cline/rules/code-review.md`

> (리뷰 기준은 동일 — 이전에 만든 rule 그대로 사용 가능)

```markdown
# Code Review Rules

## Objective
Perform a structured review of pull request code changes to identify logic, style, and documentation issues.

## Review Guidelines
- Detect logic errors, unhandled edge cases, and missing validations.
- Ensure functions and classes have clear, up-to-date docstrings.
- Identify redundant code, outdated comments, or inconsistent naming.
- Check readability and maintainability improvements.
- Flag performance inefficiencies or side effects.

## Output Format
Produce a structured Markdown report with:
1. File-by-file review notes.
2. An **Overall Assessment** section summarizing:
   - Strengths
   - Issues
   - Suggestions for improvement
```

---

## ⚙️ `.cline/commands/review-pr.md`

> PR 리뷰를 수행하고 결과를 `review_result.md` 로 저장하는 완성형 명령 파일입니다.

```markdown
# /review-pr

## Description
Review a GitHub Pull Request by checking it out into a temporary git worktree, analyzing it based on defined rules, and saving the results to a local file.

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
1. Parse PR URL and extract repository info.
2. Fetch PR branch with `gh pr fetch`.
3. Create temporary `git worktree` for PR.
4. Run `cline review` with `--rules` and redirect output to `review_result.md`.
5. Clean up worktree.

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

# Fetch PR branch
gh pr fetch $PR_NUMBER --repo $REPO

# Create worktree
WORKTREE_DIR="/tmp/pr-$PR_NUMBER"
echo "🪄 Creating worktree at $WORKTREE_DIR"
git worktree add $WORKTREE_DIR FETCH_HEAD

cd $WORKTREE_DIR

# Run AI code review
RESULT_FILE="review_result.md"
echo "🧠 Running AI review using rules: ../.cline/rules/code-review.md"
echo "📝 Output will be saved to: $RESULT_FILE"

cline review . --rules ../.cline/rules/code-review.md > "$RESULT_FILE"

echo "✅ Review complete. Results saved to:"
echo "$WORKTREE_DIR/$RESULT_FILE"

cd -
echo "🧹 Cleaning up worktree..."
git worktree remove $WORKTREE_DIR --force
````

````

---

## 🧠 실행 흐름

| 단계 | 동작 | 설명 |
|------|------|------|
| 1️⃣ | `/review-pr <PR_URL>` 실행 | 명령 시작 |
| 2️⃣ | `gh pr fetch` | PR 브랜치 가져오기 |
| 3️⃣ | `git worktree add` | 임시 디렉토리 생성 |
| 4️⃣ | `cline review ... > review_result.md` | AI 리뷰 수행 후 결과 저장 |
| 5️⃣ | `git worktree remove` | 임시 디렉토리 정리 |

---

## 🗂️ 결과 파일 예시

`/tmp/pr-42/review_result.md`

```markdown
### src/utils/helpers.py
- [Issue] Missing input validation for null values.
- [Suggestion] Add explicit type checks before processing.

### src/models/user.py
- [Good] Function `get_user_profile` is clear and efficient.

---

## Overall Assessment
This PR adds meaningful improvements but needs better input validation and updated docstrings.
````

---

## ⚠️ 사전 준비

| 항목         | 명령                                         | 설명           |
| ---------- | ------------------------------------------ | ------------ |
| GitHub CLI | `gh auth login`                            | GitHub 인증 필요 |
| Cline CLI  | `npm install -g @cline/cli` (또는 설치 방법에 맞게) | 명령 사용을 위해 필요 |
| Git        | 설치 필수                                      | worktree 관리용 |

---

## ✅ 확장 옵션

| 기능           | 추가 내용                                                   |
| ------------ | ------------------------------------------------------- |
| 리뷰 파일 자동 업로드 | `gh pr comment $PR_NUMBER --body-file review_result.md` |
| 로컬 저장 경로 변경  | `RESULT_FILE="../reviews/review_$PR_NUMBER.md"` 등으로 지정  |
| 병렬 리뷰        | 여러 PR 번호를 스크립트로 순회 가능                                   |

---

원하신다면 이 버전을 기반으로

* `review_result.md` 파일을 자동으로 **프로젝트 내 폴더(예: `.cline/reviews/`)** 에 저장하고
* 이전 리뷰 결과와 비교(diff)해주는 `/compare-reviews` 명령도 같이 만들어드릴 수 있습니다.

그 기능도 함께 추가해드릴까요?
