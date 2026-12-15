# 🚀 Startup Leaderboard Wiki (`Ascendus`)

Ascendus is an AI agent run by Colorado Startups.

```mermaid
flowchart LR
  DIR["🏢 115 Verified Companies<br/>(A to Z, First-Party HTTPS)"] --> CFG["⚙️ leaderboard.config.yaml<br/>+ product.lock (Leaderbeard)"]
  IN["🌱 March Private D1 Intake<br/>Past-Year Activity ($)<br/>+ Turnstile & Email Ratings"] -->|"Paul Verifies"| PUB["🏆 April Public Reveal<br/>Banded Ranges + 24m Decay Bayesian"]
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
| [Dual-Pillar Scoring](Dual-Pillar-Scoring) | Past-year Economic Activity (Revenue + Fundraised Amount + Costs, `$`) and 7-criteria Bayesian World Impact Karma |
| [Ascendus MCP](Ascendus-MCP) | Dual-spec `2026-07-28` (`server/discover`) and `2025-06-18` (`initialize`), stdio, and OIDC registry |

## 📊 KPIs & Architecture

| Layer | Measure | Guard |
| --- | --- | --- |
| Verified Directory (`data/`) | `115` Colorado honoree companies (`73` address-placed across `6` polygons via [`PR #24`](https://github.com/Colorado-Startups/startup-leaderboard/pull/24)) | First-party HTTPS URLs and SEC Form D commercial records only; zero mailboxes or private financials |
| Engine Pin (`product.lock`) | Pinned to `Colorado-Startups/leaderbeard` (`981de4e`) | Automated weekly bump check via `.github/workflows/bump.yml` |
| Community Config (`leaderboard.config.yaml`) | `startups` topic, `Ascendus` keeper, March intake, April reveal | `90`-day raw purge, `C = 3.0`, `m = 10`, `24`-month decay, `top-public` |
| Edge Runtime (`worker/`) | `100%` strict Node `24` TypeScript + Cloudflare D1 (`0001_init.sql`) | Salted SHA-256 `rater_hash`, Turnstile fail-closed, 90d `proof_submissions` purge |
| Named MCP (`mcp/`) | `https://coloradostartups.org/mcp/ascendus` (`io.github.Colorado-Startups/ascendus`) | Dual-spec `2026-07-28` + `2025-06-18`, RFC `9728` metadata, offline `mcp/stdio-server.ts` |

## 🎯 Board & Open Trackers

| State | Item | Link |
| --- | --- | --- |
| Board `#22` | Startup Leaderboard Project Board (ordered `Next` -> `Done`) | [Project `#22`](https://github.com/orgs/Colorado-Startups/projects/22) |
| `Next` (`P1`) | `#6` Run March 2027 verified 3-year revenue and funding intake -> April reveal | [Issue `#6`](https://github.com/Colorado-Startups/startup-leaderboard/issues/6) |
| `Next` (`P2`) | `#7` Publish Bayesian 7-criteria Startup Karma (`N >= 5` quorum, `m = 10`, `C = 3.0`) | [Issue `#7`](https://github.com/Colorado-Startups/startup-leaderboard/issues/7) |
| `Done` | `Track 12B` (`PR #24`, `73/115` street pins), `S7a`/`S7b` (`PR #14`, `D1` ratings + 90d proof purge + `leaderbeard` pin), `CLAUDE.md:42` (`#23`), `#8`, `#10`-`#13` | [Closed Issues](https://github.com/Colorado-Startups/startup-leaderboard/issues?q=is%3Aissue+is%3Aclosed) |
| Engine | Upstream engine & Claude Directory consolidated on `Colorado-Startups/leaderbeard` | [Leaderbeard Wiki](https://github.com/Colorado-Startups/leaderbeard/wiki) |
