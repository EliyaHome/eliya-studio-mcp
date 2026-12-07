# Privacy: Dana by ELIYA connector

This notice covers the hosted MCP server at `https://mcp.eliya.io/mcp` (the "connector"), which links an AI assistant
such as Claude or ChatGPT to your ELIYA Studio account. Eliya GmbH ("ELIYA") runs the connector. ELIYA's general privacy policy
is at [eliya.io/privacy-policy](https://eliya.io/privacy-policy).

## What the connector does

The connector passes your assistant's requests to ELIYA Studio with your own Studio permissions, and returns Studio's
reply to the assistant. Your Studio content (files, chats, data sources, dashboards and Dana's answers) stays in ELIYA
Studio. The connector's database never holds that content.

## What it stores

| What | Why | Kept for |
|---|---|---|
| Your connection: email, organization and your Studio sign-in tokens, encrypted (AES-GCM) | To act for you in Studio | Until you disconnect or the sign-in expires |
| The connector's own access and refresh tokens, as keyed hashes only | To check each request | 1 hour (access), 30 days (refresh) |
| A sign-in in progress, and its one-time authorization code | To finish signing you in | 10 minutes, 5 minutes |
| A PDF report link: owner, chat id, download count (never the PDF or the chat text) | To serve the download | 1 day |
| A registered assistant app: its name and redirect address | To recognise the app you connected | Until newer registrations replace it |
| An activity log entry: action, outcome, email, IP address, time and credits spent (never message text, file contents, tokens or passwords) | Security, abuse prevention and rate limits | No automatic deletion yet; ask us and we delete your entries |

Short-lived working copies are held outside the database and then dropped: a finished answer from Dana for up to one
hour, so your assistant can collect it; recent reads for up to 15 minutes; a PDF report for up to 10 minutes.

Your password goes straight to Studio's sign-in and is never stored by the connector. With Google or Microsoft sign-in,
the connector checks the sign-in result and never sees a password.

## Who receives data

- **ELIYA Studio**, which carries out each request under ELIYA's privacy policy.
- **Microsoft Azure**, which hosts the connector and its database.
- **The AI assistant you connect** (for example Claude by Anthropic, or ChatGPT by OpenAI) receives what the connector
  returns to it, and handles that under its own provider's terms.
- **Members of your own Studio organization** whom you choose, when you share a report. Studio sends that email.

## Your choices

- Remove the connector in your assistant's settings at any time. That revokes its tokens.
- To get a copy of what the connector stores about you, or to have it deleted, email
  [privacy@eliya.io](mailto:privacy@eliya.io).

## Contact

Eliya GmbH, Thurgauerstrasse 101, 8152 Opfikon, Switzerland. Privacy: [privacy@eliya.io](mailto:privacy@eliya.io).
Everything else: [contact@eliya.io](mailto:contact@eliya.io).

Last updated: 7 December 2026
