## git worktree

### 🧩 기본 개념

보통 Git 저장소는 하나의 “작업 디렉터리”만 있어요:
```
my-repo/
├── .git/
├── src/
├── README.md
```

```bash
# 기존 저장소에서 main 브랜치가 있다고 할 때
cd my-repo

# feature 브랜치를 위한 새 작업 디렉터리를 만듭니다
git worktree add ../my-repo-feature feature

# 아래와 같은 구조가됨
# 둘다 같은 .git 히스토리를 공유하지만, 각 폴도는 서로 독립된 워킹 디렉토리임
my-repo/           ← main 브랜치
my-repo-feature/   ← feature 브랜치 (별도 디렉터리)
```

| 기능 | 설명
-- | --
브랜치 병렬 작업 | 여러 브랜치를 동시에 열어두고 수정 가능
빌드/테스트 분리 | 하나는 빌드용, 하나는 실험용으로 사용
속도 빠름       | 새 복제(clone)보다 훨씬 가볍고 빠름
충돌 방지       | 동일 저장소에서 서로 다른 버전을 안전하게 수정 가능

Cursor 2.0 에서 에이전트 마다 각기 다른 worktree 를 사용하여 동시에 코드 생성/수정



## git clone 으로 하는것과는 무슨 장점이 있지??

### 🧩 1. 핵심 차이 요약

| 항목 | git clone | git worktree |
| -- | -- | -- |
저장소 구조 | .git 폴더가 각 복제본에 존재 → 각각 별도 저장소 | 하나의 .git 폴더를 공유 → 여러 작업 디렉터리만 추가
디스크 사용량 | 코드 전체와 히스토리를 모두 복제 → 용량 큼 | Git 데이터(히스토리)는 공유 → 매우 가벼움
생성 속도 | 원격 fetch → clone → checkout (느림) | 이미 로컬에 있는 데이터를 사용 → 즉시 생성
브랜치 전환 | 각 clone은 독립적으로 전환 가능하지만 중복됨 | 각 worktree는 서로 다른 브랜치로 동시에 존재
일관성 | 서로 다른 복제본이라 설정/후크 등이 다를 수 있음 | 동일 저장소의 설정, 후크, remotes 완전히 공유
삭제/관리 | 수동으로 정리해야 함 | git worktree remove로 안전하게 제거 가능


### ⚙️ 2. 실제 예시 비교

❌ git clone 방식
```bash
git clone https://github.com/user/project.git project-main
git clone https://github.com/user/project.git project-feature
```
- 두 폴더 모두 .git 폴더 포함
- 전체 Git 히스토리를 2번 저장 → 용량 2배
- 원격에서 fetch 필요 → 느림
- 설정이 각각 다를 수 있음 (.git/config가 각자 다름)
