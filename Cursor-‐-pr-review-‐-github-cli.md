좋아요 👍
아래는 지금까지 만든 **Cline용 PR 리뷰 자동화**를
**Cursor용(`.cursor/commands` + `.cursor/rules`) 버전**으로 변환한 완성 예시입니다.

Cursor는 Cline과 구조는 거의 같지만,

* `commands` 폴더의 명령이 **Slash(/)** 명령으로 바로 실행되고,
* 내부적으로 **agent context**를 활용한다는 점이 다릅니다.

---

# 🧩 디렉토리 구조

```
.cursor/
├─ commands/
│  └─ review-pr.md
└─ rules/
   └─ code-review.md
```

---

## ⚙️ `.cursor/commands/review-pr.md`

> PR 브랜치를 worktree로 체크아웃하고, `gh view`, `gh diff` 로 변경사항을 비교한 뒤
> 지정된 규칙에 따라 리뷰를 수행하고 결과를 Markdown 파일로 저장합니다.

```markdown
# /review-pr

## Description
Analyze a GitHub Pull Request by checking out its branch as a temporary worktree, comparing it with its base branch using `gh view` and `gh diff`, and generating a Korean-language review report according to defined rules.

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
1. Parse PR URL to extract repository and PR number.
2. Fetch PR metadata using `gh pr view` (retrieve base & head branches).
3. Create a temporary `git worktree` for the PR branch.
4. Compare the PR with its base branch using `gh pr diff`.
5. Save the diff as `diff_<PR>.patch`.
6. Run `cursor review` using the defined rule file and diff context.
7. Save the result to `review_result_<PR>.md`.
8. Remove the temporary worktree after completion.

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

# Get PR metadata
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

# Fetch PR and create worktree
gh pr fetch $PR_NUMBER --repo $REPO
WORKTREE_DIR="/tmp/pr-$PR_NUMBER"
echo "🪄 Creating worktree at $WORKTREE_DIR"
git worktree add $WORKTREE_DIR "refs/remotes/origin/$HEAD_BRANCH"

cd $WORKTREE_DIR

# Generate diff
echo "🔍 Generating diff between $BASE_BRANCH and $HEAD_BRANCH..."
gh pr diff $PR_NUMBER --repo $REPO > ../diff_$PR_NUMBER.patch

# Run AI review via Cursor
RESULT_FILE="../review_result_$PR_NUMBER.md"
echo "🧠 Running AI review using rules: ../.cursor/rules/code-review.md"
echo "📝 Saving to: $RESULT_FILE"

cursor review . \
  --rules ../.cursor/rules/code-review.md \
  --context ../diff_$PR_NUMBER.patch \
  > "$RESULT_FILE"

echo "✅ Review complete. Result saved to: $RESULT_FILE"

cd -
git worktree remove $WORKTREE_DIR --force
echo "🧹 Cleaned up worktree."
````

````

---

## 🧠 `.cursor/rules/code-review.md`

> AI가 리뷰 시 적용할 규칙.  
> 출력은 반드시 **한국어로**, 구조는 Markdown 형식으로 지정되어 있습니다.

```markdown
# 코드 리뷰 규칙 (Code Review Rules)

## 목적
PR 변경사항을 분석하고, 코드 품질·가독성·일관성을 향상시키기 위한 리뷰를 수행합니다.  
리뷰 결과는 반드시 **한국어로 작성**되어야 합니다.

---

## 리뷰 기준

### 1. 코드 정확성
- 논리 오류, 예외 처리 누락, 잘못된 변수 사용 등을 지적합니다.  
- 함수나 클래스의 실제 동작이 의도와 일치하는지 확인합니다.  

### 2. 가독성 및 구조
- 복잡하거나 중복된 로직, 불필요하게 깊은 중첩을 단순화하도록 제안합니다.  
- 함수와 변수 이름이 명확하고 일관된지 평가합니다.  

### 3. 문서화 및 주석
- 함수/클래스에 docstring이 존재하며 최신 코드 내용과 일치하는지 확인합니다.  
- 오래된 주석이나 불필요한 주석은 정리하도록 권장합니다.  

### 4. 코드 품질 및 스타일
- 중복 import, 불필요한 타입 변환, 주석 처리된 코드를 제거하도록 제안합니다.  
- 포맷 일관성(들여쓰기, 공백, 괄호 등)을 확인합니다.  

### 5. 성능 및 안정성
- 불필요한 반복문, 데이터 복사, 전역 상태 변경 위험 등을 지적합니다.  
- 효율적인 구조나 최적화 아이디어를 제안합니다.  

---

## 출력 형식
모든 리뷰 결과는 **한국어 Markdown**으로 출력되어야 합니다.

````

### src/utils/parser.py

* [문제점] 입력값 검증이 누락되어 런타임 오류가 발생할 수 있습니다.
* [제안] `if not value:` 검증 코드를 추가하세요.

### src/api/handler.py

* [좋은점] 로깅 구조가 명확하고 유지보수가 용이합니다.

---

## 전체 요약

이 PR은 전반적으로 코드 구조가 명확하나, 일부 함수에서 예외 처리와 문서화 보완이 필요합니다.

```
```

---

## ⚙️ 주요 차이 (Cline vs Cursor)

| 항목       | Cline                          | Cursor                    |
| -------- | ------------------------------ | ------------------------- |
| 명령 위치    | `.cline/commands`              | `.cursor/commands`        |
| 실행 방식    | 독립형 agent                      | IDE 통합 agent              |
| 실행 명령    | `/review-pr` (터미널 or Cline UI) | `/review-pr` (Cursor 명령창) |
| 내부 리뷰 호출 | `cline review`                 | `cursor review`           |
| rules 참조 | `.cline/rules/...`             | `.cursor/rules/...`       |

---

## ✅ 실행 예시

```bash
/review-pr https://github.com/openai/sample-repo/pull/42
```

실행 결과:

```
/tmp/
 ├─ pr-42/
 ├─ diff_42.patch
 └─ review_result_42.md   ← 한국어 리뷰 결과
```

---

## 🔧 확장 아이디어

* **자동 PR 코멘트 업로드**

  ```bash
  gh pr comment $PR_NUMBER --body-file review_result_$PR_NUMBER.md
  ```
* **결과 저장 위치 변경**
  `RESULT_FILE="../.cursor/reviews/review_$PR_NUMBER.md"`

---

원하신다면 이 Cursor 버전에

> “리뷰 결과를 자동으로 `.cursor/reviews/` 폴더에 쌓고,
> 여러 PR 간 차이를 비교하는 `/compare-reviews` 명령”

도 같이 추가해드릴 수 있습니다.
그 확장 기능도 만들어드릴까요?
