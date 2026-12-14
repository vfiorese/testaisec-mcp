# Tools — check_website and check_mcp_server

TestAIsec is a remote MCP server (streamable HTTP) with two read-only tools.

## Connect

Add the remote server to any MCP client that supports streamable HTTP:

```json
{
  "mcpServers": {
    "testaisec": {
      "url": "https://testaisec.com/mcp"
    }
  }
}
```

## check_website

Passive outside check of a public website or domain: HTTPS and security headers, email spoofing protection (SPF, DMARC, DKIM), DNSSEC, CAA, security.txt, and other finish work that keeps a fake bill or fake site from looking real. Returns a score, open doors with fixes, and anything not verified — never counted as passed.

## check_mcp_server

Passive outside check of a public MCP endpoint: authentication before `tools/list`, write tools exposed without login, OAuth discovery metadata, Origin validation, CORS, tool-description poisoning signals, and rug-pull monitoring by hash. We only make the standard `initialize` and `tools/list` calls any client makes to connect. **We never call a tool — read or write.**

## Free check, no signup

Run either check at [testaisec.com/mcp](https://testaisec.com/mcp) or [testaisec.com/business](https://testaisec.com/business). Report on screen, no email needed.
