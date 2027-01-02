---
name: Altworthy MCP
digest: 查找大型科技公司产品的替代品，核实每款产品由哪家公司持有。
author: Altworthy
repository: https://github.com/robertkeus/altworthy-mcp
homepage: https://altworthy.com/agents
capabilities:
  prompts: false
  resources: false
  tools: true
tags:
  - remote mcp servers
  - 搜索
  - 软件对比
icon: https://altworthy.com/icon-512.png
createTime: "2027-01-02"
---

想换掉 Gmail，可以先用 [Altworthy](https://altworthy.com/) 筛选有免费套餐的邮箱服务。一次最多可以比较四款产品，查看背后的公司、所在国家、价格和许可证。已核实的信息附有来源和核实日期，缺少证据的项目会标为未知。

## 在 Claude Code 中连接

运行以下命令，通过 Streamable HTTP 连接到 Altworthy 托管的服务器。

```bash
claude mcp add --transport http altworthy https://altworthy.com/mcp
```

## 试着比较两款邮箱

> 我想换掉 Gmail。哪些邮箱提供免费套餐？请对比 Proton Mail 和 Tuta，分别列出它们的所有者、信息来源和核实日期。

用 `find_alternatives` 筛选替代品，用 `compare_products` 对比服务，再用 `get_owner` 查询产品归属。

## 使用条件和限额

十个查询工具免费，无需账号或 API 密钥。每人或每个 IP 地址每天最多返回 1,000 条产品记录。提交产品、提出修改建议和查询提交进度都需要 OAuth 授权。

[英文接入指南](https://altworthy.com/agents)列出了全部 13 个工具。代码仓库提供客户端配置和文档。尚未验证中国大陆的访问情况。
