[⬅ Academy home](../README.md)

---

# 📎 Assets

Presentation and print material that accompanies the written sections.

## 📄 `pdf/`

| File | What it is |
|---|---|
| [Avalanche-DevRel-Strategy-Deck.pdf](pdf/Avalanche-DevRel-Strategy-Deck.pdf) | The 11-slide DevRel strategy deck, print/share ready |
| [Avalanche-Opportunity-Memo.pdf](pdf/Avalanche-Opportunity-Memo.pdf) | The full [opportunity & founder strategy memo](../04-ecosystem-opportunities/README.md) as a typeset PDF |

## 🖥️ `slides/`

`Avalanche-DevRel-Strategy-Deck.pptx` — the editable source deck, plus `slide-01.jpg` … `slide-11.jpg` as image previews (handy for embedding in a README, a Notion page, or a social post).

The deck condenses [01 · Strategy](../01-strategy/README.md) into a 15-minute talk.

## 📐 `diagrams/`

Standalone Mermaid sources for every diagram in the [onboarding system](../03-onboarding-system/README.md), so they can be re-rendered, restyled, or dropped into slides independently.

| File | Section |
|---|---|
| `00-portal-information-architecture.mmd` | [§0](../03-onboarding-system/00-portal-information-architecture.md) |
| `01-developer-journey-stages.mmd` | [§2](../03-onboarding-system/02-developer-journey-map.md) |
| `02-developer-emotional-journey.mmd` | [§2.1](../03-onboarding-system/02-developer-journey-map.md) |
| `03-activation-funnel.mmd` | [§3](../03-onboarding-system/03-activation-funnel.md) |
| `04-30-60-90-day-roadmap.mmd` | [§4](../03-onboarding-system/04-30-60-90-day-roadmap.md) |
| `05-learning-dependency-graph.mmd` | [§5](../03-onboarding-system/05-learning-dependency-graph.md) |
| `06-audience-router.mmd` | [§6](../03-onboarding-system/06-content-matrix.md) |
| `07-quest-anatomy.mmd` | [§7.1](../03-onboarding-system/07-builder-quest-system.md) |
| `08-xp-progression-tiers.mmd` | [§8.1](../03-onboarding-system/08-gamification.md) |
| `09-open-source-contribution-engine.mmd` | [§9](../03-onboarding-system/09-open-source-engine.md) |
| `10-mentorship-matching.mmd` | [§10](../03-onboarding-system/10-mentorship.md) |
| `11-community-engagement-model.mmd` | [§12](../03-onboarding-system/12-community-engagement.md) |
| `12-funding-ladder.mmd` | [§13](../03-onboarding-system/13-funding-ladder.md) |
| `13-yearly-devrel-calendar.mmd` | [§14](../03-onboarding-system/14-yearly-devrel-calendar.md) |
| `14-retention-valleys.mmd` | [§15](../03-onboarding-system/15-retention.md) |
| `15-flywheel-health.mmd` | [§16.4](../03-onboarding-system/16-kpis-and-metrics.md) |

**Rendering them:** `npx -p @mermaid-js/mermaid-cli mmdc -i diagrams/03-activation-funnel.mmd -o funnel.png` — or paste the contents into any Mermaid-aware editor. The palette used throughout is Avalanche red `#E84142` on ink `#1E222B`, with amber `#E8A33D` for warnings and secondary nodes.
