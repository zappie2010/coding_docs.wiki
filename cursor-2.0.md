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


