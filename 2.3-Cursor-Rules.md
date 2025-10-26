# Cursor 규칙·명령·무시 파일 구조 가이드

## 폴더 구조 예시

```

your-project/
├── .cursor/
│   ├── rules/                 # 프로젝트 전용 규칙 파일들이 위치하는 폴더
│   │   ├── <rule-1>.mdc
│   │   ├── <rule-2>.mdc
│   │   └── …
│   └── commands/              # 커스텀 명령(command) 파일들을 저장하는 폴더
│       ├── <command-1>.md
│       ├── <command-2>.md
│       └── …
├── .cursorignore              # AI 분석 또는 인덱싱에서 제외할 파일/디렉터리를 지정하는 구성 파일
├── .cursorindexingignore      # 인덱싱만 제외할 파일/디렉터리 지정(선택적)
├── .cursorrules               # 레거시 방식의 단일 규칙 파일(현재는 권장 방식 아님)
└── … 기타 프로젝트 파일 …

```

## 각 폴더/파일의 역할

### **`.cursor/rules/`**  
프로젝트 내에서 **실제 적용되는 규칙(rules)** 파일들이 위치하는 디렉터리입니다. 규칙 파일은 `.mdc` 확장자를 사용하며, 메타데이터(metadata)와 본문(content)을 포함합니다. :contentReference[oaicite:1]{index=1}  
- 규칙 파일은 여러 형태로 적용될 수 있습니다 (`Always`, `Auto Attached`, `Agent Requested`, `Manual`). :contentReference[oaicite:2]{index=2}  
- 하위 디렉터리에서도 `…/.cursor/rules/` 구조로 규칙을 나누어 둘 수 있어, 모노레포 등 복잡한 구조에서 유용합니다. :contentReference[oaicite:3]{index=3}  

### **`.cursor/commands/`**  
AI 에이전트나 챗에서 사용할 **사용자 정의 명령(command)** 파일들을 저장하는 폴더입니다. 예컨대 특정 작업 흐름을 실행하게 하는 정의 파일 등이 이 위치에 둘 수 있습니다. (문서 내 상세 확장은 적지만 명시 존재) :contentReference[oaicite:4]{index=4}  

### **`.cursorignore`**  
프로젝트 레벨에서 Cursor가 코드베이스를 분석하거나 컨텍스트를 구성할 때 **무시할 파일 및 디렉터리**를 지정하는 구성 파일입니다.  
- 자동 생성 파일이나 빌드 출력물 등을 제외함으로써 분석 노이즈를 줄이고 효율을 높일 수 있습니다.

### **`.cursorindexingignore`**  
위 `.cursorignore`와 유사하지만 특히 **인덱싱 과정**에서만 제외할 파일·디렉터리를 지정할 때 사용하는 선택적 파일입니다.

### **`.cursorrules`**  
예전 방식(레거시)으로 프로젝트 루트에 단일 규칙 파일 하나를 두는 방식입니다. 현재는 `.cursor/rules/` 디렉터리 방식이 권장됩니다. :contentReference[oaicite:6]{index=6}  

---

## ✅ 왜 이 구조가 좋은가?
- 규칙을 파일 단위로 모듈화함으로써 **재사용성**과 **관리 용이성**을 확보할 수 있습니다.  
- 어떤 규칙이 활성화되어 있는지 명확하게 구분할 수 있어 팀원 간 일관된 AI 활용이 가능해집니다.  
- 구조화된 규칙 관리로 인해 AI가 더 정확히 프로젝트 맥락을 이해하고 적절히 반응할 수 있게 됩니다.  
- 파일 시스템을 통한 버전 관리(Git 등)와 함께 사용하면 규칙 변경 내역을 팀과 공유하고 추적하기가 쉬워집니다.

---

> **팁:** 팀에서 사용하는 규칙·명령의 위치와 네이밍 컨벤션을 미리 정해두고, 이 문서를 Wiki 및 README에 고정해 두면 협업 시 혼란이 적습니다.

