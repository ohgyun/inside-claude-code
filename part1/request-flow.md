# 요청 하나를 따라가면

사용자가 "버그 고쳐줘"라고 입력했을 때 내부에서 무슨 일이 일어나는지, 처음부터 끝까지 따라가 봅니다.

---

## 전체 흐름 개요

```
사용자 입력: "버그 고쳐줘"
    │
    ▼
[1] main.tsx — CLI 파싱, 환경 초기화
    │
    ▼
[2] QueryEngine.submitMessage() — 메시지 준비
    │
    ▼
[3] fetchSystemPromptParts() — 시스템 프롬프트 조립
    │
    ▼
[4] Anthropic API 호출 (스트리밍)
    │
    ├─ thinking 블록 → UI에 표시
    ├─ text 블록 → UI에 표시
    └─ tool_use 블록 → 도구 실행 루프
           │
           ▼
[5] 도구 실행 (Read, Edit, Bash 등)
    │
    ▼
[6] 결과를 히스토리에 추가 → API 재호출
    │
    ▼
[7] 최종 응답 → 사용자에게 표시
```

---

## [1] main.tsx — 진입점

`src/main.tsx`는 파일 하나치고는 꽤 큰 파일입니다. 시작부터 예상과 다릅니다.

```typescript
// src/main.tsx (발췌)

// 파일 맨 위에서 import보다 먼저 실행되는 사이드 이펙트
profileCheckpoint('start')       // 성능 측정 시작
startMdmRawRead()                 // macOS MDM 정책 읽기 (관리형 환경)
startKeychainPrefetch()           // 인증 토큰을 keychain에서 미리 읽어오기

// 그 다음에 import
import { Command } from 'commander'
import { QueryEngine } from './QueryEngine'
// ...
```

**왜 import 전에 실행하는가?** `startKeychainPrefetch()`는 비동기 작업입니다. 나중에 API 키가 필요할 때 이미 준비되어 있도록 미리 시작합니다. 사용자가 첫 메시지를 타이핑하는 시간 동안 백그라운드에서 완료됩니다.

CLI 파싱 이후, 대화형 모드라면 React + Ink로 만든 UI가 시작됩니다.

```typescript
// src/main.tsx (발췌)

// 대화형 UI 시작
render(<App queryEngine={engine} />, { stdout: process.stdout })
```

Ink는 터미널을 React DOM처럼 다룹니다. 브라우저 없이 터미널에서 컴포넌트를 렌더링합니다.

---

## [2] QueryEngine.submitMessage() — 메시지 준비

사용자가 Enter를 누르면 `QueryEngine.submitMessage()`가 호출됩니다.

```typescript
// src/QueryEngine.ts (단순화)

class QueryEngine {
  private messages: Message[] = []

  async submitMessage(userInput: string) {
    // 1. 사용자 메시지를 히스토리에 추가
    this.messages.push({
      role: 'user',
      content: userInput,
    })

    // 2. 첨부 파일 처리 (ultrathink, date_change 등)
    const attachments = getAttachmentsForMessage(userInput)
    if (attachments.length > 0) {
      this.messages.push(...convertAttachmentsToMessages(attachments))
    }

    // 3. 쿼리 실행 (AsyncGenerator)
    for await (const event of this.query()) {
      this.handleEvent(event)
    }
  }
}
```

`ultrathink`라는 단어가 입력에 있으면 이 단계에서 특수 처리됩니다.

```typescript
// src/QueryEngine.ts (단순화)

// ultrathink 감지
if (/\bultrathink\b/i.test(userInput)) {
  // "reasoning effort level: high" 지시를 user 메시지로 주입
  messages.push({
    role: 'user',
    content: 'The user has requested reasoning effort level: high. Apply this to the current turn.',
  })
}
```

---

## [3] fetchSystemPromptParts() — 시스템 프롬프트 조립

API를 호출하기 전에, 시스템 프롬프트를 조립합니다.

```typescript
// src/QueryEngine.ts (단순화)

async function fetchSystemPromptParts() {
  // 시스템 프롬프트 (정적 + 동적 섹션)
  const systemPrompt = await getMainSystemPrompt()  // prompts.ts

  // 컨텍스트 주입 (git 상태, CLAUDE.md, 날짜)
  const systemContext = await getSystemContext()  // context.ts
  const userContext = await getUserContext()       // claudemd.ts

  return { systemPrompt, systemContext, userContext }
}
```

이 단계에서 세 가지가 조립됩니다:

1. **시스템 프롬프트** (`prompts.ts`): LLM이 어떻게 행동해야 하는지 정의한 규칙들
2. **시스템 컨텍스트** (`context.ts`): 현재 git 상태, OS 정보
3. **사용자 컨텍스트** (`claudemd.ts`): CLAUDE.md 내용, 오늘 날짜

`getSystemContext()`와 `getUserContext()` 모두 `memoize`로 감싸져 있습니다. 세션 중 처음 한 번만 계산하고 이후에는 캐시를 사용합니다.

2부, 3부, 4부에서 이 세 가지를 각각 자세히 봅니다.

---

## [4] Anthropic API 호출

```typescript
// src/services/api/claude.ts (단순화)

const response = await anthropic.messages.stream({
  model: 'claude-opus-4-6',
  max_tokens: 32000,

  // thinking 설정 (Claude 4.6 이상: adaptive 모드)
  thinking: { type: 'adaptive' },

  // 시스템 프롬프트
  system: [
    { type: 'text', text: systemPrompt, cache_control: { type: 'ephemeral' } },
    // SYSTEM_PROMPT_DYNAMIC_BOUNDARY (캐시 경계)
    { type: 'text', text: dynamicSections },
  ],

  // 대화 히스토리 (시스템 컨텍스트 포함)
  messages: [
    // 컨텍스트는 첫 메시지 앞에 주입됨
    { role: 'user', content: systemContext + userContext },
    { role: 'assistant', content: '...' },  // 이전 대화
    { role: 'user', content: '버그 고쳐줘' },
  ],

  // 도구 목록
  tools: tools.map(t => t.toAPISchema()),
  betas: ['interleaved-thinking-2025-05-14'],  // 도구 실행 중에도 thinking
})
```

`anthropic.messages.stream()`은 응답을 한 번에 받지 않고 조각(chunk) 단위로 수신합니다. 이것이 스트리밍입니다. LLM이 토큰을 생성하는 즉시 네트워크로 전달되기 때문에, 전체 응답이 완성될 때까지 기다리지 않고 사용자에게 바로 표시할 수 있습니다. Claude Code가 타이핑하듯 텍스트를 출력하는 이유입니다.

스트림에서 오는 이벤트 유형은 여러 가지입니다. 다음 단계에서 각 유형을 처리합니다.

---

## [5] 도구 실행 루프

LLM이 도구를 쓰기로 결정하면 `tool_use` 이벤트가 옵니다. `query()` 메서드는 AsyncGenerator로 구현되어 있습니다.

AsyncGenerator는 함수가 값을 하나씩 내보낼(yield) 수 있는 구조입니다. 일반 함수가 `return`으로 한 번만 값을 반환하는 것과 달리, AsyncGenerator는 `yield`로 여러 번 값을 내보내면서 중간에 비동기 작업도 처리할 수 있습니다. 스트림처럼 계속 들어오는 이벤트를 처리하기에 적합합니다.

`query()`가 AsyncGenerator인 이유가 여기 있습니다. 텍스트 토큰이 오면 즉시 `yield`로 UI에 넘기고, 도구 실행이 필요하면 실행한 뒤 그 결과도 `yield`로 넘깁니다. LLM 재호출이 필요하면 `yield*`로 재귀적으로 위임합니다. 이 모든 과정이 하나의 `for await` 루프로 연결됩니다.

```typescript
// src/services/api/claude.ts (단순화)

async function* query() {
  // ...
  for await (const event of response) {
    if (event.type === 'content_block_delta' && event.delta.type === 'text_delta') {
      // 텍스트 토큰: UI에 즉시 표시
      yield { type: 'text', text: event.delta.text }
    }

    if (event.type === 'content_block_start' && event.content_block.type === 'thinking') {
      // thinking 블록 시작: 내부 사고 (사용자에게 별도 표시)
      yield { type: 'thinking', thinking: '' }
    }

    if (event.type === 'content_block_start' && event.content_block.type === 'tool_use') {
      // 도구 호출: 실행 후 결과를 히스토리에 추가
      const toolResult = await executeTool(event.content_block)
      yield { type: 'tool_result', result: toolResult }
    }
  }
}
```

`for await (const event of this.query())`로 이 제너레이터를 소비하는 `submitMessage()`는 이벤트 유형을 신경 쓰지 않습니다. `yield`된 이벤트를 받아 UI에 넘기면 됩니다.

예를 들어 LLM이 "login.ts를 먼저 읽겠다"고 결정하면 이런 순서로 이벤트가 흐릅니다:

```
[thinking: 버그를 고치려면 먼저 코드를 읽어야 한다]
→ tool_use: Read({ file_path: 'src/auth/login.ts' })
[thinking: 이 코드에서 null 체크가 빠져 있다]
→ tool_use: Edit({ file_path: 'src/auth/login.ts', old_string: '...', new_string: '...' })
[thinking: 수정했다. 테스트를 돌려보자]
→ tool_use: Bash({ command: 'npm test src/auth' })
[thinking: 테스트 통과. 완료]
→ text: "login.ts의 null 체크 누락을 수정했습니다..."
```

각 도구 실행 전에 권한 확인이 일어납니다.

```typescript
// src/services/api/claude.ts (단순화)

async function executeTool(toolCall: ToolUseBlock) {
  const tool = findTool(toolCall.name)

  // 권한 확인 (5단계 계층)
  const permission = await canUseTool(tool, toolCall.input, context)
  if (permission.behavior === 'deny') {
    return { error: 'Permission denied' }
  }
  if (permission.behavior === 'ask') {
    // 사용자에게 물어봄 (터미널 UI 표시)
    const decision = await promptUser(tool.name, toolCall.input)
    if (decision === 'deny') return { error: 'User denied' }
  }

  // 실제 도구 실행
  return await tool.call(toolCall.input, context, canUseTool, parentMessage)
}
```

---

## [6] 결과를 히스토리에 추가 → 재호출

도구 결과를 히스토리에 추가하고 LLM을 다시 호출합니다.

```typescript
// src/services/api/claude.ts (단순화)

// 도구 결과를 히스토리에 추가
messages.push({
  role: 'assistant',
  content: [{ type: 'tool_use', id: toolCall.id, name: toolCall.name, input: toolCall.input }],
})
messages.push({
  role: 'user',
  content: [{ type: 'tool_result', tool_use_id: toolCall.id, content: toolResult }],
})

// LLM 재호출 (같은 흐름 반복)
yield* this.query()
```

이 루프는 LLM이 더 이상 도구를 쓰지 않을 때까지 반복됩니다. 그런데 LLM이 도구를 무한히 호출하면 어떻게 될까요?

```typescript
// src/QueryEngine.ts (발췌)

// maxTurns는 호출 시 선택적으로 전달되는 값이다.
// 도달하면 루프를 종료해서 무한 실행을 방지한다.
if (turnCount >= maxTurns) {
  yield {
    type: 'system',
    message: 'Max turns reached. Stopping to prevent infinite loops.',
  }
  return
}
```

`maxTurns` 제한이 있습니다. 각 호출 컨텍스트에서 설정하며, 초과하면 루프를 강제 종료합니다. LLM이 의도치 않게 같은 도구를 반복 호출하거나 무한 루프에 빠지는 상황을 막는 안전장치입니다. 최종 텍스트 응답이 나오면 정상 종료됩니다.

---

## [7] 최종 응답

모든 도구 실행이 완료되고 LLM이 텍스트 응답을 생성하면, UI에 표시됩니다.

```
$ claude

> 버그 고쳐줘

  ⠸ login.ts 읽는 중...
  ⠸ login.ts 수정 중...
  ⠸ npm test src/auth 실행 중...

  login.ts의 null 체크 누락을 수정했습니다.

  수정 내용:
  - `user?.id`로 변경 (optional chaining)
  - null일 때 401 응답 반환 추가

  npm test 실행 결과: 3 tests passed ✓
```

---

## 에러가 생겼을 때

LLM이 응답했는데 컨텍스트가 너무 길거나, 출력 토큰 제한을 초과하거나, 이미지 크기 문제가 발생하면 어떻게 될까요?

Claude Code는 이런 에러를 즉시 사용자에게 노출하지 않습니다. 에러를 잠시 보류(withhold)하고 자동 복구를 먼저 시도합니다.

```typescript
// src/query.ts (단순화)

let withheld = false

// 특정 에러 유형은 즉시 전달하지 않는다
if (isContextTooLong(message))   withheld = true
if (isMaxOutputTokens(message))  withheld = true
if (isMediaSizeError(message))   withheld = true

if (!withheld) {
  yield message  // SDK와 UI에 전달
}

// 에러가 보류됐다면 복구 시도
```

보류된 에러에 대해 4단계로 복구를 시도합니다.

```
1단계: Collapse drain
       → 컨텍스트에서 불필요한 부분을 제거해 크기를 줄임

2단계: Reactive compact
       → 전체 대화를 요약해 컴팩션

3단계: max_tokens 상한 올리기
       → 출력 토큰 한도를 에스컬레이션

4단계: 회차 분할
       → 작업을 더 작은 단위로 나눠 재시도

→ 4단계 모두 실패 시에만 에러를 사용자에게 노출
```

이 메커니즘 덕분에 사용자는 대부분의 컨텍스트 초과 상황에서 에러 메시지를 보지 않습니다. Claude Code가 내부적으로 처리하고 작업을 이어갑니다.

---

## Stop Hook — 응답 품질 자동 보정

도구 실행이 끝나고 LLM이 최종 텍스트를 생성한 뒤, 사용자가 설정한 Stop Hook이 실행됩니다.

```typescript
// src/query.ts (단순화)

// 응답 완료 후 stop hook 실행
const stopHookResult = await handleStopHooks(messagesForQuery, assistantMessages, ...)

if (stopHookResult.blockingErrors.length > 0) {
  // hook이 "이 응답은 충분하지 않다"고 판단하면:
  // 보정 메시지를 히스토리에 추가하고 재시도
  messages = [...previous, ...assistantMessages, ...stopHookResult.blockingErrors]
  continue  // 루프 재시작
}
```

Hook이 현재 응답을 검사하고 "기준 미달"이라고 판단하면, 보정 지시를 메시지로 주입해서 LLM에게 재답변을 요청합니다. 사용자가 직접 수정 요청을 하지 않아도 품질 기준을 자동으로 적용할 수 있습니다.

---

## 이 챕터에서 확인한 것

네 가지가 눈에 띕니다.

### API 호출 전 준비가 답변 품질을 결정한다

시스템 프롬프트 + git 상태 + CLAUDE.md + 날짜를 조립하는 단계([3])가 전체 품질을 좌우합니다. "버그 고쳐줘"라는 짧은 메시지에도 LLM은 현재 브랜치, 변경 파일, 프로젝트 규칙을 이미 알고 시작합니다. 2부(행동 원칙), 3부(컨텍스트), 4부(Thinking)는 이 단계를 각각 깊이 봅니다.

### 도구 실행은 LLM이 "결정"하고 시스템이 "실행"한다

LLM은 어떤 도구를 쓸지만 결정합니다. 실제 파일 읽기, 쓰기, bash 실행은 QueryEngine이 담당합니다. LLM과 파일시스템 사이에 권한 시스템이 중개합니다.

### AsyncGenerator가 이 복잡한 흐름을 하나로 연결한다

텍스트 토큰 → 도구 실행 → LLM 재호출 → 텍스트 토큰... 이 루프를 `yield`와 `yield*`로 표현합니다. 소비 측(UI)은 단순히 `for await`로 이벤트를 받습니다. 스트리밍, 도구 실행, 재귀적 재호출이라는 세 가지 복잡한 동작이 하나의 인터페이스로 통일됩니다.

### 에러는 숨기고, 복구는 먼저 시도한다

컨텍스트 초과나 토큰 한도 같은 에러를 즉시 노출하지 않고 4단계 자동 복구를 먼저 시도합니다. 사용자가 인식하지 못하는 사이에 많은 문제가 처리됩니다.
