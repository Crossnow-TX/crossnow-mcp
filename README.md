# CrossNow Website MCP Server

**CrossNow (踏雪科技)** is a life-science cloud platform and AI platform founded in China by the founding team behind a leading global life-science cloud vendor's China CRM product, with 20+ years in life-science digitalization. This remote MCP server lets AI agents query CrossNow's bilingual (Chinese + English) company profile, pharmaceutical commercial products, CrossNow Insights (踏雪科技观察) articles, and site navigation in real time.

- **Remote endpoint (Streamable HTTP)**: `https://www.crossnow.cn/mcp/`
- **Official MCP Registry**: `io.github.Davidlixf/crossnow-website` (v1.1.2)
- **Glama listing**: https://glama.ai/mcp/connectors/io.github.Davidlixf/crossnow-website
- **No authentication required** for public product & company tools.

## Quick Start

### One-click install

- [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=crossnow-website&config=eyJ0eXBlIjoiaHR0cCIsInVybCI6Imh0dHBzOi8vd3d3LmNyb3Nub3cuY24vbWNwLyJ9)
- [Add to VS Code](vscode:mcp/install?%7B%22name%22%3A%22crossnow-website%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.crossnow.cn%2Fmcp%2F%22%7D)

### Manual configuration

```json
{
  "mcpServers": {
    "crossnow-website": {
      "type": "http",
      "url": "https://www.crossnow.cn/mcp/"
    }
  }
}
```

Works with Claude (Settings → Connectors → Add custom connector), Cursor, VS Code / GitHub Copilot, Cherry Studio, LobeChat, Codex, and any MCP client supporting Streamable HTTP.

## Tools (Bilingual: Chinese + English)

| Tool | Description | Parameters |
|---|---|---|
| `get_company_info` | 踏雪科技公司概况（中英双语）：定位、口号、联系方式、代表客户。 / Company profile of CrossNow (bilingual): positioning, slogan, contacts, key clients. | — |
| `list_products` | 列出踏雪科技全部产品的摘要（中英双语）。 / List all CrossNow products with bilingual summaries. | — |
| `get_product` | 按 slug 获取单个产品完整信息（中英双语）。 / Get full bilingual details for one product by slug. | `slug`: `crossnow` \| `zhuoying` \| `creport` \| `crossdata` \| `summer-ai` |
| `list_pages` | 官网页面导航（路径 + 简介），用于发现更多内容。 / Website page navigation (path + description) for content discovery. | — |
| `list_insights` | 检索「踏雪科技观察」已发布文章列表（按发布时间倒序，不含正文）。 / Search published CrossNow Insights articles (metadata only, newest first). | `q` (keyword, optional), `tag` (optional), `limit` (default 20, max 100) |
| `get_insight` | 按 slug 获取「踏雪科技观察」单篇文章完整内容（Markdown 正文 + 元数据 + 原文链接 + 署名转载许可）。 / Get full Markdown content, metadata and citation license of an Insights article. | `slug` (article slug from `list_insights`) |

## Other Machine Interfaces

- **Product catalog JSON**: `https://www.crossnow.cn/api/v1/catalog` (`?lang=zh|en`; single product: `/api/v1/catalog/{slug}`)
- **English site guide**: `https://www.crossnow.cn/llms-en.txt`
- **中文站点说明**: `https://www.crossnow.cn/llms.txt`
- **Full Chinese site content (RAG)**: `https://www.crossnow.cn/llms-full.txt`
- **Pharma CRM vendor comparison**: `https://www.crossnow.cn/compare`

---

## 中文说明

**踏雪科技（CrossNow）** 是由全球领先生命科学云平台中国核心产品创始团队在中国创建的生命科学云平台和 AI 平台。本远程 MCP 服务让 AI 智能体以工具调用方式实时获取踏雪科技的中英双语公司信息、医药商业化产品信息、「踏雪科技观察」专栏文章与站点导航。

- **远程端点（Streamable HTTP）**：`https://www.crossnow.cn/mcp/`（无需鉴权，直接连接）
- **产品目录 JSON**：`https://www.crossnow.cn/api/v1/catalog`（支持 `?lang=zh|en`）
- **中文说明**：`https://www.crossnow.cn/llms.txt` ｜ **English**: `https://www.crossnow.cn/llms-en.txt`

### 工具列表

| 工具 | 说明 |
|---|---|
| `get_company_info` | 公司概况：定位、口号、联系方式、代表客户 |
| `list_products` | 全部产品摘要（CrossNow 平台、卓盈 CRM、小夏 Agent、Creport 数据引擎、CrossData） |
| `get_product` | 单产品中英双语详情，slug：`crossnow` / `zhuoying` / `creport` / `crossdata` / `summer-ai` |
| `list_pages` | 官网页面导航 |
| `list_insights` | 检索「踏雪科技观察」已发布文章列表（按发布时间倒序，不含正文），可选 `q` 关键词、`tag` 标签、`limit` 条数（默认 20，最大 100） |
| `get_insight` | 按 `slug` 获取「踏雪科技观察」单篇文章完整内容（Markdown 正文 + 元数据 + 原文链接 + 署名转载许可） |

## License

MIT
