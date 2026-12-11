# IsMarketUp MCP server

IsMarketUp reads the crypto market three times a day and explains it simply. This server lets AI assistants use the same data. It is free and needs no account.

Server URL: `https://ismarketup.com/api/mcp` (Streamable HTTP, no authentication).

## Tools

- `get_market_today`: how the crypto market is doing today. It gives Bitcoin's move since midnight UTC, today's IsMarketUp Climate and what moved the market. Texts come in English or French.
- `get_climate_history`: the IsMarketUp Climate for each day, up to 90 days. The Climate reads the market's mood on a scale from -4 to +4.

Both tools only read public data. They change nothing.

## Add it to Claude

In Claude, open Customize, then Connectors, then Add custom connector. Paste the server URL.

## Example prompts

- "How is the crypto market doing today?"
- "Why is Bitcoin down today?"
- "Show me the IsMarketUp Climate for the last 30 days."

## Privacy

The server asks for no personal information and keeps no record of requests. Full policy: https://ismarketup.com/privacy

## About the data

IsMarketUp publishes three editions a day, at 06:06, 15:07 and 20:06 UTC. The answers quote the latest one. This is not investment advice.

Support: hello@ismarketup.com
