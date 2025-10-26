아래는 Cline 공식 문서 **“Cline Rules”** 내용을 기반으로 정리한 내용입니다.

---

```markdown
# 🧩 Cline Rules 가이드

> **Cline Rules**는 프로젝트나 팀의 **암묵적 개발 관행을 명시적으로 문서화**하여  
> Cline이 이를 이해하고 자동으로 따를 수 있도록 만드는 시스템입니다.

---

## 📘 1. Cline Rules란?

- **목적**: 팀의 코드 스타일, 보안 정책, 설계 철학 등 **‘어떻게 개발해야 하는가’**를 정의
- **형식**: 사람이 읽을 수 있고, 동시에 **AI 에이전트(Cline)가 이해 가능한 지침**
- **역할**:  
  - 신입 개발자에게 팀 규칙을 빠르게 전달  
  - 코드 자동화 시 AI가 팀 규칙을 준수하도록 도움

---

## 🧭 2. Rules vs Requirements

| 구분 | 설명 | 예시 |
|------|------|------|
| **Rules (규칙)** | “어떻게” 해야 하는가 | - 함수는 단일 책임 원칙(SRP)을 따른다.<br>- API 키는 환경 변수에 저장한다. |
| **Requirements (요구사항)** | “무엇을” 해야 하는가 | - 결제 API를 구현해야 한다.<br>- 이메일 인증 기능을 제공해야 한다. |

> 규칙은 코드 작성 방식, 요구사항은 비즈니스 목표를 다룹니다.  
> Cline은 주로 **Rules**를 해석하고 따릅니다.

---

## 🏗️ 3. 규칙에 포함해야 할 항목

### 🔹 코드 설계 철학
- “가독성을 우선한다.”
- “상속보다 조합(Composition)을 선호한다.”

### 🔹 보안 및 안정성
- DB 쿼리는 반드시 **파라미터화**한다.
- API 키, 비밀번호 등은 **환경 변수**로 관리한다.

### 🔹 문서화 기준
- 각 모듈에 최소 1개의 docstring 작성.
- README.md에는 설치/실행 방법 명시.

### 🔹 코딩 스타일
- 함수명은 `snake_case`, 클래스명은 `PascalCase`.
- 린터(linter) 규칙 외에, 내부 코드리뷰 기준도 명시.

### 🔹 데이터베이스 설계
- 테이블 수정 시 **마이그레이션 스크립트** 필수.
- 외래키는 `fk_<table>_<id>` 형식으로 정의.

### 🔹 외부 서비스 연동
- 외부 API 호출 시 **timeout, retry, rate limit** 정책 명시.
- 에러 발생 시 로깅 수준(`info`, `warn`, `error`) 기준을 문서화.

---

## ⚠️ 4. 규칙 작성 시 주의사항

### 🧩 모호성(Ambiguity)
> ❌ “가능한 한 최적화하라.”  
> ✅ “단위 테스트가 100ms 이상 소요되면 성능을 점검한다.”

→ **명확한 기준**을 숫자나 조건으로 표현하세요.

### ⚔️ 충돌(Conflict)
> 예: “클래스명은 CamelCase” vs “클래스명은 snake_case”

→ 규칙 간 우선순위를 명시하거나, 언어/환경별 예외 규칙을 따로 구분하세요.

---

## 🔄 5. “살아 있는 문서(Living Document)”

- 기술과 팀의 관행은 시간이 지나면서 바뀝니다.  
- 규칙은 **정기적으로 검토 및 업데이트**해야 합니다.
- 변경사항은 PR로 관리하거나 버전 태그를 사용하세요.  

> 💡 Cline은 최신 규칙을 자동으로 반영하므로, 문서가 최신일수록 더 정확히 동작합니다.

---

## 🧰 6. Rule 파일 구조 예시

### 프로젝트 단위 규칙
```

your-project/
├── .clinerules/
│   ├── 01-coding.md
│   ├── 02-documentation.md
│   └── 03-database.md
└── src/

````

### 전역(Global) 규칙 (개인용)
- macOS/Linux: `~/Documents/Cline/Rules`
- Windows: `C:\Users\<username>\Documents\Cline\Rules`

---

## ✍️ 7. 작성 팁

1. **핵심 규칙부터 시작하기**  
   - 보안, 품질, 코드 리뷰 등 영향이 큰 영역 우선.
2. **짧고 명확하게**  
   - 한 문장 안에서 명령형으로 작성 (“~해야 한다”).
3. **팀 합의 반영**  
   - 규칙은 개인의 선호가 아닌 팀의 합의된 원칙.
4. **Cline이 이해할 수 있게 작성**  
   - 구체적, 일관된 문체로 문서화.

---

## 📄 8. 예시: `01-coding.md`

```markdown
# Coding Guidelines

## General
- 모든 함수는 단일 책임 원칙을 따른다.
- 50줄을 초과하는 함수는 리팩토링을 검토한다.

## Naming
- 함수명: snake_case
- 클래스명: PascalCase
- 상수: UPPER_SNAKE_CASE

## Error Handling
- try-except는 최소 범위로 한정한다.
- 예외 발생 시 logger.warning 또는 logger.error 사용.
````

---

## 🧩 참고 문서

* [[Cline 공식 문서 – Cline Rules](https://cline.ghost.io/cline-rules/)](https://cline.ghost.io/cline-rules/)
* [[Cline Docs: Project Rules 구조](https://docs.cline.bot/features/cline-rules)](https://docs.cline.bot/features/cline-rules)
* [[Cline 블로그: Version Controlled & AI Editable Rules](https://cline.bot/blog/clinerules-version-controlled-shareable-and-ai-editable-instructions)](https://cline.bot/blog/clinerules-version-controlled-shareable-and-ai-editable-instructions)

---

> 🔖 **Tip:**
> `.clinerules/` 디렉터리는 **버전 관리(Git)**에 포함시켜
> 팀원 전원이 동일한 규칙을 공유하도록 설정하세요.

```

---

원하신다면 위 Markdown을  
- **Notion / GitHub Wiki / 내부 Confluence용 포맷**  
중 하나로 자동 변환해드릴 수도 있습니다.  
어디에 올릴 계획이신가요?
```