# QTcode Plugin for Google Antigravity

[![mcptry](https://mcptry.com/badge/io.qtcode/qtcode)](https://mcptry.com/servers/io.qtcode/qtcode)

Create dynamic and animated QR codes, update where printed codes point without reprinting, draft Studio designs, and read anonymous scan analytics directly inside **Google Antigravity** via QTcode's remote Streamable HTTP MCP server (`https://qtcode.io/mcp`).

Available natively in **English** ([qtcode.io](https://qtcode.io)) and **French** ([qtcode.io/fr/](https://qtcode.io/fr/)).

## What's Included

- **Remote MCP Server (`qtcode`):** Connects to `https://qtcode.io/mcp` using OAuth 2.1 (no API keys to copy). Supports interactive MCP App views (`ui://qtcode/codes`).
- **Skill (`qtcode`):** Guides the agent through creating dynamic codes, batch-importing Bitly/competitor links, checking Google Web Risk link safety, updating live destinations safely, reading anonymous analytics, and art-directing full Studio 2.2 designs (18 backdrops, 20 gradients, 9 patterns, 31 exportable animated Catalog Scenes, 12 display fonts, full QR styling & custom HTTPS background images).

## Tools (10)

| Tool | Type | Description |
| --- | --- | --- |
| `import_codes` | Write | Batch-import 1 to 25 links at once; auto-expands short links from Bitly and 7 other QR services, skips duplicates, and screens every URL |
| `list_codes` | Read | List all your QR codes with short links, destinations, safety status, and 30-day scans |
| `create_code` | Write | Create a new dynamic QR code (up to 5 free AI codes on Free, unlimited on Pro) |
| `change_destination` | Write | Update where a printed QR code redirects on the next scan (unlimited on Pro) |
| `rename_code` | Write | Rename a code internally without changing its QR image or short link |
| `get_analytics` | Read | Period-over-period scan report, peak day/hour, countries, devices, and share channels |
| `get_scan_stats` | Read | Daily scan counts, countries, device types, and channels |
| `list_styles` | Read | Browse catalog motion styles |
| `create_design` | Pro | Art-direct a full Studio 2.2 design (18 backdrops, 20 gradients, 9 patterns, embedded Catalog Scene, 12 display fonts, QR styling & custom `background_image_url`) ready for PNG, 300 dpi PDF, GIF & 1080p MP4 export |
| `list_designs` | Read | List your saved Studio designs with direct export links |

## Safety & Privacy

- Scans are strictly anonymous (no IP addresses, no cookies, no ads, no trackers — Québec Law 25 compliant).
- AI connectors can never delete codes, access billing details, or modify account credentials.
- Revoke access anytime at [qtcode.io/dashboard/profile](https://qtcode.io/dashboard/profile).

## Links

- Website (EN / FR): [https://qtcode.io](https://qtcode.io) · [https://qtcode.io/fr/](https://qtcode.io/fr/)
- Antigravity & Gemini Guide: [https://qtcode.io/antigravity](https://qtcode.io/antigravity) · [https://qtcode.io/fr/antigravity](https://qtcode.io/fr/antigravity)
- Docs: [https://qtcode.io/docs](https://qtcode.io/docs)
- Privacy Policy: [https://qtcode.io/privacy](https://qtcode.io/privacy)
- Terms of Service: [https://qtcode.io/terms](https://qtcode.io/terms)
- MCP Server Card: [https://qtcode.io/.well-known/mcp/server-card.json](https://qtcode.io/.well-known/mcp/server-card.json)
- Verified MCP Status (mcptry): [https://mcptry.com/servers/io.qtcode/qtcode](https://mcptry.com/servers/io.qtcode/qtcode)
