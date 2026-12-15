# Pattern: Auth / SSO / Session

Auth/SSO/session: pre-auth admin ATO, weak/leaked reset/verify tokens, session pre-hijack, persistent CSRF account-link, SameSite=None + simple content type, reflected CSRF secret, unusual-verb info disclosure, JWT in JS (`eyJ`/secret proven by access).

## Non-negotiables
- Test accounts A/B finished and login-proven **before** any run; official scope is the permission ceiling.
- Endpoint × verb × role × ownership matrix; sibling sweep on every confirmed flaw.
- Identifier provenance, differential oracle, chain to end-state and blast radius.
- Verdict ledger per vector, layered triage gates, impact-first report title.
