# Pipeline Learnings

Authentication is not authorization. Programs pay for an end state that must
not happen, proven account-versus-account with a negative control. A status
code, a tool signal, and a user-interface change are not impact by themselves.

This module turns recurring vulnerability classes into repeatable tests. For
every surface, record the hypothesis, the request order, the tools actually
run, the evidence, the negative control, the verdict, and what was not hunted.
A tool that fails on one network path is not skipped: pivot to another path,
an equivalent tool, or a local analysis route, and record the root cause if it
still cannot run. Zero findings is a conclusion only after the denominator of
operations is known and the valuable vectors are closed with evidence.

## Class 1: IDOR / BOLA

- Pattern: replay a valid request from account A with the object identifier of
  account B in the path, query, body, header, GraphQL variable, or file name.
  Find how an attacker realistically obtains the identifier: share links,
  comments, receipts, exports, notifications, search, or predictable sequences.
- Surface signs: private object identifiers, multi-tenant organizations,
  projects, workspaces, attachments, exports, downloads, and new sharing flows.
- Request order: A reads A, B reads B, A reads B, A reads a random identifier,
  unauthenticated reads B. For writes, use only test objects and verify the
  changed state from B's session.
- Tools: authorization matrix runner, intercepting proxy, parameter discovery,
  JavaScript route extraction.
- Evidence: account table, B's unique marker in A's response, and a changed
  end state for write or delete actions.
- Negative control: random identifiers and unauthenticated requests are
  rejected; public objects are not findings.
- Triager traps: public profiles, enumeration without private data, and an
  identifier with no realistic acquisition path.

## Class 2: Authorization Siblings

- Pattern: the main endpoint is protected and a sibling is not: export,
  download, share, delete, restore, audit, metadata, an older API version, a
  mobile or internal channel, the GraphQL equivalent of REST, or another verb.
  Test parent-child mismatch by combining one tenant's parent with another
  tenant's child.
- Surface signs: resources with many actions, new features beside old ones,
  administrative routes in bundles or API schemas.
- Request order: prove the main endpoint rejects A on B's object, replay B's
  identifier across every sibling, verb, version, and channel, then verify the
  end state from B's session.
- Tools: authorization matrix runner, crawler, JavaScript extraction, action
  wordlists, schema-based API testing.
- Evidence: a sibling matrix with one successful private-data cell surrounded
  by rejections.
- Negative control: the main endpoint rejects, and a random identifier on the
  vulnerable sibling also rejects.
- Triager traps: siblings public by design, empty successful bodies, routes
  with no backend action, and filing each sibling separately when the root
  cause is one.

## Class 3: Privilege Escalation, Mass Assignment, and BFLA

- Pattern: send a profile object back with added role, level, administrator,
  plan, or balance fields; call an administrative function directly as a low
  role; combine cross-tenant access with a role field. A role in a cookie or
  unsigned token is only interface state until a backend action proves it.
- Surface signs: multiple roles, team invites, workspaces, billing plans, and
  role fields in responses.
- Request order: record the low role and a rejected administrative action,
  mutate only the test account, sign in again, read the identity endpoint, and
  perform one safe administrative action. Keep a control account unchanged.
- Tools: parameter and field discovery, cross-role authorization matrix, token
  claim decoding.
- Evidence: the role changed and an action that was rejected now has impact.
- Negative control: a random field changes nothing and the control account
  remains a normal user.
- Triager traps: interface-only escalation, a legitimate owner granting
  administrator rights, and full control of one's own workspace.

## Class 4: Account Takeover

- Pattern: password-reset poisoning, token leakage through redirects, swapping
  session, token, or user identifier mid-flow, one-time codes without rate
  limits, tokens that never expire or can be reused, pre-account-linking in
  single sign-on, email change without verification, and identifier swaps on
  email, password, or second-factor changes.
- Surface signs: reset, one-time code, magic link, single sign-on, and email
  change flows with several steps or tokens in URLs.
- Request order: record the valid flow for A, run B's flow with one
  manipulation per attempt, finish signed in as B with a unique marker, then
  restore B.
- Tools: intercepting proxy repeater, two isolated browser profiles, test
  inboxes, and a race tester only when program rules allow it.
- Evidence: a session as B without B's password or one-time code, plus the
  exact step where token-to-account binding broke.
- Negative control: the normal reset reaches only B's inbox; random and
  expired tokens are rejected.
- Triager traps: unrealistic victim interaction, brute force forbidden by the
  rules, and rate limiting with no proof a code can be guessed.

## Class 5: Business Logic and Race Conditions

- Pattern: a coupon, balance, quota, trial, or uniqueness limit is checked and
  then consumed non-atomically. Parallel requests, temporary sub-state races,
  negative prices, client-supplied prices, stacked coupons, excess refunds,
  and skipped checkout steps belong to the same family.
- Surface signs: limits, balances, counters, status transitions, uniqueness,
  trials, referrals, seats, and refunds.
- Request order: prove the second sequential request is rejected, reset the
  state, send a bounded parallel group within program rate rules, count the
  end state, repeat from clean state, and confirm an exhausted resource
  rejects every request.
- Tools: race tester, HTTP/2 single-packet tooling, intercepting proxy.
- Evidence: a final number that impossibly exceeds the allowance.
- Negative control: the same requests sequentially succeed only once.
- Triager traps: a light limit the program excludes, value that cannot be
  used, and breaking rate rules to win the race.

## Class 6: Server-Side Request Forgery

- Pattern: the server fetches a supplied address for webhooks, imports,
  screenshots, document rendering, previews, avatars, or XML and SVG parsing.
  Full-read internal access and cloud metadata chains pay; a lone DNS callback
  usually does not.
- Surface signs: address, callback, webhook, remote file, image, feed, and
  import parameters; headless rendering; distinct resolve, timeout, and
  refused errors.
- Request order: prove the server fetches a public test address from its user
  agent, source, timing, and redirect behavior; use an out-of-band marker for
  blind cases; test validator-versus-fetcher gaps through redirects, rebinding,
  private hostnames, alternate address forms, and parser differentials; read a
  safe internal endpoint before any sensitive one.
- Tools: out-of-band callback client, SSRF testing helpers, a controlled
  redirect and DNS server.
- Evidence: an internal response unreachable from the internet, rendered
  internal data, or a callback paired with a consistent differential.
- Negative control: a normal public address works, a neutral payload does not
  call back, and the callback is not the tester's browser.
- Triager traps: blind DNS-only impact, public fetch by design, open redirect
  presented as SSRF, and aggressive port scanning.

## Class 7: Upload Parser and Remote Code Execution

- Pattern: a safe extension reaches a native parser for images, documents,
  metadata, media, thumbnails, optical character recognition, or archives.
  Validator and parser disagree, or one file is valid to two parsers.
- Surface signs: avatars, documents, resumes, automatic previews, metadata
  stripping, conversion, archive import, library names in errors, async
  workers.
- Request order: upload a valid file and record the transformation; upload a
  damaged file to map the parser; test extension, media-type, and magic-byte
  mismatches and polyglots; use a non-destructive callback or command marker;
  test the second path through administration, preview, or email thumbnails,
  where a different parser may run.
- Tools: file identification, metadata readers, archive builders, out-of-band
  callbacks, hex editing.
- Evidence: a command running as the worker, a local file read, a parser
  callback, or a user and host marker.
- Negative control: a valid file does not call back, a neutral payload does not
  trigger, and a browser-rendered vector file is distinguished from a worker.
- Triager traps: sandboxed vector uploads, executable upload with no execution,
  crash-only denial of service, and a library flaw with no reachable path.

## Class 8: Stored Cross-Site Scripting

- Pattern: a stored field renders for a more powerful victim: staff names,
  campaign names, comments, markdown, diagrams, vector files, attachments,
  profiles, tickets, logs, email, and generated documents. Blind contexts in
  internal tools are part of the surface.
- Surface signs: rich text, markdown, free-form names, vector or HTML uploads,
  different save-time and render-time sanitizers, unsafe DOM sinks, preserved
  data attributes.
- Request order: A stores a marker; a B or administrator test account opens
  list, detail, edit, modal, search, export, and email contexts; use the
  smallest payload for the context; prove execution on the target origin with
  a DOM or callback marker; perform one safe action as the victim test
  account; reload and re-save to prove persistence.
- Tools: XSS discovery tools, reflected-context checkers, browser automation,
  two isolated profiles.
- Evidence: script execution in the victim test browser on the target origin
  plus an authenticated victim action.
- Negative control: other contexts escape the payload, no callback occurs
  before the victim opens it, and a clean address stays clean.
- Triager traps: self-XSS, sandboxed uploads, unrealistic clicks,
  administrators allowed to publish HTML, and a content security policy that
  blocks the payload.

## Class 9: Server-Side Template Injection

- Pattern: user input is compiled into an email, invoice, theme, notification,
  error, or document template.
- Surface signs: user placeholders, email and document previews, custom
  greetings, and server template engines.
- Request order: probe with unique arithmetic, fingerprint by differential,
  read a bounded non-secret context, and only then consider file read or a
  command marker. Test asynchronous paths from profile fields into email and
  generated documents.
- Tools: template-injection scanner at controlled rate, intercepting proxy,
  out-of-band callback for blind cases.
- Evidence: the expression is evaluated by the server, with object traversal,
  a file marker, or a command marker.
- Negative control: another field stays literal, the unique result follows the
  input, and the response comes from the server rather than the browser.
- Triager traps: trusted administrator template designers, client-side
  templating that is really XSS, and logic-less engines with no code path.

## Class 10: SQL and NoSQL Injection

- Pattern: sort, filter, search, report, GraphQL, header, or XML input reaches
  a raw query. In document databases, a string field accepts an object
  operator because types are not validated.
- Surface signs: identifier, sort, ordering, filter, search, pagination, and
  export parameters; database errors; JSON passed through to a query.
- Request order: baseline valid and invalid input; boolean pairs and small
  statistical time delays; narrow operator tests for document databases; a
  stable oracle; safe metadata such as version, database name, or a test
  token; then second-order paths.
- Tools: SQL injection scanner in bounded batch mode, NoSQL injection helper,
  intercepting proxy.
- Evidence: an oracle that recovers test data, a database version error, or a
  test login or reset without credentials.
- Negative control: true and false conditions invert the logic, a neutral
  payload does not delay, and a literal operator string fails where the object
  succeeds.
- Triager traps: a firewall rejection presented as injection, type validation,
  sort allowlists, and aggressive scanner settings.

## Class 11: XML External Entity Injection

- Pattern: XML hides inside vector files, office documents, feeds, SOAP, SAML,
  sitemaps, imports, resumes, and metadata. A JSON API may accept XML when the
  content type changes.
- Surface signs: office and vector uploads, SOAP and SAML, feed import, async
  parsers, XML errors.
- Request order: expand an internal entity marker; call an out-of-band address
  with an external entity; use a blind parameter-entity path to exfiltrate a
  test file; test inclusion, vector, office-part, and alternate-encoding
  variants; separate file read, SSRF, and denial-of-service impact.
- Tools: out-of-band callbacks, archive builders for office files, a controlled
  document-type server.
- Evidence: a parser callback carrying test-file content, or a local or
  internal file in the response.
- Negative control: no document type means no callback, a clean office file
  does not call back, and browser parsing is distinguished from worker parsing.
- Triager traps: client-side parsers, sandboxed vector files, entity-expansion
  denial of service, and vendor surfaces outside scope.

## Class 12: Deserialization

- Pattern: a recognizable serialized blob reaches a gadget sink through a
  cookie, hidden field, cache, queue, import, session, view state, or upload.
  SSRF into a cache can become the delivery path.
- Surface signs: encoded serialized objects, language object markers, unsafe
  YAML tags, and deserialization errors.
- Request order: fingerprint a valid blob; send a harmless object with a
  callback marker; inventory gadgets only for proven versions; use the
  smallest proof such as a callback, file marker, or identity marker; test
  async worker and cache triggers.
- Tools: language gadget generators, serialized-blob scanners, hex tools,
  out-of-band callbacks.
- Evidence: a gadget acting during object reconstruction, a class callback, a
  file marker, or changed state.
- Negative control: a damaged blob does not call back, a plain host string is
  not fetched, and a missing class fails differently.
- Triager traps: an old version with no sink, signed blobs, absent gadgets, and
  known flaws the program excludes.

## Class 13: GraphQL Authorization

- Pattern: authorization guards the entrance, not each field or object.
  Introspection and suggestions map the schema; object identifiers pivot to
  another tenant; sensitive fields, alias and batch rate-limit bypass, global
  node identifiers, differing single and list resolvers, and filter or
  aggregate arguments leak values.
- Surface signs: a GraphQL endpoint, persisted operations in bundles or mobile
  traffic, suggestion errors, raw identifiers in mutations, nested tenant
  objects.
- Request order: run A's valid operation; map schema through introspection or
  suggestions; query B's object; request sensitive fields; mutate only test
  objects; test small alias and batch groups and stop once proven.
- Tools: GraphQL security scanner, blind schema recovery, JavaScript operation
  extraction.
- Evidence: B's private data that neither interface nor REST exposes, or A's
  mutation changing B's object.
- Negative control: A's identifier succeeds, a random one fails, and REST
  rejects what GraphQL accepts.
- Triager traps: intended introspection, public schema and fields, and mass
  enumeration.

## Class 14: JWT and OAuth

- Pattern: claims are trusted without verification through algorithm confusion,
  key-identifier injection, attacker key locations, weak secrets, or missing
  audience, issuer, and expiry checks. In OAuth, state, code, and redirect
  address are not bound to the session; codes replay; tokens from another
  client are accepted; an unverified email links accounts.
- Surface signs: tokens in cookies or bearer headers, single-sign-on callbacks,
  discovery and key endpoints, provider login and linking, redirect, state,
  nonce, and code parameters.
- Request order: decode A's token and record algorithm, key identifier, issuer,
  audience, expiry, and subject; change one variable at a time against the
  identity endpoint; start A's OAuth flow, hold the callback, and finish it as
  B; vary the redirect address one property at a time.
- Tools: token testing helper, password cracking only against a test secret,
  two isolated browser profiles.
- Evidence: the identity endpoint returns B or an administrator, a B session is
  issued, or an attacker provider links to B.
- Negative control: A's real token returns A, a damaged token is rejected, and
  another session's state is rejected.
- Triager traps: decoding presented as a flaw, long expiry or missing audience
  as a standalone low, and open redirect alone.

## Class 15: Cache Poisoning and Deception

- Pattern: the cache key omits an unkeyed header, cookie, or query input.
  Poisoning serves a dangerous response to victims; deception stores a
  victim's private response under a static-looking address.
- Surface signs: cache hit headers, age and intermediary headers, reflected
  forwarded-host values, profile addresses that accept static suffixes, and
  delimiter handling differences.
- Request order: use a unique cache buster; fetch clean; fetch with an unkeyed
  marker; fetch clean again and check whether the marker follows; reproduce
  with a new buster. For deception, fetch A's account page with a static
  suffix, then fetch the same address unauthenticated. Never poison a shared
  production page.
- Tools: parameter-mining proxy extension, raw header requests, intercepting
  proxy.
- Evidence: a clean request receives the attacker marker from cache, or an
  unauthenticated request receives A's data.
- Negative control: a different buster stays clean, correct vary behavior
  misses cleanly, and no data appears without the poison step.
- Triager traps: reflection without storage, a cache hit alone, and rules that
  forbid poisoning shared pages.

## Class 16: Request Smuggling and Desynchronization

- Pattern: front and back ends disagree on request boundaries through length
  and encoding ambiguity, obfuscation, protocol downgrade, or header injection.
  A leftover request prefix attaches to the next request on a reused
  connection.
- Surface signs: a content-delivery network, firewall, or proxy before an
  origin; newer protocol at the edge and older at the origin; intermediary
  headers; both length and encoding headers accepted.
- Request order: only when program rules explicitly allow it. Baseline first,
  timing probes without a dangerous prefix, differentials on one's own
  requests, a prefix that controls only one's own next path or host, then stop.
- Tools: HTTP/2 desync tooling, raw sockets, smuggling scanners.
- Evidence: one's own second request changes path, host, or method because of
  the prefix, with a controlled queue.
- Negative control: no ambiguity means normal behavior, reversed order does
  not desynchronize, and a new connection is safe.
- Triager traps: firewall timeouts, a front-end rejection presented as desync,
  programs that forbid smuggling or denial of service, and leaving poison in a
  shared pool.

## Class 17: Prototype Pollution

- Pattern: deep merge or path assignment writes into the shared object
  prototype, and a gadget later reads the inherited property. Client impact is
  DOM XSS or configuration control; server impact can reach authorization,
  SSRF, or command execution through gadgets.
- Surface signs: Node services, deep-merge and path-set libraries, recursive
  extension, bracketed query parsing, free-form settings objects, optional
  transport or DOM configuration in JavaScript.
- Request order: send a unique marker through JSON and query forms; check a
  clean request or object for inheritance; test the constructor path; find a
  gadget reading an undefined property; prove a small impact such as one's own
  administrator flag or a DOM marker.
- Tools: DOM pollution tooling, static analysis for merge sinks, browser
  console.
- Evidence: a clean object or request inherits the marker and a gadget changes
  behavior.
- Negative control: the marker is absent before the payload, an ordinary
  property does not spread, and a restart clears it.
- Triager traps: no gadget, self-only client impact, global pollution as denial
  of service, and a vulnerable library with no reachable input.

## Class 18: Subdomain Takeover

- Pattern: a DNS alias points to a deleted tenant resource that can be claimed
  again, giving control of content trusted for cookies, content security
  policy, or OAuth redirects.
- Surface signs: provider aliases, nonexistent resolution, provider
  fingerprints for missing applications or buckets, and stale subdomains.
- Request order: enumerate only in-scope names; follow the alias chain; check
  resolution and fingerprint; verify claimability and provider verification
  requirements; claim a hidden marker only when rules allow it.
- Tools: subdomain enumeration, DNS resolution, alias inspection, takeover
  scanners, targeted templates.
- Evidence: a marker served on the target subdomain, or a provider resource
  that can be registered without domain verification.
- Negative control: an active tenant is not claimable, and a generic missing
  page without an alias is not proof.
- Triager traps: text-record or domain verification blocking the claim, wildcard
  names assumed in scope, and programs that forbid claiming.

## Class 19: Secrets Exposure

- Pattern: a live secret sits in public code, JavaScript, a mobile package, an
  exposed repository directory, environment files, continuous-integration or
  container artifacts, backups, or errors. Its value is the internal, cloud, or
  pipeline access it unlocks.
- Surface signs: cloud and payment key prefixes, private keys, exposed
  repository metadata, source maps, configuration files, and old commits.
- Request order: record the public location and commit; identify provider and
  scope from documentation; validate read-only identity or one object only when
  rules allow it; do not download data or pivot; report redacted and request
  rotation.
- Tools: secret scanners, JavaScript extraction, source-map recovery, exposure
  templates.
- Evidence: the provider accepts the secret and returns an internal identity or
  scope, or a signed token is accepted.
- Negative control: dummy and test keys are rejected, a rotated key is
  rejected, and publishable keys are public by design.
- Triager traps: third-party credentials the program excludes, dead keys,
  public code outside scope, and pasting the full secret into a report.

## Class 20: Cloud Storage Misconfiguration

- Pattern: a bucket lists, reads, or writes publicly; access control is loose;
  a presigned address is not bound to one object or user; an upload overwrites
  another object; private data, backups, secrets, stored XSS, or trusted
  content sit behind it.
- Surface signs: cloud storage hosts, avatar, resume, and invoice uploads,
  asset aliases to buckets, list responses, and missing-bucket versus
  access-denied differentials.
- Request order: find the bucket from traffic, bundles, or in-scope DNS; make
  one unauthenticated list page request; inspect names and metadata without
  downloading private content; write one's own marker only under explicit
  rules and delete it; test A's presigned address against B's test object;
  confirm whether static assets are intentionally public.
- Tools: bucket scanners, cloud enumeration, unsigned cloud CLI requests,
  intercepting proxy for presigned flows.
- Evidence: anonymous listing or reading of identified private data, a written
  marker, or A's presigned address opening B's object.
- Negative control: published assets are intended public, listing is denied
  while a public object address works, and private objects reject unsigned
  requests.
- Triager traps: vendor buckets outside scope, public static hosting, a guessed
  name with no access, and synchronizing bucket contents.

## Per-Surface Checklist, Ordered by Value

1. Gate zero: program active, full scope and rules read, test accounts proven
   signed in, rate and egress guard set.
2. Anatomy: API schema, GraphQL operations, JavaScript bundles, mobile traffic,
   operation denominator, identifier provenance.
3. Authorization matrix: owner, other, unauthenticated, and random identifiers;
   sibling verbs, actions, versions, and channels; parent-child mismatch.
4. Role lifecycle: invite, downgrade, removal, API-key and session revocation,
   sharing at view, copy, and edit levels.
5. Account-takeover surface: reset, one-time code, magic link, single-sign-on
   linking, email change, second factor, mid-flow session swaps.
6. Upload, parser, and export: valid and damaged formats, polyglots, layered
   archive traversal, vector files, spreadsheet formulas, presigned signer
   ownership, victim render contexts.
7. SSRF fetch paths: webhook, import, preview, document rendering; validator
   versus fetcher; out-of-band marker.
8. Injection: search, filter, sort, report, and GraphQL arguments; boolean and
   time oracles; document-database type confusion.
9. Stored XSS write-versus-render in every context, including administration,
   email, generated documents, and file names.
10. Business logic and race: limits, balances, quotas, trials, refunds;
    sequential control first, bounded parallel group second.
11. Tokens and OAuth: algorithm, key identifier, key location, audience,
    issuer; state binding, redirect address, code replay, account linking.
12. GraphQL: single, list, edge, filter, and aggregate resolvers; mutation
    identifiers; sensitive fields.
13. Cache and smuggling: only where rules allow; own cache buster, unkeyed
    input, static-suffix deception.
14. Prototype pollution: merge and path-set sinks, inherited marker, gadget.
15. Outer recon: subdomain takeover, secrets in bundles and public code, cloud
    storage, source maps.
16. Targeted tool sweep at program rate: fingerprint, crawl, bundle secrets,
    routes and parameters, bounded schema fuzzing, light injection. A failed
    tool pivots to another path; it is never silently skipped.
17. Small, explicit model or agent chunks per hypothesis, with the model and
    account recorded and proven from run logs.
18. Verdict ledger per surface with tools, skills, agents, and model actually
    used; explicit not-hunted list; hostile-triager pass; when a strong
    candidate is proven, save the exact recipe that found it.
