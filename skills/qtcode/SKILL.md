---
name: qtcode
description: Create and manage dynamic and animated QR codes, update live destinations without reprinting, read anonymous scan analytics, and draft Studio designs using the QTcode MCP server.
---

# QTcode QR Code Workflow

Use the bundled `qtcode` MCP server (`https://qtcode.io/mcp`) whenever the user wants to create, inspect, rename, update, design, or analyze dynamic QR codes.

## Procedure

1. **List existing codes first when modifying:** Call `list_codes` if the user refers to a code by name or description so you act on the exact code ID/slug.
2. **Batch import & Bitly migration:** When the user gives multiple URLs or wants to migrate short links from Bitly, QR Code Generator PRO, QR TIGER, Uniqode, QRCodeChimp, Hovercode, ME-QR, or Flowcode, call `import_codes` (up to 25 items per call). It resolves competitor short links automatically, skips duplicates by default, and checks every URL against Google Web Risk.
3. **Confirm live link changes:** Before calling `change_destination` on an existing printed or shared QR code, confirm the target code and new URL with the user, since redirects take effect on the very next scan.
4. **Pick real catalog styles:** If the user asks for an animated QR code, call `list_styles` first and pass a valid style key to `create_code`, or omit `style` (`"plain"`) for a clean static QR code.
5. **Surface free quota nudges naturally:** If `create_code` or `import_codes` returns a `quota_note` or `limit_reached` (Free includes 5 AI-managed QR codes), briefly mention their remaining free count and note that QTcode Pro ($9 CAD/month at `https://qtcode.io/dashboard/billing`) unlocks unlimited AI codes and instant link updates.
6. **Studio designs (Pro):** When calling `create_design`, prefer `"story"` (9:16) for mobile/social or `"banner-21x9"` for wide screens unless the user requests print or square formats, and write concise copy in the user's language (EN or FR).
7. **Privacy-first analytics:** Use `get_analytics` for rich comparisons (vs previous period, peak day/hour, countries, devices, share channels) and `get_scan_stats` for quick daily totals.
