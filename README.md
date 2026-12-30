# Podcast Ratings and Chart Ranks MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-podcast-ratings-chart-ranks/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-podcast-ratings-chart-ranks) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-podcast-ratings-chart-ranks%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-podcast-ratings-chart-ranks&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-podcast-ratings-chart-ranks)](https://www.npmjs.com/package/@mambalabsdev/mcp-podcast-ratings-chart-ranks) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-podcast-ratings-chart-ranks)](https://www.npmjs.com/package/@mambalabsdev/mcp-podcast-ratings-chart-ranks) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-podcast-ratings-chart-ranks)](https://github.com/mambalabsdev/mcp-podcast-ratings-chart-ranks/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-podcast-ratings-chart-ranks) <a href="https://serverdex.io/server/com-mambabuilt-mcp-podcast-ratings-chart-ranks?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Podcast Ratings Chart Ranks: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-podcast-ratings-chart-ranks-e80e7bf3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-podcast-ratings-chart-ranks-e80e7bf3)


An MCP server for the Mamba Labs Podcast Ratings and Chart Ranks actor on Apify. Podcast audience signals as rows.

![Podcast Ratings and Chart Ranks output sample](docs/screenshots/podcast-ratings-chart-ranks.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes Apple Podcasts URLs, IDs, RSS feed URLs, or show names and returns one row per show with the Apple star rating, rating count, star split, episode count, update frequency, days since the last episode, and Top Podcasts chart ranks by country and genre.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-podcast-ratings-chart-ranks": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-podcast-ratings-chart-ranks"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `get_podcast_ratings_chart_ranks` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "How many Apple ratings does the Huberman Lab podcast have, and where does it rank?"
- "Rank these 20 business podcasts by Apple rating count and tell me which publish weekly."

## Tool

`get_podcast_ratings_chart_ranks`. One tool. Example arguments:

```json
{
  "podcasts": [
    "Huberman Lab",
    "https://podcasts.apple.com/us/podcast/id1469759170"
  ],
  "chart_countries": [
    "us",
    "gb"
  ]
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `podcasts` | array | no | One per line: an Apple Podcasts URL, an Apple Podcasts ID (for example 1469759170), an RSS feed URL, or a show name. A name is matched to Apple's search: an exact name match first, else the top hit, and match_type says which. From Clay, put the column inside a one item list. |
| `country` | string | no | Two letter country code of the Apple Podcasts store to read the show pages and ratings in. Ratings are per store. Default us. |
| `chart_countries` | array | no | Two letter country codes whose Top Podcasts charts to check, up to 10. Empty: the store country only. |
| `genre_charts` | boolean | no | true (default): also check the Top Podcasts chart of each genre the show is listed in, not only the overall chart. |
| `max_genre_charts` | number | no | 0 to 100. Default 30. Each chart country and genre pair is one chart read; this caps how many genre charts a run reads. |
| `dedupe` | boolean | no | true (default): a show already returned in this run is left out and not charged. |
| `state_key` | string | no | Optional. Names the history, for example my-shows-weekly. With it, each show row adds previous_best_chart_rank, chart_rank_change (positive means it moved up), ratings_added_since_last_run, and previous_check_at. Empty keeps no history. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `show-row`, one podcast with data | $0.003 | $0.00285 | $0.0027 | $0.00255 |
| `apify-actor-start`, per run start | $0.005 | $0.005 | $0.005 | $0.005 |

Shows not found, repeats, refused pages, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/podcast-ratings-chart-ranks](https://apify.com/mambalabs/podcast-ratings-chart-ranks)

## License

MIT. See [LICENSE](LICENSE).
