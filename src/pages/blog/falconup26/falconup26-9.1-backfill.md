---
title: "FalconUp 2026 - incremental backfill"
date: "2026-07-27"
description: "Milestone 9 kickoff: backfill.py stops being a one-shot 5-year dump and starts asking the database what it's missing, with ON CONFLICT DO UPDATE and a xmax = 0 check to tell new rows apart from revisions"
dayNumber: 29
milestone: 9
milestoneTitle: "automatic freshness"
---

milestone 8 finished the explainer. the app can now grade a portfolio, let you
move things around, and tell you in sentences why the grade is what it is

all of that reads from `price_history`, and `price_history` was last filled by
me, by hand, running a script

i want falconup to get its data from the present automatically, instead of
waiting on a one-time backfill script to hand it five years and then go quiet.
so milestone 9 is a pipeline. this post is the first piece of it

### what `backfill.py` was

from milestone 3: a one-shot script that fills the last 5 years of prices and
macro data into Postgres. run it once on a fresh database, get 20k price rows
and the FRED series, done

the unique constraint from milestone 3 meant rerunning it was *safe* —
`uq_price_history_symbol_date` makes duplicate rows impossible — but safe isnt
the same as useful. rerunning it refetched five years to insert nothing

### what it is now

the change is small to describe and it is the whole milestone in miniature:
instead of a fixed window, ask the database what it already has

- if there's no `last_stored` date → the table is empty, fill the last 5 years
- if there is one → fill only what comes after it

so the second run fetches a gap measured in days instead of years, and the
hundredth run fetches whatever happened since the ninety-ninth

`--full` forces the old behaviour. the 5-year window still exists, it just
isnt the default anymore. i want it there for the case where the data is
suspect and i'd rather refetch everything than reason about which rows are
wrong

### inserts had to change too

the old inserts were `ON CONFLICT DO NOTHING`, which is correct when the only
thing you fear is duplicates. it stops being correct once the script runs
regularly, because providers revise. a close that was provisional on friday
can be corrected on monday, and `DO NOTHING` means the database keeps the
provisional one forever

so inserts became `ON CONFLICT DO UPDATE`, with a

```
WHERE ... IS DISTINCT FROM
```

guard on the update. without the guard, every conflicting row gets written
again whether or not anything about it changed — same values, new row version,
dead tuple for the vacuum to clean up. with it, an unchanged row is a no-op at
the storage layer

`IS DISTINCT FROM` rather than `!=` because nulls. `NULL != NULL` is null, not
true, so a plain inequality quietly treats "this column went from null to a
value" as not-a-change

### telling new rows from revised ones

the part i liked. the script prints what it did, and "wrote 412 rows" is a
useless number when some of those are new trading days and some are
corrections to old ones. those two mean very different things — the first is
the pipeline working, the second is a provider changing its mind

Postgres already knows which is which. `xmax` on a returned row is zero when
the row was inserted and nonzero when it was updated, so:

```
RETURNING (xmax = 0) AS inserted
```

gives you a boolean per row, and counting them splits the total into new and
revised with no extra query and no read-before-write

it's an implementation detail leaking out of the MVCC machinery rather than a
documented API, and i'd be more careful with it somewhere load-bearing. for a
script that prints a summary line it's exactly the right amount of effort

### the shape of the change

nothing here is new capability. the script fetched prices before and it
fetches prices now. what changed is that it stopped assuming it was being run
for the first time

which is the only assumption that was ever standing between a backfill script
and a pipeline

next: the yfinance provider edit
