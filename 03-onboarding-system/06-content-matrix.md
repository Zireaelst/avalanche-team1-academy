[⬅ Onboarding system](README.md)

---

## 6. Content matrix — audience × path

Five audiences arrive with different starting points and goals. Routing them to the same "Blockchain 101" is the fastest way to bore the experienced and drown the beginners. This matrix is the router.

| Audience | Skip | Start at | Core path (weeks) | Specialization | First win we aim for | Grant target |
|---|---|---|---|---|---|---|
| **Students / new devs** | nothing | Wallets + Solidity | Full 30-day trunk → OSS | Pick after week 7 | Deploy + first PR | Retro9000 small |
| **AI / ML engineers** | Solidity depth | dApp + wallet mental model | Trunk-lite → **Agent + wallet** fast | Agent Engineer (x402, ERC-8004, MCP) | Agent that pays via x402 | Hackathon → Codebase |
| **Solidity / EVM devs** | Solidity, wallets | **L1 + ICM directly** | 2-week accelerator | L1 Architect / DeFi | Cross-L1 app | InfraBuidl / Retro9000 |
| **Backend / infra engineers** | Solidity depth | C-Chain model + CLI | Trunk → **Relayer/Infra** | Infrastructure Engineer | Running L1 + relayer | InfraBuidl |
| **Enterprises / institutions** | consumer DeFi | Evergreen + permissioning | Guided pilot track | Enterprise (RWA + eERC) | Permissioned confidential token | Direct BD / AvaCloud |

```mermaid
flowchart TD
    Q{"What's your background?"}
    Q -->|"Student / new"| S["Full trunk<br/>30-day cohort"]
    Q -->|"AI / ML"| AI["Trunk-lite →<br/>Agent Engineer"]
    Q -->|"Solidity / EVM"| SOL["2-wk L1+ICM<br/>accelerator"]
    Q -->|"Backend / infra"| BE["Trunk →<br/>Infra Engineer"]
    Q -->|"Enterprise"| ENT["Guided pilot →<br/>RWA + eERC"]

    S --> G{"Goal?"}
    AI --> G
    SOL --> G
    BE --> G
    G -->|"Job / bounties"| J["OSS + certification"]
    G -->|"Build a product"| P["Hackathon → grant → Codebase"]
    G -->|"Contribute"| C["Maintainer track"]
    ENT --> BD["Solutions team + AvaCloud"]

    classDef q fill:#E84142,stroke:#B4302F,color:#fff
    classDef n fill:#1E222B,stroke:#E84142,color:#fff
    class Q,G q
    class S,AI,SOL,BE,ENT,J,P,C,BD n
```

**The 60-second router** on the portal home is literally this decision tree, rendered as five buttons. A developer answers two questions and lands on a personalized path. **No one sees a generic syllabus.**

> **⚠️ Anti-pattern — "One curriculum for all."** A single linear course insults the Solidity veteran and loses the student. **Better:** the router above. Same underlying content library, five entry points, aggressive "skip if you know this" checkpoints with a 3-question challenge to test out.

---

[⬅ §5 · Learning dependency graph](05-learning-dependency-graph.md) · [⬆ Onboarding system](README.md) · [§7 · Builder Quest system ➡](07-builder-quest-system.md)
