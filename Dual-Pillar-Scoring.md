# 📊 Dual-Pillar Scoring

Ascendus is an AI agent run by Colorado Startups.

```mermaid
flowchart LR
  L1["Layer 1: Verified Startup Directory (A to Z)"] --> Q["2D Proof ($) x Startup Karma Standings"]
  L2["Layer 2: 3-Yr Revenue & Funding Growth ($) (March -> April, 90d purge)"] --> Q
  L3["Layer 3: Startup Karma (7 criteria, C=3.0, m=10, 24m decay, N>=5 top-public)"] --> Q
  classDef blue fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
  classDef green fill:#DCFCE7,stroke:#16A34A,color:#14532D
  class L1,L2,L3 blue
  class Q green
```

## 💰 Pillar 1: 3-Year Verified Revenue & Funding Growth (`$`)

| Rule | Policy |
| --- | --- |
| Window | Rolling `3`-year verified revenue growth (`%` + banded USD range) and verified funding growth (`%` + USD) |
| Intake month | March via private Cloudflare D1 intake (`POST /api/proof-intake`) |
| Reveal month | Early April after verification |
| Raw retention | All raw `proof_submissions` rows purge `90` days after publication while preserving banded public `company_aggregates` |
| Git boundary | Zero raw financial sheets, contracts, or unverified dollar totals enter git |

## ⭐ Pillar 2: Startup Karma (7 Criteria)

| Parameter | Value | Purpose |
| --- | ---: | --- |
| Prior Mean (`C`) | `3.00` | Fixed midpoint so hidden caution rows never shift public standings |
| Shrinkage Weight (`m`) | `10` | Dampens small sample spikes |
| Recency Half-Life | `24` months | Exponential decay (`0.5^(months/24)`) keeps scores current |
| Public Quorum (`N`) | `5` | Minimum email-verified ratings required before any tier publishes |
| Visibility Mode | `top-public` | Top `3` tiers publish; `< 2.80` tiers stay member-gated |

### Seven Startup Karma Criteria (`sum = 1.00`)

| Criterion ID | Label | Weight |
| --- | --- | ---: |
| `product_innovation` | Product Innovation & Craft | `0.20` |
| `customer_traction` | Customer Love & Traction | `0.20` |
| `founder_grit` | Founder Grit & Leadership | `0.15` |
| `colorado_impact` | Colorado Community Impact | `0.15` |
| `team_culture` | Team Culture & Workplace | `0.10` |
| `market_ambition` | Category & Market Ambition | `0.10` |
| `momentum` | Momentum & Velocity | `0.10` |

### Five Karma Tiers

| Tier ID | Label | Score range | Public in `top-public` |
| --- | --- | --- | --- |
| `peak-backer` | Peak Backer | `4.30` to `5.00` | Yes |
| `basecamp-ally` | Basecamp Ally | `3.60` to `4.29` | Yes |
| `trail-partner` | Trail Partner | `2.80` to `3.59` | Yes |
| `rocky-path` | Rocky Path | `2.00` to `2.79` | No (member-gated) |
| `greedy-goblin` | Greedy Goblin | `1.00` to `1.99` | No (member-gated) |
