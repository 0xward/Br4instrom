# Pattern: Realtime / WebSocket

Realtime/WebSocket: revocation that does not hold, removed collaborator stays in the room, ShareDB, channel authz, identical-request replay identity drift, session mixing. Test token-bound controls and server-side revocation.

## Non-negotiables
- Test accounts A/B finished and login-proven **before** any run; official scope is the permission ceiling.
- Endpoint × verb × role × ownership matrix; sibling sweep on every confirmed flaw.
- Identifier provenance, differential oracle, chain to end-state and blast radius.
- Verdict ledger per vector, layered triage gates, impact-first report title.
