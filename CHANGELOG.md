# Changelog

What changed for people using the hosted server at `https://mcp.eliya.io/mcp`. After an update, disconnect and
reconnect the connector in your assistant so it loads the latest tool descriptions.

## 1.8.3 (2026-12-07)

- Dana's past what-if answers (what a past period would have earned with different spend) are described in
  `studio_guide` and `ask_studio_agent`; their chart numbers come back exactly.
- A shaded range in a chart takes the colour of its own series.
- Domain verification for ChatGPT apps.

## 1.8.2 (2026-12-07)

- Google Sheets sync in the background: `sync_data_source` returns as soon as the sync starts, and `search` and
  `fetch` show its progress.
- Answers name the marketing mix model and version that produced them.

## 1.8.1 (2026-12-07)

- Server and tool descriptions now say what each tool does and returns, with no directions to the assistant. No
  change in behaviour or schemas.

## 1.8 (2026-11-23)

- Charts come back as tables plus `chart_data`, the exact numbers behind each chart, so assistants can redraw them
  without estimating.
- Results carry a credit line for Dana's analysis.

## 1.7 (2026-11-10)

- Attach files to a question, or point Dana at files already in the knowledge base.
- Clear messages when Studio's rate limits apply.

## 1.6 (2026-11-10)

- Saved workflows, personas, dashboards and data-source syncs.
- Long analyses keep running as jobs your assistant checks until they finish.

## 1.4 (2026-10-22)

- PDF report links open only after the account that made the report signs in.
- New `studio_guide` reference tool.

## 1.3 (2026-10-22)

- First release: ask Dana, search and read Studio, PDF reports and sharing within your organization.
