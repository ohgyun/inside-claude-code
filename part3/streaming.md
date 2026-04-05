# Streaming

`src/QueryEngine.ts`

---

## 왜 스트리밍이 필요한가

```
스트리밍 없이:  사용자가 30초 기다림 → 갑자기 전체 텍스트 표시
스트리밍 있이:  토큰이 나올 때마다 즉시 표시 → 타이핑하는 것처럼 보임
```

더 중요한 이유: **도구 호출**  
LLM이 도구를 쓰고 싶다고 하면, 중간에 멈추고 도구를 실행한 뒤, 결과를 다시 LLM에 넣어야 합니다. 이 전체 과정이 하나의 스트림으로 이루어집니다.

---

## 핵심: AsyncGenerator 패턴

```typescript
// src/QueryEngine.ts 에서 발췌/단순화

type SDKMessage =
  | { type: 'text'; text: string }
  | { type: 'tool_use'; name: string; input: unknown; id: string }
  | { type: 'tool_result'; tool_use_id: string; content: unknown }
  | { type: 'thinking'; thinking: string }
  | { type: 'usage'; inputTokens: number; outputTokens: number }
  | { type: 'error'; error: Error }

class QueryEngine {
  async *query(
    userMessage: string,
    options?: QueryOptions,
  ): AsyncGenerator<SDKMessage> {

    this.messages.push({ role: 'user', content: userMessage })

    const stream = await anthropic.messages.stream({
      model: 'claude-opus-4-6',
      messages: this.messages,
      tools: this.tools.map(t => t.toAPISchema()),
    })

    for await (const event of stream) {
      if (event.type === 'content_block_delta') {
        yield { type: 'text', text: event.delta.text }
      }

      if (event.type === 'content_block_start' && event.content_block.type === 'tool_use') {
        // 도구 호출 감지: 실행 후 결과를 다시 LLM에 전달
        yield* this.handleToolUse(event.content_block)
      }
    }
  }

  private async *handleToolUse(
    toolCall: { name: string; input: unknown; id: string }
  ): AsyncGenerator<SDKMessage> {

    yield { type: 'tool_use', ...toolCall }

    const tool = this.tools.find(t => t.name === toolCall.name)
    const result = await tool!.call(toolCall.input, this.context, ...)

    yield { type: 'tool_result', tool_use_id: toolCall.id, content: result }

    // 결과를 히스토리에 추가하고 LLM 재호출
    this.messages.push({ role: 'assistant', content: [toolCall] })
    this.messages.push({ role: 'user', content: [{ type: 'tool_result', ... }] })

    // LLM의 다음 응답을 재귀적으로 yield
    yield* this.query('', { isToolResultContinuation: true })
  }
}
```

---

## 소비 측 코드 (UI)

```typescript
async function sendMessage(userInput: string) {
  const engine = new QueryEngine(tools)

  for await (const message of engine.query(userInput)) {
    switch (message.type) {
      case 'text':
        setDisplayText(prev => prev + message.text)  // 실시간으로 이어붙임
        break

      case 'thinking':
        showThinking(message.thinking)  // 내부 사고 과정 (별도 표시)
        break

      case 'tool_use':
        setToolCalls(prev => [...prev, { ...message, status: 'running' }])
        break

      case 'tool_result':
        setToolCalls(prev =>
          prev.map(t =>
            t.id === message.tool_use_id
              ? { ...t, status: 'completed', result: message.content }
              : t
          )
        )
        break

      case 'usage':
        updateCostTracker(message.inputTokens, message.outputTokens)
        break

      case 'error':
        showError(message.error)
        break
    }
  }
}
```

---

## AbortController — 스트리밍 취소

```typescript
class QueryEngine {
  private abortController = new AbortController()

  async *query(userMessage: string): AsyncGenerator<SDKMessage> {
    const stream = await anthropic.messages.stream({
      model: 'claude-opus-4-6',
      messages: this.messages,
      signal: this.abortController.signal,  // AbortController의 signal 전달
    })

    try {
      for await (const event of stream) {
        if (this.abortController.signal.aborted) break
        yield this.processEvent(event)
      }
    } catch (error) {
      if (error.name === 'AbortError') {
        yield { type: 'text', text: '\n[중단됨]' }  // 정상적인 취소
      } else {
        yield { type: 'error', error }
      }
    }
  }

  abort() {
    this.abortController.abort()
    this.abortController = new AbortController()  // 새 요청을 위해 재생성
  }
}
```

---

## 진행 상황 보고 (onProgress)

도구 실행이 오래 걸릴 때 중간 진행 상황을 실시간으로 보여줍니다.

```typescript
type BashProgress = {
  type: 'stdout' | 'stderr'
  chunk: string
}

const BashTool: Tool<..., ..., BashProgress> = {
  async call(args, context, canUseTool, parentMessage, onProgress) {
    const proc = spawn(args.command)

    proc.stdout.on('data', chunk => {
      onProgress?.({ type: 'stdout', chunk: chunk.toString() })
    })

    await proc.done()
    return { data: proc.output }
  },
}
```

---

## 메시지 정규화

Anthropic API는 메시지 순서에 엄격합니다: user → assistant → user → assistant → ...  
연속된 같은 역할의 메시지는 병합해야 합니다.

```typescript
function normalizeMessages(messages: Message[]): Message[] {
  const normalized: Message[] = []

  for (const msg of messages) {
    const last = normalized[normalized.length - 1]

    if (last && last.role === msg.role) {
      // 같은 역할이면 병합
      last.content = [
        ...(Array.isArray(last.content) ? last.content : [last.content]),
        ...(Array.isArray(msg.content) ? msg.content : [msg.content]),
      ]
    } else {
      normalized.push({ ...msg })
    }
  }

  return normalized
}
```

---

## 전체 흐름 한눈에 보기

```
사용자 입력
     │
     ▼
QueryEngine.query()          ← AsyncGenerator 시작
     │
     ▼
anthropic.messages.stream()  ← Anthropic SDK 스트리밍
     │
     ├─ text 이벤트 ──────→ yield { type: 'text' }      → UI 텍스트 업데이트
     │
     ├─ tool_use 이벤트 ──→ yield { type: 'tool_use' }  → UI 도구 실행 중 표시
     │                       │
     │                       ▼
     │                   tool.call()    ← 실제 도구 실행
     │                       │
     │                   onProgress()   → UI 진행 상황 업데이트
     │                       │
     │                       ▼
     │                   yield { type: 'tool_result' }
     │                       │
     │                       ▼
     │                   LLM 재호출 (yield* 재귀)
     │
     ├─ usage 이벤트 ────→ yield { type: 'usage' }     → 비용 추적 업데이트
     │
     └─ 스트림 종료 ──────→ Generator 완료
```

---

## 핵심 교훈 요약

| 패턴 | 이유 |
|---|---|
| **AsyncGenerator** | 스트림과 도구 실행을 하나의 흐름으로 표현 가능 |
| **yield*** | 서브 제너레이터(도구 결과)를 자연스럽게 위임 |
| **AbortController** | 취소 로직을 SDK에 위임, 별도 플래그 관리 불필요 |
| **onProgress 콜백** | 도구 내부 진행 상황을 외부로 노출, 도구와 UI 분리 |
| **메시지 정규화** | API 요구사항을 엔진에서 처리, 호출 측 코드 단순화 |

**핵심**: AsyncGenerator는 "값을 하나씩 만들면서 중간에 다른 작업도 할 수 있는" 구조입니다. LLM 스트리밍 + 도구 실행의 복잡한 루프를 직관적으로 표현할 수 있습니다.
