---
name: qrsteward
description: Create and manage printed dynamic QR codes through the QRSteward MCP server. Use when the user wants to make QR codes (one or up to 200 at once from a list or CSV), change where a printed QR code points, swap the PDF behind a code such as a restaurant menu, group codes by campaign, read scan counts, or download PNG, SVG or ZIP files.
license: MIT
compatibility: Needs an MCP client that supports remote Streamable HTTP servers with OAuth sign-in, and a QRSteward account.
---

# QRSteward

QRSteward is a hosted MCP server for dynamic QR codes. Each code prints a permanent short address on go.qrsteward.com, so the printed image never changes while its destination, PDF or state can.

## Connect

Add the remote MCP server `https://mcp.qrsteward.com/mcp` (Streamable HTTP). The client opens a browser to sign in with OAuth; no password or key is shared with the assistant. The user needs a QRSteward account (https://qrsteward.com): $9 a month for 200 editable codes, with a 7-day free trial that needs a card.

If a tool says the account is not ready, call `get_account_status` and give the user the link it returns. Never ask for a card or payment details in the chat.

## Tools

- `create_code`: one code for a web address, or for a PDF copied from a public address and hosted by QRSteward.
- `bulk_create_codes`: up to 200 codes in one call, each with an address and optional name and campaign. Rejected rows come back with a reason; if the rows would pass a limit, nothing is created.
- `list_codes`: codes with destinations, campaigns and states.
- `update_destination`: point an existing code at a new web address.
- `replace_pdf`: serve a new PDF behind an existing code; the old PDF is deleted.
- `set_campaign`: put codes in a campaign or clear it.
- `get_scan_report`: scans by day, country and device type for a code, a campaign or the account, up to 90 days.
- `download_codes`: links to PNG or SVG files, or one ZIP. Links last 60 minutes and work for anyone holding them, so share them only with the user.
- `pause_code`: show a neutral page until the code is resumed.
- `archive_code`: retire a code for good. This cannot be undone; confirm with the user first.
- `get_account_status`: whether the account is ready to use.

## Common requests

- "Make a QR code for https://example.com/menu called Spring menu."
- "Create a code for each of these 40 product pages, campaign Shelf labels."
- "Swap the PDF behind every code in the Downtown campaign for https://example.com/winter-menu.pdf." List the campaign's codes with `list_codes`, then call `replace_pdf` for each.
- "How many scans did the Trade show campaign get last week, by country?"

## Limits

- 200 active or paused codes at a time, and up to 1,000 new codes per calendar month (UTC). Archiving frees a place but never gives a creation back.
- Hosted PDFs up to 20 MB, and only real PDF files are accepted.
- Destinations are checked against a malware and phishing blocklist.
- Scan reports store no IP addresses.
- Not included: custom domains, vCard and Wi-Fi codes, team seats, and a REST API.

Docs: https://qrsteward.com/docs · Support: hello@qrsteward.com
