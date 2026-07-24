# Firmoscop MCP Server

Official MCP server for [Firmoscop](https://firmoscop.ro) — Romanian company risk & due-diligence checks by CUI (tax ID). Deterministic green / yellow / red verdict with every signal cited to its official public source and date: ANAF (tax authority), Trade Registry (ONRC), Ministry of Finance financial statements, court portals and the Insolvency Bulletin (BPI).

**Remote server (streamable HTTP):** `https://firmoscop.ro/mcp`

## Connect

Claude Code:

```bash
claude mcp add --transport http firmoscop https://firmoscop.ro/mcp
```

Or find it in the [official MCP registry](https://registry.modelcontextprotocol.io) as `io.github.CristianFagarasan/firmoscop`. Sign in from your MCP client via OAuth (free account), or use an API key header for headless use — details on the [developers page](https://firmoscop.ro/developers).

## Tools

| Tool | What it does |
|---|---|
| `verifica_firma` | Full risk check for one company by CUI: verdict (green/yellow/red), signals with source + date, financial health, court cases, insolvency status |
| `cauta_firma` | Search the national index (~4M Romanian companies) by name, CUI or registration number |
| `prospecteaza_firme` | Filter companies by industry (CAEN), county, revenue, employees |
| `despre_firmoscop` | Capabilities, data sources and freshness |

## Pricing

Search and summary verdicts are free and unlimited. Full reports use credits — new accounts get 10 free, plus 3 monthly. Machine-readable pricing at [`/api/v1/pricing`](https://firmoscop.ro/api/v1/pricing).

## Data & attribution

All data comes from official Romanian public sources, re-verified continuously; every figure carries its source and check date. Verdicts are deterministic and explainable — same data, same verdict. Not a credit rating; an orientation signal from public records.

---

This repository documents the hosted server. The service itself runs at [firmoscop.ro](https://firmoscop.ro); REST API + OpenAPI spec on the [developers page](https://firmoscop.ro/developers).
