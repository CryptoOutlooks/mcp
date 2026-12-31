# Crypto Outlooks MCP

Crypto market data for AI agents, plus a public record of openly scored crypto calls.

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-cryptooutlooks-mcp-1fd4ad24/badge.svg)](https://www.tensorblock.co/mcp/servers/github-cryptooutlooks-mcp-1fd4ad24)

**Endpoint:** `https://mcp.cryptooutlooks.com/mcp` (Streamable HTTP, read-only, no key needed)
**Docs:** https://cryptooutlooks.com/agents/features
**Official MCP Registry:** `com.cryptooutlooks/signals`

This is a hosted (remote) server. There is nothing to install or run: point your MCP client at the URL above. This repository holds the description and connection examples only.

## What it is

Crypto Outlooks publishes algorithmic crypto calls (coin, side, entry zone, stop, target) and scores every one in public when it closes, hits and misses alike. Each call is timestamped on Bitcoin before the move, so anyone can check nothing was edited later.

Around the calls we collect public market data around the clock: prices and history for about 100 coins, funding and open interest across the big futures exchanges, liquidations, options flow and skew, US spot ETF flows, macro events with Bitcoin's past reactions, news attention by outlet count, fear & greed, and past days that looked like today.

Things to ask your assistant:

- "Which crypto calls are open right now, and how did the last ones end?"
- "Is anyone overpaying to be long ETH, and where?"
- "Prove the last BTC call was published before the move."
- "Give me a two-minute morning briefing on the crypto market."

## Connect

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → Add custom connector → URL `https://mcp.cryptooutlooks.com/mcp`.
It is also listed in the Claude Connectors Directory as **Crypto Outlooks**.

### Claude Code

```bash
claude mcp add --transport http crypto-outlooks https://mcp.cryptooutlooks.com/mcp
```

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "crypto-outlooks": {
      "url": "https://mcp.cryptooutlooks.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "crypto-outlooks": {
      "type": "http",
      "url": "https://mcp.cryptooutlooks.com/mcp"
    }
  }
}
```

### ChatGPT

Settings → Connectors (developer mode) → Create → MCP server URL `https://mcp.cryptooutlooks.com/mcp`, no authentication.

### Clients that only speak stdio

```json
{
  "mcpServers": {
    "crypto-outlooks": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.cryptooutlooks.com/mcp"]
    }
  }
}
```

## Tools (46)

**Calls and the record**

| Tool | What it returns |
| --- | --- |
| `open_calls` | Calls live right now: coin, side, entry zone, stop, targets, whether price reached the entry |
| `call` | One published call by id, with its levels and the published reasoning |
| `recent_calls` | The latest closed calls with outcome, hits and misses alike |
| `record` | The public track record: targets, stops and calls closed at their time limit |
| `record_breakdown` | The record split by coin, by side or by month |
| `open_risk` | The open calls as a whole: longs vs shorts, coins with more than one call |
| `paper_portfolio` | How an account would have done following every call from a start date |
| `verify_signal` | Proof for one call: its hash, the day's manifest line, Merkle root and Bitcoin timestamp |
| `setups_today` | Coins showing a measured setup on today's closed daily candle |
| `weekly_review` | The latest weekly review: the week's calls and the week in the market |
| `notes` | Our latest short market notes |

**Market**

| Tool | What it returns |
| --- | --- |
| `market` | The whole market today: fear & greed, Bitcoin's trend, breadth |
| `market_history` | The whole market by day from our archive |
| `market_context` | One context feed as last collected (options, macro and more) |
| `coins` | Every coin in the pool with today's price and change |
| `coin` | One coin today: price, changes, RSI, trend, range, funding, positioning |
| `coin_history` | History of one coin |
| `days_like_today` | Past days that looked like today, and how often price was higher or lower later |
| `radar` | Unusual moves in the last hours: volume spikes, funding flips, open-interest drops |
| `fear_greed` | The crypto fear & greed index, daily since 2018 |
| `volatility_index` | Expected 30-day volatility of Bitcoin or Ether from options |
| `order_book` | Money in the order book within 1% of the price on each side |
| `korea_volume` | 24-hour trading value of each coin on Korean exchanges |
| `premiums` | Hourly price gaps between markets (US premium, Korea premium) |
| `wikipedia_views` | Daily human views of a coin's Wikipedia article |

**Derivatives and big players**

| Tool | What it returns |
| --- | --- |
| `derivatives` | Perpetual-futures positioning: funding, open interest, long/short ratios |
| `funding_across_exchanges` | Funding of one coin on up to 16 exchanges right now |
| `funding_history` | Every funding settlement of one coin |
| `open_interest_all` | Open interest of a coin across the big futures exchanges, hourly |
| `liquidations` | Longs and shorts liquidated in USD per coin |
| `options_skew` | At-the-money volatility and skew for ~7, ~30 and ~90 days out |
| `options_flow` | BTC and ETH option trades summed per hour by type and taker side |
| `top_traders` | The cohort of the most profitable large on-chain perp accounts |
| `top_traders_positions` | Their public positions, net long or short per coin |
| `margin_positions` | Total open margin longs and shorts for BTC and ETH, hourly since 2016 |
| `cot` | Who holds the regulated crypto futures, weekly |
| `etf_flows` | US spot Bitcoin ETF net flows per session, total and per fund |

**News, events and macro**

| Tool | What it returns |
| --- | --- |
| `news` | Stories from the last ~36 hours, grouped across outlets, with outlet counts |
| `news_history` | The news digest of past days |
| `attention` | How many outlets wrote about a coin each day |
| `events` | Upcoming events that can move crypto (rate decisions, data releases) |
| `event_history` | How Bitcoin reacted to past events of one type |
| `us_liquidity` | Official US liquidity series |
| `listing_events` | Coins that appeared on or disappeared from an exchange |
| `venues` | Every exchange our calls map to |
| `my_plan` | What the API key in use allows |

## Plans

- **No key:** all 46 tools, 30 days of history.
- **Free account:** full history, higher limits, alerts on new calls and a morning brief. Get a key at https://cryptooutlooks.com/account/api.

## Good to know

- Read-only: the server never places orders and never asks for exchange keys.
- Calls are the same for everyone and are not personal investment advice.
- Crypto Outlooks is not paid by any project, exchange or promoter to cover a coin.
- Contact: contact@cryptooutlooks.com


## Follow

[Website](https://cryptooutlooks.com) · [X](https://x.com/CryptoOutlooks) · [Telegram](https://t.me/cryptooutlooks) · [Threads](https://www.threads.com/@cryptooutlooks) · [Bluesky](https://bsky.app/profile/cryptooutlooks.com) · [YouTube](https://www.youtube.com/@cryptooutlooks) · [TikTok](https://www.tiktok.com/@cryptooutlooks) · [Instagram](https://www.instagram.com/cryptooutlooks/) · [Facebook](https://www.facebook.com/cryptooutlooks) · [LinkedIn](https://www.linkedin.com/company/cryptooutlooks)
