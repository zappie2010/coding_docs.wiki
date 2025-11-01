좋아요. 👇
지금 설명해주신 걸 정리하면 **Cline AI에서 PR 리뷰 자동화 플로우를 만들고 싶다**는 거예요.
요구사항을 하나씩 뜯어서 구조적으로 설명하고, 실제 `.md` 명령 파일과 자동화 방법까지 단계별로 보여드릴게요.

---

## 🎯 목표 요약

* Cline AI에서 `/review-pr` 같은 명령을 실행할 수 있게 하고 싶음
* 인자로 **PR URL**을 전달하면,

  1. 해당 PR을 로컬에 **git worktree**로 체크아웃
  2. PR의 변경 파일을 AI가 분석
  3. 리뷰 코멘트를 생성
  4. 필요시 리뷰 요약이나 피드백을 반환

---

## 📂 구조 예시

`.cline/commands/review-pr.md`
(또는 `.cline/rules/review-pr.md` 로 정의해도 됨)

```bash
.project-root/
├─ .cline/
│  ├─ commands/
│  │  ├─ review-pr.md   ← 우리가 만들 파일
│  └─ rules/
└─ src/
```

---

## 🧩 `/review-pr` 명령 파일 예시 (`.cline/commands/review-pr.md`)

```markdown
# /review-pr

## Description
Review a GitHub Pull Request by checking it out into a separate worktree and analyzing the diff.

## Usage
```

/review-pr <PR_URL>

```

## Steps
1. Parse the PR URL to extract repository and PR number.
2. Fetch PR branch using `gh` CLI.
3. Create a temporary git worktree for the PR branch.
4. Run code review analysis on changed files.
5. Summarize feedback and return review comments.

## Example Command
```

/review-pr [https://github.com/username/repo/pull/42](https://github.com/username/repo/pull/42)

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

# Extract repo and PR number
REPO=$(echo $PR_URL | sed -E 's|https://github.com/([^/]+/[^/]+)/pull/([0-9]+)|\1|')
PR_NUMBER=$(echo $PR_URL | sed -E 's|https://github.com/[^/]+/[^/]+/pull/([0-9]+)|\1|')

echo "📦 Repository: $REPO"
echo "🔢 PR Number: $PR_NUMBER"

# Fetch PR branch
gh pr fetch $PR_NUMBER --repo $REPO

# Create worktree for PR
WORKTREE_DIR="/tmp/pr-$PR_NUMBER"
git worktree add $WORKTREE_DIR FETCH_HEAD

cd $WORKTREE_DIR

# Analyze diff (AI agent will handle this part)
echo "🧠 Reviewing PR..."
cline analyze-diff .

# Clean up
cd -
git worktree remove $WORKTREE_DIR --force
````

---

## 🧠 AI 분석 부분 (Cline 규칙 예시)

`.cline/rules/review-pr-rules.md`

> (이건 선택사항이지만, Cline이 리뷰 시 어떤 기준을 적용해야 할지 정의할 수 있어요.)

```markdown
# Review PR Rules

- Check for code style consistency.
- Verify function and class docstrings match implementation.
- Detect redundant type casts and outdated log messages.
- Comment where naming or logic is unclear.
- Summarize potential improvements at the end.
```

---

## 💡 실행 흐름 정리

1. **사용자 명령**

   ```
   /review-pr https://github.com/username/repo/pull/42
   ```

2. **Cline 명령 실행**

   * `review-pr.md` 파일을 읽음
   * 스크립트를 실행하여 worktree 생성 및 분석 수행

3. **AI 분석**

   * 변경된 파일을 기반으로 자동 리뷰 생성
   * 결과를 PR 코멘트나 Chat으로 반환

4. **정리 후 worktree 삭제**

---

## ⚙️ 필요 도구

| 도구             | 용도                                              |
| -------------- | ----------------------------------------------- |
| `gh` CLI       | GitHub PR 정보 가져오기 (`gh pr fetch`, `gh pr diff`) |
| `git worktree` | 독립된 브랜치 작업 공간 생성                                |
| `bash`         | 명령 실행 스크립트                                      |
| `cline`        | 리뷰 로직 자동화                                       |

---

## 🚀 확장 아이디어

* 리뷰 결과를 GitHub 코멘트로 자동 업로드:

  ```bash
  gh pr comment $PR_NUMBER --repo $REPO --body "Cline AI Review:\n$(cat review_result.txt)"
  ```
* 변경된 파일만 AI에 전달하도록 최적화:

  ```bash
  gh pr diff $PR_NUMBER --name-only > changed_files.txt
  ```

---

원하신다면,
제가 바로 실행 가능한 완성형 `/review-pr.md` 명령 파일을 만들어드릴 수도 있어요 —
예를 들어 “bash 기반” 또는 “python 기반 자동화 버전” 중 선택할 수 있습니다.

어떤 방식으로 만들까요?

* 🧩 **Bash 기반 (단순 실행형)**
* 🐍 **Python 기반 (분석/요약 기능 내장)**
