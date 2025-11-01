## 🧰 `setup_worktree.sh` — Git Worktree 자동 관리 스크립트

```bash
#!/usr/bin/env bash
# ------------------------------------------------------------
#  Git Worktree 자동 생성 / 확인 / 제거 스크립트
#  버전: 1.0
#  작성자: yourname
# ------------------------------------------------------------

# 🔧 설정값
BASE_DIR=$(pwd)                     # 현재 저장소 경로
WORKTREE_DIR="../app-feature"       # 새로 만들 worktree 경로
BRANCH_NAME="feature/login"         # 사용할 브랜치 이름
REMOTE_NAME="origin"                # 원격 이름 (기본값: origin)

echo "-----------------------------------------"
echo "📁 Git Worktree 자동 설정 스크립트 시작"
echo "-----------------------------------------"

# 1️⃣ 저장소 확인
if [ ! -d "$BASE_DIR/.git" ]; then
  echo "❌ 현재 디렉터리가 Git 저장소가 아닙니다."
  exit 1
fi

# 2️⃣ 브랜치 존재 여부 확인 (없으면 생성)
if ! git show-ref --verify --quiet refs/heads/$BRANCH_NAME; then
  echo "🔧 브랜치 '$BRANCH_NAME'이 로컬에 없습니다. 원격에서 가져옵니다..."
  git fetch $REMOTE_NAME $BRANCH_NAME:$BRANCH_NAME || {
    echo "❌ 브랜치 '$BRANCH_NAME'을 찾을 수 없습니다."
    exit 1
  }
fi

# 3️⃣ 이미 같은 경로에 worktree가 있으면 경고
if git worktree list | grep -q "$WORKTREE_DIR"; then
  echo "⚠️ 이미 동일한 경로의 worktree가 존재합니다: $WORKTREE_DIR"
  exit 0
fi

# 4️⃣ worktree 생성
echo "🚀 worktree 생성 중..."
git worktree add "$WORKTREE_DIR" "$BRANCH_NAME" || {
  echo "❌ worktree 생성 실패"
  exit 1
}

# 5️⃣ 생성 확인
echo "✅ 현재 worktree 목록:"
git worktree list

# 6️⃣ 브랜치 정보 확인
echo "-----------------------------------------"
echo "🧠 브랜치 상태 확인:"
cd "$WORKTREE_DIR" || exit 1
git status
echo "-----------------------------------------"

# 7️⃣ 제거 예시 (원하면 주석 해제해서 테스트 가능)
# echo "🧹 worktree 제거 중..."
# git worktree remove "$WORKTREE_DIR" -f

echo "🎉 완료! 새로운 worktree가 준비되었습니다."
echo "📁 경로: $WORKTREE_DIR"
echo "🌿 브랜치: $BRANCH_NAME"
```

---

## 💡 사용 방법

```bash
# 스크립트 권한 부여
chmod +x setup_worktree.sh

# 실행
./setup_worktree.sh
```

> 💬 스크립트를 실행하면:
>
> * 현재 Git 저장소를 감지
> * 지정된 브랜치(`feature/login`)가 없으면 자동으로 fetch
> * 새로운 작업 디렉터리(`../app-feature`) 생성
> * 완료 후 `git worktree list` 결과를 출력합니다.

---

## 🧾 실행 예시

```bash
-----------------------------------------
📁 Git Worktree 자동 설정 스크립트 시작
-----------------------------------------
🔧 브랜치 'feature/login'이 로컬에 없습니다. 원격에서 가져옵니다...
From github.com:team/project
 * [new branch]      feature/login -> feature/login
🚀 worktree 생성 중...
Preparing worktree (checking out 'feature/login')
HEAD is now at a12b345 add login form
✅ 현재 worktree 목록:
/home/user/app-main     123abc [main]
/home/user/app-feature  a12b345 [feature/login]
-----------------------------------------
🧠 브랜치 상태 확인:
On branch feature/login
nothing to commit, working tree clean
-----------------------------------------
🎉 완료! 새로운 worktree가 준비되었습니다.
📁 경로: ../app-feature
🌿 브랜치: feature/login
```

---

## 🧹 제거 및 정리 명령어

만약 worktree를 제거하려면 아래 명령을 직접 실행하세요:

```bash
git worktree remove ../app-feature
```

만약 남은 기록이 있을 경우 정리:

```bash
git worktree prune
```

---

## ✅ 참고

* 여러 브랜치를 동시에 관리하려면 스크립트를 복제하고
  `WORKTREE_DIR`, `BRANCH_NAME` 값을 변경하세요.
* CI/CD 환경에서도 이 스크립트를 사용하면
  **여러 브랜치를 동시에 빌드/테스트**할 수 있습니다.
* Cursor 2.0에서는 내부적으로 **이와 유사한 방식으로 worktree를 자동 생성**해
  여러 AI 에이전트를 병렬로 실행합니다.

---

## 📎 관련 문서

* [[Git 공식 문서 – git-worktree](https://git-scm.com/docs/git-worktree)](https://git-scm.com/docs/git-worktree)
* [[Cursor 2.0 Multi-Agent Architecture](https://cursor.com/blog/2-0)](https://cursor.com/blog/2-0)
* [[Cursor 2.0 Changelog](https://cursor.com/changelog/2-0)](https://cursor.com/changelog/2-0)

---

> 📝 **요약**
> `setup_worktree.sh`는 worktree의 생성·확인·제거를 자동화하여
> **브랜치 전환 없는 병렬 개발 환경**을 손쉽게 구축할 수 있도록 도와줍니다.

