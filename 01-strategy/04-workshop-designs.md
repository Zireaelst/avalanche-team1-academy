[⬅ Strategy](README.md)

---

# Part 4 — Workshop designs

Workshops are the top of the funnel — they must produce a *shipped artifact* in the room, or attendees forget everything by Monday. Each below lists objectives, prerequisites, live-coding sections, hands-on labs, and the outcome.

## 2-hour workshops (single sharp skill)

**W1 — "Send your first cross-chain message" (ICM in 120 minutes)**
- Objectives: understand AWM→ICM; send and receive a Teleporter message.
- Prereqs: can deploy a Solidity contract.
- Live coding (60 min): deploy sender + receiver on two Fuji L1s; call `sendCrossChainMessage`.
- Lab (45 min): attendees modify the payload and add a receipt handler.
- Outcome: a working cross-L1 "hello message" they can screenshot.

**W2 — "Give your AI agent a wallet" (x402 + stablecoin pay-per-call)**
- Objectives: implement an HTTP-402 pay-per-request flow an agent can satisfy.
- Prereqs: Python/JS, an LLM key.
- Live coding: a paid API endpoint returning 402; an agent that pays and retries.
- Lab: add a spending limit / session key.
- Outcome: an agent that autonomously pays for a call.

**W3 — "Confidential tokens in 2 hours" (eERC quickstart)**
- Objectives: deploy an eERC token; do a hidden transfer; disclose to an auditor.
- Live coding: standalone eERC deploy; client-side proof; transfer.
- Lab: wire the auditor key and reveal a balance.
- Outcome: a private-but-auditable transfer on testnet.

## Half-day workshops (~4 hours, a small system)

**W4 — "Launch an L1 before lunch"**
- Objectives: go from zero to a running L1 on Fuji with ICM to C-Chain.
- Live coding: Avalanche-CLI L1 create → deploy → configure fees/precompiles → relayer.
- Lab: bridge a token via ICTT to C-Chain.
- Outcome: attendees' own named L1, live on Fuji, moving a token.

**W5 — "Build an MCP server for Avalanche"**
- Objectives: expose on-chain data and actions to any MCP-speaking AI host.
- Live coding: MCP server exposing balance reads, Snowtrace queries, and an ICM-send tool.
- Lab: connect it to Claude/Cursor and drive a chain action by prompt.
- Outcome: a working Avalanche MCP server on GitHub.

## Full-day workshops (~7 hours, an integrated build)

**W6 — "The Agent Commerce Stack on Avalanche"**
- Morning: x402 payments + ERC-8004 identity/reputation.
- Afternoon: compose into a marketplace where an agent discovers, pays, and rates a service; settle on an L1.
- Outcome: an end-to-end agent-commerce demo.

**W7 — "Institutional RWA day"**
- Morning: Evergreen/permissioned L1, allowlists, tokenize an asset.
- Afternoon: add eERC confidentiality + auditor; write the compliance one-pager.
- Outcome: a permissioned, confidential RWA token + memo — a genuine enterprise artifact.

## Weekend bootcamps (2 days, ship-a-project)

**W8 — "Zero to L1 dApp" (Sat–Sun)**
- Day 1: EVM refresher → L1 launch → ICM.
- Day 2: build a two-chain application → ICTT → frontend → deploy.
- Outcome + demo: teams present a live multi-L1 dApp Sunday evening; direct on-ramp into Track C or a hackathon.

**W9 — "Agent Economy Weekend"**
- Day 1: agent wallets, x402, MCP server.
- Day 2: ERC-8004 identity, multi-agent marketplace, autonomy.
- Outcome + demo: a live agent marketplace; top teams get hackathon mentorship and grant intros (Codebase/Retro9000).

---

[⬅ Part 3 · Educational tracks](03-educational-tracks.md) · [⬆ Strategy](README.md) · [Part 5 · Online events ➡](05-online-events.md)
