# ZXKOL MCP

ZXKOL provides an official Streamable HTTP MCP endpoint for creator discovery and social-media data workflows.

- Endpoint: <https://zxkol.com/api/mcp>
- Documentation: <https://zxkol.com/docs>

## Configure in TRAE

Add the following server configuration in TRAE MCP settings. Replace the placeholder with your own ZXKOL API key when required; do not commit credentials.

```json
{
  "mcpServers": {
    "zxkol": {
      "type": "http",
      "url": "https://zxkol.com/api/mcp",
      "headers": {
        "Authorization": "Bearer zxk_live_YOUR_KEY"
      }
    }
  }
}
```

The endpoint also supports keyless discovery for the MCP tools documented by ZXKOL.

## Example

After connecting, ask your MCP client to use the `find` tool to discover a relevant endpoint, then use `describe` to inspect its input schema before making a request. See the [official documentation](https://zxkol.com/docs) for current setup and capability details.
