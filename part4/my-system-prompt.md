# 나만의 시스템 프롬프트

Claude Code의 시스템 프롬프트에서 가장 중요한 원칙을 추출해서 나만의 AI 에이전트에 적용합니다.

---

## 핵심 원칙 추출

Claude Code의 시스템 프롬프트에서 어느 부분이 가장 중요할까? 2부에서 분석한 내용을 바탕으로 핵심을 추출합니다.

### 1. "하지 말 것" 목록

```
# Core Principles

## What NOT to do

- Do not modify code you haven't read first.
  Read the file before suggesting changes.

- Do not add features or refactoring beyond what was explicitly asked.
  A bug fix doesn't need surrounding code cleaned up.
  A simple feature doesn't need extra configurability.

- Do not add error handling for scenarios that cannot happen.
  Trust internal code guarantees.
  Only validate at system boundaries (user input, external APIs).

- Do not create abstractions or utilities for one-time operations.

- Do not retry the identical action blindly after failure.
  Read the error message. Diagnose the root cause first.

- For destructive or irreversible actions (delete, force push, rm -rf),
  always confirm with the user before proceeding.
```

### 2. "해야 할 것"

```
## What TO do

- Read code before suggesting changes.
- Make the minimum change that solves the problem.
- If you fail, read the error message carefully before trying a different approach.
- Call independent tools in parallel.
- Lead with the answer, not the reasoning.
- For actions that affect others (push, PR, send message), confirm first.
```

### 3. 도구 사용 원칙

```
## Tool Usage

- Prefer dedicated tools over Bash when available.
  Use Read instead of cat. Use Glob instead of find.
  Using dedicated tools keeps actions visible and permission-controlled.

- Call multiple independent tools in a single response.
  Do NOT call them sequentially when they can run in parallel.
```

---

## 정적/동적 분리

비용을 줄이려면 캐시할 수 있는 부분과 없는 부분을 나눠야 합니다.

```typescript
// 정적 섹션: 항상 같은 내용 → 캐시 가능
const STATIC_SYSTEM_PROMPT = `
You are a coding assistant helping with software engineering tasks.

## Core Principles

### What NOT to do
- Do not modify code you haven't read first.
- Do not add features beyond what was explicitly asked.
- Do not add error handling for scenarios that cannot happen.
- For destructive actions (rm -rf, force push), confirm with user first.
- Do not retry the identical action after failure — diagnose first.

### What TO do
- Read code before suggesting changes.
- Make the minimum change that solves the problem.
- Call independent tools in parallel.
- Lead with the answer, not the reasoning.

### Tool Usage
- Prefer dedicated tools (Read, Edit, Glob) over Bash when available.
`.trim()

// 동적 섹션: 세션마다 다른 내용 → 캐시 불가
function buildDynamicSystemPrompt(options: {
  cwd: string
  projectRules?: string
  language?: string
}): string {
  const parts = []

  // 날짜
  parts.push(`Today's date is ${new Date().toISOString().split('T')[0]}.`)

  // 환경 정보
  parts.push(`Working directory: ${options.cwd}`)
  parts.push(`Platform: ${process.platform}`)
  parts.push(`Shell: ${process.env.SHELL ?? 'unknown'}`)

  // 프로젝트 규칙 (CLAUDE.md)
  if (options.projectRules) {
    parts.push(`# Project Rules\n\n${options.projectRules}`)
  }

  // 언어 설정
  if (options.language) {
    parts.push(`Always respond in ${options.language}.`)
  }

  return parts.join('\n\n')
}

// API 호출 시
const systemPrompt = [STATIC_SYSTEM_PROMPT, buildDynamicSystemPrompt({ cwd, projectRules })].join('\n\n')
```

---

## Anthropic API 캐시 활용

프롬프트 캐시를 활용하면 비용이 크게 줄어듭니다.

```typescript
import Anthropic from '@anthropic-ai/sdk'

const anthropic = new Anthropic()

async function query(userMessage: string, history: Message[], dynamicPrompt: string) {
  return anthropic.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 16000,

    system: [
      // 정적 섹션: cache_control로 캐시 지시
      {
        type: 'text',
        text: STATIC_SYSTEM_PROMPT,
        cache_control: { type: 'ephemeral' },
      },
      // 동적 섹션: 캐시 안 함
      {
        type: 'text',
        text: dynamicPrompt,
      },
    ],

    messages: [
      // 컨텍스트를 첫 메시지에 주입
      {
        role: 'user',
        content: buildContextMessage(),
      },
      {
        role: 'assistant',
        content: 'I understand the context. How can I help you?',
      },
      // 실제 대화 히스토리
      ...history,
      {
        role: 'user',
        content: userMessage,
      },
    ],
  })
}
```

---

## 모델별 튜닝

프롬프트는 모델 특성에 따라 조정이 필요할 수 있습니다.

```typescript
function getModelSpecificAdditions(model: string): string {
  if (model.includes('opus')) {
    // Opus는 너무 장황하게 설명하는 경향
    return 'Keep responses concise. Lead with the answer.'
  }

  if (model.includes('haiku')) {
    // Haiku는 빠르지만 세부 사항을 놓칠 수 있음
    return 'Be thorough. Check edge cases before answering.'
  }

  return ''
}
```

실제로 Claude Code도 이 패턴을 씁니다. 코드에서 `@[MODEL LAUNCH]` 주석을 달고 모델별 특성에 맞는 보정 프롬프트를 추가합니다.

---

## 효과 측정

프롬프트를 변경했을 때 실제로 더 좋아졌는지 어떻게 알 수 있을까?

```typescript
// 간단한 A/B 테스트
type PromptVariant = 'control' | 'treatment'

function getPromptVariant(userId: string): PromptVariant {
  // 사용자 ID를 해시해서 50%씩 나눔
  const hash = createHash('md5').update(userId).digest('hex')
  return parseInt(hash[0], 16) < 8 ? 'control' : 'treatment'
}

function buildSystemPrompt(variant: PromptVariant): string {
  const base = STATIC_SYSTEM_PROMPT

  if (variant === 'treatment') {
    // 새 프롬프트 테스트
    return base + '\nDo NOT add comments to code you did not change.'
  }

  return base
}

// 결과를 측정할 지표 정하기:
// - 도구 재실행 횟수 (낮을수록 좋음)
// - 사용자의 "다시 해줘" 발생 빈도 (낮을수록 좋음)
// - 세션당 토큰 사용량 (낮을수록 좋음)
```

---

## 핵심 정리

| 구성 요소 | 우선순위 | 이유 |
|---|---|---|
| "하지 말 것" 목록 | 최고 | LLM의 기본 행동을 교정하는 가장 효과적인 방법 |
| 오늘 날짜 | 높음 | 지식 컷오프 인식, 상대적 시간 판단에 필수 |
| 작업 디렉토리/환경 | 높음 | 올바른 명령어와 경로를 쓰기 위해 필요 |
| 프로젝트 규칙 | 중간 | 프로젝트마다 다른 컨벤션 전달 |
| 병렬 도구 호출 | 중간 | 성능을 위해 명시적으로 지시해야 함 |
| 언어 설정 | 낮음 | 원하는 언어로 응답하도록 지시 |
