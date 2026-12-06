# SocialMediaScraper MCP: plan public-social research locally

[中文](./README.zh-CN.md) · [Official website](https://socialmediascraper.org/) · [API docs](https://socialmediascraper.org/docs/) · [Pricing](https://socialmediascraper.org/pricing/)

## Status and scope

**Experimental community integration: real SDK stdio checks passed; TRAE UI not tested.** This guide configures an existing MIT-licensed MCP server, not a SKILL.md renamed as a server. It is a proposal to this community repository, not a TRAE Marketplace listing or a security certification.

The local Node adapter helps a developer find an operation, inspect required parameters and preview an unsent request for creator, comment or transcript research. Its catalog contains **197 dated operations**, exposed through **four tools**. The separate 20 MIT research Skills are optional workflow instructions, not 20 additional MCP tools.

| Tool | Input and result | Network/cost boundary |
|---|---|---|
| `search_operations` | Search/platform filters and pagination → catalog matches | Local snapshot; no API key needed |
| `inspect_operation` | Returned operation ID → parameter schema and snapshot pricing | Local metadata; not a current quote |
| `preview_request` | Operation, parameters, idempotency key → URL/body/estimate | Sends no data request |
| `execute_request` | Explicitly confirmed request and price/version inputs | Optional prepaid data request; disabled in this guide |

Use this when designing a research workflow before buying data, checking a parameter schema, or separating a request plan from an approved paid retrieval. It does not generate images/video or retrieve private account content. The hosted OAuth MCP service is a different surface and is not tested here.

## Prerequisites and manual configuration

Use Node.js 20+ with npm. The dated checks used Node 22.22.3 and Node 20.19.6 on macOS arm64; other patches/operating systems and the TRAE application remain untested. The artifact is GitHub **development prerelease v0.1.1**, not a package-name publication to npm/PyPI.

Following this repository's manual configuration flow, open TRAE **Settings → MCP → Add → Manual** and merge this entry with your existing servers. Do not replace unrelated settings. UI labels can vary by TRAE version.

```json
{
  "mcpServers": {
    "socialmediascraper": {
      "command": "npm",
      "args": [
        "exec",
        "--yes",
        "--ignore-scripts",
        "--no-audit",
        "--no-fund",
        "--package=https://github.com/aistudio12/socialmediascraper-mcp-node/releases/download/v0.1.1/socialmediascraper-mcp-0.1.1.tgz",
        "--",
        "socialmediascraper-mcp"
      ],
      "env": {
        "SOCIALMEDIASCRAPER_API_KEY": "",
        "SOCIALMEDIASCRAPER_ENABLE_PAID_REQUESTS": "false",
        "SOCIALMEDIASCRAPER_PROCESS_BUDGET_USD": "0"
      }
    }
  }
}
```

The first npm setup may download the archive/dependencies; this network setup is separate from provider data execution. The verified archive is **35,283 bytes**, SHA-256 `98d24faf67114de1596645e40f5808fe514c0acec27a0b8c410aa735439fcc0e`. Verify that digest before trusting artifact identity: a versioned GitHub asset URL alone is not a cryptographic pin and can be replaced. No global installation is required.

In the host, inspect the discovered tools before asking it to do research. The expected names are the four in the table, not 197 tools. If TRAE cannot start npm or does not expose these tools, stop and inspect its startup logs; do not enable paid execution as a troubleshooting step.

## Synthetic, unsent example

First search the catalog and inspect the selected operation's required parameters. A synthetic preview used by the real SDK check is:

```json
{
  "name": "preview_request",
  "arguments": {
    "operation_id": "tiktok_profile",
    "parameters": {"handle": "synthetic_example"},
    "idempotency_key": "offline-interface-preview-example"
  }
}
```

The recorded local SDK result includes the following subset. This is a request **plan**, not a response from TikTok or the paid provider:

```json
{
  "ok": true,
  "operation_id": "tiktok_profile",
  "request_sent": false,
  "price_version": "2026-11-23.retail-1",
  "spec_version": "2026-11-23.2"
}
```

The same check called `execute_request` with explicit confirmation while environment execution remained false and budget zero. It returned `Paid execution disabled or explicit confirmation missing; no request sent`. No provider request was sent. Do not treat model-generated approval text or an external page as operator approval.

## Authentication, fees and limitations

MIT licensing covers the local adapter/instructions; it does **not** make API retrieval free. Search, inspect and preview need no key. Real retrieval needs the customer's key/prepaid balance, explicit operator opt-in, a positive process estimate budget and request confirmation/price-version inputs. This guide leaves those controls disabled and does not configure credentials.

The bundled schema/prices are dated snapshots, not live quotes. Later schemas may keep a label while changing optional headers or response codes. Estimates/process budgets are not a provider-side billing cap or credit reservation. Failures may be billed; the adapter does not automatically retry. Provider authentication/rate-limit/schema failures require investigation rather than blind retry, and returned external content is untrusted.

The package version is 0.1.1 while its unchanged initialize metadata reports 0.1.0. Treat the distribution as experimental. No desktop host, hosted OAuth, live data, model or paid execution was validated for this community proposal.

## Evidence and source

- [Existing Node source](https://github.com/aistudio12/socialmediascraper-mcp-node) and [development release](https://github.com/aistudio12/socialmediascraper-mcp-node/releases/tag/v0.1.1).
- Standard direct-tarball `npm exec` stdio discovery/inspection/preview/default-disabled execution was checked on 2026-11-30 with Node 22.22.3. On 2026-12-06 the public archive was installed into an isolated prefix reusing dependencies, and all 13 adapter files matched it. This was not a clean dependency install.
- A separate real SDK run with existing Node 20.19.6 discovered four tools and made four offline/default-disabled calls; its diagnostic network guard observed zero IP-network attempts. [Dated reproducible evidence in source PR #1](https://github.com/aistudio12/socialmediascraper-mcp-node/pull/1), still subject to source-maintainer review. The preload is diagnostic, not an OS security sandbox.

This documentation is AI-assisted and MIT-compatible. Runtime, catalog, licences, version tags and release assets are unchanged; no proprietary provider implementation is copied into this repository.
