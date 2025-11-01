인터페이스
- 코드 중심의 인터페이스 -> Agent 중심의 인터페이서 (gpt 같은...)

Composer 모델
속도가 많이 빠르다고 함...

### Composer (신규 코딩 모델)
- Cursor의 첫 자체 에이전틱(Agentic) 코딩 모델.
- “비슷한 지능의 모델 대비 4배 빠름”, 대부분의 턴을 30초 이내에 처리하도록 최적화.
- 코드베이스 전역 시맨틱 검색 등 강력한 도구로 학습해 대규모 레포에서의 이해/편집 성능을 끌어올렸다고 밝힘.

### 멀티 에이전트 UI

- 한 번의 프롬프트로 최대 8개의 에이전트를 병렬 실행. (채팅 시작할 때 만 가능)
- 각 에이전트는 git worktree 또는 원격 머신을 활용해 서로 다른 격리된 코드베이스 복제본에서 충돌 없이 작업합니다.
- 에이전트/플랜을 사이드바에서 관리하는 새 편집기 레이아웃이 도입되었습니다.

<img width="491" height="470" alt="image" src="https://github.com/user-attachments/assets/1edfae5d-6b9c-4255-bb19-1905280ad920" />


<img width="1508" height="698" alt="image" src="https://github.com/user-attachments/assets/9f76b2b9-689a-4b27-8ab9-5fa5dc76a0c4" />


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


✅ git worktree 방식
```bash
cd project-main
git worktree add ../project-feature feature
```
- .git 폴더는 하나만 존재
- feature 폴더에는 .git 대신 .git **파일(포인터)**만 들어 있음
- 모든 커밋, 브랜치, 원격 정보는 동일하게 공유
- 새로운 브랜치를 바로 쓸 수 있음 (fetch 불필요)

📘 결론
git clone
→ 완전히 독립된 복제본이 필요할 때 (예: 실험용 repo, 외부 협력자용)

git worktree
→ 같은 저장소에서 여러 브랜치를 동시에 다뤄야 할 때
(예: hotfix와 feature를 병렬 작업, 여러 AI 에이전트가 같은 repo 수정)


