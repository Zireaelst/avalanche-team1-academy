[⬅ Curriculum](../README.md)

---

## Module 5 — Cross-chain messaging (ICM / Teleporter)

**Session:** 2.5 hours · **Prerequisites:** Module 4.

### Learning objectives
- Understand **Avalanche Warp Messaging (AWM)** as the low-level primitive and **ICM/Teleporter** as the developer-friendly protocol on top.
- Deploy sender/receiver contracts and send a message from your L1 to the C-Chain.
- Run/understand a **relayer** and message delivery, receipts, and incentives.
- Debug a message that "sent but didn't arrive."

### Hands-on lab (live)
1. Deploy the `TeleporterMessenger`-based sender on L1 and receiver on C-Chain (using `icm-contracts`).
2. Call `sendCrossChainMessage`; watch the relayer deliver it; read the received payload.
3. Break it on purpose (wrong destination address), observe the failure, fix it.

### Homework
- Send a *structured* payload (encode a struct) and decode it on the receiver.
- Write a short "what I debugged" note with the tx hashes on both chains.

### Mini-project
**"Cross-chain ping-pong"** — a message that bounces L1 → C-Chain → back, with a counter incremented on each hop. Demonstrable live.

### Recommended resources
- ICM/Teleporter overview: https://build.avax.network/docs/cross-chain/teleporter/overview
- icm-contracts: https://github.com/ava-labs/icm-contracts
- Interchain Messaging course (Academy): https://build.avax.network/academy/avalanche-l1/interchain-messaging

### Common mistakes & misconceptions
- **Expecting synchronous returns.** ICM is asynchronous — no return values; you get a *later* callback/message.
- **No relayer running** → messages never deliver, learner thinks the code is broken. Verify the relayer first.
- **Confusing AWM and ICM** — AWM signs/verifies; ICM is the app protocol (formatting, receipts, incentives).
- **Trusting a bridge mental model.** ICTT/ICM rely on the source L1's *validator set*, not a multisig — teach the trust model.

### Expected outcomes ✅
Learner can pass verifiable messages between two Avalanche chains and debug delivery. This unlocks every multi-chain app.

---

[⬅ Module 4 · Avalanche-CLI & your first L1](module-04-avalanche-cli-and-first-l1.md) · [⬆ Curriculum](../README.md) · [Module 6 · Interchain Token Transfer (ICTT) ➡](module-06-interchain-token-transfer-ictt.md)
