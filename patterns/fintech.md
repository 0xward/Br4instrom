# Pattern: Fintech / Billing

Fintech/billing: account/transaction BOLA, balance/coupon/credit business logic, race conditions, export, admin vs user roles, webhook signatures, idempotency, presigned documents. Financial end-state proof on own test accounts only.

## Non-negotiables
- Test accounts A/B finished and login-proven **before** any run; official scope is the permission ceiling.
- Endpoint × verb × role × ownership matrix; sibling sweep on every confirmed flaw.
- Identifier provenance, differential oracle, chain to end-state and blast radius.
- Verdict ledger per vector, layered triage gates, impact-first report title.
