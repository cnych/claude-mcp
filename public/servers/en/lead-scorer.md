---
name: Lead Scorer
digest: Connect a CRM list to Claude, qualify contacts against a product’s criteria, and prepare outreach drafts for review.
author: NYMPHAR.AI
homepage: https://lead-scorer.com/mcp-server
repository: https://github.com/nymphar-ai/lead-scorer-plugin
capabilities:
  tools: true
tags:
  - crm
  - lead-scoring
  - outreach
icon: https://raw.githubusercontent.com/nymphar-ai/lead-scorer-plugin/5f6b7ed3660de0af5051642cc60c2eb3d4eef022/plugins/lead-scorer-outreach/assets/logo.png
createTime: 2026-12-11
---

# Lead Scorer

Lead Scorer exposes CRM lists, per-product scoring rubrics and campaign drafts through a hosted MCP server. A Lead Scorer account is required. The free CRM includes MCP access, and some enrichment tools use credits.

## Connect

In Claude, add a custom connector with the URL below. Sign in to Lead Scorer and review the access requested for that account.

```text
https://mcp.lead-scorer.com/mcp
```

In Claude Code, register the endpoint, open `/mcp`, and authenticate the Lead Scorer connection.

```sh
claude mcp add --transport http --scope user lead-scorer https://mcp.lead-scorer.com/mcp
```

## Try a read-only workflow

Ask Claude to show which contacts in a CRM list still need to be scored for a product. The tools `list_products` and `get_lead_lists` identify the product and list. Then `get_leads_pending_scoring` returns the pending contacts and the relevant rubric. If you also want to save the scores, review the rationale before asking Claude to write them to the CRM.

- [Client setup](https://lead-scorer.com/mcp-server)
- [Tool documentation](https://lead-scorer.com/docs/mcp)
