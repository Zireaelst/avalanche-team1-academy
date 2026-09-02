[⬅ Curriculum](../README.md)

---

## Module 3 — dApp frontend & reading chain data

**Session:** 2 hours · **Prerequisites:** Module 2, basic JavaScript/React.

### Learning objectives
- Connect a React frontend to Fuji with **viem/ethers** and a wallet.
- Read contract state and send transactions from a UI.
- Use the **Avalanche SDK (TypeScript)** for typed data and network metrics.
- Handle the real-world UX: pending states, errors, network switching.

### Hands-on lab (live)
1. Scaffold a Vite + React app; add a wallet-connect button.
2. Read the Module-2 token balance and display it.
3. Wire a "mint" button that sends a tx and reflects the pending → confirmed state.
4. Swap in the Avalanche SDK to fetch balances/metrics with types.

### Homework
- Add an events feed (show the last 10 `Transfer` events) to the dApp.
- Deploy the frontend to a free host (Vercel/Netlify) and share the URL.

### Mini-project
**"Token dashboard"** — a live UI for the Campus Token: balance, mint, transfer, and an activity feed. A real, linkable dApp.

### Recommended resources
- Avalanche SDK (TypeScript): https://build.avax.network/docs/tooling/avalanche-sdk
- viem: https://viem.sh · wagmi: https://wagmi.sh

### Common mistakes & misconceptions
- **No pending/error states** → users double-submit. Teach optimistic UI + error handling.
- **Hardcoding chain IDs / RPCs** instead of config; breaks when switching networks.
- **Reading with a signer instead of a public client** — separate reads from writes.

### Expected outcomes ✅
Learner can build a functional dApp frontend against Avalanche and deploy it publicly. Now has a full-stack artifact.

---

[⬅ Module 2 · Smart-contract development](module-02-smart-contract-development.md) · [⬆ Curriculum](../README.md) · [Module 4 · Avalanche-CLI & your first L1 ➡](module-04-avalanche-cli-and-first-l1.md)
