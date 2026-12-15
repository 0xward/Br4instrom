# ARTEX Machine

Planner–intent–worker, asset graph + exploration graph, traffic-bound findings,
POE >= 3, kill/steer/hint/ask_operator, noise governor, skills/MCP/browser.

## Perfect setup before a run
- Shared-browser-patched panel, perfect worker, 3 concurrent workers.
- Traffic capture ON + binding ON, public CA mounted read-only in the worker,
  CA env installed, workers must never unset proxy/CA.
- Egress-guard enforcement: Allow in-scope hosts; Deny out-of-scope, raw IPs,
  public DNS, localhost, metadata. Panel health ok, never public.
- Skills 10/10, MCP Playwright/Interactsh/Caido connected and verified.
- Model per role: balanced strong planner, smartest exploit, fast recon, fallback.
  Route per bug class; measure cost/proven-solve and refusal rate.
- Briefs must not be over-tight; hard limits are only official scope, prepared
  test accounts, no destructive/DoS/social engineering, program rate.
- Proactive monitoring: in-scope approvals handled, meaningful idle dispatched
  with concrete intents, heartbeat verified. Pause/resume bug: fix the runner,
  official pause until DB shows paused, then resume. Never blind-resume.
- Copying a machine between accounts: tools/skills/MCP/egress/capture/config only.
  Targets are NEVER copied. Bot and Caido instance belong to the destination.
