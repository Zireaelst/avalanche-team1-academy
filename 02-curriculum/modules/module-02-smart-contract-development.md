[⬅ Curriculum](../README.md)

---

## Module 2 — Smart-contract development (the professional way)

**Session:** 2 hours · **Prerequisites:** Module 1.

### Learning objectives
- Move from Remix to a real toolchain: **Foundry** (primary) or **Hardhat**.
- Write, **test**, and deploy **ERC-20** and **ERC-721** using OpenZeppelin.
- Understand gas, `require`/custom errors, events, and access control.
- Use a `.env` + deploy script workflow.

### Hands-on lab (live)
1. `forge init`, configure for Fuji (RPC + `.env` private key).
2. Build an `ERC20` mintable token with OpenZeppelin; write 3 Foundry tests (`forge test`).
3. Deploy with a script (`forge script ... --broadcast`) to Fuji; verify.
4. Build an `ERC721` with a mint function; test the revert paths.

### Homework
- Add a `cap` to the ERC-20 and a test proving mint reverts past the cap.
- Write one test that *should* fail, then fix the contract to make it pass (red→green).

### Mini-project
**"Campus Token + Membership NFT"** — an ERC-20 for a club plus an ERC-721 membership pass with an allowlist. Fully tested, deployed, verified.

### Recommended resources
- Build dApps with Solidity course: https://build.avax.network/docs/dapps
- Foundry Book: https://book.getfoundry.sh · OpenZeppelin Contracts: https://docs.openzeppelin.com/contracts
- Avalanche smart-contract quickstart: https://github.com/ava-labs/avalanche-smart-contract-quickstart

### Common mistakes & misconceptions
- **Skipping tests** "to save time" — then losing hours to avoidable bugs. Tests are the fast path, teach them as such.
- **Reinventing ERC-20/721** instead of extending OpenZeppelin (and introducing security holes).
- **Misunderstanding `msg.sender` vs `tx.origin`** — teach `msg.sender` and why `tx.origin` is a footgun.
- **Floating pragma / no compiler pin** — pin the Solidity version.

### Expected outcomes ✅
Learner has a professional local dev loop (write → test → deploy → verify) and can ship standard token contracts with tests. Portfolio-ready.

---

[⬅ Module 1 · Fundamentals & first deploy](module-01-fundamentals-and-first-deploy.md) · [⬆ Curriculum](../README.md) · [Module 3 · dApp frontend ➡](module-03-dapp-frontend.md)
