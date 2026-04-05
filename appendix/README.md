# 부록. 구현 참조

필요할 때 찾아보는 참조 자료입니다. 본문을 읽는 데 필수는 아닙니다.

---

## 이 부록에서 다루는 것

### [MCP Integration](./mcp-integration.md)

MCP(Model Context Protocol)는 AI 에이전트가 외부 도구/데이터에 접근하는 표준 프로토콜입니다.

```
Claude Code (클라이언트)
       │
       ├─→ GitHub MCP 서버  ─→ GitHub API
       ├─→ DB MCP 서버      ─→ PostgreSQL
       └─→ Slack MCP 서버   ─→ Slack API
```

4가지 전송 방식(stdio/sse/http/ws)을 지원하고, MCP 서버의 도구를 Claude Code의 Tool 인터페이스로 자동 래핑합니다. 이름에 `mcp__{서버명}__{도구명}` 접두사를 붙여 충돌을 방지합니다.

---

### [Analytics & Telemetry](./analytics-telemetry.md)

```typescript
// PII 수집을 타입으로 방지하는 설계
type AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS = never
```

이 타입 이름이 전부를 설명합니다. 파일 경로나 코드 내용이 분석 이벤트에 포함되면 컴파일 에러가 납니다. 타입 시스템을 "코드 리뷰어"로 활용한 사례입니다.
