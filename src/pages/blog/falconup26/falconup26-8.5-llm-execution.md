---
title: "FalconUp 2026 - LLM layer execution"
date: "2026-08-11"
description: "Milestone 8 PR2 build: an LLM enrichment layer over the deterministic explainer. One I/O boundary, an anti-hallucination validator, silent fallback to PR1, then a provider swap to Groq and two rounds of prompt rework"
dayNumber: 29
milestone: 8
milestoneTitle: "explainer layer"
---

the plan from last post, built. branch: `m8-pr2-llm-enrichment`

the design principle held the whole way through: the LLM is a constrained
educator. not a chatbot, not an analyst

### the pipeline

```
risk_grade payload
  → templates.explain_grade()     PR1 deterministic baseline, always runs
  → context.build_user_content()  assemble only the safe facts into a prompt
  → client.generate()             one I/O boundary, None on any failure
  → validator.is_valid()          no new number, no new ticker
  → __init__.explain()            merge, or fall back to deterministic
  → GET /api/portfolio/risk/explain
      returns text + source: "llm" | "deterministic"
  → RiskExplainCard swaps the enriched prose in on card expand
```

three guarantees:

- never computes a new figure
- never gives buy/sell advice
- degrades silently to PR1 text when the LLM is unavailable, slow, or
  produces a number or ticker it cannot trace

a missing API key is a supported config, not an error

### commit by commit

**1. narrow the scope.** docs only. `milestones.md` trimmed to what PR2
actually needed to ship

**2. scaffolding.** `anthropic` dependency, lockfile entries, an
`ANTHROPIC_API_KEY` line in `.env.example`. the provider changed later

**3. prompt + context seam.** `prompt.py` holds the single versioned system
prompt. `context.py` is a pure function that turns the deterministic
explanation into the model's user turn

the context function is the experimentation seam: change what the model sees
without touching anything else. it also closes off prompt injection, because
no user free text ever reaches it

**4. validator + tests.** `validator.py`, the anti-hallucination gate. pure
logic. every number and ticker in the rephrased fields (headline, overview,
detail) has to trace back to the engine's grade payload

two allowlists keep it from being absurd:

- finance acronyms that look like tickers: `ETF`, `HHI`
- background digits that appear in ordinary prose: 0 through 3, and 100

**5. thin client.** `client.py`, the sole I/O boundary. no key, import error,
timeout, malformed output: every failure collapses into one signal, `None`

one signal means the caller has one branch to handle, not five

**6. orchestration.** the keystone. `__init__.explain()`:

- run the baseline
- call the LLM
- merge only the dynamic prose fields
- validate
- return with a `source` marker, or return the deterministic copy

wired into `routers/risk.py` through `asyncio.to_thread`, so the blocking
provider call stays off the event loop. orchestration tests added

**7. frontend.** `RiskExplainCard` renders the deterministic copy instantly.
on first expand it fetches `/risk/explain` and, if that succeeds, swaps in the
enriched prose. no spinner, no error state. `source` added as an optional field
on the `RiskExplanation` type

**8. mark PR2 complete.** docs

that was the planned scope. the next three commits came from reading real
output

### swapping to groq

**9. anthropic → groq.** the client now drives Groq's OpenAI compatible
endpoint through the `openai` SDK, `llama-3.3-70b-versatile`, JSON mode. env
var became `GROQ_API_KEY`

the reasoning: the model sits behind a validator and a fallback. a weak
response gets rejected, not shipped. so the job does not need a frontier
model, and a fast free tier is enough. the provider comparison is its own
post: [choosing a free provider](/blog/llm-api-key-8-11-2026)

### rephraser → educator

**10. prompt v2.** rewording the deterministic text was safe but added little.
the model now teaches: what each factor measures, why it matters, what a
healthier picture looks like. all of it grounded in the user's actual grade

**11. prompt v3.** each component's definition already renders directly above
its detail. v2 kept opening the detail by repeating that definition. v3
instructs the model to skip it and go straight to the reader's own figures.
validator test added

### the trajectory

- plumbing
- safety gate
- orchestration with fallback
- frontend
- two rounds of refinement: cost (anthropic → groq), then substance
  (rephraser → non repetitive educator)

the order mattered for the same reason as last post. the validator and the
fallback existed before the prompt was ever tuned, so every prompt change was
cheap to try. a bad version gets rejected, and the reader sees PR1

next: milestone 9, keeping the data fresh without me running scripts by hand
