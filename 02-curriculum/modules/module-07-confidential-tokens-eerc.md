[⬅ Curriculum](../README.md)

---

## Module 7 — Confidential tokens (eERC) & AvaCloud

**Session:** 2.5 hours · **Prerequisites:** Module 2.

### Learning objectives
- Understand **eERC (Encrypted ERC)**: confidential balances/amounts via zk-SNARKs + homomorphic encryption, with a **designated-auditor** compliance path.
- Deploy an eERC token (standalone or converter) and perform a hidden transfer.
- Wire the **auditor** role and demonstrate a compliant disclosure.
- Know what **AvaCloud** offers for launching/managing L1s without devops.

### Hands-on lab (live)
1. Deploy an eERC (standalone) on Fuji using the `EncryptedERC` reference.
2. Perform a transfer where amounts are encrypted; show that the public sees nothing.
3. Configure the auditor key; reveal a balance to the auditor to demonstrate compliance.
4. Tour **AvaCloud** — spin up a managed L1 in the portal (walkthrough).

### Homework
- Convert an existing ERC-20 into an eERC using the converter mode; document the client-side proof step.

### Mini-project
**"Private payroll"** — confidential salary transfers where amounts are hidden from the public but disclosable to a designated auditor. Privacy-with-compliance in one artifact.

### Recommended resources
- AvaCloud eERC announcement: https://www.avax.network/about/blog/avacloud-unveils-eerc-token-standard
- Encrypted ERC docs: https://docs.avacloud.io/encrypted-erc/welcome
- EncryptedERC repo: https://github.com/ava-labs/EncryptedERC
- Academy — Encrypted ERC: https://build.avax.network/academy/blockchain/encrypted-erc
- AvaCloud: https://www.avacloud.io

### Common mistakes & misconceptions
- **"Privacy means no compliance."** eERC is *confidential and auditable* — that's the whole point.
- **Proofs run on-chain.** No — encryption/decryption/zk-proof generation happen **client-side**, on the user's device.
- **Standalone vs converter confusion** — teach when to use each.

### Expected outcomes ✅
Learner can ship confidential, compliant token transfers and knows AvaCloud exists for managed L1s. A uniquely-Avalanche skill.

---

[⬅ Module 6 · Interchain Token Transfer (ICTT)](module-06-interchain-token-transfer-ictt.md) · [⬆ Curriculum](../README.md) · [Module 8 · AI tooling & production ➡](module-08-ai-tooling-and-production.md)
