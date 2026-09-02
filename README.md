# 🏔️ Avalanche Team1 Academy

**A complete, build-first developer education program for the Avalanche ecosystem — curriculum, onboarding system, DevRel strategy, and ecosystem opportunity research, in one repository.**

> **Philosophy:** we don't teach blockchain theory, we teach *shipping*. Every module ends in a tangible artifact — a verified contract, a running L1, a live cross-chain message. And we front-load what only Avalanche does: sovereign L1s, native Interchain Messaging (ICM/ICTT), and confidential tokens (eERC).

---

## What's in here

| # | Section | What it is | Who it's for |
|---|---|---|---|
| 🚀 | **[Start here](00-start-here/README.md)** | 60-second router — find your path in two questions | Everyone |
| 01 | **[Strategy](01-strategy/README.md)** | The DevRel strategy & curriculum thesis for 2026–2028: ecosystem map, ranked topics, 9 learning tracks, workshop catalog, one-year roadmap | Program leads, DevRel |
| 02 | **[Curriculum](02-curriculum/README.md)** | The Build-First Syllabus: 8 modules, a capstone, and 5 ready-to-run program formats | Facilitators & learners |
| 03 | **[Onboarding system](03-onboarding-system/README.md)** | The activation & retention operating system: journey map, funnel, quests, XP, OSS engine, mentorship, certification, funding ladder, KPIs | Community & portal builders |
| 04 | **[Ecosystem opportunities](04-ecosystem-opportunities/README.md)** | Opportunity-discovery & founder strategy memo: verified gaps, ranked opportunities, one founder recommendation | Founders, grant applicants |
| 📎 | **[Assets](assets/README.md)** | PDFs, the DevRel slide deck, and standalone Mermaid diagrams | Presenters |
| 📄 | **[Originals](originals/)** | The four source documents, unsplit, for reading or exporting whole | Anyone |

All diagrams are Mermaid and render natively on GitHub, Notion, and GitBook.

---

## The 60-second version

1. **Teach the differentiated thing first.** Anyone can learn Solidity anywhere. Sovereign L1s + ICM + eERC are what make someone *an Avalanche builder*.
2. **Projects, not modules.** Every learning unit produces a deployed, verifiable artifact.
3. **Activation > enrollment.** The metric is "deployed something a human or agent used," not "signed up."
4. **The community is the curriculum.** Past winners mentor, contributors review PRs, builders demo to builders.
5. **Proof-of-work, on-chain.** Badges and certifications are earned and verified, never self-marked.

---

## Suggested reading order

```mermaid
flowchart LR
    A["🚀 Start here"] --> B["02 · Curriculum<br/>run a cohort"]
    A --> C["01 · Strategy<br/>decide what to teach"]
    C --> B
    B --> D["03 · Onboarding system<br/>keep builders active"]
    D --> E["04 · Opportunities<br/>turn builders into founders"]

    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    classDef hub fill:#E84142,stroke:#B4302F,color:#fff
    class A hub
    class B,C,D,E n
```

- **Running a workshop or bootcamp this month?** Go straight to [02 · Curriculum](02-curriculum/README.md) and pick one of the [five program formats](02-curriculum/programs/).
- **Designing a year of programming?** Start with [01 · Strategy](01-strategy/README.md), then the [yearly calendar](03-onboarding-system/14-yearly-devrel-calendar.md).
- **Building a builder portal or community?** [03 · Onboarding system](03-onboarding-system/README.md) is the blueprint.
- **Looking for what to build (or fund)?** [04 · Ecosystem opportunities](04-ecosystem-opportunities/README.md).

---

## The core learning path

```mermaid
flowchart TD
    A["Wallet + Fuji<br/>+ first deploy"] --> B["Solidity + tests<br/>ERC-20 / 721"]
    A --> C["C/P/X model +<br/>what an L1 is"]
    B --> D["dApp frontend"]
    C --> E["Avalanche-CLI<br/>launch an L1"]
    E --> F["ICM / Teleporter"]
    F --> G["ICTT"]
    B --> H["eERC<br/>confidential tokens"]
    D --> J["AI tooling<br/>MCP / x402"]
    G --> K["Production +<br/>security"]
    J --> K
    H --> K
    K --> CAP["🏔️ Capstone"]

    classDef trunk fill:#E84142,stroke:#B4302F,color:#fff
    classDef branch fill:#1E222B,stroke:#E84142,color:#fff
    class A,B,C,E,F trunk
    class D,G,H,J,K branch
    class CAP trunk
```

The **red trunk** (Wallet → Solidity/chain model → L1 → ICM) is mandatory for everyone. Everything else is a branch chosen by audience and goal.

---

## Repository layout

```
.
├── 00-start-here/              Router: pick your path
├── 01-strategy/                DevRel strategy & curriculum thesis (Parts 1–7 + roadmap)
├── 02-curriculum/
│   ├── modules/                Modules 1–8, one file each
│   ├── programs/               5 ready-to-run program formats
│   ├── capstone/               Capstone project & rubric
│   ├── roadmap/                Visual learning roadmap
│   └── resources.md            Master resource list
├── 03-onboarding-system/       §0–§17 + appendices
├── 04-ecosystem-opportunities/ §0–§13 + sources
├── assets/
│   ├── pdf/                    Printable PDFs
│   ├── slides/                 DevRel deck (PPTX + slide images)
│   └── diagrams/               Standalone Mermaid sources
└── originals/                  The four unsplit source documents
```

---

## Status & scope

Everything here is testnet-first (**Fuji**) and free to run: no mainnet, no real funds, no paid tooling required. Dates and figures reflect research current as of **July 2026** — re-verify links and ecosystem numbers before running a cohort.

**License:** content is released under [CC BY 4.0](LICENSE) — use it, remix it, run it at your club or community, with attribution.
