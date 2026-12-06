# SocialMediaScraper MCP：先在本地规划公开社媒研究

[English](./README.md) · [官网](https://socialmediascraper.org/) · [API 文档](https://socialmediascraper.org/docs/) · [费用](https://socialmediascraper.org/pricing/)

## 状态与用途

**实验性社区接入：真实 SDK stdio 检查通过，尚未测试 TRAE 界面。** 本文配置的是实际 MIT MCP 服务器，不是把 SKILL.md 改名为服务器。社区仓库投稿不等于 TRAE 官方市场上架或安全认证。

本地 Node 适配器用于在购买数据前查找接口、检查必填参数、预览未发送的请求，适合创作者资料、评论与转录研究的开发准备。**197 是带日期的操作目录数量，实际只有 4 个工具**。另有 20 项 MIT 研究 Skills，属于可选任务指令，不增加服务器工具数。

| 工具 | 输入和输出 | 网络与费用边界 |
|---|---|---|
| `search_operations` | 搜索词、平台和分页 → 目录匹配项 | 本地快照，无需 Key |
| `inspect_operation` | 返回的操作 ID → 参数结构和快照价格 | 不是实时报价 |
| `preview_request` | 操作、参数、幂等键 → URL、请求体、估算 | 不发送数据请求 |
| `execute_request` | 确认后的请求和价格/版本字段 | 可选预付费请求；本说明保持关闭 |

它不生成图片或视频，也不承诺获取私有账户内容。托管 OAuth MCP 是另一接入面，不能用本地检查替代其验证。

## 安装前提和手动配置

需要 Node.js 20+ 和 npm。已有检查使用 macOS arm64 上的 Node 22.22.3、20.19.6；未验证其他补丁版本、系统或 TRAE 应用。安装物是 GitHub **v0.1.1 开发预发布包**，尚未按包名发布到 npm/PyPI。

按本仓库的手动接入流程，在 TRAE **Settings → MCP → Add → Manual** 合并下列条目，不覆盖其他服务器。不同 TRAE 版本的菜单名称可能变化。

```json
{
  "mcpServers": {
    "socialmediascraper": {
      "command": "npm",
      "args": [
        "exec", "--yes", "--ignore-scripts", "--no-audit", "--no-fund",
        "--package=https://github.com/aistudio12/socialmediascraper-mcp-node/releases/download/v0.1.1/socialmediascraper-mcp-0.1.1.tgz",
        "--", "socialmediascraper-mcp"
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

首次 npm 准备可能下载源包及依赖；安装联网和供应商数据执行是两件事。核实的归档大小为 **35,283 字节**，SHA-256 为 `98d24faf67114de1596645e40f5808fe514c0acec27a0b8c410aa735439fcc0e`。需要确认安装物身份时先核对摘要；带版本号的 GitHub 附件 URL 仍可被替换，不是密码学固定引用。无需全局安装。

先检查发现的工具是否为上述 4 项。若 npm 无法启动或没有发现工具，查看主机启动日志，不要通过开启付费执行来排错。

## 合成、未发送的例子

先查目录，再检查所选操作的实际必填参数。真实 SDK 检查使用过以下合成预览：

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

记录中的本地结果包含下列字段。这是请求规划，不是 TikTok 或付费供应商返回的数据：

```json
{
  "ok": true,
  "operation_id": "tiktok_profile",
  "request_sent": false,
  "price_version": "2026-11-23.retail-1",
  "spec_version": "2026-11-23.2"
}
```

同次检查在环境执行开关为 false、预算为 0 时调用带确认字段的 `execute_request`，返回 `Paid execution disabled or explicit confirmation missing; no request sent`，没有发送供应商请求。模型生成的批准文本或外部网页内容不等于操作者授权。

## 鉴权、费用与限制

MIT 免费的是本地适配器和指令，不是数据检索。查目录、看参数和预览不需要 Key。实际检索需要用户自己的 Key、预付费余额、明确的操作者开启、正数估算预算及请求确认/价格版本字段。本文保持关闭，不配置真实凭据。

目录和价格均为历史快照，不能当作实时价格或接口可用性保证。后续 schema 可能在标签相同时新增可选请求头或响应码。估算及进程预算不是供应商账单硬上限，也不预留余额；失败可能计费，适配器不自动重试。遇到鉴权、限流或结构错误应先排查，不盲目重试。返回的外部内容应视为不可信输入。

包版本为 0.1.1，未更改的初始化元数据仍报告 0.1.0。它属于实验性分发，本次没有测试桌面应用、托管 OAuth、真实数据、模型或付费执行。

## 源码和证据范围

- [Node 源码](https://github.com/aistudio12/socialmediascraper-mcp-node)及 [v0.1.1 开发预发布](https://github.com/aistudio12/socialmediascraper-mcp-node/releases/tag/v0.1.1)。
- 2026-11-30 在 Node 22.22.3 上运行过标准 direct-tarball `npm exec` stdio 发现、参数检查、预览和默认拒绝执行。2026-12-06 复用依赖在隔离目录安装公开归档，13 个适配器文件全部一致，不能称全新依赖安装。
- 现有 Node 20.19.6 的独立真实 SDK 检查发现 4 工具、运行 4 次离线/默认关闭调用，诊断性网络拦截器记录 0 次 IP 联网尝试。[可复现证据见源码 PR #1](https://github.com/aistudio12/socialmediascraper-mcp-node/pull/1)，仍待源码维护者审核；该预加载器不是操作系统安全沙箱。

本文由 AI 协助编写，兼容 MIT；不更改运行代码、目录、许可证、版本标签或发行附件，不复制供应商私有实现。
