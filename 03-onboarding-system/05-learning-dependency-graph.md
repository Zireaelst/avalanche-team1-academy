[⬅ Onboarding system](README.md)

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

[⬅ §4 · 30/60/90-day roadmap](04-30-60-90-day-roadmap.md) · [⬆ Onboarding system](README.md) · [§6 · Content matrix (audience × path) ➡](06-content-matrix.md)
