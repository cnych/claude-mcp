---
name: Tripo MCP
digest: Create draft 3D props from text or reference images, then export completed models for a game or web prototype.
author: Ace Data Cloud
repository: https://github.com/AceDataCloud/TripoMCP
homepage: https://docs.acedata.cloud/en/mcp/tripo
capabilities:
  prompts: false
  resources: false
  tools: true
tags:
  - 3D
  - python
  - api
icon: https://avatars.githubusercontent.com/u/156096448?v=4
createTime: 2026-12-21
---

Tripo MCP connects an MCP client to the metered Tripo API operated by Ace Data Cloud. The connector uses the MIT license.

## Use the server

Install [uv](https://docs.astral.sh/uv/) and store the API token in the environment of the MCP client. For Claude Code, use this layout in the project's `.mcp.json` and place `tripo` alongside any existing server entries.

```json
{
  "mcpServers": {
    "tripo": {
      "command": "uvx",
      "args": ["mcp-tripo@2026.12.15.0"],
      "env": {
        "ACEDATACLOUD_API_TOKEN": "${ACEDATACLOUD_API_TOKEN}"
      }
    }
  }
}
```

Open `/mcp` to confirm the server starts and the tools are available. Generation and post-processing use service credits.

## Review and export a prototype asset

1. Describe the prop or provide an authorized reference image. Use `tripo_generate_model` and record the returned task ID.
2. Query the original ID with `tripo_get_task` and review the model after it is ready.
3. Use `tripo_convert_model` for a format such as glTF or OBJ. Check scale, orientation and geometry in the target editor before accepting the asset.

The Ace Data Cloud team maintains the connector and operates the hosted service. [Tool reference](https://github.com/AceDataCloud/TripoMCP)
