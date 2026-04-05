# Tool System

`src/Tool.ts`, `src/tools/`

---

## 핵심 아이디어: 도구를 프로토콜로 만들기

AI 에이전트는 LLM이 "어떤 도구를 쓸지" 결정하고, 시스템이 실제로 실행합니다. 도구가 많아질수록 각 도구의 권한, 안전성, UI 표시 방식을 일관되게 관리하기 어려워집니다.

Claude Code의 해법: **각 도구가 자신에 대한 모든 것을 선언**하게 합니다. 오케스트레이터(QueryEngine)는 도구의 내부를 몰라도 됩니다.

---

## 핵심 인터페이스

```typescript
// src/Tool.ts 에서 발췌/단순화

type PermissionResult =
  | { behavior: 'allow' }
  | { behavior: 'deny'; reason: string }
  | { behavior: 'ask'; prompt: string }   // 사용자에게 물어봄

type Tool<
  Input extends ZodObject = ZodObject,
  Output = unknown,
  Progress = unknown,
> = {
  // ── 기본 정보 ──────────────────────────────────────────
  name: string              // LLM이 이 이름으로 도구를 호출함
  searchHint?: string       // ToolSearch용 키워드 (지연 로딩 도구)

  // ── 스키마 (Zod 기반 자동 검증) ──────────────────────
  inputSchema: Input        // 입력 자동 검증

  // ── 실행 ──────────────────────────────────────────────
  call(
    args: z.infer<Input>,
    context: ToolUseContext,
    canUseTool: CanUseToolFn,
    parentMessage: AssistantMessage,
    onProgress?: (progress: Progress) => void,
  ): Promise<ToolResult<Output>>

  // ── 권한 ──────────────────────────────────────────────
  checkPermissions(
    input: z.infer<Input>,
    context: ToolUseContext,
  ): Promise<PermissionResult>

  // ── 안전성 선언 ───────────────────────────────────────
  isReadOnly(input: z.infer<Input>): boolean       // 읽기 전용?
  isDestructive?(input: z.infer<Input>): boolean   // 되돌릴 수 없는 작업?
  isConcurrencySafe(input: z.infer<Input>): boolean // 병렬 실행 가능?

  // ── UI/UX 힌트 ────────────────────────────────────────
  description(input, options): Promise<string>

  // 검색/읽기 명령인지? → UI에서 결과를 축약해서 표시
  isSearchOrReadCommand?(input): {
    isSearch: boolean
    isRead: boolean
    isList: boolean
  }

  // 사용자가 취소할 때 어떻게 처리?
  interruptBehavior?(): 'cancel' | 'block'

  // ── 성능 ──────────────────────────────────────────────
  maxResultSizeChars: number  // 이 크기 초과 시 디스크에 저장 후 경로 반환
  shouldDefer?: boolean       // true면 초기 로딩에서 제외, ToolSearch로 지연 로딩
  alwaysLoad?: boolean        // true면 항상 프롬프트에 포함
}
```

---

## 실제 구현 예시

### 읽기 전용 도구

```typescript
const ReadFileTool: Tool<typeof inputSchema, string> = {
  name: 'read_file',
  searchHint: 'read file contents open view',

  inputSchema: z.object({
    path: z.string().describe('읽을 파일 경로'),
    limit: z.number().optional().describe('최대 줄 수'),
  }),

  maxResultSizeChars: 100_000,
  shouldDefer: false,

  async call(args, context, canUseTool, parentMessage) {
    const permission = await canUseTool(this, args, context, parentMessage)
    if (permission.behavior !== 'allow') {
      return { data: `Permission denied: ${permission.reason}` }
    }
    const content = await fs.readFile(args.path, 'utf-8')
    return { data: content }
  },

  async checkPermissions(input, context) {
    if (!isPathAllowed(input.path, context.allowedPaths)) {
      return { behavior: 'ask', prompt: `${input.path} 파일을 읽어도 될까요?` }
    }
    return { behavior: 'allow' }
  },

  isReadOnly: () => true,
  isDestructive: () => false,
  isConcurrencySafe: () => true,

  async description(input) {
    return `파일을 읽습니다: ${input.path}`
  },

  isSearchOrReadCommand: () => ({ isSearch: false, isRead: true, isList: false }),
}
```

### 쓰기 도구 (권한 필수)

```typescript
const WriteFileTool: Tool<typeof inputSchema, string> = {
  name: 'write_file',

  inputSchema: z.object({
    path: z.string(),
    content: z.string(),
  }),

  maxResultSizeChars: 1_000,

  async call(args, context, canUseTool, parentMessage, onProgress) {
    const permission = await canUseTool(this, args, context, parentMessage)
    if (permission.behavior !== 'allow') {
      return { data: 'denied' }
    }

    // 진행 상황 보고 (스트리밍 UI에 표시됨)
    onProgress?.({ type: 'started', path: args.path })
    await fs.writeFile(args.path, args.content)
    onProgress?.({ type: 'completed' })

    return { data: `파일 작성 완료: ${args.path}` }
  },

  async checkPermissions(input, context) {
    if (isDangerousPath(input.path)) {
      return {
        behavior: 'ask',
        prompt: `${input.path}에 쓰시겠습니까? 기존 내용이 덮어씌워집니다.`,
      }
    }
    return { behavior: 'allow' }
  },

  isReadOnly: () => false,
  isDestructive: () => true,
  isConcurrencySafe: () => false,

  interruptBehavior: () => 'block', // 쓰는 중에는 취소 불가
}
```

---

## 도구 실행 흐름

```typescript
async function executeTool(
  toolCall: { name: string; input: unknown },
  context: ToolUseContext,
) {
  const tool = tools.find(t => t.name === toolCall.name)
  if (!tool) throw new Error(`Unknown tool: ${toolCall.name}`)

  // 1. 입력 검증 (Zod)
  const parsed = tool.inputSchema.safeParse(toolCall.input)
  if (!parsed.success) {
    return { error: `Invalid input: ${parsed.error.message}` }
  }

  // 2. 안전성 정보 기록
  if (tool.isDestructive?.(parsed.data)) {
    logDestructiveAction(tool.name, parsed.data)
  }

  // 3. 실행
  return await tool.call(parsed.data, context, canUseTool, parentMessage)
}
```

---

## 지연 로딩 (ToolSearch 패턴)

Claude Code에는 46개의 도구가 있습니다. 이 모두를 LLM 프롬프트에 넣으면 토큰이 낭비됩니다.

```
alwaysLoad: true  → 항상 프롬프트에 포함 (자주 쓰는 핵심 도구)
shouldDefer: true → 처음에는 숨김, ToolSearch 도구로 필요할 때 검색
```

```typescript
// ToolSearch 도구: "도구를 찾는 도구"
const ToolSearchTool: Tool = {
  name: 'ToolSearch',
  alwaysLoad: true,  // 항상 사용 가능해야 함

  async call({ query }, context) {
    // searchHint 기반으로 관련 도구를 찾아서 프롬프트에 추가
    const matched = deferredTools.filter(t =>
      t.searchHint?.toLowerCase().includes(query.toLowerCase())
    )
    return { data: matched.map(t => t.name).join(', ') }
  },
}
```

---

## 핵심 교훈 요약

| 원칙 | 나쁜 방법 | Claude Code 방법 |
|---|---|---|
| 권한 관리 | 오케스트레이터가 모든 도구 권한 알고 있음 | 각 도구가 `checkPermissions` 직접 구현 |
| 안전성 | 런타임에 도구 타입 보고 판단 | `isReadOnly`, `isDestructive` 선언적으로 명시 |
| UI 표시 | 도구 결과를 항상 전체 표시 | `isSearchOrReadCommand`로 축약 여부 도구가 결정 |
| 확장성 | 도구 추가 시 오케스트레이터 수정 | 도구 등록만 하면 자동으로 통합 |
| 프롬프트 크기 | 모든 도구 항상 포함 | `shouldDefer`로 필요할 때만 로드 |

**핵심**: 도구를 "프로토콜"로 설계하면, 새 도구를 추가할 때 기존 코드를 건드리지 않아도 됩니다.
