# Tomako

Tomako is an all-in-one AI marketing agent that proactively discovers your next growth opportunity and executes it for you, with 100+ built-in marketing tools.

## Connect from TRAE

Use a Tomako account with a product you are allowed to connect. In TRAE's MCP settings, add a custom Streamable HTTP server using the following configuration. If you already have other servers, add only the `tomako` entry under `mcpServers`.

```json
{
  "mcpServers": {
    "tomako": {
      "type": "http",
      "url": "https://tomako.ai/api/mcp"
    }
  }
}
```

For [TRAE CLI](https://docs.trae.cn/cli_mcp), add this block to `traecli.toml` instead.

```toml
[mcp_servers.tomako]
url = "https://tomako.ai/api/mcp"
```

Run `traecli mcp login tomako` in the CLI or use the client's sign-in prompt. Review the requested access on tomako.ai and choose the product you intend to share. Check the connection with `/mcp`. The hosted endpoint requires OAuth. Sign-in and tool calls from TRAE have not been verified. If authorization fails, stop and check client support for OAuth Client ID Metadata Documents (CIMD). Never paste tokens into chat.

Try this in a chat with MCP enabled.

> Use Tomako to identify the connected product and its audience. Draft a launch brief with an audience, a key message and a call to action. Keep the draft in this chat.

## 中文

Tomako 是专为营销打造的全能 AI Agent，内置 100 多个营销工具，主动为你发现下一步有价值的增长机会，并帮你落地。

在 TRAE 的 MCP 设置中添加自定义 HTTP 服务。已有其他服务时只需合并上方 JSON 中的 `tomako` 条目。使用 TRAE CLI 时，把上方 TOML 片段加入 `traecli.toml`，运行 `traecli mcp login tomako`。在 tomako.ai 核对权限并选择要连接的产品，使用 `/mcp` 查看连接情况。尚未在 TRAE 中完成授权和调用验证。若授权失败，请检查客户端是否支持 CIMD，不要向对话粘贴令牌。

> 请用 Tomako 查询已连接的产品和目标用户，起草一份包含受众、核心信息和行动号召的发布简报。只在对话里展示，不保存。

## Links

[Integration and usage terms](https://github.com/TomakoAI/tomako-agent-plugin#license) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=tomako) · [Privacy](https://tomako.ai/privacy-policy) · [Support](https://tomako.ai/contact)
