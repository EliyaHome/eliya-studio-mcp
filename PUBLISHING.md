# Publishing checklist

Two separate listings. Neither needs the server's source code.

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

Submitted through Anthropic's own form and reviewed by them; the MCP Registry does not feed it. Have ready:

- The server URL `https://mcp.eliya.io/mcp` and this repository as the documentation link.
- The privacy policy link and a support contact (see the README).
- A reviewer account: a Studio login with sample data and some credits, so the reviewer can try every tool.
- Tool descriptions that say what each tool does rather than telling the assistant how to behave, a title on every
  tool, and the read-only / destructive annotations.
- After listing, any material change to tool descriptions has to be reported to Anthropic.
