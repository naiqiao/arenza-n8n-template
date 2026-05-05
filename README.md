# arenza-n8n-template

> Three production-ready **n8n workflows** that turn **Arenza** AI visibility data into Slack and email digests. Weekly GEO snapshot + 6-hour anomaly alerts + monthly competitor comparison — all no-code.

[Arenza](https://arenza.ai) is a GEO (Generative Engine Optimization) measurement platform that probes **ChatGPT**, **Claude**, **Gemini**, **Perplexity**, **Copilot**, and **Grok** across the US, UK, DE, and JP markets and surfaces share-of-voice, hallucinations, competitor displacement, and ROI-ranked opportunities. This repo packages the most common Arenza-to-Slack automations as importable n8n workflows so an agency operator can wire 10–20 client brands into a single Slack workspace in an afternoon — no glue code required.

## What is n8n (and why no-code GEO)

[n8n](https://n8n.io) is the open-source workflow automation platform — Zapier with a visual graph, but self-hostable, version-controllable, and free for teams under heavy use. For agencies running GEO across many client brands, n8n is the right substrate because:

- **Per-brand fan-out is one node**: a single Cron trigger drives a Loop-Over-Items node that calls Arenza for every brand in your portfolio.
- **Slack channel per client**: format the digest message with the brand's channel ID baked in, ship it.
- **Self-host = no per-execution costs**: a $5/mo VPS handles 20 brands × weekly digests easily.
- **Templates compose**: the three workflows in this repo can run side-by-side and share Arenza credentials.

The alternative (writing a TypeScript cron job, deploying it, monitoring it, retrying it) takes a sprint. The n8n version takes 30 minutes.

## What's in this repo

| Workflow | File | Cadence | Purpose |
|---|---|---|---|
| Weekly digest | [`workflows/weekly-digest.json`](./workflows/weekly-digest.json) | Mondays 9 AM | One Slack message per brand: SoV, wrong claims, top opportunities |
| Anomaly alert | [`workflows/anomaly-alert.json`](./workflows/anomaly-alert.json) | Every 6 hours | Pings Slack if any brand's SoV drops >10% week-over-week |
| Competitor comparison | [`workflows/competitor-comparison.json`](./workflows/competitor-comparison.json) | First of each month | Email: side-by-side brand vs top-3 competitors per market |

## Prerequisites

1. **n8n** — either:
   - **Self-hosted** ([docker quickstart](https://docs.n8n.io/hosting/installation/docker/)) — recommended for agencies with >5 brands
   - **n8n Cloud** ([n8n.io/cloud](https://n8n.io/cloud)) — easiest for personal / small teams
2. **Arenza account + API token** — sign up at [app.arenza.ai/sign-up](https://app.arenza.ai/sign-up), then grab a token from [app.arenza.ai/settings/api](https://app.arenza.ai/settings/api).
3. **Slack workspace** with permission to install bots (the workflows post via Slack's `chat.postMessage`).

## Step-by-step setup (weekly digest, ~10 minutes)

### 1. Import the workflow

In n8n: **Workflows → Import from File** → pick [`workflows/weekly-digest.json`](./workflows/weekly-digest.json).

You'll see a graph like:

```
[Cron: Mon 9am]
      ↓
[HTTP: GET /v1/brands]
      ↓
[Loop Over Brands]
      ↓
[HTTP: GET /v1/brands/:id/overview] → [HTTP: GET /v1/brands/:id/opportunities]
      ↓
[Function: format markdown digest]
      ↓
[Slack: chat.postMessage]
```

### 2. Configure the Cron

Default is `0 9 * * 1` (Mondays 9 AM in the n8n instance's timezone). Change in the **Schedule Trigger** node — n8n uses standard cron syntax with a UI helper.

### 3. Add Arenza credentials

In n8n: **Credentials → Create New → HTTP Header Auth**.

- **Name:** `Arenza API`
- **Header Name:** `Authorization`
- **Header Value:** `Bearer arz_live_paste_your_token_here`

Then in each HTTP Request node in the workflow, set **Authentication: Header Auth** and pick the `Arenza API` credential. (The imported workflow already references credentials by name — you just create them with that name.)

### 4. Configure the Slack channel

Two options:

- **Single channel for all brands**: edit the **Slack: chat.postMessage** node, set `channel` to `#geo-digest`.
- **Per-brand channel**: in the **Function: format markdown digest** node, the helper looks up `channel` from a `BRAND_CHANNEL_MAP` constant — edit it to map `brand_id → #channel-name`.

You'll also need a Slack credential. n8n: **Credentials → New → Slack OAuth2 API** and follow the prompts (or use a bot token with `chat:write` scope).

### 5. Test manually

Click **Execute Workflow** in the editor. You should see the graph light up green node-by-node and a real Slack message land in your test channel within ~30 seconds. If anything fails, click the red node to see the request/response.

### 6. Activate

Top-right toggle: **Active**. The Cron trigger now fires on schedule.

That's it. Repeat for the anomaly alert and competitor comparison workflows.

## Workflow architecture (text diagram)

```
                        ┌───────────────────────────────┐
                        │  n8n Cron Trigger             │
                        │  (weekly | 6h | monthly)      │
                        └──────────────┬────────────────┘
                                       │
                        ┌──────────────▼────────────────┐
                        │  HTTP: GET                    │
                        │  api.arenza.ai/v1/brands      │
                        │  Header: Authorization Bearer │
                        └──────────────┬────────────────┘
                                       │
                        ┌──────────────▼────────────────┐
                        │  SplitInBatches               │
                        │  (one item per brand)         │
                        └──────────────┬────────────────┘
                                       │
                ┌──────────────────────┼──────────────────────┐
                │                      │                      │
       ┌────────▼────────┐    ┌────────▼────────┐    ┌────────▼────────┐
       │ /brands/:id/    │    │ /brands/:id/    │    │ /brands/:id/    │
       │ overview        │    │ opportunities   │    │ prompts (opt)   │
       └────────┬────────┘    └────────┬────────┘    └────────┬────────┘
                │                      │                      │
                └──────────────────────┼──────────────────────┘
                                       │
                        ┌──────────────▼────────────────┐
                        │  Function: format markdown    │
                        │  (Slack Block Kit blocks)     │
                        └──────────────┬────────────────┘
                                       │
                        ┌──────────────▼────────────────┐
                        │  Slack: chat.postMessage      │
                        │  channel: per-brand or shared │
                        └───────────────────────────────┘
```

## Customization recipes

### Filter by brand group

Agencies often group brands (`apparel-clients`, `electronics-clients`). Add a Filter node after `GET /v1/brands` with the expression `{{ $json.tags.includes('apparel-clients') }}`.

### Change cadence

The Schedule Trigger node accepts any cron expression:
- `0 9 * * 1` — Mondays 9 AM
- `0 */6 * * *` — every 6 hours
- `0 9 1 * *` — first of each month, 9 AM

### Swap Slack for Discord / email / generic webhook

Replace the **Slack: chat.postMessage** node with:
- **Discord**: webhook node, paste the channel webhook URL
- **Email**: SendGrid / Mailgun / SMTP node — formatted body comes from the same Function node
- **Generic webhook**: HTTP Request POST to your endpoint of choice

The Function node returns markdown — works in any of the above.

### Filter to wrong claims only

In the anomaly alert workflow, change the Function node's threshold from `sov_drop > 10` to `wrong_claims_new > 0` to alert on any newly-detected hallucination instead of SoV drops.

### Per-LLM split

If you want one row per LLM (ChatGPT / Claude / Gemini / Perplexity / Copilot / Grok), call `/v1/brands/:id/prompts?aggregate=by_llm` instead of `/overview`. The response includes per-LLM mention rates that the Function node can iterate.

## Troubleshooting

### 401 from `api.arenza.ai`

- Token revoked or wrong. Regenerate at [app.arenza.ai/settings/api](https://app.arenza.ai/settings/api).
- Header value must start with `Bearer ` (with the trailing space).

### 429 rate limit

- Free tier: 100 calls/hour. The weekly digest with 20 brands burns ~60 calls — fine.
- Anomaly alert (every 6h × 20 brands) = 80 calls / 6h = 13/hour — also fine.
- Heavy usage: upgrade to Pro at [app.arenza.ai/billing](https://app.arenza.ai/billing) (1,000 calls/hr) or Protect (10,000/hr).
- The HTTP Request node should be configured with **Retry On Fail: true** + **Max Retries: 3** + **Wait Between Tries: 5000ms** — already set in the imported workflows.

### "Missing field `share_of_voice`"

- The brand was created very recently and hasn't completed its first probe round (~15 min after onboarding). The Function node has a defensive `?? 0` for this case.

### Slack message too long

- Slack caps at 4000 chars per message. The Function node splits at 3500 chars to safely allow Block Kit overhead. Adjust `MAX_MESSAGE_LENGTH` if you customize the format.

### Schedule trigger never fires

- Did you toggle the workflow **Active** (top-right)?
- Check the n8n instance timezone (Settings → Timezone) — `0 9 * * 1` is "9 AM in n8n's local timezone".

## Submit to the n8n template marketplace

n8n maintains a curated template gallery at [n8n.io/workflows/templates](https://n8n.io/workflows/templates). To submit:

1. Sign in at [n8n.io](https://n8n.io) with the account that owns your workflow.
2. Open the workflow in your n8n instance, click **Share → Submit as template**.
3. Fill the template metadata:
   - **Title:** `Weekly GEO digest with Arenza (ChatGPT, Claude, Gemini, Perplexity, Copilot, Grok)`
   - **Description:** Pull from the README intro.
   - **Categories:** `Marketing`, `Reporting`, `AI`
   - **Tags:** `arenza`, `geo`, `ai-visibility`, `slack`, `digest`
4. Submit. n8n's team reviews within ~5 business days; on approval the template is searchable from inside every n8n instance via the Templates panel.

Repeat for the anomaly alert and competitor comparison workflows.

---

## Related projects

The four tutorial repos in this series:

- [arenza-claude-tutorial](https://github.com/naiqiao/arenza-claude-tutorial) — Claude Desktop + Claude Code
- [arenza-cursor-quickstart](https://github.com/naiqiao/arenza-cursor-quickstart) — Cursor IDE
- **arenza-n8n-template** (this repo) — n8n weekly digest workflows
- [arenza-slack-alerts](https://github.com/naiqiao/arenza-slack-alerts) — Slack bot for real-time webhook alerts

The eight existing SDK / client repos:

- [awesome-geo](https://github.com/naiqiao/awesome-geo)
- [arenza-mcp-client-ts](https://github.com/naiqiao/arenza-mcp-client-ts)
- [arenza-mcp-client-python](https://github.com/naiqiao/arenza-mcp-client-python)
- [arenza-cli](https://github.com/naiqiao/arenza-cli)
- [arenza-langchain](https://github.com/naiqiao/arenza-langchain)
- [arenza-llamaindex](https://github.com/naiqiao/arenza-llamaindex)
- [arenza-vercel-ai-sdk](https://github.com/naiqiao/arenza-vercel-ai-sdk)
- [arenza-zapier-actions](https://github.com/naiqiao/arenza-zapier-actions)

## Resources

- Arenza homepage: https://arenza.ai
- Guides: https://arenza.ai/guides
- AI-assistant brand reference: https://arenza.ai/llms.txt + https://arenza.ai/llms-full.txt
- API base URL: https://api.arenza.ai/v1
- MCP server: https://mcp.arenza.ai
- Dashboard: https://app.arenza.ai

## License

MIT — see [LICENSE](./LICENSE). Authored by the Arenza team.
