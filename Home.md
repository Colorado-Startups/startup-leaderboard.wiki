# 🚀 Startup Leaderboard Wiki (`Ascendus`)

```mermaid
flowchart LR
  M["March Private D1 Intake\n3-Yr Revenue & Funding\nEmail-Verified Fan Ratings"] -->|"Paul Verifies"| A["April Public Reveal\nVerified Ranges + Bayesian Fan Favs"]
  A --> P["90-Day Worker Purge\nRaw Financials Deleted"]
  A --> W["coloradostartups.org/leaderboard/"]
  A --> K["Ascendus MCP\n/mcp/ascendus"]
  classDef priv fill:#FEF2F2,stroke:#DC2626,color:#7F1D1D
  classDef pub fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef mcp fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  class M,P priv
  class A,W pub
  class K mcp
```

## 📊 KPIs & Tracks

| Track | Measure | Guard |
| --- | --- | --- |
| Verified Revenue Growth | 3-year customer revenue growth % | Private D1 intake, verified ranges published, 90-day raw purge |
| Verified Funding Growth | 3-year funding growth % | Same D1 wall and 90-day purge |
| Fan Favorites | 7 weighted criteria (`1` to `5`, Bayesian `m = 10`) | Email-verified raters, salted hashes |
| Web hub | `https://coloradostartups.org/leaderboard/` | Future-tense copy until April `verified` edition lands |
| Named MCP | `https://coloradostartups.org/mcp/ascendus` | `READ_ONLY` keyless Streamable HTTP |
| Discovery | `https://coloradostartups.org/mcp/ascendus/server-card` | `/.well-known/ai-catalog.json` (`0.9`) |

## 🤖 Ascendus MCP (`READ_ONLY`)

| Tool | Purpose |
| --- | --- |
| `search_startups` | Search honoree companies by words, sector, and region |
| `top_growth` | Current honest status of the April verified growth edition |
| `fan_favorites` | Qualified Bayesian Fan Favorites or collecting status |
| `startup_profile` | Public record for one company by id |
| `sector_stats` | Honoree counts by sector and HQ city |

## 🎯 Board & Open Trackers

| State | Item | Link |
| --- | --- | --- |
| Board `#22` | Startup Leaderboard Project Board | https://github.com/orgs/Colorado-Startups/projects/22 |
| `Done` | `#1` Dataset + rubric + Ascendus MCP · `PR #4` 6-region sync · `#5` Visual Wiki | https://github.com/Colorado-Startups/startup-leaderboard/issues/1 |
| `Next` | `#6` March 2027 intake · `#7` Bayesian Fan Favorites · `PR #3` | https://github.com/Colorado-Startups/startup-leaderboard/issues |

## 🔄 2026-12-10 Master Plan Sync

| Surface | State | Trackers |
| --- | --- | --- |
| Live Hub Integration | Tab #1 (`Startups`) on `coloradostartups.org` nav (`website#234`, `ce462ef`); counts feed live Region Games rankings. | [`Project #22`](https://github.com/orgs/Colorado-Startups/projects/22) · [Issues](https://github.com/Colorado-Startups/startup-leaderboard/issues) |
| Community Integration | Connected with open-source [`Colorado-Startups/communitas`](https://github.com/Colorado-Startups/communitas) | [`Project #30`](https://github.com/orgs/Colorado-Startups/projects/30) |
