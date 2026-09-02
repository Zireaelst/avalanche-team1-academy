[⬅ Curriculum](../README.md)

---

## Module 1 — Avalanche fundamentals & your first deploy

**Session:** 2 hours · **Prerequisites:** basic programming (any language), a laptop, a GitHub account. No blockchain experience.

### Learning objectives
- Explain, in one sentence each, what the **C-Chain, P-Chain, and X-Chain** do and why Avalanche splits them.
- Understand what an **Avalanche L1** is and when you'd want one (planting the seed for Module 4).
- Set up **Core wallet**, connect to **Fuji**, and get testnet AVAX from the faucet.
- Deploy and verify a first smart contract.

### The 20 minutes of theory we allow (and no more)
- **Three chains, three jobs:** C-Chain = smart contracts (EVM, where you'll live 90% of the time); P-Chain = coordinates validators, L1s, and staking; X-Chain = asset creation/transfers. Mental model: "C for Contracts, P for Platform, X for eXchange."
- **L1s in one line:** Avalanche lets you launch your *own* sovereign chain that Avalanche's validators help secure — cheap since the Avalanche9000/Etna upgrade. We'll build one in Module 4.
- **Finality:** sub-2-second and final — no "wait for confirmations" mental overhead.

### Hands-on lab (live, ~70 min)
1. Install **Core** (or MetaMask), add the **Fuji** network.
2. Claim testnet AVAX from the **Avalanche Faucet**.
3. Open **Remix**, write a 15-line `Greeter` contract, compile, deploy to Fuji.
4. Read/write to it from Remix; find the transaction on **Snowtrace** (testnet).
5. **Verify** the contract source on Snowtrace.

### Homework
- Redeploy the `Greeter` with a new feature (e.g., an owner-only setter) and paste the verified Snowtrace link in Discord.
- Read: Avalanche Academy "Avalanche Fundamentals" intro.

### Mini-project
**"Guestbook on Fuji"** — a contract where anyone can leave a message; deploy, verify, and share the address. First public artifact.

### Recommended resources
- Avalanche Academy — Fundamentals: https://build.avax.network/academy
- Builder Hub docs: https://build.avax.network/docs
- Faucet: https://faucet.avax.network · Snowtrace: https://snowtrace.io
- Core wallet: https://core.app

### Common mistakes & misconceptions
- **"I need to be on mainnet to be real."** No — everything in this course is Fuji. Mainnet costs money and teaches nothing extra early on.
- **Confusing the C-Chain with "Avalanche the whole thing."** The C-Chain is one chain of several; conflating them causes confusion in Module 4.
- **Forgetting to switch networks** in the wallet — the #1 "why did my deploy fail" cause.
- **Losing the private key / committing it to Git.** Establish the `.env` + `.gitignore` habit on day one.

### Expected outcomes ✅
Learner can independently deploy and verify a contract on Fuji, articulate the C/P/X split, and has one public on-chain artifact. **This is "First Build" activation.**

---

[⬆ Curriculum](../README.md) · [Module 2 · Smart-contract development ➡](module-02-smart-contract-development.md)
