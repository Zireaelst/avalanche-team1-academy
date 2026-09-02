[⬅ Opportunity memo](README.md)

---

## 2. Avalanche Ecosystem Overview

### 2.1 The stack, at a glance

```mermaid
graph TD
    subgraph Primary["Primary Network (Mainnet backbone)"]
        C["C-Chain — EVM / Solidity<br/>ChainID 43114"]
        P["P-Chain — validators, L1 creation, staking"]
        X["X-Chain — native assets"]
    end

    subgraph L1s["Sovereign L1s (post-Avalanche9000)"]
        K["Kite AI — agent payments L1<br/>(PayPal Ventures)"]
        EV["Evergreen L1s — permissioned RWA<br/>(Apollo, JPMorgan Onyx, BlackRock pilots)"]
        Custom["Custom app/game/enterprise L1s"]
    end

    subgraph Interop["Interchain layer"]
        AWM["Avalanche Warp Messaging (AWM)<br/>low-level signing/verification"]
        ICM["ICM / Teleporter<br/>developer-friendly messaging"]
        ICTT["ICTT — interchain token transfer"]
    end

    subgraph Primitives["Differentiating primitives"]
        EERC["eERC — confidential + compliant transfers<br/>(zk-SNARKs + homomorphic encryption)"]
        FW["Firewood + streaming async execution<br/>(C-Chain performance)"]
    end

    P --> L1s
    C <--> ICM
    L1s <--> ICM
    AWM --> ICM --> ICTT
    EERC -.deployable on.-> C
    EERC -.deployable on.-> L1s
```
🟢 Structure verified against build.avax.network docs; ICM/AWM/ICTT relationships verified.

### 2.2 Sector maturity map

| Sector | Maturity | Evidence / Notes | Grade |
|---|---|---|---|
| EVM DeFi (C-Chain) | **Mature / partly saturated** | EVM-compatible, established protocols ported from Ethereum. Solana leads in consumer/DeFi *activity*. | 🟢 |
| Sovereign L1 launch | **Growing fast** | 99.9% cost cut post-Etna; "hundreds of L1s on testnet"; Retro9000 explicitly funding L1 launches. | 🟢 |
| Interchain messaging (ICM/ICTT) | **Growing, under-abstracted** | Audited, production-ready contracts exist, but the developer mental model is still complex. | 🟢/🟡 |
| RWA / institutional (Evergreen) | **Growing, high-value** | Evergreen L1s host Apollo, JPMorgan Onyx, BlackRock pilots; RWA on public chains >$31B (Jul 2026). | 🟢 |
| Confidential transfers (eERC) | **Experimental, under-tooled** | Standard shipped 2025, open-source, but tooling/adoption thin. Unique to Avalanche. | 🟢/🟡 |
| Agentic payments | **Emerging, hot** | Kite mainnet Apr 2026; x402 megatrend; strongest new demand signal. | 🟢 |
| Developer tooling | **In transition / gap** | **Avalanche CLI entered maintenance mode Dec 2025**; Console + TypeScript SDK are the new path but young. AI-native tooling thin (one notable community MCP server). | 🟢 |
| Privacy infra beyond eERC | **Experimental** | 1RPC (TEE-attested relay), Cascade onboarding; fragmented. | 🟡 |
| Consumer / social / gaming | **Underserved vs Solana** | Solana leads consumer app activity; Avalanche stronger in modular/enterprise niche. | 🟡 |

---

[⬅ §1 · Executive summary](01-executive-summary.md) · [⬆ Opportunity memo](README.md) · [§3 · Competitive landscape ➡](03-competitive-landscape.md)
