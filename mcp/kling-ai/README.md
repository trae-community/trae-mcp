# Kling AI Official MCP

Kling AI provides official hosted MCP endpoints for image and video generation. Use the endpoint for the region of your Kling account. The Global and China services have separate accounts, credits, and tasks.

## Endpoints

| Region | MCP URL | Official setup guide |
| :--- | :--- | :--- |
| Global | `https://kling.ai/mcp/plugin` | [Kling Global MCP guide](https://kling.ai/app/mcp/guide) |
| China | `https://klingai.com/mcp/plugin` | [Kling China MCP guide](https://klingai.com/app/mcp/guide) |

Both endpoints use OAuth. Use a TRAE version that supports MCP OAuth and finish the authorization flow in TRAE. Do not put access tokens, cookies, or authorization headers in the MCP configuration.

## Add it to TRAE

1. Open **Settings → MCP** and choose **Add → Manual configuration**.
2. Add **one** configuration below, matching your Kling account region. Keep the regional endpoints separate.
3. Save, then complete the OAuth authorization prompt in TRAE.

Global:

```json
{
  "mcpServers": {
    "kling-ai-global-plugin": {
      "url": "https://kling.ai/mcp/plugin"
    }
  }
}
```

China:

```json
{
  "mcpServers": {
    "kling-ai-china-plugin": {
      "url": "https://klingai.com/mcp/plugin"
    }
  }
}
```

TRAE documents remote HTTP MCP configuration and its built-in MCP marketplace. TRAE release notes also document OAuth authorization support for MCP servers. If OAuth is not offered, update TRAE and consult the current Kling setup guide.

## Example prompts

- Planning only: “Help me plan a 10-second product video with three shots. List the Kling tools available to my account, draft the shot plan, and wait for approval before generating anything.”
- After reviewing the plan and explicitly approving generation: “Generate the approved 10-second video using the connected Kling account.”

Available tools and models depend on the live MCP schema and account. Image/video generation uses credits from the connected Kling account. Review the operation and expected cost in Kling before approving generation; do not retry a failed task without reviewing its status.

## Official references

- [Kling Global MCP setup guide](https://kling.ai/app/mcp/guide)
- [Kling China MCP setup guide](https://klingai.com/app/mcp/guide)
- [TRAE: Add MCP Servers](https://docs.trae.cn/ide_add-mcp-servers)
- [TRAE: Add remote MCP servers](https://docs.trae.cn/work_remote-mcp-server)
- [TRAE MCP OAuth support release note](https://forum.trae.cn/t/topic/13259)
