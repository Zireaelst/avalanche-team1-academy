[⬅ Onboarding system](README.md)

---

## 12. Community engagement model

Community is the compounding asset. But "join our Discord" is not a strategy. The model:

```mermaid
flowchart TD
    subgraph Rhythms["Recurring rhythms"]
      R1["Weekly: Build With Me stream"]
      R2["Weekly: Office hours x2"]
      R3["Biweekly: Ship-it demo Fridays"]
      R4["Monthly: Architecture review"]
      R5["Quarterly: Season reset + hackathon"]
    end
    subgraph Spaces["Spaces by tier"]
      S1["Public Discord — everyone"]
      S2["Builder lounge — Builder+"]
      S3["Founder circle — Core+"]
    end
    Rhythms --> Belonging["Identity + belonging"]
    Spaces --> Belonging
    Belonging --> Retention["Long-term retention"]

    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    classDef win fill:#E84142,stroke:#B4302F,color:#fff
    class R1,R2,R3,R4,R5,S1,S2,S3 n
    class Belonging,Retention win
```

- **Demo Fridays are sacred.** A biweekly ritual where anyone shows what they shipped, builders-to-builders. It creates accountability (you want something to show) and belonging (your peers cheer). This single ritual does more for retention than any content.
- **Tiered spaces create aspiration.** The Founder circle being visible-but-locked gives Builders a reason to climb. Status is a retention lever; use it deliberately.

---

[⬅ §11 · Certification](11-certification.md) · [⬆ Onboarding system](README.md) · [§13 · Funding ladder ➡](13-funding-ladder.md)
