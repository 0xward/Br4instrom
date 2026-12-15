# Core Principles

1. **Knowledge stacks, it never overwrites.** Old patterns stay alive when new ones arrive.
2. **One target deep > shallow sweeps** for IDOR/authz; fresh targets win duplicate races.
   Both are used, depending on context.
3. **IDOR / broken access control is the money engine.** Auth + IDOR dominate payouts
   across every pattern in this pipeline.
4. **Prove consequence, not primitives.** HTTP 200 is not impact.
   End-state: whose data, what action, what scale, how wide the blast radius.
5. **Differential oracle.** Own vs victim, sibling 403 vs 200, real token vs garbage,
   quote vs double-quote, baseline vs delay, clean cookie jar.
6. **Identifier provenance is half the exploit.** IDOR is strong when the victim ID is
   realistically obtainable: sequential, publicly leaked, enumerable, JS, forums, URLs.
7. **Chain small primitives into impact.** Three "meh" flaws connected end-to-end
   beat one standalone High.
8. **Honest about missing links.** Downgrade your own severity; triage credibility is
   capital. A broken premise is a hard floor, not rewrite material.
9. **Manual verification is mandatory.** AI hallucinates IDs, statuses, and responses.
10. **Transport is not a vulnerability.** Stale Content-Length 400 and multipart
    boundary 422 are noise. Never submit HTTP errors.
11. **Token-bound vs path-bound, server vs UI, survives revocation.** The three core
    questions for every control.
12. **Discovery may overclaim; the gates cut.** Aggressive workers, brutal validation.
