---
title: "FalconUp 2026 - LLM layer plan"
date: "2026-07-26"
description: "Milestone 8 PR2 planning: an optional enrichment layer — context.py decides what the model sees, client.py makes the call, validator.py rejects anything that drifts, and templates.py from PR1 is the fallback underneath all of it"
dayNumber: 28
milestone: 8
milestoneTitle: "explainer layer"
---

PR1 explains the grade. PR2 makes it read like a person wrote it

the framing that matters: this is an *optional enrichment layer*. not a
replacement for templates, not a dependency the app needs to boot. if the key
is missing, the call times out, or the output fails validation, the page shows
PR1's copy and nobody notices anything is down

three things have to be true before it ships:

- an LLM API key exists and is wired in
- the LLM output passes validation
- the result reads better than the template it replaced

that last one is a real gate. if the prose isnt noticeably better than the
deterministic version, theres no reason to take on a network call and a
provider dependency for it

### the path the data takes

risk data goes in one end, prose comes out the other, through three files:

`context.py` — assembles what the model is allowed to see. pulls the signals
out of the risk result and nothing else. no holdings table, no raw price
history, no user data. the model gets the grade, the per component penalties,
and the figures behind them, because thats the complete set of things its
permitted to talk about

`prompts/v1/` — the prompt templates, versioned as a directory from day one.
versioned because the prompt is the part most likely to change after i read
real output, and i want to be able to say which prompt produced which cached
explanation

`client.py` — the actual API connection. retries, timeouts, the provider call

`validator.py` — checks the phrasing against the numbers it was handed. every
figure in the output has to trace back to something in the context. anything
that doesnt, the whole response is rejected and it falls back to
`templates.py`

`cache.py` — same portfolio, same explanation. the point from the kickoff post
still stands: a grade that rewords itself on every refresh reads as unreliable
even when the math never moved

### why validator.py is the file that matters

the prompt tells the model what to do. the validator decides whether it did

those are different jobs and only one of them is enforceable. a prompt saying
"do not invent numbers" is a request. a validator that scans the output for
figures and refuses any that arent in the context is the thing that actually
holds

and the fallback is what makes rejection cheap. if validation fails and the
only alternative is an error state, theres pressure to be lenient. because
PR1 exists and is already correct, the validator can be as strict as i want —
the worst case of a rejection is slightly stiffer prose

which is the whole argument for having built the deterministic layer first

### the build order

- `context.py` — nothing else can be written until the input shape is fixed
- `client.py` — one call, one provider, hardcoded prompt, prove the connection
- `prompts/v1/` — once theres something to iterate against
- `validator.py` — before any of it is user facing
- `cache.py` — last, because its an optimisation over a path that has to be
  correct first

next: building it
