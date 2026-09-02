[⬅ Curriculum](../README.md)

---

## Module 6 — Interchain Token Transfer (ICTT)

**Session:** 2 hours · **Prerequisites:** Module 5.

### Learning objectives
- Understand the **home/remote** (lock-and-mint) model built on ICM.
- Deploy a token transferrer: home contract on the source L1, remote on the destination.
- Transfer a token across L1s and verify the remote mint.
- Grasp why ICTT adds **no new trust assumptions** beyond the source L1's validators.

### Hands-on lab (live)
1. Deploy a `TokenHome` for your Module-2 token on its home L1.
2. Deploy a `TokenRemote` on the C-Chain (or a second L1); register it.
3. Send tokens home → remote; confirm the wrapped representation mints; send some back.
4. Debug a stuck transfer (missing collateral / unregistered remote).

### Homework
- Add a *second* remote chain so one home serves two destinations; document the topology.

### Mini-project
**"Multi-chain campus token"** — the Campus Token, transferrable between your L1 and the C-Chain, with a small UI button to bridge. Live demo.

### Recommended resources
- ICTT overview: https://build.avax.network/docs/cross-chain/interchain-token-transfer/overview
- avalanche-interchain-token-transfer: https://github.com/ava-labs/avalanche-interchain-token-transfer

### Common mistakes & misconceptions
- **Forgetting to collateralize / register the remote** — the top cause of stuck transfers.
- **Assuming the remote token is "the same" token** — it's a representation minted against locked collateral.
- **Mixing up home vs remote direction** in the contract calls.

### Expected outcomes ✅
Learner can move value across Avalanche L1s and reason about the security model. Now builds genuinely multi-chain apps.

---

[⬅ Module 5 · Cross-chain messaging (ICM)](module-05-interchain-messaging-icm.md) · [⬆ Curriculum](../README.md) · [Module 7 · Confidential tokens (eERC) ➡](module-07-confidential-tokens-eerc.md)
