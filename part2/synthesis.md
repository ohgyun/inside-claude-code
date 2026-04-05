# 세 원리를 하나로

2부에서 각각 다룬 세 가지 원리를 합칩니다.

- **행동 원칙**: LLM의 나쁜 습관을 교정하는 시스템 프롬프트
- **상황 인식**: git 상태·규칙·날짜를 자동으로 주입하는 컨텍스트
- **사전 추론**: 답하기 전에 먼저 생각하는 Extended Thinking

이 세 가지는 각각 독립적으로도 효과가 있습니다. 함께 작동할 때는 시너지가 생깁니다.

---

## 각각 단독 적용 시 한계

### 행동 원칙만 있을 때

```
사용자: "인증 버그 고쳐줘"

Claude: (행동 원칙에 따라 신중하게 접근)
        어떤 파일을 봐야 할까요?
        현재 브랜치가 어떻게 되나요?
        → 여전히 상황을 모름. 물어봐야 함.
```

행동 원칙은 있지만 상황 정보가 없어서, Claude는 질문으로 시작해야 합니다.

### 컨텍스트만 있을 때

```
사용자: "인증 버그 고쳐줘"

Claude: (브랜치, 파일 목록을 알고 있음)
        login.ts를 보겠습니다.
        → 파일을 읽고 즉시 수정 제안
        → 요청하지 않은 리팩토링도 포함됨 (행동 원칙 없어서)
        → 충분히 생각하지 않고 첫 번째 방법을 시도 (Thinking 없어서)
```

상황은 알지만 행동 기준이 없어서, 요청 범위를 넘는 수정이 발생합니다.

### Thinking만 있을 때

```
사용자: "인증 버그 고쳐줘"

Claude: (깊이 생각함)
<thinking>
  인증 버그라고 했는데... 어떤 파일이 있는지 모른다.
  일반적인 인증 패턴으로 추측해서 답해야겠다.
</thinking>
→ 실제 코드를 모른 채 일반적인 조언 제공
```

충분히 생각하지만 실제 코드 정보가 없어서, 추측 기반의 답변이 됩니다.

---

## 세 가지가 함께 작동할 때

```
사용자: "인증 버그 고쳐줘"

[컨텍스트가 LLM에게 알려준 것]
  브랜치: fix/auth-refactor
  변경된 파일: src/auth/login.ts
  프로젝트 규칙: "레거시 코드(src/legacy/) 수정 금지"

[행동 원칙이 LLM에게 지시한 것]
  "읽지 않은 코드는 수정하지 말 것"
  "요청 범위를 넘지 말 것"
  "실패하면 원인부터 파악할 것"

[Thinking이 LLM으로 하여금]
<thinking>
  fix/auth-refactor 브랜치에서 login.ts가 변경됐다.
  여기서 버그가 생겼을 가능성이 높다.
  먼저 이 파일을 읽어야 한다.
  레거시 코드는 건드리지 않는다.
  버그 수정 외의 변경은 하지 않는다.
</thinking>

→ login.ts 읽기
→ 87번째 줄 null 체크 누락 발견
→ 해당 줄만 수정
→ "login.ts의 87번째 줄에서 null 체크가 누락되어 있었습니다. 해당 줄만 수정했습니다."
```

상황을 알고(컨텍스트), 올바르게 행동하고(행동 원칙), 충분히 생각한(Thinking) 결과입니다.

---

## 완성된 패턴

Claude Code의 핵심을 추출한 슈도 코드입니다.

```typescript
// 초기화 — 세션 시작 시 한 번

const staticPrompt = `
  # 행동 원칙

  하지 말 것:
  - 읽지 않은 코드 수정 금지
  - 요청 범위 외 수정 금지
  - 일어나지 않을 시나리오 방어 금지
  - 실패 시 원인 파악 전 방법 전환 금지
  - 되돌리기 어려운 작업은 먼저 확인

  할 것:
  - 코드를 읽은 뒤 수정 제안
  - 최소한의 변경
  - 독립적인 작업은 병렬로
  - 이유보다 답을 먼저
`;

const dynamicContext = buildContext({
  date: today(),
  env: { platform, shell, cwd },
  git: { branch, changedFiles, recentCommits },
  rules: loadProjectRules(),  // CLAUDE.md 등
});
```

```typescript
// 매 요청 — 사용자가 메시지를 보낼 때

const system = [
  { text: staticPrompt,   cache_control: { type: "ephemeral" } },  // 캐시 가능
  { text: dynamicContext, cache_control: undefined },               // 세션별 다름
];

const messages = [
  ...conversationHistory,
  { role: "user", content: userInput },
];

const response = await anthropic.messages.create({
  model: "claude-sonnet-4-6",
  system,
  messages,
  thinking: { type: "adaptive" },  // 기본으로 켜둠
});
```

---

## 어디서부터 시작할 것인가

세 가지를 한 번에 적용하기 어렵다면, 우선순위가 있습니다.

### 1순위: 행동 원칙 (시스템 프롬프트)

가장 빠르게 효과를 볼 수 있습니다. API 호출 한 줄을 바꾸는 것으로 시작합니다.

```typescript
// 변경 전
const system = "You are a helpful assistant.";

// 변경 후
const system = "You are a helpful assistant.\n\n[행동 원칙 추가]";
```

답변 범위가 좁아지고, 불필요한 수정이 줄어듭니다.

### 2순위: 컨텍스트 주입 (날짜 + 환경)

날짜 하나만 추가해도 차이가 납니다.

```typescript
const context = [
  `Today's date is ${new Date().toISOString().slice(0, 10)}.`,
  `Working directory: ${process.cwd()}`,
  `Platform: ${process.platform}`,
].join("\n");

const system = `${behaviorPrinciples}\n\n${context}`;
```

git 상태와 프로젝트 규칙은 git 레포가 있고 규칙이 필요할 때 추가합니다.

### 3순위: Extended Thinking

모델이 지원한다면 추가합니다. 단순 작업이 많다면 adaptive 모드가 비용 효율적입니다.

```typescript
thinking: { type: "adaptive" }  // 신형 모델
```

---

## 효과의 원천

세 원리가 작동하는 이유를 한 문장으로 정리하면 다음과 같습니다.

```
행동 원칙  → LLM이 "코딩 에이전트처럼" 행동하게 만든다
컨텍스트  → LLM이 "지금 이 상황"을 알고 시작하게 만든다
Thinking  → LLM이 "먼저 생각하고 나서 말하게" 만든다
```

모델 자체는 바뀌지 않습니다. 모델이 작동하는 **조건**을 바꾸는 것입니다.
