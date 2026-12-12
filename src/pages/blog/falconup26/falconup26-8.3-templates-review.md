---
title: "FalconUp 2026 - explainer code review"
date: "2026-07-25"
description: "Milestone 8 PR1 review: the explain endpoint reran the entire risk pipeline for data the dashboard had already fetched, so the explanation moved onto the risk response and the dashboard dropped from four fetches to three"
dayNumber: 27
milestone: 8
milestoneTitle: "explainer layer"
---

card ships, copy reads fine, severity badges land where they should. so the
read back through PR1 before merging

### finding #1 🟡 — the explain endpoint reruns everything

`/risk/explain` was written as a normal read endpoint, which was the mistake.
it pulls holdings, fetches quotes, pulls five years of history, runs the query,
computes per symbol beta, runs the whole risk engine, and then hands the result
to `explain_grade()`

every one of those steps had already happened, about forty milliseconds
earlier, because the dashboard had just called `/risk` to render the grade card
directly above the explanation card

so the explainer — a function whose entire job is string formatting over
numbers that already exist — was paying the full cost of recomputing them

not wrong. just the same pipeline twice for one page load

### the fix is relocation, not deletion

the dashboard's `fetchRiskData` had a `Promise.all` with four fetches in it:

```js
const [riskRes, explainRes, corrRes, stressRes] = await Promise.all([
  fetch("/api/portfolio/risk", ...),
  fetch("/api/portfolio/risk/explain", ...),
  fetch("/api/portfolio/correlation", ...),
  fetch("/api/portfolio/stress?scenario=all", ...),
]);
```

the obvious move is to delete the second line. the reason that doesnt work on
its own is that the explanation card needs what that line returned

so the explanation goes onto the `/risk` response first, as a new
`risk_grade_explanation` field. `/risk` has the grade object in hand at that
point anyway, and `explain_grade()` is a pure projection over it, so attaching
the explanation costs nothing beyond the string formatting

then the fetch is genuinely redundant, and can go:

```js
const [riskRes, corrRes, stressRes] = await Promise.all([
  fetch("/api/portfolio/risk", ...),
  fetch("/api/portfolio/correlation", ...),
  fetch("/api/portfolio/stress?scenario=all", ...),
]);
```

the card now reads `riskData.risk_grade_explanation` instead of the deleted
fetch's result. four down to three

### what stayed

`/risk/explain` still exists on the backend. the dashboard just doesnt call it

worth keeping because its the endpoint that answers "explain this grade" on its
own, and milestone 9 is going to want exactly that shape when the LLM layer
needs a single portfolio explained outside a dashboard render. deleting it
would mean rebuilding it in two weeks

### the thing i want to remember from this

the finding wasnt "this endpoint is slow". it was that two cards sitting
vertically adjacent on the same screen were each independently deriving the
same numbers, because they were written as two features instead of one view

the fix wasnt caching, or memoising the risk engine, or any of the moves that
make a duplicate computation cheaper. it was noticing the data already had a
ride going the same direction

next: planning PR2
