---
name: APIPod Multimodal MCP
digest: Generate images, 4K video, and multilingual audio inside Claude, Claude Code, Cursor, ChatGPT, and Codex via OAuth 2.1 Remote MCP — no provider API keys required.
author: APIPod
repository: https://github.com/geniuspath/apipod-agent-plugins
homepage: https://www.apipod.ai/agent
capabilities:
  prompts: false
  resources: false
  tools: true
tags:
  - remote mcp servers
  - image-generation
  - video-generation
  - audio
  - multimodal
icon: https://www.apipod.ai/logo-512.png
createTime: 2026-12-31
featured: true
---

[APIPod](https://www.apipod.ai) provides a hosted **Streamable HTTP + OAuth 2.1 PKCE** Remote MCP server (`https://api.apipod.ai/mcp`) that gives AI coding and chat assistants direct access to flagship image, video, and audio generation models — including [Seedance 2.6](https://www.apipod.ai/models/seedance-2.6), [Kling 4.5](https://www.apipod.ai/models/kling-4.5), [Wan 3.0](https://www.apipod.ai/models/wan3.0-video), [Veo 3.1](https://www.apipod.ai/models/veo3-1), [Nano Banana 3](https://www.apipod.ai/models/nano-banana-3) (native alpha PNG & layered SVG), [Seedream 5.5](https://www.apipod.ai/models/seedream-5.5), and [Seed Audio 1.5](https://www.apipod.ai/models/seed-audio-1.5) — through one pay-as-you-go balance.

First-time OAuth connection includes a **$0.20 free starter credit** (no credit card required to sign up; balance never expires and failed server jobs refund automatically).

## Quick Connect (Zero API Keys)

### Claude Code

```bash
claude plugin marketplace add geniuspath/apipod-agent-plugins
claude plugin install apipod@apipod-agent-plugins
```

Run `/mcp`, select **apipod**, and complete one-click browser OAuth.

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "apipod": {
      "url": "https://api.apipod.ai/mcp"
    }
  }
}
```

### Claude Web / Desktop & ChatGPT

- **Claude Web / Desktop**: Add a custom connector with `https://api.apipod.ai/mcp`.
- **ChatGPT**: Add a custom connector with `https://api.apipod.ai/mcp/chatgpt`.

## Available MCP Tools

- `list_models` & `get_model_params` — Discover models and inspect exact request schemas before generating.
- `estimate_cost` & `get_balance` — Quote exact generation cost upfront and check remaining balance.
- `generate_image` — Text-to-image, reference editing, native transparent RGBA PNG, and 8K/SVG workflows.
- `generate_video` — Async text-to-video, first/last-frame image-to-video, and multi-subject reference-to-video.
- `generate_audio` — Text-to-audio, video scoring, 30-language dubbing, and multi-track stem separation.
- `check_job` — Poll async generation jobs until completion.

Explore free browser utilities at [APIPod Free AI Tools](https://www.apipod.ai/tools) and visual prompt inspiration at [APIPod Prompts Gallery](https://www.apipod.ai/prompts).
