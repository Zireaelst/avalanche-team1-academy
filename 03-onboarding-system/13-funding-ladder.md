[⬅ Onboarding system](README.md)

---

## 13. The funding ladder — from quest to cap table

The grant "black box" is cliff (c). We replace it with a *visible ladder* where each rung has clear criteria and warm feedback.

```mermaid
flowchart LR
    Q["Quests + bounties<br/>$50-500<br/>instant, automated"] --> R["Retro9000<br/>retroactive grants<br/>ship first, get paid"]
    R --> I["InfraBuidl<br/>infra-focused grants"]
    Q --> H["Hackathon prizes<br/>$1k-25k"]
    H --> C["Codebase incubator<br/>$50k stipend + prize pool"]
    R --> C
    C --> BF["Blizzard Fund / VCs<br/>seed investment"]
    C --> IH["Innovation House<br/>deep incubation"]
    BF --> STARTUP["Funded startup<br/>real users"]

    classDef small fill:#1E222B,stroke:#E8A33D,color:#fff
    classDef big fill:#E84142,stroke:#B4302F,color:#fff
    class Q,R,I,H small
    class C,BF,IH,STARTUP big
```

| Rung | Amount | Criteria | Feedback promise |
|---|---|---|---|
| Quests & bounties | $50–500 | Auto-verified build | Instant |
| Retro9000 | Variable (large pool) | Measurable ecosystem impact, retroactive | Public voting + written rationale |
| Hackathon prizes | $1k–25k | Judged submission | Live judge feedback |
| InfraBuidl | Grant | Infra contribution | Reviewer call |
| Codebase | $50k + prize pool | Team + traction + fit | Interview + mentorship |
| Blizzard / VC | Seed+ | Product + market | Partner meetings |

**The feedback promise is the product.** Every rejected application gets a written reason and a "here's what would change our mind." Silence is the enemy; we ban it. A developer who gets a *no* with a reason keeps building; a developer who gets silence leaves for another ecosystem.

> **⚠️ Anti-pattern — "Apply and pray."** Grant programs that accept applications into a void and respond weeks later (or never) actively repel the exact builders they want. **Better:** published criteria, a visible ladder, application clinics baked into onboarding (week 12), and a *guaranteed written response with a reason*. Turnaround SLA on grant feedback, same as PR review.

---

[⬅ §12 · Community engagement](12-community-engagement.md) · [⬆ Onboarding system](README.md) · [§14 · Yearly DevRel calendar ➡](14-yearly-devrel-calendar.md)
