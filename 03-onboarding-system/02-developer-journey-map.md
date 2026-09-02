[⬅ Onboarding system](README.md)

---

## 2. The Developer Journey Map

Seven stages, from stranger to ecosystem leader. This is the backbone of the whole system — every program exists to move a developer from one box to the next.

```mermaid
flowchart LR
    A["1 · AWARENESS<br/>hears about<br/>Avalanche"]
    B["2 · FIRST BUILD<br/>deploys first<br/>contract + L1"]
    C["3 · OPEN SOURCE<br/>first merged PR<br/>to an ecosystem repo"]
    D["4 · HACKATHON<br/>ships a project<br/>on a team"]
    E["5 · GRANTS<br/>funded to keep<br/>building"]
    F["6 · STARTUP<br/>incubated,<br/>real users"]
    G["7 · ECOSYSTEM LEADER<br/>mentors, maintains,<br/>onboards others"]

    A --> B --> C --> D --> E --> F --> G
    G -. "onboards" .-> A
    C -. "some skip to" .-> D
    D -. "not funded?<br/>re-loop" .-> C

    classDef s fill:#1E222B,stroke:#E84142,color:#fff
    classDef win fill:#E84142,stroke:#B4302F,color:#fff
    class A,B,C,D,E s
    class F,G win
```

**The flywheel is the whole point:** a leader at stage 7 loops back and creates awareness at stage 1. If we build stages 1–4 but neglect 5–7, we run a leaky bucket forever. Most programs over-invest in Awareness and First Build and starve the Grants→Leader end. *We invert that.*

### 2.1 Emotional journey (where we lose people)

The stages above are what a developer *does*. This is how they *feel* — and feelings are where drop-off happens. Score 1 (frustrated) to 5 (thrilled).

```mermaid
journey
    title Developer emotional journey — and the cliffs
    section Awareness
      Sees a slick demo: 4: Dev
      Hits fragmented docs: 2: Dev
    section First Build
      Deploys to Fuji fast: 5: Dev
      Tries to launch an L1: 2: Dev
      Relayer wont deliver: 1: Dev
    section Open Source
      Finds a good-first-issue: 4: Dev
      PR review is slow: 2: Dev
      First PR merged: 5: Dev
    section Hackathon
      Team forms: 4: Dev
      Demo breaks on stage: 2: Dev
      Wins a prize: 5: Dev
    section Grants
      Applies for a grant: 3: Dev
      Silence for weeks: 1: Dev
      Gets funded: 5: Dev
```

**The three cliffs** (score ≤ 2) are exactly where to concentrate resources: **(a) the L1 / relayer wall** during First Build, **(b) slow PR review** during Open Source, and **(c) grant-application silence** during Grants. Sections 4, 8, and 13 are engineered specifically to fill these three cliffs.

### 2.2 Stage-by-stage operating table

| Stage | Entry trigger | Definition of "activated here" | Primary program | Time to reach | We lose them if… |
|---|---|---|---|---|---|
| 1 Awareness | Saw a talk / demo / thread | Joined Discord + ran quickstart | Live "Build With Me" streams, hackathon marketing | Day 0 | Docs feel fragmented; no obvious "start here" |
| 2 First Build | Ran quickstart | Deployed a contract **and** launched a Fuji L1 with 1 ICM message | 30-day roadmap + Quest track 1 | Days 1–30 | The L1/relayer cliff; no live help |
| 3 Open Source | Finished first build | First PR merged into an ecosystem repo | Curated good-first-issues + PR SLA | Days 20–60 | Review latency; issues too hard/undocumented |
| 4 Hackathon | Has shipped ≥2 things | Submitted a team project | Hackathon-prep cohort + starter kits | Days 45–120 | Solo, unscoped, demo fails |
| 5 Grants | Won/placed or shipped notable OSS | Received Retro9000 / InfraBuidl / Codebase funding | Funding ladder + application clinics | Months 3–8 | Application black-box, no feedback |
| 6 Startup | Funded + users | In an incubator with traction | Codebase incubator, Innovation House | Months 6–18 | No GTM/fundraising support |
| 7 Leader | Sustained building | Mentors, maintains a repo, speaks | Maintainer stipends, mentor corps | Year 1+ | No recognition, no economic reason to stay |

---

[⬅ §1 · Philosophy](01-philosophy.md) · [⬆ Onboarding system](README.md) · [§3 · Activation funnel ➡](03-activation-funnel.md)
