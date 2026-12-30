# curlhub.sh plugin for Grok Build

Connects Grok Build to the hosted curlhub.sh MCP server, which turns a structured HTTP request into a curl command.

## Tools

- `validate_and_format_curl`: takes a method, URL, headers, body and options and returns the curl command as a shell string and as an argv array. Running the argv array directly avoids shell quoting.

## Network and credentials

| | |
| --- | --- |
| Endpoint | `https://curlhub.sh/mcp` (Streamable HTTP, stateless) |
| Data sent | The request description in each call: method, URL, headers and body. Leave real secrets out of it. |
| Credentials | None |
| Rate limit | 60 requests per minute per IP |

The plugin contains one MCP server config ([`.mcp.json`](.mcp.json)), its manifest ([`.grok-plugin/plugin.json`](.grok-plugin/plugin.json)) and this README. It runs no local code.

## Links

- Homepage: https://curlhub.sh
- Docs: https://curlhub.sh/llms.txt
- Server card: https://curlhub.sh/.well-known/mcp/server-card.json

## License

MIT. See [LICENSE](../../LICENSE).
