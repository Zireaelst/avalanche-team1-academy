[⬅ Opportunity memo](README.md)

---

## 5. Existing-Solutions Audit (do not reinvent)

Before proposing anything, what already exists:

| Solution | Exists? | Maintained? | Adoption | What's missing |
|---|---|---|---|---|
| Avalanche CLI | ✅ | ⚠️ **Maintenance mode (Dec 2025)** | Historically high | No new features; being superseded by Console/SDK. |
| Avalanche SDK (TypeScript) + Builder Hub Console | ✅ | ✅ Active | Growing | Young; higher-level/AI-native abstractions still thin. |
| Community Avalanche MCP server (U.C. Yilmaz) | ✅ | 🟡 Single-maintainer | Unclear/low | Wraps CLI/APIs; not a full agent-dev platform; adoption + maintenance risk. |
| eERC (EncryptedERC, open-source) | ✅ | ✅ ava-labs | Early | SDKs, auditor/selective-disclosure tooling, app-layer integrations. |
| ICM/Teleporter/ICTT contracts | ✅ | ✅ ava-labs | Moderate | Higher-level DX; simulation/testing; observability. |
| Kite Agent Passport | ✅ | ✅ | Launching | Kite-chain specific; not a cross-Avalanche standard; not enterprise compliance middleware. |
| x402 stack | ✅ | ✅ (Coinbase/Foundation) | Fast-growing | Not confidential; no compliance/audit layer; chain-agnostic but no Avalanche confidential settlement. |
| Cascade (Team1) | ✅ | ✅ | Growing | Onboarding/discovery, not a build/settlement layer. |

**Read:** The building blocks exist; the **integration and compliance/confidentiality middleware does not.** That is repeatedly where the gap sits (G1, G2, G5).

---

[⬅ §4 · Verified gaps & pain points](04-gaps-and-pain-points.md) · [⬆ Opportunity memo](README.md) · [§6 · Opportunity areas ➡](06-opportunity-areas.md)
