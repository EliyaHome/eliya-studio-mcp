# Publishing checklist

Three listings, plus the GitHub repository they point to. None of them needs the server's source code.

## 0. GitHub repository

The listings link to `https://github.com/EliyaHome/eliya-studio-mcp`, so it must be public first. From this folder:

```bash
gh repo create EliyaHome/eliya-studio-mcp --public --source . --push \
  --description "Dana by ELIYA: ask ELIYA's AI data scientist about your marketing mix model from Claude, ChatGPT, Cursor or any MCP client." \
  --homepage "https://docs.eliya.io/mcp" --disable-wiki
gh repo edit EliyaHome/eliya-studio-mcp --enable-issues=false --enable-projects=false \
  --add-topic mcp,mcp-server,model-context-protocol,remote-mcp-server,marketing-mix-modeling,mmm,marketing-analytics,claude,chatgpt
```

Support runs by email, so issues stay off. Optional: a social preview image (1280 × 640) under Settings → General.

## 1. Official MCP Registry (`registry.modelcontextprotocol.io`)

The entry is [`server.json`](server.json). The name `io.eliya/studio` is proved by a DNS record on `eliya.io`.

1. Install the publisher: `brew install mcp-publisher` (and `brew install openssl@3`; the macOS default OpenSSL
   can't make Ed25519 keys).
2. Make a signing key and print the DNS record:
   ```bash
   openssl genpkey -algorithm Ed25519 -out key.pem
   PUBLIC_KEY="$(openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64)"
   echo "eliya.io. IN TXT \"v=MCPv1; k=ed25519; p=${PUBLIC_KEY}\""
   ```
   Keep `key.pem` in a password manager. It is git-ignored here; never commit it.
3. Add that TXT record on the apex `eliya.io` (not a subdomain) and check it with `dig TXT eliya.io +short`.
4. Sign in and publish from this folder:
   ```bash
   PRIVATE_KEY="$(openssl pkey -in key.pem -noout -text | grep -A3 "priv:" | tail -n +2 | tr -d ' :\n')"
   mcp-publisher login dns --domain eliya.io --private-key "${PRIVATE_KEY}"
   mcp-publisher publish
   ```
5. Check: `curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=io.eliya/studio"`.

For a new server version, raise `version` in `server.json` and publish again. The description stays within 100
characters.

## 2. Claude connectors directory (Anthropic)

Submitted at [claude.ai/directory/manage](https://claude.ai/directory/manage) → **Submit new** → **MCP connector**
(any paid Claude plan; your organization's admin settings). Anthropic reviews it; the MCP Registry does not feed it.
The portal reads the tools straight from the live server, so deploy any tool-text change before submitting.

Before you start: the documentation and privacy links open (`https://docs.eliya.io/mcp` must be live), and the support
address is answered.

### Portal answers, step by step

**1. Connection.** `https://mcp.eliya.io/mcp`. Everyone uses the same URL.

**2. Tools.** Synced from the server: 14 tools, each with a title and read-only / destructive annotations. Nothing to
fill in.

**3. Listing.**

- Server name: `Dana by ELIYA`
- One-liner (200 max): `Ask Dana, ELIYA's AI data scientist, about your marketing mix model in ELIYA Studio: channel
  attribution, ROAS, budget allocation, forecasts and what-if scenarios.`
- Description (2,000 max): the text under [Listing description](#listing-description).
- Categories (1 to 5): the portal's closest matches to Analytics / Data and Marketing.
- Documentation URL: `https://docs.eliya.io/mcp`
- Privacy policy URL: `https://eliya.io/privacy-policy`
- Support contact: `contact@eliya.io`
- Icon: [`assets/icon.png`](assets/icon.png) (512 × 512)
- URL slug: `eliya-studio`. It can't be changed after publishing.

**4. Use cases.**

- Primary use cases: (1) understand marketing performance: which channels drive revenue, ROAS and marginal ROAS, why
  revenue changed; (2) plan budgets: the budget a revenue target needs, the best split of a budget, forecasts and
  what-if scenarios; (3) work with Studio content from Claude: find and read files, past chats and data sources, make
  PDF reports, share them with colleagues, and keep dashboards up to date.
- Before connecting: an ELIYA Studio account. Analyses by Dana use Studio credits.
- Reads or writes: both.

**5. Company.** Eliya GmbH, `https://eliya.io`, plus the person who answers review emails.

**6. Authentication.** Required. OAuth (2.1 with PKCE and dynamic client registration), so there is no client id or
secret to enter.

**7. Data handling.** Our own API (ELIYA Studio). No personal health data. No sponsored content.

**8. Test & launch.** Confirm every tool was run in Claude as a custom connector. No credentials go in the portal.

**9. Compliance.** Seven acknowledgments. The connector moves no money: Studio credits are spent only on Dana's
analyses, and buying credits or changing plans happens in Studio. It never asks for the conversation history; audit
entries never hold message text.

**10. Review and submit.**

If Anthropic escalates the listing to Verified review, a reviewer emails for test access: a Studio login with sample
data and some credits, so every tool can be tried. After listing, report any material change to the tool descriptions
to Anthropic.

### Listing description

```text
Dana by ELIYA connects Claude to your ELIYA Studio account. Dana is ELIYA's AI data scientist: it answers questions from your organization's marketing mix model (MMM) in Studio.

Ask in plain language about:
- Attribution: which channels drove revenue, and why revenue changed
- Return: ROAS and marginal ROAS per channel, saturation and carryover
- Budgets: the budget needed for a revenue target, and the best split of a given budget
- Forecasts and what-if scenarios, such as moving 20% of Meta spend to Google
- Model diagnostics and the weekly data behind them

Charts come back as tables with the exact numbers behind each one, so Claude can redraw them without estimating.

The connector also works with the rest of your Studio: search and read knowledge-base files, past chats, connected data sources, saved workflows, personas and dashboards; turn a chat into the same PDF report Studio makes; email a report to members of your own organization; upload a file; sync a data source; pin charts to a dashboard; and manage saved workflows and personas.

Before you connect: you need an ELIYA Studio account. Analyses by Dana use your Studio credits, exactly as in Studio. Searching, reading, PDF reports, sharing and the other tools are free.

You sign in with your Studio login (OAuth), and the connector sees only what your Studio account can see. Every tool is marked read-only or write, and destructive where a change can't be undone, so Claude can ask you first. Sharing a report always shows its title and recipients before anything is sent.
```

### Example prompts

- Which channels drove our revenue last quarter, and where is spend saturating?
- What budget do we need next quarter to reach a revenue of 2 million, and how should we split it?
- What happens to revenue if we move 20% of Meta spend to Google?
- Find the Q3 media plan in my knowledge base and summarise it.
- Make a PDF of my budget optimisation chat and send it to Anna on my team.
- Pin the ROAS chart from that chat to my Marketing dashboard.

## 3. MCP.directory (`mcp.directory`)

[Submit a Server](https://mcp.directory/submit) takes the GitHub repository and reads its name, description, stars,
language, license and README from GitHub. The server's source is private, so the tools come from the README's tool
table and [`tools.json`](tools.json).

| Field | Answer |
|---|---|
| GitHub Repository URL | `https://github.com/EliyaHome/eliya-studio-mcp` |
| npm package | Leave empty: a hosted remote server, nothing to install |
| PyPI package | Leave empty |
| Short description (100 max) | `Ask Dana, ELIYA's AI data scientist, about your marketing mix: ROAS, budgets and forecasts.` (91) |
| Email | An `@eliya.io` address that is answered, such as `contact@eliya.io` |

Directories that import from the official MCP Registry pick up `io.eliya/studio` once it is published there (section 1);
claim that listing with the same address.

