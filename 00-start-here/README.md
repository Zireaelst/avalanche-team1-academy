[⬅ Academy home](../README.md)

---

# 🚀 Start here — the 60-second router

Answer two questions and land on your path. **No one should read a generic syllabus.**

```mermaid
flowchart TD
    Q{"Why are you here?"}
    Q -->|"I want to learn"| L["Learner path"]
    Q -->|"I'm running a program"| F["Facilitator path"]
    Q -->|"I'm building a community/portal"| C["Community path"]
    Q -->|"I want to build a product"| P["Founder path"]

    classDef q fill:#E84142,stroke:#B4302F,color:#fff
    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    class Q q
    class L,F,C,P n
```

---

## 🎓 I want to learn Avalanche

**Start with the module that matches where you are.**

| Ever deployed a smart contract? | Launched an L1 + sent an ICM message? | Start at |
|---|---|---|
| No | — | [Module 1 · Fundamentals & first deploy](../02-curriculum/modules/module-01-fundamentals-and-first-deploy.md) |
| Yes, a little | No | [Module 4 · Avalanche-CLI & your first L1](../02-curriculum/modules/module-04-avalanche-cli-and-first-l1.md) |
| Yes | Yes | [Module 7 · eERC](../02-curriculum/modules/module-07-confidential-tokens-eerc.md) or [Module 8 · AI tooling](../02-curriculum/modules/module-08-ai-tooling-and-production.md), then the [capstone](../02-curriculum/capstone/README.md) |

**Coming from a specific background?** The [content matrix](../03-onboarding-system/06-content-matrix.md) routes students, AI/ML engineers, Solidity devs, backend/infra engineers, and enterprises to different entry points and skips.

**What you'll need (all free):** a laptop, a GitHub account, [Core wallet](https://core.app), and testnet AVAX from the [Fuji faucet](https://faucet.avax.network). Everything in this program runs on testnet — never mainnet, never real funds.

➡️ Then follow the [90-day roadmap](../03-onboarding-system/04-30-60-90-day-roadmap.md) to go from zero to grant-ready.

---

## 🧑‍🏫 I'm running a workshop, bootcamp, or club program

Pick the format that fits your time budget:

| You have… | Run |
|---|---|
| 2 hours | [Intro Workshop](../02-curriculum/programs/program-1-two-hour-workshop.md) |
| One Saturday | [One-Day Bootcamp](../02-curriculum/programs/program-2-one-day-bootcamp.md) |
| 4 weeks | [Beginner Bootcamp](../02-curriculum/programs/program-3-four-week-beginner-bootcamp.md) |
| 8 weeks | [Builder Program](../02-curriculum/programs/program-4-eight-week-builder-program.md) |
| A hackathon coming up | [Hackathon Prep Track](../02-curriculum/programs/program-5-hackathon-prep-track.md) |

Read the [golden rules](../02-curriculum/README.md#the-golden-rules-read-before-teaching) before your first session — especially *one live build per session* and *errors are the curriculum*.

---

## 🌐 I'm building a builder community or portal

Start at the [onboarding system](../03-onboarding-system/README.md): the [journey map](../03-onboarding-system/02-developer-journey-map.md) tells you where you lose people, the [funnel](../03-onboarding-system/03-activation-funnel.md) gives you numbers to hold yourself to, and the [appendix checklist](../03-onboarding-system/appendices.md) is a build list for the portal itself.

Planning a year? Use the [themed-season calendar](../03-onboarding-system/14-yearly-devrel-calendar.md) and the [strategy roadmap](../01-strategy/08-one-year-roadmap.md).

---

## 🏗️ I want to build (or fund) something on Avalanche

Go to [ecosystem opportunities](../04-ecosystem-opportunities/README.md) — verified gaps, ten scored opportunities, and one argued founder recommendation. Then climb the [funding ladder](../03-onboarding-system/13-funding-ladder.md): Retro9000, InfraBUIDL, Codebase, Blizzard.

---

## The one thing to remember

> Build the thing that **can only be built well on Avalanche** — a sovereign L1 with custom rules, a live cross-chain action, or a confidential/agentic flow. A generic ERC-20 dApp teaches little and wins nothing.
