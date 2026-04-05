# 컨텍스트 주입

`src/context.ts`, `src/utils/claudemd.ts`

---

## 컨텍스트가 없으면 LLM은 장님이다

```
일반 API: "인증 버그 고쳐줘"
            └─→ LLM이 아는 것: 사용자의 질문 텍스트뿐

Claude Code: "인증 버그 고쳐줘"
              └─→ LLM이 아는 것:
                  - 현재 브랜치: fix/auth-refactor
                  - 변경된 파일: src/auth/login.ts (M)
                  - 최근 커밋 5개
                  - CLAUDE.md: "레거시 코드 수정 금지"
                  - 오늘 날짜: 2026-04-04
                  - 작업 디렉토리: /Users/ohgyun/project
```

컨텍스트 주입이 없으면 LLM은 매번 "어떤 파일이 있나요?", "브랜치가 뭔가요?"를 물어봐야 합니다. 질문이 반복될수록 대화 흐름이 끊기고, LLM이 잘못된 추측을 하게 됩니다.

---

## 두 종류의 컨텍스트

```typescript
// src/context.ts (발췌)

// 1. getSystemContext: git 상태 스냅샷
//    system 메시지 블록에 주입
export const getSystemContext = memoize(async () => ({
  gitStatus: '...',
}))

// 2. getUserContext: CLAUDE.md + 오늘 날짜
//    user 메시지 블록에 주입
export const getUserContext = memoize(async () => ({
  claudeMd: '...',
  currentDate: '...',
}))
```

두 함수 모두 `memoize`로 감싸져 있습니다. `memoize`는 함수를 처음 호출한 결과를 메모리에 저장하고, 이후 호출에서는 저장된 값을 그대로 반환합니다. 세션 내에서 수십 번 LLM을 호출하더라도 git 상태나 CLAUDE.md를 매번 다시 읽지 않습니다.

`getSystemContext`는 system 메시지 블록에, `getUserContext`는 user 메시지 블록 형태로 프롬프트에 주입됩니다.

---

## git 상태 주입 — `getGitStatus()`

```typescript
// src/context.ts (발췌)

const MAX_STATUS_CHARS = 2000

export const getGitStatus = memoize(async (): Promise<string | null> => {
  const [branch, mainBranch, status, log, userName] = await Promise.all([
    getBranch(),
    getDefaultBranch(),
    execFileNoThrow(gitExe(), ['--no-optional-locks', 'status', '--short']),
    execFileNoThrow(gitExe(), ['--no-optional-locks', 'log', '--oneline', '-n', '5']),
    execFileNoThrow(gitExe(), ['config', 'user.name']),
  ])

  return [
    `This is the git status at the start of the conversation. Note that this status is
     a snapshot in time, and will not update during the conversation.`,
    `Current branch: ${branch}`,
    `Main branch (you will usually use this for PRs): ${mainBranch}`,
    `Git user: ${userName}`,
    `Status:\n${truncatedStatus || '(clean)'}`,
    `Recent commits:\n${log}`,
  ].join('\n\n')
})
```

**설계 의도**:

1. **`--no-optional-locks`**: git은 명령 실행 시 lock 파일을 씁니다. 이 플래그로 다른 git 프로세스와의 충돌을 방지합니다.

2. **5개 커밋만**: 최근 5개면 어떤 맥락에서 작업이 진행됐는지 파악할 수 있습니다. 그 이상은 토큰 낭비로 보입니다.

3. **`Main branch` 명시**: PR을 어느 브랜치로 올려야 하는가를 LLM이 추측하지 않도록 합니다. `main`, `master`, `develop` 등 프로젝트마다 다를 수 있어서, 실제로 확인해서 알려줍니다.

4. **2000자 제한**: 변경 파일이 수백 개라면 git status 출력이 매우 길어집니다. 2000자를 초과하면 잘라내고 "더 보려면 BashTool로 직접 실행하라"고 안내합니다.

5. **스냅샷 명시**: "대화 중 파일이 바뀌어도 git 상태는 업데이트되지 않는다"는 점을 LLM에게 알려서, 필요 시 직접 git status를 실행하도록 유도합니다.

---

## CLAUDE.md — 계층적 프로젝트 메모리

```typescript
// src/utils/claudemd.ts (파일 상단 주석)

/**
 * Files are loaded in the following order:
 *
 * 1. Managed memory (/etc/claude-code/CLAUDE.md)
 *    → 기업 MDM으로 배포. 모든 사용자, 모든 프로젝트에 적용.
 *
 * 2. User memory (~/.claude/CLAUDE.md)
 *    → 사용자 글로벌 설정. 모든 프로젝트에 적용.
 *
 * 3. Project memory (CLAUDE.md, .claude/CLAUDE.md, .claude/rules/*.md)
 *    → 프로젝트 설정. 팀원 모두에게 공유됨 (git에 커밋).
 *
 * 4. Local memory (CLAUDE.local.md)
 *    → 개인 프로젝트 설정. .gitignore에 추가 권장.
 *
 * 5. Auto memory (~/.claude/memory/MEMORY.md)
 *    → Claude Code가 직접 작성하는 개인 기억.
 *
 * 6. Team memory (.claude/memory/MEMORY.md)
 *    → Claude Code가 작성하는 팀 공유 기억.
 *
 * Files closer to the current directory have higher priority (loaded later).
 */
```

이 계층 구조는 기업 소프트웨어의 설정 우선순위와 같은 패턴입니다.

- **관리자 정책**이 최하위 우선순위 → 개인 설정이 덮어쓸 수 있습니다.
- **가장 가까운 디렉토리**의 설정이 최고 우선순위 → 서브 프로젝트가 상위 규칙을 세밀하게 조정할 수 있습니다.
- `CLAUDE.local.md`는 git에 올라가지 않는 개인 설정입니다.
- Auto-memory와 Team-memory는 Claude Code가 직접 관리합니다. 사용자가 손으로 쓰는 파일이 아닙니다.

이 파일들은 우선순위 순서대로 모두 이어붙여(`\n\n`으로 연결) 하나의 텍스트로 만들어집니다. 덮어쓰기가 아닙니다. 충돌하는 규칙이 있을 때 나중에 등장하는 내용이 앞선 내용보다 강하게 작용하는 LLM의 특성을 반영한 구조입니다.

### 실제 파일 탐색 흐름

```
현재 디렉토리: /Users/ohgyun/project/src/auth/

탐색 순서 (낮은 우선순위 → 높은 우선순위):
  /etc/claude-code/CLAUDE.md               (관리 정책)
  ~/.claude/CLAUDE.md                       (사용자 글로벌)
  /Users/ohgyun/project/CLAUDE.md           (프로젝트 루트)
  /Users/ohgyun/project/.claude/CLAUDE.md
  /Users/ohgyun/project/src/CLAUDE.md
  /Users/ohgyun/project/src/auth/CLAUDE.md (가장 높은 우선순위)
  ~/.claude/memory/MEMORY.md               (Auto-memory)
  .claude/memory/MEMORY.md                 (Team-memory)
```

### `@include` 지시어

```markdown
<!-- CLAUDE.md 에서 다른 파일 참조 가능 -->

# 프로젝트 규칙

@./docs/coding-standards.md   <!-- 코딩 표준 문서 포함 -->
@~/company/security-rules.md  <!-- 회사 보안 규칙 포함 -->
```

팀의 코딩 표준 문서가 이미 있다면 새로 작성할 필요 없이 참조합니다. 텍스트 파일만 허용하며(`TEXT_FILE_EXTENSIONS` 허용 목록), 최대 40,000자 제한이 있습니다. `@include`는 5단계까지 중첩할 수 있습니다(`MAX_INCLUDE_DEPTH = 5`). 무한 루프 방지를 위한 안전 장치입니다.

한 가지 주의할 점이 있습니다. CLAUDE.md 안에서 `@path`는 마크다운 토큰 기반으로 파싱됩니다. **코드 블록 안의 `@path`는 무시됩니다.**

````markdown
<!-- 이 @include는 처리됨 -->
@./docs/coding-standards.md

<!-- 이 @include는 무시됨 (코드 블록 안) -->
```
@./docs/ignored.md
```
````

정규식으로 단순히 `@`를 찾는 것이 아니라 마크다운 구조를 파싱하기 때문에, 코드 예시 안에 `@path`가 포함되어도 실제 include로 처리되지 않습니다.

### 조건부 규칙 — 파일별 규칙 타겟팅

`.claude/rules/` 디렉토리에 넣는 규칙 파일은 `paths` 필드로 적용 대상을 제한할 수 있습니다.

```markdown
<!-- .claude/rules/typescript.md -->

---
paths:
  - src/**/*.ts
  - tests/**/*.test.ts
---

TypeScript 파일을 수정할 때 이 규칙을 따릅니다.
- strict 모드 사용
- any 타입 사용 금지
```

이 규칙은 `.ts`, `.test.ts` 파일을 다룰 때만 컨텍스트에 포함됩니다. Python 파일을 편집하는 중에는 로드되지 않습니다. 프로젝트에 여러 언어가 섞여 있을 때 관련 규칙만 주입해서 프롬프트 크기를 줄이고 모델의 집중도를 높입니다.

`paths` 필드가 없으면 모든 파일에 적용됩니다.

### CLAUDE.md 우선순위 지시문

```typescript
// src/utils/claudemd.ts (발췌)

const MEMORY_INSTRUCTION_PROMPT =
  'Codebase and user instructions are shown below. Be sure to adhere to these instructions. ' +
  'IMPORTANT: These instructions OVERRIDE any default behavior and you MUST follow them exactly as written.'
```

시스템 프롬프트의 기본 행동 원칙과 CLAUDE.md의 프로젝트 규칙이 충돌할 때 **CLAUDE.md가 이깁니다**.

---

## Auto-memory — 대화를 넘어서는 기억

CLAUDE.md가 "프로젝트 규칙"을 담는다면, Auto-memory는 **Claude Code가 스스로 작성하는 개인 메모**입니다.

```typescript
// src/utils/claudemd.ts (발췌)
// CLAUDE.md 로딩 순서 (우선순위 낮은 것부터):
//
// 1. Managed memory (/etc/claude-code/CLAUDE.md)
// 2. User memory (~/.claude/CLAUDE.md)
// 3. Project memory (CLAUDE.md, .claude/CLAUDE.md, .claude/rules/*.md)
// 4. Local memory (CLAUDE.local.md)
// 5. Auto memory (~/.claude/memory/MEMORY.md)       ← Claude가 직접 씀
// 6. Team memory (.claude/memory/MEMORY.md)          ← 팀 공유
```

`~/.claude/memory/MEMORY.md`는 사용자가 작성하는 파일이 아닙니다. Claude Code가 "기억할 만한 것"이라고 판단하면 직접 파일을 만들고 씁니다. 다음 세션에서 이 파일을 읽어 이전 대화의 맥락을 가져옵니다.

메모리 저장은 각 쿼리가 완료된 직후 백그라운드에서 실행됩니다. 응답이 끝나면 해당 대화에서 기억할 만한 내용이 있는지 판단하고, 있으면 메모리 파일을 업데이트합니다. 이 작업은 다음 사용자 입력을 기다리지 않고 비동기로 처리됩니다.

```
~/.claude/memory/
  MEMORY.md          ← 인덱스 파일 (최대 200줄 / 25KB)
  user_role.md       ← 사용자 역할 메모리
  feedback_style.md  ← 피드백 내용
  project_auth.md    ← 프로젝트별 기억
```

`MEMORY.md`는 인덱스 파일입니다. 200줄을 초과하면 잘립니다. 실제 내용은 개별 파일에 저장되고 `MEMORY.md`는 각 파일을 가리키는 포인터 목록입니다. 한 세션이 끝나도 다음 세션에서 바로 맥락을 이어받을 수 있는 구조입니다.

---

## 날짜 주입 — 단순하지만 중요하다

```typescript
// src/context.ts (발췌)

return {
  currentDate: `Today's date is ${getLocalISODate()}.`,
}
// "Today's date is 2026-04-04."
```

단 한 줄이지만 없으면:

- **날짜 없음**: "최근 릴리즈된 버전을 써줘" → LLM이 훈련 데이터 기준으로 "최근"을 판단합니다.
- **날짜 있음**: "지금은 2026년 4월이고, 내 지식 컷오프는 2025년 5월이니, 이후 정보는 모를 수 있다"고 스스로 판단합니다.

### 날짜 변경 시 동적 업데이트

자정을 넘기는 긴 세션에 대비한 메커니즘도 있습니다:

```typescript
// src/utils/attachments.ts — 매 메시지마다 날짜 변경 확인
// 날짜가 달라지면 user 메시지로 알림:
// "The date has changed. Today's date is now 2026-04-05.
//  DO NOT mention this to the user explicitly because they are already aware."
```

`DO NOT mention this to the user` 지시가 흥미롭습니다. 날짜 업데이트는 LLM이 내부적으로만 인지하고, "날짜가 바뀌었습니다"를 사용자에게 알려 대화 흐름을 방해하지 말라는 뜻입니다.

---

## 캐싱 전략

```typescript
// src/context.ts (발췌)

export const getGitStatus = memoize(async () => { ... })
export const getSystemContext = memoize(async () => { ... })
export const getUserContext = memoize(async () => { ... })
```

한 세션에서 수십 번의 LLM 요청이 발생합니다. git 상태를 매번 실행하면 느립니다. `memoize`로 한 번만 실행하고 세션 내내 재사용합니다.

`/clear`로 대화를 초기화하면 컨텍스트 캐시도 함께 초기화됩니다.

---

## 컨텍스트 요약

| 컨텍스트 | 출처 | 역할 |
|---|---|---|
| git 상태 | `getSystemContext()` | 브랜치, 변경 파일을 알아야 정확한 작업이 가능합니다. |
| CLAUDE.md | `getUserContext()` | 프로젝트 규칙을 매번 알려줄 필요가 없습니다. |
| 오늘 날짜 | `getUserContext()` | 상대적 시간 판단, 지식 컷오프 인식에 필요합니다. |
| Auto-memory | `getUserContext()` | 이전 세션의 맥락을 다음 세션에 이어받습니다. |

---

## 내 프로젝트에 적용하기

### 컨텍스트 주입 구조

Claude Code의 컨텍스트 주입 패턴을 단순화하면 이렇습니다:

```typescript
// 세션 시작 시 한 번 실행
async function buildContext(): Promise<string[]> {
  const parts: string[] = []

  // 기본 환경 정보
  parts.push(`Today's date is ${new Date().toLocaleDateString()}.`)
  parts.push(`Working directory: ${process.cwd()}`)
  parts.push(`Platform: ${process.platform}`)

  // git 레포라면
  const gitStatus = await getGitStatus()
  if (gitStatus) {
    parts.push(gitStatus)
  }

  // 프로젝트 규칙이 있다면
  const rules = await readFile('./project-rules.md', 'utf-8').catch(() => null)
  if (rules) {
    parts.push(`Project rules:\n${rules}`)
  }

  return parts
}

// 이 컨텍스트를 대화의 첫 메시지 앞에 삽입
// → 이후 모든 LLM 요청에 포함
```

### CLAUDE.md 패턴

규칙 파일을 사용하는 방식은 그대로 가져올 수 있습니다. 프로젝트 루트에 규칙 파일을 두고, 앱 시작 시 읽어서 시스템 프롬프트에 주입합니다.

```
[규칙 파일 예시 — project-rules.md]

## 코딩 규칙
- TypeScript strict 모드 사용
- 절대경로 import (@/ prefix)
- any 타입 사용 금지

## 주의사항
- src/legacy/ 는 수정하지 말 것
- DB 접근은 반드시 Repository 레이어를 통해서

## 자주 쓰는 명령어
- 테스트: npm test
- 빌드: npm run build
```

```typescript
// 시스템 프롬프트 조립
const systemPrompt = [
  BEHAVIOR_PRINCIPLES,          // 정적: 행동 원칙
  await buildContext(),         // 동적: 날짜 + 환경 + git 상태 + 규칙 파일
].join('\n\n')
```

### 적용 전/후 비교

```
[컨텍스트 없이]
사용자: "로그인 버그 고쳐줘"
Claude: 어떤 파일을 봐야 할까요?
        현재 어떤 브랜치에서 작업 중이신가요?
        프로젝트 구조를 설명해 주실 수 있나요?
        → 3번 물어보고서야 실제 작업 시작

[컨텍스트 있을 때]
사용자: "로그인 버그 고쳐줘"
Claude: fix/auth-bug 브랜치에서 작업 중이군요.
        login.ts가 수정된 것이 보입니다.
        먼저 해당 파일을 읽겠습니다.
        → 바로 작업 시작
```

### 주의할 점

컨텍스트는 **세션 시작 시 스냅샷**입니다. Claude Code도 코드에 명시합니다:

```
"Note that this status is a snapshot in time,
 and will not update during the conversation."
```

대화 중 파일이 바뀌어도 주입된 git 상태는 업데이트되지 않습니다. LLM이 이를 인지하고 필요하면 직접 확인하도록 안내합니다.
