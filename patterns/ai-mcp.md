# Pattern: AI / MCP / Agents

AI/MCP/agent: `/mcp` and SSE endpoints, unauthenticated `tools/list` and `tools/call`, auth only in the frontend, trusted anonymous sessionId, prompt injection, tool poisoning, decoy keys/hidden text, RAG leaks, API key scope. Safe probe: read-only tool, own objects, negative control.

## Non-negotiables
- Test accounts A/B finished and login-proven **before** any run; official scope is the permission ceiling.
- Endpoint × verb × role × ownership matrix; sibling sweep on every confirmed flaw.
- Identifier provenance, differential oracle, chain to end-state and blast radius.
- Verdict ledger per vector, layered triage gates, impact-first report title.
