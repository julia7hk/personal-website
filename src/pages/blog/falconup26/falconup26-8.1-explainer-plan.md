---
title: "FalconUp 2026 - explainer layer plan"
date: "2026-07-22"
description: "Milestone 8 kickoff: the grade is a letter with no teacher attached — planning the transparency layer, deterministic templates first, an LLM that only phrases numbers it was handed second"
dayNumber: 25
milestone: 8
milestoneTitle: "explainer layer"
---

milestone 6 built the risk engine, milestone 7 made it interactive. so the app
now tells you your portfolio is a C, and lets you move things around until its
a B

what it still doesnt do is tell you *why* in a way that leaves you knowing
something you didnt before. right now the explanation is a little bit of
hardcoded text under the grade. enough to prove the plumbing works, not enough
to teach

### what milestone 8 adds

a transparency layer. the thing that explains the ratings the site gives me, in
a way that teaches me what they mean

the explicit non-goal: <u>this is not an AI chatbot</u>. you dont ask it
questions. it doesnt hold a conversation. it has exactly one job, which is to
narrate numbers the risk engine already computed

that distinction is the whole design. a chatbot is given a topic and generates
claims. this is given claims and generates sentences

### two layers, and the bottom one is the real one

the plan is deterministic first, LLM second, and the deterministic layer is not
a stepping stone i throw away. it stays as the fallback when the LLM layer is
down, rate limited, or returns something the validator rejects

deterministic (PR1):

> Grade: C. Concentration penalty −18: TQQQ is 62% of your portfolio. Leverage
> penalty −12: your effective leverage is 2.4×. Beta penalty −6: portfolio beta
> is 1.4.

LLM (PR2):

> Your portfolio is graded C, mostly because it leans hard on one position —
> TQQQ is 62% of your money, and because TQQQ is 3× leveraged, your effective
> exposure is like having 2.4× your cash in the market. That means a 10% market
> drop hits you closer to 24%. Concentration and leverage are the two biggest
> reasons a beginner portfolio gets fragile; spreading into a broad holding
> would lift the grade.

both are traceable back to the same numbers. the difference is that the first
one states facts and the second one connects them into a story, explains what
leverage actually means, and says so what

the first one is correct. the second one is correct *and* teaches. but it can
only be the second one safely because the first one exists underneath it

### the rule that keeps it honest

the LLM gets the risk data as input and is only allowed to phrase it. no
numbers of its own, no claims the engine didnt make

and the phrasing gets cached, so the same portfolio produces the same
explanation every time. a risk grade that reworded itself on every refresh
would read as unreliable even when the math underneath it never moved. caching
isnt a cost optimisation here, its what makes the output feel like a report
instead of a generation

### the pieces

backend owns the explanation context, frontend just presents it. the risk
engine already exists and already knows why it gave the grade it did — it has
the HHI, the leverage multiple, the beta, and the penalty each one contributed

so what gets built in `backend/explainer`:

- context assembler — pulls the signals out of the risk result
- llm writer — phrases them
- validator — checks the phrasing against the numbers it was given
- cache — deferred to milestone 9

plus `docs/explainer.md` for the implementation plan: the structure of the
query, which signals get handed over, what format comes back

### PR1, deterministic

`templates.py`, which does three things:

- translates jargon → "HHI is 0.42" becomes "62% of your money is in one position"
- explains the concept → why that matters
- orders by impact → biggest penalty first, because thats the one worth fixing

theyre all just strings. pure functions over the risk result, no network, no
model, nothing that can hallucinate. then an API endpoint on top of it

### PR2, the LLM layer

api key, `client.py`, `context.py`, prompts, validator, `cache.py`, endpoints

which is a lot of files for a feature whose entire job is rewording a number i
already have. but every one of them is there to keep the model boxed in — the
context file decides what it sees, the prompts decide what shape comes back,
the validator decides whether it ships, and the cache decides that it only gets
asked once

next: templates
