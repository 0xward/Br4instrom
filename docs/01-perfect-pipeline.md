# The Perfect Pipeline

Not a script-locked linear phase 1–10. A living pipeline:

```
Pick target (fresh / scope-diff)
  -> Gate 0: account eligibility + network reachability
  -> Test accounts A/B (+C if policy allows) FINISHED first
  -> Perfect setup (capture CA, egress allowlist, rate, browser per account)
  -> Two graphs: ASSET (host/endpoint/account/object)
                 + EXPLORATION (tried / fact / source)
  -> Frontier: queue of one-sentence intents, one falsifiable hypothesis each
  -> Host groups of 3-5 related hosts, one domain per task (max 5)
  -> 8 High/Critical classes in parallel + sibling sweep per confirmed flaw
  -> Verdict ledger per vector (vulnerable / ignored / blocked)
  -> Gates: independent live verification + impact ladder
  -> Second-model review (disagreement note)
  -> Writer (impact title) -> Hostile triager -> Submit gate -> Human submits
  -> Retest live when triage says "cannot reproduce"; periodic retest of open reports
  -> Knowledge base from outcomes (dupes/rejects included, not only positives)
```

## Why not linear
- Linear pipelines miss wildcards and large applications and burn too long in auth flows.
- Big scopes make workers ignore hosts: at 6–10 hosts, one host eats ~3/4 of the effort.
  Groups of 3–5 hosts are the sweet spot.
- Workers idle because the planner is slow: tell the planner who is idle, keep a ready
  backlog, set a read budget, inject worker results live into the planner.
- A finding must point at recorded live traffic, not at a tool summary.

## Funnel economics (measure your own)
Track flagged -> submitted -> accepted -> paid, dupes, downgrades, hours/target,
cost per proven finding. Without a denominator, other people's portfolios mislead
(survivorship bias). Do not scale out targets before the funnel is healthy.
