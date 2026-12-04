<div align="center">

# touched-page/mcp

**Official Model Context Protocol (MCP) server for [touched.page](https://touched.page) & [`touched-node`](https://github.com/touched-page/touched-node).**

[![CI](https://github.com/touched-page/mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/touched-page/mcp/actions/workflows/ci.yml) [![MCP](https://img.shields.io/badge/protocol-MCP%20Streamable%20HTTP%20%2B%20stdio-2563EB)](https://modelcontextprotocol.io) [![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-3B82F6)](./LICENSE) [![Docs](https://img.shields.io/badge/docs-touched--page.github.io-0F172A)](https://touched-page.github.io/guide/mcp)

English | [简体中文](./README.zh-CN.md) | [MCP Guide](https://touched-page.github.io/guide/mcp) | [Open Protocol](https://touched-page.github.io/guide/protocol)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/library-light.png" />
  <img alt="touched.page Personal Media Library and 5-tier taste profile accessible over MCP" src="https://touched-page.github.io/screenshots/en/library-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/topic-share-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/topic-share-light.png" />
  <img alt="touched.page /t/:id Gallery Pill Tier Wall (96px pill lane + compact 88x132px posters) manageable over MCP" src="https://touched-page.github.io/screenshots/en/topic-share-light.png" />
</picture>

---

Connect your cross-medium Personal Media Library (games, film/TV, books, audio), 5-tier taste profile, Tab 3 personal overlays, shareable `/t/:id` topics, and Markdown posts (with live-hydrated inline `<touched-work-card>` embeds) directly to Claude Desktop, Cursor, OpenCode, OpenChamber, Windsurf, or any MCP-compatible AI client.

Supports **both**:
- **Zero-install Remote Streamable HTTP** built into `https://touched.page/mcp` and every self-hosted `touched-node` (`/mcp`);
- **Local `stdio` CLI** (`npx -y github:touched-page/mcp`) for desktop clients that run local MCP processes.

## Architecture

```mermaid
flowchart LR
  Client["Claude Desktop / Cursor / OpenCode / OpenChamber"] -->|Remote Streamable HTTP| Remote["https://touched.page/mcp\nor https://your-node/mcp"]
  Client -->|Local stdio CLI| Stdio["npx github:touched-page/mcp"]
  Stdio -->|Bearer API Key / OWNER_KEY| API["touched.page or touched-node API"]
  Remote --> API
  Remote -. "SSRF-hardened HTTPS" .-> Peer["Any public /touched.json node"]
  Stdio -. "SSRF-hardened HTTPS" .-> Peer
```

## 5-Line Quick Connect

Generate an API key under **`https://touched.page/settings`** (or use your `OWNER_KEY` on a self-hosted `touched-node`).

### Option A — Remote Streamable HTTP (Recommended, Zero Install)

**Cursor (`.cursor/mcp.json`) / OpenCode / OpenChamber:**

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

### Option B — Local `stdio` (`Claude Desktop` / Any Local MCP Host)

**Claude Desktop (`claude_desktop_config.json`):**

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

### Option C — Self-Hosted `touched-node`

Point `url` to `https://your-node.example.com/mcp` (or set `TOUCHED_BASE_URL=http://127.0.0.1:4411`) and pass your `OWNER_KEY` as the Bearer token.

## Curated Tool Reference (12 Safe Tools)

| Tool | Access | Scope / Auth | Description |
| --- | --- | --- | --- |
| `get_taste_profile` | Read | `read:self` / `OWNER_KEY` | Token-efficient taste summary (tier labels, Tier 5/4/1 signature works, category breakdown, public topics). Excludes private, archived & unrated (`ready`) works. |
| `list_my_library` | Read | `read:self` / `OWNER_KEY` | Filter library by `tier` (1..5), `systemList`, `category`, `topicId`, `tag`, or `q` with Tab 3 personal overlays (`customTitle`, `customCategory`, `customSubtype`, `customCreator`, `customReleaseYear`, `customNsfw`). Default excludes `archive` & `private`. |
| `search_works` | Read | Public / Optional Bearer | Cross-language WorkDB search across titles, aliases, creators, and source keys across `84` verified sources. |
| `get_work_reviews` | Read | Public / Optional Bearer | Work metadata, community consensus `#tag` pills (`>= 3` taggers), and public reviews (`1..5` rated only; strictly excludes unrated/`ready` entries) sorted by `taste`, `latest`, or `top`. |
| `get_following_feed` | Read | `read:self` / Optional Bearer | Personalized `recommended` or `following` feed items (`all`, `reviews`, `posts`) with white-box reasons; excludes unrated/`ready` entries. |
| `list_my_topics` | Read | `read:self` / `OWNER_KEY` | List theme lists (topics) with visibility, item counts, and `/t/:publicId` share URLs (Gallery Pill Tier Wall). |
| `list_posts` | Read | `read:self` / `OWNER_KEY` | List your posts/essays (including private drafts when authenticated). |
| `get_post` | Read | Public / `read:self` | Read full Markdown content of a post (or own private draft) with linked works. |
| `read_public_node` | Read | None (Public HTTPS) | Fetch and summarize any public `https://.../touched.json` open-protocol node with strict SSRF protection. |
| `save_work_review` | Write | `mark:write` / `OWNER_KEY` | Rate (`1..5`), review, tag (`#tag`), or update `systemList` / `topicIds` / `visibility` on an existing work. |
| `manage_topic` | Write | `topics:write` / `OWNER_KEY` | Create/update a theme list (`public` / `unlisted` / `private`) and attach, score (`1..5`), annotate, or remove works. |
| `draft_post` | Write | `articles:write` / `OWNER_KEY` | Create a Markdown post (rendering live-hydrated `<touched-work-card>` embeds) linked to 0–N works. **Always saved as `visibility: "private"` draft.** |

## Privacy & Safety Invariants

1. **Drafts are always private**: `draft_post` hardcodes `visibility: "private"` and cannot publish public posts directly—human review in the web editor is always required.
2. **Zero sensitive personal leakage**: MCP tools never return user emails, OAuth credentials/bindings, private `user_mutes`, or session tokens.
3. **Zero destructive bulk tools**: No account-deletion or bulk-wipe tools exist in this server.
4. **Strict SSRF protection on `read_public_node`**: Enforces `https:` only, rejects loopback/RFC1918/link-local/cloud-metadata IPs and DNS answers (including redirect hops), enforces a `5s` timeout and `512 KB` payload cap.
5. **Scope enforcement**: Read-only API keys (`read:self`) can call read tools while write tools fail cleanly with HTTP `403`.

## Local Development

```bash
pnpm install --frozen-lockfile
pnpm typecheck
pnpm build
pnpm test
```

## Ecosystem

| Repository | License | Role | Docs & Tools |
| --- | --- | --- | --- |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | `AGPL-3.0` | Single-user self-hosted Personal Media Library & blog (Reviews + Posts) with `/t/:id` topics, `/mcp`, embedded PGlite / PostgreSQL, and optional [`catalog-edge`](https://github.com/touched-page/catalog-edge) integration | [Self-Hosting](https://touched-page.github.io/guide/self-hosting) · [Architecture](https://touched-page.github.io/guide/architecture) |
| [`touched-page/catalog-edge`](https://github.com/touched-page/catalog-edge) | `AGPL-3.0` | Standalone Cloudflare Worker for 84-site SSRF-hardened URL metadata extraction (`/v1/extract`), keyless & CJK book federated search, and optional HMAC `catalogSig` signing (zero runtime deps) | [1-Click Deploy](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge) · [Architecture](https://touched-page.github.io/guide/architecture) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | `AGPL-3.0` | Optional Chrome / Edge (MV3) companion for Cloudflare/login-walled sites & 1-click capture while browsing (`84` verified sources + `v1.2.0` 12-site / 14-rule starter pack with safe circular badges) | [Extension Guide](https://touched-page.github.io/guide/extension) · [Rule Validator](https://touched-page.github.io/guide/extension#interactive-rule-pack-validator) |
| [`touched-page/touched-android`](https://github.com/touched-page/touched-android) | `AGPL-3.0` | Lightweight Android thin-shell (`touched`) complementing Mobile PWA `/share` & [`catalog-edge`](https://github.com/touched-page/catalog-edge) with `ACTION_SEND`, zero-CORS on-device bridge & native Soft-Nav shell | [Android Shell](https://touched-page.github.io/guide/android) · [Preview APK](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | `Apache-2.0` | Zero-DB Vercel personal blog (`Me · Posts · Library`) & `<touched-work-card>` Web Component | [Frontend Guide](https://touched-page.github.io/guide/frontend) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | `Apache-2.0` | Community declarative site-rules registry (`registry.json` + automated ReDoS/badge/schema validator) | [Submit Rule PR](https://touched-page.github.io/guide/extension#submit-a-site-rule-pr) |
| [`touched-page/mcp`](https://github.com/touched-page/mcp) | `Apache-2.0` | Official Model Context Protocol (MCP) server (Remote Streamable HTTP `/mcp` + local `stdio` CLI) with 12 safe tools | [MCP Guide](https://touched-page.github.io/guide/mcp) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | `Apache-2.0` | Official site, manifesto, Open-Core architecture, `touched.json v1` playground & badge/rule validator | [Live Docs](https://touched-page.github.io/) · [Playground](https://touched-page.github.io/guide/protocol#interactive-protocol-playground) |
| [`touched-page/.github`](https://github.com/touched-page/.github) | `Apache-2.0` | Organization profile, 9-repo ecosystem index & community standards | [EN Profile](https://github.com/touched-page) · [简体中文](https://github.com/touched-page/.github/blob/main/profile/README.zh-CN.md) |

## License

Released under the [Apache License 2.0](./LICENSE) with [NOTICE](./NOTICE).
