# Pattern: SaaS Multi-Tenant

SaaS multi-tenant/workspace: cross-tenant BOLA/BFLA, invite lifecycle, removed member, role downgrade, revoked API key, export, billing, integrations, webhooks. A owner, B member/viewer, C other tenant if policy allows. Sibling-sweep workspace/project/member controllers.

## Non-negotiables
- Test accounts A/B finished and login-proven **before** any run; official scope is the permission ceiling.
- Endpoint × verb × role × ownership matrix; sibling sweep on every confirmed flaw.
- Identifier provenance, differential oracle, chain to end-state and blast radius.
- Verdict ledger per vector, layered triage gates, impact-first report title.
