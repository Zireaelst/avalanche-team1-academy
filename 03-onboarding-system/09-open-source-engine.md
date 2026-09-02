[⬅ Onboarding system](README.md)

---

## 9. Open-source contribution engine

Stage 3 (first merged PR) is the highest-leverage, most-neglected stage in every ecosystem. Here's the machine to fix it.

```mermaid
flowchart TD
    CUR["Maintainers curate<br/>good-first-issues<br/>weekly"] --> LAB["Label by:<br/>difficulty · skill · est. time"]
    LAB --> BOARD["Contribution board<br/>in portal"]
    BOARD --> CLAIM["Dev claims issue<br/>auto-assigned mentor"]
    CLAIM --> WIP["Works with<br/>starter context + tests"]
    WIP --> PR["Opens PR"]
    PR --> SLA{"Reviewed within<br/>48h SLA?"}
    SLA -->|yes| MERGE["Merge → XP →<br/>Contributor badge"]
    SLA -->|no| ESC["Auto-escalate<br/>to DevRel"]
    ESC --> PR
    MERGE --> BOUNTY["Bigger bounty<br/>issue unlocked"]

    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    classDef win fill:#E84142,stroke:#B4302F,color:#fff
    class CUR,LAB,BOARD,CLAIM,WIP,PR,ESC,BOUNTY n
    class MERGE win
```

**The two non-negotiables that make OSS onboarding actually work:**

1. **A 48-hour PR-review SLA.** The #1 killer of first-time contributors is a PR that sits ignored for two weeks. We treat review latency as a P0 metric with auto-escalation. (This directly fills emotional cliff **(b)** from Section 2.1.)
2. **Curation is a paid job, not a hope.** Someone is paid to keep 20–30 genuinely-good, well-scoped, documented first issues live across ecosystem repos at all times. "Go find something to contribute" is not a program.

> **⚠️ Anti-pattern — "Throw them at the GitHub org."** Telling newcomers to "just contribute" to a 200-repo org with stale issues and no response guarantees produces nothing but discouragement. **Better:** a curated, labeled, mentored, SLA-backed contribution board. Contribution is a *designed funnel*, not an open invitation.

---

[⬅ §8 · Gamification](08-gamification.md) · [⬆ Onboarding system](README.md) · [§10 · Mentorship ➡](10-mentorship.md)
