인터페이스
- 코드 중심의 인터페이스 -> Agent 중심의 인터페이서 (gpt 같은...)

Composer 모델
속도가 많이 빠르다고 함...

### Composer (신규 코딩 모델)
- Cursor의 첫 자체 에이전틱(Agentic) 코딩 모델.
- “비슷한 지능의 모델 대비 4배 빠름”, 대부분의 턴을 30초 이내에 처리하도록 최적화.
- 코드베이스 전역 시맨틱 검색 등 강력한 도구로 학습해 대규모 레포에서의 이해/편집 성능을 끌어올렸다고 밝힘.

### Agent UI
- gpt 와 같이 Agent 중심으로 UI 변경 됨
- Review, Multi-Agents 등
- 왼쪽 : Agent 상태 및 작업 목록
- 중앙 : AI Agent Chat
- 오른쪽 : 코드 편집 화면

### Multi-Agents

- 한 번의 프롬프트로 최대 8개의 에이전트를 병렬 실행. (채팅 시작할 때 만 가능)
- 각 에이전트는 git worktree 또는 원격 머신을 활용해 서로 다른 격리된 코드베이스 복제본에서 충돌 없이 작업합니다.
- 에이전트/플랜을 사이드바에서 관리하는 새 편집기 레이아웃이 도입되었습니다.

<img width="491" height="470" alt="image" src="https://github.com/user-attachments/assets/1edfae5d-6b9c-4255-bb19-1905280ad920" />


<img width="1508" height="698" alt="image" src="https://github.com/user-attachments/assets/9f76b2b9-689a-4b27-8ab9-5fa5dc76a0c4" />


C:\Users\jaesub\.cursor\worktrees\browser_mcp
<img width="1467" height="663" alt="image" src="https://github.com/user-attachments/assets/cb953745-922b-451c-a087-52c0b3446b45" />



