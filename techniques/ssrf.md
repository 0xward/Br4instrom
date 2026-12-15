# Technique: SSRF

SSRF: fetch URL, auth-ordering side effects, IPv6 loopback, rebinding, WAF string-match, OOB DNS+HTTP two paths. SSRF without a read is a weak premise. Tools: SSRFmap, Gopherus, Interactsh.

Hypothesis card: trigger -> differential test -> oracle -> control -> end-state -> blast radius -> triage objection -> missing link.
