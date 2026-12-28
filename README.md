# QR code MCP server: manage printed QR codes from Claude, ChatGPT and Cursor

**[QRSteward](https://qrsteward.com/?ref=github-readme)** · Website: [qrsteward.com](https://qrsteward.com/?ref=github-readme) · Make QR codes you can still change after printing, and track their scans.

[![QRSteward MCP connector](https://glama.ai/mcp/connectors/com.qrsteward/qrsteward/badges/score.svg)](https://glama.ai/mcp/connectors/com.qrsteward/qrsteward)

<img src="logo.png" alt="QRSteward" width="96" align="right">

**QRSteward is a hosted MCP server for dynamic QR codes.** Connect it to Claude, ChatGPT, Cursor or another compatible client. Create one web code, change its destination after printing and check its scans. A paid account also supports spreadsheet batches, campaign reports and replaceable hosted PDFs.

Nothing to install. Every code's scan address is permanent, so the printed image never changes.

- **Server URL:** `https://mcp.qrsteward.com/mcp` (Streamable HTTP, OAuth 2.1 sign-in)
- **Website:** [qrsteward.com](https://qrsteward.com/?ref=github-readme)
- **Docs:** [qrsteward.com/docs](https://qrsteward.com/docs?ref=github-readme)
- **Claude directory:** https://claude.ai/directory/qrsteward
- **ChatGPT plugin** [Open QRSteward in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b07125b378c819188f647a23e50e973)
- **Free** Eligible accounts can hold 3 editable web codes and create 5 per calendar month, one at a time. PNG downloads and scan reports are included. No card needed.
- **Paid** [US $19 per month](https://qrsteward.com/pricing?ref=github-readme), charged at checkout and renewed monthly until cancelled. Cancel anytime in Billing. Access lasts through the paid period.

For a first print test, ask “Create one QR code called Store 01 for https://example.com/ and give me its PNG.” Scan it, then ask “Change Store 01 to https://example.org/.” Allow about a minute and scan the original image again.

> The server runs at the URL above, so this repository has no server code to build. It holds client configs and a small script that walks the server's OAuth discovery.

## What your assistant can do

| Tool | What it does | Try asking |
|---|---|---|
| `create_code` | One editable code that opens a web address, or a hosted PDF copied from a public address | "Make a QR code for https://example.com/menu called Spring menu." |
| `bulk_create_codes` | Up to 200 web codes in one paid request, each with its own address, name and campaign | "Create a code for each of these 40 product pages, campaign Shelf labels." |
| `list_codes` | Codes with destinations, campaigns and states | "Which codes are in the Trade show campaign?" |
| `update_destination` | Point a printed code at a new address | "Point the Spring menu code at https://example.com/summer-menu instead." |
| `replace_pdf` | Serve a new PDF behind the same printed code | "Swap the PDF behind every code in the Downtown campaign for https://example.com/winter-menu.pdf." |
| `set_campaign` | Put codes in a campaign, or clear it | "Put the five window poster codes in a campaign called Window posters." |
| `get_scan_report` | Scans by day, country and device type for a code, a campaign or the account, up to 90 days | "How many scans did the Trade show campaign get last week, by country?" |
| `download_codes` | Links to PNG or SVG files, or one ZIP; links last 60 minutes | "Give me SVG files of every code in Shelf labels as a ZIP." |
| `pause_code` | Show a neutral page until resumed | "Pause the Black Friday code." |
| `archive_code` | Retire a code for good | "Archive the 2025 event codes." |
| `get_account_status` | Whether the account is ready, with a link if not | "Is QRSteward ready to use?" |

Every destination is checked against a malware and phishing blocklist when it is set or changed. Scan reports store no IP addresses.

## Connect

1. Create an account at [qrsteward.com](https://qrsteward.com/?ref=github-readme).
2. Add the server to your client with one of the guides below.
3. Sign in in the browser and approve access. Your assistant never sees a password or key.
4. Ask: "Is QRSteward ready to use?"

### Claude (claude.ai, Claude Desktop and the mobile apps)

Open https://claude.ai/directory/qrsteward and choose **Connect**, or go to Settings → Connectors → **Add custom connector** and paste `https://mcp.qrsteward.com/mcp`.

### ChatGPT

Open the [QRSteward plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b07125b378c819188f647a23e50e973), sign in to QRSteward, verify your email and approve the connection. The [connection guide](https://qrsteward.com/docs?ref=github-readme#connect) also covers custom MCP setup.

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

### Cline

```sh
cline mcp add qrsteward https://mcp.qrsteward.com/mcp --transport streamableHttp --yes
```

Cline opens the browser to sign in. Step-by-step notes for Cline and other agents are in [llms-install.md](llms-install.md).

### Plugin package

This repository is also a plugin. [`plugin.json`](plugin.json), [`mcp.json`](mcp.json) and [`skills/`](skills/qrsteward/SKILL.md) follow the [Agent Plugins](https://agent-plugins.org) format, and [`gemini-extension.json`](gemini-extension.json) serves Gemini CLI. The package holds configuration and one skill. It runs no code on your machine and does not update itself. The script in [`examples/`](examples/oauth-discovery.sh) is a demonstration that no client loads.

```sh
gemini extensions install https://github.com/qrsteward/qr-code-mcp-server
```

What to know before you install it:

- Every tool call goes to `https://mcp.qrsteward.com/mcp` and acts on the QRSteward account you sign in with. The server supplies the tool list when it runs.
- Tools can create codes, change where printed codes lead, replace hosted PDFs, and pause or archive codes. Archiving cannot be undone.
- Sign-in uses OAuth in your browser. Your client stores the token.
- In Hermes the server is marked untrusted, so Hermes asks before running a tool that can make changes.

### Other MCP clients

Any client that supports remote Streamable HTTP servers with OAuth works. [`examples/oauth-discovery.sh`](examples/oauth-discovery.sh) prints the protected-resource and authorization-server metadata the client reads to sign in.

## Agent skill

[`skills/qrsteward/SKILL.md`](skills/qrsteward/SKILL.md) teaches an agent how to connect to and use the server, in the Agent Skills format. It applies only when you name QRSteward or have already chosen it for your QR codes, and it asks before a bulk change. The same skill is published at `https://qrsteward.com/.well-known/skills/index.json` for agents that read skills from a website (Hermes: `well-known:https://qrsteward.com/.well-known/skills/qrsteward`).

## Limits

- Free codes keep their `q.qrsteward.com` address after upgrade. The account can change free destinations 3 times per day. During their first 24 hours, free codes allow up to 30 scans a minute per region.
- Paid codes use `go.qrsteward.com`. The paid account holds 200 editable codes at a time (active and paused codes count, archived ones do not), and up to 1,000 new codes per calendar month (UTC). A request that would pass either limit creates nothing.
- Paid accounts can host PDFs up to 20 MB each. [Daily link checks](https://qrsteward.com/?ref=github-readme) cover active paid web codes only. With alerts enabled, the owner gets an email after two consecutive failures.
- After paid access ends, active codes keep redirecting for 12 months, then show a neutral "no longer active" page. A code's address is never reassigned or sold.
- Custom redirect domains, vCard and Wi-Fi code types and team seats are unavailable. The [REST API](https://qrsteward.com/docs?ref=github-readme#api) is also available for your own software.

## Support and privacy

- Support: hello@qrsteward.com · https://qrsteward.com/support
- Privacy policy: https://qrsteward.com/privacy
- Terms: https://qrsteward.com/terms

QRSteward is operated by Lalian Limited.
