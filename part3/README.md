# 3부. 설계 패턴

2부가 "왜 더 좋은 답변인가"를 다뤘다면, 3부는 "어떻게 만들었는가"를 다룹니다.

Claude Code에는 40개 이상의 도구가 있습니다. 각각 다른 권한, 다른 안전성 수준, 다른 UI 표시 방식을 가집니다. 이것들을 어떻게 일관되게 관리할까요? LLM의 스트리밍 응답과 도구 실행을 어떻게 하나의 흐름으로 연결할까요? 여러 에이전트가 동시에 작업할 때 어떻게 조율할까요?

이 챕터들이 그 답을 다룹니다.

---

## 이 3부에서 다루는 것

### [Tool System](./tool-system.md)

40개 이상의 도구를 하나의 인터페이스로 통일하는 패턴입니다.

```typescript
type Tool<Input, Output, Progress> = {
  name: string
  inputSchema: ZodObject          // 입력 자동 검증
  checkPermissions(): PermissionResult
  isReadOnly(): boolean
  isDestructive(): boolean
  call(): Promise<ToolResult>
}
```

각 도구가 자신의 권한, 안전성, UI 힌트를 직접 선언합니다. 오케스트레이터(QueryEngine)는 도구의 내부를 몰라도 됩니다. 새 도구를 추가할 때 기존 코드를 건드리지 않아도 되는 구조입니다.

---

### [Permission System](./permission-system.md)

사용자에게 최소한만 묻는 계층적 권한 시스템입니다.

```
입력 검증 → 도구별 권한 로직 → 정책 규칙 → AI 클래시파이어 → 사용자 프롬프트
```

5단계 계층을 통과하면서, 명확한 경우는 자동으로 처리하고 모호한 경우만 사람에게 묻습니다. "항상 허용" / "항상 거부"를 선택하면 규칙으로 저장되어 다음에는 묻지 않습니다.

---

### [Generator와 yield](./generator.md)

AsyncGenerator 문법을 모른다면 이 챕터를 먼저 읽습니다. Streaming 챕터와 request-flow를 이해하는 데 필요한 배경 지식입니다.

---

### [Streaming](./streaming.md)

LLM 스트림과 도구 실행을 AsyncGenerator 하나로 연결하는 패턴입니다.

```typescript
async *query(userMessage: string): AsyncGenerator<SDKMessage> {
  // LLM 스트림을 yield하다가
  // tool_use가 오면 도구를 실행하고
  // 결과를 LLM에 다시 보내서 재귀적으로 yield
}
```

텍스트 토큰, 도구 실행, LLM 재호출, 취소까지 하나의 흐름으로 표현합니다.

---

### [Multi-Agent](./multi-agent.md)

코디네이터/워커 패턴으로 여러 에이전트를 조율하는 방법입니다.

```
코디네이터 → 워커 A (병렬) → 결과 취합
            → 워커 B (병렬)
```

AgentTool로 새 에이전트(워커)를 생성하고, SendMessage로 실행 중인 워커에 메시지를 보냅니다. worktree 격리로 실험적 작업을 메인 브랜치에서 분리합니다.

---

### [Session State](./session-state.md)

전역 상태를 안전하게 관리하는 패턴입니다.

```typescript
// 전역 상태: getter/setter 함수 쌍
let _projectDir = ''
export const getProjectDir = () => _projectDir
export const setProjectDir = (dir: string) => { _projectDir = dir }
```

JSONL 트랜스크립트로 세션을 재개하고, 동시 세션을 등록하여 충돌을 방지합니다.
