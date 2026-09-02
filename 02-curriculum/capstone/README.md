[⬅ Curriculum](../README.md)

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
