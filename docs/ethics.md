# Ethics — White-Hat Rules

TestAIsec is a white-hat service. These rules are the product, not fine print:

- **Passive only.** For MCP servers we only make the standard `initialize` and `tools/list` calls any client makes to connect, plus public well-known metadata.
- **Never call a tool.** Read or write, we never invoke a third party's tool.
- **No credentials, no bypass.** No login attempts, no probing beyond what any MCP client does to connect.
- **Low rate, identified user-agent.** Our checks identify themselves as TestAIsec.
- **Private disclosure.** Critical findings are reported first, free, with the fix — never published, never used as leverage.
- **Opt-in only.** Badge and any public mention require the owner's permission. Silence is the default.
- **Active testing only with written authorization** and an agreed scope, window, and stop rules.
- **Honest scores.** Anything we cannot verify is marked not verified and stays out of the score. A blocked check is never counted as passed.
- **No certificate, no promise of protection.** We find weak spots, explain them plainly, help fix them, and watch for regressions.

Contact: security@testaisec.com
