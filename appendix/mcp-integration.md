# MCP Integration

`src/services/mcp/`

---

## MCP가 뭔가

MCP(Model Context Protocol)는 AI 에이전트가 외부 도구/데이터에 접근하는 표준 프로토콜입니다.

```
Claude Code (클라이언트)
       │
       │  MCP 프로토콜 (JSON-RPC)
       │
       ├─→ GitHub MCP 서버  ─→ GitHub API
       ├─→ DB MCP 서버      ─→ PostgreSQL
       └─→ Slack MCP 서버   ─→ Slack API
```

MCP 서버를 만들면 어떤 AI 클라이언트든 같은 방식으로 사용할 수 있습니다. Claude Code, Cursor, Continue.dev 등이 모두 같은 MCP 서버를 씁니다.

---

## MCP 서버 설정

```typescript
// 4가지 전송 방식 지원
type McpServerConfig =
  | {
      type: 'stdio'          // 가장 흔한 방식: 로컬 프로세스
      command: string
      args?: string[]
      env?: Record<string, string>
    }
  | {
      type: 'sse'            // Server-Sent Events: 원격 서버
      url: string
      headers?: Record<string, string>
      oauth?: OAuthConfig
    }
  | {
      type: 'http'           // HTTP (Streamable HTTP)
      url: string
    }
  | {
      type: 'ws'             // WebSocket
      url: string
    }
```

```json
// .mcp.json 설정 예시
{
  "mcpServers": {
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..." }
    },
    "my-db": {
      "type": "stdio",
      "command": "python",
      "args": ["-m", "my_db_mcp_server"],
      "env": { "DATABASE_URL": "postgresql://..." }
    },
    "remote-tools": {
      "type": "sse",
      "url": "https://mcp.example.com/sse",
      "headers": { "Authorization": "Bearer token123" }
    }
  }
}
```

---

## 서버 연결 상태 관리

```typescript
// 서버는 여러 상태를 가질 수 있음
type MCPServerConnection =
  | { type: 'connected'; client: MCPClient; capabilities: { tools?: MCPTool[] } }
  | { type: 'failed'; error: Error }
  | { type: 'needs-auth' }        // OAuth 인증 필요
  | { type: 'pending'; reconnectAttempt: number }
  | { type: 'disabled' }          // 사용자가 비활성화
```

---

## MCP 도구 네임스페이스

```typescript
// 모든 연결된 서버의 도구 목록
function getAllTools(): MCPTool[] {
  return [...connections.entries()]
    .filter(([, conn]) => conn.type === 'connected')
    .flatMap(([serverName, conn]) =>
      conn.capabilities.tools.map(tool => ({
        ...tool,
        // 이름에 서버명 접두사 붙이기 (충돌 방지)
        name: `mcp__${serverName}__${tool.name}`,
        mcpInfo: { serverName, toolName: tool.name },
      }))
    )
}
```

GitHub 서버의 `create_issue` 도구는 `mcp__github__create_issue`로 노출됩니다. LLM은 이 이름으로 도구를 호출합니다.

---

## 재연결 (지수 백오프)

```typescript
async function reconnect(name: string): Promise<void> {
  const conn = connections.get(name)
  const attempt = conn?.type === 'pending' ? conn.reconnectAttempt : 0
  const delay = Math.min(1000 * Math.pow(2, attempt), 30000)  // 최대 30초

  await sleep(delay)
  await connect(name, conn.config)
}
```

---

## MCP 도구를 일반 Tool로 래핑

MCP 도구를 Claude Code의 Tool 인터페이스에 맞게 래핑합니다.

```typescript
function createMCPTool(mcpTool: MCPTool, serverName: string): Tool {
  return {
    name: `mcp__${serverName}__${mcpTool.name}`,
    isMcp: true,
    mcpInfo: { serverName, toolName: mcpTool.name },

    inputSchema: jsonSchemaToZod(mcpTool.inputSchema),
    maxResultSizeChars: 100_000,

    async call(args, context, canUseTool, parentMessage) {
      const permission = await canUseTool(this, args, context, parentMessage)
      if (permission.behavior !== 'allow') {
        return { data: { type: 'text', text: 'Permission denied' } }
      }
      const result = await mcpClient.callTool(serverName, mcpTool.name, args)
      return { data: result.content }
    },

    async checkPermissions(input, context) {
      const isTrusted = context.trustedMcpServers.includes(serverName)
      return isTrusted
        ? { behavior: 'allow' }
        : { behavior: 'ask', prompt: `${serverName}의 ${mcpTool.name}을 실행하시겠습니까?` }
    },

    isReadOnly: () => false,         // 보수적으로 읽기 전용 아님
    isConcurrencySafe: () => false,
  }
}
```

---

## 직접 MCP 서버 만들기

```typescript
import { Server } from '@modelcontextprotocol/sdk/server/index.js'
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js'

const server = new Server(
  { name: 'my-tools', version: '1.0.0' },
  { capabilities: { tools: {} } }
)

// 도구 목록 제공
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [{
    name: 'get_weather',
    description: '도시의 현재 날씨를 가져옵니다',
    inputSchema: {
      type: 'object',
      properties: {
        city: { type: 'string', description: '도시 이름' },
      },
      required: ['city'],
    },
  }],
}))

// 도구 실행
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params

  if (name === 'get_weather') {
    const weather = await fetchWeather(args.city)
    return {
      content: [{ type: 'text', text: JSON.stringify(weather) }],
    }
  }

  throw new Error(`Unknown tool: ${name}`)
})

const transport = new StdioServerTransport()
await server.connect(transport)
```

---

## 핵심 교훈 요약

| 원칙 | 설명 |
|---|---|
| **표준 프로토콜** | MCP를 쓰면 어떤 AI 클라이언트에서도 동일하게 동작 |
| **도구명 네임스페이스** | `mcp__{서버명}__{도구명}` 으로 충돌 방지 |
| **상태 기반 연결** | connected/failed/pending으로 서버 상태 추적 |
| **지수 백오프** | 재연결 시 서버에 부하 주지 않기 |
| **보수적 권한** | 새 MCP 서버는 항상 사용자에게 물어보기 |

**핵심**: MCP는 AI 에이전트의 "플러그인 시스템"입니다. 서버를 만들어 두면 어떤 AI 클라이언트든 바로 사용할 수 있습니다.
