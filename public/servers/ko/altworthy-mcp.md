---
name: Altworthy MCP
digest: 빅테크 앱을 대체할 서비스를 찾고 각 서비스를 소유한 회사가 어디인지 확인하세요.
author: Altworthy
repository: https://github.com/robertkeus/altworthy-mcp
homepage: https://altworthy.com/agents
capabilities:
  prompts: false
  resources: false
  tools: true
tags:
  - remote mcp servers
  - 검색
  - 소프트웨어 비교
icon: https://altworthy.com/icon-512.png
createTime: "2027-01-02"
---

Gmail을 떠나고 싶다면 [Altworthy](https://altworthy.com/)에서 무료 요금제가 있는 이메일 서비스부터 찾아보세요. 한 번에 최대 네 가지 제품의 소유 회사, 회사 소재 국가, 가격과 라이선스를 비교할 수 있습니다. 검증한 정보에는 출처와 확인 날짜가 표시됩니다. 근거를 찾지 못한 항목은 미확인으로 표시됩니다.

## Claude Code에 연결하기

다음 명령어로 Altworthy가 운영하는 서버에 Streamable HTTP 방식으로 연결하세요.

```bash
claude mcp add --transport http altworthy https://altworthy.com/mcp
```

## 이메일 서비스 비교하기

> Gmail 대신 쓸 수 있는 이메일 서비스 중 무료 요금제가 있는 곳을 찾아줘. Proton Mail과 Tuta를 비교하고 각 서비스를 소유한 회사와 정보의 출처, 확인 날짜를 알려줘.

`find_alternatives`로 후보를 추리고 `compare_products`로 서비스를 비교하세요. `get_owner`로 소유 회사를 확인할 수 있습니다.

## 이용 조건과 한도

조회 도구 10개는 계정이나 API 키 없이 무료로 사용할 수 있습니다. 한 사람 또는 IP 주소당 하루에 제품 정보를 최대 1,000건까지 받을 수 있습니다. 제품 등록 신청, 정보 수정 제안, 신청 상태 조회에는 OAuth 인증이 필요합니다.

[영문 설정 안내서](https://altworthy.com/agents)에서 도구 13개를 모두 확인할 수 있습니다. GitHub 저장소에는 클라이언트 설정 예시와 문서가 있습니다.
