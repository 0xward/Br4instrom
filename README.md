<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=Br4instrom&fontSize=64&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Perfect%20Pipeline%20%E2%80%94%20a%20living%20bug%20bounty%20brain&descAlignY=58&descSize=20" width="100%" alt="Br4instrom header"/>

<br/>

[![Public](https://img.shields.io/badge/repo-public-111111?style=for-the-badge&logo=github&logoColor=white)](#)
[![Patterns](https://img.shields.io/badge/patterns-12-7c3aed?style=for-the-badge)](#-pattern-atlas)
[![Techniques](https://img.shields.io/badge/techniques-10-db2777?style=for-the-badge)](#-technique-arsenal)
[![Tools](https://img.shields.io/badge/tools-37%20verified-059669?style=for-the-badge)](#-tool-matrix)
[![MCP](https://img.shields.io/badge/MCP-Playwright%20%C2%B7%20Interactsh%20%C2%B7%20Caido-2563eb?style=for-the-badge)](#-mcp-stack)
[![Method](https://img.shields.io/badge/method-evidence--first-f59e0b?style=for-the-badge)](#-core-principles)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg?style=for-the-badge)](LICENSE)

<br/>

[![ARTEX](https://img.shields.io/badge/ARTEX-machine-0ea5e9?style=for-the-badge)](#-machines)
[![Decepticon](https://img.shields.io/badge/Decepticon-machine-8b5cf6?style=for-the-badge)](#-machines)
[![Caido](https://img.shields.io/badge/Caido-proxy%20%2B%20MCP-ff5c39?style=for-the-badge)](https://caido.io)
[![Playwright](https://img.shields.io/badge/Playwright-browser%20MCP-2ead33?style=for-the-badge&logo=playwright&logoColor=white)](https://playwright.dev)
[![Interactsh](https://img.shields.io/badge/Interactsh-OOB-00b4ab?style=for-the-badge)](#-mcp-stack)

<br/>

<img src="https://skillicons.dev/icons?i=python,go,rust,js,ts,linux,docker,git,github,graphql,solidity,postgres,redis,nginx&perline=14" alt="Stack icons"/>

**Knowledge stacks. It never overwrites.**
Every lesson learned stays alive, and every new pattern is combined with the old ones:
untried techniques, missing tools, ignored surfaces, old tricks fused with new ones.
Stuck is not stopped — deep research, recall old techniques, recombine.

[Quick start](#-quick-start-5-minutes) ·
[Pipeline](#-the-perfect-pipeline) ·
[Patterns](#-pattern-atlas) ·
[Techniques](#-technique-arsenal) ·
[Tools](#-tool-matrix) ·
[Machines](#-machines) ·
[Templates](#-templates) ·
[Methods](#-method-modules)

</div>

---

## ⚡ Quick start (5 minutes)

| Step | Do this | Go to |
|:---:|---|---|
| 1 | Read the principles and the pipeline | [`docs/00-core-principles.md`](docs/00-core-principles.md) · [`docs/01-perfect-pipeline.md`](docs/01-perfect-pipeline.md) · [`docs/pipeline-learnings.md`](docs/pipeline-learnings.md) |
| 2 | Identify the product type | [`patterns/`](patterns/) — SaaS, e-commerce, AI/MCP, GraphQL, mobile/OAuth, Web3, publishing, fintech, realtime, file/export, auth/SSO, CMS |
| 3 | Pick a machine | [`machines/`](machines/) — ARTEX, Decepticon, manual fortress, scale system |
| 4 | Pick tools and techniques | [`tools/tool-matrix.md`](tools/tool-matrix.md) · [`techniques/`](techniques/) |
| 5 | Fill the target brief — **test accounts finished first** | [`templates/target-brief.md`](templates/target-brief.md) |
| 6 | Run, record a verdict per vector | [`templates/verdict-ledger.md`](templates/verdict-ledger.md) |
| 7 | Pass every candidate through the gates | [`templates/triage-gate.md`](templates/triage-gate.md) |
| 8 | Write the report, impact title first | [`templates/report-template.md`](templates/report-template.md) |

## 🧠 Core principles

| # | Principle | In one line |
|:---:|---|---|
| 1 | **Knowledge stacks** | Old patterns stay alive when new ones arrive. |
| 2 | **One target deep** | Depth beats shallow sweeps for IDOR/authz; fresh targets win duplicate races. |
| 3 | **IDOR is the money engine** | Auth + broken access control dominate payouts in every studied pattern. |
| 4 | **Prove consequence, not primitives** | HTTP 200 is not impact. Whose data, what action, what scale? |
| 5 | **Differential oracle** | Own vs victim, sibling 403 vs 200, real token vs garbage, clean jar. |
| 6 | **Identifier provenance** | Half the exploit is how an attacker realistically gets the victim ID. |
| 7 | **Chain small flaws** | Three "meh" flaws end-to-end beat one standalone High. |
| 8 | **Honest missing links** | Downgrade your own severity; triage credibility is capital. |
| 9 | **Manual verification** | AI hallucinates IDs, statuses, responses. Real response bodies only. |
| 10 | **Transport is not a vuln** | Stale Content-Length 400, multipart boundary 422 — noise, never submit. |
| 11 | **Three questions per control** | Token-bound or path-bound? Server or UI? Survives revocation? |
| 12 | **Discovery overclaims, gates cut** | Aggressive workers, brutal validation. |

Full text: [`docs/00-core-principles.md`](docs/00-core-principles.md)

## 🔁 The perfect pipeline

Not a scripted linear phase 1–10. A living loop:

```mermaid
flowchart TD
    A[🎯 Pick target<br/>fresh / scope-diff / big update] --> B{Gate 0<br/>account eligibility +<br/>network reachability}
    B -- fail --> Z[❌ Verdict: NO]
    B -- pass --> C[👥 Test accounts A/B<br/>finished + login-proven FIRST]
    C --> D[🛡️ Perfect setup<br/>capture CA · egress allowlist · rate · browser per account]
    D --> E[🗺️ Two graphs<br/>ASSET host/endpoint/account/object<br/>EXPLORATION tried/fact/source]
    E --> F[🧭 Frontier<br/>one-sentence intents<br/>one falsifiable hypothesis each]
    F --> G[🏠 Host groups 3–5<br/>one domain per task]
    G --> H[⚔️ 8 High/Critical classes in parallel<br/>+ sibling sweep per confirmed flaw]
    H --> I[📒 Verdict ledger<br/>vulnerable / ignored / blocked]
    I --> J{Layered gates<br/>independent live verify<br/>impact ladder}
    J --> K[🤖 Second-model review<br/>disagreement note]
    K --> L[✍️ Writer — impact title]
    L --> M[😈 Hostile triager]
    M --> N{Submit gate<br/>full policy · verbatim exclusions<br/>self-dupe check}
    N -- pass --> O[🧑 Human submits<br/>human replies to triage]
    O --> P[🔁 Retest live on<br/>'cannot reproduce']
    P --> Q[📚 Knowledge base from outcomes<br/>dupes and rejects included]
    Q -. lessons feed back .-> E
```

Why not linear: linear pipelines miss wildcards and large apps and burn hours in auth flows.
Big scopes make workers ignore hosts — at 6–10 hosts one busy host eats ~¾ of the effort;
**3–5 related hosts per task** is the sweet spot. Workers idle when the planner is slow:
tell the planner who is idle, keep a ready backlog, set a read budget, inject worker results live.
A finding must point at **recorded live traffic**, never at a tool summary.

Details: [`docs/01-perfect-pipeline.md`](docs/01-perfect-pipeline.md) ·
Scope & target scoring: [`docs/02-scope-and-targets.md`](docs/02-scope-and-targets.md) ·
Recon anatomy: [`docs/03-recon-anatomy.md`](docs/03-recon-anatomy.md) ·
Validation & triage: [`docs/04-validation-and-triage.md`](docs/04-validation-and-triage.md) ·
Pipeline learnings, 20 vulnerability classes: [`docs/pipeline-learnings.md`](docs/pipeline-learnings.md)

## 🎯 Pattern atlas

Pick by product type first — the pattern decides the surfaces, roles, and chains.

| Pattern | Money surfaces | First move |
|---|---|---|
| [SaaS multi-tenant](patterns/saas-multi-tenant.md) | Cross-tenant BOLA/BFLA, invite lifecycle, removed member, revoked API key, export, billing | A owner, B member/viewer, C other tenant |
| [E-commerce](patterns/ecommerce.md) | Receipt/invoice PDF IDOR, coupon/credit logic, presigned upload, aggregator endpoints | Aggregator endpoints raise severity |
| [Publishing](patterns/publishing.md) | Mass assignment, stored XSS, SVG upload, preview links, SSTI export | Verdict ledger; proven zero is valid |
| [Fintech / billing](patterns/fintech.md) | Account/transaction BOLA, balance logic, race, webhook signature, idempotency | Financial end-state on own test accounts only |
| [AI / MCP / agents](patterns/ai-mcp.md) | `/mcp` + SSE unauth, `tools/list`/`tools/call`, prompt injection, decoy keys | Safe probe: read-only tool, own objects |
| [GraphQL / API](patterns/graphql-api.md) | Field-level authz, alias batching, federation trust, JWT/JWKS | Private vs public field diff |
| [Mobile / OAuth](patterns/mobile-oauth.md) | Custom scheme + no PKCE + binary secret, redirect fragment leak | Chain three "meh" flaws end-to-end |
| [Web3 / smart contracts](patterns/web3-smart-contracts.md) | Accounting desync, access control, sibling functions, signature replay | Local fork / official testnet only |
| [File / upload / export](patterns/file-export.md) | Presigned IDOR, pre-auth file write, SSRF fetch, SVG/SSTI | Live file at public URL as proof |
| [Realtime / WebSocket](patterns/realtime-websocket.md) | Revocation that does not hold, removed collaborator in room | Token-bound + server-side revocation test |
| [Auth / SSO / session](patterns/auth-sso.md) | Pre-auth admin ATO, reset/verify tokens, session pre-hijack, CSRF link | Pre-auth matrix: reset/verify/invite/SSO |
| [CMS / WordPress](patterns/cms-wordpress.md) | Plugin endpoint authz, upload, stored XSS admin, REST enumeration | Version alone is not RCE |

## ⚔️ Technique arsenal

| Technique | Core test | Tools |
|---|---|---|
| [IDOR / BOLA / BFLA](techniques/idor-bola-bfla.md) | Swap IDs A/B/unauth both ways, other verbs, tenant switch, siblings | authz-matrix, Caido, jwt_tool |
| [Auth bypass / ATO](techniques/auth-bypass-ato.md) | Pre-auth matrix, OAuth scheme/PKCE/secret, redirect fragment, session mixing | Caido, browser per account |
| [Stored XSS](techniques/stored-xss.md) | Write-vs-render across domains and roles, SVG, filename, admin context | dalfox, XSStrike, kxss, Playwright |
| [SSRF](techniques/ssrf.md) | Fetch URL, auth-ordering side effects, OOB DNS+HTTP two paths | SSRFmap, Gopherus, Interactsh |
| [Injection](techniques/injection.md) | SQLi quote diff, boolean size, time delay, SSTI export, NoSQL | sqlmap, commix, SSTImap, nosqli |
| [Business logic / race](techniques/business-logic-race.md) | State machine, coupon/credit, lifecycle, parallel race | racey, h2spacex, Turbo Intruder |
| [JWT / OAuth](techniques/jwt-oauth.md) | JWKS/openid discovery, `eyJ` in JS, alg/kid/aud/iss/claims | jwt_tool, jsluice |
| [MCP / AI](techniques/mcp-ai.md) | Unauth `tools/call`, trusted sessionId, decoy/hidden text | Interactsh, Caido |
| [Hidden API / JS](techniques/hidden-api-js.md) | Bundles, source maps, routes, GraphQL ops, register paths | jsluice, sourcemapper, katana |
| [Smuggling / cache](techniques/smuggling-cache.md) | Only when policy + surface support it; explicit not-hunted list | smuggler, h2csmuggler |

Every technique runs as a hypothesis card:
`trigger → differential test → oracle → negative control → end-state → blast radius → triage objection → missing link`

## 🧰 Tool matrix

> A tool that is installed but does not run does not count as done.
> Verify version/help **and** a smoke test inside the worker before every run.

| Need | Tools |
|---|---|
| Recon | subfinder, httpx, dnsx, naabu, nmap, katana, gau, ffuf, gobuster, bbot |
| Vuln scan | nuclei, wafw00f, ZAP headless, Semgrep, CodeQL |
| Authz / IDOR | authz-matrix, Caido, jwt_tool |
| GraphQL | graphql-cop, clairvoyance, InQL |
| JS / secrets | jsluice, sourcemapper, TruffleHog, Gitleaks |
| Param / API | Arjun, x8, kiterunner/kr, Schemathesis |
| Subdomain takeover | BadDNS, dnsReaper, subjack |
| Payload / CVE | payload_search, cve_lookup |
| Race / HTTP2 | racey, h2spacex, Turbo Intruder |
| SSRF | SSRFmap, Gopherus/Gopherus3, interactsh-client |
| Injection | sqlmap, commix, SSTImap, nosqli |
| Cloud | cloud_enum, s3scanner |
| XSS | dalfox, XSStrike, kxss |
| Smuggling | smuggler, h2csmuggler |
| OOB | interactsh-client + interactsh-mcp |
| Proxy / browser | Caido + caido-mcp-server, Playwright MCP |

Active skills (Worker and Pentest, 10 each): `api-recon`, `api-security`, `bbot-recon`,
`playwright-cli`, `nuclei-scan`, `finding-evidence`, `authz-matrix`, `payload-search`,
`cve-lookup`, `web-exploit-router`.

Full matrix: [`tools/tool-matrix.md`](tools/tool-matrix.md)

## 🔌 MCP stack

MCP value = observable hands that can be replayed: browser, proxy, OOB callback, code/JS/network eyes.
**One proxy MCP only.**

```mermaid
flowchart LR
    subgraph Operator
        H[🧑 Human operator<br/>picks target · reads report · submits]
    end
    subgraph Machine
        P[🧭 Planner] --> W1[⚙️ Worker]
        P --> W2[⚙️ Worker]
        P --> W3[⚙️ Worker]
    end
    W1 --> PW[🎭 Playwright MCP<br/>25 tools · shared browser]
    W2 --> CA[🦑 Caido MCP<br/>86 tools · own instance]
    W3 --> IS[📡 Interactsh MCP<br/>6 tools · OOB]
    PW --> EG{🛡️ Egress guard<br/>scope allowlist}
    CA --> EG
    IS --> EG
    EG -- allow in-scope --> T[🎯 Target]
    EG -- deny --> X[🚫 raw IP · metadata · localhost · out of scope]
    H -. approval / ask_operator .-> P
```

| MCP | Tools | Rule |
|---|:---:|---|
| Playwright | 25 | Shared browser, capture proxy mandatory |
| Interactsh | 6 | create / list / poll / new_payload / destroy / default servers |
| Caido | 86 | Own instance per machine, operator login |
| GitHub | — | Only with a separate fine-grained read-only PAT via secure entry; a binary existing ≠ active |

Guards: sandbox, equally narrow egress allowlist on every path, credentials never in prompt/log,
human approval for risky actions, tool-call audit. Risks: prompt injection, tool poisoning,
decoy keys, hidden text. Details: [`tools/mcp-stack.md`](tools/mcp-stack.md)

## 🤖 Machines

| Machine | Best for | Shape |
|---|---|---|
| [ARTEX](machines/artex.md) | Asset/exploration graphs, intents, structured multi-worker sweeps | Planner → intent → 3 workers, traffic-bound findings, POE ≥ 3, egress guard, capture CA |
| [Decepticon](machines/decepticon.md) | Deep exploitation of one target | One live TUI from 0 to done, all repo tools/skills verified, opplan from run commits only |
| [Manual fortress](machines/manual-and-scale.md) | Small targets, VDPs, closing vectors with evidence | Caido + isolated browser containers per account, one chain one verdict |
| [Scale system](machines/manual-and-scale.md) | Scale with discipline | Two graphs + frontier, host groups 3–5, 8 classes parallel, hostile-triager gates |

Model routing: fast/cheap models for volume, recon, sweeps; strongest model for escalation,
validation, writing, submit gate; second model for disagreement notes.
Free providers first; paid only after a bounty lands or by explicit decision.

Machine copy rule: copy tools/skills/MCP/egress/capture/config between accounts —
**never copy targets**. Bot and Caido instance belong to the destination machine.

## 📄 Templates

| Template | Use |
|---|---|
| [Target brief](templates/target-brief.md) | Scope ceiling, host group, proven goal, hard limits |
| [Hypothesis card](templates/hypothesis-card.md) | Oracle-first, falsifier, missing link |
| [Verdict ledger](templates/verdict-ledger.md) | One row per vector, real response, verdict |
| [Triage gate](templates/triage-gate.md) | Every box must pass before submit |
| [Report template](templates/report-template.md) | Impact title → TL;DR → root cause → clean triage repro → Impact |
| [Triage rebuttals](templates/triage-rebuttals.md) | One distinguishing proof per objection |

Playbooks: [fresh target](playbooks/fresh-target.md) · [recon to exploit](playbooks/recon-to-exploit.md)
Checklists: [preflight](checklists/preflight.md) · [daily operator](checklists/daily-operator.md)

## 📚 Method modules

| Module | What it contributes |
|---|---|
| [Deep-target method](methods/deep-target.md) | One program deep, IDOR as the money engine, sibling sweep, read the JS, register paths, provenance, oracle, chain to blast radius |
| [Scale system](methods/scale-system.md) | Kill linear pipelines, two graphs + frontier, host groups, scope in the proxy, gates cut overclaim, full-policy verbatim checks |
| [Fortress method](methods/fortress-method.md) | Proven zero is a valid result, one chain one verdict, transport is not a vuln, token-bound beats path-bound |
| [Report craft](methods/report-craft.md) | Impact title, root-cause comparison table, clean-jar bearer proof, two runs with and without 2FA, clean curl repro for triage |

Every module is written as our own operating method: patterns are fused,
tested against live traffic, and kept only when the evidence holds.

## 🚫 Hard rules

- Official program scope is the permission ceiling. Read the **full** policy.
- Own test accounts/objects only. Minimal samples, never harvesting real user data.
- A finding requires recorded live traffic + manual reproduction + negative control.
- The human picks the target, reads the report, submits, and replies to triage.
- Zero findings with evidence-closed vectors is a valid result.
- No secrets, credentials, or private data in this repo — ever.


## 📜 License

Copyright (c) 2026 Aradea Wardana.

This work is licensed under the [Creative Commons Attribution 4.0
International License (CC BY 4.0)](LICENSE). You may share and adapt it
for any purpose, even commercially, as long as you give appropriate credit
to **Aradea Wardana**, provide a link to the license, and indicate if
changes were made.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" width="100%" alt="footer"/>

**Nine vectors closed clean beat ninety tested messily.**

</div>
