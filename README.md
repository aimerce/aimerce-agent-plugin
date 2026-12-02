# Aimerce agent plugin

Ask your AI assistant about your e-commerce store's marketing performance, answered from your own Aimerce data.

*Example conversation (illustrative numbers):*

> **You:** Why did Meta revenue drop last Tuesday?
>
> **Claude:** Meta spend was flat, and sessions from Meta were down only 4%, but checkout-to-purchase fell from 41% to 28% that day across all channels. Store orders dropped too, so this looks like a site-wide checkout issue rather than a Meta problem. The campaign mix didn't change.

This plugin connects your assistant to the **Aimerce Data MCP** (`https://aglb.aimerce.ai/data/mcp`) and adds three skills that teach it to read the data correctly.

## What you can ask

- Revenue and orders by channel (Facebook, Instagram, Google, TikTok, Pinterest, Snapchat, Bing, Klaviyo, AI assistants…), new vs returning customers
- Meta and Google campaign, ad set and ad performance: spend, attributed revenue, ROAS
- How the four attribution models (first click, last non-direct click, linear, time decay) credit your channels
- Why a channel, campaign or the whole store dropped
- Store orders, products, profit after product costs, customer cohorts, Klaviyo flows and campaigns, traffic and funnel
- Your saved Aimerce dashboards, for up to 90 days

## Before you start

- An [Aimerce](https://www.aimerce.ai) account with a connected store on the **Growth plan** (Data API & MCP is included in Growth).
- The first time your assistant uses Aimerce, it opens an Aimerce page: sign in, check the store name and click **Allow**. No API key needed.

## Install

### Claude Code

```
/plugin marketplace add aimerce/aimerce-agent-plugin
/plugin install aimerce@aimerce-plugins
```

Then type `/mcp`, pick **aimerce** and choose **Authenticate**. The plugin adds the three skills below. If you already connected Aimerce in Claude with the same account, the connector is there too; you only need the plugin for the skills.

### Claude (web, desktop, mobile)

Aimerce is in Claude's connector directory. Customize → Connectors → **Discover**, search for **Aimerce**, open it and click **Connect** (**Connect for your team** on a Team or Enterprise plan), then **Allow** on the Aimerce page. Connectors added in Claude also work in Claude Code when you sign in with the same account.

On a Team or Enterprise plan, an owner may need to allow the connector first. If it isn't listed for you, add it as a custom connector instead: **+ Add → Add custom connector**, name `Aimerce`, URL `https://aglb.aimerce.ai/data/mcp`, keep **Sign in now**, click **Add**, then **Connect** and **Allow**.

### ChatGPT

Settings → Apps → Advanced settings → turn on **Developer mode**. Then Plugins → **Add** → custom MCP server: name `Aimerce`, URL `https://aglb.aimerce.ai/data/mcp`, authentication **OAuth**, then **Create as a plugin** and **Allow** on the Aimerce page. Needs a ChatGPT Business, Enterprise or Edu workspace.

### Codex

```
codex mcp add aimerce --url https://aglb.aimerce.ai/data/mcp && codex mcp login aimerce
```

Or in the Codex app: Settings → Plugins → **Add → Add MCP server**, choose **Streamable HTTP**, paste the URL, then **Authenticate**.

### Gemini CLI

```
gemini extensions install https://github.com/aimerce/aimerce-agent-plugin
```

### Cursor

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=aimerce&config=eyJ1cmwiOiJodHRwczovL2FnbGIuYWltZXJjZS5haS9kYXRhL21jcCJ9), or add this to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "aimerce": { "url": "https://aglb.aimerce.ai/data/mcp" } } }
```

### Other MCP clients

Add a remote MCP server over streamable HTTP at `https://aglb.aimerce.ai/data/mcp`. Clients with OAuth support sign in automatically. Clients without OAuth can use an API key from **Data API & MCP → Use an API key** in the Aimerce dashboard, sent as `Authorization: Bearer <key>`.

## Skills

| Skill | Use it for |
| --- | --- |
| [`attribution-data-query`](skills/attribution-data-query/SKILL.md) | Getting the numbers right: which tool to call, store timezone, `null` is not zero, currencies kept apart, ROAS summed before dividing |
| [`attribution-model-comparison`](skills/attribution-model-comparison/SKILL.md) | Why channels look different under each model, and why Aimerce differs from Meta, Google or Shopify |
| [`attribution-drop-diagnosis`](skills/attribution-drop-diagnosis/SKILL.md) | Why something dropped: spend → traffic and funnel → store orders → campaigns and ads → data warnings |

Skills are plain instructions for the assistant. They don't run code.

## Your data

- **Read-only.** The assistant can read your store's data; it can't change anything in your store, ad accounts or Aimerce.
- **Your linked stores.** A connection reads the store you approved and any stores linked to it in **Data API & MCP → Linked stores**. Name the store in your question ("last week's revenue for my EU store"); otherwise the assistant reads the store you approved.
- **No customer contact details or raw events** are returned.
- Revoke access any time in the Aimerce dashboard: **Data API & MCP → Manage keys**.
- [Privacy policy](https://www.aimerce.ai/policy) · [Terms of service](https://www.aimerce.ai/terms-of-service)

## Support

[Setup guide](https://aimerce.notion.site/416586288006815193b3f583005f8953) · support@aimerce.ai
