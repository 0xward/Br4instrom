# Report Template
Title: [end impact]: [endpoint] [leak/access mechanism] ([bypass claim])

## TL;DR
Mechanism + short replay + expected result + prerequisites in one sentence.

## 1. Root cause
Minimal server facts + comparison table, normal vs vulnerable case.

## 2. The credential/access is a bearer
Clean-jar / account B / unauth replay, no prior session.

## 3. Closing the chain
How another victim/tenant is reached with no relationship, own allowlisted features.

## 4. Full reproduction
Researcher-owned actors, non-membership verified, masked live trace,
machine-checked result, 2 runs, cleanup.

## 5. Strengthening variant
E.g. with 2FA / other role / other tenant, 2 runs.

## 6. Simpler variant
Narrower conditions as a fallback path.

## 7. Clean reproduction for triage
A/B/C steps with curl / triager test accounts + expected result per step.

## Standalone PoC
One script, test-account placeholders, no external files, no real secrets.

## Fix
Short and specific. (Only where the reporting channel allows fix suggestions.)

## Impact
Separate end impact: data/action/session/scale/persistence, not mechanism.
Missing links and claim limits stated honestly.
