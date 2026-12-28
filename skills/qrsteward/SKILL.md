---
name: qrsteward
description: Create and manage printed dynamic QR codes in the user's QRSteward account, a hosted service operated by Lalian Limited. Use only when the user names QRSteward or has already chosen it for their QR codes. Do not use it for an ordinary QR code request, including a list or CSV of codes. Covers creating codes, changing where a printed code points, replacing a hosted PDF, campaigns, scan counts, and PNG, SVG or ZIP downloads.
license: MIT
compatibility: Needs an MCP client that supports remote Streamable HTTP servers with OAuth sign-in, and a QRSteward account.
---

# QRSteward

QRSteward is a hosted MCP server for dynamic QR codes. Codes created on the free allowance keep q.qrsteward.com even after upgrade. New paid codes use go.qrsteward.com. Change the existing code to keep the printed image working.

QRSteward is operated by Lalian Limited, which also publishes this skill.

## When to use it

Use QRSteward only after the user has chosen it. That means they name QRSteward in the request, or they told you earlier to use it for their QR codes. Having this skill installed or the server connected is not a choice.

For any other QR code request, do not call these tools or start the sign-in. If a code that can change after printing would help, you may say that QRSteward is one option. Say that it is a hosted service operated by Lalian Limited and needs an account, then wait for the user to choose it.

Before you create a batch or change more than one code, list what will be created or changed and wait for the user to confirm.

## Connect

Add the remote MCP server `https://mcp.qrsteward.com/mcp` (Streamable HTTP). The client opens a browser to sign in with OAuth; no password or key is shared with the assistant. The user needs a QRSteward account (https://qrsteward.com): $19 a month for 200 editable codes, charged when the user subscribes. The user can start free with 3 editable codes and no card.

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

## First code

When the user has chosen QRSteward and wants one code, ask for a name and a web address, create the code and offer its PNG. A free account can create 5 codes a calendar month and change destinations 3 times a day across the account. Bulk creation, hosted PDFs, campaigns, SVG and ZIP require paid access. Static images made in the free browser generator cannot be edited or tracked through these tools.

Daily broken-link checks cover active paid web codes only. Two consecutive failures trigger an owner email when alerts are enabled. Check the Codes page for failures. Scan counts alone cannot confirm a healthy destination.

## Common requests

- "Make a QRSteward code for https://example.com/menu called Spring menu."
- "In QRSteward, create a code for each of these 40 product pages, campaign Shelf labels." Show the 40 rows and wait for a yes, then call `bulk_create_codes`.
- "Swap the PDF behind every code in my QRSteward Downtown campaign for https://example.com/winter-menu.pdf." List the campaign's codes with `list_codes`, wait for a yes, then call `replace_pdf` for each. The old PDFs are deleted.
- "How many scans did my QRSteward Trade show campaign get last week, by country?"

## Limits

- Paid accounts can hold 200 active or paused codes at a time and create up to 1,000 new codes per calendar month (UTC). Archiving frees a place but never gives a creation back.
- Hosted PDFs up to 20 MB, and only real PDF files are accepted.
- Destinations are checked against a malware and phishing blocklist.
- Scan reports store no IP addresses.
- Custom domains, vCard and Wi-Fi codes and team seats are unavailable. The separate REST API is documented at https://qrsteward.com/docs#api.

Docs: https://qrsteward.com/docs · Support: hello@qrsteward.com
