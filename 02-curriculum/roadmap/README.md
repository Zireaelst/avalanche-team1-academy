[⬅ Curriculum](../README.md)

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
