# Validation and Triage

## Evidence levels
| Level | Example | Value |
|---|---|---|
| Signal | hidden endpoint, error, version, 200 | candidate |
| Primitive | ID swapped, file written, URL fetched | needs context |
| End-state | PII read, token obtained, state changed, ATO | reportable |
| Scale | enumeration, batching, shared tenant/brand/cluster | severity booster |

Never jump from signal to an end-state claim.

## Layered gates
1. Independent live verification on own accounts + safe impact ladder.
2. Second-model review: disagreement note to writer and submit gate.
   Raising severity requires new traffic evidence + per-metric CVSS reasoning.
3. Writer: impact title, tight sentences, other users' data masked.
4. Hostile triager: cold read, close the weak ones.
5. Submit gate: full policy, verbatim exclusions, broken premise = hard floor,
   self-dupe check within the same program.
6. Human: read, submit, reply to triage, retest live on "cannot reproduce".

## Triage objections -> counter-evidence
- "By design" -> sibling endpoint refuses (403), UI/role shows it is private.
- "Public data" -> private field differs from public field, deanonymization proven.
- "Where does the ID come from?" -> sequential / publicly leaked / enumerable / JS / forum.
- "Only a primitive" -> end-state, persistence, scale, blast radius.
- "High complexity" -> admit prerequisites, honestly lower the claim.
- "No state change" -> controlled side-effect test; failure = disclosure only.
- "Legacy" -> prove it is reachable and impactful.
