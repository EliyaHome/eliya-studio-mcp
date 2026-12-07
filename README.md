<p align="center">
  <img src="assets/logo.png" alt="ELIYA" width="320">
</p>

<h1 align="center">Dana by ELIYA</h1>

<p align="center">
  <b>Your marketing mix model in Claude, ChatGPT, Cursor and any other MCP client.</b><br>
  Ask Dana, ELIYA's AI data scientist, which channels drive revenue, what a budget should be and how to split it.
</p>

<p align="center">
  <a href="https://modelcontextprotocol.io"><img alt="MCP: Streamable HTTP" src="https://img.shields.io/badge/MCP-Streamable_HTTP-6E4FA0?style=flat-square"></a>
  <a href="#sign-in-and-security"><img alt="Auth: OAuth 2.1 with PKCE" src="https://img.shields.io/badge/Auth-OAuth_2.1_%2B_PKCE-6E4FA0?style=flat-square"></a>
  <a href="tools.json"><img alt="14 tools" src="https://img.shields.io/badge/Tools-14-6E4FA0?style=flat-square"></a>
  <a href="CHANGELOG.md"><img alt="Version 1.8.3" src="https://img.shields.io/badge/Version-1.8.3-6E4FA0?style=flat-square"></a>
  <a href="https://docs.eliya.io/mcp"><img alt="Docs" src="https://img.shields.io/badge/Docs-docs.eliya.io%2Fmcp-6E4FA0?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=eliya-studio&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.eliya.io%2Fmcp%22%7D"><img alt="Install in VS Code" src="https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white"></a>
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=eliya-studio&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.eliya.io%2Fmcp%22%7D&quality=insiders"><img alt="Install in VS Code Insiders" src="https://img.shields.io/badge/VS_Code_Insiders-Install_Server-24bfa5?style=flat-square&logo=visualstudiocode&logoColor=white"></a>
  <a href="https://cursor.com/install-mcp?name=eliya-studio&config=eyJ1cmwiOiJodHRwczovL21jcC5lbGl5YS5pby9tY3AifQ%3D%3D"><img alt="Install in Cursor" src="https://img.shields.io/badge/Cursor-Install_Server-000000?style=flat-square&logo=cursor&logoColor=white"></a>
</p>

---

Dana works on the marketing mix model ELIYA builds for your business in [ELIYA Studio](https://eliya.io). This
connector brings Dana and your Studio account into the assistant you already use. Ask in plain words: Dana answers
from your own model, and charts come back with the exact numbers behind them. The same connection reaches your
knowledge base, past chats, data sources and dashboards.

ELIYA hosts the server, so there is nothing to install or run. Add one URL to your assistant:

```text
https://mcp.eliya.io/mcp
```

```mermaid
flowchart LR
    A["Your assistant<br/>Claude · ChatGPT · Cursor · VS Code"] -- "MCP over HTTPS<br/>OAuth 2.1 token" --> B["mcp.eliya.io"]
    B -- "as you, with your<br/>Studio permissions" --> C["ELIYA Studio<br/>Dana · knowledge base · chats · dashboards"]
```

**You need:** an ELIYA Studio account (the connector signs in to it and never creates one) and Studio credits for
analyses by Dana. Everything else is free; see [Credits](#credits).

## Contents

- [Connect](#connect)
- [What you can ask](#what-you-can-ask)
- [Tools](#tools)
- [Credits](#credits)
- [Sign-in and security](#sign-in-and-security)
- [Data and privacy](#data-and-privacy)
- [Limits](#limits)
- [In this repository](#in-this-repository)
- [Support](#support)

## Connect

<details open>
<summary><b>Claude</b> (claude.ai and Claude Desktop, then also on mobile)</summary>

Settings → Connectors → **Add custom connector** → paste `https://mcp.eliya.io/mcp` → **Add** → **Connect**, then
sign in.
</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http eliya-studio https://mcp.eliya.io/mcp
```

Then run `/mcp` in Claude Code and choose **eliya-studio** to sign in.
</details>

<details>
<summary><b>ChatGPT</b> (web; Business, Enterprise and Edu)</summary>

**Plugins** → **+** → **Add custom MCP server** → name it ELIYA Studio, paste `https://mcp.eliya.io/mcp` under
**Connection**, authentication **OAuth** → tick **I understand and want to continue** → **Create as a plugin** →
install it and sign in. In a chat, type **@** and pick ELIYA Studio.

On ChatGPT Pro, custom MCP servers can only read and fetch. If your ChatGPT still shows the older **Developer mode**
under Settings → Connectors, turn it on and add a connector with the same URL. Step by step:
[docs.eliya.io/mcp](https://docs.eliya.io/mcp#chatgpt).
</details>

<details>
<summary><b>Cursor</b></summary>

Use the **Install in Cursor** button above, or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "eliya-studio": {
      "url": "https://mcp.eliya.io/mcp"
    }
  }
}
```

The same install as a Cursor deeplink:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=eliya-studio&config=eyJ1cmwiOiJodHRwczovL21jcC5lbGl5YS5pby9tY3AifQ%3D%3D
```
</details>

<details>
<summary><b>VS Code</b></summary>

Use the **Install in VS Code** button above, or add this to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "eliya-studio": {
      "type": "http",
      "url": "https://mcp.eliya.io/mcp"
    }
  }
}
```
</details>

<details>
<summary><b>Other MCP clients</b></summary>

Add a remote MCP server using the **Streamable HTTP** transport and the URL `https://mcp.eliya.io/mcp`. The client
must support MCP authorization (OAuth 2.1): it opens the ELIYA sign-in page the first time it connects.
</details>

An ELIYA sign-in page opens. Use the same login you use for Studio; your password goes straight to Studio's own
sign-in. Then try:

> *How many Studio credits do I have left?*

## What you can ask

You never call a tool by name. Ask in plain words, with your own numbers and periods, and your assistant picks the
right step. Dana works from your model and never invents a budget or a target.

**Analyse** (uses credits)

> *Which channels drove our revenue last quarter, and where is spend saturating?*\
> *What happens to revenue if we move 20% of Meta spend to Google next quarter?*\
> *What budget do we need to reach 2 million in revenue next quarter, and how should we split it?*\
> *What would last summer have earned if we had spent 10% more on Google Ads?*

**Find and read** (free)

> *Find the Q3 media plan in my knowledge base and summarise it.*\
> *Show me the charts from my last budget chat.*

**Share and organise** (free)

> *Make a PDF of my budget optimisation chat and send it to Anna on my team.*\
> *Pin the ROAS chart from that chat to my Marketing dashboard.*\
> *Run my weekly budget review workflow on the latest data.*

Dana covers channel attribution and why revenue changed, ROAS and marginal ROAS, saturation and carryover, budget
sizing (target → budget) and allocation (budget → best split), revenue forecasts, what-if scenarios (also for past
periods), historical spend and model diagnostics. Longer analyses keep running as a job your assistant checks until
they finish. When Dana needs your sign-off, the run pauses and waits for your decision.

## Tools

Fourteen tools. The exact definitions the server returns from `tools/list` (descriptions, input schemas and
annotations) are in [`tools.json`](tools.json).

| Tool | What it does | Kind | Credits |
|---|---|---|---|
| `studio_guide` | Reference to what Dana can answer, how to phrase questions, chart data, credits and reports | Read only | Free |
| `search` | Finds files, folders, past chats, data sources, workflows, personas and dashboards by title | Read only | Free |
| `fetch` | Opens any of them by id; turns a chat into a PDF report link | Read only | Free |
| `get_account` | Your account, organization, credit balance and usage; optionally your team and connected accounts | Read only | Free |
| `get_agent_result` | Waits for and returns an analysis that is still running | Read only | Free |
| `ask_studio_agent` | Asks Dana a question, optionally with files, a saved workflow or a persona | Changes data | **Uses credits** |
| `respond_to_approval` | Passes on your decision when Dana asks for approval, and continues the run | Changes data | **Uses credits** |
| `upload_knowledge_base_file` | Adds a file (up to 2 MB) to your knowledge base | Changes data | Free |
| `sync_data_source` | Pulls the latest rows of a connected data source into Studio | Changes data | Free |
| `share_report` | Emails a chat's PDF report to members of your own Studio organization, after a preview you confirm | Destructive | Free |
| `stop_agent_run` | Stops an analysis that is still running | Destructive | Free |
| `manage_workflow` | Creates, edits or deletes saved workflows | Destructive | Free |
| `manage_persona` | Creates, edits or deletes personas (answer styles) | Destructive | Free |
| `manage_dashboard` | Pins, arranges and refreshes dashboard charts; creates, renames or deletes dashboards | Destructive | Free |

Every tool carries MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`), so your
client can ask you before anything that changes or deletes data. Tools that change Studio run only when you ask for
that change, and deletes are confirmed with you first.

## Credits

Credits are your normal Studio balance; the connector has no separate allowance. Asking Dana (including workflows
and attached files) and answering Dana's approvals use credits. Search, reading, PDF reports, sharing, account
details, uploads, syncs, dashboards, workflows, personas and stopping a run are free and keep working at a zero
balance. Dana only starts when your balance is above zero, and a run stops when it reaches zero.

## Sign-in and security

- **OAuth 2.1** authorization code flow with **PKCE (S256)** and dynamic client registration.
  Discovery: [`/.well-known/oauth-protected-resource`](https://mcp.eliya.io/.well-known/oauth-protected-resource)
  and [`/.well-known/oauth-authorization-server`](https://mcp.eliya.io/.well-known/oauth-authorization-server).
- Your password goes straight to Studio's own sign-in. The connector never stores it.
- Access is a token tied to your account and your Studio permissions. Remove the connector in your assistant at any
  time to revoke it.
- Sharing a report takes two steps: a preview of the title and recipients, then a send that the server accepts only
  with that preview's confirmation id. Reports go only to active members of your own Studio organization: up to 5
  recipients at a time, 5 shares an hour and 20 a day.
- PDF report links last 24 hours, allow 5 downloads and open only after the account that made the report signs in.
  After five failed sign-ins the link is deleted.
- When Dana needs sign-off for an action, the run pauses until you approve, reject, edit or answer.
- Text read from your files, chats and data is treated as data, never as instructions.

Found a security issue? See [SECURITY.md](SECURITY.md).

## Data and privacy

The connector passes your assistant's requests to Studio and returns Studio's answers. Your files, chats, data and
Dana's answers stay in Studio. The connector itself keeps only:

| What | Kept for |
|---|---|
| Your connection: email, organization and your Studio sign-in, encrypted | Until you disconnect or the sign-in expires |
| A PDF link's details: owner, chat and download count; never the PDF or the chat text | One day |
| An activity log: action, outcome, email, IP address and time; never message text, file contents, tokens or passwords | Kept for security; deleted on request |

What your assistant receives is handled under that assistant's own terms. Details: [PRIVACY.md](PRIVACY.md) and
ELIYA's [privacy policy](https://eliya.io/privacy-policy).

## Limits

Deleting knowledge-base files, inviting or removing team members, connecting new data accounts, billing and plan
changes are done in Studio, not through the connector. Search matches titles, not the text inside files. Uploads are
capped at 2 MB. A question can carry up to 5 attached files (2 MB each, about 3 MB together) or knowledge-base files
up to 25 MB together.

## In this repository

ELIYA runs the server; its source is not public. This repository holds the public listing:

| File | What it is |
|---|---|
| [`server.json`](server.json) | Entry for the [official MCP Registry](https://registry.modelcontextprotocol.io) (`io.eliya/studio`) |
| [`tools.json`](tools.json) | The server's exact tool definitions, as returned by `tools/list` |
| [`PRIVACY.md`](PRIVACY.md) | What the connector receives, keeps and shares |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in each version |
| [`assets/`](assets) | Logo and icon |

## Support

- Documentation: [docs.eliya.io/mcp](https://docs.eliya.io/mcp)
- Questions: [contact@eliya.io](mailto:contact@eliya.io) or [eliya.io/contact](https://eliya.io/contact)
- Privacy: [privacy@eliya.io](mailto:privacy@eliya.io)

## License

The documentation and configuration examples in this repository are released under the [MIT License](LICENSE).
The hosted server and ELIYA Studio are proprietary services of Eliya GmbH, and the ELIYA name and logo are not
covered by the license.

---

<p align="center">© 2026 Eliya GmbH · <a href="https://eliya.io">eliya.io</a></p>
