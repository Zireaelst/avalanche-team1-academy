# Avalanche: The Build-First Syllabus

### A practical, project-based curriculum for turning complete newcomers into productive Avalanche builders

> **Philosophy:** we do not teach blockchain theory. We teach *shipping*. Every module ends with a tangible artifact — a deployed contract, a running L1, a live cross-chain message. Theory is introduced only in the exact moment it's needed to unblock a build. If a concept can't be spent on something you deploy this week, it's cut.
>
> **Who can run this:** a university blockchain club or a developer community, online or in person. All tooling is free, all networks are testnet, and every session is designed around a facilitator + learners building the *same* thing live, then diverging on homework.
>
> **Format:** designed to render directly in Notion or GitBook. Every diagram is Mermaid.

---

## How this document is organized

1. **The core syllabus** — 8 modules, each self-contained with objectives, labs, homework, a mini-project, resources, common mistakes, and measurable outcomes.
2. **The capstone** — a production-shaped final project with three difficulty tiers.
3. **Five ready-to-run program formats** — a 2-hour workshop, a one-day bootcamp, a 4-week beginner bootcamp, an 8-week builder program, and a hackathon-prep track — each a repackaging of the core modules for a different audience and time budget.
4. **The learning roadmap** — dependency graph, timeline, and a program comparison, all visual.

---

## The golden rules (read before teaching)

- **One live build per session.** Facilitator and learners type the same code at the same time. No slides-only sessions.
- **Testnet only.** Everything runs on **Fuji** (C-Chain testnet) or local L1s. Never touch mainnet or real funds in a course.
- **Ship, then explain.** Get it working first (the dopamine hit), *then* unpack why it worked. Reverse the usual order.
- **Homework is a diff, not a reading.** Every homework produces a commit, a deployed address, or a transaction hash to paste in Discord.
- **Errors are the curriculum.** Budget time for the relayer that won't deliver and the failed deploy — debugging real errors is the actual skill.

---

# Part 1 — The core syllabus

The trunk everyone follows. Eight modules, each ~1 week / one 2-hour session + homework. Modules are strictly ordered by the dependency graph in Part 4.

## Module map at a glance

| # | Module | Session | You will ship | Depends on |
|---|---|---|---|---|
| 1 | Avalanche fundamentals + your first deploy | 2h | A verified contract on Fuji | — |
| 2 | Smart-contract development | 2h | Tested ERC-20 + ERC-721 | 1 |
| 3 | dApp frontend + reading chain data | 2h | A working dApp UI | 2 |
| 4 | Avalanche-CLI + your first L1 | 2.5h | A running Fuji L1 | 1 |
| 5 | Cross-chain messaging (ICM / Teleporter) | 2.5h | A message sent L1 → C-Chain | 4 |
| 6 | Interchain Token Transfer (ICTT) | 2h | A token bridged across L1s | 5 |
| 7 | Confidential tokens (eERC) + AvaCloud | 2.5h | A private, auditable transfer | 2 |
| 8 | AI tooling, best practices, production | 2.5h | An MCP/agent integration + hardening | 3, 6 |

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

---

## Module 1 — Avalanche fundamentals & your first deploy

**Session:** 2 hours · **Prerequisites:** basic programming (any language), a laptop, a GitHub account. No blockchain experience.

### Learning objectives
- Explain, in one sentence each, what the **C-Chain, P-Chain, and X-Chain** do and why Avalanche splits them.
- Understand what an **Avalanche L1** is and when you'd want one (planting the seed for Module 4).
- Set up **Core wallet**, connect to **Fuji**, and get testnet AVAX from the faucet.
- Deploy and verify a first smart contract.

### The 20 minutes of theory we allow (and no more)
- **Three chains, three jobs:** C-Chain = smart contracts (EVM, where you'll live 90% of the time); P-Chain = coordinates validators, L1s, and staking; X-Chain = asset creation/transfers. Mental model: "C for Contracts, P for Platform, X for eXchange."
- **L1s in one line:** Avalanche lets you launch your *own* sovereign chain that Avalanche's validators help secure — cheap since the Avalanche9000/Etna upgrade. We'll build one in Module 4.
- **Finality:** sub-2-second and final — no "wait for confirmations" mental overhead.

### Hands-on lab (live, ~70 min)
1. Install **Core** (or MetaMask), add the **Fuji** network.
2. Claim testnet AVAX from the **Avalanche Faucet**.
3. Open **Remix**, write a 15-line `Greeter` contract, compile, deploy to Fuji.
4. Read/write to it from Remix; find the transaction on **Snowtrace** (testnet).
5. **Verify** the contract source on Snowtrace.

### Homework
- Redeploy the `Greeter` with a new feature (e.g., an owner-only setter) and paste the verified Snowtrace link in Discord.
- Read: Avalanche Academy "Avalanche Fundamentals" intro.

### Mini-project
**"Guestbook on Fuji"** — a contract where anyone can leave a message; deploy, verify, and share the address. First public artifact.

### Recommended resources
- Avalanche Academy — Fundamentals: https://build.avax.network/academy
- Builder Hub docs: https://build.avax.network/docs
- Faucet: https://faucet.avax.network · Snowtrace: https://snowtrace.io
- Core wallet: https://core.app

### Common mistakes & misconceptions
- **"I need to be on mainnet to be real."** No — everything in this course is Fuji. Mainnet costs money and teaches nothing extra early on.
- **Confusing the C-Chain with "Avalanche the whole thing."** The C-Chain is one chain of several; conflating them causes confusion in Module 4.
- **Forgetting to switch networks** in the wallet — the #1 "why did my deploy fail" cause.
- **Losing the private key / committing it to Git.** Establish the `.env` + `.gitignore` habit on day one.

### Expected outcomes ✅
Learner can independently deploy and verify a contract on Fuji, articulate the C/P/X split, and has one public on-chain artifact. **This is "First Build" activation.**

---

## Module 2 — Smart-contract development (the professional way)

**Session:** 2 hours · **Prerequisites:** Module 1.

### Learning objectives
- Move from Remix to a real toolchain: **Foundry** (primary) or **Hardhat**.
- Write, **test**, and deploy **ERC-20** and **ERC-721** using OpenZeppelin.
- Understand gas, `require`/custom errors, events, and access control.
- Use a `.env` + deploy script workflow.

### Hands-on lab (live)
1. `forge init`, configure for Fuji (RPC + `.env` private key).
2. Build an `ERC20` mintable token with OpenZeppelin; write 3 Foundry tests (`forge test`).
3. Deploy with a script (`forge script ... --broadcast`) to Fuji; verify.
4. Build an `ERC721` with a mint function; test the revert paths.

### Homework
- Add a `cap` to the ERC-20 and a test proving mint reverts past the cap.
- Write one test that *should* fail, then fix the contract to make it pass (red→green).

### Mini-project
**"Campus Token + Membership NFT"** — an ERC-20 for a club plus an ERC-721 membership pass with an allowlist. Fully tested, deployed, verified.

### Recommended resources
- Build dApps with Solidity course: https://build.avax.network/docs/dapps
- Foundry Book: https://book.getfoundry.sh · OpenZeppelin Contracts: https://docs.openzeppelin.com/contracts
- Avalanche smart-contract quickstart: https://github.com/ava-labs/avalanche-smart-contract-quickstart

### Common mistakes & misconceptions
- **Skipping tests** "to save time" — then losing hours to avoidable bugs. Tests are the fast path, teach them as such.
- **Reinventing ERC-20/721** instead of extending OpenZeppelin (and introducing security holes).
- **Misunderstanding `msg.sender` vs `tx.origin`** — teach `msg.sender` and why `tx.origin` is a footgun.
- **Floating pragma / no compiler pin** — pin the Solidity version.

### Expected outcomes ✅
Learner has a professional local dev loop (write → test → deploy → verify) and can ship standard token contracts with tests. Portfolio-ready.

---

## Module 3 — dApp frontend & reading chain data

**Session:** 2 hours · **Prerequisites:** Module 2, basic JavaScript/React.

### Learning objectives
- Connect a React frontend to Fuji with **viem/ethers** and a wallet.
- Read contract state and send transactions from a UI.
- Use the **Avalanche SDK (TypeScript)** for typed data and network metrics.
- Handle the real-world UX: pending states, errors, network switching.

### Hands-on lab (live)
1. Scaffold a Vite + React app; add a wallet-connect button.
2. Read the Module-2 token balance and display it.
3. Wire a "mint" button that sends a tx and reflects the pending → confirmed state.
4. Swap in the Avalanche SDK to fetch balances/metrics with types.

### Homework
- Add an events feed (show the last 10 `Transfer` events) to the dApp.
- Deploy the frontend to a free host (Vercel/Netlify) and share the URL.

### Mini-project
**"Token dashboard"** — a live UI for the Campus Token: balance, mint, transfer, and an activity feed. A real, linkable dApp.

### Recommended resources
- Avalanche SDK (TypeScript): https://build.avax.network/docs/tooling/avalanche-sdk
- viem: https://viem.sh · wagmi: https://wagmi.sh

### Common mistakes & misconceptions
- **No pending/error states** → users double-submit. Teach optimistic UI + error handling.
- **Hardcoding chain IDs / RPCs** instead of config; breaks when switching networks.
- **Reading with a signer instead of a public client** — separate reads from writes.

### Expected outcomes ✅
Learner can build a functional dApp frontend against Avalanche and deploy it publicly. Now has a full-stack artifact.

---

## Module 4 — Avalanche-CLI & launching your first L1

**Session:** 2.5 hours · **Prerequisites:** Module 1 (Module 2 helpful).

### Learning objectives
- Install **Avalanche-CLI** and understand the local → Fuji → mainnet lifecycle.
- Create a **Subnet-EVM** L1: configure chain ID, gas token, fees, and precompiles.
- Run the L1 locally, then deploy it to **Fuji**.
- Understand why an L1 (vs. C-Chain): custom rules, fees, permissions, no shared congestion.

### Hands-on lab (live)
1. `avalanche blockchain create mychain` → walk through Subnet-EVM config (chain ID, token symbol, fee config).
2. `avalanche blockchain deploy` locally; connect a wallet to the local L1; deploy the Module-2 token *to your own chain*.
3. Deploy the L1 to **Fuji**; add it to the wallet; confirm it validates.
4. Tour the **L1 Toolbox** on the Builder Hub.

### Homework
- Recreate your L1 with a **custom gas token** and a different fee config; document the choices in the repo README.
- Write a paragraph: "For my capstone idea, do I need an L1 or is C-Chain enough? Why?"

### Mini-project
**"My sovereign chain"** — a named Fuji L1 with a custom gas token and a contract deployed to it. Screenshot of it validating + explorer link.

### Recommended resources
- Avalanche-CLI: https://github.com/ava-labs/avalanche-cli
- L1 Toolbox: https://build.avax.network/tools/l1-toolbox
- Multi-chain architecture (Academy): https://build.avax.network/academy/avalanche-l1

### Common mistakes & misconceptions
- **"An L1 is just a slower fork."** No — it's a sovereign chain with its own validators, rules, and gas token.
- **Launching an L1 when C-Chain would do.** Teach the *decision*, not just the mechanics (homework forces this).
- **Chain-ID collisions / wallet confusion** across local vs Fuji L1s.
- **Forgetting the L1 needs its own gas** — funding the deployer on the new chain.

### Expected outcomes ✅
Learner can launch, configure, and deploy a sovereign L1 to Fuji and reason about *when* to. **This is the differentiated-activation moment** — the thing they can't do on other stacks.

---

## Module 5 — Cross-chain messaging (ICM / Teleporter)

**Session:** 2.5 hours · **Prerequisites:** Module 4.

### Learning objectives
- Understand **Avalanche Warp Messaging (AWM)** as the low-level primitive and **ICM/Teleporter** as the developer-friendly protocol on top.
- Deploy sender/receiver contracts and send a message from your L1 to the C-Chain.
- Run/understand a **relayer** and message delivery, receipts, and incentives.
- Debug a message that "sent but didn't arrive."

### Hands-on lab (live)
1. Deploy the `TeleporterMessenger`-based sender on L1 and receiver on C-Chain (using `icm-contracts`).
2. Call `sendCrossChainMessage`; watch the relayer deliver it; read the received payload.
3. Break it on purpose (wrong destination address), observe the failure, fix it.

### Homework
- Send a *structured* payload (encode a struct) and decode it on the receiver.
- Write a short "what I debugged" note with the tx hashes on both chains.

### Mini-project
**"Cross-chain ping-pong"** — a message that bounces L1 → C-Chain → back, with a counter incremented on each hop. Demonstrable live.

### Recommended resources
- ICM/Teleporter overview: https://build.avax.network/docs/cross-chain/teleporter/overview
- icm-contracts: https://github.com/ava-labs/icm-contracts
- Interchain Messaging course (Academy): https://build.avax.network/academy/avalanche-l1/interchain-messaging

### Common mistakes & misconceptions
- **Expecting synchronous returns.** ICM is asynchronous — no return values; you get a *later* callback/message.
- **No relayer running** → messages never deliver, learner thinks the code is broken. Verify the relayer first.
- **Confusing AWM and ICM** — AWM signs/verifies; ICM is the app protocol (formatting, receipts, incentives).
- **Trusting a bridge mental model.** ICTT/ICM rely on the source L1's *validator set*, not a multisig — teach the trust model.

### Expected outcomes ✅
Learner can pass verifiable messages between two Avalanche chains and debug delivery. This unlocks every multi-chain app.

---

## Module 6 — Interchain Token Transfer (ICTT)

**Session:** 2 hours · **Prerequisites:** Module 5.

### Learning objectives
- Understand the **home/remote** (lock-and-mint) model built on ICM.
- Deploy a token transferrer: home contract on the source L1, remote on the destination.
- Transfer a token across L1s and verify the remote mint.
- Grasp why ICTT adds **no new trust assumptions** beyond the source L1's validators.

### Hands-on lab (live)
1. Deploy a `TokenHome` for your Module-2 token on its home L1.
2. Deploy a `TokenRemote` on the C-Chain (or a second L1); register it.
3. Send tokens home → remote; confirm the wrapped representation mints; send some back.
4. Debug a stuck transfer (missing collateral / unregistered remote).

### Homework
- Add a *second* remote chain so one home serves two destinations; document the topology.

### Mini-project
**"Multi-chain campus token"** — the Campus Token, transferrable between your L1 and the C-Chain, with a small UI button to bridge. Live demo.

### Recommended resources
- ICTT overview: https://build.avax.network/docs/cross-chain/interchain-token-transfer/overview
- avalanche-interchain-token-transfer: https://github.com/ava-labs/avalanche-interchain-token-transfer

### Common mistakes & misconceptions
- **Forgetting to collateralize / register the remote** — the top cause of stuck transfers.
- **Assuming the remote token is "the same" token** — it's a representation minted against locked collateral.
- **Mixing up home vs remote direction** in the contract calls.

### Expected outcomes ✅
Learner can move value across Avalanche L1s and reason about the security model. Now builds genuinely multi-chain apps.

---

## Module 7 — Confidential tokens (eERC) & AvaCloud

**Session:** 2.5 hours · **Prerequisites:** Module 2.

### Learning objectives
- Understand **eERC (Encrypted ERC)**: confidential balances/amounts via zk-SNARKs + homomorphic encryption, with a **designated-auditor** compliance path.
- Deploy an eERC token (standalone or converter) and perform a hidden transfer.
- Wire the **auditor** role and demonstrate a compliant disclosure.
- Know what **AvaCloud** offers for launching/managing L1s without devops.

### Hands-on lab (live)
1. Deploy an eERC (standalone) on Fuji using the `EncryptedERC` reference.
2. Perform a transfer where amounts are encrypted; show that the public sees nothing.
3. Configure the auditor key; reveal a balance to the auditor to demonstrate compliance.
4. Tour **AvaCloud** — spin up a managed L1 in the portal (walkthrough).

### Homework
- Convert an existing ERC-20 into an eERC using the converter mode; document the client-side proof step.

### Mini-project
**"Private payroll"** — confidential salary transfers where amounts are hidden from the public but disclosable to a designated auditor. Privacy-with-compliance in one artifact.

### Recommended resources
- AvaCloud eERC announcement: https://www.avax.network/about/blog/avacloud-unveils-eerc-token-standard
- Encrypted ERC docs: https://docs.avacloud.io/encrypted-erc/welcome
- EncryptedERC repo: https://github.com/ava-labs/EncryptedERC
- Academy — Encrypted ERC: https://build.avax.network/academy/blockchain/encrypted-erc
- AvaCloud: https://www.avacloud.io

### Common mistakes & misconceptions
- **"Privacy means no compliance."** eERC is *confidential and auditable* — that's the whole point.
- **Proofs run on-chain.** No — encryption/decryption/zk-proof generation happen **client-side**, on the user's device.
- **Standalone vs converter confusion** — teach when to use each.

### Expected outcomes ✅
Learner can ship confidential, compliant token transfers and knows AvaCloud exists for managed L1s. A uniquely-Avalanche skill.

---

## Module 8 — AI tooling, best practices & production-readiness

**Session:** 2.5 hours · **Prerequisites:** Modules 3 and 6.

### Learning objectives
- Build an **MCP server** that exposes Avalanche data/actions to an AI host (read balances, query Snowtrace, send an ICM message by prompt).
- Understand the **agent-payments** landscape (x402 pay-per-call, agent wallets with session keys) at a "build a demo" level.
- Apply **production best practices**: security checklist, gas, upgrade patterns, monitoring, `.env`/secrets hygiene.
- Ready a project for real users.

### Hands-on lab (live)
1. Build a minimal **MCP server** exposing two tools: "get token balance" and "send ICM message"; connect it to an AI host and drive a chain action by prompt.
2. Implement an **x402-style paid endpoint** and an agent that pays for one call.
3. Run a **security checklist** over the capstone contracts (reentrancy, access control, integer edge cases, event coverage).

### Homework
- Add monitoring/alerting (a simple script that watches an address and pings Discord).
- Complete the pre-production checklist for your capstone and fix at least two findings.

### Mini-project
**"Prompt-to-chain"** — an AI agent that, given a natural-language request, reads state and executes a transaction on your Avalanche app via MCP. The showpiece demo.

### Recommended resources
- Avalanche Builder Hub (tooling): https://build.avax.network/docs/tooling
- x402: https://www.coinbase.com/developer-platform/discover/launches/x402
- MCP: https://modelcontextprotocol.io
- Security: OpenZeppelin + Zokyo auditing tutorials (linked on the Cascade dev hub)

### Common mistakes & misconceptions
- **Giving an agent an unlimited key.** Teach session keys + spending limits from the first demo.
- **Shipping unaudited/untested contracts to "production."** Production = tested + reviewed + monitored, not just deployed.
- **Secrets in the repo.** Reinforce `.env`, key rotation, and least privilege.

### Expected outcomes ✅
Learner can connect AI tooling to Avalanche and harden an app toward production. Ready for the capstone and hackathons.

---

# Part 2 — The capstone project

**Goal:** ship one integrated, demo-able application that uses at least three Avalanche-distinctive capabilities. Pick a tier honestly.

```mermaid
flowchart TD
    START{"Pick your capstone tier"}
    START -->|"Solid"| T1["Tier 1 · Multi-chain dApp<br/>C-Chain app + own L1 + ICM<br/>+ a frontend"]
    START -->|"Ambitious"| T2["Tier 2 · Confidential app<br/>Tier 1 + eERC private<br/>transfers + auditor flow"]
    START -->|"Show-off"| T3["Tier 3 · Agentic app<br/>Tier 2 + AI agent that<br/>pays & acts via MCP/x402"]

    T1 --> DEMO["Demo day:<br/>live on-chain action<br/>+ 3-min pitch + repo"]
    T2 --> DEMO
    T3 --> DEMO

    classDef q fill:#E84142,stroke:#B4302F,color:#fff
    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    class START q
    class T1,T2,T3,DEMO n
```

**Capstone requirements (all tiers):**
- A public GitHub repo with a README, tests, and deployed addresses.
- A live demo of a **real on-chain action** (not a mockup).
- A 3-minute pitch: problem → what you built → why it needs Avalanche.

**Example capstone ideas:** a cross-L1 event-ticketing app (tickets as NFTs bridged via ICTT); a confidential donation platform (eERC + auditor for transparency-on-demand); an autonomous "buy-me-data" agent that pays per API call via x402 and settles on your L1.

**Rubric (100 pts):** Works live (30) · Uses Avalanche-distinctive features, not just generic Solidity (25) · Code quality + tests (20) · UX/demo clarity (15) · Pitch (10).

---

# Part 3 — Five ready-to-run program formats

The same core content, repackaged for five different audiences and time budgets.

```mermaid
flowchart LR
    W["2-hour<br/>Workshop"] --> D["One-day<br/>Bootcamp"]
    D --> B4["4-week Beginner<br/>Bootcamp"]
    B4 --> B8["8-week Builder<br/>Program"]
    B8 --> HK["Hackathon<br/>Prep Track"]

    W -. "M1" .-> map1["covers M1"]
    D -. "M1-2,4,5 lite" .-> map2["covers M1-2, taste of L1+ICM"]
    B4 -. "M1-4" .-> map3["covers M1-4"]
    B8 -. "M1-8 + capstone" .-> map4["full syllabus"]
    HK -. "patterns + team" .-> map5["reuse + ship"]

    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    classDef m fill:#262B36,stroke:#E8A33D,color:#fff
    class W,D,B4,B8,HK n
    class map1,map2,map3,map4,map5 m
```

| Program | Length | Audience | Covers | Deliverable |
|---|---|---|---|---|
| Intro Workshop | 2 hours | Total newcomers, curious devs | M1 | Verified contract on Fuji |
| One-day Bootcamp | ~7 hours | Devs wanting a fast taste | M1–2 + L1/ICM demo | Deployed token + a live cross-chain message |
| 4-week Beginner Bootcamp | 4 weeks | Students, new web3 devs | M1–4 | Own L1 + a full dApp |
| 8-week Builder Program | 8 weeks | Committed builders | M1–8 + capstone | Production-shaped capstone |
| Hackathon Prep Track | 2–4 weeks | Program grads, comp teams | Patterns + team + demo | Hackathon-ready project |

---

## Program 1 — The 2-hour Introductory Workshop

- **Target audience:** complete newcomers; a club's "intro night" or a conference side-session.
- **Prerequisites:** a laptop, GitHub account, basic programming. No blockchain.
- **Learning goals:** deploy and verify a first contract on Fuji; understand the C/P/X split; leave *wanting* to build an L1.

**Agenda**

| Time | Activity |
|---|---|
| 0:00–0:15 | Why Avalanche in 2026: L1s, ICM, agents — the 10-min pitch + what we'll ship tonight |
| 0:15–0:30 | Wallet + Fuji + faucet (everyone gets testnet AVAX) |
| 0:30–1:20 | **Live build:** write, deploy, verify a `Greeter`/`Guestbook` on Fuji |
| 1:20–1:45 | Read/write from the UI; find it on Snowtrace; verify source |
| 1:45–2:00 | Teaser: "next time we launch your own chain"; how to join the bootcamp |

- **Hands-on exercises:** deploy, verify, interact; leave a message in the shared Guestbook contract.
- **Deliverables:** each participant's verified contract address in the Discord; a filled Guestbook the group built together.

---

## Program 2 — The One-Day Bootcamp

- **Target audience:** developers who want a real taste in a single Saturday; hackathon warm-up.
- **Prerequisites:** basic programming; Workshop or equivalent helpful.
- **Learning goals:** professional toolchain + a token, *plus* a first glimpse of the two differentiators (an L1 and a cross-chain message).

**Agenda**

| Block | Time | Content |
|---|---|---|
| Morning 1 | 9:00–10:30 | M1 recap + M2: Foundry, ERC-20 with tests, deploy + verify |
| Morning 2 | 10:45–12:15 | M2 cont.: ERC-721, access control; mini token dashboard read |
| Lunch | 12:15–13:00 | — |
| Afternoon 1 | 13:00–14:45 | M4 lite: launch a local L1 with Avalanche-CLI; deploy your token to it |
| Afternoon 2 | 15:00–16:45 | M5 lite: send one ICM message L1 → C-Chain (guided) |
| Wrap | 16:45–17:30 | Demo round; what to learn next; bootcamp/hackathon on-ramp |

- **Hands-on exercises:** tested ERC-20/721; a running local L1; one successful cross-chain message.
- **Deliverables:** a GitHub repo with the token + tests; a screenshot of the L1 running; a cross-chain tx hash.

---

## Program 3 — The 4-Week Beginner Bootcamp

- **Target audience:** university students and new web3 developers; the flagship club program.
- **Prerequisites:** basic programming; some JavaScript for Week 3.
- **Learning goals:** end-to-end fundamentals — from zero to *your own L1 + a full dApp*.

**Weekly plan (one 2–2.5h session + homework per week)**

```mermaid
timeline
    title 4-Week Beginner Bootcamp
    section Week 1
      M1 Fundamentals + first deploy : Guestbook on Fuji
    section Week 2
      M2 Smart contracts + tests : Campus Token + Membership NFT
    section Week 3
      M3 dApp frontend : Live token dashboard
    section Week 4
      M4 Avalanche-CLI + first L1 : Your sovereign chain + demo day
```

- **Hands-on exercises:** the mini-projects from M1–M4.
- **Deliverables:** four artifacts (verified contract, tested token+NFT, deployed dApp, running L1), presented at a Week-4 demo day.
- **Outcome:** graduates are "First Build + own L1" activated and ready for the 8-week program or a beginner hackathon.

---

## Program 4 — The 8-Week Builder Program

- **Target audience:** committed builders who finished the beginner bootcamp (or equivalent).
- **Prerequisites:** Modules 1–4 (Beginner Bootcamp) or demonstrated equivalent.
- **Learning goals:** the full differentiated stack — cross-chain, privacy, AI, production — culminating in a capstone.

**Weekly plan**

```mermaid
timeline
    title 8-Week Builder Program
    section Weeks 1-2
      M1-M2 Fundamentals + contracts : Tested token suite
    section Week 3
      M3 dApp frontend : Public dApp
    section Week 4
      M4 Avalanche-CLI + L1 : Sovereign chain
    section Week 5
      M5 ICM / Teleporter : Cross-chain ping-pong
    section Week 6
      M6 ICTT : Multi-chain token + bridge UI
    section Week 7
      M7 eERC + AvaCloud : Private payroll
    section Week 8
      M8 AI + production + Capstone kickoff : Prompt-to-chain + capstone demo
```

*(For cohorts that already did the Beginner Bootcamp, compress Weeks 1–3 into one review week and spend the freed time on the capstone.)*

- **Hands-on exercises:** every module's mini-project, then the capstone.
- **Deliverables:** a portfolio of 6–7 artifacts + a Tier 1–3 capstone presented at a demo day; on-chain "Builder" completion badge.
- **Outcome:** hackathon- and grant-ready builders who can use L1s, ICM, ICTT, eERC, and AI tooling.

---

## Program 5 — The Hackathon Prep Track

- **Target audience:** builder-program grads and competitive teams aiming to place in Avalanche hackathons.
- **Prerequisites:** the 8-week program or equivalent shipping experience.
- **Learning goals:** convert skills into *wins* — reusable patterns, tight scoping, and demos that don't break.

**Agenda (2–4 weeks)**

| Week | Focus | Output |
|---|---|---|
| 1 | Fundamentals sprint + team formation around a theme (agents / RWA-privacy / DeFi / infra) | Team + one-line idea; everyone independently launches an L1 + sends one ICM message |
| 2 | Pattern library: clone & run reference repos (cross-L1 action, agent-with-wallet, eERC transfer, MCP) | Two working reference builds per team |
| 3 | Ruthless scoping + demo craft: 2-min pitch, one crisp on-chain action, recorded fallback | Scoped MVP spec + mock-judged dry run |
| 4 | 48-hour internal mini-hackathon, mentors on call | Submitted, demo-ready project + grant-application draft |

- **Hands-on exercises:** reference-repo cloning; a full mock hackathon with the real rubric.
- **Deliverables:** a hackathon-ready repo, a rehearsed 2-minute demo with a recorded fallback, and a drafted grant application (Retro9000 / InfraBuidl / Codebase).

> **Judge's-eye rule we teach:** a generic ERC-20 dApp scores low; a project that *needs* an L1, ICM, ICTT, or eERC scores high. Build the thing that can only be built well on Avalanche.

---

# Part 4 — The learning roadmap (visual)

## 4.1 Full skill dependency graph

```mermaid
flowchart TD
    A["Wallet + Fuji<br/>+ first deploy"] --> B["Solidity + tests<br/>ERC-20/721"]
    A --> C["C/P/X model +<br/>what an L1 is"]
    B --> D["dApp frontend<br/>viem / Avalanche SDK"]
    C --> E["Avalanche-CLI<br/>launch an L1"]
    E --> F["ICM / Teleporter<br/>cross-chain messaging"]
    F --> G["ICTT<br/>token transfer"]
    B --> H["eERC<br/>confidential tokens"]
    H --> I["AvaCloud<br/>managed L1s"]
    D --> J["AI tooling<br/>MCP / x402 agents"]
    G --> K["Production +<br/>security"]
    J --> K
    H --> K
    K --> CAP["🏔️ Capstone"]

    classDef trunk fill:#E84142,stroke:#B4302F,color:#fff
    classDef branch fill:#1E222B,stroke:#E84142,color:#fff
    class A,B,C,E,F trunk
    class D,G,H,I,J,K branch
    class CAP trunk
```

The **red trunk** (Wallet → Solidity/Chain-model → L1 → ICM) is mandatory for everyone. eERC, AI tooling, and ICTT are branches taken toward the capstone.

## 4.2 Program timeline comparison

```mermaid
gantt
    title Program formats — relative length
    dateFormat  YYYY-MM-DD
    axisFormat  Week %W

    section Workshop
    2-hour intro            :2026-01-05, 1d
    section One-day
    Saturday bootcamp       :2026-01-05, 1d
    section Beginner (4wk)
    Weeks 1-4               :2026-01-05, 28d
    section Builder (8wk)
    Weeks 1-8               :2026-01-05, 56d
    section Hackathon prep
    Prep 2-4 wks            :2026-03-02, 28d
```

## 4.3 Which program should a learner start with?

```mermaid
flowchart TD
    Q1{"Ever deployed<br/>a smart contract?"}
    Q1 -->|No| W["Start: 2-hour Workshop<br/>→ 4-week Beginner Bootcamp"]
    Q1 -->|"A little"| Q2{"Launched an L1 +<br/>sent an ICM message?"}
    Q2 -->|No| B4["Start: 4-week Beginner Bootcamp<br/>→ 8-week Builder Program"]
    Q2 -->|Yes| B8["Start: 8-week Builder Program<br/>(test out of Weeks 1-3)"]
    B8 --> HK["Then: Hackathon Prep Track"]

    classDef q fill:#E84142,stroke:#B4302F,color:#fff
    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    class Q1,Q2 q
    class W,B4,B8,HK n
```

## 4.4 Outcomes ladder

| After… | The learner can… | Artifact count |
|---|---|---|
| Workshop | Deploy + verify a contract on Fuji | 1 |
| One-day | Ship a tested token + one cross-chain message | 3 |
| 4-week | Launch an L1 + ship a full dApp | 4 |
| 8-week | Build multi-chain, confidential, AI-connected apps | 6–7 + capstone |
| Hackathon prep | Place in an Avalanche hackathon & apply for a grant | Winning project |

---

## Appendix — Master resource list

**Official / core**
- Builder Hub & Academy: https://build.avax.network · https://build.avax.network/academy
- Docs: https://build.avax.network/docs · https://docs.avax.network
- L1 Toolbox: https://build.avax.network/tools/l1-toolbox
- Avalanche-CLI: https://github.com/ava-labs/avalanche-cli
- Smart-contract quickstart: https://github.com/ava-labs/avalanche-smart-contract-quickstart
- Faucet: https://faucet.avax.network · Snowtrace: https://snowtrace.io · Core: https://core.app

**Cross-chain & tokens**
- ICM/Teleporter: https://build.avax.network/docs/cross-chain/teleporter/overview · https://github.com/ava-labs/icm-contracts
- ICTT: https://build.avax.network/docs/cross-chain/interchain-token-transfer/overview · https://github.com/ava-labs/avalanche-interchain-token-transfer

**Privacy & managed L1s**
- eERC: https://docs.avacloud.io/encrypted-erc/welcome · https://github.com/ava-labs/EncryptedERC · https://build.avax.network/academy/blockchain/encrypted-erc
- AvaCloud: https://www.avacloud.io

**AI tooling**
- x402: https://www.coinbase.com/developer-platform/discover/launches/x402 · MCP: https://modelcontextprotocol.io

**Funding & community**
- Codebase: https://codebase.avax.network · Retro9000: https://retro9000.avax.network · InfraBuidl: https://build.avax.network/grants/infrabuidl
- Community dev hub (Team1/Cascade): https://cascade.team1.network/developers · Discord: https://chat.avax.network

**General learning (prereqs)**
- Foundry Book: https://book.getfoundry.sh · OpenZeppelin: https://docs.openzeppelin.com/contracts · viem: https://viem.sh
