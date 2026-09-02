[⬅ Onboarding system](README.md)

---

## 8. Gamification that isn't cringe

Gamification fails when points are meaningless. It works when the points are **reputation that follows you off-platform.** Our XP and badges are on-chain (dogfooding ERC-8004-style identity + eERC for private stats), so a builder's portal profile *is* a verifiable resume.

### 8.1 The progression system

```mermaid
flowchart LR
    T1["🥉 Initiate<br/>0-300 XP<br/>first builds"] --> T2["🥈 Contributor<br/>300-800 XP<br/>merged PRs"]
    T2 --> T3["🥇 Builder<br/>800-2000 XP<br/>hackathon + project"]
    T3 --> T4["💎 Core<br/>2000-5000 XP<br/>funded / maintainer"]
    T4 --> T5["🏔️ Ecosystem Leader<br/>5000+ XP<br/>mentors + speaks"]

    classDef t fill:#1E222B,stroke:#E84142,color:#fff
    classDef top fill:#E84142,stroke:#B4302F,color:#fff
    class T1,T2,T3 t
    class T4,T5 top
```

### 8.2 What XP unlocks (make tiers *matter*)

| Tier | XP | Unlocks (real, scarce, valuable) |
|---|---|---|
| 🥉 Initiate | 0–300 | Discord cohort, quest tracks, office hours |
| 🥈 Contributor | 300–800 | Bounty board access, mentor pairing, PR fast-lane review |
| 🥇 Builder | 800–2000 | Hackathon travel stipend priority, private founder Discord, grant clinic |
| 💎 Core | 2000–5000 | Direct line to Ava Labs eng, beta features, conference speaking slots, maintainer stipend eligibility |
| 🏔️ Leader | 5000+ | Mentor payouts, grant-review committee seat, event co-host, revenue-share on referred builders |

**The rule that keeps it honest:** XP is only awarded for **verifiable output** (deployed contracts, merged PRs, mentored hours, hackathon submissions). Never for attendance, tweets, or "engagement." The moment you award XP for likes, the whole system rots into a Discord-spam farm.

> **⚠️ Anti-pattern — "Points for engagement."** Loyalty-bot XP for messages and reactions trains people to spam, not build, and attracts airdrop farmers who evaporate. **Better:** XP exclusively for on-chain/GitHub-verifiable work. If it can't be proven by a contract, a merged PR, or a logged mentor session, it's worth zero.

### 8.3 Seasons & anti-farming

Run **seasons** (quarterly) so new builders can top a fresh leaderboard rather than facing an insurmountable OG wall. Keep a lifetime-reputation score (non-resettable, on-chain) *and* a seasonal score (competitive, resettable). Sybil resistance comes free from the on-chain verification: you can farm a leaderboard of tweets, but you can't farm 40 merged PRs.

---

[⬅ §7 · Builder Quest system](07-builder-quest-system.md) · [⬆ Onboarding system](README.md) · [§9 · Open-source contribution engine ➡](09-open-source-engine.md)
