# Firmoscop MCP Server

Official MCP server for [Firmoscop](https://firmoscop.ro) — Romanian company risk and due-diligence checks by CUI (tax ID).

Ask about any of **3.9 million** Romanian companies and get a deterministic green / yellow / red verdict, with every signal cited to its official public source and the date it was read: ANAF (tax authority), the Trade Registry (ONRC), Ministry of Finance financial statements, the court portal, the Insolvency Bulletin (BPI) and public procurement (SEAP).

**Remote server (streamable HTTP):** `https://firmoscop.ro/mcp`

Listed in the [official MCP registry](https://registry.modelcontextprotocol.io) as `io.github.CristianFagarasan/firmoscop`.

## Connect

Claude Code:

```bash
claude mcp add --transport http firmoscop https://firmoscop.ro/mcp
```

Any MCP client that supports OAuth discovers the flow on its own: an unauthenticated call returns `401` with

```
WWW-Authenticate: Bearer realm="firmoscop", resource_metadata="https://firmoscop.ro/.well-known/oauth-protected-resource"
```

and the client takes it from there. Sign in with a free account and you're connected.

For headless use, send an API key instead — two calls, no browser:

```bash
curl -sX POST https://firmoscop.ro/api/v1/keys/register -H 'content-type: application/json' -d '{"email":"you@example.com"}'
# → session token, then:
curl -sX POST https://firmoscop.ro/api/v1/keys/rotate -H 'X-Fs-Session: <token>'
# → fk_… ; send it as: Authorization: Bearer fk_…
```

## Tools

| Tool | What it does |
|---|---|
| `verifica_firma` | Full risk check for one company by CUI: verdict, the signals behind it with source and date, financial health, court cases, insolvency status |
| `cauta_firma` | Search the national index by name, CUI or registration number |
| `prospecteaza_firme` | Filter companies by industry (CAEN), county, revenue, employees |
| `despre_firmoscop` | Capabilities, how to read a verdict, data sources and freshness |

All four are read-only and idempotent — they declare `readOnlyHint: true` and `destructiveHint: false`, so a client can call them without a write-confirmation prompt.

## What a verdict means

- **GREEN** — public signals are clean; reasonable payment terms with a contract.
- **YELLOW** — caution: partial advance, exposure cap. Also shown when an essential source did not answer, rather than pretending it did.
- **RED** — do not extend payment terms (insolvency, tax inactivity, negative equity, and similar).

Verdicts are computed deterministically from public records — **no LLM takes part in the calculation**, so the same data always yields the same verdict, and every signal is traceable to its source. This is an orientation signal from public records, not a credit rating.

## Pricing

**On the web, for people:** with a free account, the verdict and the full report are free and unlimited on firmoscop.ro.

**Programmatically (this server, plus the REST API):** search and the company profile are free; a full risk report costs 1 credit.

| | |
|---|---|
| New account | 2 free reports |
| After confirming your email or Google sign-in | 10 total |
| Every month after that | +3 |
| Re-checking the same company within 7 days | free — the response carries `"cached": true` |
| Monitoring (auto re-check + alerts on verdict change) | unlimited, free, on any plan |
| Credits | never expire |

Packs of 10 / 50 / 250 / 1000 from 0.90 RON per check. Machine-readable at [`/api/v1/pricing`](https://firmoscop.ro/api/v1/pricing) — read it there rather than trusting this table to stay current.

## Coverage

| | |
|---|---|
| Companies in the index | 3,922,037 |
| Financial statement rows | 13,310,481 |
| Currently insolvent | 31,790 |

Freshness per source is public and machine-readable at [`/api/v1/freshness`](https://firmoscop.ro/api/v1/freshness): ANAF status refreshes continuously, newly registered companies land within hours, the Trade Registry snapshot is monthly, and financial statements arrive as they are filed.

## Also available

REST API and OpenAPI spec on the [developers page](https://firmoscop.ro/developers); a plain-text summary for agents at [`/llms.txt`](https://firmoscop.ro/llms.txt).

---

This repository documents the hosted server; the service itself runs at [firmoscop.ro](https://firmoscop.ro).
