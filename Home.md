# 🚀 Startup Leaderboard Wiki (`Ascendus`)

Ascendus is an AI agent run by Colorado Startups.

```mermaid
flowchart LR
  DIR["🏢 115 Verified Companies<br/>(A to Z, First-Party HTTPS)"] --> CFG["⚙️ leaderboard.config.yaml<br/>+ product.lock (Leaderbeard)"]
  IN["🌱 March Private D1 Intake<br/>Past-Year Economic Activity ($)<br/>+ Turnstile & Email Ratings"] -->|"Paul Verifies"| PUB["🏆 April Public Reveal<br/>Banded Ranges + 24m Decay Bayesian"]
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
| [Dual-Pillar Scoring](Dual-Pillar-Scoring) | Past-year verified economic activity (`Revenue + Fundraised Amount + Costs`, `$`) and 7-criteria Bayesian World Impact Karma |
| [Ascendus MCP](Ascendus-MCP) | Dual-spec `2026-07-28` (`server/discover`) and `2025-06-18` (`initialize`), stdio, and OIDC registry |

## 📊 KPIs & Architecture

| Layer | Measure | Guard |
| --- | --- | --- |
| Verified Directory (`data/`) | `115` Colorado honoree companies (published, unranked, and A to Z across `7` locked regions plus `elsewhere`) | First-party HTTPS URLs and SEC Form D commercial records only; zero mailboxes or private financials |
| Single Live Host | `coloradostartups.org` (`coloradostartups-site` Worker + `coloradostartups` D1) | `startup-leaderboard` serves as the canonical data source; `worker/` stays a reusable reference template |
| Engine Pin (`product.lock`) | Pinned to `Colorado-Startups/leaderbeard` (`546205d`; bump queued to `2096ad5`) | Automated weekly bump check via `.github/workflows/bump.yml` |
| Community Config (`leaderboard.config.yaml`) | `startups` topic, `Ascendus` keeper, March intake, April reveal | `90`-day raw purge, `C = 3.0`, `m = 10`, `24`-month decay, `top-public` |
| Edge Runtime (`worker/`) | `100%` strict Node `24` TypeScript + Cloudflare D1 (`0001_init.sql`, `0002_proof_rank_and_rubric.sql`) | Salted SHA-256 `rater_hash`, Turnstile fail-closed, 90d `proof_submissions` purge |
| Named MCP (`mcp/`) | `https://coloradostartups.org/mcp/ascendus` (`io.github.Colorado-Startups/ascendus`) | Dual-spec `2026-07-28` + `2025-06-18`, offline `mcp/stdio-server.ts` |

## 🎯 Board & Open Trackers

| State | Item | Link |
| --- | --- | --- |
| Board `#22` | Startup Leaderboard Project Board (ordered `Next` -> `Done`) | [Project `#22`](https://github.com/orgs/Colorado-Startups/projects/22) |
| `Next` (`P0`) | `1.` Startup Leaderboard repo hygiene, `product.lock` bump (`2096ad5`), and automated `wiki.yml` mirror | [Project `#22`](https://github.com/orgs/Colorado-Startups/projects/22) |
| `Next` (`P0`) | `2.` Single source of truth: sync `coloradostartups.org/leaderboard/` from `startup-leaderboard` feed | [Project `#22`](https://github.com/orgs/Colorado-Startups/projects/22) |
| `Next` (`P0`) | `3.` Live Chrome DevTools QA, `#rate-karma` anchor parity, and fail-closed Turnstile check | [Project `#22`](https://github.com/orgs/Colorado-Startups/projects/22) |
| `Next` (`P1`) | `4.` March -> April 2027 private local D1 verification script and `90`-day purge runbook | [Project `#22`](https://github.com/orgs/Colorado-Startups/projects/22) |
| `Next` (`P1`) | `5.` Honoree Kit and Fan Favorites rating outreach pack for `115` listed Colorado startups | [Project `#22`](https://github.com/orgs/Colorado-Startups/projects/22) |
| `Next` (`P1`) | `#6` Run March 2027 verified past-year economic activity intake -> April reveal | [Issue `#6`](https://github.com/Colorado-Startups/startup-leaderboard/issues/6) |
| `Next` (`P2`) | `#7` Publish Bayesian 7-criteria Startup Karma (`N >= 5` quorum, `m = 10`, `C = 3.0`) | [Issue `#7`](https://github.com/Colorado-Startups/startup-leaderboard/issues/7) |
| `Done` | `PR #27` (`therma-caldera` + `helios-mesa`), `Track 12B` (`PR #24`, `73/115` street pins), `S7a`/`S7b` (`PR #14`), `CLAUDE.md` (`#23`), `#22`, `#26`, `#29` | [Closed Issues](https://github.com/Colorado-Startups/startup-leaderboard/issues?q=is%3Aissue+is%3Aclosed) |
| Engine | Upstream engine & Claude Directory consolidated on `Colorado-Startups/leaderbeard` | [Leaderbeard Wiki](https://github.com/Colorado-Startups/leaderbeard/wiki) |
