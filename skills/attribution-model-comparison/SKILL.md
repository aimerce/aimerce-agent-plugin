---
name: attribution-model-comparison
description: Use when the user asks why channel numbers differ between attribution models (first click, last click, linear, time decay), or why Aimerce doesn't match Meta Ads Manager, Google Ads or Shopify. Compares the models side by side from Aimerce data and explains the differences without calling any source wrong.
---

# Comparing attribution models

Each model answers a different question about the same orders. The point is to show how credit moves between channels, not to pick a "correct" number.

## Steps

1. Call `get_connection_info` for the store timezone and `attributionStartedAt`.
2. Fix one date range (at most 31 days) and one `lookbackDays` (default 7). Use exactly the same range and lookback for every model.
3. Call `get_attribution_summary` with `level: "channel"` once per model: `byFirstClick`, `byLastNonDirectClick`, `linear`, `timedecay`.
4. Put the results side by side: one row per channel, one column per model, attributed revenue (and orders if asked). Keep currencies separate.
5. Explain the biggest movements:
   - **First click** credits the channel that **started** the journey. Discovery channels (paid social, TikTok, Pinterest, referrals) usually gain.
   - **Last non-direct click** credits the last channel before the purchase, skipping direct visits. Closing channels (branded search, email, retargeting) usually gain.
   - **Linear** splits each order evenly across touchpoints; **time decay** gives more to touchpoints closer to the purchase. Order counts can be fractional in both.
   - A channel that is high in first click and low in last click **opens** journeys that other channels close.

## When the user compares with ad platforms or Shopify

- Meta and Google report conversions with their own windows and their own view of who saw an ad, including view-through and modeled conversions. Aimerce attributes orders from observed visits on the store within `lookbackDays`. Both can be right about different things.
- Shopify's sales are store-wide net sales; Aimerce's numbers are revenue credited to channels.
- Name the likely reasons (window, view-through, model, net vs attributed revenue) and say which one you can see in the data. Don't say either number is wrong.

## Answer format

A table first, then three or four sentences on what moved and why, then the settings used (date range, timezone, lookback window).
