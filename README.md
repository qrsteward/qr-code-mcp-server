# QR code MCP server: manage printed QR codes from Claude, ChatGPT and Cursor

[![QRSteward MCP connector](https://glama.ai/mcp/connectors/com.qrsteward/qrsteward/badges/score.svg)](https://glama.ai/mcp/connectors/com.qrsteward/qrsteward)

<img src="logo.png" alt="QRSteward" width="96" align="right">

**QRSteward is a hosted MCP server for dynamic QR codes.** Connect it to Claude, ChatGPT, Cursor or any MCP client, then ask your assistant to create codes one at a time or up to 200 at once, change where a printed code points, swap the PDF behind a menu code, group codes by campaign and read scan reports.

Nothing to install. Every code's scan address is permanent, so the printed image never changes.

- **Server URL:** `https://mcp.qrsteward.com/mcp` (Streamable HTTP, OAuth 2.1 sign-in)
- **Website:** https://qrsteward.com
- **Docs:** https://qrsteward.com/docs
- **Claude directory:** https://claude.ai/directory/qrsteward
- **Pricing:** $9 a month for 200 editable codes. 7-day free trial, card required: your card is charged $9 when the trial ends, then every month, unless you cancel first. Cancel anytime from Billing in your account. https://qrsteward.com/pricing

> The server runs at the URL above, so this repository has no server code to build. It holds client configs and a small script that walks the server's OAuth discovery.

## What your assistant can do

| Tool | What it does | Try asking |
|---|---|---|
| `create_code` | One editable code that opens a web address, or a hosted PDF copied from a public address | "Make a QR code for https://example.com/menu called Spring menu." |
| `bulk_create_codes` | Up to 200 codes in one request, each with its own address, name and campaign | "Create a code for each of these 40 product pages, campaign Shelf labels." |
| `list_codes` | Codes with destinations, campaigns and states | "Which codes are in the Trade show campaign?" |
| `update_destination` | Point a printed code at a new address | "Send the Spring menu code to https://example.com/summer-menu instead." |
| `replace_pdf` | Serve a new PDF behind the same printed code | "Swap the PDF behind every code in the Downtown campaign for https://example.com/winter-menu.pdf." |
| `set_campaign` | Put codes in a campaign, or clear it | "Put the five window poster codes in a campaign called Window posters." |
| `get_scan_report` | Scans by day, country and device type for a code, a campaign or the account, up to 90 days | "How many scans did the Trade show campaign get last week, by country?" |
| `download_codes` | Links to PNG or SVG files, or one ZIP; links last 60 minutes | "Give me SVG files of every code in Shelf labels as a ZIP." |
| `pause_code` | Show a neutral page until resumed | "Pause the Black Friday code." |
| `archive_code` | Retire a code for good | "Archive the 2025 event codes." |
| `get_account_status` | Whether the account is ready, with a link if not | "Is QRSteward ready to use?" |

Every destination is checked against a malware and phishing blocklist when it is set or changed. Scan reports store no IP addresses.

## Connect

1. Create an account at https://qrsteward.com.
2. Add the server to your client with one of the guides below.
3. Sign in in the browser and approve access. Your assistant never sees a password or key.
4. Ask: "Is QRSteward ready to use?"

### Claude (claude.ai, Claude Desktop and the mobile apps)

Open https://claude.ai/directory/qrsteward and choose **Connect**, or go to Settings → Connectors → **Add custom connector** and paste `https://mcp.qrsteward.com/mcp`.

### ChatGPT

1. Settings → Apps & Connectors → Advanced → turn on **Developer mode**.
2. Back in Apps & Connectors choose **Create**, name it QRSteward, paste `https://mcp.qrsteward.com/mcp` as the MCP server URL, and choose **OAuth**.
3. Sign in to QRSteward when asked.

Developer mode availability depends on your ChatGPT plan, and a workspace admin may need to allow custom connectors.

### Claude Code

```sh
claude mcp add --transport http qrsteward https://mcp.qrsteward.com/mcp
```

Then run `/mcp` in Claude Code and choose **qrsteward** to sign in. The same command is in [`configs/claude-code.sh`](configs/claude-code.sh).

### Cursor

Add [`configs/cursor.json`](configs/cursor.json) to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "qrsteward": {
      "url": "https://mcp.qrsteward.com/mcp"
    }
  }
}
```

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=qrsteward&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.qrsteward.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Or add it under `mcpServers` in `.kiro/settings/mcp.json`:

```json
{
  "mcpServers": {
    "qrsteward": {
      "url": "https://mcp.qrsteward.com/mcp"
    }
  }
}
```

### VS Code

Add [`configs/vscode.json`](configs/vscode.json) to `.vscode/mcp.json`:

```json
{
  "servers": {
    "qrsteward": {
      "type": "http",
      "url": "https://mcp.qrsteward.com/mcp"
    }
  }
}
```

### Other MCP clients

Any client that supports remote Streamable HTTP servers with OAuth works. [`examples/oauth-discovery.sh`](examples/oauth-discovery.sh) prints the protected-resource and authorization-server metadata the client reads to sign in.

## Agent skill

[`skills/qrsteward/SKILL.md`](skills/qrsteward/SKILL.md) teaches an agent how to connect to and use the server, in the Agent Skills format. The same skill is published at `https://qrsteward.com/.well-known/skills/index.json` for agents that read skills from a website (Hermes: `well-known:https://qrsteward.com/.well-known/skills/qrsteward`).

## Limits

- 200 editable codes at a time (active and paused codes count, archived ones do not), and up to 1,000 new codes per calendar month (UTC). A request that would pass either limit creates nothing.
- Hosted PDFs up to 20 MB. Scans are not metered.
- If you cancel, codes keep redirecting for 12 months, then show a neutral "no longer active" page. A code's address is never reassigned or sold.
- Not included: custom redirect domains, vCard and Wi-Fi code types, team seats and a REST API.

## Support and privacy

- Support: hello@qrsteward.com · https://qrsteward.com/support
- Privacy policy: https://qrsteward.com/privacy
- Terms: https://qrsteward.com/terms

QRSteward is operated by Lalian Limited.
