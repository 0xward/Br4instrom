# Pattern: E-Commerce

E-commerce: receipt/invoice PDF IDOR (PII + card data), orders, coupon/credit business logic, presigned uploads, flag/watch PII leaks, legal/abuse forms, account-linking CSRF, session mixing. Aggregator endpoints raise severity.

## Non-negotiables
- Test accounts A/B finished and login-proven **before** any run; official scope is the permission ceiling.
- Endpoint × verb × role × ownership matrix; sibling sweep on every confirmed flaw.
- Identifier provenance, differential oracle, chain to end-state and blast radius.
- Verdict ledger per vector, layered triage gates, impact-first report title.
