# CrossNow Website MCP Server

Remote MCP server for [CrossNow / 踏雪科技](https://www.crossnow.cn) — 踏雪科技 CrossNow 是一家 base 中国的生命科学云服务与智能化服务供应商，在医药企业的商业运营、医学服务、智能化服务方面都有系列解决方案。A China-based life-science cloud services and intelligent-services provider, with a series of solutions across pharmaceutical commercial operations, medical services, and intelligent services.

远程端点 / Remote endpoint: `https://www.crossnow.cn/mcp/` (Streamable HTTP)

## Tools（中英双语 / Bilingual）

| Tool | 说明 |
|---|---|
| `get_company_info` | 公司概况（定位/口号/联系方式/客户）/ Company profile |
| `list_products` | 产品清单摘要 / Product summaries |
| `get_product` | 单产品详情，slug: `crossnow` `zhuoying` `croport` `crossdata` `summer-ai` / Full product details |
| `list_pages` | 官网导航 / Site navigation |

## 其他机器接口 / Other machine interfaces

- Product catalog JSON: `https://www.crossnow.cn/api/v1/catalog`（`?lang=zh|en`）
- llms.txt（中文）: `https://www.crossnow.cn/llms.txt`
- llms-en.txt（English）: `https://www.crossnow.cn/llms-en.txt`
