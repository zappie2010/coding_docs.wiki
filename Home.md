Welcome to the coding_docs wiki!


### Rule 에 대한 정리
https://github.com/cline/prompts/tree/main/.clinerules

- https://cursor.directory/
- https://github.com/PatrickJS/awesome-cursorrules
- https://cursorrules.org/

### 프롬프트 가이드
https://docs.cline.bot/prompting/prompt-engineering-guide

https://github.com/cline/cline/blob/main/.clinerules/workflows/pr-review.md

### /smol vs /newtask 
https://docs.cline.bot/features/slash-commands/smol


### worktrees



### 모노레포에서 사용시...
https://docs.cline.bot/features/multiroot-workspace
https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces


### Cline Memory Bank
https://docs.cline.bot/prompting/cline-memory-bank

#### 사용 후기
https://www.reddit.com/r/CLine/comments/1izl4wk/cline_and_memorybank_experiences_latest_build_w/?tl=ko

나 기억 저장소 방식은 버리고 clinerules만 쓰고 있어. 기억 저장소는 토큰을 너무 많이 잡아먹고, 매번 작업 시작 전에 읽는 것도 시간 낭비 같아서.
나도 그래. 며칠 동안 메모리 뱅크 썼는데, 매번 메모리 뱅크 읽을 때마다 25센트가 나가더라.

메모리 뱅크는 Cline에게 프로젝트의 속기인 마크다운 파일을 만들고, 참조하고, 유지하도록 지시하는 맞춤형 명령어 세트야.

Cline이 할 일에 집중하고 작업 간의 맥락을 유지하는 데 엄청 도움이 돼. 몇몇 사용자들이 언급했듯이, 이 파일들을 읽는 데 토큰이 무료가 아니기 때문에 Cline이 더 비싸질 수도 있어.
.clinerules는 프로젝트 루트에 만들 수 있는 파일이야. 그 내용은 시스템 프롬프트에 추가돼. .clinerules를 사용하는 이유는 프로젝트별로 적용되기 때문인데, 반면에 맞춤형 명령어는 전역적으로 적용돼서 어떤 프로젝트에서 작업하든 적용될 거야.

아직도 메모리 뱅크 쓰고 있어. 더 복잡한 시스템을 만들 때는 세션 간에 작업 컨텍스트를 유지하는 게 장기적으로 좋다고 생각해.

지금 진행하는 프로젝트에 딱 맞는 내용이야.
작업 흐름이 기억 은행이랑 비슷한 방식으로, 가끔씩, 작업이 끝나면 "clinerules 업데이트"라고 말해서 새로운 학습 내용으로 파일을 갱신해.
예를 들어: "테스트 전략:
unittest.mock 대신 pytest-mock 사용
유닛 테스트와 통합 테스트를 위한 폴더 분리 ... "



아직도 메모리 뱅크 써. 한 번 이상 계획 안 세울 때 제일 잘 돼. 무슨 뜻이냐면:
  메모리 뱅크로 작업에서 한 번 계획 세우기 (상호 작용 없음). 
  작업을 닫고 계획을 아무 데나 가져가기 (예: 구린 직장/학교 계정).
  튼튼한 무언가로 새 작업에 돌아와 메모리 뱅크로 시작하기. 한 번 계획 세우고 행동하기.
API 호출당 메모리 뱅크를 켜고 끄는 옵션이 있으면 돈을 절약할 수 있을 것 같아.

