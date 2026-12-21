<p align="center">
  <img src="https://lentra.pl/icon-512.png" alt="Lentra" width="96" height="96">
</p>

# Lentra MCP server

Polish public procurement for construction companies and medical suppliers, inside your AI assistant.

[Lentra](https://lentra.pl) monitors and analyses public tenders in Poland for construction companies and medical suppliers (BZP, TED and Baza Konkurencyjności; for construction also selected BIP bulletins and Gov.pl). The Lentra MCP server gives an AI assistant the same data your team sees in the Lentra app. The assistant can search open tenders by your company's search profiles, read each lot's facts, deadlines and analysis of the tender documentation, follow buyer Q&A and changes, open the original files, and manage your team's work on a tender.

This repository documents the hosted server. It does not contain the server's source code.

| | |
|---|---|
| Endpoint | `https://app.lentra.pl/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 with your Lentra account (no API keys) |
| MCP Registry | `pl.lentra/lentra` |
| Language of results | Polish |
| Docs (PL) | https://lentra.pl/asystent-ai-przetargi |

## Requirements

- A Lentra account. Sign up at [lentra.pl](https://lentra.pl), where you can start a free trial.
- An MCP client that supports remote servers with OAuth: GitHub Copilot in VS Code, Claude, ChatGPT, Cursor, Claude Code, Codex and others.

The server works in the workspaces of your Lentra account, with that account's permissions; an account in several workspaces names the one to work in.

## Setup

### VS Code (GitHub Copilot)

Run **MCP: Add Server** from the Command Palette, choose **HTTP** and enter `https://app.lentra.pl/mcp`. Or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "lentra": {
      "type": "http",
      "url": "https://app.lentra.pl/mcp"
    }
  }
}
```

The first time Copilot agent mode uses a Lentra tool, VS Code opens the Lentra sign-in.

### Cursor

Add this to `~/.cursor/mcp.json`, then click **Connect** next to `lentra` in the MCP settings:

```json
{
  "mcpServers": {
    "lentra": {
      "url": "https://app.lentra.pl/mcp"
    }
  }
}
```

### Claude

Lentra is in the Claude connectors directory. Open [Lentra in the directory](https://claude.ai/directory/connectors/lentra), click **Connect** and sign in with your Lentra account.

### Claude Code

```bash
claude mcp add --transport http lentra https://app.lentra.pl/mcp
claude mcp login lentra
```

### Codex

```bash
codex mcp add lentra --url https://app.lentra.pl/mcp
codex mcp login lentra
```

### ChatGPT

In ChatGPT open **Plugins**, choose **+** and **Add custom MCP server**. Enter `https://app.lentra.pl/mcp`, choose OAuth and sign in with your Lentra account.

## Tools

| Tool | What it does | Changes data |
|---|---|---|
| `get_workspace` | Your workspace: name, your role and permissions, plan status, team members and search profiles. | No |
| `search_procurements` | Searches tenders like the Lentra search page, within a search profile or without one, by text and date range. | No |
| `get_procurement` | One tender: summary with lots, bids, links and your team's work, a lot's documentation analysis, criteria, bids and Q&A, history of changes, and files. | No |
| `get_management` | Your team's tender pipeline: counts per status, tenders in a status, upcoming deadlines and your notifications. | No |
| `get_file` | A download link to an original file from the tender documentation. Each link lasts 15 minutes. | No |
| `search` | Text search over tenders, in the shape ChatGPT connectors and deep research expect. | No |
| `fetch` | One tender as a document, in the shape ChatGPT connectors and deep research expect. | No |
| `manage_procurement` | Changes your team's work on a tender: pipeline status, assignees, or turning monitoring off. | Yes |
| `order_procurement` | Orders a documentation analysis or monitoring for a tender, for the credits shown by `get_procurement`. A repeated order from the same revision is not charged again. | Yes, spends credits |
| `send_feedback_to_lentra` | Sends feedback to the Lentra team with your e-mail and workspace. | Yes |

Every tool declares MCP annotations (`readOnlyHint`, `destructiveHint`), so clients can ask before a tool changes data.

## Example prompts

- "Find open road construction tenders in Małopolska from the last two weeks and list their deadlines."
- "Summarise the participation conditions and required documents for lot 2 of this tender."
- "What did the buyer answer in the latest Q&A, and did the deadline change?"
- "Which tenders assigned to me are due this week?"

## Data and security

- The assistant sees only what your Lentra account sees, in your workspace.
- Tender descriptions, notices, questions, answers and file names come from buyers and contractors, not from Lentra.
- To disconnect, remove the server in your client or revoke the connection under **Połączenia** in the Lentra app.
- Security: https://lentra.pl/bezpieczenstwo · Privacy: https://lentra.pl/polityka-prywatnosci · Terms: https://lentra.pl/regulamin/lentra/v1

## Support

contact@lentra.pl
