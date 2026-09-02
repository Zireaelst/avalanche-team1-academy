[⬅ Curriculum](../README.md)

---

## Module 8 — AI tooling, best practices & production-readiness

**Session:** 2.5 hours · **Prerequisites:** Modules 3 and 6.

### Learning objectives
- Build an **MCP server** that exposes Avalanche data/actions to an AI host (read balances, query Snowtrace, send an ICM message by prompt).
- Understand the **agent-payments** landscape (x402 pay-per-call, agent wallets with session keys) at a "build a demo" level.
- Apply **production best practices**: security checklist, gas, upgrade patterns, monitoring, `.env`/secrets hygiene.
- Ready a project for real users.

### Hands-on lab (live)
1. Build a minimal **MCP server** exposing two tools: "get token balance" and "send ICM message"; connect it to an AI host and drive a chain action by prompt.
2. Implement an **x402-style paid endpoint** and an agent that pays for one call.
3. Run a **security checklist** over the capstone contracts (reentrancy, access control, integer edge cases, event coverage).

### Homework
- Add monitoring/alerting (a simple script that watches an address and pings Discord).
- Complete the pre-production checklist for your capstone and fix at least two findings.

### Mini-project
**"Prompt-to-chain"** — an AI agent that, given a natural-language request, reads state and executes a transaction on your Avalanche app via MCP. The showpiece demo.

### Recommended resources
- Avalanche Builder Hub (tooling): https://build.avax.network/docs/tooling
- x402: https://www.coinbase.com/developer-platform/discover/launches/x402
- MCP: https://modelcontextprotocol.io
- Security: OpenZeppelin + Zokyo auditing tutorials (linked on the Cascade dev hub)

### Common mistakes & misconceptions
- **Giving an agent an unlimited key.** Teach session keys + spending limits from the first demo.
- **Shipping unaudited/untested contracts to "production."** Production = tested + reviewed + monitored, not just deployed.
- **Secrets in the repo.** Reinforce `.env`, key rotation, and least privilege.

### Expected outcomes ✅
Learner can connect AI tooling to Avalanche and harden an app toward production. Ready for the capstone and hackathons.

---

[⬅ Module 7 · Confidential tokens (eERC)](module-07-confidential-tokens-eerc.md) · [⬆ Curriculum](../README.md)
