# First-Principles Review — a Claude Agent Skill

A skill that makes Claude review and improve any artifact — a strategy, system, business or financial model, technical design, proposal, written argument, or codebase — by reasoning from **first principles** (the bedrock truths of a domain) rather than convention, analogy, backtests, or authority.

Most reviews fail the same way: they reason by analogy ("this is how it's usually done") instead of tracing each choice back to what's actually true. This skill is built to do the opposite — find the few load-bearing assumptions an artifact rests on, test whether they hold against fundamentals, credit what's sound, and propose a concrete, quantified, sequenced redesign.

## The core idea

A *first principle* is a truth that can't be deduced from anything more basic — an axiom, a physical law, an accounting identity, a definition, a directly verified observation. The skill reasons **upward** from those truths instead of **sideways** by analogy or **downward** from authority, precedent, or consensus. Its governing rule:

> Every claim in the review either traces to a fundamental, or is flagged as an assumption that doesn't.

## What it produces

Given an artifact, the skill returns a structured report:

1. **Executive Summary** — thesis, strongest and weakest elements, the single main recommendation.
2. **Current Diagnosis (Map)** — the design laid out, plus its key assumptions (explicit *and* implicit), tagged *fundamental* vs *inherited*.
3. **First-Principles Analysis** — component-by-component critique that credits what holds up and exposes what's only resting on inheritance.
4. **Proposed Redesign (Recommendations)** — a concrete rebuild with before/after changes, specific thresholds, and a sequenced rollout with success gates.
5. **Implementation Considerations** — data, execution, monitoring, governance, and graceful failure handling.
6. **Open Questions & Next Steps** — the experiments (ablations, sensitivity tests, pilots) that would settle what can't be verified yet.

It scales to the artifact: a one-paragraph argument gets a short memo; a high-stakes system gets the full report.

## Repository contents

```
.
├── README.md
├── LICENSE
├── first-principles-review/                  # the skill (source)
│   ├── SKILL.md
│   └── references/
│       └── first-principles-by-domain.md     # bedrock principle sets per domain
└── dist/
    └── first-principles-review.skill         # prebuilt, installable package
```

The `references/` file ships ready-made first-principles sets for **investing/trading**, **business & financial cases**, **technical & system design**, and **written arguments** — plus a method for deriving a set for any other domain.

## Installation

**Quickest:** upload `dist/first-principles-review.skill` in your Claude client's skill settings.

**From source (Claude Code / API):** place the `first-principles-review/` folder wherever your environment loads skills from, or rebuild the `.skill` from the source folder.

## Usage

Once installed, it triggers whenever you ask Claude to review, critique, assess, stress-test, sanity-check, "poke holes in", or improve something — even without saying "first principles." For example:

- "Review this pricing proposal."
- "Pressure-test the assumptions in this business plan."
- "What do you think of this trading strategy?"
- "Poke holes in this architecture."

You can also ask for quick inline annotations instead of the full report when you want a fast pass.

## Example

**Artifact under review** — an excerpt from a product memo:

> We should launch a freemium tier. All our main competitors have one, and it's the proven way to drive top-of-funnel growth.

**The skill's review (condensed):**

**Executive Summary** — The proposal rests on two inherited assumptions: that competitors having freemium makes it right, and that freemium reliably drives growth. Neither is tested against the one thing that decides whether it works here — the unit economics of a free user. Recommend pricing the decision from conversion math before committing, not from what the category does.

**First-Principles Analysis**
- *"All our main competitors have one"* — `[inherited]` Reasoning by analogy, not a justification. A competitor's choice is evidence about *their* situation, not ours; copying it imports their constraints, not their results.
- *"the proven way to drive top-of-funnel growth"* — `[inherited]` Freemium drives growth only when the expected value of a free user (conversion rate × lifetime value) exceeds the marginal cost of serving them. That inequality is the fundamental; "proven in general" doesn't establish it for this product, cost structure, and audience.
- *Whether free cannibalizes paid* — `[unexamined]` The memo assumes free users are net-new. If a meaningful share would otherwise have paid, freemium converts revenue into cost.

**Proposed Redesign (Recommendation)** — Justify the launch from numbers, not the category: proceed only if `expected conversion value per free user > fully-loaded cost to serve one`, and if cannibalization from would-be payers stays below a pre-set threshold (e.g. < 15%). If either fails, growth has to come from something with a real economic basis — distribution, a wedge feature, pricing — not from copying competitors.

**Next step** — Estimate both numbers from a 60–90 day limited free cohort before any full launch; that single test settles it.

## Customizing

Edit `first-principles-review/SKILL.md`, then rebuild the `.skill`. Common tweaks: adjust the report density, change the default thresholds in the redesign guidance, or add a domain to `first-principles-review/references/first-principles-by-domain.md`.

## License

Released under the [MIT License](LICENSE).
