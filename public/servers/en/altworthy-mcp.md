---
name: Altworthy MCP
digest: Find alternatives to Big Tech apps and check who owns each service.
author: Altworthy
repository: https://github.com/robertkeus/altworthy-mcp
homepage: https://altworthy.com/agents
capabilities:
  prompts: false
  resources: false
  tools: true
tags:
  - remote mcp servers
  - search
  - software comparison
icon: https://altworthy.com/icon-512.png
createTime: "2027-01-02"
---

If you want to leave Gmail, [Altworthy](https://altworthy.com/) can help you find email services with a free plan. Compare up to four products and check the company, country, price and license for each. Verified facts include a source and the date they were checked. Missing information is marked as unknown.

## Connect to Claude Code

Run this command to add the hosted server over Streamable HTTP.

```bash
claude mcp add --transport http altworthy https://altworthy.com/mcp
```

## Try a comparison

> I want to leave Gmail. Which email services have a free plan? Compare Proton Mail and Tuta. Who owns each service? Show the sources and when each fact was checked.

Use `find_alternatives` to narrow the list, `compare_products` to compare services and `get_owner` to check ownership.

## Access and limits

The ten lookup tools are free without an account or API key. The daily limit is 1,000 products returned per person or IP address. Submitting a product, proposing a correction and checking a submission require OAuth.

The [setup guide](https://altworthy.com/agents) lists all 13 tools. The repository contains client configurations and documentation. Altworthy hosts the server.
