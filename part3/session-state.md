# Session State

`src/bootstrap/state.ts`

---

## 왜 세션 관리가 중요한가

일반 웹 앱과 달리 AI 에이전트는:
- **대화 히스토리**가 다음 LLM 호출에 영향을 줍니다
- **비용**이 실시간으로 발생하고 추적이 필요합니다
- **권한 결정**이 세션 중 동적으로 추가됩니다
- **멀티에이전트**면 여러 에이전트의 수명을 관리해야 합니다
- 세션이 **중단되면 재개**할 수 있어야 합니다

---

## 세션 상태 구조

```typescript
type SessionState = {
  // 기본 정보
  sessionId: string           // UUID
  originalCwd: string         // 시작 시 디렉토리 (변경 불가)
  cwd: string                 // 현재 작업 디렉토리
  projectRoot: string         // git 루트 (CLAUDE.md 탐색 기준)
  mainLoopModel: string

  // 비용 추적
  totalCostUSD: number
  totalAPIDuration: number
  modelUsage: Record<string, ModelUsage>  // 모델별 토큰 사용량

  // 권한
  sessionBypassPermissionsMode: boolean
  allowedPaths: string[]      // 이 세션에서 승인된 경로들

  // 멀티에이전트
  agentColorMap: Map<string, string>  // agentId → 터미널 색상
  sessionCreatedTeams: Set<string>

  // 캐시
  cachedClaudeMdContent: string | null
  invokedSkills: Map<string, unknown>

  // 디버깅
  inMemoryErrorLog: Array<{ error: string; timestamp: Date }>
}
```

---

## 상태 업데이트 패턴 — getter/setter 함수 쌍

Claude Code는 상태를 직접 변경하지 않고 함수를 통해서만 변경합니다.

```typescript
// 상태 저장소 (싱글턴)
let state: SessionState

// 읽기: getter 함수
export function getSessionId(): string { return state.sessionId }
export function getCwd(): string { return state.cwd }
export function getTotalCost(): number { return state.totalCostUSD }

// 쓰기: 전용 함수
export function setCwd(newCwd: string): void {
  state = { ...state, cwd: newCwd }
}

export function addCost(costUSD: number, durationMs: number): void {
  state = {
    ...state,
    totalCostUSD: state.totalCostUSD + costUSD,
    totalAPIDuration: state.totalAPIDuration + durationMs,
  }
}

// 에러 로그: 최대 100개만 유지
export function logError(error: string): void {
  state = {
    ...state,
    inMemoryErrorLog: [
      ...state.inMemoryErrorLog.slice(-99),  // 오래된 것 제거
      { error, timestamp: new Date() },
    ],
  }
}
```

**왜 이렇게 하는가**: 변경 이력 추적, 로깅, 유효성 검사를 한 곳에서 처리할 수 있습니다.

---

## 세션 저장 및 재개

```typescript
// 저장 위치: ~/.claude/projects/{projectHash}/sessions/

// 세션 저장
async function saveSession(state: SessionState, messages: Message[]) {
  const sessionDir = getSessionDir(state.projectRoot)

  // 메타데이터 저장
  await writeJson(`${sessionDir}/${state.sessionId}.json`, {
    sessionId: state.sessionId,
    title: extractTitle(messages),
    cwd: state.cwd,
    model: state.mainLoopModel,
    totalCostUSD: state.totalCostUSD,
    messageCount: messages.length,
    transcriptPath: `${sessionDir}/${state.sessionId}.transcript.jsonl`,
  })

  // 대화 내용 저장 (JSONL 형식: 줄마다 하나의 메시지)
  // → 스트리밍 중에도 줄 단위로 안전하게 쓸 수 있음
  await writeJsonl(`${sessionDir}/${state.sessionId}.transcript.jsonl`, messages)
}

// 세션 재개
async function resumeSession(sessionId: string) {
  const saved = await loadJson(getSessionFilePath(sessionId))
  const messages = await loadJsonl(saved.transcriptPath)

  return { state: { ...saved }, messages }
}
```

---

## 동시 세션 관리

여러 터미널에서 동시에 Claude Code를 실행할 때 충돌을 방지합니다.

```typescript
// 세션 레지스트리
type SessionRegistry = {
  [sessionId: string]: {
    pid: number
    startedAt: string
    cwd: string
  }
}

// 현재 활성 세션 수 확인
async function countConcurrentSessions(): Promise<number> {
  const registry = await loadRegistry()
  let count = 0

  for (const [id, info] of Object.entries(registry)) {
    if (isProcessAlive(info.pid)) {
      count++
    } else {
      delete registry[id]  // 죽은 세션 자동 정리
    }
  }

  await saveRegistry(registry)
  return count
}

// 활용:
const concurrent = await countConcurrentSessions()
if (concurrent > 1) {
  console.warn(`${concurrent}개의 세션이 실행 중입니다. 파일 충돌이 발생할 수 있습니다.`)
}
```

---

## 세션 종료 및 정리

```typescript
async function gracefulShutdown(state: SessionState) {
  await saveSession(state, getCurrentMessages())

  for (const teamName of state.sessionCreatedTeams) {
    await cleanupTeam(teamName)
  }

  await unregisterSession(state.sessionId)

  logEvent('session_ended', {
    duration: Date.now() - sessionStartTime,
    totalCost: state.totalCostUSD,
    messageCount: getCurrentMessages().length,
  })
}

// SIGINT/SIGTERM 모두 처리
process.on('SIGINT', () => gracefulShutdownSync(currentState))
process.on('SIGTERM', () => gracefulShutdownSync(currentState))
```

---

## 핵심 교훈 요약

| 원칙 | 설명 |
|---|---|
| **getter/setter 분리** | 상태를 직접 접근하지 않고 함수를 통해서만 변경 |
| **JSONL 트랜스크립트** | 줄 단위 저장으로 스트리밍 중에도 안전하게 쓸 수 있음 |
| **죽은 세션 자동 정리** | PID 확인으로 좀비 세션 제거 |
| **에러 로그 크기 제한** | 최대 100개만 유지, 메모리 누수 방지 |
| **종료 핸들러** | SIGINT/SIGTERM 모두 처리해서 데이터 유실 방지 |

**핵심**: 세션 상태는 "지금 어디까지 왔는가"의 스냅샷입니다. 언제든 저장하고 복원할 수 있게 설계하면 신뢰할 수 있는 에이전트가 됩니다.
