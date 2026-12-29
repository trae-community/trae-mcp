# WeChat Bridge MCP (`wechat-bridge-mcp`)

Zero-dependency WeChat ClawBot (iLink Bot) MCP server for TRAE — proactive coding task progress notifications (`wechat_notify`) and live two-way remote approvals (`wechat_ask`) via [`wechat-bridge-mcp`](https://www.npmjs.com/package/wechat-bridge-mcp).

## Status

Ready (npm package `wechat-bridge-mcp@0.1.2`; TRAE one-click import & manual MCP config)

## Documentation

- Source & Setup Guide: https://github.com/limomx/wechat-bridge-mcp
- English README: https://github.com/limomx/wechat-bridge-mcp/blob/main/README.en.md
- npm Package: https://www.npmjs.com/package/wechat-bridge-mcp

## TRAE MCP Config

**Manual setup** (`Settings` → `MCP` → `Add` → `Manually Add`):

```json
{
  "mcpServers": {
    "wechat-bridge": {
      "command": "npx",
      "args": ["-y", "wechat-bridge-mcp", "mcp"]
    }
  }
}
```

**One-click import links** (paste into your browser address bar):
- TRAE Global: `trae://trae.ai-ide/mcp-import?type=stdio&name=wechat-bridge&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIndlY2hhdC1icmlkZ2UtbWNwIiwibWNwIl19`
- TRAE CN: `trae-cn://trae.ai-ide/mcp-import?type=stdio&name=wechat-bridge&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIndlY2hhdC1icmlkZ2UtbWNwIiwibWNwIl19`

## Quick Start & Usage Examples

1. **Bind WeChat ClawBot**: Ask TRAE to run `wechat_bind_start` (renders an inline PNG QR code directly in chat) or run `npx -y wechat-bridge-mcp login`, scan with WeChat, and send `hi` once to activate.
2. **Proactive progress notification**:
   > "After finishing the build and tests, send a summary to my WeChat via `wechat_notify`."
3. **Remote approval before high-risk steps**:
   > "Before deploying to production, ask me on WeChat via `wechat_ask` and wait for my reply."
4. **Silent keepalive (macOS)**:
   > "Install a 6-hour silent heartbeat via `wechat_heartbeat`."

## Privacy & Security

- Zero dependencies, connects directly to WeChat's official gateway (`https://ilinkai.weixin.qq.com`) with no third-party relay server.
- Credentials stay strictly local under `~/.trae-wechat-bridge/` (`0700` / `0600` permissions).

## License

Custom License (MIT-based with Platform Restriction). See [LICENSE](https://github.com/limomx/wechat-bridge-mcp/blob/main/LICENSE).
