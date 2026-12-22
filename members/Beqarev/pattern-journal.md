# Pattern journal · Beka Revazishvili (@Beqarev)

Same prompt every week: Where did you apply this pattern this week, where did you exercise agency beyond your assigned lane, and what did you hack together to test something faster than the plan allowed? Link the DECISIONS.md lines you drove.

## Week 1 · Act like an owner, not a role

Joined SignalWorks and treated discovery as everyone's job, not only the Discovery lead. Wrote three problem statements from personal observation (clinic wait, Messenger bookings, housing photos vs reality) and committed them to `00-foundation/problem-pool.md` instead of waiting for someone else to fill my share. Signed the team contract as Build lead so repo/code accountability had a named owner from day one.

**DECISIONS.md:** N/A (problem pick came in Week 2)

## Week 2 · Evidence over opinion

Stayed on evidence instead of jumping to a product idea. Helped land the cafeteria-queue investigation by writing ICP v1 (`00-foundation/icp.md`) as one person (Ana), not "students in general", and a falsifiable problem hypothesis (`01-discovery/problem-hypothesis.md`) with a clear "we are wrong if" line before any real interview. Filled three outreach targets in `01-discovery/outreach-tracker.md` so interviews get booked instead of debated. Went beyond the Build lane to do foundation/discovery docs when the team needed them done.

**DECISIONS.md:** team pick line — investigate cafeteria queue uncertainty (owner LM); I did not drive that line, but built ICP + hypothesis evidence that sits under it.

## Week 3 · Kill your favorite idea

My favorite belief was that the real pain is the short break itself, not wait uncertainty. I still put it in the script as an unpicked belief, then asked three real interviews (`01-student-cafeteria.md`, `02-student-exam-week.md`, `03-student-campus-freshman.md`) as asker with Mariam logging. All three raised not knowing the wait before we named it, which supported confirming the team prediction instead of mine. Outside Build: wrote the logs with verbatim quotes and drafted an early affinity map from those nine quotes. Hack: used each log's Prediction check line to tally yes/no for the hypothesis instead of re-reading every transcript. `01-discovery/interview-logs/`, early `01-discovery/synthesis/affinity-map.md`

**DECISIONS.md:** supplied evidence logs 01–03 for the Wk3 confirmed verdict (owner MT).

## Week 4 · The prototype is the conversation

Read Mariam's `02-design/prototype-plan.md` as Build lead so I know what we will actually ship to test: whether a student will decide from a wait signal on a phone instead of walking to the door. Outside my lane, I filled the empty `01-discovery/synthesis/patterns-analysis.md` (five whys on Patterns 1–3) so Milestone 1 rubric row 4 was not missing, and checked it against the problem statement root cause. Hack: started from the three strongest affinity clusters and the root cause already written in `01-discovery/problem-statement.md` instead of redoing five whys from scratch. `01-discovery/synthesis/patterns-analysis.md`, `02-design/prototype-plan.md`

**DECISIONS.md:** Wk4 evidence includes `patterns-analysis.md`, which I completed.

## Week 5 · One metric that matters

As Build lead I stayed with the north star Mariam owned: go/skip decisions from the canteen wait, not page visits. Beyond my lane: I generated the Lovable prototype from `02-design/prototype-plan.md` (exactly three screens, will-not-appear list) and put the link in README so the frozen test had something to hit before production existed. Hack: one evening in Lovable instead of coding three screens by hand, then walked the one action on my phone. `https://kiu-break-bite-clock.lovable.app/`, `docs/ai-usage-log.md`

**DECISIONS.md:** Wk6 prototype track line (owner BR) — written when the prototype shipped.

## Week 6 · The smallest complete journey

I wrote `03-build/architecture/architecture.md` for the five-step journey (phone → Vercel → Neon → PostHog) and created the Next.js app with the first `/canteen` screen so Sprint 1 had a real deploy target. Beyond my lane: pushed the home-page fix when Next 16 broke `force-dynamic` / redirect. Hack: shipped hard-coded wait numbers first so the phone URL worked before Neon was wired. Commits `e48b5b5`, `8041980`, `1c10fc4`.

**DECISIONS.md:** architecture supports the Wk6 MVP boundary (owner MT).

## Week 7 · Ship to learn

Production is live at https://pdfse-f26-signalworks-one.vercel.app/canteen (Mariam finished PostHog, Neon, go/skip, deploy). My Week 7 ship work so far: Sprint 2 hours file, UI polish on the live page, and the Lab 7 walk on mobile data still pending with Mariam on Activity. Beyond my lane: writing Homework 2 ship report with commit links. Hack: small UI polish instead of a redesign so the gate walk stays on one screen. Commits `4a690f7`, `cffab4e`.

**DECISIONS.md:** gate line still open until after the production walk / reconcile. (Gate later closed by MT: Wk7 · Gate passed.)

## Week 8 · Counts before conclusions

Started from Mariam's readout drop (18 saw break fit → 12 decided), not from a new feature idea. Froze Experiment 1 before any change: baseline 12 of 18, one hand change (12:50 Neon wait update for 10 weekdays), success/failure/"too few cases" written first (`bd4dd91`). Beyond my lane: named the Lab 9 AI feature (canteen note → minutes + reason, Approve before write), wrote `prompt-v0.md` and the first 13 eval cases, and added the Wk8 AI feature line to `DECISIONS.md`. Hack: used the real Experiment 1 notes later ("no line, 2 minutes…") as case shapes instead of inventing desk notes. `03-build/experiments/experiment-1.md`, `03-build/evals/prompt-v0.md`, `03-build/evals/eval-set.md`

**DECISIONS.md:** Wk8 · AI feature … · owner: BR

## Week 9 · Checks before shipping

Applied Authority before growing the set: position 1 (drafts for a person), who pays (short-break student), three zero-tolerance guards with code/human checks, budgeted 2/20 wording fails. Grew cases to 23 with every required kind, ran prompt-v0 on all of them into `run-1.md`, wrote the Judge rubric after grading the blind ten, and filled Scores (23/23 code and judge on this run). Beyond my lane: kept the Experiment 1 run log honest when Day 1–3 had no 12:50 update, and added the B6 cleanup line so the frozen "will not change" list no longer looks copied from Sakhli. Hack: graded code checks myself from the Facts column in one pass before waiting on LM's blind grades for the agreement recount. Commits `5defbfa`, `6e22c0e`, `2bfdecf`, `db03de5`.

**DECISIONS.md:** Wk8 AI feature line (still the decision this work implements); pivot/persevere Wk9 line is MT's after run 1.

## Week 10 · A yes that costs something

Lab 10 asked whether a real student would pay, not whether they like the free page. I owned the pricing test. I sent my Lab 10 numbers (hours, cash, gut price) and locked the ask with Mariam at 1 GEL a month from 2 February 2027. I wrote `04-gtm/pricing-test.md` sections 1 to 6 and committed them before anyone was asked (`66612e2`, then `5d0a5aa` after the price correction from 3 GEL to 1 GEL, still before the first ask). The ask is a dated commitment: a February 2027 pay date counts; "maybe" counts as no. I asked CS-Y2 and KIU-1 with the exact words. CS-Y2 replied "No."; KIU-1 replied "February 5, 2027." (`0bd8138`). The test is still open: 1 date from 2 asks, waiting on MT and LM. Beyond my lane: I kept sections 1 to 6 frozen after the asks started, and I did not write answers nobody gave. Hack: dated commitment instead of a deposit, because we have no payment flow and a date still costs the student something. `04-gtm/pricing-test.md`

**DECISIONS.md:** no Wk10 pricing line yet; the test is not finished. Kill-assumption line is MT's after the model.
