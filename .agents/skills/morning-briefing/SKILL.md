---
name: morning-briefing
description: "Run the Agentic Market Morning Briefing bundle: pay for Seerium Global Pulse, toon.haus Market News, Orbis Crypto Sentiment, Exa + Parallel search via Circle x402, and deliver a structured daily market brief. Triggers on: morning briefing, daily brief, market brief, agentic.market morning-briefing bundle."
allowed-tools: ["Bash(circle wallet status*)", "Bash(circle wallet list*)", "Bash(circle wallet balance*)", "Bash(circle services search*)", "Bash(circle services inspect*)", "Bash(circle services pay *)"]
---

## Overview

Produces one **Morning Briefing** document per run by orchestrating paid x402 feeds + search, then synthesizing five sections (World, Markets, AI, Crypto, Deep dive).

- Bundle reference: https://agentic.market/bundles/morning-briefing
- Repo config: `bundles/morning-briefing/`
- Drop-in prompt: `bundles/morning-briefing/prompt.md`

**Prerequisite:** Circle agent wallet funded on BASE (see `use-agent-wallet`, `fund-agent-wallet`). Typical run: **~$0.04–0.08 USDC**.

## Quick start (user says "morning briefing")

1. Verify wallet: `circle wallet status`, `circle wallet list --chain BASE --type agent --output json`
2. Check balance ≥ 0.08 USDC: `circle wallet balance --address <addr> --chain BASE --output json`
3. Discover feed URLs if unknown:
   ```bash
   circle services search "Seerium" --output json
   circle services search "toon market" --output json
   circle services search "orbis crypto" --output json
   ```
4. `circle services inspect "<url>"` for each new endpoint (price + schema).
5. Execute workflow below; pay with `circle services pay`.
6. Return formatted brief per `prompt.md`.

Hand off to `pay-via-agent-wallet` for payment gotchas (chain hints, 422, Gateway).

## Workflow

### Step 1 — Parallel feeds

Pay and call in parallel:

| Feed | Provider | Role |
|------|----------|------|
| Global Pulse | Seerium | World + AI signal |
| Market News | toon.haus | Markets + macro |
| Crypto Sentiment | Orbis | Scores 0–100 + crypto headlines |

**Fallback:** If Seerium fails → toon.haus + Orbis only (still a solid brief).

### Step 2 — Top story

From combined feeds, pick **one** story: cross-source signal, market impact, recency.

### Step 3 — Parallel search (top story)

| Service | URL | Body hints |
|---------|-----|------------|
| Exa Search | `https://api.exa.ai/search` | `type: neural`, `category: news`, `numResults: 5` |
| Parallel Search | `https://parallelmpp.dev/api/search` | `query: <top story>` |

Known Circle pricing (BASE): Exa ~$0.007, Parallel ~$0.01 per call.

### Step 4 — Synthesize

Output sections: **World**, **Markets**, **AI**, **Crypto** (with sentiment label), **Deep dive** (2–3 paragraphs + citations), **Sources** (numbered URLs).

- Scannable: ~15 seconds per section except Deep dive.
- Do not invent sentiment scores or prices.
- No Exa Answer retry; deep dive from search results if needed.

## Payment template

```bash
circle services pay "<SERVICE_URL>" \
  --address <AGENT_WALLET> \
  --chain BASE \
  --data '{"query":"..."}' \
  --output json
```

Always `inspect` before first pay on a URL. Report total USDC at end.

## Output template

See `bundles/morning-briefing/prompt.md`.

## Alternatives

- No Circle login → `use-agent-wallet`
- Low balance → `fund-agent-wallet`
- User wants Coinbase Agentic Wallet MCP only → route to `@coinbase/payments-mcp` with same workflow; payment surface differs but bundle logic is identical.
