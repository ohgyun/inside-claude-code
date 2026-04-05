# CLAUDE.md 실전 가이드

Claude Code를 실제로 쓸 때 CLAUDE.md를 어떻게 활용하면 좋은지 다룹니다.

---

## CLAUDE.md가 필요한 이유

Claude Code는 대화를 시작할 때마다 CLAUDE.md를 읽어서 LLM에게 주입합니다. 이 파일에 프로젝트 규칙을 적어두면 매번 말하지 않아도 됩니다.

```
CLAUDE.md 없이:
  사용자: "로그인 API 버그 고쳐줘"
  Claude: (코드 읽기 시작)
  사용자: "아 참, 우리 레포는 절대경로 import를 쓰고, 테스트는 Jest야"
  Claude: (다시 파악)

CLAUDE.md 있을 때:
  사용자: "로그인 API 버그 고쳐줘"
  Claude: (이미 규칙을 알고 있음 — 절대경로 import, Jest 사용)
```

---

## 계층 구조 활용

Claude Code는 4단계 CLAUDE.md 계층을 지원합니다.

```
~/.claude/CLAUDE.md        ← 모든 프로젝트에 공통으로 적용
project/CLAUDE.md          ← 팀 공유 (git에 커밋)
project/CLAUDE.local.md    ← 개인 설정 (.gitignore에 추가)
project/src/CLAUDE.md      ← 특정 디렉토리에만 적용
```

**사용 패턴**:

```markdown
<!-- ~/.claude/CLAUDE.md — 내 글로벌 설정 -->

## 내 작업 스타일
- 항상 한국어로 설명해줘
- 코드 변경 시 관련 테스트도 확인해줘
- 커밋 메시지는 한국어로, feat:/fix:/docs: 접두사 사용

## 자주 쓰는 명령어
- 개발 서버: `npm run dev`
- 테스트: `npm test`
- 빌드: `npm run build`
```

```markdown
<!-- project/CLAUDE.md — 팀 공유 -->

## 프로젝트 개요
이 레포는 결제 시스템 백엔드입니다.
모든 금전 관련 로직은 `src/billing/` 에 있습니다.

## 코딩 규칙
- TypeScript strict 모드 사용
- 절대경로 import (`@/` prefix)
- 함수형 컴포넌트 사용 (클래스 컴포넌트 금지)
- `any` 타입 사용 금지

## 테스트
- Jest + Testing Library
- 단위 테스트: `npm test`
- E2E 테스트: `npm run test:e2e` (CI에서만 실행)

## 주의사항
- `src/legacy/` 는 수정하지 마세요 (deprecated 예정)
- `src/billing/` 수정 시 반드시 팀 리뷰 필요
- 프로덕션 DB URL은 절대 코드에 넣지 마세요
```

```markdown
<!-- project/CLAUDE.local.md — 내 개인 설정, git 제외 -->

## 내 로컬 환경
- DB: localhost:5432/mydb_dev
- 테스트할 때 실제 결제 API 대신 mock 서버 써줘 (PORT 3001)

## 현재 작업
- 결제 플로우 버그 수정 중 (issue #123)
- `src/billing/checkout.ts` 위주로 작업 중
```

---

## 효과적인 CLAUDE.md 작성법

### 무엇을 넣어야 하는가

```markdown
<!-- 1. 프로젝트 구조 설명 (LLM이 모를 수 있는 것) -->
## 프로젝트 구조
- `src/api/` — Express 라우터
- `src/services/` — 비즈니스 로직
- `src/models/` — Prisma 모델

<!-- 2. 코딩 컨벤션 (프로젝트마다 다른 것) -->
## 컨벤션
- 에러 처리: throw 대신 Result 패턴 사용 (`src/utils/result.ts` 참고)
- 날짜: 항상 UTC로 저장, 표시할 때만 로컬 시간 변환

<!-- 3. 주의사항 (실수하기 쉬운 것) -->
## 주의사항
- `users` 테이블에는 직접 쿼리하지 마세요. `UserService` 를 통해서만 접근
- 환경 변수는 `src/config.ts` 에서 중앙 관리

<!-- 4. 자주 쓰는 명령어 -->
## 명령어
- `npm run migrate` — DB 마이그레이션
- `npm run seed` — 테스트 데이터 생성
```

### 무엇을 넣으면 안 되는가

```markdown
<!-- 넣지 마세요: LLM이 이미 아는 것 -->
TypeScript는 정적 타입 언어입니다. (당연한 것)
React는 컴포넌트 기반 UI 라이브러리입니다. (당연한 것)

<!-- 넣지 마세요: 너무 자세한 코드 예시 (대신 @include로 파일 참조) -->
컴포넌트는 이렇게 작성합니다:
const MyComponent = () => {
  ... (길고 복잡한 예시)
}

<!-- 넣으세요: 대신 기존 파일을 참조 -->
컴포넌트 작성 예시: src/components/Button/Button.tsx 참고
```

### `@include` 활용

기존 문서를 그대로 참조할 수 있습니다.

```markdown
<!-- CLAUDE.md -->

## 코딩 표준
@./docs/coding-standards.md

## API 규칙
@./docs/api-guidelines.md

## 추가 규칙
- 위 문서에 없는 경우, 기존 코드의 패턴을 따르세요
```

---

## 실전 CLAUDE.md 예시

### 스타트업 프로젝트

```markdown
# 프로젝트: TaskManager

## 스택
Next.js 14 (App Router) + TypeScript + Prisma + PostgreSQL

## 규칙
- Server Components 우선, 필요할 때만 Client Components
- 데이터 페칭: fetch API (SWR/React Query 사용하지 않음)
- 스타일: Tailwind CSS만 사용 (CSS 파일 직접 작성 금지)

## DB 규칙
- 마이그레이션: `npx prisma migrate dev --name 변경내용`
- `prisma/seed.ts` 업데이트는 마이그레이션과 함께

## 테스트
- 단위 테스트: Vitest
- E2E: Playwright (tests/e2e/ 디렉토리)
- 테스트 실행: `npm test`

## 배포
- Vercel 자동 배포 (main 브랜치)
- 환경 변수는 Vercel 대시보드에서 관리 (코드에 절대 포함하지 말 것)

## 현재 우선순위
1. 성능 최적화 (LCP < 2.5s 목표)
2. 모바일 반응형 개선
```

### 오픈소스 라이브러리

```markdown
# 프로젝트: react-form-validator

## 원칙
- 의존성 제로 (다른 라이브러리에 의존하지 않음)
- Bundle size 최우선 (모든 변경 후 `npm run build:size` 확인)
- 하위 호환성 유지 (semver 엄수)

## 테스트
- Jest + React Testing Library
- 커버리지 90% 이상 유지
- 새 기능에는 반드시 테스트 추가

## 릴리즈
- CHANGELOG.md 업데이트 필수
- `npm run release:patch/minor/major` 사용

## 기여 가이드
@./CONTRIBUTING.md
```

---

## 자주 묻는 질문

**Q: CLAUDE.md는 얼마나 길어도 되나요?**

최대 40,000자까지 지원합니다. 하지만 너무 길면 LLM이 중요한 부분에 집중하지 못합니다. 1,000~3,000자 정도가 적당합니다. 더 길어야 한다면 `@include`로 파일을 분리합니다.

**Q: 팀원이 CLAUDE.md를 고쳐도 되나요?**

`CLAUDE.md`는 팀 공유 파일입니다. PR로 변경하고 리뷰받는 것이 좋습니다. 개인적인 설정은 `CLAUDE.local.md`를 씁니다.

**Q: 규칙을 Claude가 무시하는 것 같아요.**

CLAUDE.md의 내용이 시스템 프롬프트보다 우선순위가 높습니다(`OVERRIDE` 지시가 있음). 그러나 규칙이 너무 모호하거나, 서로 충돌하거나, 시스템 프롬프트의 안전 지침과 충돌하면 무시될 수 있습니다. 구체적이고 명확하게 작성합니다.

**Q: 민감한 정보(API 키 등)를 넣어도 되나요?**

절대 안 됩니다. CLAUDE.md는 git에 올라가고, LLM에게 그대로 노출됩니다. 민감한 정보는 환경 변수로 관리합니다.
