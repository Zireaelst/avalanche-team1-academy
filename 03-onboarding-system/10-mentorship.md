[⬅ Onboarding system](README.md)

---

## 10. Mentorship — the multiplier

Mentorship is where retention is won. But ad-hoc "find a mentor" channels don't work. Structure it.

```mermaid
flowchart LR
    subgraph Supply
      M1["Past hackathon winners"]
      M2["Funded founders"]
      M3["Core contributors"]
    end
    subgraph Matching
      MM["Skill + timezone +<br/>goal matching"]
    end
    subgraph Demand
      D1["Contributor-tier<br/>builders"]
      D2["Hackathon teams"]
      D3["Grant applicants"]
    end
    M1 --> MM
    M2 --> MM
    M3 --> MM
    MM --> D1
    MM --> D2
    MM --> D3
    D1 -. "becomes mentor<br/>at Core tier" .-> M1

    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    class M1,M2,M3,MM,D1,D2,D3 n
```

**Design principles:**

- **Pay mentors.** Unpaid mentorship burns out and dies. Mentor hours are logged on-chain and paid (a retention mechanism for stage-7 leaders and a quality signal). This closes the flywheel: yesterday's mentee, at Core tier, is paid to mentor today's newcomer.
- **Match on goal, not just skill.** A grant applicant needs a funded founder; a first-time contributor needs a patient reviewer. Different demands, different supply.
- **Cohort mentors, not just 1:1.** One mentor per 90-day cohort scales better than pure 1:1 and builds peer bonds.

---

[⬅ §9 · Open-source contribution engine](09-open-source-engine.md) · [⬆ Onboarding system](README.md) · [§11 · Certification ➡](11-certification.md)
