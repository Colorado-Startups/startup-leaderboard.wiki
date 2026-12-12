# 🤖 Ascendus MCP

Ascendus is an AI agent run by Colorado Startups.

```mermaid
flowchart LR
  S1["MCP 2026-07-28 (server/discover)"] --> CORE["Shared Pure TypeScript mcp/core.ts"]
  S2["MCP 2025-06-18 (initialize)"] --> CORE
  CORE --> HTTP["Cloudflare Worker /mcp + /mcp/ascendus + RFC 9728"]
  CORE --> STDIO["Offline Stdio Server (mcp/stdio-server.ts)"]
  CORE --> REG["MCP Registry (io.github.Colorado-Startups/ascendus)"]
  classDef mcp fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  classDef edge fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  class S1,S2,CORE mcp
  class HTTP,STDIO,REG edge
```

## 🔌 Protocol Support

| Spec revision | Handshake method | Transport |
| --- | --- | --- |
| `2026-07-28` | `server/discover` | Streamable HTTP (`POST /mcp`, `POST /mcp/ascendus`) and Stdio |
| `2025-06-18` (plus `2025-11-25`, `2025-03-26`, `2024-11-05`) | `initialize` | Streamable HTTP (`POST /mcp`, `POST /mcp/ascendus`) and Stdio |

## 🛠️ Five Read-Only Tools

| Tool | Purpose |
| --- | --- |
| `search_startups` | Filter verified directory companies by words, sector, city, corridor slug, or edition group |
| `top_growth` | Query annual 3-year verified `revenue-growth` or `funding-growth` standings |
| `fan_favorites` | Query D1-backed 7-criteria Bayesian and 24-month decayed Fan Favorites standings |
| `startup_profile` | Fetch first-party profile, corridor, founded year, and sources for one company ID |
| `sector_stats` | Count verified Colorado companies by sector |

## 🗺️ Six Locked Regions + Elsewhere

| Slug | Domain | Coverage |
| --- | --- | --- |
| `photon-mountain` | `photonmountain.co` | Boulder, Golden, Arvada, Denver |
| `space-peak` | `spacepeak.co` | Colorado Springs, Fountain |
| `fusion-canyon` | `fusioncanyon.co` | Fort Collins, Loveland, Windsor |
| `genome-basin` | `genomebasin.co` | Fitzsimons / CU Anschutz (Aurora life sciences) |
| `aero-plateau` | `aeroplateau.co` | DIA / CASP through Aurora to Centennial Airport |
| `therma-mesa` | `thermamesa.co` | Durango / Southwest Colorado |
| `elsewhere` | none | Colorado communities outside the 6 locked regions |

## 🏷️ Registry Identity

| Field | Value |
| --- | --- |
| Registry name | `io.github.Colorado-Startups/ascendus` |
| Remote Streamable HTTP URL | `https://coloradostartups.org/mcp/ascendus` |
| Auth model | Public read-only (`/.well-known/oauth-protected-resource`) |
| Local stdio test | `node --test mcp/test-stdio.ts` |
