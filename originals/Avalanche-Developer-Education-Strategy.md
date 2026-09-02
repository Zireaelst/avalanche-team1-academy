# Building the Avalanche Developer Pipeline

### An opinionated DevRel strategy and curriculum for 2026–2028

*Written from the seat of a Developer Relations Lead. Every recommendation is argued, not listed. The bias throughout is toward teaching the things that make Avalanche **structurally different** from every other EVM chain — L1 sovereignty, native interchain messaging, encrypted tokens, and the emerging agent-payments stack — rather than re-teaching generic Solidity that a developer can learn anywhere.*

*Date: July 2026. Sources are cited inline and collected at the end.*

---

## The one-paragraph thesis

Avalanche in 2026 is no longer competing to be "a faster Ethereum." After Avalanche9000 (Etna, Dec 2024) collapsed the cost of launching a sovereign L1 by ~99% and Octane (Apr 2025) cut C-Chain fees ~96%, the network's actual product is **horizontal chains**: cheap, customizable, interoperable L1s wired together by native Interchain Messaging. That is a genuinely different developer mental model from "deploy a contract to a shared chain," and almost nobody teaches it well. Simultaneously, two waves are landing at once — **institutional RWA/tokenization** (BlackRock BUIDL, Franklin Templeton BENJI live on Avalanche; Evergreen subnets for permissioned flows) and **agentic payments** (Kite's AI-payments L1 went to mainnet *on Avalanche* in May 2026; x402, ERC-8004, eERC). If you are going to educate thousands of developers, teach the Avalanche-specific muscles first (L1s + ICM + eERC), ride the AI-agent wave hard because that is where net-new developers and hackathon energy are, and treat generic DeFi as prerequisite plumbing, not the headline.

---

# Part 1 — The Avalanche ecosystem map today

I'm splitting the map into four maturity tiers, then calling out where developers actually get stuck. Maturity here means *production-ready and documented*, not *hyped*.

## 1.1 Mature (production, stable docs, real usage)

**The C-Chain and EVM tooling.** Standard Solidity, Hardhat/Foundry, Snowtrace, Core/MetaMask, thirdweb, OpenZeppelin. This is boring in the best way — a developer coming from Ethereum is productive in an hour. The C-Chain minimum base fee was cut to 1 nAVAX (ACP-125), and Cancun/Shanghai EIPs are live (ACP-24/131), so it is feature-parity with modern Ethereum. **Teaching implication: do not spend a workshop on this. It's a prerequisite, not a differentiator.**

**Avalanche Consensus + the Primary Network (X/P/C-Chain).** Snowman/Avalanche consensus is battle-tested since 2020. Sub-2-second finality is real and reliable. Mature.

**Interchain Messaging (ICM / Teleporter) and AWM.** Avalanche Warp Messaging is the low-level primitive (validator BLS multi-signatures); ICM/Teleporter is the developer-friendly protocol layer on top handling message formatting, delivery, receipts, and relayer incentives. This is *the* Avalanche superpower and it is production-grade with real contracts (`ava-labs/icm-contracts`). I rank it "mature tech, immature adoption" — the code works; most developers have never used it.

**AvaCloud (managed L1s).** The Ava Labs managed offering to spin up and run L1s without devops. Used by real enterprise deployments. Mature as a product.

**Institutional RWA rails (Evergreen L1s).** Evergreen subnets are purpose-built for permissioned institutional flows and already host BlackRock, Apollo, and JPMorgan Onyx pilots. BUIDL (>$2.5B AUM across chains by May 2026) and Franklin Templeton's BENJI (~$2.47B) are live on Avalanche among other chains. Mature by institutional standards; niche by developer standards.

## 1.2 Growing (works, real traction, docs improving fast)

**Sovereign L1s ("Reinventing Subnets," ACP-77).** Post-Avalanche9000, launching an L1 costs a flat ~1.33 AVAX/validator/month instead of a 2,000-AVAX stake. 81+ active L1s as of mid-2026. Custom validator management via smart contracts (PoA, PoS, or your own logic — ACP-99 ValidatorManager standard). This is the fastest-growing *structural* capability. Growing hard, but the tooling and mental model are still stabilizing (see struggles below).

**eERC (Encrypted ERC).** AvaCloud's privacy token standard using zk-SNARKs + partially homomorphic encryption, with designated-auditor compliance built in. Available for AvaCloud L1s and being pushed onto C-Chain. This is one of the most *strategically distinctive* things Avalanche has — compliant confidentiality is exactly what institutions need. Growing; docs and a dedicated Academy course exist.

**Interchain Token Transfer (ICTT).** Home/remote lock-and-mint token bridging built on ICM. No new trust assumptions beyond the source L1's validator set. Growing adoption as multi-L1 apps appear.

**Avalanche SDK (TypeScript) + Avalanche-CLI + L1 Toolbox.** The modern developer surface: modular TS SDK for RPC/wallets/indexed data/ICM, the CLI for local→testnet→mainnet L1 lifecycle, and the browser-based L1 Toolbox. Improving quickly; this is the backbone of any good curriculum.

**Gaming and consumer L1s.** Several dedicated game chains. Growing but cyclical.

## 1.3 Experimental / emerging (early, thin docs, high upside)

**Agentic payments on Avalanche.** Kite (PayPal Ventures-backed, $35M raised) launched its AI-payments L1 on Avalanche's architecture in May 2026 — Agent Passport identity, session keys with cryptographic spending limits, native stablecoin settlement, ~1s blocks. This is the flagship "AI x Web3 on Avalanche" story. Experimental but very high signal.

**x402 + agent commerce.** The HTTP-402 stablecoin payment standard (Coinbase/x402 Foundation) is exploding — ~69k active agents, 165M+ transactions, ~$50M volume by April 2026 — but it is *Base/Solana-first today*. The opportunity for Avalanche educators is to teach x402 patterns on Avalanche L1s and bridge the mindshare. Experimental on Avalanche specifically.

**ERC-8004 (Trustless Agents).** Identity/Reputation/Validation registries for cross-org agent trust, extending A2A. Reference implementations on Base Sepolia, Linea, Hedera; EVM-portable, so deployable on Avalanche. Early but rapidly formalizing.

**MCP ecosystem.** Model Context Protocol crossed ~97M installs and was donated to the Linux Foundation's Agentic AI Foundation (Dec 2025). Not Avalanche-specific, but Avalanche-flavored MCP servers (query an L1, submit ICM messages, read Snowtrace) are a wide-open, teachable green field.

**ZK / privacy infrastructure beyond eERC.** secp256r1 precompile (ACP-204, enables passkeys/WebAuthn), provable VM randomness (ACP-113), account abstraction via EIP-7702-style set-code (ACP-209). The primitives are landing; the application patterns are unwritten.

## 1.4 Where developers actually struggle (the honest list)

This is the most important section for a curriculum designer, because pain points *are* the syllabus.

1. **The L1 mental model.** Developers arrive with a monolithic "one chain, one contract" model. Deciding *when* to launch an L1 vs. deploy to C-Chain, how to bootstrap validators, wire a relayer, and fund gas is genuinely confusing. Most drop-off happens here.
2. **Relayers and cross-chain plumbing.** ICM is elegant conceptually but running a relayer, handling incentives, and debugging a message that "sent but didn't arrive" is where hands get dirty and tutorials go quiet.
3. **Validator management contracts.** ACP-99 PoA/PoS manager contracts are powerful but under-explained; teams misconfigure ownership and staking logic.
4. **Fragmented docs across surfaces.** build.avax.network (Builder Hub/Academy), docs.avax.network, AvaCloud docs, Team1/Cascade community hub, and the ACPs repo all hold pieces. Developers can't tell what's canonical.
5. **eERC integration.** zk-proof generation client-side, auditor key setup, and the converter-vs-standalone decision are new concepts with a steep first-hour.
6. **"Where's the liquidity/users?"** C-Chain DeFi TVL is down materially in the 2026 drawdown (~$455M range, tracking a sector-wide ~39% YTD decline). Developers ask hard questions about distribution. Honest answer: Avalanche's 2026 edge is *customization and institutional isolation*, not being the deepest DeFi liquidity pool — teach builders to pick Avalanche for the right reasons.
7. **Agent stack fragmentation.** x402, ERC-8004, MCP, A2A, eERC, Kite's Agent Passport — nobody has a single coherent "here's how they fit together on Avalanche" narrative. That narrative is a teaching goldmine.

---

# Part 2 — What developers should actually learn in 2026, ranked

I scored each topic 1–5 on four axes and sorted by a weighted total. Weighting reflects a DevRel lead's priorities: **Hackathon usefulness ×1.5** (it drives net-new builders and demos), **Future potential ×1.5** (we're training for 2–3 years out), Adoption ×1.0, Educational value ×1.0. This is deliberately opinionated.

| Rank | Topic | Adoption | Future | Edu value | Hackathon | Weighted | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | **Interchain Messaging (ICM/Teleporter/AWM)** | 3 | 5 | 5 | 5 | **23.5** | The Avalanche differentiator. Teach first, teach best. |
| 2 | **Launching & operating an L1** | 4 | 5 | 5 | 4 | **22.5** | The core product. Every serious builder needs it. |
| 3 | **AI agents + agentic payments (x402 / Kite / ERC-8004)** | 3 | 5 | 4 | 5 | **22.0** | Where net-new developers and 2026 hackathon prizes are. |
| 4 | **eERC / compliant privacy** | 3 | 5 | 4 | 4 | **20.5** | Uniquely Avalanche; institutions demand it. |
| 5 | **ICTT (interchain token transfer)** | 3 | 4 | 4 | 4 | **19.0** | The practical payoff of ICM; concrete and demo-able. |
| 6 | **RWA / tokenization patterns + Evergreen** | 4 | 5 | 3 | 3 | **19.0** | Biggest institutional money; fewer but higher-value builders. |
| 7 | **Stablecoin & payments infrastructure** | 4 | 4 | 3 | 4 | **19.0** | The settlement layer under agents and RWAs. |
| 8 | **MCP + verifiable AI tooling** | 3 | 5 | 3 | 4 | **18.5** | Green field; easy wins; connects AI devs to chain. |
| 9 | **Validator management contracts (ACP-99)** | 3 | 4 | 4 | 3 | **17.0** | Needed for real L1s; less flashy. |
| 10 | **Account abstraction / passkeys (ACP-204/209)** | 2 | 4 | 4 | 4 | **16.5** | UX unlock; great for consumer/agent hackathon projects. |
| 11 | **Avalanche consensus internals** | 3 | 3 | 5 | 2 | **15.0** | Deep understanding; low direct build value. |
| 12 | **Generic Solidity/DeFi** | 5 | 3 | 3 | 3 | **15.0** | Prerequisite, not headline. Don't over-invest. |

**Reading of the table:** the top four (ICM, L1s, agents, eERC) are where I would put ~70% of curriculum budget. They are simultaneously the most *distinctive* to Avalanche and the most *future-weighted*. Generic Solidity ranks low not because it's unimportant but because it's abundantly taught elsewhere and confers no Avalanche advantage — we should assume it or fast-track it.

---

# Part 3 — Educational tracks

Nine tracks. Each has a duration, prerequisites, weekly curriculum, a final project, and a demo-day concept. Tracks are designed to interlock: Beginner feeds the four "builder" tracks, which feed the three specialist tracks.

**Design principles:** (a) every track ships something on testnet/mainnet by the end — no purely theoretical tracks; (b) ICM and L1s appear early and often; (c) AI tracks assume Python/JS fluency, not Solidity mastery, to capture the AI-developer influx.

### Track A — Beginner: "EVM on Avalanche"
- **Duration:** 3 weeks (part-time, ~6 hrs/week)
- **Prerequisites:** Basic JavaScript or Python; no blockchain required.
- **Curriculum:**
  - Wk1 — Wallets, Core/MetaMask, Fuji testnet, faucet, reading Snowtrace; mental model of accounts/gas/finality. First contract deploy with Remix.
  - Wk2 — Solidity essentials (ERC-20, ERC-721), Hardhat/Foundry project on Fuji, testing, verification on Snowtrace.
  - Wk3 — Avalanche's shape: C-Chain vs. X/P-Chain, what an L1 is and *why* it exists, first read of the Builder Hub L1 Toolbox.
- **Final project:** Deploy and verify a token + a minimal dApp frontend on Fuji.
- **Demo day:** "My first Avalanche dApp" lightning demos (2 min each).

### Track B — Intermediate: "Multi-chain Avalanche"
- **Duration:** 4 weeks
- **Prerequisites:** Track A or existing Solidity experience.
- **Curriculum:**
  - Wk1 — Launch a local L1 with Avalanche-CLI; anatomy of Subnet-EVM config (fees, precompiles, gas limits per ACP-176/224).
  - Wk2 — ICM/Teleporter: send your first cross-L1 message; understand AWM signatures and relayers.
  - Wk3 — ICTT: bridge a token home→remote; debug a stuck transfer.
  - Wk4 — Deploy the L1 to Fuji; wire a relayer; ship a two-chain demo.
- **Final project:** A dApp spanning two L1s that passes a message and moves a token.
- **Demo day:** "It works across chains" — judged on a *live* cross-chain action on stage.

### Track C — Advanced: "L1 Architect"
- **Duration:** 6 weeks
- **Prerequisites:** Track B; comfortable with Solidity + devops basics.
- **Curriculum:** custom precompiles; ACP-99 validator-manager contracts (PoA→PoS migration); dynamic fees (ACP-103/176/283); custom gas token; ACP-77 sovereignty model; running/monitoring validators; upgrade choreography; disaster/rollback drills.
- **Final project:** A production-shaped L1 with a custom precompile, a PoS validator manager, and ICM to C-Chain — deployed to Fuji with monitoring.
- **Demo day:** Architecture review panel — defend your L1 design choices to senior engineers.

### Track D — AI Builder
- **Duration:** 5 weeks
- **Prerequisites:** Python/JS; LLM API familiarity. **No deep Solidity required** (we bridge it).
- **Curriculum:**
  - Wk1 — The agentic-payments landscape: x402, ERC-8004, Kite/Agent Passport, MCP — how they fit on Avalanche.
  - Wk2 — Build an MCP server that reads an Avalanche L1 (balances, ICM messages, Snowtrace data).
  - Wk3 — Give an agent a wallet: session keys, spending limits, x402-style pay-per-call over stablecoins.
  - Wk4 — Agent identity/reputation with ERC-8004 registries.
  - Wk5 — Compose: an agent that pays for a service and settles on an Avalanche L1.
- **Final project:** An autonomous agent that discovers a service, pays via x402/stablecoin, and records reputation on-chain.
- **Demo day:** "Agents with wallets" — agents transacting live; prize for most autonomous end-to-end flow.

### Track E — DeFi Builder
- **Duration:** 5 weeks
- **Prerequisites:** Track A + Solidity comfort.
- **Curriculum:** AMMs and lending primitives on C-Chain; oracles; stablecoin integration; ICTT for cross-L1 liquidity; MEV/security basics; auditing mindset (given 2026's $942M hack toll, security is a *headline* module, not an afterthought); yield/RWA composability.
- **Final project:** A DeFi primitive that sources liquidity or collateral across two L1s via ICTT.
- **Demo day:** TVL-on-testnet challenge + a live audit-the-neighbor exercise.

### Track F — Infrastructure Engineer
- **Duration:** 6 weeks
- **Prerequisites:** Track C or strong backend/devops background.
- **Curriculum:** AvalancheGo internals; running validators at scale; relayer operations and incentives; indexing (Avalanche SDK typed data, custom indexers); RPC/node ops; observability; AvaCloud vs. self-hosted trade-offs; ACP process participation.
- **Final project:** A monitored, incentivized relayer service between three L1s with dashboards and alerting.
- **Demo day:** Chaos-day — instructors inject failures; teams demonstrate resilience.

### Track G — Enterprise Builder
- **Duration:** 5 weeks
- **Prerequisites:** Track B; interest in institutional use.
- **Curriculum:** Evergreen L1s and permissioned validator sets; KYC/allowlist patterns; RWA tokenization lifecycle (issuance→transfer→redemption); eERC for confidential balances with auditor keys; compliance narratives (BUIDL/BENJI case studies); integrating with custody/institutional flows.
- **Final project:** A permissioned RWA token on an Evergreen-style L1 with eERC confidentiality and an auditor role.
- **Demo day:** "Pitch to the CFO" — demo + a one-page compliance/architecture memo.

### Track H — Privacy Builder
- **Duration:** 4 weeks
- **Prerequisites:** Track B; basic cryptography curiosity.
- **Curriculum:** eERC deep dive (zk-SNARKs + homomorphic encryption, standalone vs. converter); client-side proof generation; designated-auditor compliance; secp256r1/passkeys (ACP-204); provable randomness (ACP-113); privacy UX pitfalls.
- **Final project:** A confidential payments app using eERC with a working auditor-disclosure flow.
- **Demo day:** "Private but provable" — show a transfer that's hidden to the public yet auditable on demand.

### Track I — Agent Engineer (advanced AI)
- **Duration:** 6 weeks (capstone track; can follow Track D)
- **Prerequisites:** Track D + Track B.
- **Curriculum:** multi-agent systems and A2A; ERC-8004 identity/reputation/validation in depth; x402 facilitators and settlement; verifiable AI (proving an agent did what it claims); confidential agent state via eERC; deploying an agent-native L1 (Kite-style patterns); agent security and key management.
- **Final project:** A multi-agent marketplace on an Avalanche L1 where agents discover, negotiate, pay, and build reputation autonomously.
- **Demo day:** "The agent economy" — a live marketplace of student agents trading with each other; prize for emergent behavior.

---

# Part 4 — Workshop designs

Workshops are the top of the funnel — they must produce a *shipped artifact* in the room, or attendees forget everything by Monday. Each below lists objectives, prerequisites, live-coding sections, hands-on labs, and the outcome.

## 2-hour workshops (single sharp skill)

**W1 — "Send your first cross-chain message" (ICM in 120 minutes)**
- Objectives: understand AWM→ICM; send and receive a Teleporter message.
- Prereqs: can deploy a Solidity contract.
- Live coding (60 min): deploy sender + receiver on two Fuji L1s; call `sendCrossChainMessage`.
- Lab (45 min): attendees modify the payload and add a receipt handler.
- Outcome: a working cross-L1 "hello message" they can screenshot.

**W2 — "Give your AI agent a wallet" (x402 + stablecoin pay-per-call)**
- Objectives: implement an HTTP-402 pay-per-request flow an agent can satisfy.
- Prereqs: Python/JS, an LLM key.
- Live coding: a paid API endpoint returning 402; an agent that pays and retries.
- Lab: add a spending limit / session key.
- Outcome: an agent that autonomously pays for a call.

**W3 — "Confidential tokens in 2 hours" (eERC quickstart)**
- Objectives: deploy an eERC token; do a hidden transfer; disclose to an auditor.
- Live coding: standalone eERC deploy; client-side proof; transfer.
- Lab: wire the auditor key and reveal a balance.
- Outcome: a private-but-auditable transfer on testnet.

## Half-day workshops (~4 hours, a small system)

**W4 — "Launch an L1 before lunch"**
- Objectives: go from zero to a running L1 on Fuji with ICM to C-Chain.
- Live coding: Avalanche-CLI L1 create → deploy → configure fees/precompiles → relayer.
- Lab: bridge a token via ICTT to C-Chain.
- Outcome: attendees' own named L1, live on Fuji, moving a token.

**W5 — "Build an MCP server for Avalanche"**
- Objectives: expose on-chain data and actions to any MCP-speaking AI host.
- Live coding: MCP server exposing balance reads, Snowtrace queries, and an ICM-send tool.
- Lab: connect it to Claude/Cursor and drive a chain action by prompt.
- Outcome: a working Avalanche MCP server on GitHub.

## Full-day workshops (~7 hours, an integrated build)

**W6 — "The Agent Commerce Stack on Avalanche"**
- Morning: x402 payments + ERC-8004 identity/reputation.
- Afternoon: compose into a marketplace where an agent discovers, pays, and rates a service; settle on an L1.
- Outcome: an end-to-end agent-commerce demo.

**W7 — "Institutional RWA day"**
- Morning: Evergreen/permissioned L1, allowlists, tokenize an asset.
- Afternoon: add eERC confidentiality + auditor; write the compliance one-pager.
- Outcome: a permissioned, confidential RWA token + memo — a genuine enterprise artifact.

## Weekend bootcamps (2 days, ship-a-project)

**W8 — "Zero to L1 dApp" (Sat–Sun)**
- Day 1: EVM refresher → L1 launch → ICM.
- Day 2: build a two-chain application → ICTT → frontend → deploy.
- Outcome + demo: teams present a live multi-L1 dApp Sunday evening; direct on-ramp into Track C or a hackathon.

**W9 — "Agent Economy Weekend"**
- Day 1: agent wallets, x402, MCP server.
- Day 2: ERC-8004 identity, multi-agent marketplace, autonomy.
- Outcome + demo: a live agent marketplace; top teams get hackathon mentorship and grant intros (Codebase/Retro9000).

---

# Part 5 — Online event ideas

Online events keep the community warm between in-person moments and scale globally at near-zero cost. The mistake most programs make is running only "AMA-shaped talking." Mix *talking* formats with *building* formats.

- **X/Twitter Spaces — "This Week in ACPs."** A recurring 30-min space walking through newly Proposed/Activated ACPs (e.g., dynamic fees, epoched views, account abstraction) and what they mean for builders. Positions us as the place developers go to understand the roadmap. Cadence: weekly.
- **Technical AMA — with L1 teams.** Bring on a team that shipped a real L1 (a game chain, Kite-style agent chain, an RWA deployment) to answer "how did you actually do it." Cadence: biweekly.
- **Architecture Review Sessions.** Community members submit an L1/dApp architecture; a panel critiques live. This is the single highest-signal format for intermediate→advanced developers and creates reusable recordings. Cadence: monthly.
- **Live Build Sessions ("Build With Me").** A DevRel engineer builds a small thing end-to-end on stream — an MCP server, an ICM demo, an eERC transfer — no edits, real errors, real debugging. Authenticity is the product. Cadence: weekly.
- **Open Office Hours.** Drop-in debugging; screen-share your stuck relayer. Converts frustration (Part 1.4) into retention. Cadence: 2×/week.
- **Builder Roundtables.** Small, curated, off-the-record founder/dev discussions on a theme (agent commerce, RWA compliance, privacy UX). Feeds product feedback back to Ava Labs and builds loyalty. Cadence: monthly.
- **New: "Ship-30" async challenges.** A monthly 30-day build prompt (e.g., "ship an MCP server for an Avalanche L1") with a Discord cohort and a demo-day finale. Turns online audiences into builders, not just viewers.

---

# Part 6 — Hackathon preparation program

Goal: not "attend hackathons" but **place and ship**. Avalanche hackathon energy flows toward ICM-powered multi-chain apps, agent/AI projects, and eERC/privacy — because those are differentiated and judges reward them. Prep should manufacture that.

**The 4-week "Hackathon Ready" program:**

- **Week 1 — Fundamentals sprint + team formation.** Compress Tracks A/B essentials: everyone must independently deploy an L1 and send one ICM message. Teams form around a *track theme* (agents, RWA/privacy, DeFi, infra), not a vague idea.
- **Week 2 — Pattern library.** Teach the "winning primitives": a cross-L1 action, an agent-with-a-wallet, a confidential transfer, an MCP integration. Every team clones and runs at least two reference repos so they start a hackathon from a working base, not a blank page.
- **Week 3 — Scoping and demo craft.** The #1 reason good projects lose is a broken or confusing live demo. Teach ruthless scoping (one crisp on-chain action on stage), a 2-minute pitch structure, and a demo-failure contingency (recorded fallback). Mock judging with real rubric.
- **Week 4 — Dry-run hackathon (48h).** A full internal mini-hackathon with mentors on call. Judge it exactly like the real thing. Winners get intros to **Codebase** (incubator, $50k stipends + prize pool), **Retro9000** (retroactive grants, up to $40M program), and **InfraBuidl**/Blizzard/Innovation House as fit.

**Ongoing scaffolding:**
- A maintained **starter-kit monorepo** (L1 + ICM + eERC + agent templates) so no team ever starts cold.
- A **mentor bench** of past winners and DevRel engineers on Discord during events.
- A **"judge's-eye" rubric** published in advance: differentiation on Avalanche primitives is explicitly rewarded — a generic ERC-20 dApp scores low; a project that *needs* ICM/L1/eERC scores high.

**Opinionated stance:** don't send students to hackathons to build generic DeFi forks. Coach them to build the thing that *can only be built well on Avalanche* — a sovereign L1 with custom rules, a live cross-chain action, or a confidential/agentic flow. That is how a program builds a reputation for winning.

---

# Part 7 — Emerging topics to teach ahead of the curve (12–24 months)

These are under-taught today and, in my judgment, will be mainstream developer skills by 2027–2028. I'm ranking by conviction.

1. **Agentic payments as a first-class stack (x402 + Agent Passport + stablecoin settlement).** The data is already screaming — tens of thousands of agents, hundreds of millions of transactions in early 2026, and an AI-payments L1 (Kite) live on Avalanche. Whoever teaches "how to give an agent money safely" first owns the next developer cohort. **Highest conviction.**
2. **ERC-8004 / verifiable agent identity & reputation.** As agents transact across orgs, trust infrastructure becomes mandatory. Teach the three registries now while the standard is still malleable.
3. **eERC and compliant on-chain privacy.** "Confidential but auditable" is the exact shape institutions need. This is a durable, Avalanche-distinctive skill — not a fad.
4. **Programmable compliance.** Allowlists, transfer restrictions, jurisdiction logic, and auditor roles baked into token/L1 logic. RWAs force this; almost nobody teaches it as a discipline.
5. **MCP as the AI↔chain bridge.** Building MCP servers that let any AI host read and act on Avalanche will be table stakes. Cheap to teach, high leverage.
6. **Verifiable AI / proof-of-inference.** Proving an agent actually ran the model/action it claims. Early, but foundational to trust in autonomous finance.
7. **Autonomous finance / agent-run treasuries.** Agents managing capital under cryptographic policy constraints — the natural convergence of DeFi + agents + eERC.
8. **Confidential computing + ZK application patterns** beyond eERC (private RWA, private order flow).
9. **Account abstraction & passkeys (ACP-204/209)** as the UX layer that makes agent and consumer apps usable.
10. **Agent commerce protocols / A2A marketplaces.** The economic layer where agents discover and pay each other — the capstone that ties 1–9 together.

**The through-line:** eight of these ten sit at the intersection of **AI agents × payments × privacy/compliance**. That intersection is Avalanche's best strategic wedge (native ICM + eERC + cheap sovereign L1s + a live agent-payments chain), and it's where I would concentrate "ahead-of-the-curve" teaching.

---

# The prioritized one-year roadmap

*"If we had only one year to educate thousands of developers on Avalanche, what do we teach first, second, and third?"*

The organizing logic: **teach the distinctive core first (so builders can do what only Avalanche does), ride the highest-growth wave second (to pull in net-new developers and win hackathons), and open the specialist frontier third (to convert the best builders into ecosystem leaders).** Generic Solidity is assumed/fast-tracked throughout, never the headline.

### FIRST (Months 1–4) — The Avalanche Core Muscles
**Teach: L1 launch + ICM/Teleporter + ICTT.**
Why first: these are simultaneously the highest educational value and the highest differentiation. A developer who can launch an L1 and pass a live cross-chain message can do something they cannot do on any other stack, and every downstream track depends on it. This is also where drop-off is worst today (Part 1.4), so fixing it first raises the ceiling for everything else.
- Vehicles: Beginner + Intermediate tracks; workshops W1, W4; "Build With Me" and Office Hours online; a maintained starter-kit repo.
- Target: thousands reached; every graduate has shipped a two-L1 app on Fuji.
- Success metric: # of learners who deploy an L1 and land an ICM message; starter-repo forks.

### SECOND (Months 4–8) — The AI-Agent Wave
**Teach: agentic payments (x402 + agent wallets), MCP-for-Avalanche, ERC-8004, and the Kite-style agent-L1 pattern.**
Why second: this is where the *new* developers are (the AI-native influx who don't yet care about crypto), where 2026–2027 hackathon prizes concentrate, and where Avalanche has a live flagship (Kite) to point at. It builds directly on the Month 1–4 L1/ICM foundation. Moving too early here (before people can run an L1) produces demos that can't stand up; moving here second is the sweet spot.
- Vehicles: AI Builder + Agent Engineer tracks; workshops W2, W5, W6; weekend bootcamp W9; "Agent Economy" hackathon prep and a flagship AI×Web3 hackathon + demo day.
- Target: capture the AI-developer segment; produce marquee agent demos.
- Success metric: # of agents deployed with wallets; hackathon projects using x402/ERC-8004; MCP servers published.

### THIRD (Months 8–12) — The Institutional & Privacy Frontier
**Teach: eERC/compliant privacy, RWA/Evergreen tokenization, programmable compliance, Infrastructure Engineering.**
Why third: these are higher-value but lower-volume, and they *require* the earlier foundations (you can't teach confidential RWA transfer without L1s + tokens + ICM). This is the "convert your best builders into ecosystem leaders and land enterprise" phase. It also matures the community into the segments where Avalanche's institutional traction (BUIDL, BENJI, JPMorgan) creates real jobs and funded projects.
- Vehicles: Privacy, Enterprise, Infrastructure, and Advanced (L1 Architect) tracks; workshops W3, W7; Architecture Review Sessions and Builder Roundtables; enterprise demo days ("Pitch to the CFO").
- Target: a cohort of deep specialists; enterprise/RWA pipeline; grant-ready teams.
- Success metric: # of permissioned/confidential deployments; teams entering Codebase/Retro9000; enterprise pilots.

### The single sentence to run the year on
**Teach people to launch sovereign L1s and message between them first; teach them to give AI agents wallets second; teach them confidential, compliant, institutional-grade finance third — and at every stage, reward the thing that can only be built well on Avalanche.**

---

## Sources

- [Avalanche9000 / Etna — Builder Hub](https://build.avax.network/academy/avalanche-l1/avalanche-fundamentals/03-multi-chain-architecture-intro/03a-etna-upgrade) · [Etna sovereignty blog](https://www.avax.network/about/blog/etna-enhancing-the-sovereignty-of-avalanche-l1-networks) · [The Block: Avalanche9000 live](https://www.theblock.co/post/331101/anticipated-avalanche9000-upgrade-goes-live-reducing-costs-and-making-it-easier-to-launch-avalanche-subnets) · [Avalanche/L1s in 2026 explainer](https://eco.com/support/en/articles/12168599-what-is-avalanche-avax-l1s-and-subnets-in-2026)
- [Avalanche Community Proposals (ACPs) repo](https://github.com/avalanche-foundation/ACPs) · [ACPs on Builder Hub](https://build.avax.network/docs/acps)
- [ICM / ICTT — Builder Hub](https://build.avax.network/docs/cross-chain/interchain-token-transfer/overview) · [icm-contracts](https://github.com/ava-labs/icm-contracts) · [avalanche-interchain-token-transfer](https://github.com/ava-labs/avalanche-interchain-token-transfer) · [Team1: ICM & ICTT](https://www.team1.blog/p/avalanche-icm-and-ictt-powering-native)
- [AvaCloud unveils eERC](https://www.avax.network/about/blog/avacloud-unveils-eerc-token-standard) · [EncryptedERC repo](https://github.com/ava-labs/EncryptedERC) · [eERC docs](https://docs.avacloud.io/encrypted-erc/welcome) · [Academy: Encrypted ERC](https://build.avax.network/academy/blockchain/encrypted-erc)
- [x402 (Coinbase)](https://www.coinbase.com/developer-platform/discover/launches/x402) · [x402 docs](https://docs.cdp.coinbase.com/x402/welcome) · [x402 Foundation / Cloudflare](https://blockeden.xyz/blog/2026/03/05/x402-foundation-ai-payment-internet/)
- [ERC-8004 (EIP)](https://eips.ethereum.org/EIPS/eip-8004) · [ERC-8004 explainer](https://eco.com/support/en/articles/13221214-what-is-erc-8004-the-ethereum-standard-enabling-trustless-ai-agents) · [awesome-erc8004](https://github.com/sudeepb02/awesome-erc8004)
- [Kite (GoKite) — Payments Layer for the Agent Economy](https://gokite.ai/) · [Kite docs](https://docs.gokite.ai/) · [Kite mainnet on Avalanche](https://www.edgen.tech/news/post/kite-mainnet-targets-33-trillion-market-with-ai-agent-payments-on-avalanche)
- [MCP → Agentic AI Foundation](https://aaif.io/blog/mcp-is-growing-up/) · [MCP ecosystem 2026](https://www.mcp-conference.com/resources/mcp-ecosystem-2026)
- [RWA on Avalanche / Evergreen (institutional)](https://metamask.io/news/real-world-asset-tokens-what-crypto-wallet-users-need-to-know-in-2026) · [RWA market Q1 2026](https://investax.io/blog/q1-2026-real-world-asset-tokenization-market-report)
- [Avalanche Academy / Builder Hub](https://build.avax.network/academy) · [L1 Toolbox](https://build.avax.network/tools/l1-toolbox) · [builders-hub repo](https://github.com/ava-labs/builders-hub) · [Cascade / Team1 Developer Hub](https://cascade.team1.network/developers)
- [Retro9000](https://retro9000.avax.network/) · [Retro9000 grantees](https://www.avax.network/about/blog/avalanche-foundation-announces-first-retro9000-grantees) · [Codebase incubator](https://codebase.avax.network) · [Avalanche 2025 Year in Review (Team1)](https://www.team1.blog/p/avalanche-2025-year-in-review)
- [Avalanche DeFi TVL — DefiLlama](https://defillama.com/chain/avalanche) · [Team1: Ecosystem consolidation analysis](https://www.team1.blog/p/avalanche-ecosystem-analysis-consolidation)
