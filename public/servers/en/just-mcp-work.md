---
name: Just MCP Work
digest: Discover and run local workspace tasks from a coding agent, with short results and searchable logs.
author: palchukovsky
homepage: https://github.com/palchukovsky/just-mcp-work
repository: https://github.com/palchukovsky/just-mcp-work
capabilities:
  prompts: false
  resources: false
  tools: true
tags:
  - developer-tools
  - automation
createTime: 2026-12-02
---

# Just MCP Work

Just MCP Work is a local stdio server for Go, Just, Make, CMake and Docker
workspaces. Use `list_tasks` to discover available tasks and `run_task` to
execute one. The result includes a status and exit code. For longer runs,
the agent gets a run ID and can check progress or search the saved logs.

## Set up the server

Download and extract the [native binary](https://github.com/palchukovsky/just-mcp-work/releases/latest)
and put it on your PATH. Run `just-mcp-work init` in the workspace you want
to use, then choose which runners and shell tools to expose. Commands run
with your local user's privileges.

For a client with a manual stdio configuration, replace
`/absolute/path/to/workspace` with that initialized workspace.

```json
{
  "mcpServers": {
    "just-mcp-work": {
      "command": "just-mcp-work",
      "args": ["serve", "--root", "/absolute/path/to/workspace"]
    }
  }
}
```
