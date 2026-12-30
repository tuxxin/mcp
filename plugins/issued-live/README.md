# issued.live plugin for Grok Build

Connects Grok Build to the hosted issued.live MCP server. issued.live indexes certificate transparency logs and the DNS resolution of the names in them.

## Tools

Free without a key:

- `lookup_domain`: the certificate record and address history for one domain
- `recent_certificates`: certificates logged in the last 30 minutes
- `corpus_stats`: corpus size and freshness

With an issued.live API key on the plan each tool names: `domain_detail`, `domains_on_ip`, `domains_in_range`, `get_certificate`, `certificates_by_key`, `domain_timeline`, `new_domains`, `search_domains`, `lookup_domains`, `provisioning`, `certificates_on_ip`, `list_dataset_files`. Called without a key, these return a message naming the plan.

## Network and credentials

| | |
| --- | --- |
| Endpoint | `https://issued.live/mcp` (Streamable HTTP, stateless) |
| Data sent | The domain, hostname, IP address, CIDR range, pattern or certificate id in each tool call |
| Credentials | None for the three free tools. The others need an issued.live API key in `Authorization: Bearer <key>`. |
| Rate limit | 1,000 requests per day per IP without a key, reset at 00:00 UTC |

The plugin contains one MCP server config ([`.mcp.json`](.mcp.json)), its manifest ([`.grok-plugin/plugin.json`](.grok-plugin/plugin.json)) and this README. It runs no local code.

## Links

- Homepage: https://issued.live
- Docs: https://issued.live/developers
- Plans and keys: https://issued.live/pricing

## License

MIT. See [LICENSE](../../LICENSE).
