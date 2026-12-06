<div align="center">

# touched-page / mcp

[touched.page](https://touched.page) 与自建 [`touched-node`](https://github.com/touched-page/touched-node) 的官方 MCP 服务，让 Claude、Cursor、OpenCode 直接读取你的个人媒体库与品味画像。

[![CI](https://github.com/touched-page/mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/touched-page/mcp/actions/workflows/ci.yml) [![MCP](https://img.shields.io/badge/MCP-Remote%20%2B%20Local-2563EB)](https://modelcontextprotocol.io) [![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-3B82F6)](./LICENSE) [![Docs](https://img.shields.io/badge/docs-touched--page.github.io-0F172A)](https://touched-page.github.io/guide/mcp)

[English](./README.md) | 简体中文 | [MCP 指南](https://touched-page.github.io/zh/guide/mcp) | [开放协议](https://touched-page.github.io/zh/guide/protocol)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/library-light.png" />
  <img alt="通过 MCP 接入 AI 助手的 touched.page 个人媒体库" src="https://touched-page.github.io/screenshots/zh/library-light.png" />
</picture>

---

## 核心功能

- **基于真实品味获得推荐**：让 AI 直接读取你在游戏、影视、书籍与音乐上的五档评分与代表作。
- **对话中查库与整理**：检索作品、查看评价、浏览关注动态、更新打分并管理主题清单。
- **安全起草随笔**：让 AI 结合库中作品协助起草随笔，草稿始终保存为私密状态，由你审阅后再手动发布。
- **远程免安装或本地运行**：可直接填写 `https://touched.page/mcp`（或自建节点的 `/mcp`），也可通过 `npx -y github:touched-page/mcp` 在本机运行。
- **内置隐私边界**：只读密钥无法执行写入，绝不暴露邮箱、登录凭据或私密静音列表，读取外部节点仅允许公开 HTTPS 地址。

## 三步快速接入

1. 在 `https://touched.page/settings` 创建一把 API 密钥（`tp_live_...`）；连接自建 `touched-node` 则使用 `OWNER_KEY`。
2. 将以下配置加入你的 AI 客户端：

**Cursor（`.cursor/mcp.json`）/ OpenCode（远程免安装）：**

```json
{
  "mcpServers": {
    "touched": {
      "url": "https://touched.page/mcp",
      "headers": { "Authorization": "Bearer tp_live_your_api_key" }
    }
  }
}
```

**Claude Desktop（`claude_desktop_config.json`，本地运行）：**

```json
{
  "mcpServers": {
    "touched": {
      "command": "npx",
      "args": ["-y", "github:touched-page/mcp"],
      "env": {
        "TOUCHED_BASE_URL": "https://touched.page",
        "TOUCHED_API_KEY": "tp_live_your_api_key"
      }
    }
  }
}
```

3. 直接向 AI 提问：「调用 `get_taste_profile` 看看我打最高档的游戏，跨媒介给我推荐三本小说或唱片。」

## 提供的 12 个工具

- **读取**：`get_taste_profile`、`list_my_library`、`search_works`、`get_work_reviews`、`get_following_feed`、`list_my_topics`、`list_posts`、`get_post`、`read_public_node`
- **写入**：`save_work_review`、`manage_topic`、`draft_post`（始终保存为私密草稿）

## 文档与本地开发

- 官方网站：[https://touched.page](https://touched.page)
- 完整工具说明、权限与提问示例：[在线 MCP 指南](https://touched-page.github.io/zh/guide/mcp)

```bash
pnpm install --frozen-lockfile && pnpm typecheck && pnpm build && pnpm test
```

## 生态仓库

| 仓库 | 协议 | 用途 | 文档 |
| --- | --- | --- | --- |
| [`touched-page/touched-app`](https://github.com/touched-page/touched-app) | `AGPL-3.0` | 跨平台客户端（`touched`，支持 Windows、macOS、Linux、Android 与 iOS），支持离线阅读、本机游戏扫描、系统分享入库、本地海报导出与节点切换 | [客户端指南](https://touched-page.github.io/zh/guide/app) · [下载版本](https://github.com/touched-page/touched-app/releases) |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | `AGPL-3.0` | 单人自建个人媒体库与博客节点，支持 Docker 一键启动、RSS、`touched.json` 与内置 MCP | [自建文档](https://touched-page.github.io/zh/guide/self-hosting) |
| [`touched-page/catalog-edge`](https://github.com/touched-page/catalog-edge) | `AGPL-3.0` | 独立 Cloudflare Worker，用于站内目录搜索与粘贴链接自动读取作品信息 | [一键部署](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | `AGPL-3.0` | 可选 Chrome / Edge 浏览器扩展，浏览作品页时一键打分、归类与入库 | [扩展指南](https://touched-page.github.io/zh/guide/extension) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | `Apache-2.0` | 可自由定制的 Vercel 个人博客模板与可嵌入任意网页的 `<touched-work-card>` 卡片 | [前端模板](https://touched-page.github.io/zh/guide/frontend) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | `Apache-2.0` | 浏览器扩展的社区纯 JSON 站点规则目录 | [提交规则](https://touched-page.github.io/zh/guide/extension#%E6%8F%90%E4%BA%A4%E4%BD%A0%E7%9A%84%E7%AB%99%E7%82%B9%E8%A7%84%E5%88%99) |
| [`touched-page/mcp`](https://github.com/touched-page/mcp) | `Apache-2.0` | 官方 MCP 服务，让 Claude、Cursor、OpenCode 直接读取你的个人库与品味画像 | [MCP 指南](https://touched-page.github.io/zh/guide/mcp) |
| [`touched-page/feedback`](https://github.com/touched-page/feedback) | — | `touched.page` 公开问题反馈与功能建议 | [提交反馈](https://github.com/touched-page/feedback/issues) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | `Apache-2.0` | 官方网站、使用指南、开放协议文档与在线工具 | [中文文档](https://touched-page.github.io/zh/) · [协议演练场](https://touched-page.github.io/zh/guide/protocol#%E5%9C%A8%E7%BA%BF%E5%8D%8F%E8%AE%AE%E6%A0%A1%E9%AA%8C%E4%B8%8E%E9%A2%84%E8%A7%88%E6%BC%94%E7%BB%83%E5%9C%BA) |
| [`touched-page/.github`](https://github.com/touched-page/.github) | `Apache-2.0` | 组织主页与公开仓库导航 | [中文简介](https://github.com/touched-page/.github/blob/main/profile/README.zh-CN.md) |

## 开源协议

本项目采用 [Apache-2.0](./LICENSE) 开源（详见 [NOTICE](./NOTICE)）。
