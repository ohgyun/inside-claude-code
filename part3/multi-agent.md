# Multi-Agent

`src/tools/AgentTool/`, `src/coordinator/`

---

## 핵심 아이디어

하나의 AI로 복잡한 작업을 다 처리하려면 컨텍스트가 터집니다. Claude Code의 해법: 코디네이터가 전체를 조율하고, 워커들이 독립적으로 일합니다.

```
사용자: "이 레포의 모든 테스트를 고쳐줘"
         │
         ▼
┌─────────────────────┐
│     코디네이터       │  ← 계획 수립, 작업 분배, 결과 취합
│  (메인 에이전트)     │
└──────┬──────┬───────┘
       │      │
       ▼      ▼
┌──────────┐ ┌──────────┐
│  워커 A  │ │  워커 B  │  ← 독립적으로 병렬 실행
│ (auth    │ │ (api     │     각자 다른 부분 담당
│  tests)  │ │  tests)  │
└──────────┘ └──────────┘
       │      │
       └──┬───┘
          ▼
   결과 취합 → 사용자에게 보고
```

각 워커는 자기 작업만 알면 됩니다. 컨텍스트 윈도우 문제가 없습니다.

---

## AgentTool — 워커 스폰 인터페이스

LLM이 이 도구를 호출해서 새 에이전트(워커)를 만듭니다.

```typescript
type AgentToolInput = {
  description: string    // 워커가 할 일 한 줄 요약 (UI 표시용)
  prompt: string         // 워커에게 전달할 상세 지시사항

  subagent_type?: string       // 'general-purpose' | 'Explore' | 'Plan' | ...
  name?: string                // SendMessage(to: name)으로 나중에 메시지 전송 가능
  mode?: 'plan' | 'default' | 'auto' | 'bypassPermissions'
  cwd?: string                 // 워커의 작업 디렉토리

  run_in_background?: boolean  // true면 완료를 기다리지 않음
  isolation?: 'worktree'       // git worktree 격리 환경에서 실행
}
```

---

## 사용 예시

### 1. 동기 워커 (완료까지 대기)

```typescript
const result = await AgentTool.call({
  description: "auth 모듈 테스트 수정",
  prompt: `
    src/auth/ 디렉토리의 실패하는 테스트를 모두 수정하세요.
    
    규칙:
    - 기존 테스트 로직 변경 금지
    - 타입 에러만 수정
    - 완료 후 npm test 실행해서 확인
    
    완료되면 수정한 파일 목록을 반환하세요.
  `,
  subagent_type: 'general-purpose',
})

// result.status === 'completed'
// result.result === "수정 완료: auth.test.ts, auth.spec.ts"
```

### 2. 병렬 실행 (백그라운드)

```typescript
const [workerA, workerB] = await Promise.all([
  AgentTool.call({
    description: "auth 테스트 수정",
    prompt: "src/auth/ 테스트 수정...",
    name: "auth-worker",
    run_in_background: true,
  }),
  AgentTool.call({
    description: "api 테스트 수정",
    prompt: "src/api/ 테스트 수정...",
    name: "api-worker",
    run_in_background: true,
  }),
])

// 나중에 완료 알림이 <task-notification> XML로 도착:
// <task-notification>
//   <task-id>agent-123</task-id>
//   <result>수정 완료: auth.test.ts</result>
// </task-notification>
```

### 3. worktree 격리 (독립적인 git 환경)

```typescript
const result = await AgentTool.call({
  description: "실험적 리팩토링",
  prompt: "BashTool을 새 아키텍처로 리팩토링하세요...",
  isolation: 'worktree',
  // 워커 작업이 끝나면 worktree는 자동 정리됨 (변경 없으면)
  // 변경 있으면 worktree 경로와 브랜치를 반환
})
```

---

## SendMessage — 실행 중인 워커에 메시지 전송

```typescript
// 백그라운드로 실행 중인 워커에 추가 지시
await SendMessageTool.call({
  to: "auth-worker",   // AgentTool에서 지정한 name
  message: "타입스크립트 에러도 같이 수정해주세요",
})
```

---

## 스크래치패드 — 워커 간 공유 상태

여러 워커가 서로 협조할 때 공유 파일 시스템을 사용합니다.

```
/tmp/.claude/scratchpad/{team-name}/
├── state.json        # 공유 상태 (어떤 파일이 처리 중인지)
├── progress.md       # 진행 상황
└── results/
    ├── auth.json     # 워커 A 결과
    └── api.json      # 워커 B 결과
```

```typescript
// 워커 A: 파일 처리 시작 전 상태 기록
await writeJson('/tmp/.claude/scratchpad/my-team/state.json', {
  processing: ['auth.test.ts'],
  completed: [],
})

// 워커 B: 충돌 방지를 위해 상태 확인 후 작업
const state = await readJson('/tmp/.claude/scratchpad/my-team/state.json')
const available = allFiles.filter(f => !state.processing.includes(f))
```

---

## 에이전트 타입 (subagent_type)

```typescript
type SubagentType =
  | 'general-purpose'   // 일반 작업
  | 'Explore'           // 코드베이스 탐색 전문
  | 'Plan'              // 아키텍처/계획 수립 전문
  | 'claude-code-guide' // Claude Code 관련 질문 전문
```

커스텀 에이전트도 정의 가능합니다(`.claude/agents/` 디렉토리). 각 에이전트는 다른 시스템 프롬프트, 허용 도구 목록을 가집니다.

---

## 워커 격리 수준 비교

| 격리 없음 | `cwd` 설정 | `isolation: 'worktree'` |
|---|---|---|
| 메인과 같은 디렉토리 | 다른 디렉토리에서 작업 | 별도 git worktree |
| 파일 충돌 가능 | 디렉토리 충돌 줄어듦 | 완전 격리 |
| 빠름 | 보통 | 느림 (worktree 생성) |
| 실험적 작업에 위험 | 중간 | 실험에 안전 |

---

## 핵심 교훈 요약

| 원칙 | 설명 |
|---|---|
| **역할 분리** | 코디네이터는 계획/조율만, 워커는 실행만 |
| **병렬 우선** | 의존성 없는 작업은 항상 병렬로 |
| **공유 상태 최소화** | 스크래치패드로만 통신, LLM 컨텍스트 오염 방지 |
| **비동기 결과** | task-notification XML로 완료 보고 |
| **격리 선택** | 실험적 작업은 worktree, 안정적 작업은 바로 실행 |

**핵심**: 멀티에이전트는 컨텍스트 윈도우 한계를 극복하는 가장 실용적인 방법입니다. 코디네이터/워커 패턴을 쓰면 복잡한 대규모 작업을 안전하게 처리할 수 있습니다.
