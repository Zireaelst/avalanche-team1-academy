[⬅ Onboarding system](README.md)

---

## 15. Retention — surviving the valleys

Acquisition is easy; retention is the whole game. Three predictable valleys, and the counter-move for each.

```mermaid
flowchart TD
    J["Joined + excited"] --> V1{"Valley 1:<br/>post-first-build<br/>slump (week 3-4)"}
    V1 -->|counter| C1["Cohort peers +<br/>the ICM 'wow' +<br/>next quest unlocked"]
    C1 --> V2{"Valley 2:<br/>post-hackathon<br/>crash (didn't win)"}
    V2 -->|counter| C2["Retro9000 for the work<br/>+ mentor debrief +<br/>OSS re-loop"]
    C2 --> V3{"Valley 3:<br/>the grind<br/>(months 4-9)"}
    V3 -->|counter| C3["Funding ladder +<br/>founder circle +<br/>paid mentor role"]
    C3 --> STAY["Long-term builder<br/>+ leader"]

    classDef v fill:#E8A33D,stroke:#B4302F,color:#000
    classDef c fill:#1E222B,stroke:#E84142,color:#fff
    classDef win fill:#E84142,stroke:#B4302F,color:#fff
    class V1,V2,V3 v
    class C1,C2,C3,J c
    class STAY win
```

- **Valley 1 (the slump after the first thrill):** counter with the next quest already unlocked and a cohort that's still going. The dependency graph exists partly so there's *always a visible next step*.
- **Valley 2 (losing a hackathon):** the single biggest talent leak in crypto. Counter by paying for the *work* via Retro9000 regardless of winning, plus a mentor debrief that reframes the loss and loops them back to OSS. Nobody who shipped should leave empty-handed.
- **Valley 3 (the long grind before traction):** counter with the funding ladder and, crucially, *economic reasons to stay* — paid mentorship, maintainer stipends, revenue-share on referrals. At this stage identity and income keep people, not tutorials.

> **⚠️ Anti-pattern — "Onboard and abandon."** Most programs pour everything into acquisition and nothing into the valleys, so they re-acquire the same churned developers forever. **Better:** budget explicitly for retention — Retro9000-for-losers, paid mentor roles, and a founder circle. Retention spend has a higher ROI than acquisition spend after month 1.

---

[⬅ §14 · Yearly DevRel calendar](14-yearly-devrel-calendar.md) · [⬆ Onboarding system](README.md) · [§16 · KPIs & success metrics ➡](16-kpis-and-metrics.md)
