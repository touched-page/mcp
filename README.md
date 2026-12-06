<div align="center">

# touched-page / mcp

Official MCP server to connect your [touched.page](https://touched.page) or [`touched-node`](https://github.com/touched-page/touched-node) media library and taste profile to Claude, Cursor, and OpenCode.

[![CI](https://github.com/touched-page/mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/touched-page/mcp/actions/workflows/ci.yml) [![MCP](https://img.shields.io/badge/MCP-Remote%20%2B%20Local-2563EB)](https://modelcontextprotocol.io) [![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-3B82F6)](./LICENSE) [![Docs](https://img.shields.io/badge/docs-touched--page.github.io-0F172A)](https://touched-page.github.io/guide/mcp)

English | [简体中文](./README.zh-CN.md) | [MCP Guide](https://touched-page.github.io/guide/mcp) | [Open Protocol](https://touched-page.github.io/guide/protocol)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/library-light.png" />
  <img alt="touched.page personal media library accessible through MCP" src="https://touched-page.github.io/screenshots/en/library-light.png" />
</picture>

---

## What You Can Do

- **Get recommendations from your real taste**: Let your AI assistant read your 5-tier rankings and favorite works across games, films, books, and music.
- **Search and organize from chat**: Look up works, read community reviews, browse your following feed, rate works, and update topic lists.
- **Draft posts safely**: Ask your AI to outline or draft a blog post linked to works in your library—drafts are always saved privately so nothing publishes without your review.
- **Zero-install remote or local CLI**: Connect directly to `https://touched.page/mcp` (or your `touched-node` `/mcp`), or run locally via `npx -y github:touched-page/mcp`.
- **Privacy boundaries built in**: Read-only API keys cannot make edits, private mutes and login credentials are never exposed, and external node reads allow public HTTPS addresses only.

## Quick Start (3 Steps)

1. Create a scoped API key (`tp_live_...`) under `https://touched.page/settings` (or use your `OWNER_KEY` on a self-hosted `touched-node`).
2. Add the MCP server to your AI client:

**Cursor (`.cursor/mcp.json`) / OpenCode (Remote, zero install):**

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

**Claude Desktop (`claude_desktop_config.json`) (Local CLI):**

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

3. Ask your assistant: *"Read my `get_taste_profile` and recommend three novels or albums based on my top-tier games."*

## Available Tools (12)

- **Read**: `get_taste_profile`, `list_my_library`, `search_works`, `get_work_reviews`, `get_following_feed`, `list_my_topics`, `list_posts`, `get_post`, `read_public_node`
- **Write**: `save_work_review`, `manage_topic`, `draft_post` (always saves as a private draft)

## Documentation & Local Development

- Main site: [https://touched.page](https://touched.page)
- Full tool reference, scopes & prompt examples: [Online MCP Guide](https://touched-page.github.io/guide/mcp)

```bash
pnpm install --frozen-lockfile && pnpm typecheck && pnpm build && pnpm test
```

## Ecosystem

| Repository | License | What it does | Docs |
| --- | --- | --- | --- |
| [`touched-page/touched-app`](https://github.com/touched-page/touched-app) | `AGPL-3.0` | Cross-platform `touched` app for Windows, macOS, Linux, Android, and iOS with offline reading, local game scanning, share-to-add, local poster export, and node switching | [App Guide](https://touched-page.github.io/guide/app) · [Releases](https://github.com/touched-page/touched-app/releases) |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | `AGPL-3.0` | Self-hosted personal media library and blog with Docker, RSS, `touched.json`, and built-in MCP | [Self-Hosting](https://touched-page.github.io/guide/self-hosting) |
| [`touched-page/catalog-edge`](https://github.com/touched-page/catalog-edge) | `AGPL-3.0` | Cloudflare Worker for searching public catalogs and reading work details from pasted links | [1-Click Deploy](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | `AGPL-3.0` | Optional Chrome and Edge extension for one-click saving and rating while browsing | [Extension Guide](https://touched-page.github.io/guide/extension) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | `Apache-2.0` | Customizable Vercel personal blog template and embeddable `<touched-work-card>` widget | [Frontend Guide](https://touched-page.github.io/guide/frontend) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | `Apache-2.0` | Community directory of plain-JSON site capture rules for the browser extension | [Submit a Rule](https://touched-page.github.io/guide/extension#submit-a-site-rule-pr) |
| [`touched-page/mcp`](https://github.com/touched-page/mcp) | `Apache-2.0` | Official MCP server connecting your library and taste profile to Claude, Cursor, and OpenCode | [MCP Guide](https://touched-page.github.io/guide/mcp) |
| [`touched-page/feedback`](https://github.com/touched-page/feedback) | — | Public bug reports, product feedback, and feature requests for `touched.page` | [Open Issue](https://github.com/touched-page/feedback/issues) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | `Apache-2.0` | Official website, guides, open protocol docs, and browser tools | [Docs](https://touched-page.github.io/) · [Playground](https://touched-page.github.io/guide/protocol#interactive-protocol-playground) |
| [`touched-page/.github`](https://github.com/touched-page/.github) | `Apache-2.0` | Organization profile and repository directory | [Profile](https://github.com/touched-page) |

## License

Released under [Apache-2.0](./LICENSE) with [NOTICE](./NOTICE).
