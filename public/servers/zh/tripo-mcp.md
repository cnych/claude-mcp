---
name: Tripo MCP
digest: 从文字或参考图生成三维道具草稿，导出模型供游戏或网页原型使用。
author: Ace Data Cloud
repository: https://github.com/AceDataCloud/TripoMCP
homepage: https://docs.acedata.cloud/en/mcp/tripo
capabilities:
  prompts: false
  resources: false
  tools: true
tags:
  - 3D
  - Python
  - API
icon: https://avatars.githubusercontent.com/u/156096448?v=4
createTime: 2026-12-21
---

Tripo MCP 把支持 MCP 的客户端接入 Ace Data Cloud 运营的按量计费 Tripo API。连接器采用 MIT 许可证。

## 配置服务器

安装 [uv](https://docs.astral.sh/uv/)，并让启动客户端的进程能够读取 API 凭据。Claude Code 项目的 `.mcp.json` 可使用以下配置，凭据由环境变量提供。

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

在客户端的 `/mcp` 查看服务器与工具。生成和后处理使用服务 Credits。

## 验收并导出原型素材

1. 描述道具或提供获准使用的参考图，调用 `tripo_generate_model`，保留返回的任务 ID。
2. 用 `tripo_get_task` 查回原任务。完成后先查看模型。
3. 用 `tripo_convert_model` 导出 glTF、OBJ 等格式，在目标编辑器中检查比例、朝向和几何细节后再验收。

供稿方 Ace Data Cloud 团队维护连接器并运营托管服务。 [工具参考](https://github.com/AceDataCloud/TripoMCP)
