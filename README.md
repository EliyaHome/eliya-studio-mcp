<p align="center">
  <img src="assets/logo.png" alt="ELIYA" width="360">
</p>

# Dana by ELIYA: ELIYA Studio MCP server

Dana is ELIYA's AI data scientist. This connector brings Dana and your ELIYA Studio account into Claude, ChatGPT,
Cursor or any other MCP client, so you can ask about your marketing mix model where you already work: which channels
drive revenue, ROAS and marginal ROAS, the budget a revenue target needs and the best way to split it, forecasts and
what-if scenarios. Charts come back with the exact numbers behind them. The same connection reaches your knowledge
base, past chats, data sources and dashboards in [ELIYA Studio](https://eliya.io).

This repository is the public documentation and registry entry for the hosted server. ELIYA runs the server; there
is nothing to install.

```
https://mcp.eliya.io/mcp
```

## Requirements

- An ELIYA Studio account. The connector signs in to your existing account and sees only what you see in Studio.
- Studio credits for analyses by Dana. Everything else is free (see [Credits](#credits)).

## Connect

| Client | Steps |
|---|---|
| **Claude** (claude.ai or Claude Desktop; then also on mobile) | Settings → Connectors → Add custom connector → paste `https://mcp.eliya.io/mcp` → Connect → sign in |
| **ChatGPT** | Settings → Connectors → turn on Developer mode → add a connector with the same URL → sign in |
| **Cursor, VS Code, Windsurf and other MCP clients** | Add a remote (Streamable HTTP) MCP server with the same URL → finish the sign-in window |

You sign in on an ELIYA page with the same login you use for Studio. Then try:

> *How many Studio credits do I have left?*

## What you can ask

You never call a tool by name. Ask in plain language and your assistant picks the right one.

> *Which channels should I shift budget away from? Use my latest data.*
> *What happens to revenue if we move 20% of Meta spend to Google next quarter?*
> *Find the Q3 media plan in my knowledge base and summarise it.*
> *Make a PDF of my budget optimisation chat and send it to anna@yourcompany.com.*
> *Pin the ROAS chart from that chat to my Marketing dashboard.*

Charts come back as tables plus the exact numbers behind each chart, so assistants that draw charts can redraw them
faithfully.

## Tools

| Tool | What it does | Access |
|---|---|---|
| `studio_guide` | Reference to what Dana can answer, how to phrase questions, chart data and credits | Read only |
| `search` | Finds files, folders, past chats, data sources, workflows, personas and dashboards by title | Read only |
| `fetch` | Opens any of them by id; turns a chat into a PDF report link | Read only |
| `get_account` | Your account, organization, credit balance and usage | Read only |
| `get_agent_result` | Waits for and returns a running analysis | Read only |
| `ask_studio_agent` | Asks Dana a question or runs one of your saved workflows | **Uses credits** |
| `respond_to_approval` | Passes your decision when Dana asks for approval | Changes data |
| `stop_agent_run` | Stops a running analysis | Changes data (destructive) |
| `upload_knowledge_base_file` | Adds a file (up to 2 MB) to your knowledge base | Changes data |
| `sync_data_source` | Pulls the latest rows of a connected data source into Studio (a Google Sheet syncs in the background) | Changes data |
| `share_report` | Emails a chat's PDF report to members of your own Studio organization | Sends email; preview first, sends only with your confirmation |
| `manage_workflow` | Creates, edits or deletes saved workflows | Changes data (destructive) |
| `manage_persona` | Creates, edits or deletes answer styles | Changes data (destructive) |
| `manage_dashboard` | Pins, arranges and refreshes dashboard charts; creates or deletes dashboards | Changes data (destructive) |

Every tool carries MCP annotations (`readOnlyHint`, `destructiveHint`), so your client can ask you before anything
that changes or deletes data. Tools that change data run only when you ask for that change.

## Credits

Only `ask_studio_agent` (an analysis by Dana) spends credits, from the same Studio balance and with the same limits as
Studio itself. Search, reading, PDF reports, sharing, account details, uploads, syncs, workflows, personas, dashboards
and stopping a run are free and keep working at a zero balance.

## Sign-in and security

- **OAuth 2.1** authorization code flow with **PKCE (S256)** and dynamic client registration; scope `studio`.
  Discovery: `https://mcp.eliya.io/.well-known/oauth-authorization-server`.
- Your password goes straight to Studio's sign-in. The connector never stores it.
- Access is a token tied to your account and your Studio permissions. Remove the connector in your assistant at any
  time to revoke it.
- Sharing a report takes two steps: a preview of the title and recipients, then a send that the server accepts only
  with the preview's confirmation id. Deletes are marked destructive, so your assistant asks you first.
- When Dana needs sign-off for an action, the run pauses until you approve, reject or edit it.
- Reports can be shared only with active members of your own Studio organization. PDF links last one day, allow
  five downloads and open only after the account that made them signs in.
- Text read from your files and chats is treated as data, never as instructions.

Found a security issue? See [SECURITY.md](SECURITY.md).

## Data and privacy

The connector reads and changes your Studio data through Studio itself, with your own permissions. It keeps only
what it needs to run:

| What | Kept for |
|---|---|
| Your connection (email, organization, encrypted Studio session) | Until you disconnect or the sign-in expires |
| A PDF report link (owner, chat id, download count; never the PDF or chat text) | One day |
| An activity log (action, status, email, IP address, time; never message text, file contents, tokens or passwords) | Kept for security; deleted on request |

Full details: [PRIVACY.md](PRIVACY.md). ELIYA's privacy policy: [eliya.io/privacy-policy](https://eliya.io/privacy-policy)

## Limits

Deleting knowledge-base files, inviting or removing team members, connecting new data accounts, billing and plan
changes are done in Studio, not through the connector. Search matches titles, not the text inside files. Uploads are
capped at 2 MB per file.

## Support

Email [contact@eliya.io](mailto:contact@eliya.io) or visit [eliya.io/contact](https://eliya.io/contact).

---

© 2026 ELIYA GmbH
