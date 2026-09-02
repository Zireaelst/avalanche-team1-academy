[⬅ Onboarding system](README.md)

---

## 16. KPIs & success metrics

Measure the funnel, the cohorts, and the flywheel — not vanity. One North Star, a funnel dashboard, cohort retention curves, and flywheel health.

### 16.1 North Star

> **North Star Metric: Monthly Active Verified Builders (MAVB)** — unique developers who did a *verifiable on-chain or merged-PR action* in the last 30 days.

Why this and not "Discord members" or "signups": MAVB is impossible to fake (it's on-chain/GitHub-verified), it captures the whole funnel (a leader mentoring and a newcomer deploying both count), and it moves only when the system actually produces building. Everything else is a diagnostic for *why* MAVB moved.

### 16.2 Funnel KPIs (the diagnostics)

| Stage | KPI | Target | Health signal |
|---|---|---|---|
| Awareness | Quickstart-start rate | 40% of visitors | Router clarity |
| First Build | **Differentiated activation** = % who launch L1 + ICM | 12% | The key leading indicator |
| Open Source | Time-to-first-merged-PR | < 14 days | PR SLA working |
| Open Source | PR review latency | < 48h (P0) | Maintainer capacity |
| Hackathon | Submissions per cohort | ≥ 30% of cohort | Prep + team formation |
| Grants | Hackathon→grant conversion | ≥ 35% of finalists | Funding ladder plumbing |
| Grants | Grant-feedback turnaround | < 10 days, 100% get a reason | Anti-silence promise |
| Leader | Mentors active / month | grows QoQ | Flywheel closing |

### 16.3 Retention (cohort curves, not snapshots)

Track each 90-day cohort's *active-builder %* at D30 / D90 / D180 / D365. A snapshot MAU hides churn; cohort curves expose it.

| Cohort checkpoint | Target still-active | What it proves |
|---|---|---|
| D30 | 60% | Onboarding didn't lose them in Valley 1 |
| D90 | 40% | Completed the roadmap, reached grant-ready |
| D180 | 25% | Survived post-hackathon Valley 2 |
| D365 | 15% | Real long-term builders; flywheel fuel |

**15% at one year is the number that matters.** If a 100-person cohort yields 15 durable builders and 2–3 leaders, the flywheel compounds. Most ecosystems retain <3% at one year because they never build stages 5–7.

### 16.4 Flywheel health

```mermaid
flowchart LR
    NEW["New builders<br/>in"] --> ACT["Activated<br/>MAVB"]
    ACT --> FUND["Funded<br/>builders"]
    FUND --> LEAD["Leaders /<br/>mentors"]
    LEAD -->|"each onboards<br/>≥ 3 new"| NEW

    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    classDef win fill:#E84142,stroke:#B4302F,color:#fff
    class NEW,ACT,FUND n
    class LEAD win
```

**Flywheel coefficient = new builders referred/onboarded per leader per year.** If > 3, the ecosystem grows organically and DevRel spend compounds instead of treadmilling. This is the ultimate measure of whether the *system* — not just the marketing — is working.

> **⚠️ Anti-pattern — "Vanity dashboards."** Discord size, Twitter followers, webinar registrations, total signups — all uncorrelated with building. **Better:** MAVB + cohort retention curves + flywheel coefficient. If a metric can be inflated by a giveaway, it's banned from the exec dashboard.

---

[⬅ §15 · Retention](15-retention.md) · [⬆ Onboarding system](README.md) · [§17 · Opinionated summary ➡](17-opinionated-summary.md)
