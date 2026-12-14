# TestAIsec — white-hat checker (MCP server)

Passive outside check for MCP servers and websites. Paste an MCP endpoint
or a website address and the report appears on screen: a score, the open
doors an attacker would see first, and the fix for each — plain language,
technical detail one click away. No email, no account, nothing to install.

- Website: https://testaisec.com
- MCP endpoint (streamable HTTP): `https://testaisec.com/mcp`
- Registry name: `com.testaisec/checker`

## Tools

- `check_website` — passive outside check of a public website/domain.
- `check_mcp_server` — passive outside check of a public MCP endpoint.

Both are read-only. For MCP servers we only make the standard `initialize`
and `tools/list` calls any client makes to connect. No credentials, no
bypass attempts, and we never call a tool — read or write. Low rate,
identified user-agent. Critical findings are disclosed privately and free,
never published and never used as leverage. Badge and any public mention
are opt-in only. Active testing happens only with written authorization
and an agreed scope.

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

## Monitoring pilot

Automatic monitoring watches your website and MCP endpoint so auth settings
and tool definitions don't silently change after a deploy. Free pilot for
the first 10 who join — monitoring, deep automated scan, authorized
permission test and retest included — then $29/month. No certificate and
no promise of protection: we find weak spots, explain them plainly, and
help you fix them.

Contact: security@testaisec.com
