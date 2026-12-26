# IsMarketUp MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ismarketup-ismarketup-mcp-f9bf655d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ismarketup-ismarketup-mcp-f9bf655d)

IsMarketUp reads the crypto market three times a day and explains it simply. This server lets AI assistants use the same data. It is free and needs no account.

Server URL: `https://ismarketup.com/api/mcp` (Streamable HTTP, no authentication).

## Tools

- `get_market_today`: how the crypto market is doing today. It gives Bitcoin's move since midnight UTC, today's IsMarketUp Climate and what moved the market. Texts come in English or French.
- `get_climate_history`: the IsMarketUp Climate for each day, up to 90 days. The Climate reads the market's mood on a scale from -4 to +4.

Both tools only read public data. They change nothing.

| Tool | Input | Returns |
| --- | --- | --- |
| `get_market_today` | `lang`: `en` or `fr` (default `en`) | Bitcoin's move since midnight UTC, today's Climate, what moved the market |
| `get_climate_history` | `days`: 1 to 90 (default 30) | The daily Climate, from -4 to +4 |

Answers are cached for 10 minutes. The limit is 300 requests per minute per IP.

## Example calls

```json
{ "name": "get_market_today", "arguments": { "lang": "en" } }
```

```json
{ "name": "get_climate_history", "arguments": { "days": 30 } }
```

## Add it to Claude

In Claude, open Customize, then Connectors, then Add custom connector. Paste the server URL.

## Other clients

For clients that read a JSON config file:

```json
{
  "mcpServers": {
    "ismarketup": {
      "type": "http",
      "url": "https://ismarketup.com/api/mcp"
    }
  }
}
```

The same data is also available over plain HTTP. The daily Climate is at https://ismarketup.com/api/climate, with JSON and CSV history.

## Example prompts

- "How is the crypto market doing today?"
- "Why is Bitcoin down today?"
- "Show me the IsMarketUp Climate for the last 30 days."

## Privacy

The server asks for no personal information and keeps no record of requests. Full policy: https://ismarketup.com/privacy

## About the data

IsMarketUp publishes three editions a day, at 06:06, 15:07 and 20:06 UTC. The answers quote the latest one. This is not investment advice.

Support: hello@ismarketup.com
