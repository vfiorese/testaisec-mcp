# TestAIsec MCP Server — Free White-Hat Security Check for MCP Servers and Websites

**Is my MCP server secure?** TestAIsec answers that from the outside, free, in plain language. Paste an MCP endpoint or a website address at [testaisec.com](https://testaisec.com) and the report appears on screen: a score, the open doors an attacker would see first, and the fix for each. No email, no account, nothing to install.

- MCP endpoint (streamable HTTP): `https://testaisec.com/mcp`
- Official MCP Registry name: `com.testaisec/checker`
- Repository: https://github.com/vfiorese/testaisec-mcp
- Contact: security@testaisec.com

## Pages

- [Tools](tools.md) — `check_website` and `check_mcp_server`, what they check and how to connect
- [Ethics](ethics.md) — white-hat rules: passive only, never call a tool, private disclosure
- [Monitoring Pilot](monitoring-pilot.md) — free pilot, 10 spots, then $29/month

## Why check an MCP server from outside?

Many public MCP servers list write tools without authentication, accept foreign web origins, or publish no OAuth discovery metadata. Anyone who connects can see that surface — including an attacker. TestAIsec shows you exactly what they see, and how to close it, before they use it.

No certificate and no promise of protection: we find weak spots, explain them plainly, and help you fix them.
