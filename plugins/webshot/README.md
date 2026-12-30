# webshot.site plugin for Grok Build

Connects Grok Build to the hosted webshot.site MCP server. webshot.site loads a public URL in an isolated headless Chrome, so the page never opens in your own browser.

## Tools

- `capture_sandbox_webshot`: captures a URL at desktop, tablet or mobile size, the first screen or the full page, as JPG, PNG, WebP or PDF. Returns a preview image, a link to the full file and metadata.
- `get_webshot_usage`: reports the credits left and when more become available. Free.

## Network and credentials

| | |
| --- | --- |
| Endpoint | `https://webshot.site/mcp` (Streamable HTTP, stateless) |
| Data sent | The URL to capture and the capture options |
| Credentials | None for the free allowance. A paid plan uses a `wsk_` key in `Authorization: Bearer wsk_<key>`. |
| Rate limit | 5 credits per 15 minutes per IP without a key; a first-screen capture costs 1 credit and a full page costs 2 |

The plugin contains one MCP server config ([`.mcp.json`](.mcp.json)), its manifest ([`.grok-plugin/plugin.json`](.grok-plugin/plugin.json)) and this README. It runs no local code.

## Links

- Homepage: https://webshot.site
- Docs: https://webshot.site/llms.txt
- Server card: https://webshot.site/mcp/server-card
- Plans and keys: https://webshot.site/pricing

## License

MIT. See [LICENSE](../../LICENSE).
