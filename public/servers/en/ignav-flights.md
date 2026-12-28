---
name: Ignav Flights
digest: Look up airports, compare cash and award flights, and get links to book on the seller’s site.
author: Gus Gordon
homepage: https://ignav.com/docs/mcp
repository: https://github.com/gusgordon/ignav-skill
capabilities:
  resources: false
  tools: true
tags:
  - travel
  - flights
  - booking
  - remote
icon: https://raw.githubusercontent.com/gusgordon/ignav-skill/main/assets/logo.png
createTime: 2026-06-17
featured: false
---

Ignav Flights is a hosted MCP server. Add [https://ignav.com/mcp](https://ignav.com/mcp) as a Streamable HTTP server and sign in with OAuth or configure an API key. Tool calls require a verified account.

## Search and choose

- Use `search_airports` to find airport codes. A lookup for Sapporo returns OKD and CTS.
- Compare cash fares with `search_cheapest_dates` and check itineraries with `search_flights`.
- Compare one-way award dates with `search_award_cheapest_dates` and check points and taxes with `search_awards`.
- Once the traveler chooses an itinerary, pass its `ignav_id` to `get_booking_links` for cash or `get_award_booking_links` for awards.

Some links open search results. The traveler confirms the flight and pays on the seller’s site. Ignav does not issue tickets or manage reservations.

A successful search and a successful link lookup use two requests. New accounts get 1,000 successful requests once. [Usage rates](https://ignav.com/pricing) start at $2 per 1,000 paid requests. See the [setup guide](https://ignav.com/docs/mcp) for client configuration.
