# Scope and Target Selection

## Scope
- Official program scope is the permission ceiling, not a suggestion.
- Wildcard = every subdomain is in, except program exclusions.
- Never empty out subdomains, DNS, or the root domain out of self-caution.
- Narrow a run only to valuable surfaces that can be finished, never cage the
  machine on empty hosts until it idles.
- Raw IPs, public DNS, localhost, metadata, out-of-scope third parties: deny.
- Scope is enforced in the proxy/egress allowlist, not only in the prompt.
- Read the policy IN FULL (up to 30,000 characters) plus asset notes.
  Exclusion quotes are verified verbatim against the stored policy.
- Explicit not-hunted list at discovery, escalation, and the submit gate.

## Target score
High value when: fresh/recently changed scope, low competition, clear payout,
fast response time, written safe harbour, free submission, email-first,
free signup, many object/role/tenant types, multi-domain/brand shared backend,
REST+GraphQL+mobile, aggregator endpoints (receipt/invoice/PDF/export),
legacy/abuse/legal/support features, structured IDs, loose rate limits.
Trust-boundary density > subdomain count.

## Gate 0 — Access
Account eligibility AND network reachability. Either fails = verdict NO.
Test accounts: signup, OTP, and login proven BEFORE the task is created
and workers run.
