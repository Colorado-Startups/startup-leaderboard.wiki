# 🚀 Startup Leaderboard Wiki (`Ascendus`)

Ascendus is an AI agent run by Colorado Startups.

```mermaid
flowchart LR
  DIR["🏢 115 Verified Companies<br/>(A to Z, First-Party HTTPS)"] --> CFG["⚙️ leaderboard.config.yaml<br/>+ product.lock (Leaderbeard)"]
  IN["🌱 March Private D1 Intake<br/>3-Yr Revenue & Funding ($)<br/>+ Turnstile & Email Ratings"] -->|"Paul Verifies"| PUB["🏆 April Public Reveal<br/>Banded Ranges + 24m Decay Bayesian"]
  PUB --> PURGE["🧹 90-Day Worker Purge<br/>Raw Financials Deleted"]
  PUB --> WEB["🌐 coloradostartups.org/leaderboard/"]
  PUB --> MCP["🤖 Dual-Spec Ascendus /mcp<br/>2026-07-28 + 2025-06-18"]
  classDef priv fill:#FEF2F2,stroke:#DC2626,color:#7F1D1D
  classDef pub fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef mcp fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  class IN,PURGE priv
  class DIR,CFG,PUB,WEB pub
  class MCP mcp
```

## 📚 Wiki Pages

| Page | Covers |
| --- | --- |
| [Home](Home) | Repository architecture, D1 + Leaderbeard pin, and Board `#22` status |
| [Dual-Pillar Scoring](Dual-Pillar-Scoring) | 3-year Revenue & Funding Growth (`$`) and 7-criteria Bayesian Startup Karma |
| [Ascendus MCP](Ascendus-MCP) | Dual-spec `2026-07-28` (`server/discover`) and `2025-06-18` (`initialize`), stdio, and OIDC registry |

## 📊 KPIs & Architecture

| Layer | Measure | Guard |
| --- | --- | --- |
| Verified Directory (`data/`) | `115` Colorado honoree companies across `21` sectors | First-party HTTPS URLs and SEC records only; zero private financials in git |
| Engine Pin (`product.lock`) | Pinned to `Colorado-Startups/leaderbeard` (`981de4e`) | Automated weekly bump check via `.github/workflows/bump.yml` |
| Community Config (`leaderboard.config.yaml`) | `startups` topic, `Ascendus` keeper, March intake, April reveal | `90`-day raw purge, `C = 3.0`, `m = 10`, `24`-month decay, `top-public` |
| Edge Runtime (`worker/`) | `100%` strict Node `24` TypeScript + Cloudflare D1 (`0001_init.sql`) | Salted SHA-256 `rater_hash`, Turnstile fail-closed, 90d `proof_submissions` purge |
| Named MCP (`mcp/`) | `https://coloradostartups.org/mcp/ascendus` (`io.github.Colorado-Startups/ascendus`) | Dual-spec `2026-07-28` + `2025-06-18`, RFC `9728` metadata, offline `mcp/stdio-server.ts` |

## 🎯 Board & Open Trackers

| State | Item | Link |
| --- | --- | --- |
| Board `#22` | Startup Leaderboard Project Board | [Project `#22`](https://github.com/orgs/Colorado-Startups/projects/22) |
| `Done` | S7a (`PR #14`, `f8ab19e`) Node `24` TypeScript validator + unified rubric; `PR #9`, `PR #4`, `PR #2` | [Project `#22`](https://github.com/orgs/Colorado-Startups/projects/22) |
| `Doing` | S7b D1 ratings/tokens/proof vault (`#12`), `leaderbeard` pin, strict `.ts`, dual-spec `/mcp`, Dependabot pins (`#13`) | [Issues](https://github.com/Colorado-Startups/startup-leaderboard/issues) |
| `Next` | `#6` March 2027 verified growth intake · `#7` Fan Favorites live rating rollout | [Issues](https://github.com/Colorado-Startups/startup-leaderboard/issues) |
