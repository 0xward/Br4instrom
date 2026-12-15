# MCP Stack

MCP value: observable hands that can be replayed — browser, proxy, OOB,
code/JS/network eyes. One proxy MCP only.

- Playwright MCP: shared browser, 25 tools, capture proxy mandatory.
- Interactsh MCP: 6 tools (create/list/poll/new_payload/destroy/default servers).
- Caido MCP: 86 tools, own instance per machine, operator login.
- GitHub MCP: only with a separate fine-grained read-only PAT via secure
  entry; without it, do not activate. A binary existing is not activation.

Guards: sandbox, equally narrow egress allowlist on every path, credentials
never in prompt/log, human approval for risky actions, tool-call audit.
Risks: prompt injection, tool poisoning, decoy keys, hidden text.
