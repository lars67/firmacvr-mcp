# FirmaCVR — Danish company data MCP server

Remote [Model Context Protocol](https://modelcontextprotocol.io/) server for official Danish company data (CVR register) and filed annual reports.

**Endpoint:** `https://firmacvr.dk/api/mcp` · Streamable HTTP · OAuth 2.1 (or `x-api-key` header)
**Published in the official MCP Registry:** `dk.firmacvr/cvr` (v1.0.0)
**Website / docs:** https://firmacvr.dk/mcp

This repository is the public listing for the hosted server (no local install — nothing to run).

[![FirmaCVR MCP connector](https://glama.ai/mcp/connectors/dk.firmacvr/cvr/badges/score.svg)](https://glama.ai/mcp/connectors/dk.firmacvr/cvr)

## What it does

FirmaCVR gives AI agents access to the Danish CVR register and annual reports, pre-computed for the model:

| Tool | What it returns |
| --- | --- |
| `firmacvr_get_profile` | Company master data, production units (p-numbers) and current FirmaScore |
| `firmacvr_get_financial_insight` | 3–5 years of key figures and industry percentiles from filed annual reports |
| `firmacvr_semantic_search` | Search and filter companies by geography, industry, employee count |
| `firmacvr_get_ownership_tree` | Recursive ownership chain (holdings, beneficial owners) |
| `firmacvr_batch_lookup` | Batch company lookup by CVR numbers |

Coverage: ~2.29 million Danish companies, updated nightly from official sources.

## Connect

**Claude Code**

```bash
claude mcp add --transport http firmacvr https://firmacvr.dk/api/mcp
```

**Cursor / VS Code / any client that reads `mcp.json`**

```json
{
  "mcpServers": {
    "firmacvr": {
      "url": "https://firmacvr.dk/api/mcp",
      "headers": { "x-api-key": "YOUR_FIRMACVR_API_KEY" }
    }
  }
}
```

**Claude.ai / ChatGPT** — add the URL under Settings → Connectors; the OAuth flow starts on first use.

## Authentication

- OAuth 2.1 (protected resource metadata at `https://firmacvr.dk/.well-known/oauth-protected-resource`)
- or `x-api-key` header for config-based clients (get a key at https://firmacvr.dk/mcp)

Unauthenticated requests get `401` with `WWW-Authenticate: Bearer resource_metadata="https://firmacvr.dk/.well-known/oauth-protected-resource"`.

## Where to find it

- Official MCP Registry: `dk.firmacvr/cvr` — https://registry.modelcontextprotocol.io/v0/servers?search=firmacvr
- Glama connector: https://glama.ai/mcp/connectors/dk.firmacvr/cvr
- mcpservers.org: https://mcpservers.org/servers/firmacvr-dk-mcp
- Website: https://firmacvr.dk/mcp

## Data & licensing

Company data comes from the official Danish CVR register (Erhvervsstyrelsen) and filed annual reports. Financial scores are computed by FirmaCVR.
