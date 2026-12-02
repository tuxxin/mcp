# webshot.site MCP server

webshot.site renders a public URL in headless Chrome inside an isolated sandbox and returns a preview image, a link to the full image or PDF, and metadata. Use it to see how a page looks on desktop, tablet or mobile, or to inspect an unfamiliar or suspicious site without opening it in your own browser.

| | |
| --- | --- |
| Endpoint | `https://webshot.site/mcp` |
| Transport | Streamable HTTP, JSON responses, stateless (no session id) |
| Protocol | `2026-07-28` (per-request `_meta`, `server/discover`), and the `initialize` handshake for `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05` |
| Auth | Optional API key |
| Client key | `tuxxin-webshot` |
| Docs | https://webshot.site/llms.txt |
| Server card | https://webshot.site/mcp/server-card |

`/mcp` accepts POST only. GET and DELETE return 405 because the server offers no SSE stream and no sessions.

## Client config

[`mcp.json`](mcp.json):

```json
{
  "mcpServers": {
    "tuxxin-webshot": {
      "type": "http",
      "url": "https://webshot.site/mcp"
    }
  }
}
```

The config uses the free tier. To use a paid key, add a header that reads it from `WEBSHOT_API_KEY`:

```json
{
  "mcpServers": {
    "tuxxin-webshot": {
      "type": "http",
      "url": "https://webshot.site/mcp",
      "headers": {
        "Authorization": "Bearer ${WEBSHOT_API_KEY}"
      }
    }
  }
}
```

Claude Code:

```sh
claude mcp add --transport http tuxxin-webshot https://webshot.site/mcp
```

## Authentication

None for the free tier. A paid key (`wsk_` prefix) bills captures to the key's plan instead of the per-IP bucket:

```
Authorization: Bearer <WEBSHOT_API_KEY>
```

Keys are sold at https://webshot.site/pricing (Starter $1.99, Pro $6.99, Business $19.99 a month) and issued immediately. With an invalid key, each tool call returns a tool error that names the problem. The server reads the key from the header only and ignores a key in the URL.

## Tools

### capture_sandbox_webshot

Screenshot or PDF of a public URL at desktop, tablet or mobile size. Private, loopback and cloud-metadata addresses are refused. Access: Free.

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `url` | string | yes |  | Public http(s) URL. A bare domain such as `example.com` is fetched over https. |
| `viewport` | string: `desktop`, `tablet`, `mobile` |  | `desktop` | desktop 1920x1080, tablet 834x1194 at 2x, mobile 390x844 at 3x. |
| `full_page` | boolean |  | `false` | Whole scrollable page (2 credits, capped at 16,384 px tall) instead of the first screen (1 credit). |
| `format` | string: `jpg`, `png`, `webp`, `pdf` |  | `jpg` | File type of the full capture. Credits are the same for every format. |
| `theme` | string: `system`, `light`, `dark` |  | `system` | Color scheme requested from the page (`prefers-color-scheme`). |
| `include_preview` | boolean |  | `true` | Include a JPEG preview of the top of the page (longest side 1280 px). |

The result holds:

- a JPEG `image` block with the preview, so the model can see the page,
- a text block with the JSON metadata: `ok`, `image_url`, `format`, `mode`, `theme`, `bytes`, `source_host`, `credits`, `retention`,
- for protocol `2025-06-18` and later, the same metadata as `structuredContent` (declared in `outputSchema`) and a `resource_link` to `image_url`.

`image_url` is a public `https://webshot.site/shot/<32-hex>` link that needs no key or session. Captures are deleted 72 hours after they are taken.

A failed capture (blocked address, rate limit, site down, invalid key) returns a normal result with `isError: true` and a plain-language reason, including the seconds to wait after a rate limit.

### get_webshot_usage

Credits left, when the next credit arrives, and the plan limits for the caller (the per-IP bucket without a key, the plan quota with one). No parameters. Costs nothing. Access: Free.

## Rate limits

The free tier allows 5 credits per 15 minutes per client IP, refilling one credit every 3 minutes. A viewport capture costs 1 credit and a `full_page` capture costs 2, so a full bucket covers 5 viewport captures or 2 full-page captures. Output format does not change the cost. Most captures finish in 2 to 15 seconds and heavy pages take up to 60; set a client timeout of at least 90 seconds.

Paid keys use the allowance of their plan.
