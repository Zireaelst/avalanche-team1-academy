[⬅ Opportunity memo](README.md)

---

## 12. Founder Recommendation — build exactly ONE

> ### **"Verdant" — the Confidential Settlement & Compliance Layer for the Agent Economy on Avalanche**
> *(name is a placeholder)*

An open-core SDK + protocol that gives any agent, dApp, or enterprise on Avalanche a single integration for: **(1)** verifiable agent identity & reputation (ERC-8004-aligned, portable across Avalanche L1s via ICM), **(2)** x402-compatible stablecoin payment rails, **(3)** eERC confidential settlement, and **(4)** programmable compliance — spend limits, human kill-switch, selective disclosure, auditor view-keys, and travel-rule/reporting hooks.

Positioning in one line: **x402 is the rails, Kite is a chain, ERC-8004 is the identity spec — Verdant is the confidential, compliant settlement layer that makes agent money safe for enterprises, and it can only be built this well on Avalanche.**

### Why this product wins
It sits at the intersection of the three strongest verified signals (agent commerce, RWA/institutional, confidential transfers), monetizes the one primitive competitors lack (eERC), and turns Avalanche's structural advantages into an enterprise product rather than another dev tool. It scores highest across every weighted criterion (§7).

### Why now
x402 (May 2025), ERC-8004 (Aug 2025), eERC (2025), and Kite mainnet (Apr 2026) all landed inside ~12 months, and the CLI-to-Console tooling transition means the developer surface is unsettled. The compliance/confidentiality layer for agent money is a **2026 land-grab that no one has claimed.** 🟢/🔴 (timing bet)

### Why Avalanche, and why not another ecosystem
Only Avalanche offers **native confidential transfers (eERC) + cheap sovereign/permissioned L1s (Evergreen) + native interchain messaging (ICM) + a marquee agent-payment L1 (Kite)** in one place. On Ethereum/Base/Solana/Sui you would have to *invent* the confidentiality primitive — the exact thing enterprises require for payroll, B2B, and RWA agent flows. This product is **strictly better on Avalanche.** 🟢

### MVP scope (ship in ~90 days)
Open-source SDK + contracts on Fuji then C-Chain: bind an agent identity → accept an x402 payment → settle confidentially via eERC → enforce a spend policy (budget + kill-switch) → expose an auditor view-key. Plus an **MCP server + "confidential agent payment in 15 minutes" template** so it's adoptable inside AI coding workflows.

### Technical architecture
```mermaid
graph TD
    Agent["AI Agent / dApp / Enterprise system"] -->|MCP / SDK| Verdant["Verdant SDK"]
    Verdant --> ID["Identity module<br/>(ERC-8004-aligned registry)"]
    Verdant --> PAY["x402 payment adapter<br/>(USDC / stablecoin)"]
    Verdant --> SETTLE["eERC confidential settlement<br/>(zk-SNARK + homomorphic)"]
    Verdant --> POL["Spend-policy engine<br/>(budgets, kill-switch, approvals)"]
    Verdant --> COMP["Compliance module<br/>(selective disclosure, view-keys, travel-rule)"]
    ID -.portable via.-> ICM["ICM / Teleporter"]
    ICM --> C["C-Chain"]
    ICM --> Kite["Kite L1"]
    ICM --> EV["Evergreen L1s (RWA)"]
    COMP --> SAAS["Managed compliance/audit SaaS<br/>(hosted keys, reporting, SLAs) — MONETIZATION"]
```

### Business model (open-core)
Free, permissive open-source SDK/contracts (grant-funded, adoption engine). Revenue from the **managed plane**: hosted view-key/disclosure management, compliance reporting & audit exports, observability, enterprise SLAs, and usage-based settlement fees on the confidential rail. Enterprise/RWA contracts are the high-ACV tier.

### Open-source strategy
Permissive-licensed core → maximize Retro9000 retroactive rewards, integration gravity, and trust. Publish the identity binding + x402↔eERC settlement adapter as reference standards to become the *default* way agents settle confidentially on Avalanche.

### 90-day roadmap
Weeks 1–3: architecture + 2–3 design partners (an agent team, a merchant, an enterprise/RWA contact); InfraBUIDL/Retro9000 applications. Weeks 4–8: SDK v0 + contracts on Fuji (identity + x402 + eERC settle + spend policy). Weeks 9–12: MCP server + template, auditor view-key, first paid pilot commitment, hackathon sponsorship.

### 12-month roadmap
See §9: mainnet beta → cross-L1 via ICM → compliance module + SOC2 path → enterprise/RWA expansion (Opportunity #2) → managed SaaS GA → Series A on traction.

### First five hires
1. **Founding protocol/ZK engineer** (eERC + circuits + settlement).
2. **Full-stack SDK/DevEx engineer** (SDK, MCP server, templates).
3. **Applied cryptography / compliance engineer** (selective disclosure, view-keys, travel-rule).
4. **Founding GTM / ecosystem lead** (design partners, grants, Avalanche + Kite + enterprise BD).
5. **Solidity/ICM engineer** (cross-L1, spend-policy contracts, audits).

### Biggest execution risks (and mitigations)
- **Kite/Coinbase move up-stack** → move fast on the *confidential + compliance* wedge they don't own; partner with Kite rather than compete on rails.
- **eERC integration complexity/audit burden** → hire ZK depth early; lean on ava-labs' open-source EncryptedERC; prioritize a security audit before mainnet.
- **Enterprise sales cycle length** → fund the early phase with grants + agent/merchant pilots while nurturing slower RWA deals.
- **Regulatory divergence** → design disclosure to be jurisdiction-configurable from day one.

---

[⬅ §11 · Risk analysis & self-critique](11-risk-and-self-critique.md) · [⬆ Opportunity memo](README.md) · [§13 · Future trends (2026–2028) ➡](13-future-trends.md)
