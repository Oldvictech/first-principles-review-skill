# First Principles by Domain

The hardest part of a first-principles review is knowing what the first principles *are*. This file gives ready-made bedrock sets for common domains, plus a method for deriving one when the artifact doesn't fit a listed domain. Pull the relevant set before reviewing, state it at the top of the report, and measure every judgment against it.

## Deriving first principles for any domain

When no set below fits, build one by asking:

- **Where does value or validity ultimately come from here?** Trace it to the irreducible source — not the proxy everyone optimizes. (Returns come from growth / risk-bearing / frictions, not from "having a model." An argument's force comes from its premises, not from who makes it.)
- **What is constrained by something law-like?** Physics, mathematics, accounting identities, logic, conservation. These don't negotiate.
- **What force dominates over the relevant horizon?** Compounding, entropy, competition, network/scaling effects, decay.
- **What makes apparent results untrustworthy?** Overfitting, survivorship and selection bias, small samples, non-stationarity, lookahead, measurement error.
- **What breaks good designs regardless of cleverness?** Fragility, human factors, misaligned incentives, the cost of complexity.

State four to eight such truths. Any design choice that can't be derived from them is an inherited assumption — flag it as one.

## Investing & trading strategies

- Sustainable returns come from one of three places: participation in economic growth/productivity, bearing risks others can't efficiently bear, or exploiting persistent structural or behavioral frictions. An apparent edge that fits none of these is transient, capacity-constrained, or overfit.
- Compounding dominates long-term wealth. Permanent capital loss and recurring costs/taxes/slippage destroy it disproportionately — avoiding ruin and friction matters more than capturing every gain.
- Markets are non-stationary. Any process needs a *logical reason* to keep working across economic, liquidity, and sentiment regimes — not just a backtest that worked in-sample.
- Backtests show what was extractable *to a process with that exact design*. Because the design was chosen knowing the data, backtested performance is upward-biased; point-in-time and survivorship correction fix the *universe*, not the *design-selection* bias.
- Most edges decay under competition and crowding. Durability and capacity must be argued, not assumed.
- A process that is psychologically hard to execute or operationally fragile fails in live conditions regardless of its theoretical merit.
- Diversification reduces risk only across *independent* bets. Correlated positions — or correlated models, or an ensemble of agents reading the same inputs — don't diversify; they concentrate while appearing not to.
- Prefer simplicity. Each added layer must demonstrably improve net expectancy or robustness enough to justify its cost, latency, fragility, and cognitive load — proven by ablation, not asserted.

## Business cases & financial models

- Value is benefits minus *full* costs, risk-adjusted, over the relevant horizon. "We've always priced or structured it this way" is a convention, not a value source.
- Unit economics and accounting identities are bedrock: margin = price − cost; cash is not profit; growth funded faster than it generates cash consumes capital rather than creating it.
- Every projection rests on a few load-bearing drivers. Sensitivity to those drivers matters more than the point estimate; a model is only as sound as its weakest key assumption.
- Markets and competitors respond. A plan that assumes static rivals, static demand at the chosen price, or unlimited capacity at constant cost has assumed away the hard part.
- Sunk costs are irrelevant to forward decisions; opportunity cost is always real, even when it's invisible on the page.
- Precision is not accuracy. A figure carried to two decimals on top of a guessed driver is false confidence, not rigor.

## Technical & system design (software, automation, data)

- Correctness must be defined before it is optimized. A fast or elegant wrong answer is still wrong.
- A system can't run faster than its critical path, or scale past its tightest bottleneck. Optimizing anything else first is motion without progress.
- Complexity has superlinear cost — in maintenance, failure surface, and the cognitive load of everyone who touches it. Every component and every dependency is also a failure mode.
- Tests verify that code does what it was coded to do. They say nothing about whether what it does is correct, useful, or valuable — passing suites and real validity are different claims.
- Redundancy reduces error only when the redundant parts fail *independently*. Correlated replicas, retries against the same root cause, or ensembles of near-identical models give the appearance of robustness without the substance.
- A pipeline's output can reflect only what was knowable at the moment it represents. Lookahead — using information that wouldn't have been available at decision time — silently invalidates any backward-looking result.
- State and side effects are where systems break; the fewer moving parts holding state, the fewer ways to fail.

## Written arguments & analysis

- A conclusion is only as strong as its weakest *necessary* premise. Find that premise; everything hinges on it.
- Evidence must actually bear on the specific claim — relevance before weight. Correlation is not causation; an anecdote is not a base rate; a vivid example is not a representative one.
- The source of a claim — authority, popularity, tradition, repetition — is not evidence of its truth.
- Unstated premises do the most damage precisely because they're unexamined. Surfacing them is the core move.
- An argument that can explain every possible outcome predicts none. Unfalsifiable is uninformative.
- Absence of evidence and evidence of absence are different claims; so are "not proven" and "proven false."
