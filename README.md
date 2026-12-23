<p align="center">
  <img src="assets/logo.svg" alt="MailConnect.ai — Email, IMAP & SMTP MCP Server" width="84" height="84" />
</p>

<h1 align="center">MailConnect.ai — Universal Email MCP Server (IMAP &amp; SMTP)</h1>

<p align="center">
  <strong>Connect Gmail, iCloud Mail, Yahoo Mail, Fastmail, Zoho Mail, GMX, AOL, QQ Mail, 163.com &amp; any corporate IMAP/SMTP mailbox to ChatGPT, Claude, Cursor, Antigravity, VS Code and any MCP client.</strong>
</p>

<p align="center">
  <a href="https://mailconnect.ai"><strong>Website (mailconnect.ai)</strong></a> ·
  <a href="https://mailconnect.ai/mcp"><strong>Hosted MCP Endpoint</strong></a> ·
  <a href="https://mailconnect.ai/privacy"><strong>Privacy</strong></a> ·
  <a href="https://mailconnect.ai/terms"><strong>Terms</strong></a> ·
  <a href="https://mailconnect.ai/contact"><strong>Contact</strong></a>
</p>

<p align="center">
  <a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MailConnect.ai&connectorUrl=https%3A%2F%2Fmailconnect.ai%2Fmcp"><img src="https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Add MailConnect.ai to Claude" /></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=ai.mailconnect/mail"><img src="https://img.shields.io/badge/Official_MCP_Registry-ai.mailconnect%2Fmail-2563eb?style=for-the-badge" alt="Official MCP Registry: ai.mailconnect/mail" /></a>
</p>

---

## Why MailConnect.ai?

Most email integrations lock you into a single vendor or force you to paste raw passwords into local config files. **MailConnect.ai** is a hosted, multi-account **Model Context Protocol (MCP)** server over **Streamable HTTP + OAuth 2.1 (PKCE)** that works with **any standard IMAP & SMTP mailbox** — personal or custom business domain — in 60 seconds, with **zero local installation** and **zero Node.js / Docker setup**.

- **One MCP URL for every AI client:** `https://mailconnect.ai/mcp`
- **Works with any IMAP/SMTP provider:** Gmail, Google Workspace, iCloud Mail, Yahoo Mail, Fastmail, Zoho Mail, GMX, Web.de, AOL, QQ Mail, NetEase 163/126, Hostinger, Namecheap, cPanel, Postfix/Dovecot, and custom corporate mail servers.
- **Multiple mailboxes at once:** Connect personal, work, support, and billing inboxes — search and triage them together or pick a specific mailbox per tool call.
- **OAuth 2.1 + PKCE & scoped permissions:** When your AI client connects, you choose **which mailboxes** it may access and grant granular scopes (`read`, `write`, `send`, `delete`).
- **Security-first design:** Credentials are encrypted at rest with AES-256-GCM, attachments are streamed safely without blowing up context windows, and strict SSRF protection blocks private/internal networks.
- **7-day free trial (no credit card required):** Up to 3 mailboxes during trial, up to 10 mailboxes on Pro ($5/month).
- **12 UI languages:** English, 中文, हिन्दी, বাংলা, العربية (RTL), 日本語, Русский, Français, Italiano, Deutsch, Español, Português.

---

## Quick Setup (1 Minute, Zero Install)

> **Hosted MCP Endpoint:** `https://mailconnect.ai/mcp`

### ChatGPT (Web & App)
1. Open **Settings → Apps & Connectors → Advanced settings** and enable **Developer mode**.
2. Click **Create**, name it `MailConnect.ai`, paste `https://mailconnect.ai/mcp`, and choose **OAuth**.
3. Sign in to `MailConnect.ai`, select the mailboxes and permissions you want to share, and enable the connector in chat.

### Claude (claude.ai & Claude Desktop)
1. Open **Settings → Connectors → Add custom connector**.
2. Set the name to `MailConnect.ai`, paste `https://mailconnect.ai/mcp`, and click **Add**.
3. Click **Connect**, sign in to `MailConnect.ai`, and approve mailbox scopes.

### Antigravity (Plugin or Raw MCP Config)
Install this repository as an Antigravity plugin (includes `plugin.json`, `mcp_config.json`, and the `mailconnect` skill), or add to your MCP config:

```json
{
  "mcpServers": {
    "mail": {
      "serverUrl": "https://mailconnect.ai/mcp"
    }
  }
}
```

### Cursor / VS Code / Windsurf / Generic Streamable HTTP MCP Client
Add to `~/.cursor/mcp.json` (or your client's MCP configuration):

```json
{
  "mcpServers": {
    "mailconnect-ai": {
      "url": "https://mailconnect.ai/mcp"
    }
  }
}
```

Then click **Needs login / Connect** to authorize via OAuth 2.1 in your browser.

---

## Real-World AI Use Cases

| Use Case | Example Prompt |
|---|---|
| **Morning Inbox Triage** | *"Summarize all unread emails from today across my work and personal mailboxes, and highlight urgent ones."* |
| **Invoice & Receipt Extraction** | *"Find all invoices and receipts from last month, read the PDF attachments, and build a totals table."* |
| **Smart Reply Drafting** | *"Read the full thread with Alex about the Q2 contract and save a concise, polite reply draft."* |
| **Order & Delivery Tracking** | *"Search my inbox for recent order confirmations and tracking numbers, and show their status."* |
| **Multi-Mailbox Search** | *"Search all connected mailboxes for the signed NDA from Acme Corp and show key dates and terms."* |
| **Inbox Cleanup** | *"Find unread newsletters older than 30 days and move them to the Archive folder."* |

---

## Available MCP Tools (12 Tools)

All tools include explicit MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) and require the corresponding OAuth 2.1 scope.

| Tool | Scope | Description |
|---|---|---|
| `imap_list_accounts` | `mail:read` | List connected mailboxes available to the current OAuth session. |
| `imap_check_connection` | `mail:read` | Verify live IMAP/SMTP connectivity and TLS handshake for a mailbox. |
| `imap_list_folders` | `mail:read` | List IMAP folders (`INBOX`, `Sent`, `Drafts`, `Archive`, custom folders) with message counts. |
| `imap_search_messages` | `mail:read` | Search emails by sender, recipient, subject, body text, date range, unread/flagged status, or attachments. |
| `imap_read_message` | `mail:read` | Read full email headers, plain-text/HTML body, and attachment metadata. |
| `imap_list_attachments` | `mail:read` | List attachments of a message with filename, MIME type, size, and `partId`. |
| `imap_download_attachment` | `mail:read` | Download an attachment by `partId` (supports safe text/PDF inspection). |
| `imap_create_draft` | `mail:write` | Save an email draft into the mailbox's Drafts folder without sending. |
| `imap_set_read` | `mail:write` | Mark a message as read or unread. |
| `imap_move_message` | `mail:write` | Move a message between IMAP folders. |
| `imap_trash_message` | `mail:delete` | Move a message to Trash (never permanently expunged blindly). |
| `smtp_send_message` | `mail:send` | Send a new email or reply via SMTP (with optional CC, BCC, reply-to threading, and attachments). |

---

## Supported Email Providers

Works out of the box with presets and standard IMAP/SMTP TLS for:

- **Gmail / Google Workspace** (with App Password)
- **iCloud Mail** (`@icloud.com`, `@me.com`, `@mac.com` with App-Specific Password)
- **Yahoo Mail**
- **Fastmail**
- **Zoho Mail**
- **GMX / Web.de / AOL**
- **QQ Mail / 163.com / 126.com**
- **Any custom domain / corporate IMAP + SMTP server** (Postfix, Dovecot, Roundcube, cPanel, Plesk, Hostinger, Namecheap, Migadu, Mailbox.org, Purelymail, Proton Mail Bridge, etc.)

---

## Discovery & Registry Metadata

- **Official MCP Registry ID:** `ai.mailconnect/mail`
- **MCP Endpoint:** `https://mailconnect.ai/mcp`
- **Server Card:** `https://mailconnect.ai/.well-known/mcp/server-card.json`
- **OAuth Protected Resource Metadata:** `https://mailconnect.ai/.well-known/oauth-protected-resource`
- **OAuth Authorization Server Metadata:** `https://mailconnect.ai/.well-known/oauth-authorization-server`

---

## Support & Links

- **Website & Dashboard:** https://mailconnect.ai
- **Contact & Support:** https://mailconnect.ai/contact
- **Privacy Policy:** https://mailconnect.ai/privacy
- **Terms of Service:** https://mailconnect.ai/terms
- **License:** MIT (plugin/connector metadata in this repository)
