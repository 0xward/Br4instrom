# Recon Anatomy

Recon produces a hypothesis inventory, not a URL list.

## Target anatomy
Domain, subdomains, DNS, ports, services, tech, directories, JS files, APIs, archives.
Starter tools: subfinder, httpx, nmap, ffuf, katana, gau, dnsx, naabu.

## Functional recon (the kind that pays)
- Controller/sibling graph: one authz flaw -> test every sibling verb/action.
- Write-vs-render: where data is written, where it renders, which role, which domain.
- Identifier provenance: sequential IDs, keys leaked in forums/JS/public URLs,
  legacy username = email, object IDs from public URLs.
- Always read the JS: hidden routes, parameters, object keys, feature flags,
  admin endpoints, GraphQL operations, role differences, `/mcp` `/sse` strings,
  `jwks_uri`, `client_id`, `eyJ` patterns.
- Register paths on subdomains (fuzzing), legacy routes, pre-auth surfaces.
- GraphQL field-level: private vs public fields, alias batching, federation
  gateway -> subgraph trust, malformed-mutation stack traces.
- Mobile: manifest custom schemes, PKCE, secrets in binary, hosts/GraphQL from
  static Android decompilation.
- Errors & side effects: auth error but the file was already written, leaked paths,
  unusual HTTP verbs bypassing filters, framework version -> CVE.
- Cookie/token posture: SameSite, simple content types, CSRF tokens reflected
  or never compared.
- Neighbouring blast radius: adjacent DB/schema/brand, internal services behind
  the gateway, account scale, missing rate limits.

## Fields per asset
Actor | Object + ID provenance | Action | Trust boundary | Sibling control |
Oracle | End-state | Blast radius | Missing link
