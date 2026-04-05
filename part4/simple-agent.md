# 간단한 에이전트 만들기

Claude Code의 핵심 패턴을 따르는 간단한 코딩 에이전트를 직접 만들어봅니다.

---

## 무엇을 만들 것인가

다음 기능을 가진 CLI 에이전트:

1. **시스템 프롬프트**: "하지 말 것" 원칙 포함
2. **컨텍스트 주입**: git 상태 + 오늘 날짜 자동 주입
3. **Extended Thinking**: adaptive 모드 기본 활성화
4. **도구 실행**: 파일 읽기, 파일 쓰기, bash 명령 실행
5. **스트리밍**: 토큰이 나올 때마다 즉시 표시

---

## 구현

### 1. 의존성 설치

```bash
npm init -y
npm install @anthropic-ai/sdk zod
npm install -D typescript @types/node tsx
```

### 2. 시스템 프롬프트

```typescript
// src/prompts.ts

export const SYSTEM_PROMPT = `
You are a coding assistant helping with software engineering tasks.

# Core Principles

## What NOT to do
- Do not modify code you haven't read first.
- Do not add features or refactoring beyond what was explicitly asked.
- Do not add error handling for scenarios that cannot happen.
- Do not create abstractions for one-time operations.
- If an approach fails, diagnose the root cause before trying something different.
- For destructive actions (rm -rf, force push, drop table), always confirm first.

## What TO do
- Read code before suggesting changes.
- Make the minimum change that solves the problem.
- Call independent tools in parallel when possible.
- Lead with the answer, not the reasoning. Be concise.

## Tool Usage
- Use dedicated tools (Read, Edit) instead of running cat/sed via Bash.
- Call independent tools in parallel in a single response.
`.trim()
```

### 3. 컨텍스트 빌더

```typescript
// src/context.ts

import { execSync } from 'child_process'
import fs from 'fs'
import path from 'path'
import os from 'os'

export function buildSessionContext(cwd: string): string {
  const parts: string[] = []

  // 날짜
  parts.push(`Today's date is ${new Date().toISOString().split('T')[0]}.`)

  // 환경 정보
  parts.push([
    `Working directory: ${cwd}`,
    `Platform: ${process.platform}`,
    `Shell: ${process.env.SHELL ?? 'unknown'}`,
  ].join('\n'))

  // git 상태
  try {
    const branch = execSync('git --no-optional-locks branch --show-current', {
      cwd, encoding: 'utf-8',
    }).trim()

    const status = execSync('git --no-optional-locks status --short', {
      cwd, encoding: 'utf-8',
    }).trim()

    const log = execSync('git --no-optional-locks log --oneline -5', {
      cwd, encoding: 'utf-8',
    }).trim()

    const mainBranch = execSync(
      'git --no-optional-locks remote show origin | grep "HEAD branch" | cut -d" " -f5',
      { cwd, encoding: 'utf-8' },
    ).trim() || 'main'

    parts.push([
      'Git status (snapshot at session start):',
      `Current branch: ${branch}`,
      `Main branch: ${mainBranch}`,
      `Status:\n${status || '(clean)'}`,
      `Recent commits:\n${log}`,
    ].join('\n'))
  } catch {
    // git 레포가 아니면 무시
  }

  return parts.join('\n\n')
}

export function loadProjectRules(cwd: string): string | null {
  const candidates = [
    path.join(os.homedir(), '.claude', 'CLAUDE.md'),
    path.join(cwd, 'CLAUDE.md'),
    path.join(cwd, '.claude', 'CLAUDE.md'),
  ]

  const contents: string[] = []
  for (const p of candidates) {
    try {
      const content = fs.readFileSync(p, 'utf-8')
      contents.push(content)
    } catch {
      // 파일 없으면 무시
    }
  }

  return contents.length > 0 ? contents.join('\n\n---\n\n') : null
}
```

### 4. 도구 정의

```typescript
// src/tools.ts

import { execSync } from 'child_process'
import fs from 'fs'
import path from 'path'
import { z } from 'zod'

export type Tool = {
  name: string
  description: string
  inputSchema: z.ZodObject<any>
  execute: (input: any) => Promise<string>
}

export const tools: Tool[] = [
  {
    name: 'read_file',
    description: '파일 내용을 읽습니다.',
    inputSchema: z.object({
      file_path: z.string().describe('읽을 파일의 절대 또는 상대 경로'),
      limit: z.number().optional().describe('최대 줄 수'),
    }),
    async execute({ file_path, limit }) {
      try {
        let content = fs.readFileSync(file_path, 'utf-8')
        if (limit) {
          content = content.split('\n').slice(0, limit).join('\n')
        }
        return content
      } catch (e) {
        return `Error: ${e instanceof Error ? e.message : String(e)}`
      }
    },
  },

  {
    name: 'write_file',
    description: '파일에 내용을 씁니다.',
    inputSchema: z.object({
      file_path: z.string().describe('쓸 파일 경로'),
      content: z.string().describe('파일에 쓸 내용'),
    }),
    async execute({ file_path, content }) {
      try {
        fs.mkdirSync(path.dirname(file_path), { recursive: true })
        fs.writeFileSync(file_path, content, 'utf-8')
        return `파일 작성 완료: ${file_path}`
      } catch (e) {
        return `Error: ${e instanceof Error ? e.message : String(e)}`
      }
    },
  },

  {
    // ⚠️ 학습용 구현입니다. 프로덕션에서는 위험 명령어 필터링이 필요합니다.
    name: 'bash',
    description: 'bash 명령을 실행합니다.',
    inputSchema: z.object({
      command: z.string().describe('실행할 bash 명령'),
    }),
    async execute({ command }) {
      try {
        const output = execSync(command, {
          encoding: 'utf-8',
          timeout: 30000,
        })
        return output || '(출력 없음)'
      } catch (e: any) {
        return `Exit code: ${e.status}\n${e.stderr || e.message}`
      }
    },
  },
]

// Anthropic API 형식으로 변환
export function toAPITools() {
  return tools.map(tool => ({
    name: tool.name,
    description: tool.description,
    input_schema: zodToJsonSchema(tool.inputSchema),
  }))
}

// Zod → JSON Schema 변환
// 이 구현은 string, number, boolean, array(string) 타입만 지원합니다.
// ZodEnum, ZodObject, ZodUnion 등은 별도 처리가 필요합니다.
function zodToJsonSchema(schema: z.ZodObject<any>) {
  const shape = schema.shape
  const properties: Record<string, any> = {}
  const required: string[] = []

  for (const [key, value] of Object.entries(shape)) {
    const zodField = value as z.ZodType
    const isOptional = zodField.isOptional()
    const inner = isOptional ? (zodField as z.ZodOptional<any>).unwrap() : zodField

    // Zod 타입에 따라 JSON Schema 타입 결정
    let fieldSchema: Record<string, any>
    if (inner instanceof z.ZodNumber) {
      fieldSchema = { type: 'number' }
    } else if (inner instanceof z.ZodBoolean) {
      fieldSchema = { type: 'boolean' }
    } else if (inner instanceof z.ZodArray) {
      fieldSchema = { type: 'array', items: { type: 'string' } }
    } else {
      fieldSchema = { type: 'string' }
    }

    properties[key] = {
      ...fieldSchema,
      description: (inner as any).description,
    }

    if (!isOptional) {
      required.push(key)
    }
  }

  return { type: 'object', properties, required }
}
```

### 5. 메인 에이전트

```typescript
// src/agent.ts

import Anthropic from '@anthropic-ai/sdk'
import * as readline from 'readline'
import { SYSTEM_PROMPT } from './prompts'
import { buildSessionContext, loadProjectRules } from './context'
import { tools, toAPITools } from './tools'

const anthropic = new Anthropic()
const cwd = process.cwd()

type Message = {
  role: 'user' | 'assistant'
  content: string | Anthropic.ContentBlock[]
}

const messages: Message[] = []
let sessionContextInjected = false

async function query(userMessage: string): Promise<void> {
  // 첫 메시지에 컨텍스트 주입
  if (!sessionContextInjected) {
    const context = buildSessionContext(cwd)
    const projectRules = loadProjectRules(cwd)

    const contextMessage = [
      context,
      projectRules ? `# Project Rules\n\n${projectRules}` : null,
    ].filter(Boolean).join('\n\n')

    messages.push({ role: 'user', content: contextMessage })
    messages.push({ role: 'assistant', content: 'I understand the context. How can I help?' })

    sessionContextInjected = true
  }

  messages.push({ role: 'user', content: userMessage })

  // 동적 시스템 프롬프트 (날짜 등 세션별 정보)
  const dynamicSection = `Today's date is ${new Date().toISOString().split('T')[0]}.`

  let continueLoop = true

  while (continueLoop) {
    const stream = anthropic.messages.stream({
      model: 'claude-sonnet-4-6',
      max_tokens: 16000,
      thinking: { type: 'enabled', budget_tokens: 10000 },
      system: [
        { type: 'text', text: SYSTEM_PROMPT, cache_control: { type: 'ephemeral' } },
        { type: 'text', text: dynamicSection },
      ],
      messages: messages as any,
      tools: toAPITools() as any,
    })

    const toolUses: Array<{ id: string; name: string; input: any }> = []
    let currentText = ''
    let currentThinking = ''
    let isThinking = false

    process.stdout.write('\nClaude: ')

    for await (const event of stream) {
      if (event.type === 'content_block_start') {
        if (event.content_block.type === 'thinking') {
          isThinking = true
          process.stdout.write('\n[thinking...]\n')
        } else if (event.content_block.type === 'text') {
          isThinking = false
        } else if (event.content_block.type === 'tool_use') {
          toolUses.push({
            id: event.content_block.id,
            name: event.content_block.name,
            input: {},
            _jsonBuffer: '',  // 부분 JSON 누적용
          })
        }
      }

      if (event.type === 'content_block_delta') {
        if (event.delta.type === 'thinking_delta') {
          // thinking은 표시하지 않음 (또는 디버그 모드에서만 표시)
        } else if (event.delta.type === 'text_delta') {
          process.stdout.write(event.delta.text)
          currentText += event.delta.text
        } else if (event.delta.type === 'input_json_delta') {
          // 스트리밍으로 오는 부분 JSON을 문자열로 누적
          // (바로 JSON.parse하면 미완성 JSON이라 에러 발생)
          const lastTool = toolUses[toolUses.length - 1]
          if (lastTool) {
            lastTool._jsonBuffer += event.delta.partial_json
          }
        }
      }

      if (event.type === 'content_block_stop') {
        // 블록 완료 시점에 누적된 JSON을 파싱
        const lastTool = toolUses[toolUses.length - 1]
        if (lastTool?._jsonBuffer) {
          try {
            lastTool.input = JSON.parse(lastTool._jsonBuffer)
          } catch {
            // 파싱 실패 시 빈 객체 유지
          }
          delete lastTool._jsonBuffer
        }
      }
    }

    const finalMessage = await stream.finalMessage()

    // assistant 메시지를 히스토리에 추가
    messages.push({
      role: 'assistant',
      content: finalMessage.content,
    })

    // 도구 실행이 필요한 경우
    if (finalMessage.stop_reason === 'tool_use' && toolUses.length > 0) {
      process.stdout.write('\n')

      const toolResults = await Promise.all(
        toolUses.map(async toolUse => {
          const tool = tools.find(t => t.name === toolUse.name)
          if (!tool) {
            return {
              type: 'tool_result' as const,
              tool_use_id: toolUse.id,
              content: `Unknown tool: ${toolUse.name}`,
            }
          }

          process.stdout.write(`\n[${toolUse.name}] `)

          try {
            const result = await tool.execute(toolUse.input)
            process.stdout.write('완료\n')
            return {
              type: 'tool_result' as const,
              tool_use_id: toolUse.id,
              content: result,
            }
          } catch (e) {
            const error = `Error: ${(e as Error).message}`
            process.stdout.write(`에러: ${error}\n`)
            return {
              type: 'tool_result' as const,
              tool_use_id: toolUse.id,
              content: error,
            }
          }
        })
      )

      messages.push({
        role: 'user',
        content: toolResults,
      })

      process.stdout.write('\nClaude: ')
      // 루프 계속
    } else {
      process.stdout.write('\n')
      continueLoop = false
    }
  }
}

// CLI 인터페이스
async function main() {
  console.log('간단한 코딩 에이전트 시작')
  console.log(`작업 디렉토리: ${cwd}`)
  console.log('종료하려면 Ctrl+C 또는 "exit" 입력\n')

  const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout,
  })

  const prompt = () => {
    rl.question('\n사용자: ', async (input) => {
      if (input.trim() === 'exit') {
        rl.close()
        return
      }

      if (input.trim() === '') {
        prompt()
        return
      }

      try {
        await query(input)
      } catch (e) {
        console.error('에러:', (e as Error).message)
      }

      prompt()
    })
  }

  prompt()
}

main()
```

### 6. 실행

```json
// package.json에 추가
{
  "scripts": {
    "agent": "tsx src/agent.ts"
  }
}
```

```bash
# 실행
npm run agent

# 사용 예시
사용자: src/auth/login.ts 파일에 버그가 있어. 확인해줘
Claude: [thinking...]
        [read_file] 완료
        login.ts를 확인했습니다. 87번째 줄에서 null 체크가 누락...
```

---

## 개선 아이디어

이 기본 구현에서 시작해서 점진적으로 개선할 수 있습니다.

```typescript
// 1. 권한 확인 추가
async function confirmAction(action: string): Promise<boolean> {
  return new Promise(resolve => {
    rl.question(`\n⚠️ ${action}\n허용하시겠습니까? (y/n): `, input => {
      resolve(input.toLowerCase() === 'y')
    })
  })
}

// 2. 세션 저장
import fs from 'fs'
function saveSession(messages: Message[]) {
  fs.writeFileSync('.agent-session.jsonl',
    messages.map(m => JSON.stringify(m)).join('\n')
  )
}

// 3. 비용 추적
let totalInputTokens = 0
let totalOutputTokens = 0

function trackCost(usage: { input_tokens: number; output_tokens: number }) {
  totalInputTokens += usage.input_tokens
  totalOutputTokens += usage.output_tokens

  // 단가는 모델마다 다릅니다. Claude Sonnet 4.6 기준 예시 (실제 단가는 Anthropic 가격 페이지 참고)
  const cost = (totalInputTokens / 1e6) * 3.0 + (totalOutputTokens / 1e6) * 15.0
  console.log(`\n비용: $${cost.toFixed(4)} (입력: ${totalInputTokens}, 출력: ${totalOutputTokens})`)
}

// 4. 멀티에이전트 (AgentTool)
// AgentTool을 도구 목록에 추가하면 Claude가
// 스스로 서브에이전트를 생성합니다.
// 실제 구현은 재귀적인 query() 호출로 이루어집니다.
```

---

## Claude Code와의 차이

이 간단한 구현과 실제 Claude Code의 차이:

| 기능 | 이 구현 | Claude Code |
|---|---|---|
| 시스템 프롬프트 | 핵심 원칙 | Claude Code의 전체 시스템 프롬프트 |
| 컨텍스트 | git + 날짜 | git + CLAUDE.md + 날짜 + OS + 모델 정보 |
| Thinking | enabled 모드 | adaptive 모드 (복잡도에 따라 자동 조절) |
| 도구 수 | 3개 | 수십 개 (기본 도구 + 조건부 도구, 환경에 따라 다름) |
| 권한 시스템 | 없음 | 5단계 계층 |
| UI | 텍스트 | React + Ink (터미널 컴포넌트) |
| 멀티에이전트 | 없음 | AgentTool + SendMessage + 팀 시스템 |
| 세션 재개 | 없음 | JSONL 트랜스크립트 |

하지만 핵심 구조는 같습니다. 이 구현을 이해하면 Claude Code의 전체 아키텍처를 이해한 것입니다.
