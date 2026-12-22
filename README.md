# SocialAgentAPI MCP Server & API

[![Website](https://img.shields.io/badge/Website-socialagentapi.com-111111?style=flat-square)](https://socialagentapi.com/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-2563eb?style=flat-square)](https://socialagentapi.com/mcp/)
[![Capabilities](https://img.shields.io/badge/Live%20Endpoints-244%2B-16a34a?style=flat-square)](https://socialagentapi.com/v1/capabilities)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

> **Brand upgrade:** Formerly **SocialToAI** (socialtoai.app). Existing socialtoai.app/mcp and socialtoai.app/v1/* endpoints continue working seamlessly with zero changes required.

[![socialtoai-app/mcp MCP server](https://glama.ai/mcp/servers/socialtoai-app/mcp/badges/score.svg)](https://glama.ai/mcp/servers/socialtoai-app/mcp)

[English](./README.md) · [简体中文](./README.zh-CN.md)

**One MCP server & REST API for 18 global + Chinese social media platforms and 2 ad libraries.**
Let ChatGPT, Claude, Claude Code, Cursor, Antigravity, Windsurf, Cline, Codex, Dify, Coze, n8n, OpenClaw, and your scripts read live public posts, comments, profiles, trending feeds, watermark-free media, and video transcripts — **pay per call, failed calls cost 0**.

- **50 Free Credits on Sign-up** — email OTP or Google sign-in at [socialagentapi.com/sign-in/](https://socialagentapi.com/sign-in/), no credit card required, credits never expire.
- **Alipay & International Card** — prepaid USD credit packs via Waffo Checkout (from $5, bonus packs at $50 +33% / $200 +67%, no overseas credit card required).
- **244+ Live Endpoints** — inspect real-time availability and credit costs free without a key at [`GET https://socialagentapi.com/v1/capabilities`](https://socialagentapi.com/v1/capabilities).

### 30-Second One-Command Setup (No Manual API Keys)

Auto-connect **Claude Desktop, Claude Code, Cursor, Windsurf & Antigravity** with a single command — no JSON editing or manual API key copying ([interactive wizard](https://socialagentapi.com/start/)):

```bash
# macOS / Linux
curl -fsSL https://socialagentapi.com/install.sh | bash
```

```powershell
# Windows (PowerShell)
irm https://socialagentapi.com/install.ps1 | iex
```

> **Xiaohongshu (RedNote / 小红书) & Douyin (抖音) Highlights**: Search notes/videos, read comments & replies, extract creator profiles & recent posts, pull video transcripts, and resolve `xhslink.cn` / `v.douyin.com` short links. See also [`socialtoai-app/xiaohongshu-douyin-mcp`](https://github.com/socialtoai-app/xiaohongshu-douyin-mcp).

---

## Supported Platforms (18 Platforms + 2 Ad Libraries)

| Region | Platforms | Capabilities |
|---|---|---|
| **Global** | TikTok, Instagram, X (Twitter), Reddit, YouTube, Facebook, Pinterest, LinkedIn, Threads, Telegram | Search, trending, post detail, comments & replies, user profiles, user posts, watermark-free media, native/Whisper video transcripts |
| **China** | Xiaohongshu (RedNote), Douyin, Bilibili, Weibo, Zhihu, Kuaishou, WeChat Official Accounts, WeChat Channels | Notes/videos search, comments & replies, PGY & Xingtu KOL analytics, Douyin Index, hot boards, media extraction & transcripts |
| **Ad Libraries** | Meta Ad Library, Google Ads Transparency, TikTok Creative Center, LinkedIn Ad Library | Ad search, advertiser search, ad creative detail & ad video transcript |

---

## Quick Setup (Streamable HTTP MCP)

**Remote MCP URL:** `https://socialagentapi.com/mcp`

### Option A — OAuth 2.0 (ChatGPT, Claude, Clients with MCP OAuth)
Add `https://socialagentapi.com/mcp` as a remote MCP server. The server exposes full OAuth 2.0 discovery (`/.well-known/oauth-authorization-server`), dynamic client registration (`/oauth/register`), and 1-hour access tokens with automatic `refresh_token` rotation.

### Option B — API Key (Cursor, Antigravity, Windsurf, Cline, Claude Code, Codex, OpenClaw, Cherry Studio)
1. Sign in at [socialagentapi.com/sign-in/](https://socialagentapi.com/sign-in/) to claim **50 free credits**.
2. Create an API key (`stai_live_...`) in [Console → API Keys](https://socialagentapi.com/console/keys/).
3. Paste into your client's MCP configuration (for Google Antigravity `~/.gemini/config/mcp_config.json`, use `"serverUrl"` instead of `"url"`):

```json
{
  "mcpServers": {
    "socialtoai-app": {
      "url": "https://socialagentapi.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SOCIALTOAI_API_KEY"
      }
    }
  }
}
```

### Option C — Local `stdio` Bridge (for stdio-only MCP clients)
If your client only supports local `stdio` MCP servers, run the zero-dependency thin bridge included in this repo (forwards JSON-RPC directly to `https://socialagentapi.com/mcp`):

```json
{
  "mcpServers": {
    "socialtoai-app": {
      "command": "node",
      "args": ["/path/to/mcp/bin/mcp-proxy.mjs"],
      "env": {
        "SOCIALTOAI_API_KEY": "stai_live_YOUR_KEY"
      }
    }
  }
}
```

Client-specific guides:
[ChatGPT](https://socialagentapi.com/connect/chatgpt/) · [Claude](https://socialagentapi.com/connect/claude/) · [Claude Code](https://socialagentapi.com/connect/claude-code/) · [Cursor](https://socialagentapi.com/connect/cursor/) · [Antigravity](https://socialagentapi.com/connect/antigravity/) · [Windsurf](https://socialagentapi.com/connect/windsurf/) · [Cline](https://socialagentapi.com/connect/cline/) · [Codex](https://socialagentapi.com/connect/codex/) · [Dify](https://socialagentapi.com/connect/dify/) · [Coze](https://socialagentapi.com/connect/coze/) · [n8n](https://socialagentapi.com/connect/n8n/) · [OpenClaw](https://socialagentapi.com/connect/openclaw/) · [Cherry Studio](https://socialagentapi.com/connect/cherry-studio/)

---

## Included MCP Tools (19 Tools)

### Core Data Tools
- `search` — Search public posts or accounts (`type="user"`) across platforms
- `trending` — Live platform hot boards (X, Douyin, Xiaohongshu, Reddit, Weibo, Bilibili, Zhihu, Kuaishou)
- `detail` — Single post/video detail + optional `include="transcript"`
- `comments` — Public comments & nested replies (`reply_of`) with cursor pagination
- `user_profile` / `user_posts` — Account profiles and published posts/videos
- `find` / `call` — Discover and invoke 100+ platform-specific ops (PGY, Xingtu, Ad Libraries, Media Download, Transcripts)
- `capabilities` / `account` — Free capability lookup and credit balance check

### 7 Multi-Tier Research & Automation Tools
| Tool | What It Does | Tiers |
|---|---|---|
| `brand_buzz` | Cross-platform brand sentiment, top posts & comment sampling | `small` / `medium` / `large` |
| `comment_insights` | Comment theme clustering, questions, complaints & quotes | `200` / `1,000` / `3,000` comments |
| `account_watch` | Compare recent posts vs account baseline + breakout comments | `small` / `medium` (~60) / `large` |
| `find_creators` | Discover niche creators with profile & post enrichment | `20` / `50` / `100` candidates |
| `creator_card` | Cross-platform creator dossier (auto-discovers from 1 URL) | `small` / `medium` (incl. KOL data) |
| `batch_stats` | Async wave stats for up to 2,000 post/account links + CSV export | Background waves (50/wave) |
| `viral_finder` | Find posts outperforming their author's usual median | `small` / `medium` / `large` |
| `watch` / `watch_news` | Daily/weekly scheduled watches with RSS, Feishu/WeCom/Slack push & alerts | Timezone & budget-capped |

---

## REST API Quickstart

```bash
curl -X POST "https://socialagentapi.com/v1/search" \
  -H "Authorization: Bearer $SOCIALTOAI_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"platform":"xiaohongshu","query":"coffee machine","limit":20}'
```

More runnable examples live in [`./examples/`](./examples/):
- [`examples/curl_examples.sh`](./examples/curl_examples.sh) — Search, transcripts, media download, and batch stats
- [`examples/python_xiaohongshu_comments.py`](./examples/python_xiaohongshu_comments.py) — Analyze comments with quotes in Python
- [`examples/node_brand_buzz.mjs`](./examples/node_brand_buzz.mjs) — Multi-platform brand buzz & 24-hour handle readback in Node.js

---

## Agent Skills

Install reusable research workflows from [`./skills/`](./skills/) into Claude Code, Cursor, Codex, or OpenClaw:
- [`skills/socialtoai-app/SKILL.md`](./skills/socialtoai-app/SKILL.md) — General 18-platform SocialAgentAPI MCP usage guide
- [`skills/xiaohongshu-comment-drivers/SKILL.md`](./skills/xiaohongshu-comment-drivers/SKILL.md) — Extract buying drivers & complaints from Xiaohongshu comments
- [`skills/xiaohongshu-competitor-notes/SKILL.md`](./skills/xiaohongshu-competitor-notes/SKILL.md) — Audit competitor Xiaohongshu content performance
- [`skills/douyin-comment-pain-points/SKILL.md`](./skills/douyin-comment-pain-points/SKILL.md) — Mine product pain points from Douyin video comments

---

## Pricing (Prepaid Credits, No Subscription)

| Pack | Credits | Effective Price (2-credit call) |
|---|---:|---:|
| **Free Sign-up** | **100** | Free, no card |
| **$10** | **3,000** | $0.0067 / call |
| **$50** | **20,000** | $0.0050 / call |
| **$200** | **100,000** | $0.0040 / call |

- Credits never expire · Custom top-up amounts from $10 to $2,000 · **Alipay & Card** supported via Waffo.
- Failed calls are never charged. Free 24-hour result replay via `GET /v1/results/{handle}`.

---

## Links & Live Metadata
- Website: https://socialagentapi.com/
- Live Capabilities JSON (no key): https://socialagentapi.com/v1/capabilities
- Live System Status (no key): https://socialagentapi.com/v1/status
- LLM Documentation: https://socialagentapi.com/llms.txt · https://socialagentapi.com/llms-full.txt
- MCP Server Card: https://socialagentapi.com/.well-known/mcp/server.json
- Support: `contact@socialagentapi.com`

## License
MIT — see [LICENSE](./LICENSE).
