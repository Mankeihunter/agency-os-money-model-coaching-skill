# Money Model Coaching . Agency OS Skill

> Drop-in skill for [Agency OS](https://github.com/anthropics/agency-os) (or any Claude Code workspace) that walks a business owner step-by-step through designing a complete Money Model: a deliberate stack of Attraction + Upsell + Downsell + Continuity offers, sized so 30-day Gross Profit covers (and ideally doubles) the Cost to Acquire a Customer.

**Goal:** Customer Financed Acquisition (CFA). When 30-day GP > 2x CAC, growth stops being constrained by the owner's cash. Each new customer pays for themselves plus the next one within the same 30-day cycle.

**Methodology basis:** The framework is conceptually based on the publicly known $100M Money Models book by Alex Hormozi. This skill is an independent coaching companion, written from scratch, that operationalizes the four-prong structure (Attraction / Upsell / Downsell / Continuity) and the CFA math. No transcripts, book chapters, or proprietary material are reproduced. Buy the book if you want the source.

---

## What it does

Money Model Coaching turns a 60-90 minute Hormozi-style workshop into a guided conversation that:

- **Diagnoses** current state (CAC, 30-day GP, Payback Period, LTGP/CAC) and classifies the business into a CFA Level (0/1/2/3)
- **Walks through 16 offer mechanisms** across the four prongs and recommends 1-2 to start with based on industry and current bottleneck
- **Validates the math** at three confidence levels (worst / realistic / best case) before anything ships
- **Produces a one-page Canvas** plus a 30/60/90-day Implementation Plan that launches one mechanism at a time, not all four at once
- **Outputs deliverables** to the active Agency OS workspace (`{workspace}/money-model/`) as both `.md` (internal) and `.docx` (client-facing)

The skill is conversational and German-speaking by default (matches author's preference). All trigger phrases, questions, and output format conventions are documented in `SKILL.md`.

---

## When to use it

Call this skill when:

- An owner has a working offer (Build 3) and a working funnel (Build 4) but lead acquisition is still cash-constrained
- A client says "my CAC is fine but my cashflow is killing me" or "I can't scale ads without burning savings"
- A B2B/agency/coaching/local-service business wants to graduate from "profitable on paper, broke in the bank" to "growth limited by ops, not capital"
- An owner has heard of CFA / Money Models and wants applied coaching, not theory

**Do not use this skill if:**
- The business is at Level 0 (LTGP < 3x CAC). The offer itself is too weak. Use `agency-os:offer-architect` first.
- The business has no traffic. Money Model needs flow to optimize. Use `agency-os:funnel-architect` or `agency-os:meta-lead-system` first.

---

## The 8-Phase Coaching Flow

1. **Setup** Workspace + Coaching mode (Express 15min / Standard 45min / Deep 90min)
2. **Diagnose** CAC, 30-day GP, LTGP, CFA Level classification
3. **Attraction Offer** Pick 1 of 6 frontend mechanisms (Win Money Back / Free Giveaway / Decoy / Buy X Get Y Free / Pay Less Now or Pay More Later / Free with Consumption)
4. **Upsell Sequence** Pick 1-2 of 4 mechanisms (Classic / Menu / Anchor / Rollover) with timing window selection
5. **Downsell Flow** 3-stage fallback (Payment Plan / Free Trial with Penalty / Feature Downsell)
6. **Continuity Offer** Pick 1 of 3 mechanisms (Continuity Bonus / Continuity Discount / Waived Fee)
7. **Money Model Canvas** All four prongs on one page with worst/realistic/best-case math validation
8. **Implementation Plan** 30/60/90 day rollout, one mechanism at a time

---

## Installation

### As a user-level skill in Claude Code

```bash
cd ~/.claude/skills
git clone https://github.com/Mankeihunter/agency-os-money-model-coaching-skill.git money-model-coaching
```

Then add a line to your `CLAUDE.md`:

```markdown
## Custom Skills
- **money-model-coaching** . Step-by-step coaching through Attraction / Upsell / Downsell / Continuity offer design with CFA math validation.
  See `~/.claude/skills/money-model-coaching/SKILL.md`.
```

That's it. Next time you say "Bau mir ein Money Model", "CAC senken", "CFA erreichen", or any related phrase in a workspace with active brand context, Claude triggers this skill.

---

## Repo structure

```
money-model-coaching/
|-- SKILL.md                          # Skill orchestration (German-default)
|-- README.md                         # This file
|-- LICENSE                           # MIT
|-- references/
|   |-- 01-foundation-math.md         # CAC, GP, PPD, LTGP, CFA Level classification
|   |-- 02-attraction-offers.md       # 6 frontend mechanisms with decision matrix
|   |-- 03-upsell-offers.md           # 4 upsell mechanisms with 5-window timing model
|   |-- 04-downsell-offers.md         # 3-stage downsell flow with feature/payment logic
|   |-- 05-continuity-offers.md       # 3 continuity mechanisms with stack patterns
|   |-- 06-design-rules.md            # 10 design principles + pre-launch checklist
|   `-- coaching-flow.md              # Phase-by-phase Q&A script for the conversation
`-- templates/
    |-- money-model-canvas.md         # One-page output canvas with math snapshot
    `-- implementation-plan.md        # 30/60/90 rollout template with stop-loss criteria
```

---

## Output

Each coaching session writes to the active workspace:

```
{workspace}/money-model/
|-- 00-diagnostic.md           # Current CAC/GP/PPD numbers + CFA Level
|-- 01-attraction-offer.md     # Frontend offer with mechanism, pricing, friction filters
|-- 02-upsell-sequence.md      # Upsell stack with timing windows
|-- 03-downsell-flow.md        # 3-stage downsell with feature/price ladder
|-- 04-continuity-offer.md     # Recurring revenue model
|-- money-model-canvas.md      # All four prongs on one page + math validation
|-- implementation-plan.md     # 30/60/90 rollout with stop-loss conditions
`-- money-model.docx           # Client-ready deliverable
```

If `agency-dashboard.html` exists in the workspace, the skill ergänzt a Money-Model section with the canvas content.

---

## Cross-skill integration

This skill plays well with the rest of the Agency OS pipeline:

- **After `offer-architect` (Build 3):** Reads `offer/offer-output.md` as foundation; sequences the existing offer rather than redesigning it
- **After `funnel-architect` (Build 4):** Optionally re-shapes the funnel to match the new mechanism stack
- **Before `meta-lead-system` (Build 6):** Defines what the Lead Form is selling (the Attraction Offer)
- **At the end:** Optional `critique` pass on the canvas with ICA-lens (does the avatar actually traverse this sequence?) and math-lens (are take-rates realistic?)

---

## Design principles

The skill enforces 10 rules during coaching, including:

- Simple scales, fancy fails . start with 1-2 mechanisms, not all four
- Sell at the point of greatest deprivation, not satisfaction
- Free or 50%+ discount, nothing in between (no behavior change otherwise)
- Splinter the offer, never give away the core product
- Card-on-file is gold . capture it even on $1 offers
- Friction goes after flow generation, not before
- Math validates at worst-case before anything ships
- Implementation rolls out one mechanism at a time

Full list and pre-launch checklist in `references/06-design-rules.md`.

---

## Status

Built from scratch in a single Claude Code session. Field-testing pending. If you run it on a real business and find rough edges, please open an issue with the workspace context (anonymized) and the phase that broke down.

---

## Author

Markus Habermehl . [automationskurs.de](https://automationskurs.de)
Built collaboratively with Claude.

## License

MIT . see [LICENSE](LICENSE).

Free to fork, modify, integrate into Agency OS, rename, productize. The framework references (Hormozi's $100M Money Models, the CFA acronym, the four-prong structure) are publicly known business concepts and not licensed by this repo. If you build something interesting on top, I'd love to hear about it: `markus@automationskurs.de`.
