<div align="center">

# touched-page/mcp

**[touched.page](https://touched.page) 与 [`touched-node`](https://github.com/touched-page/touched-node) 官方 Model Context Protocol (MCP) 服务端。**

[![CI](https://github.com/touched-page/mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/touched-page/mcp/actions/workflows/ci.yml) [![MCP](https://img.shields.io/badge/protocol-MCP%20Streamable%20HTTP%20%2B%20stdio-2563EB)](https://modelcontextprotocol.io) [![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-3B82F6)](./LICENSE) [![Docs](https://img.shields.io/badge/docs-touched--page.github.io-0F172A)](https://touched-page.github.io/guide/mcp)

[English](./README.md) | 简体中文 | [MCP 接入指南](https://touched-page.github.io/zh/guide/mcp) | [开放协议](https://touched-page.github.io/zh/guide/protocol)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/library-light.png" />
  <img alt="touched.page 个人媒体库与五档品味画像（可通过 MCP 读写）" src="https://touched-page.github.io/screenshots/zh/library-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/topic-share-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/topic-share-light.png" />
  <img alt="touched.page 歌单式 /t/:id 主题排榜墙（96px 左侧胶囊列与 88x132px 只读海报）" src="https://touched-page.github.io/screenshots/zh/topic-share-light.png" />
</picture>

---

将你的跨媒介个人媒体库（游戏、影视动画、书籍、音乐）、主观五档品味画像、Tab 3 个人覆盖信息、歌单式 `/t/:id` 主题清单与随笔（正文支持实时水合 `<touched-work-card>`）安全接入 Claude Desktop、Cursor、OpenCode、OpenChamber、Windsurf 等任意 MCP 客户端。

同时支持两种运行方式：
- **免安装远程 Streamable HTTP**：`https://touched.page/mcp` 与任意自建 `touched-node`（`/mcp`）原生内置；
- **本地 `stdio` CLI**：通过 `npx -y github:touched-page/mcp` 在本地运行。

## 架构示意

```mermaid
flowchart LR
  Client["Claude Desktop / Cursor / OpenCode / OpenChamber"] -->|远程 Streamable HTTP| Remote["https://touched.page/mcp\n或 https://your-node/mcp"]
  Client -->|本地 stdio CLI| Stdio["npx github:touched-page/mcp"]
  Stdio -->|Bearer API Key / OWNER_KEY| API["touched.page 或 touched-node API"]
  Remote --> API
  Remote -. "SSRF 防护 HTTPS 直读" .-> Peer["任意公开 /touched.json 节点"]
  Stdio -. "SSRF 防护 HTTPS 直读" .-> Peer
```

## 5 行配置快速接入

在 **`https://touched.page/settings`** 生成 API Key（自建 `touched-node` 则使用环境变量 `OWNER_KEY`）。

### 方式 A — 远程 Streamable HTTP（推荐，免安装）

**Cursor (`.cursor/mcp.json`) / OpenCode / OpenChamber：**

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

### 方式 B — 本地 `stdio`（Claude Desktop 等桌面客户端）

**Claude Desktop (`claude_desktop_config.json`)：**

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

### 方式 C — 接入自建 `touched-node`

将 `url` 改为 `https://your-node.example.com/mcp`（本地运行则为 `http://127.0.0.1:4411/mcp`），Bearer Token 填写你的 `OWNER_KEY` 即可。

## 工具一览（12 个安全工具）

| 工具名 | 类型 | 所需权限 | 说明 |
| --- | --- | --- | --- |
| `get_taste_profile` | 只读 | `read:self` / `OWNER_KEY` | 高信噪比品味摘要（五档标签、Tier 5/4/1 代表作、媒介分布、公开主题清单），自动排除私密、归档与未打分（`ready`）条目 |
| `list_my_library` | 只读 | `read:self` / `OWNER_KEY` | 按档位（1..5）、系统清单、媒介分类、主题、标签或关键词筛选个人媒体库，并返回 Tab 3 个人覆盖信息（默认排除归档与私密） |
| `search_works` | 只读 | 公开 / 可选 Bearer | 跨语言搜索 WorkDB（标题、多语言别名、创作者、84 个认证来源键） |
| `get_work_reviews` | 只读 | 公开 / 可选 Bearer | 读取作品详情、社区共识 `#tag`（`>= 3` 人使用）与公开评价（严格仅含 `1..5` 分评价，排除未打分/`ready` 条目），支持 `taste`、`latest`、`top` 排序 |
| `get_following_feed` | 只读 | `read:self` / 可选 Bearer | 读取「推荐」或「关注」动态流（评价与随笔）及白盒推荐理由（排除未打分/`ready` 条目） |
| `list_my_topics` | 只读 | `read:self` / `OWNER_KEY` | 列出个人主题清单、可见性、条目数与 `/t/:publicId` 分享链接（画廊胶囊排榜墙） |
| `list_posts` | 只读 | `read:self` / `OWNER_KEY` | 列出个人随笔（鉴权后包含私密草稿） |
| `get_post` | 只读 | 公开 / `read:self` | 读取单篇随笔（或自己的私密草稿）完整 Markdown 正文与关联作品 |
| `read_public_node` | 只读 | 无需鉴权 | 读取并汇总任意公开 `https://.../touched.json` 开放协议节点（内置严格 SSRF 防护） |
| `save_work_review` | 写入 | `mark:write` / `OWNER_KEY` | 为已有作品打分（1..5）、写评价、加 `#tag` 标签、修改系统清单/主题归属或可见性 |
| `manage_topic` | 写入 | `topics:write` / `OWNER_KEY` | 创建或更新主题清单（`public` / `unlisted` / `private`）并增删或评分主题内作品 |
| `draft_post` | 写入 | `articles:write` / `OWNER_KEY` | 创建关联 0–N 部作品的 Markdown 随笔（正文内可实时水合 `<touched-work-card>`）。**强不变量：始终以 `visibility: "private"` 草稿保存** |

## 隐私与安全不变量

1. **随笔起草强制私密**：`draft_post` 始终写入 `visibility: "private"`，AI 无法绕过人工审阅直接公开发布随笔。
2. **零敏感信息暴露**：绝不返回用户邮箱、OAuth 绑定凭据、私密屏蔽列表（`user_mutes`）或会话 Token。
3. **零破坏性工具**：不提供删除账号或批量清空媒体库的危险工具。
4. **`read_public_node` 严格防 SSRF**：仅允许 `https://`，拒绝回环/内网 RFC1918/链路本地/云元数据 IP 及 DNS 解析结果（含重定向每跳复检），限制 5 秒超时与 512 KB 体积上限。
5. **严格权限隔离**：只读 API Key（`read:self`）调用写入工具时明确返回 HTTP `403`。

## 本地开发

```bash
pnpm install --frozen-lockfile
pnpm typecheck
pnpm build
pnpm test
```

## 开源生态矩阵

| 仓库 | 协议 | 定位 | 文档与在线工具 |
| --- | --- | --- | --- |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | `AGPL-3.0` | 单人自建个人媒体库与博客（评价 + 随笔），内置嵌入式 PGlite / PostgreSQL、`/t/:id` 主题页与 `/mcp`，可选对接独立 [`catalog-edge`](https://github.com/touched-page/catalog-edge) | [自建部署](https://touched-page.github.io/zh/guide/self-hosting) · [系统架构](https://touched-page.github.io/zh/guide/architecture) |
| [`touched-page/catalog-edge`](https://github.com/touched-page/catalog-edge) | `AGPL-3.0` | 独立 Cloudflare Worker 目录边缘服务：覆盖 84 个认证来源的防 SSRF 链接解析（`/v1/extract`）、免密钥与中日韩书库联邦搜索及可选 HMAC `catalogSig` 签名（零运行时依赖） | [一键部署](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge) · [系统架构](https://touched-page.github.io/zh/guide/architecture) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | `AGPL-3.0` | 可选 Chrome / Edge（MV3）采集伴侣，用于 Cloudflare/WAF/需登录站点与浏览时一键收录（`84` 个认证来源 + `v1.2.0` 12 站点 14 条声明式规则） | [扩展指南](https://touched-page.github.io/zh/guide/extension) · [规则校验器](https://touched-page.github.io/zh/guide/extension#%E5%9C%A8%E7%BA%BF%E8%A7%84%E5%88%99%E5%8C%85%E6%A0%A1%E9%AA%8C%E4%B8%8E-url-%E6%B5%8B%E8%AF%95%E5%99%A8) |
| [`touched-page/touched-android`](https://github.com/touched-page/touched-android) | `AGPL-3.0` | 轻量级 Android 薄壳客户端（桌面短名 `touched`），配合 Mobile PWA `/share` 与 [`catalog-edge`](https://github.com/touched-page/catalog-edge)，支持系统分享直收、端侧零跨域桥接与原生软切页 | [Android 客户端](https://touched-page.github.io/zh/guide/android) · [下载 APK](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | `Apache-2.0` | 零数据库 Vercel 独立前端模板（`我 · 随笔 · 库`）与 `<touched-work-card>` 独立嵌入卡片 | [前端与卡片](https://touched-page.github.io/zh/guide/frontend) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | `Apache-2.0` | 社区声明式站点规则商店注册表（`registry.json` + 自动 ReDoS/徽标/Schema 校验） | [提交规则 PR](https://touched-page.github.io/zh/guide/extension#%E6%8F%90%E4%BA%A4%E4%BD%A0%E7%9A%84%E7%AB%99%E7%82%B9%E8%A7%84%E5%88%99) |
| [`touched-page/mcp`](https://github.com/touched-page/mcp) | `Apache-2.0` | 官方 Model Context Protocol (MCP) 服务端（远程 Streamable HTTP `/mcp` + 本地 `stdio` CLI，12 个安全工具） | [MCP 指南](https://touched-page.github.io/zh/guide/mcp) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | `Apache-2.0` | 官方网站、产品理念、系统架构、`touched.json v1` 演练场与规则/徽标校验器 | [中文文档](https://touched-page.github.io/zh/) · [协议演练场](https://touched-page.github.io/zh/guide/protocol#%E5%9C%A8%E7%BA%BF%E5%8D%8F%E8%AE%AE%E6%A0%A1%E9%AA%8C%E4%B8%8E%E9%A2%84%E8%A7%88%E6%BC%94%E7%BB%83%E5%9C%BA) |
| [`touched-page/.github`](https://github.com/touched-page/.github) | `Apache-2.0` | 开源组织主页、全生态 9 仓导航与社区协作约定 | [English](https://github.com/touched-page) · [简体中文](https://github.com/touched-page/.github/blob/main/profile/README.zh-CN.md) |

## 开源协议

本项目采用 [Apache License 2.0](./LICENSE) 开源（详见 [NOTICE](./NOTICE)）。
