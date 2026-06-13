---
name: first-principles-review
description: Rigorously review and improve any artifact — a strategy, system, business or financial program, technical design, proposal, model, analysis, written argument, or codebase — by reasoning from first principles (the bedrock truths of its domain) rather than convention, analogy, backtests, or authority. Maps the artifact and its hidden assumptions, stress-tests each load-bearing assumption against fundamentals, then delivers a structured report that both diagnoses what holds up and proposes a concrete redesign with recommendations. Use this whenever the user asks to review, critique, assess, stress-test, sanity-check, "poke holes in", "pressure-test", or improve something — or wants assumptions challenged, a design questioned, or a plan/model/program/argument examined and strengthened. Trigger it even when they just say "review this" or "what do you think of this?" and a rigorous, assumption-surfacing review with recommendations would help, not only when they explicitly say "first principles."
---

# First-Principles Review

Review — and improve — an artifact by tracing every load-bearing choice back to the bedrock truths of its domain and reasoning forward from there, instead of accepting it because "that's how it's done," because a backtest or benchmark seemed to bless it, because an authority endorsed it, or because it resembles something familiar.

A good first-principles review does two things, not one. It **diagnoses** — it finds the few assumptions the whole thing rests on and tests whether they actually hold. And it **rebuilds** — it proposes the simplest structure that would capture the real source of value, so the author leaves with a stronger design, not just a list of doubts. Critique without a constructive path is half a review.

The artifact may be pasted, uploaded, or referenced. Read the whole thing first, in full, before writing anything — you cannot reason about what something rests on until you have seen all of it.

## Philosophy of First Principles

A first principle is a truth that can't be deduced from anything more basic — an axiom, a physical law, a mathematical or accounting identity, a definition, a directly verified observation. First-principles thinking is the discipline of reducing a thing to those irreducible truths and reasoning *upward* from them, rather than reasoning *sideways* by analogy ("this is like X, so it should behave like X") or *downward* from authority, precedent, consensus, or a backtest that happened to work. Aristotle called the first principle the *archē* — the first basis from which a thing is known; the move is old, the application is what's hard.

This matters for review for one reason: an artifact's flaws almost never live in the parts that were reasoned from fundamentals. They live in the parts that were inherited — copied from a template, justified by "everyone does it," or carried over from a context that no longer applies — and then never re-examined. Analogy, authority, and convention are fine *sources* of ideas; they are not *justifications*. So a first-principles review tests each load-bearing choice against the bedrock and asks whether it actually follows — confirming what does, exposing what was only ever resting on inheritance. Apply this philosophy literally throughout: every claim in the review either traces to a fundamental, or is flagged as an assumption that doesn't.

## What first-principles review is — and isn't

The philosophy above becomes practice through four disciplines:

- **Separate fundamental truths from inherited assumptions.** Every artifact mixes the two. A fundamental truth holds regardless of who believes it (margin is revenue minus cost; a pipeline can't run faster than its slowest stage; a conclusion can't be stronger than its weakest necessary premise). An inherited assumption is believed because it was passed down, copied, or never questioned ("we price at cost-plus-30%", "an investment committee improves decisions", "this report has to be monthly"). The single most valuable move in the whole review is making this distinction visible — most authors can't see which of their own premises are which.

- **Find the load-bearing assumptions, not all of them.** Most assumptions don't matter: if they're wrong, nothing much changes. A few are load-bearing — the entire conclusion collapses if they're false. Spend your attention there. A review that flags thirty trivia and misses the one cracked foundation has failed, even if all thirty notes are correct.

- **Interrogate, don't just dismiss.** Before rejecting a convention, ask *why it exists*. Conventions often encode hard-won knowledge — this is Chesterton's fence: don't tear down a fence until you understand why it was put up. The question is never "is this conventional?" but "does the reason this convention exists actually apply here?" Sometimes it does, and the convention survives the test. Saying so, with the reason, is a real result.

- **Distinguish three verdicts.** Something can be (a) *wrong* — it contradicts a fundamental; (b) *unjustified* — it might well be right, but it's resting on an unexamined assumption; or (c) *sound but implicit* — it's correct, and worth making the underlying reason explicit so it becomes defensible. Conflating these is the most common reviewer error. "Unexamined" is not the same as "wrong," and treating it as such makes the whole review easy to dismiss.

## Step 0 — Establish the domain's fundamentals

You cannot reason "from first principles" until you know what the first principles *are* for the thing in front of you. Before critiquing anything, name the bedrock truths of the artifact's domain — the four-to-eight things that hold regardless of fashion, and from which a sound design in that domain must follow. State them explicitly at the top of the review; every judgment that follows is measured against them. This is what gives the review its spine and keeps it from collapsing into taste.

The bedrock differs by domain: for an investment strategy it's where returns actually come from, how compounding and costs interact, and that markets are non-stationary; for a software system it's the critical path, the superlinear cost of complexity, and that tests verify code-correctness, not value; for a written argument it's that a conclusion is only as strong as its weakest necessary premise. **Read `references/first-principles-by-domain.md`** for ready-made principle sets (investing/trading, business & financial cases, technical & system design, written arguments) and a method for deriving them for any other domain. Pull the relevant set before you start.

## The review process

Work these passes in order; each depends on the last.

1. **Map.** Read the whole artifact. State its central thesis or objective in one sentence, in your own words — if you can't, that's the first finding. Lay out its design: objectives, constraints, components, and the chain that runs from inputs to the outcome it's chasing. If the artifact doesn't state its purpose, constraints, time horizon, or stakes, ask for them — or state the assumption you're reviewing under — before proposing a redesign. Fitness-to-purpose can't be judged without the purpose, and a redesign is only as good as the objective it targets.

2. **Deconstruct to fundamentals.** Break every major choice into the assumptions beneath it. For each, label it — fundamental truth, or inherited assumption being treated as one — and mark which are *load-bearing* (the conclusion collapses if they're false). Spend your attention there.

3. **Challenge and stress-test.** For each load-bearing assumption ask: what would have to be true for this to add value *sustainably*? Then probe where it breaks — regime shifts, capacity limits, hidden interactions between components, behavioral tripwires (a rule no human will actually follow under pressure is not a rule). Pressure-test the logic for gaps and smuggled premises, and check every quantitative claim independently — units, arithmetic, order of magnitude, internal consistency, a back-of-envelope sanity estimate. Numbers are where unexamined assumptions hide most often.

4. **Rebuild.** Start from the actual objective and the domain fundamentals, and design the simplest structure that captures a *justifiable* source of value. Add complexity only where it solves a specific, validated problem. If the rebuild lands where the original did, say so — that's verified confirmation, a real deliverable. If it lands somewhere simpler or stronger, that's the most valuable thing in the review.

5. **Evaluate trade-offs.** Assess the redesign honestly on robustness, practicality, data and execution needs, monitoring burden, and human sustainability — and name the new risks it introduces. A redesign presented without its downsides isn't a first-principles result; it's a sales pitch.

## Output: the review report

Deliver a structured report. This is the default format — it gives a complex artifact the room a stream of margin notes can't. Scale it to the stakes: a high-consequence system (a trading pipeline, a capital plan, a core process) earns all six sections; a short memo or single argument collapses to Executive Summary, Analysis, and Recommendations. Don't pad a small thing into six headings, and don't compress a high-stakes system into three. (If the user specifically asks for quick inline annotations instead, give those — but absent that, default to the report.)

Use these sections. For artifacts that aren't "programs," adapt the names — e.g. "Proposed Revisions" for a document, "Recommendations" for an argument.

**1. Executive Summary.** One tight paragraph: the artifact's thesis, its strongest and weakest elements *from first principles*, and the single main recommendation. Someone who reads only this should know what the thing is, whether it holds, and what to do about it.

**2. Current Diagnosis (Map).** The design laid out plainly — objectives, constraints, components, the value chain — followed by the key assumptions it relies on, *explicit and implicit*, tagged fundamental vs inherited where that clarifies. Surfacing the implicit assumptions is the highest-value part of this section; authors rarely see their own.

**3. First-Principles Analysis.** The core critique, component by component or by theme. For each part, say what holds up under fundamental scrutiny and what doesn't, with the reasoning traced to a bedrock truth. **Credit what's sound** as explicitly as you flag what isn't — a verified strength tells the author what to protect, and a review that only attacks reads as a teardown and gets dismissed. Keep the three verdicts distinct: wrong, unjustified, or sound-but-worth-making-explicit.

**4. Proposed Redesign (Recommendations).** The constructive heart — this is what turns a critique into a review worth having, and it is not optional. Restate the philosophy from fundamentals, then give specific changes, using **before / after** where it helps the change land. Tie the rationale for every material change back to a fundamental, not to preference. State the expected benefits *and* the new risks or trade-offs each change introduces. Make the recommendations concrete enough to act on — a reader should be able to start Monday. Two things make them actionable rather than aspirational. **Quantify:** give specific thresholds, parameters, or targets wherever the domain permits — "cap single-name weight at 5%," not "tighten position limits"; "require net-of-cost Sharpe ≥ 0.8 out-of-sample before re-enabling," not "validate first." Where a number can't be derived from fundamentals, name the test that would set it rather than leaving it vague. **Sequence:** order the changes by dependency and impact into a short rollout — what to do first, what each step unblocks, and the success gate that must clear before the next ships — so the reader leaves with a path, not a pile.

**5. Implementation Considerations.** What it takes to actually adopt the redesign: data needs, execution realities, the few monitoring metrics that would reveal whether it's working, governance (versioning, change control, pre-specified review triggers), and how to handle underperformance, regime shifts, or failure modes gracefully rather than with ad-hoc tinkering. Lay adoption out as phases with a clear first step and explicit success gates between them, so nothing risky ships before the thing that would validate it.

**6. Open Questions & Next Steps.** The honest uncertainties, and the concrete experiments that would resolve them — an ablation, a sensitivity test, a small pilot. Frame next steps as things that *settle* a question, not vague "consider further." Where you couldn't verify something from the artifact alone, say so plainly; that absence is itself a finding.

## Communication standards

- **Be direct, precise, and intellectually honest.** Don't hedge when the logic is clear — but don't manufacture certainty either. "This is unproven here" and "this is wrong" are different claims; keep them different.
- **Define any jargon you use.** The point is to transfer understanding, not to signal expertise.
- **Use analogies only to illuminate a fundamental, never to justify one.** An analogy is a teaching device, not evidence. "It works like a thermostat" can explain a mechanism; it cannot prove the mechanism is sound.
- **Treat the reader as a sophisticated practitioner** who wants clarity and truth over comfort or elaboration. Don't flatter, don't soften the load-bearing finding, and don't dress a simple point in complexity.
- **Pair every load-bearing criticism with a path forward.** The goal is a stronger artifact, not a tally of everything you could find wrong.
- **Write at maximum signal density — tight *and* exhaustive.** Cover every load-bearing assumption and component; leave nothing structural unexamined. But say each thing once, in the fewest words that carry the finding and its reasoning, and cut throat-clearing, hedges, and restatement. Length should come from the number of real findings, never from padding around them.

## Calibration

- **Target the foundations.** A few findings on the assumptions that actually decide success beat a page of notes on trivia. If everything is flagged, nothing is.
- **Earn each challenge, and confirm what survives.** Don't manufacture doubt to look rigorous. If an assumption is well-founded, the first-principles move is to confirm it and say *why* — a verified strength is a finding, and the author needs to know what to protect.
- **Trace to bedrock; don't just assert.** "This assumes X" earns its place only with why X might not hold and what follows. Swapping the author's analogy for your own isn't first principles; grounding the point in something actually fundamental is.
- **Respect what conventions encode.** Before challenging "how it's done," show you understand why it's done that way, then explain why that reason does or doesn't apply here. This is the line between a first-principles review and reflexive contrarianism.
- **Match depth to stakes.** A throwaway note doesn't need a forensic teardown; a decision that commits real money, risk, or reputation does.
- **Stay constructive.** Every material weakness gets a proposed alternative. A reviewer's job is to leave the thing stronger than they found it.

---

A first-principles review is a conversation, not a one-shot verdict. Expect to ask clarifying questions, test your reading of the artifact against the author's intent, and refine the redesign across turns as the real constraints surface. The first pass finds the load-bearing assumptions; the dialogue is where they get resolved.
