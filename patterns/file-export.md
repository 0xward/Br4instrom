# Pattern: File / Upload / Export

File/upload/export: presigned upload IDOR, signer without ownership, pre-auth file write (auth-ordering), SSRF via fetch URL, SVG XSS, SSTI in PDF/EPUB, export filename XSS, path traversal, live file at a public URL as content proof.

## Non-negotiables
- Test accounts A/B finished and login-proven **before** any run; official scope is the permission ceiling.
- Endpoint × verb × role × ownership matrix; sibling sweep on every confirmed flaw.
- Identifier provenance, differential oracle, chain to end-state and blast radius.
- Verdict ledger per vector, layered triage gates, impact-first report title.
