# Pattern: Mobile / OAuth

Mobile/OAuth: unverified custom scheme + no PKCE + secret in binary = ATO, redirect_uri fragment sig leak, open redirect/CSPT into OAuth, token-in-URL, pre-auth reset/verify/invite, SSO binding. Chain three 'meh' flaws end-to-end.

## Non-negotiables
- Test accounts A/B finished and login-proven **before** any run; official scope is the permission ceiling.
- Endpoint × verb × role × ownership matrix; sibling sweep on every confirmed flaw.
- Identifier provenance, differential oracle, chain to end-state and blast radius.
- Verdict ledger per vector, layered triage gates, impact-first report title.
