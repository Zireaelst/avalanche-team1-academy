[⬅ Onboarding system](README.md)

---

## 7. Project-based education & the Builder Quest system

Every learning unit is a **quest**: a small, real, verifiable build. Quests are chained into tracks, award XP, and mint an on-chain badge on completion. This replaces "lessons."

### 7.1 Quest anatomy

```mermaid
flowchart LR
    START["Quest brief<br/>real repo + goal"] --> DO["Build it<br/>starter kit provided"]
    DO --> VERIFY["Auto-verify<br/>on-chain check or test"]
    VERIFY -->|"pass"| XP["Award XP +<br/>mint badge"]
    VERIFY -->|"fail"| HINT["Hint + office-hours link"]
    HINT --> DO
    XP --> NEXT["Unlock next quest"]

    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    classDef win fill:#E84142,stroke:#B4302F,color:#fff
    class START,DO,VERIFY,HINT,NEXT n
    class XP win
```

**The critical feature: automated on-chain verification.** A quest isn't "mark complete" — the portal checks the chain (did you deploy the contract? did the ICM message land? did the agent make a payment?). This makes badges *earned*, not claimed, which makes them worth something.

### 7.2 Sample quest ladder (First-Build track)

| # | Quest | What you actually build | Verify | XP | Badge |
|---|---|---|---|---|---|
| 1 | Hello Avalanche | Deploy + verify a contract on Fuji | Contract exists on Snowtrace | 50 | Initiate |
| 2 | Mint something | ERC-20 or ERC-721 with a frontend | Token transfer observed | 75 | Token Smith |
| 3 | Your own chain | Launch a Fuji L1 via CLI | L1 is validating | 150 | Chain Founder |
| 4 | First message | Send an ICM message L1→C-Chain | Message received on dest | 200 | Multi-Chain Initiate |
| 5 | Move value | ICTT transfer + debug a stuck one | Remote mint observed | 200 | Bridge Builder |
| 6 | Go confidential *(branch)* | eERC transfer + auditor reveal | Encrypted transfer + disclosure | 250 | Privacy Adept |
| 6 | Give an agent money *(branch)* | x402 pay-per-call agent | Agent completes a paid call | 250 | Agent Wrangler |
| 7 | Contribute | Merge a PR to an ecosystem repo | PR merged | 300 | Contributor |

Quests 6 fork by specialization — the ladder respects the dependency graph and the content matrix.

> **⚠️ Anti-pattern — "Tutorials that only reproduce a finished repo."** Copy-paste tutorials produce zero retention because the learner never makes a decision. **Better:** quests give a *goal and a broken/partial starter*, not a finished answer. The learner must make real choices; the auto-verifier is the safety net. Struggle-with-a-net is where learning sticks.

---

[⬅ §6 · Content matrix (audience × path)](06-content-matrix.md) · [⬆ Onboarding system](README.md) · [§8 · Gamification ➡](08-gamification.md)
