---
name: attribution-drop-diagnosis
description: Use when the user asks why revenue, orders or ROAS for a channel, campaign or the whole store dropped (or jumped). Walks a fixed sequence of checks in Aimerce data — spend, traffic and funnel, store orders, campaigns and ads, data warnings — and stops at the first explanation the data supports.
---

# Diagnosing a drop

Compare the period with the drop against a baseline of the same length just before it (for example, this Tuesday vs the previous four Tuesdays, or the last 7 days vs the 7 before). Use the store's timezone (`get_connection_info`) and the same attribution model and lookback for both periods.

Work through the steps **in order**. Stop when a step explains the drop, and say which step it was.

## 1. Did spend drop?

`get_ad_spend_timeseries` (or `get_attribution_timeseries` with `includeAdSpend: true` at channel level) for both periods.

- If the channel's spend fell by about as much as its revenue, that's the explanation. ROAS held; volume fell with budget.
- Spend data only exists for Meta and Google.

## 2. Did traffic or the funnel drop?

`get_traffic_timeseries` and `get_funnel_timeseries`.

- Fewer sessions: the drop is upstream (fewer visits).
- Same sessions, fewer purchases: find the funnel step that lost the most (product view → add to cart → checkout → purchase).

## 3. Did the whole store drop, or only this channel's share?

`get_orders_timeseries` for store orders and revenue, against the channel's attributed revenue.

- Store orders down too: a store-wide change (demand, stock, pricing, site issue).
- Store orders flat but the channel down: credit moved to other channels. Show which channels gained.

## 4. Which campaigns or ads?

`get_attribution_entities` (`level: "campaign"`, then `"ad"`) with `get_ad_entity_spend` for both periods. List the entities with the largest change in revenue, spend and ROAS (ROAS = revenue ÷ spend, summed over the period).

## 5. Is it a data problem?

Read `warnings` and `status` on every response. Examples:

- `meta_spend_unavailable`, `meta_reauth_required`, `google_spend_unavailable`: spend is missing, so ROAS can't be compared. Ask the user to reconnect the ad account in Aimerce.
- A period before `attributionStartedAt` has no attribution data.
- `status: "partial"`: some sources didn't load.

## Rules

- Report what changed in the data. Aimerce can't see pixel health or server-side event errors; if tracking might be broken, say so and suggest checking tracking in the Aimerce dashboard.
- If no step explains the drop, say that plainly. Don't invent a cause.
- `null` is not zero; never add currencies; never average ROAS.

## Answer format

One sentence with the most likely cause and the step that showed it, then the supporting numbers for both periods, then what you couldn't check.
