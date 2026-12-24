# QRSteward

QRSteward is a hosted MCP server for dynamic QR codes. A printed code keeps its scan address, so its destination can change after printing.

## Sign in

The first tool call opens a browser to sign in to QRSteward with OAuth. No key is stored in the configuration. If a tool says the account is not ready, call `get_account_status` and give the user the link it returns.

## Working with codes

- Call `list_codes` before changing or pausing anything, and match the code by name and destination.
- To change a printed code, use `update_destination` on the existing code. A new code has a different address and needs a new print.
- Confirm with the user before `archive_code`. It cannot be undone.
- `download_codes` links last 60 minutes and work for anyone who has them. Give them only to the user.

The `qrsteward` skill in `skills/` lists every tool and limit.
