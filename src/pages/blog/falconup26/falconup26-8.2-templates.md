---
title: "FalconUp 2026 - deterministic templates"
date: "2026-07-24"
description: "Milestone 8 PR1: hardcoding what every risk component means, a severity scale that picks the wording, explain_grade() over the existing grade object, and a Why this grade card that ships before the LLM exists"
dayNumber: 26
milestone: 8
milestoneTitle: "explainer layer"
---

PR1 of the explainer. the layer that doesnt call a model

the whole point from the planning post was that the deterministic layer is the
real one and the LLM is a phrasing pass on top of it. so this PR has to stand
on its own. if milestone 9 never happened the app would still explain itself,
just more stiffly

### `llm_explainer/templates.py`

one file. hardcoded meanings for every piece of the risk engine

- a definition per component: concentration, correlation, leverage, beta,
  drawdown
- a severity scale: 0.001, 0.5, 0.8, and the bands between them

the definitions are the part that actually teaches. the risk engine already
tells you concentration is 0.62. it does not tell you that concentration is a
measure of how much of your money rides on a few holdings, or why that matters.
thats a sentence that never changes, so it lives as a string

> Concentration measures how much of your money rides on a few holdings or a
> single sector. The more concentrated you are, the more a single bad move can
> hurt the whole portfolio.

written once, correct forever, no model required

### why severity is a number and not a label

the severity thresholds are what turn a penalty into wording. a component that
cost you 25 out of 25 points is not the same sentence as one that cost you 4.6
out of 25, even though both are "a penalty"

so severity is computed as the fraction of the available penalty actually taken,
then bucketed:

- low
- moderate
- high
- severe

0.001 as the bottom cutoff is deliberate. floating point means a component that
took essentially nothing still comes back as `1.4e-15` rather than `0`, and
without a floor that renders as a penalty badge on something that isnt a
penalty. anything under 0.001 is treated as clean

the badge and the closing sentence both come off the same bucket, which is why
severe reads "this is one of the biggest risks in your portfolio" and low reads
"this is a minor contributor to your risk". one source of truth for how alarmed
the copy is allowed to sound

### `explain_grade()`

takes the `risk_grade` object, returns english

no new computation. it already has the score, the letter, the per component
penalty, and the raw figures behind each one. the function is a projection, not
a calculation. for each component it emits: the definition, the figures, the
severity sentence

and it orders by impact. biggest penalty first, because thats the one worth
fixing, which was the rule from the plan

one thing i did not expect to matter: the function has to be fine with a
portfolio where nothing is wrong. an A portfolio produces an explainer with
nothing to explain, and the honest output there is a short paragraph saying so,
not five components each insisting they are low. so clean components collapse
out of the list

### new api

thin, same shape as every other read endpoint in the project. pull the holdings,
run the existing risk engine, hand the result to `explain_grade()`, return it

no caching here. theres nothing to cache, the whole thing is string formatting
over numbers i already computed for the grade card directly above it

### tests

easy for the same reason milestone 6s math tests were easy. pure functions over
a made up risk result, no db, no network, no mocking

the cases worth pinning:

- each severity band produces the right bucket
- a component at exactly 0.0 produces no entry at all
- a component at 1.4e-15 also produces no entry, which is the actual reason the
  0.001 floor exists
- ordering is by penalty size, not by declaration order
- an all clean portfolio returns the short form

### frontend: `RiskExplainCard`

sits directly under the existing risk grade card. collapsible, headed "Why this
grade?", with the summary line visible when collapsed

![The dashboard risk section: the D grade card with per component penalty bars on top, and the expanded Why this grade card underneath listing concentration, leverage, beta, correlation and drawdown with severity badges and plain english definitions](/blog-images/falconup26-8.2-templates/image.png)

the placement is the design. the card above it says concentration cost you 25
points. the card below it says what concentration is and that 25 out of 25 means
this is the worst thing in your portfolio. you read down and the number turns
into a reason

the disclaimer at the bottom is doing real work too: every figure comes from
historical data and your current holdings. worth stating plainly while the copy
is still provably deterministic, because its the claim milestone 9 has to keep
being true once a model is in the loop

### where this leaves PR2

the explainer ships. it works. its just stiff

reading it back, the thing its missing is the connective tissue. it tells you
leverage is 1.4x and that leveraged funds magnify moves. it does not tell you
that your 1.4x leverage and your 0.86 correlation are the same problem wearing
two hats

thats the sentence a model can write and a template cannot, and its the only
reason PR2 exists

next: the LLM layer
