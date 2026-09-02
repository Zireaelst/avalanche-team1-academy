[⬅ Onboarding system](README.md)

---

## 0. The portal at a glance (information architecture)

This is the sitemap. Build the portal in this shape; every later section maps to one of these pages.

```mermaid
flowchart TD
    Home["🏔️ Builder Portal Home"]
    Home --> Start["Start Here<br/>60-second router"]
    Home --> Paths["Learning Paths"]
    Home --> Quests["Builder Quests<br/>+ XP system"]
    Home --> OSS["Open Source Hub"]
    Home --> Events["Events & Calendar"]
    Home --> Grants["Funding Ladder"]
    Home --> Mentor["Mentorship"]
    Home --> Certs["Certifications"]
    Home --> Dash["My Builder Dashboard"]

    Paths --> P1["By audience:<br/>student · AI eng · Solidity<br/>backend · enterprise"]
    Quests --> Q1["Quest tracks tied<br/>to real repos"]
    OSS --> O1["Good-first-issues<br/>curated + labeled"]
    Grants --> G1["Quest → Hackathon →<br/>Codebase → Retro9000"]
    Dash --> D1["On-chain badges +<br/>streak + next action"]

    classDef hub fill:#E84142,stroke:#B4302F,color:#fff
    classDef page fill:#1E222B,stroke:#E84142,color:#fff
    class Home hub
    class Start,Paths,Quests,OSS,Events,Grants,Mentor,Certs,Dash page
```

**The single design rule that governs everything below:** *every page must end in a committable action.* No page is allowed to be "read-only." A developer should never finish a portal page without having deployed something, opened a PR, claimed a quest, or booked a session. Reading without shipping is where onboarding dies.

---

[⬆ Onboarding system](README.md) · [§1 · Philosophy ➡](01-philosophy.md)
