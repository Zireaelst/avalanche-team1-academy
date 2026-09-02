[⬅ Strategy](README.md)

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

[⬅ Part 2 · What to learn, ranked](02-what-to-learn-ranked.md) · [⬆ Strategy](README.md) · [Part 4 · Workshop designs ➡](04-workshop-designs.md)
