# Pattern: CMS / WordPress

CMS/WordPress/plugins: version -> proven reachable CVE, plugin/theme endpoint authz, upload, stored XSS in admin, REST API user enumeration vs PII, xmlrpc, leaked backup/config. A version alone is not RCE.

## Non-negotiables
- Test accounts A/B finished and login-proven **before** any run; official scope is the permission ceiling.
- Endpoint × verb × role × ownership matrix; sibling sweep on every confirmed flaw.
- Identifier provenance, differential oracle, chain to end-state and blast radius.
- Verdict ledger per vector, layered triage gates, impact-first report title.
