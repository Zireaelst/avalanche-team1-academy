[⬅ Curriculum](../README.md)

---

## Module 4 — Avalanche-CLI & launching your first L1

**Session:** 2.5 hours · **Prerequisites:** Module 1 (Module 2 helpful).

### Learning objectives
- Install **Avalanche-CLI** and understand the local → Fuji → mainnet lifecycle.
- Create a **Subnet-EVM** L1: configure chain ID, gas token, fees, and precompiles.
- Run the L1 locally, then deploy it to **Fuji**.
- Understand why an L1 (vs. C-Chain): custom rules, fees, permissions, no shared congestion.

### Hands-on lab (live)
1. `avalanche blockchain create mychain` → walk through Subnet-EVM config (chain ID, token symbol, fee config).
2. `avalanche blockchain deploy` locally; connect a wallet to the local L1; deploy the Module-2 token *to your own chain*.
3. Deploy the L1 to **Fuji**; add it to the wallet; confirm it validates.
4. Tour the **L1 Toolbox** on the Builder Hub.

### Homework
- Recreate your L1 with a **custom gas token** and a different fee config; document the choices in the repo README.
- Write a paragraph: "For my capstone idea, do I need an L1 or is C-Chain enough? Why?"

### Mini-project
**"My sovereign chain"** — a named Fuji L1 with a custom gas token and a contract deployed to it. Screenshot of it validating + explorer link.

### Recommended resources
- Avalanche-CLI: https://github.com/ava-labs/avalanche-cli
- L1 Toolbox: https://build.avax.network/tools/l1-toolbox
- Multi-chain architecture (Academy): https://build.avax.network/academy/avalanche-l1

### Common mistakes & misconceptions
- **"An L1 is just a slower fork."** No — it's a sovereign chain with its own validators, rules, and gas token.
- **Launching an L1 when C-Chain would do.** Teach the *decision*, not just the mechanics (homework forces this).
- **Chain-ID collisions / wallet confusion** across local vs Fuji L1s.
- **Forgetting the L1 needs its own gas** — funding the deployer on the new chain.

### Expected outcomes ✅
Learner can launch, configure, and deploy a sovereign L1 to Fuji and reason about *when* to. **This is the differentiated-activation moment** — the thing they can't do on other stacks.

---

[⬅ Module 3 · dApp frontend](module-03-dapp-frontend.md) · [⬆ Curriculum](../README.md) · [Module 5 · Cross-chain messaging (ICM) ➡](module-05-interchain-messaging-icm.md)
