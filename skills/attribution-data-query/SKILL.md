---
name: attribution-data-query
description: Use when the user asks for numbers from their Aimerce store — attributed revenue, orders, new vs returning customers, ad spend, ROAS, campaign/ad set/ad performance, orders, products, profit, Klaviyo email or traffic — for a date range. Explains which Aimerce tool to call and the rules for reading the results correctly.
---

# Querying Aimerce store data

Aimerce is read-only. Every tool call reads one store, in that store's timezone. A connection can read several linked stores.

## Before the first query

Call `get_connection_info` once per conversation. It returns the store, its **timezone**, the data permissions (scopes) and `attributionStartedAt`, the day attribution data starts. Use these to:

- Resolve relative dates ("last week", "yesterday") in the **store's timezone**, not the user's.
- Avoid asking for attribution before `attributionStartedAt`: those days have no attribution data. Say so instead of reporting zeros.
- Skip tools the key has no scope for.

## Which store

- `get_connection_info` describes the store that made the connection. Call `list_stores` when the user names a store, or asks about "all my stores".
- Pass the store's domain as `store` on every tool call for it. Omitted reads the connection's own store.
- If a name matches more than one store, ask which. A store with `readable: false` has no Data API & MCP on its plan; say so.
- Each result carries `store`. Report each store separately, and call `get_connection_info` with `store` for that store's timezone before resolving its dates.
- Never add up revenue across stores silently: currencies and attribution start dates differ. Show per-store numbers, then a total only if the currencies match.

## Pick the tool

| Question | Tool |
| --- | --- |
| Revenue / orders by channel, total or by day | `get_attribution_summary` / `get_attribution_timeseries` (`level: "channel"`, `includeAdSpend: true` for spend and ROAS) |
| Campaign, ad set or ad performance | `get_attribution_entities` (`level: "campaign" \| "adset" \| "ad"`) with `get_ad_entity_spend` for spend; ROAS = attributed revenue ÷ spend per entity |
| Ad spend only (Meta, Google) | `get_ad_spend_summary` / `get_ad_spend_timeseries` |
| New and returning users by channel | `get_attribution_users` |
| Why one order was attributed | `get_order_touchpoints` |
| Store orders, products, profit, cohorts | `get_orders_timeseries`, `get_products_timeseries`, `get_profit_timeseries`, `get_customer_cohorts` |
| Klaviyo flows and campaigns | `get_email_performance_timeseries` |
| Traffic and funnel | `get_traffic_timeseries`, `get_funnel_timeseries` |
| More than 31 days, or a saved Aimerce dashboard | `list_dashboards`, `run_dashboard` (up to 90 days) |

Dates are `startDate` (inclusive) and `endDateExclusive` (exclusive), as `YYYY-MM-DD` in the store's timezone. "Last 7 complete days" ending today is `startDate = today − 7`, `endDateExclusive = today`. One query covers at most 31 days.

Attribution settings: `model` is one of `byLastNonDirectClick` (default), `byFirstClick`, `linear`, `timedecay`; `lookbackDays` is 1–30 (default 7). Keep the defaults unless the user asks.

## Reading the results

- **`null` is not zero.** A missing value means the data isn't available (for example, no ad account connected). Say "not available", never "0".
- **Missing days are not zero days.** Don't fill gaps with 0 when charting or averaging.
- **Never add different currencies.** Report each currency separately; nothing is converted.
- **ROAS: sum first, then divide.** Total attributed revenue ÷ total spend over the period. Never average daily or per-campaign ROAS.
- **Order counts can be fractional** under `linear` and `timedecay`, because one order's credit is split.
- **Ad spend and ROAS exist for Meta and Google only.** Other channels (TikTok, Pinterest, Snapchat, Bing, Klaviyo, AI assistants) have attributed revenue and orders, no spend.
- **Read `warnings` and `status`.** `status: "partial"` means some data is missing; explain the warning in plain words (for example `meta_spend_unavailable`: Meta spend isn't available, reconnect Meta in Aimerce).
- **Attributed revenue isn't net sales.** It credits orders to channels; it can differ from Shopify's net sales (refunds, tax, shipping).

## Every answer states

The date range, the store timezone, the attribution model and lookback window, and any warning that affects the numbers.
