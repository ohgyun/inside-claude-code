# Extended Thinking

`src/utils/thinking.ts`

---

## Thinking이란 무엇인가

LLM은 기본적으로 입력을 받는 즉시 토큰을 생성합니다. 처음 떠오르는 답을 바로 씁니다.

Extended Thinking은 이 과정에 "사전 사고 단계"를 삽입합니다.

```
일반 모드:
  [사용자 입력] → [즉시 토큰 생성] → [응답]

Extended Thinking:
  [사용자 입력] → [내부 사고: <thinking>...</thinking>] → [정제된 응답]
```

`<thinking>` 블록의 내용은 사용자에게 보이지 않습니다. 하지만 최종 응답의 품질에는 직접 영향을 줍니다.

복잡한 문제일수록 "처음 떠오른 답"이 틀릴 확률이 높습니다. 수학 문제를 풀거나, 복잡한 버그를 따라가거나, 여러 파일을 동시에 수정해야 하는 경우, 먼저 생각하고 접근하는 것과 바로 답하는 것의 차이가 큽니다.

---

## 세 가지 Thinking 모드

Anthropic API의 `messages.create()` 호출 시 `thinking` 파라미터로 모드를 지정합니다. `type` 값에 따라 동작이 달라집니다.

```typescript
// src/utils/thinking.ts (발췌)

type ThinkingConfig =
  | { type: 'adaptive' }                       // 모델이 스스로 결정 (Sonnet 4.6, Opus 4.6 이상)
  | { type: 'enabled'; budget_tokens: number } // budget_tokens만큼 thinking 허용
  | { type: 'disabled' }                       // thinking 없이 바로 응답
```

### `adaptive` — 기본값이자 권장 방식

```typescript
// src/services/api/claude.ts (발췌)

// adaptive thinking을 지원하는 모델 (opus-4-6, sonnet-4-6):
thinking = { type: 'adaptive' }  // budget_tokens 없음

// 구형 모델 fallback:
thinking = {
  type: 'enabled',
  budget_tokens: getMaxThinkingTokensForModel(model),
}
```

`adaptive` 타입은 `budget_tokens`를 명시하지 않습니다. 모델이 스스로 얼마나 생각할지 결정합니다. "오늘 날씨가 좋네요"에는 thinking이 거의 없지만, "이 알고리즘의 시간 복잡도를 최적화하라"에는 많은 thinking이 붙습니다.

### `enabled` — 고정 예산

```typescript
{ type: 'enabled', budget_tokens: 5000 }
// 최대 5000 토큰까지 thinking에 사용
// 예측 가능한 비용이 필요할 때 쓴다
```

### `disabled` — 비활성화

```typescript
{ type: 'disabled' }
// thinking 없이 즉시 응답
// 단순한 작업, 비용 최소화가 필요할 때 쓴다
```

---

## 기본값: 항상 켜짐

```typescript
// src/utils/thinking.ts (발췌)

export function shouldEnableThinkingByDefault(): boolean {
  if (process.env.MAX_THINKING_TOKENS) {
    return parseInt(process.env.MAX_THINKING_TOKENS, 10) > 0
  }

  const { settings } = getSettingsWithErrors()
  if (settings.alwaysThinkingEnabled === false) {
    return false
  }

  return true  // 기본값: true
}
```

소스 코드 주석:

```
// IMPORTANT: Do not change default thinking enabled value without notifying
// the model launch DRI and research.
// This can greatly affect model quality and bashing.
```

"bashing"은 모델 성능 평가 프로세스의 내부 용어입니다. **Anthropic의 모델 품질 평가는 thinking 활성화 상태를 기준으로 합니다.** 끄면 평가 결과가 달라집니다.

사용자가 특별히 설정하지 않아도 항상 Thinking이 켜진 상태로 응답합니다. Thinking은 "고급 사용자만 쓰는 기능"이 아니라 모든 사용자에게 기본으로 제공되는 품질 기준입니다.

---

## 모델별 지원 여부

```typescript
// src/utils/thinking.ts (발췌)

export function modelSupportsAdaptiveThinking(model: string): boolean {
  const canonical = getCanonicalName(model)

  // Adaptive thinking: opus-4-6, sonnet-4-6만 지원
  if (canonical.includes('opus-4-6') || canonical.includes('sonnet-4-6')) {
    return true
  }

  // 이전 모델들은 false
  if (canonical.includes('opus') || canonical.includes('sonnet') || canonical.includes('haiku')) {
    return false
  }

  // 미래 모델: 1P와 Foundry는 기본 true
  const provider = getAPIProvider()
  return provider === 'firstParty' || provider === 'foundry'
}
```

소스 코드 주석:

```
// Newer models (4.6+) are all trained on adaptive thinking and MUST have it
// enabled for model testing. DO NOT default to false for first party, otherwise
// we may silently degrade model quality.
```

Claude 4.6 이후 모델은 adaptive thinking을 사용하는 것을 전제로 훈련되었습니다. 이를 끄면 모델이 제 성능을 발휘하지 못합니다.

Bedrock, Vertex 같은 서드파티 제공자를 통할 때는 지원 범위가 다릅니다.

```typescript
// src/utils/thinking.ts (발췌)

// 1P / Foundry: Claude 4 이상 전체 지원 (Haiku 4.5 포함)
if (provider === 'foundry' || provider === 'firstParty') {
  return !canonical.includes('claude-3-')
}

// Bedrock / Vertex: Opus 4+, Sonnet 4+만 지원 (Haiku 미지원)
return canonical.includes('sonnet-4') || canonical.includes('opus-4')
```

Bedrock이나 Vertex를 통해 Claude Haiku 4.5를 쓰는 경우 thinking이 비활성화됩니다.

---

## `ultrathink` — 키워드로 추론 강도 증가

```typescript
// src/utils/thinking.ts (발췌)

export function hasUltrathinkKeyword(text: string): boolean {
  return /\bultrathink\b/i.test(text)
}
```

```typescript
// src/utils/attachments.ts (발췌)

function getUltrathinkEffortAttachment(input: string | null): Attachment[] {
  if (!isUltrathinkEnabled() || !input || !hasUltrathinkKeyword(input)) {
    return []
  }
  return [{ type: 'ultrathink_effort', level: 'high' }]
}
```

```typescript
// src/utils/messages.ts (발췌)
// ultrathink_effort attachment는 다음 user 메시지로 변환된다:

case 'ultrathink_effort': {
  return wrapMessagesInSystemReminder([
    createUserMessage({
      content: `The user has requested reasoning effort level: ${attachment.level}. Apply this to the current turn.`,
      isMeta: true,
    }),
  ])
}
```

`ultrathink`는 thinking budget(토큰 수)을 직접 늘리는 것이 아닙니다. "reasoning effort level: high"라는 텍스트 지시를 user 메시지로 주입합니다. 모델이 이 지시를 읽고 스스로 더 깊이 추론하도록 유도하는 방식입니다.

`\b`(단어 경계)로 정확히 "ultrathink"에만 반응하며, "ultrathinking" 같은 파생어에는 반응하지 않습니다. UI에서 이 단어는 레인보우 색상으로 강조 표시됩니다.

`ultrathink`는 `thinking` 파라미터와 무관합니다. `thinking`은 사전 추론 블록을 활성화하는 API 파라미터이고, `effort`는 모델의 추론 깊이를 제어하는 별개의 파라미터입니다. `ultrathink`는 후자를 조정합니다.

```typescript
// src/utils/effort.ts (발췌)

// ultrathink 활성화 시, 기본 effort를 medium으로 설정한다
// (ultrathink 키워드가 있으면 high로 재상향)
if (isUltrathinkEnabled() && modelSupportsEffort(model)) {
  return 'medium'
}
```

`ultrathink`가 없을 때도 effort는 medium입니다. 키워드가 있을 때만 high로 올라갑니다. 모델에 "더 깊이 생각해"라는 신호를 보내는 것이지, thinking 토큰 예산이 늘어나는 것이 아닙니다.

---

## Thinking과 비용의 관계

```
일반 응답 (1000 토큰):
  비용 = 1000 × 출력 토큰 단가

Thinking 포함 응답 (1000 thinking + 500 응답):
  비용 = (1000 + 500) × 출력 토큰 단가
  → thinking 토큰은 출력 토큰으로 과금된다
  (정확한 단가는 모델마다 다르며 Anthropic 가격 페이지 기준)
```

Adaptive thinking의 실용적 의미는 다음과 같습니다.

- 간단한 질문: thinking 거의 없음 → 비용 거의 동일
- 복잡한 문제: thinking 많음 → 비용 증가, 품질 향상

소스 코드 주석과 설계를 보면, Claude Code 팀은 코딩 에이전트에서 잘못된 답변을 고치는 비용(개발자 시간)이 thinking 토큰 비용보다 훨씬 크다고 판단한 것으로 보입니다. 따라서 기본으로 켜두는 것이 합리적입니다.

---

## Interleaved Thinking — 도구와 함께하는 thinking

```typescript
// src/constants/betas.ts (발췌)
// Claude Code가 API 호출 시 전달하는 베타 헤더들

// 모든 요청에 포함
'interleaved-thinking-2025-05-14'  // 도구 실행 중에도 thinking
'prompt-caching-scope-2026-01-05'  // 프롬프트 캐싱 범위
'context-management-2025-06-27'    // 컨텍스트 관리
'web-search-2025-03-05'            // 웹 검색

// 조건에 따라 포함
'effort-2025-11-24'                // 추론 강도 조절
'task-budgets-2026-03-13'          // 작업별 예산
'fast-mode-2026-02-01'             // Fast 모드
// ... 총 15개 이상 (모델·기능 플래그에 따라 조합)
```

일반 thinking은 응답 시작 전 한 번만 생각합니다. Interleaved thinking은 **도구를 실행하기 전후로도 생각**합니다.

```
[thinking: 어떤 파일을 봐야 할까?]
→ Read(auth.ts)
[thinking: 이 파일에서 문제를 찾았다. 어떻게 수정할까?]
→ Edit(auth.ts)
[thinking: 수정이 맞는지 테스트해보자]
→ Bash(npm test)
[thinking: 테스트 통과. 완료.]
→ 응답
```

코딩 에이전트는 단순히 텍스트를 생성하는 것이 아닙니다. 파일을 읽고, 분석하고, 수정하고, 테스트하는 행동의 연속입니다. 각 행동 사이에 생각할 수 있어야 "다음에 무엇을 해야 하는가"를 더 잘 판단합니다.

---

## Thinking context와 캐시

오래된 세션에서 thinking context가 얼마나 유지되는가는 캐시 상태에 따라 달라집니다.

```typescript
// src/services/compact/apiMicrocompact.ts (발췌)

// 캐시가 살아 있는 동안: 이전 thinking 블록 모두 보존
keep: clearAllThinking
  ? { type: 'thinking_turns', value: 1 }  // 캐시 미스 시
  : 'all'                                  // 캐시 히트 시
```

Anthropic API의 프롬프트 캐시는 약 1시간 후 만료됩니다. 캐시가 살아 있는 동안은 이전 thinking 블록을 전부 컨텍스트에 유지합니다. 1시간 이상 유휴 상태가 되면 캐시가 만료되고, 다음 요청에서 이전 thinking은 마지막 1턴만 남깁니다.

API 스키마 제약상 `value`는 1 이상이어야 합니다. "모두 지워라"는 `value: 0`이 아니라 `value: 1`로 표현합니다.

---

## 기능 플래그와 롤아웃

```typescript
// src/utils/thinking.ts (발췌)

export function isUltrathinkEnabled(): boolean {
  // 빌드 타임 플래그: 외부 빌드에서는 이 코드 자체가 제거된다
  if (!feature('ULTRATHINK')) {
    return false
  }
  // 런타임 플래그: GrowthBook으로 점진적 롤아웃 제어
  return getFeatureValue_CACHED_MAY_BE_STALE('tengu_turtle_carbon', true)
}
```

두 단계 게이트로 구성됩니다.

1. **빌드 타임 게이트** (`feature('ULTRATHINK')`): Bun 번들러가 빌드 시 false로 설정하면 관련 코드가 번들에서 완전히 제거됩니다. Dead Code Elimination(사용하지 않는 코드 제거)이라 부르는 방식입니다. 외부 배포 전 내부에서만 실험할 수 있습니다.

2. **런타임 게이트** (GrowthBook): 배포 후에도 점진적으로 사용자에게 롤아웃합니다. `'tengu_turtle_carbon'`은 내부 A/B 테스트 이름입니다.

---

## 핵심 교훈 요약

| 설계 결정 | 이유 |
|---|---|
| **기본값: thinking 켜짐** | 4.6+ 모델은 thinking 전제로 훈련됨. 끄면 품질 저하. |
| **adaptive 모드** | 복잡도에 따라 자동 조절 → 단순 작업에서 비용 낭비 없음 |
| **ultrathink 키워드** | 사용자가 명시적으로 "깊게 생각"을 요청할 수 있는 수단 |
| **interleaved thinking** | 도구 실행 사이에도 생각 → 다음 행동 계획을 더 잘 세움 |
| **두 단계 기능 플래그** | 빌드 타임(코드 제거) + 런타임(점진적 롤아웃) |

Extended Thinking은 LLM에게 "먼저 생각하고, 그 다음 말해"라고 지시하는 메커니즘입니다. Claude Code는 이것을 기본값으로 켜둡니다.

---

## 내 프로젝트에 적용하기

### 어떤 모드를 쓸 것인가

모델과 상황에 따라 세 가지 선택지가 있습니다.

```typescript
// Anthropic API 호출 시 thinking 파라미터로 전달한다
anthropic.messages.create({
  model: 'claude-sonnet-4-6',
  thinking: { type: 'adaptive' },  // ← API 파라미터
  // ...
})

// 신형 모델 (opus-4-6, sonnet-4-6)
// 모델이 스스로 판단한다. 단순 질문은 thinking 없이, 복잡한 문제는 길게.
// Claude Code의 기본값이며, 가장 권장하는 방식이다.
const thinking = { type: 'adaptive' }

// 구형 모델 또는 예산 고정이 필요할 때
// 최대 10,000 토큰까지 thinking을 허용한다.
const thinking = { type: 'enabled', budget_tokens: 10000 }

// thinking 끄기
// 단순 작업, 비용 최소화가 필요한 경우에 쓴다.
// 단, 4.6+ 모델은 thinking 전제로 훈련되어 끄면 성능이 저하될 수 있다.
const thinking = { type: 'disabled' }
```

### ultrathink 패턴 재현

사용자가 "깊게 생각해줘"라고 요청할 때를 처리하는 패턴입니다.

```typescript
// 사용자 메시지에 특정 키워드가 있으면 추가 지시를 주입한다
function injectReasoningEffort(userMessage: string): string {
  if (/\bdeep\b|\bcareful\b|\bthorough\b/i.test(userMessage)) {
    return [
      // 시스템 리마인더 형태로 메시지 앞에 삽입
      'The user has requested reasoning effort level: high. Apply this to the current turn.',
      userMessage,
    ].join('\n\n')
  }
  return userMessage
}
```

핵심은 토큰 예산을 늘리는 것이 아니라 **텍스트 지시로 추론 깊이를 조절**한다는 것입니다. Claude Code는 "ultrathink" 키워드로 이 패턴을 구현합니다.

### 언제 켜고, 언제 끌 것인가

```typescript
// Thinking이 효과적인 경우
const thinkingRequired = [
  '버그의 근본 원인 따라가기',
  '여러 파일에 걸친 변경 계획',
  '코드 리뷰 및 보안 취약점 분석',
  '아키텍처 결정',
]

// Thinking이 불필요한 경우
const thinkingOptional = [
  '단순 이름 변경',
  '주석 번역',
  '파일 내용 요약',
  '빠른 사실 확인',
]

// adaptive 모드를 쓰면 이 판단을 모델에게 위임할 수 있다
const thinking = { type: 'adaptive' }
```

### 비용 vs 품질 트레이드오프

thinking 토큰은 출력 토큰과 같은 단가로 과금됩니다. 실제 단가는 모델과 시기에 따라 달라지므로 Anthropic 공식 가격 페이지를 참고합니다.

Adaptive 모드는 단순한 질문에서 thinking을 거의 쓰지 않습니다. 비용 걱정 없이 기본으로 켜두는 것이 현실적입니다.
