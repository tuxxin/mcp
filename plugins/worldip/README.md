# WorldIP.io plugin for Grok Build

Connects Grok Build to the hosted WorldIP.io MCP server for public IP intelligence.

## Tools

- `lookup_ip`: the WorldIP profile of one public IPv4 or IPv6 address: owner, ASN, country, region, city, CIDR, reverse DNS and forward-confirmed DNS. IPv4 profiles include a daily count of hosted domains.
- `whats_my_ip`: the public address your request comes from, with the same profile.

## Network and credentials

| | |
| --- | --- |
| Endpoint | `https://worldip.io/mcp` (Streamable HTTP, stateless) |
| Data sent | The IP address in each `lookup_ip` call |
| Credentials | None |
| Rate limit | 1,000 requests per day and 60 per minute per IP |

The plugin contains one MCP server config ([`.mcp.json`](.mcp.json)), its manifest ([`.grok-plugin/plugin.json`](.grok-plugin/plugin.json)) and this README. It runs no local code.

## Links

- Homepage: https://worldip.io
- Docs: https://worldip.io/llms.txt
- Server card: https://worldip.io/.well-known/mcp/server-card.json

## License

MIT. See [LICENSE](../../LICENSE).
