# 1부. 전체 구조

코드를 읽기 전에, Claude Code가 어떤 시스템인지 큰 그림을 먼저 봅니다.

---

## Claude Code는 무엇인가

터미널에서 `claude`를 실행하면 Claude Code가 시작됩니다. 표면적으로는 대화형 CLI입니다. 내부는 UI 레이어, 대화 관리 엔진, 도구 시스템으로 나뉩니다.

```
사용자 입력
    │
    ▼
┌─────────────────────────────────────────┐
│              Claude Code                 │
│                                         │
│  ┌──────────┐    ┌─────────────────┐   │
│  │   UI     │    │  QueryEngine    │   │
│  │  (React  │◄──►│  (LLM 대화 관리)│   │
│  │   + Ink) │    └────────┬────────┘   │
│  └──────────┘             │            │
│                           ▼            │
│                   ┌───────────────┐    │
│                   │  Tools        │    │
│                   │  Bash, Read,  │    │
│                   │  Edit, Agent  │    │
│                   └───────────────┘    │
└─────────────────────────────────────────┘
    │
    ▼
Anthropic API (Claude 모델)
```

- **UI**: React + Ink로 만든 터미널 렌더러입니다. 웹 브라우저 없이 터미널에서 컴포넌트를 렌더링합니다.
- **QueryEngine**: LLM과의 대화를 관리합니다. 메시지 히스토리, 스트리밍, 도구 실행 루프가 여기 있습니다.
- **Tools**: LLM이 실제로 "행동"하는 수단입니다. 파일 읽기, bash 실행, 에이전트 생성 등 기본 도구와 조건부 도구를 합쳐 수십 개가 있습니다.

---

## 디렉토리 구조

```
src/
├── main.tsx              # 진입점. Commander.js CLI 파싱부터 시작
├── QueryEngine.ts        # LLM 대화 루프의 핵심
├── Tool.ts               # 모든 도구가 구현하는 인터페이스
├── tools/                # 도구 구현 (기본 도구 + 조건부 도구)
│   ├── BashTool/
│   ├── FileReadTool/
│   ├── FileEditTool/
│   └── AgentTool/        # 멀티에이전트 (다른 Claude 인스턴스 생성)
├── constants/
│   └── prompts.ts        # 시스템 프롬프트 조립
├── context.ts            # git 상태, CLAUDE.md 주입
├── utils/
│   ├── thinking.ts       # Extended Thinking 설정
│   └── permissions/      # 권한 시스템
├── coordinator/          # 멀티에이전트 코디네이터 모드
├── services/
│   ├── mcp/              # MCP 서버 연결
│   └── analytics/        # 텔레메트리
└── buddy/                # 타마고치 동반자 (숨겨진 기능)
```

---

## 이 1부에서 다루는 것

- [요청 하나를 따라가면](./request-flow.md): 사용자가 "버그 고쳐줘"라고 입력했을 때 내부에서 무슨 일이 일어나는지 처음부터 끝까지 봅니다.
- [에이전틱 루프](./agentic-loop.md): Claude Code가 에이전트로서 어떻게 동작하는지. 생각과 행동이 어떻게 나뉘고, 반복 구조가 코드에서 어떻게 구현되는지 봅니다.

이 흐름을 이해하면, 이후 각 챕터가 전체 그림의 어느 부분을 설명하는지 명확해집니다.
