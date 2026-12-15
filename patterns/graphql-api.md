# Pattern: GraphQL / API

GraphQL/API: field-level authz, legalName vs display name, alias batching, unauthenticated mutation into internal subgraphs, federation trust, sequential IDs, JWT/JWKS/openid, alg confusion, weak secrets, audience confusion, claim tampering, hidden endpoints from JS.

## Non-negotiables
- Test accounts A/B finished and login-proven **before** any run; official scope is the permission ceiling.
- Endpoint × verb × role × ownership matrix; sibling sweep on every confirmed flaw.
- Identifier provenance, differential oracle, chain to end-state and blast radius.
- Verdict ledger per vector, layered triage gates, impact-first report title.
