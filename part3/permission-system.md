# Permission System

`src/utils/permissions/`

---

## 왜 이게 어려운가

AI 에이전트는 강력합니다. 그래서 위험합니다.

너무 많이 물어보면 → 사용자가 귀찮아서 다 허용해버림  
너무 안 물어보면 → 위험한 작업이 자동으로 실행됨

Claude Code의 해법: **계층을 나눠서 명확한 경우는 자동 처리, 모호한 경우만 사람에게 묻기**

---

## 권한 판단 흐름

```
사용자: "node_modules 폴더 삭제해줘"
         │
         ▼
┌─────────────────────┐
│  1. 입력 검증        │  ← 형식이 맞는가? (Zod)
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  2. 도구별 권한 로직  │  ← 이 도구가 이 작업을 할 수 있는가?
│  checkPermissions()  │     (도구 자체가 판단)
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  3. 정책 규칙 적용   │  ← 관리자/프로젝트 설정으로 허용/차단된 것?
│  PolicyRules         │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  4. AI 클래시파이어  │  ← 자동 모드일 때: AI가 위험도를 판단
│  yoloClassifier      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  5. 사용자 프롬프트  │  ← 마지막 수단: 직접 물어봄
└─────────────────────┘
```

---

## 권한 모드 (PermissionMode)

```typescript
type PermissionMode =
  | 'default'   // 위험한 작업마다 사용자에게 물어봄 (기본값)
  | 'auto'      // AI가 판단, 모호하면 사용자에게 물어봄
  | 'bypass'    // 모든 작업 자동 허용 (CI/CD 환경)
  | 'plan'      // 코드 수정 전 계획을 먼저 보여주고 승인 받음
```

---

## 규칙 기반 정책 (PolicyRules)

관리자나 프로젝트 설정으로 도구/명령 허용/차단을 미리 정의합니다.

```typescript
type PermissionRule = {
  source: 'local' | 'user' | 'project' | 'enterprise'
  ruleBehavior: 'allow' | 'deny' | 'ask'
  ruleValue: {
    command?: string    // bash 명령어 패턴 (정규식)
    paths?: string[]    // glob 패턴
    tools?: string[]    // 도구 이름
  }
}

// 예시 규칙들
const rules: PermissionRule[] = [
  // 항상 허용
  { source: 'user', ruleBehavior: 'allow', ruleValue: { command: 'git status' } },
  { source: 'user', ruleBehavior: 'allow', ruleValue: { command: 'npm test' } },

  // 항상 차단
  { source: 'enterprise', ruleBehavior: 'deny', ruleValue: { command: 'curl.*prod.*' } },

  // 물어보기
  { source: 'project', ruleBehavior: 'ask', ruleValue: { command: 'rm -rf.*' } },

  // 특정 경로만 허용
  { source: 'user', ruleBehavior: 'allow', ruleValue: { paths: ['src/**', 'tests/**'] } },
  { source: 'user', ruleBehavior: 'deny', ruleValue: { paths: ['.env', '*.key'] } },
]
```

우선순위: enterprise > project > user > local. 첫 번째 매칭된 규칙을 사용합니다.

---

## AI 클래시파이어 (자동 모드)

자동 모드(`auto`)에서는 AI 모델이 위험도를 판단합니다.

```typescript
// src/utils/permissions/yoloClassifier.ts (단순화)

type ClassifierResult = {
  score: number       // 0.0 ~ 1.0 (높을수록 위험)
  reasoning: string
}

// 임계값으로 판단
const RISK_THRESHOLD = 0.7

async function shouldAllowInAutoMode(action): Promise<PermissionResult> {
  const { score, reasoning } = await classifyAction(action)

  if (score < RISK_THRESHOLD) {
    return { behavior: 'allow' }
  } else {
    return { behavior: 'ask', prompt: `위험한 작업 감지: ${reasoning}` }
  }
}
```

`classifyAction()`은 규칙 기반이 아닙니다. 실제 Claude API를 호출합니다. 사용자가 설정한 권한 규칙을 시스템 프롬프트로 전달하고, "이 작업이 허용된 범위 안에 있는가?"를 LLM에게 판단하게 합니다. Claude Code가 Claude를 써서 Claude의 행동을 검사하는 구조입니다.

---

## 거부 추적 (Denial Tracking)

사용자가 거부하는 패턴을 기억해서 신뢰도를 측정합니다.

```typescript
class DenialTracker {
  // 거부 횟수 기록
  recordDenial(tool: string) { ... }

  // N번 이상 거부되면 자동 모드를 포기하고 다시 물어보기
  shouldFallbackToPrompting(tool: string): boolean {
    const record = this.denials.get(tool)
    return (record?.count ?? 0) >= 3
  }

  getRecommendedBehavior(tool: string): 'trust' | 'prompt' | 'block' {
    const count = this.denials.get(tool)?.count ?? 0
    if (count >= 5) return 'block'
    if (count >= 2) return 'prompt'
    return 'trust'
  }
}
```

---

## 위험한 경로/파일 보호

```typescript
// 항상 보호해야 할 파일들
const DANGEROUS_FILES = new Set([
  '.gitconfig',
  '.bashrc', '.zshrc', '.profile',
  '.ssh/id_rsa', '.ssh/id_ed25519',
  '.env', '.env.local', '.env.production',
])

function isProtectedPath(filePath: string): boolean {
  const normalized = path.normalize(filePath)
  const basename = path.basename(normalized)
  return DANGEROUS_FILES.has(basename)
}

// 경로 조작 공격 방지
function isSafePath(filePath: string, allowedRoot: string): boolean {
  const resolved = path.resolve(filePath)
  const allowedResolved = path.resolve(allowedRoot)

  // 허용된 루트 밖으로 나가는지 확인 (path traversal)
  if (!resolved.startsWith(allowedResolved)) return false

  // 심볼릭 링크 확인
  const real = fs.realpathSync(resolved)
  return real.startsWith(allowedResolved)
}
```

---

## 사용자 프롬프트 — 한 번의 결정을 규칙으로

```typescript
type UserPromptResult =
  | { decision: 'allow_once' }    // 이번 한 번만 허용
  | { decision: 'allow_always' }  // 항상 허용 (규칙에 추가)
  | { decision: 'deny' }          // 이번 거부
  | { decision: 'deny_always' }   // 항상 거부 (규칙에 추가)
```

"항상 허용" / "항상 거부"를 선택하면 규칙에 추가되어 다음에는 묻지 않습니다.

---

## 핵심 교훈 요약

| 원칙 | 설명 |
|---|---|
| **계층 분리** | 각 계층은 자기 책임만 집니다. 도구 로직 ≠ 정책 ≠ 사용자 결정 |
| **명시적 안전성** | `isReadOnly`, `isDestructive`를 타입으로 선언. 추론하지 않음 |
| **학습하는 권한** | 거부 기록 → 신뢰도 측정 → 자동 fallback |
| **최소 마찰** | 명확한 경우는 자동 처리, 모호한 경우만 사람에게 물어봄 |
| **항상 허용/거부** | 한 번의 결정을 규칙으로 저장 → 반복 질문 없음 |

**핵심**: 보안과 사용성은 트레이드오프가 아닙니다. 계층을 잘 나누면 안전하면서도 덜 귀찮게 만들 수 있습니다.
