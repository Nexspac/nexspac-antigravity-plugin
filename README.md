# Nexspac Plugin for Google Antigravity

Connect your subscribed Nexspac business apps to Google Antigravity using one secure OAuth 2.1 remote MCP connection (`https://mcp.nexspac.com/mcp`).

## What's Included

- **Remote MCP Server (`mcp_config.json`):** Connects to `https://mcp.nexspac.com/mcp` via Streamable HTTP + OAuth 2.1.
- **Khata Books Review Skill (`skills/khata-books-review/SKILL.md`):** Guides Personal vs. Business mode checks, ledger lookups, period comparisons (`khata_compare_periods`), savings insights, bank-statement reconciliation review tables, and portal-confirmed write actions.

## Quick Install

Clone this repository directly into your Antigravity plugins folder as `nexspac`:

### macOS / Linux

```bash
git clone https://github.com/Nexspac/nexspac-antigravity-plugin.git ~/.gemini/config/plugins/nexspac
```

### Windows (PowerShell)

```powershell
git clone https://github.com/Nexspac/nexspac-antigravity-plugin.git "$env:USERPROFILE\.gemini\config\plugins\nexspac"
```

## Manual Local Install

Alternatively, download the release archive or copy this folder to:

- **macOS / Linux:** `~/.gemini/config/plugins/nexspac/`
- **Windows:** `%USERPROFILE%\.gemini\config\plugins\nexspac\`

> Keep the folder named `nexspac` so it matches `"name": "nexspac"` in `plugin.json`.

## Setup & Sign-In

1. Open Google Antigravity and go to **Customizations → Plugins** (or run `/plugin`).
2. Enable **Nexspac** (restart Antigravity if the newly added folder does not appear yet).
3. Complete the OAuth 2.1 sign-in prompt at `https://app.nexspac.com/oauth/consent`.
4. Your subscribed Nexspac tools and the `khata-books-review` skill are now ready to use.

## Updating

```bash
# macOS / Linux
git -C ~/.gemini/config/plugins/nexspac pull
```

```powershell
# Windows (PowerShell)
git -C "$env:USERPROFILE\.gemini\config\plugins\nexspac" pull
```

## Uninstall

Disable or remove **Nexspac** under **Customizations → Plugins**, or delete the plugin folder:

- **macOS / Linux:** `rm -rf ~/.gemini/config/plugins/nexspac`
- **Windows (PowerShell):** `Remove-Item -Recurse -Force "$env:USERPROFILE\.gemini\config\plugins\nexspac"`

## Security

- No API keys or client secrets are stored in this plugin — authentication uses OAuth 2.1 with per-account scopes.
- High-risk write operations (`post`, `bulk_post`, `update`, and single-entry `delete`) always return a confirmation link (`approve_url`) to review and approve in `app.nexspac.com`.
- You can inspect or revoke connected AI clients anytime from **AI Connections** in the Nexspac Portal.

## Links

- Documentation: https://app.nexspac.com/docs/mcp
- Privacy Policy: https://app.nexspac.com/policy#mcp
- Terms of Use: https://app.nexspac.com/terms#mcp
- Support: nexspac@hackhunt.in
