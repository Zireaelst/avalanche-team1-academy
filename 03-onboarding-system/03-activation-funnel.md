[⬅ Onboarding system](README.md)

---

## 3. The activation funnel (and the numbers we hold ourselves to)

Think of the journey as a funnel with explicit target conversion rates. If you can't see the funnel, you can't fix it.

```mermaid
flowchart TD
    V["Portal visitors / Discord joins<br/>100%"] --> Q["Ran quickstart<br/>40%"]
    Q --> FB["First contract deployed<br/>25%"]
    FB --> L1["Launched an L1 + ICM msg<br/>12%"]
    L1 --> PR["First merged PR<br/>7%"]
    PR --> HK["Hackathon submission<br/>4%"]
    HK --> GR["Grant / incubator<br/>1.5%"]
    GR --> LD["Ecosystem leader<br/>0.4%"]

    classDef top fill:#262B36,stroke:#E84142,color:#fff
    classDef mid fill:#1E222B,stroke:#E8A33D,color:#fff
    classDef bot fill:#E84142,stroke:#B4302F,color:#fff
    class V,Q top
    class FB,L1,PR mid
    class HK,GR,LD bot
```

These percentages are **opinionated targets**, not industry averages (most chains never measure past "Discord joins"). The two conversions we obsess over:

- **Quickstart → L1+ICM (40%→12%).** This is the "differentiated activation" moment. A developer who has done this is 5× more likely to reach a hackathon. Everything in the 30-day roadmap serves this number.
- **Hackathon → Grant (4%→1.5%).** This is where talent leaks to other ecosystems. The funding ladder (Section 13) exists to plug it.

> **⚠️ Anti-pattern — "Top-of-funnel worship."** Chains pour budget into awareness (sponsored threads, giveaways) and celebrate follower counts. It inflates stage 1 and does nothing for stages 3–7. **Better:** cap awareness spend and reallocate to *mid-funnel* — PR-review SLAs, mentor hours, grant-feedback loops. Moving 7%→10% at the PR stage is worth more than doubling Twitter impressions.

---

[⬅ §2 · Developer journey map](02-developer-journey-map.md) · [⬆ Onboarding system](README.md) · [§4 · 30/60/90-day roadmap ➡](04-30-60-90-day-roadmap.md)
