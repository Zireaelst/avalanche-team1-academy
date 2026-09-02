[⬅ Academy home](../README.md)

---

# 02 · The Build-First Curriculum

### A practical, project-based curriculum for turning complete newcomers into productive Avalanche builders

> **Philosophy:** we do not teach blockchain theory. We teach *shipping*. Every module ends with a tangible artifact — a deployed contract, a running L1, a live cross-chain message. Theory is introduced only in the exact moment it's needed to unblock a build. If a concept can't be spent on something you deploy this week, it's cut.
>
> **Who can run this:** a university blockchain club or a developer community, online or in person. All tooling is free, all networks are testnet, and every session is designed around a facilitator + learners building the *same* thing live, then diverging on homework.

---

## The golden rules (read before teaching)

- **One live build per session.** Facilitator and learners type the same code at the same time. No slides-only sessions.
- **Testnet only.** Everything runs on **Fuji** (C-Chain testnet) or local L1s. Never touch mainnet or real funds in a course.
- **Ship, then explain.** Get it working first (the dopamine hit), *then* unpack why it worked. Reverse the usual order.
- **Homework is a diff, not a reading.** Every homework produces a commit, a deployed address, or a transaction hash to paste in Discord.
- **Errors are the curriculum.** Budget time for the relayer that won't deliver and the failed deploy — debugging real errors is the actual skill.

---

## Part 1 — The core syllabus

The trunk everyone follows. Eight modules, each ~1 week / one 2-hour session + homework. Modules are strictly ordered by the dependency graph in the [roadmap](roadmap/README.md).

| # | Module | Session | You will ship | Depends on |
|---|---|---|---|---|
| 1 | [Avalanche fundamentals + your first deploy](modules/module-01-fundamentals-and-first-deploy.md) | 2h | A verified contract on Fuji | — |
| 2 | [Smart-contract development](modules/module-02-smart-contract-development.md) | 2h | Tested ERC-20 + ERC-721 | 1 |
| 3 | [dApp frontend + reading chain data](modules/module-03-dapp-frontend.md) | 2h | A working dApp UI | 2 |
| 4 | [Avalanche-CLI + your first L1](modules/module-04-avalanche-cli-and-first-l1.md) | 2.5h | A running Fuji L1 | 1 |
| 5 | [Cross-chain messaging (ICM / Teleporter)](modules/module-05-interchain-messaging-icm.md) | 2.5h | A message sent L1 → C-Chain | 4 |
| 6 | [Interchain Token Transfer (ICTT)](modules/module-06-interchain-token-transfer-ictt.md) | 2h | A token bridged across L1s | 5 |
| 7 | [Confidential tokens (eERC) + AvaCloud](modules/module-07-confidential-tokens-eerc.md) | 2.5h | A private, auditable transfer | 2 |
| 8 | [AI tooling, best practices, production](modules/module-08-ai-tooling-and-production.md) | 2.5h | An MCP/agent integration + hardening | 3, 6 |

```mermaid
flowchart LR
    M1["M1 · Fundamentals<br/>+ first deploy"] --> M2["M2 · Smart<br/>contracts"]
    M1 --> M4["M4 · Avalanche-CLI<br/>+ first L1"]
    M2 --> M3["M3 · dApp<br/>frontend"]
    M4 --> M5["M5 · ICM /<br/>Teleporter"]
    M5 --> M6["M6 · ICTT"]
    M2 --> M7["M7 · eERC<br/>+ AvaCloud"]
    M3 --> M8["M8 · AI tooling<br/>+ production"]
    M6 --> M8
    M7 --> CAP["🏔️ Capstone"]
    M8 --> CAP

    classDef core fill:#E84142,stroke:#B4302F,color:#fff
    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    class M1,M2,M4,M5 core
    class M3,M6,M7,M8 n
    class CAP core
```

Each module page carries: learning objectives · a live hands-on lab · homework · a mini-project · recommended resources · common mistakes · measurable expected outcomes.

---

## Part 2 — [The capstone project](capstone/README.md)

One integrated, demo-able application using at least three Avalanche-distinctive capabilities, in three difficulty tiers, with a 100-point rubric.

---

## Part 3 — Five ready-to-run program formats

The same core content, repackaged for five audiences and time budgets.

| Program | Length | Audience | Covers | Deliverable |
|---|---|---|---|---|
| [Intro Workshop](programs/program-1-two-hour-workshop.md) | 2 hours | Total newcomers, curious devs | M1 | Verified contract on Fuji |
| [One-day Bootcamp](programs/program-2-one-day-bootcamp.md) | ~7 hours | Devs wanting a fast taste | M1–2 + L1/ICM demo | Deployed token + a live cross-chain message |
| [4-week Beginner Bootcamp](programs/program-3-four-week-beginner-bootcamp.md) | 4 weeks | Students, new web3 devs | M1–4 | Own L1 + a full dApp |
| [8-week Builder Program](programs/program-4-eight-week-builder-program.md) | 8 weeks | Committed builders | M1–8 + capstone | Production-shaped capstone |
| [Hackathon Prep Track](programs/program-5-hackathon-prep-track.md) | 2–4 weeks | Program grads, comp teams | Patterns + team + demo | Hackathon-ready project |

---

## Part 4 — [The learning roadmap (visual)](roadmap/README.md)

Skill dependency graph, program timeline comparison, "which program should I start with?" decision tree, and the outcomes ladder.

---

## Appendix — [Master resource list](resources.md)

Every official doc, repo, faucet, explorer, and grant program referenced across the curriculum, in one place.
