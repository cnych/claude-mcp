---
name: APIPod 多模态 Remote MCP
digest: 基于 OAuth 2.1 免配 Key 在 Claude、Claude Code、Cursor、ChatGPT 与 Codex 内一键生成高清图片、4K 视频与多语种音频。
author: APIPod
repository: https://github.com/geniuspath/apipod-agent-plugins
homepage: https://www.apipod.ai/zh-CN/agent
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

[APIPod](https://www.apipod.ai/zh-CN) 提供生产级 **Streamable HTTP + OAuth 2.1 PKCE** 远程 MCP 服务（`https://api.apipod.ai/mcp`），无需在本地配置任何上游供应商 API Key，即可让 AI 编程与对话助手直接调用主流图像、视频与音频模型（包括 [Seedance 2.6](https://www.apipod.ai/zh-CN/models/seedance-2.6)、[Kling 4.5](https://www.apipod.ai/zh-CN/models/kling-4.5)、[Wan 3.0](https://www.apipod.ai/zh-CN/models/wan3.0-video)、[Veo 3.1](https://www.apipod.ai/zh-CN/models/veo3-1)、[Nano Banana 3](https://www.apipod.ai/zh-CN/models/nano-banana-3) 原生透明 PNG/分层 SVG、[Seedream 5.5](https://www.apipod.ai/zh-CN/models/seedream-5.5) 与 [Seed Audio 1.5](https://www.apipod.ai/zh-CN/models/seed-audio-1.5)）。

首次通过 OAuth 授权连接免费赠送 **$0.20 体验金**（免绑卡注册，纯按量计费，余额永不过期，未使用余额随时可退，服务端失败自动全额退回）。

## 快速接入（零 API Key 配置）

### Claude Code

```bash
claude plugin marketplace add geniuspath/apipod-agent-plugins
claude plugin install apipod@apipod-agent-plugins
```

执行 `/mcp` 选择 **apipod**，在浏览器一键授权即可。

### Cursor（`~/.cursor/mcp.json`）

```json
{
  "mcpServers": {
    "apipod": {
      "url": "https://api.apipod.ai/mcp"
    }
  }
}
```

## 核心工具集

- `list_models` / `get_model_params`：动态查询可用多模态模型及参数 Schema。
- `estimate_cost` / `get_balance`：生成前实时精确询价并查询账户余额。
- `generate_image` / `generate_video` / `generate_audio` / `check_job`：异步生图、生视频、配音分离与状态轮询。

配套免费浏览器工具箱见 [APIPod AI 工具集](https://www.apipod.ai/zh-CN/tools)，提示词灵感库见 [APIPod Prompts 画廊](https://www.apipod.ai/zh-CN/prompts)。
