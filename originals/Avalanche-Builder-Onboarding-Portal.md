# The Avalanche Builder Onboarding System

### A world-class developer activation & retention blueprint — designed to be dropped straight into Notion, GitBook, or a Builder Portal

> **What this is:** not a curriculum, and not a workshop calendar. It's the *operating system* for turning a developer who has never heard of Avalanche into an open-source contributor, hackathon winner, grant recipient, founder, and eventually an ecosystem leader who onboards the next cohort. Every section is built as a portal page. Every diagram is Mermaid and renders natively in Notion/GitBook/GitHub.

> **How to read it:** the document is opinionated on purpose. Where a conventional DevRel practice is weak, it's called out in an **⚠️ Anti-pattern** box with a better alternative. Prioritize the bolded principles over the volume of tactics.

---

## 0. The portal at a glance (information architecture)

This is the sitemap. Build the portal in this shape; every later section maps to one of these pages.

```mermaid
flowchart TD
    Home["🏔️ Builder Portal Home"]
    Home --> Start["Start Here<br/>60-second router"]
    Home --> Paths["Learning Paths"]
    Home --> Quests["Builder Quests<br/>+ XP system"]
    Home --> OSS["Open Source Hub"]
    Home --> Events["Events & Calendar"]
    Home --> Grants["Funding Ladder"]
    Home --> Mentor["Mentorship"]
    Home --> Certs["Certifications"]
    Home --> Dash["My Builder Dashboard"]

    Paths --> P1["By audience:<br/>student · AI eng · Solidity<br/>backend · enterprise"]
    Quests --> Q1["Quest tracks tied<br/>to real repos"]
    OSS --> O1["Good-first-issues<br/>curated + labeled"]
    Grants --> G1["Quest → Hackathon →<br/>Codebase → Retro9000"]
    Dash --> D1["On-chain badges +<br/>streak + next action"]

    classDef hub fill:#E84142,stroke:#B4302F,color:#fff
    classDef page fill:#1E222B,stroke:#E84142,color:#fff
    class Home hub
    class Start,Paths,Quests,OSS,Events,Grants,Mentor,Certs,Dash page
```

**The single design rule that governs everything below:** *every page must end in a committable action.* No page is allowed to be "read-only." A developer should never finish a portal page without having deployed something, opened a PR, claimed a quest, or booked a session. Reading without shipping is where onboarding dies.

---

## 1. Philosophy — what we believe, and what we refuse to do

Six principles. They are the constitution; the rest of the document is legislation.

1. **Activation > enrollment.** The metric that matters is *"deployed a contract that another human/agent used,"* not "signed up" or "watched a video." We optimize the entire funnel toward a developer's first *meaningful on-chain action*, then their first *contribution to someone else's code*.
2. **Teach the differentiated thing first.** Anyone can learn Solidity anywhere. We front-load what only Avalanche does — sovereign L1s + Interchain Messaging + eERC — because that's what creates switching costs and identity ("I'm an Avalanche builder," not "I know Solidity").
3. **Projects, not modules.** Knowledge that isn't immediately spent building is forgotten by Monday. Every learning unit is a shippable artifact.
4. **The community is the curriculum.** Past winners mentor; contributors review PRs; builders demo to builders. Content scales linearly, community scales exponentially.
5. **Proof-of-work, on-chain.** Badges, certifications, and reputation are minted on Avalanche (naturally — we should dogfood eERC/ERC-8004-style identity). A resume that lives on-chain is a retention mechanism.
6. **Fewer, deeper touchpoints.** One great cohort beats ten webinars. We measure quality of activation, not quantity of impressions.

> **⚠️ Anti-pattern — "The webinar treadmill."** Most chains run a relentless calendar of one-off webinars and measure success by registrations. Registrations are a vanity metric: attendance is ~30–40%, retention near zero, and nobody ships. **Better:** replace 80% of webinars with *cohort-based build sprints* that have a start date, a Discord cohort, a demo day, and an on-chain completion badge. Scarcity + accountability + peer pressure = completion.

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

## 4. The 30 / 60 / 90-day onboarding roadmap

The core promise: **in 90 days, a motivated developer goes from zero to grant-ready.** This is the flagship program a new builder is routed into on day 0.

```mermaid
timeline
    title 30/60/90 — Zero to grant-ready
    section Days 0-30 · FOUNDATION
      Week 1 : Wallet, Fuji, deploy + verify first contract : Join Discord cohort, claim Quest 1
      Week 2 : Solidity fast-track OR skip if experienced : Deploy an ERC-20 + NFT
      Week 3 : Launch a local L1 with Avalanche-CLI : Understand C-Chain vs L1
      Week 4 : Send first ICM message across two L1s : Badge - Multi-Chain Initiate
    section Days 31-60 · CONTRIBUTION
      Week 5 : ICTT token transfer, debug a stuck transfer : Pick a good-first-issue
      Week 6 : Open first PR to an ecosystem repo : Mentor pairing begins
      Week 7 : eERC confidential transfer OR agent-with-wallet : Choose specialization
      Week 8 : Ship a portfolio project on testnet : Badge - Contributor
    section Days 61-90 · CREATION
      Week 9 : Form or join a hackathon team : Scope a project ruthlessly
      Week 10 : Build the hackathon MVP : Pattern-library reuse
      Week 11 : Demo-day dry run + pitch craft : Grant-application clinic
      Week 12 : Submit hackathon + submit grant application : Badge - Builder, grant-ready
```

**Design choices worth defending:**

- **ICM appears in week 4, not month 3.** Conventional curricula bury cross-chain "for advanced learners." That's backwards — it's the differentiator and it's the emotional peak (first successful cross-chain message = a "wow" that creates identity). Front-load the wow.
- **Open source starts in week 5, before the hackathon.** Contributing to an existing repo teaches reading real code and working with maintainers — the exact skills a hackathon and a startup need. Most programs skip OSS entirely; we make it the bridge.
- **The grant application is homework in week 12, not a someday-maybe.** We remove the black box by making "apply" a scheduled, mentored step of onboarding itself.

> **⚠️ Anti-pattern — "Self-paced forever."** Pure self-paced courses have <10% completion. **Better:** the 90-day roadmap runs as *dated cohorts* (a new one every 4–6 weeks) with a shared Discord channel, weekly check-ins, and a demo-day finish line. Self-paced content still exists as reference, but progression is cohort-driven. Completion jumps from ~10% to 40–60% with the exact same content.

---

## 5. Learning dependency graph

What must be learned before what. This is the prerequisite DAG the portal uses to unlock content and to stop developers from face-planting into ICM before they can deploy a contract.

```mermaid
flowchart TD
    W["Wallets + testnet + gas<br/>mental model"] --> SOL["Solidity basics<br/>ERC-20 / ERC-721"]
    W --> CHAIN["C-Chain vs X/P<br/>+ what an L1 is"]
    SOL --> DAPP["dApp + frontend<br/>ethers/viem"]
    CHAIN --> L1["Launch an L1<br/>Avalanche-CLI + Subnet-EVM"]
    L1 --> VMGR["Validator mgr<br/>PoA / PoS · ACP-99"]
    L1 --> ICM["Interchain Messaging<br/>Teleporter / AWM"]
    ICM --> ICTT["Interchain Token<br/>Transfer"]
    ICM --> RELAY["Relayer ops<br/>+ incentives"]

    SOL --> EERC["eERC<br/>confidential tokens"]
    EERC --> ZK["ZK proofs client-side<br/>+ auditor keys"]

    DAPP --> AGENT["Agent + wallet<br/>x402 · session keys"]
    AGENT --> ERC8004["ERC-8004<br/>agent identity/reputation"]
    AGENT --> MCP["MCP server<br/>for Avalanche"]

    ICTT --> DEFI["Cross-L1 DeFi"]
    EERC --> RWA["RWA + Evergreen<br/>permissioned L1s"]
    VMGR --> RWA
    RELAY --> INFRA["Infra / indexing<br/>node ops"]

    classDef core fill:#E84142,stroke:#B4302F,color:#fff
    classDef mid fill:#1E222B,stroke:#E84142,color:#fff
    classDef spec fill:#262B36,stroke:#E8A33D,color:#fff
    class W,SOL,CHAIN,L1,ICM core
    class DAPP,VMGR,ICTT,RELAY,EERC mid
    class ZK,AGENT,ERC8004,MCP,DEFI,RWA,INFRA spec
```

**Reading the graph:** the red spine (Wallets → Solidity/Chain-model → L1 → ICM) is the *mandatory trunk* everyone completes. Everything else is a branch you take based on your audience/goal. Note two deliberate shortcuts: **AI engineers can reach "Agent + wallet" via the dApp branch without mastering L1 internals first** (we don't gate the AI crowd behind validator management), and **eERC only needs Solidity basics**, so privacy is reachable early.

---

## 6. Content matrix — audience × path

Five audiences arrive with different starting points and goals. Routing them to the same "Blockchain 101" is the fastest way to bore the experienced and drown the beginners. This matrix is the router.

| Audience | Skip | Start at | Core path (weeks) | Specialization | First win we aim for | Grant target |
|---|---|---|---|---|---|---|
| **Students / new devs** | nothing | Wallets + Solidity | Full 30-day trunk → OSS | Pick after week 7 | Deploy + first PR | Retro9000 small |
| **AI / ML engineers** | Solidity depth | dApp + wallet mental model | Trunk-lite → **Agent + wallet** fast | Agent Engineer (x402, ERC-8004, MCP) | Agent that pays via x402 | Hackathon → Codebase |
| **Solidity / EVM devs** | Solidity, wallets | **L1 + ICM directly** | 2-week accelerator | L1 Architect / DeFi | Cross-L1 app | InfraBuidl / Retro9000 |
| **Backend / infra engineers** | Solidity depth | C-Chain model + CLI | Trunk → **Relayer/Infra** | Infrastructure Engineer | Running L1 + relayer | InfraBuidl |
| **Enterprises / institutions** | consumer DeFi | Evergreen + permissioning | Guided pilot track | Enterprise (RWA + eERC) | Permissioned confidential token | Direct BD / AvaCloud |

```mermaid
flowchart TD
    Q{"What's your background?"}
    Q -->|"Student / new"| S["Full trunk<br/>30-day cohort"]
    Q -->|"AI / ML"| AI["Trunk-lite →<br/>Agent Engineer"]
    Q -->|"Solidity / EVM"| SOL["2-wk L1+ICM<br/>accelerator"]
    Q -->|"Backend / infra"| BE["Trunk →<br/>Infra Engineer"]
    Q -->|"Enterprise"| ENT["Guided pilot →<br/>RWA + eERC"]

    S --> G{"Goal?"}
    AI --> G
    SOL --> G
    BE --> G
    G -->|"Job / bounties"| J["OSS + certification"]
    G -->|"Build a product"| P["Hackathon → grant → Codebase"]
    G -->|"Contribute"| C["Maintainer track"]
    ENT --> BD["Solutions team + AvaCloud"]

    classDef q fill:#E84142,stroke:#B4302F,color:#fff
    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    class Q,G q
    class S,AI,SOL,BE,ENT,J,P,C,BD n
```

**The 60-second router** on the portal home is literally this decision tree, rendered as five buttons. A developer answers two questions and lands on a personalized path. **No one sees a generic syllabus.**

> **⚠️ Anti-pattern — "One curriculum for all."** A single linear course insults the Solidity veteran and loses the student. **Better:** the router above. Same underlying content library, five entry points, aggressive "skip if you know this" checkpoints with a 3-question challenge to test out.

---

## 7. Project-based education & the Builder Quest system

Every learning unit is a **quest**: a small, real, verifiable build. Quests are chained into tracks, award XP, and mint an on-chain badge on completion. This replaces "lessons."

### 7.1 Quest anatomy

```mermaid
flowchart LR
    START["Quest brief<br/>real repo + goal"] --> DO["Build it<br/>starter kit provided"]
    DO --> VERIFY["Auto-verify<br/>on-chain check or test"]
    VERIFY -->|"pass"| XP["Award XP +<br/>mint badge"]
    VERIFY -->|"fail"| HINT["Hint + office-hours link"]
    HINT --> DO
    XP --> NEXT["Unlock next quest"]

    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    classDef win fill:#E84142,stroke:#B4302F,color:#fff
    class START,DO,VERIFY,HINT,NEXT n
    class XP win
```

**The critical feature: automated on-chain verification.** A quest isn't "mark complete" — the portal checks the chain (did you deploy the contract? did the ICM message land? did the agent make a payment?). This makes badges *earned*, not claimed, which makes them worth something.

### 7.2 Sample quest ladder (First-Build track)

| # | Quest | What you actually build | Verify | XP | Badge |
|---|---|---|---|---|---|
| 1 | Hello Avalanche | Deploy + verify a contract on Fuji | Contract exists on Snowtrace | 50 | Initiate |
| 2 | Mint something | ERC-20 or ERC-721 with a frontend | Token transfer observed | 75 | Token Smith |
| 3 | Your own chain | Launch a Fuji L1 via CLI | L1 is validating | 150 | Chain Founder |
| 4 | First message | Send an ICM message L1→C-Chain | Message received on dest | 200 | Multi-Chain Initiate |
| 5 | Move value | ICTT transfer + debug a stuck one | Remote mint observed | 200 | Bridge Builder |
| 6 | Go confidential *(branch)* | eERC transfer + auditor reveal | Encrypted transfer + disclosure | 250 | Privacy Adept |
| 6 | Give an agent money *(branch)* | x402 pay-per-call agent | Agent completes a paid call | 250 | Agent Wrangler |
| 7 | Contribute | Merge a PR to an ecosystem repo | PR merged | 300 | Contributor |

Quests 6 fork by specialization — the ladder respects the dependency graph and the content matrix.

> **⚠️ Anti-pattern — "Tutorials that only reproduce a finished repo."** Copy-paste tutorials produce zero retention because the learner never makes a decision. **Better:** quests give a *goal and a broken/partial starter*, not a finished answer. The learner must make real choices; the auto-verifier is the safety net. Struggle-with-a-net is where learning sticks.

---

## 8. Gamification that isn't cringe

Gamification fails when points are meaningless. It works when the points are **reputation that follows you off-platform.** Our XP and badges are on-chain (dogfooding ERC-8004-style identity + eERC for private stats), so a builder's portal profile *is* a verifiable resume.

### 8.1 The progression system

```mermaid
flowchart LR
    T1["🥉 Initiate<br/>0-300 XP<br/>first builds"] --> T2["🥈 Contributor<br/>300-800 XP<br/>merged PRs"]
    T2 --> T3["🥇 Builder<br/>800-2000 XP<br/>hackathon + project"]
    T3 --> T4["💎 Core<br/>2000-5000 XP<br/>funded / maintainer"]
    T4 --> T5["🏔️ Ecosystem Leader<br/>5000+ XP<br/>mentors + speaks"]

    classDef t fill:#1E222B,stroke:#E84142,color:#fff
    classDef top fill:#E84142,stroke:#B4302F,color:#fff
    class T1,T2,T3 t
    class T4,T5 top
```

### 8.2 What XP unlocks (make tiers *matter*)

| Tier | XP | Unlocks (real, scarce, valuable) |
|---|---|---|
| 🥉 Initiate | 0–300 | Discord cohort, quest tracks, office hours |
| 🥈 Contributor | 300–800 | Bounty board access, mentor pairing, PR fast-lane review |
| 🥇 Builder | 800–2000 | Hackathon travel stipend priority, private founder Discord, grant clinic |
| 💎 Core | 2000–5000 | Direct line to Ava Labs eng, beta features, conference speaking slots, maintainer stipend eligibility |
| 🏔️ Leader | 5000+ | Mentor payouts, grant-review committee seat, event co-host, revenue-share on referred builders |

**The rule that keeps it honest:** XP is only awarded for **verifiable output** (deployed contracts, merged PRs, mentored hours, hackathon submissions). Never for attendance, tweets, or "engagement." The moment you award XP for likes, the whole system rots into a Discord-spam farm.

> **⚠️ Anti-pattern — "Points for engagement."** Loyalty-bot XP for messages and reactions trains people to spam, not build, and attracts airdrop farmers who evaporate. **Better:** XP exclusively for on-chain/GitHub-verifiable work. If it can't be proven by a contract, a merged PR, or a logged mentor session, it's worth zero.

### 8.3 Seasons & anti-farming

Run **seasons** (quarterly) so new builders can top a fresh leaderboard rather than facing an insurmountable OG wall. Keep a lifetime-reputation score (non-resettable, on-chain) *and* a seasonal score (competitive, resettable). Sybil resistance comes free from the on-chain verification: you can farm a leaderboard of tweets, but you can't farm 40 merged PRs.

---

## 9. Open-source contribution engine

Stage 3 (first merged PR) is the highest-leverage, most-neglected stage in every ecosystem. Here's the machine to fix it.

```mermaid
flowchart TD
    CUR["Maintainers curate<br/>good-first-issues<br/>weekly"] --> LAB["Label by:<br/>difficulty · skill · est. time"]
    LAB --> BOARD["Contribution board<br/>in portal"]
    BOARD --> CLAIM["Dev claims issue<br/>auto-assigned mentor"]
    CLAIM --> WIP["Works with<br/>starter context + tests"]
    WIP --> PR["Opens PR"]
    PR --> SLA{"Reviewed within<br/>48h SLA?"}
    SLA -->|yes| MERGE["Merge → XP →<br/>Contributor badge"]
    SLA -->|no| ESC["Auto-escalate<br/>to DevRel"]
    ESC --> PR
    MERGE --> BOUNTY["Bigger bounty<br/>issue unlocked"]

    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    classDef win fill:#E84142,stroke:#B4302F,color:#fff
    class CUR,LAB,BOARD,CLAIM,WIP,PR,ESC,BOUNTY n
    class MERGE win
```

**The two non-negotiables that make OSS onboarding actually work:**

1. **A 48-hour PR-review SLA.** The #1 killer of first-time contributors is a PR that sits ignored for two weeks. We treat review latency as a P0 metric with auto-escalation. (This directly fills emotional cliff **(b)** from Section 2.1.)
2. **Curation is a paid job, not a hope.** Someone is paid to keep 20–30 genuinely-good, well-scoped, documented first issues live across ecosystem repos at all times. "Go find something to contribute" is not a program.

> **⚠️ Anti-pattern — "Throw them at the GitHub org."** Telling newcomers to "just contribute" to a 200-repo org with stale issues and no response guarantees produces nothing but discouragement. **Better:** a curated, labeled, mentored, SLA-backed contribution board. Contribution is a *designed funnel*, not an open invitation.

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

## 11. Certification — a credential worth putting on a resume

Certifications are worthless if they certify attendance. Ours certify *demonstrated, verifiable competence*, are minted on-chain, and are recognized by ecosystem employers (we get partner companies to accept them in hiring).

| Certification | Requirement (all verifiable) | Assessment | On-chain credential |
|---|---|---|---|
| **Avalanche Developer** | Complete First-Build quest ladder (1–5) | Auto-verified builds + timed practical | Soulbound badge |
| **Interchain Engineer** | Ship a 2-L1 app with ICM + ICTT; pass a live debugging exam | Proctored practical build | Soulbound badge |
| **Privacy Engineer (eERC)** | Deploy confidential token + working auditor flow | Practical + code review | Soulbound badge |
| **Agent Engineer** | Autonomous agent: discover→pay(x402)→settle→reputation | Live marketplace demo | Soulbound badge |
| **L1 Architect** | Production-shaped L1: custom precompile + PoS manager + monitoring | Panel defense of design | Soulbound badge |

**Assessment is a practical build, always.** No multiple-choice quizzes. You prove an Interchain Engineer cert by cross-chain-messaging live under a time limit, not by answering "what is AWM?"

> **⚠️ Anti-pattern — "Watch-and-quiz certificates."** A cert you get for finishing videos and passing a quiz signals nothing to employers and everyone knows it. **Better:** proctored practical exams with on-chain proof-of-build, backed by an employer-recognition network so the credential has market value. Fewer certs, each one respected.

---

## 12. Community engagement model

Community is the compounding asset. But "join our Discord" is not a strategy. The model:

```mermaid
flowchart TD
    subgraph Rhythms["Recurring rhythms"]
      R1["Weekly: Build With Me stream"]
      R2["Weekly: Office hours x2"]
      R3["Biweekly: Ship-it demo Fridays"]
      R4["Monthly: Architecture review"]
      R5["Quarterly: Season reset + hackathon"]
    end
    subgraph Spaces["Spaces by tier"]
      S1["Public Discord — everyone"]
      S2["Builder lounge — Builder+"]
      S3["Founder circle — Core+"]
    end
    Rhythms --> Belonging["Identity + belonging"]
    Spaces --> Belonging
    Belonging --> Retention["Long-term retention"]

    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    classDef win fill:#E84142,stroke:#B4302F,color:#fff
    class R1,R2,R3,R4,R5,S1,S2,S3 n
    class Belonging,Retention win
```

- **Demo Fridays are sacred.** A biweekly ritual where anyone shows what they shipped, builders-to-builders. It creates accountability (you want something to show) and belonging (your peers cheer). This single ritual does more for retention than any content.
- **Tiered spaces create aspiration.** The Founder circle being visible-but-locked gives Builders a reason to climb. Status is a retention lever; use it deliberately.

---

## 13. The funding ladder — from quest to cap table

The grant "black box" is cliff (c). We replace it with a *visible ladder* where each rung has clear criteria and warm feedback.

```mermaid
flowchart LR
    Q["Quests + bounties<br/>$50-500<br/>instant, automated"] --> R["Retro9000<br/>retroactive grants<br/>ship first, get paid"]
    R --> I["InfraBuidl<br/>infra-focused grants"]
    Q --> H["Hackathon prizes<br/>$1k-25k"]
    H --> C["Codebase incubator<br/>$50k stipend + prize pool"]
    R --> C
    C --> BF["Blizzard Fund / VCs<br/>seed investment"]
    C --> IH["Innovation House<br/>deep incubation"]
    BF --> STARTUP["Funded startup<br/>real users"]

    classDef small fill:#1E222B,stroke:#E8A33D,color:#fff
    classDef big fill:#E84142,stroke:#B4302F,color:#fff
    class Q,R,I,H small
    class C,BF,IH,STARTUP big
```

| Rung | Amount | Criteria | Feedback promise |
|---|---|---|---|
| Quests & bounties | $50–500 | Auto-verified build | Instant |
| Retro9000 | Variable (large pool) | Measurable ecosystem impact, retroactive | Public voting + written rationale |
| Hackathon prizes | $1k–25k | Judged submission | Live judge feedback |
| InfraBuidl | Grant | Infra contribution | Reviewer call |
| Codebase | $50k + prize pool | Team + traction + fit | Interview + mentorship |
| Blizzard / VC | Seed+ | Product + market | Partner meetings |

**The feedback promise is the product.** Every rejected application gets a written reason and a "here's what would change our mind." Silence is the enemy; we ban it. A developer who gets a *no* with a reason keeps building; a developer who gets silence leaves for another ecosystem.

> **⚠️ Anti-pattern — "Apply and pray."** Grant programs that accept applications into a void and respond weeks later (or never) actively repel the exact builders they want. **Better:** published criteria, a visible ladder, application clinics baked into onboarding (week 12), and a *guaranteed written response with a reason*. Turnaround SLA on grant feedback, same as PR review.

---

## 14. The yearly DevRel calendar

A rhythm the whole ecosystem can anticipate. Four flagship seasons, each culminating in a hackathon + demo day, with continuous weekly rhythms underneath.

```mermaid
gantt
    title Yearly DevRel calendar — flagship arcs
    dateFormat YYYY-MM-DD
    axisFormat %b

    section Cohorts
    Q1 90-day cohort        :2026-01-06, 84d
    Q2 90-day cohort        :2026-04-06, 84d
    Q3 90-day cohort        :2026-07-06, 84d
    Q4 90-day cohort        :2026-10-05, 84d

    section Flagship themes
    S1 Interchain / L1       :2026-01-06, 84d
    S2 AI Agents x Web3      :2026-04-06, 84d
    S3 Privacy / eERC / RWA  :2026-07-06, 84d
    S4 Autonomous Finance    :2026-10-05, 84d

    section Hackathons
    Interchain Hack + demo   :2026-03-16, 21d
    Agent Economy Hack       :2026-06-15, 21d
    Privacy/RWA Hack         :2026-09-14, 21d
    Grand Finale Hack        :2026-12-07, 21d

    section University tour
    Campus workshops wave A  :2026-02-02, 40d
    Campus workshops wave B  :2026-09-07, 40d

    section Always-on
    Weekly Build With Me     :2026-01-06, 350d
    Demo Fridays             :2026-01-09, 350d
```

**Structure notes:**

- **Themed seasons, not random events.** Each quarter has ONE theme (Interchain → Agents → Privacy/RWA → Autonomous Finance). Cohorts, streams, workshops, and the hackathon all reinforce it. A themed quarter compounds; a random calendar of unrelated events dissipates.
- **Season order follows the roadmap logic** from the strategy doc: differentiated core (Interchain) first, AI-agent wave second, institutional/privacy third, and the convergence (autonomous finance) as the year-end capstone.
- **University tour in two waves** aligned to academic calendars (Feb + Sept), feeding students straight into the running cohort.

### 14.1 Event-type effectiveness (be selective)

| Format | Effort | Activation impact | Verdict |
|---|---|---|---|
| Cohort build sprint | High | ★★★★★ | **Core.** The engine. |
| Hackathon + demo day | High | ★★★★★ | **Core.** Talent magnet + funnel to grants. |
| Demo Fridays | Low | ★★★★☆ | **Core.** Cheapest retention lever we have. |
| Build With Me stream | Medium | ★★★★☆ | **Keep.** Authentic top-of-funnel. |
| Architecture reviews | Low | ★★★★☆ | **Keep.** Highest signal for advanced devs. |
| University workshops | High | ★★★☆☆ | **Keep, but only as cohort feeders**, not one-offs. |
| One-off webinar | Low | ★★☆☆☆ | **Cut.** Replace with cohort content. |
| Twitter Space AMA | Low | ★★☆☆☆ | **Trim.** Keep only "This Week in ACPs." |
| Paid influencer threads | Medium | ★☆☆☆☆ | **Cut.** Inflates vanity metrics, no activation. |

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

## 17. The opinionated summary — what we do differently

A one-screen contrast of conventional DevRel vs. this system. Print it; tape it to the wall.

| Dimension | Conventional playbook | This system |
|---|---|---|
| Core metric | Signups, Discord size | Monthly Active Verified Builders |
| Content | Webinars, self-paced videos | Dated cohorts + verifiable quests |
| First lesson | Blockchain 101 | Launch an L1 + send an ICM message |
| Progression | Linear course | Prerequisite DAG + 5 audience routers |
| Rewards | Points for engagement | On-chain XP for verified output only |
| Open source | "Go contribute" | Curated board + 48h review SLA |
| Certs | Watch-and-quiz | Proctored practical + employer-recognized |
| Grants | Apply into a void | Visible ladder + guaranteed written feedback |
| Events | Random webinar calendar | Themed quarterly seasons |
| Retention | Onboard and abandon | Budgeted for the 3 valleys |
| Mentorship | Volunteer, ad-hoc | Paid, goal-matched, cohort-based |
| Community | "Join our Discord" | Demo Fridays + tiered aspirational spaces |

**The thesis in one line:** *stop measuring attention, start manufacturing verified builders — and design every touchpoint to move a specific human from one stage of the journey to the next, with the flywheel (leaders onboarding newcomers) as the ultimate product.*

---

## Appendix A — Portal build checklist (for Notion / GitBook)

- [ ] Home with the **60-second router** (5 buttons → personalized paths)
- [ ] "My Builder Dashboard" pulling on-chain badges, XP, streak, and *next action*
- [ ] Quest engine with **automated on-chain verification** (not self-marked)
- [ ] Curated **contribution board** with difficulty/skill/time labels + 48h SLA bot
- [ ] Cohort scheduler (new 90-day cohort every 4–6 weeks)
- [ ] Funding-ladder page with live criteria + application clinic booking
- [ ] Mentor-matching page (goal + skill + timezone) with paid logging
- [ ] Certification exam scheduler (proctored practicals)
- [ ] Events calendar synced to the themed-season gantt
- [ ] Exec dashboard: **MAVB + cohort curves + flywheel coefficient** (no vanity metrics)

## Appendix B — Cross-references to the strategy document

This onboarding system is the *delivery layer* for the curriculum defined in the companion **Avalanche Developer Education Strategy**. Mapping:

- The 9 learning tracks → the specialization branches in the dependency graph (§5) and content matrix (§6).
- The workshop catalog → quest bundles (§7) and cohort weeks (§4).
- The one-year roadmap (Interchain → Agents → Privacy/RWA) → the themed seasons in the calendar (§14).
- The hackathon-prep program → the Days 61–90 block (§4) and the funding ladder (§13).
