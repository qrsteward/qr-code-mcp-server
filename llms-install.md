# Installing the QRSteward MCP server

QRSteward is a hosted MCP server for dynamic QR codes. There is nothing to clone, build or run locally, and no API key to copy.

## 1. Add the server

In Cline, run this command in a terminal:

```bash
cline mcp add qrsteward https://mcp.qrsteward.com/mcp --transport streamableHttp --yes
```

Or add this entry to the MCP settings file (in the Cline extension: MCP Servers, then Remote Servers, or edit `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "qrsteward": {
      "type": "streamableHttp",
      "url": "https://mcp.qrsteward.com/mcp"
    }
  }
}
```

Other clients that support remote MCP servers use the same URL: `https://mcp.qrsteward.com/mcp` (Streamable HTTP).

## 2. Sign in

The server uses OAuth 2.1 with PKCE and dynamic client registration. When the client first connects it asks you to authorize the server and opens a browser window at `https://app.qrsteward.com`. Sign in or create an account (eligible accounts can start free, no card), verify your email, then allow the connection. The client stores the token; nothing needs to be pasted into the settings file.

## 3. Check it works

Ask: "Is QRSteward ready to use?" Then ask: "Create one QR code called Store 01 for https://example.com/ and give me its PNG link."

To see a destination change after printing, ask: "Change Store 01 to https://example.org/." Allow about a minute and scan the same image again.

The full tool list is in [README.md](README.md). Documentation: https://qrsteward.com/docs. Support: hello@qrsteward.com.
