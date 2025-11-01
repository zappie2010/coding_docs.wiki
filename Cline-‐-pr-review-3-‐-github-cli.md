좋아요 👍
이제 요청하신 대로 **PR 브랜치 기준으로 worktree를 전환하고**,
`gh view`, `gh diff` 결과를 활용해 **최신 브랜치와의 변경사항을 확인한 후**
그 변경 내용을 바탕으로 리뷰를 수행하는 완성 버전을 만들어드릴게요.

---

# 🧩 최종 구조

```
.cine/
├─ commands/
│  └─ review-pr.md
└─ rules/
   └─ code-review.md
```

---

## ⚙️ `.cline/commands/review-pr.md`

> **PR 브랜치 checkout → 최신(main) 브랜치와 diff 확인 → 리뷰 결과 저장**
> 전체 과정을 자동으로 처리하는 Cline 명령 파일입니다.

```markdown
# /review-pr

## Description
Fetch a GitHub Pull Request, check out its branch as a temporary worktree, compare it with the base branch using `gh view` and `gh diff`, and generate a Korean-language review report based on the defined rules.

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
1. Parse PR URL and extract repository and PR number.
2. Fetch the PR’s metadata using `gh pr view` (to get base and head branches).
3. Create a worktree for the PR branch.
4. Compare PR branch with its base branch using `gh pr diff`.
5. Save the diff for reference.
6. Run `cline review` using the defined rule file.
7. Save the AI’s review result as `review_result.md`.
8. Clean up the temporary worktree.

## Script
```bash
#!/bin/bash
set -e

PR_URL=$1

if [ -z "$PR_URL" ]; then
  echo "Usage: /review-pr <PR_URL>"
  exit 1
fi

# Extract repository and PR number
REPO=$(echo $PR_URL | sed -E 's|https://github.com/([^/]+/[^/]+)/pull/([0-9]+)|\1|')
PR_NUMBER=$(echo $PR_URL | sed -E 's|https://github.com/[^/]+/[^/]+/pull/([0-9]+)|\1|')

echo "📦 Repository: $REPO"
echo "🔢 PR Number: $PR_NUMBER"

# Fetch PR metadata (base branch & head branch)
echo "🔍 Getting PR info..."
PR_INFO=$(gh pr view $PR_NUMBER --repo $REPO --json headRefName,baseRefName,title,author,url)
HEAD_BRANCH=$(echo $PR_INFO | jq -r '.headRefName')
BASE_BRANCH=$(echo $PR_INFO | jq -r '.baseRefName')
PR_TITLE=$(echo $PR_INFO | jq -r '.title')
AUTHOR=$(echo $PR_INFO | jq -r '.author.login')

echo "🧾 PR Title: $PR_TITLE"
echo "👤 Author: @$AUTHOR"
echo "🌿 Head Branch: $HEAD_BRANCH"
echo "🏁 Base Branch: $BASE_BRANCH"

# Fetch PR branch and create worktree
echo "⬇️ Fetching PR branch..."
gh pr fetch $PR_NUMBER --repo $REPO

WORKTREE_DIR="/tmp/pr-$PR_NUMBER"
echo "🪄 Creating worktree at $WORKTREE_DIR"
git worktree add $WORKTREE_DIR "refs/remotes/origin/$HEAD_BRANCH"

cd $WORKTREE_DIR

# Compare PR with base branch
echo "🔍 Generating diff between $BASE_BRANCH and $HEAD_BRANCH..."
gh pr diff $PR_NUMBER --repo $REPO > ../diff_$PR_NUMBER.patch

# Run AI code review based on rules
RESULT_FILE="../review_result_$PR_NUMBER.md"
echo "🧠 Running AI review using rules: ../.cline/rules/code-review.md"
echo "📝 Output will be saved to: $RESULT_FILE"

cline review . \
  --rules ../.cline/rules/code-review.md \
  --context ../diff_$PR_NUMBER.patch \
  > "$RESULT_FILE"

echo "✅ Review complete. Results saved to:"
echo "$RESULT_FILE"

cd -
echo "🧹 Cleaning up..."
git worktree remove $WORKTREE_DIR --force
````

````

---

## ✅ 동작 방식 요약

| 단계 | 설명 |
|------|------|
| 1️⃣ | PR URL을 입력받고 repo / 번호 추출 |
| 2️⃣ | `gh pr view`로 baseBranch, headBranch 확인 |
| 3️⃣ | PR 브랜치 기준으로 worktree 생성 (`refs/remotes/origin/<headBranch>`) |
| 4️⃣ | `gh pr diff`로 base ↔ head 간 변경사항 추출 |
| 5️⃣ | diff 결과를 `diff_<PR번호>.patch` 로 저장 |
| 6️⃣ | `cline review` 실행 시 diff를 context 로 전달 |
| 7️⃣ | 리뷰 결과를 `review_result_<PR번호>.md` 로 저장 |
| 8️⃣ | worktree 제거 |

---

## 🧠 `.cline/rules/code-review.md` (한국어 리뷰 결과용)

```markdown
# 코드 리뷰 규칙 (Code Review Rules)

## 목적
PR 변경사항을 분석하고, 코드의 품질·가독성·일관성을 향상시키기 위한 리뷰를 수행합니다.  
리뷰 결과는 반드시 **한국어로 작성**되어야 합니다.

---

## 리뷰 기준

### 1. 코드 정확성
- 논리 오류, 예외 처리 누락, 잘못된 변수 사용 등을 지적합니다.
- 함수나 클래스의 실제 동작이 의도와 일치하는지 확인합니다.

### 2. 가독성 및 구조
- 코드의 흐름이 명확한지, 함수가 너무 길거나 중복된 로직이 있는지 평가합니다.
- 의미 있는 변수명과 함수명을 사용하고 있는지 검토합니다.

### 3. 문서화 및 주석
- 함수와 클래스에 docstring이 있는지 확인하고, 설명이 코드 내용과 일치하는지 검토합니다.
- 오래된 주석이나 불필요한 주석이 있다면 수정 또는 삭제를 제안합니다.

### 4. 코드 품질 및 스타일
- 불필요한 타입 변환, 중복 import, 주석 처리된 코드 등을 제거하도록 제안합니다.
- 일관된 코드 포맷(들여쓰기, 공백, 괄호 위치 등)을 유지하고 있는지 확인합니다.

### 5. 성능 및 안정성
- 반복문, 데이터 처리, 불필요한 메모리 사용 등의 성능 문제를 지적합니다.
- 사이드 이펙트나 전역 상태 변경 위험이 있는 부분을 경고합니다.

---

## 출력 형식
모든 리뷰 결과는 **한국어 Markdown 형식**으로 출력해야 합니다.

````

### src/module/file.py

* [문제점] 함수 내에서 입력값 검증이 누락되어 예외가 발생할 수 있습니다.
* [제안] `if not value:` 검증 코드를 추가하세요.

### src/api/handler.py

* [좋은점] 로깅 구조가 명확하고 유지보수가 용이합니다.

---

## 전체 요약

이 PR은 전반적으로 코드 구조가 명확하나, 일부 함수에서 예외 처리와 문서화 보완이 필요합니다.

```
```

---

## 🧰 필요 도구

| 도구                | 용도                   |
| ----------------- | -------------------- |
| `git`             | worktree 생성 및 브랜치 관리 |
| `gh` (GitHub CLI) | PR 정보 조회 및 diff 추출   |
| `jq`              | JSON 파싱 (PR 정보 추출용)  |
| `cline`           | AI 코드 리뷰 수행          |

---

## ✅ 실행 예시

```bash
/review-pr https://github.com/openai/sample-repo/pull/42
```

실행 후 생성 파일:

```
/tmp/
 ├─ pr-42/                     # worktree (자동 삭제됨)
 ├─ diff_42.patch              # PR 변경 내역
 └─ review_result_42.md        # AI 리뷰 결과 (한국어)
```

---

이 버전은

* 최신(main) 브랜치와의 **정확한 diff 기반 리뷰**,
* **PR 브랜치에서 실제 코드 분석**,
* **리뷰 결과를 한국어 Markdown 파일로 저장**

까지 모두 지원합니다 🎯

---

원하신다면 여기서
💬 “리뷰 결과를 자동으로 PR에 코멘트로 남기는 기능”
도 바로 연동할 수 있습니다.

그 기능도 추가해드릴까요?
