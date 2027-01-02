---
name: Altworthy MCP
digest: 尋找大型科技公司旗下應用程式的替代方案，查明每項服務的擁有者。
author: Altworthy
repository: https://github.com/robertkeus/altworthy-mcp
homepage: https://altworthy.com/agents
capabilities:
  prompts: false
  resources: false
  tools: true
tags:
  - remote mcp servers
  - 搜尋
  - 軟體比較
icon: https://altworthy.com/icon-512.png
createTime: "2027-01-02"
---

想換掉 Gmail，可以先用 [Altworthy](https://altworthy.com/) 篩選有免費方案的電子郵件服務。一次最多能比較四項產品，查看背後的公司、所在國家、價格和授權條款。已查證的資訊都附有來源和查證日期，缺乏證據的項目會標示為未知。

## 在 Claude Code 中連線

執行以下指令，透過 Streamable HTTP 連線至 Altworthy 代管的伺服器。

```bash
claude mcp add --transport http altworthy https://altworthy.com/mcp
```

## 試著比較兩種電子郵件服務

> 我想換掉 Gmail。哪些電子郵件服務有免費方案？請比較 Proton Mail 和 Tuta，列出各自的擁有者、資料來源和查證日期。

用 `find_alternatives` 篩選替代方案，再用 `compare_products` 比較服務，並透過 `get_owner` 查詢產品歸屬。

## 使用條件與上限

十個查詢工具都能免費使用，無須帳號或 API 金鑰。每人或每個 IP 位址每天最多可取得 1,000 筆產品資料。提交產品、建議更正和查詢提交進度都需要 OAuth 授權。

[英文設定指南](https://altworthy.com/agents)列出全部 13 個工具。GitHub 儲存庫提供用戶端設定範例和說明文件。
