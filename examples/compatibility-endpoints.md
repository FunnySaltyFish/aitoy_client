# MCP Compatibility Endpoints / MCP 兼容路径说明

| Endpoint / 路径 | When to use / 适用场景 |
| --- | --- |
| `/mcp` | Default Streamable HTTP endpoint (recommended for Claude, ChatGPT, Grok, Claude Code, Codex, RikkaHub, Cursor). 默认推荐。 |
| `/mcp_json` | Use if your client connects successfully but shows **0 tools** (forces plain JSON responses instead of SSE). 适用于连接后工具数为 0 的客户端。 |
| `/mcp_device` | Uses neutral `device_*` tool names instead of `toy_*`. 使用中性“设备”命名。 |
| `/mcp_device_json` | Combines both `/mcp_device` and `/mcp_json`. 同时启用中性命名与纯 JSON 响应。 |

- **China / 中文节点**: `https://aitoy.funnysaltyfish.fun/mcp`
- **Global / 国际节点**: `https://aitoy.funnysaltyfish.top/mcp`
- **URL-only clients (no custom header support)**: append `?x-user-token=YOUR_USER_TOKEN` to any endpoint above.
