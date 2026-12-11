# Experiment 1

**This is the SignalWorks team's file.** Copied from `Lab-8/templates/experiment-1.md`. The commit that adds this file is the freeze: after it, only the run log and the result sections change.

**The drop this is about:** Widest drop: between `student_sees_break_fit` and `student_makes_lunch_decision`: 18 to 12.

**Baseline, measured before any change:** 12 of 18 real people who saw a break fit made a go or skip decision (6 did not). Field week, 21 to 24 Nov, real people only. Read from `03-build/analytics/break-readout.md`, section 3.

## The bet

| Part | Ours |
|---|---|
| Hypothesis | Students who see a break fit do not tap go or skip because the wait number looks out of date, so they do not trust it enough to decide. |
| Change | For 10 weekdays (Mon 30 Nov to Fri 11 Dec), a teammate sets the wait row in Neon (`canteen_status`) by hand at 12:50 to the current best estimate of the queue, and writes in the run log how they got it (for example "asked the counter"). Nothing else changes. |
| Metric | Funnel in PostHog: `student_sees_break_fit` then `student_makes_lunch_decision`, conversion window 1 hour, internal filter on (team phones and the gate-walk visitor excluded, same as break-readout section 1). Read the Entered and Converted counts for the first 20 real people who see a break fit after the freeze. |
| Success threshold | At least 20 real people in the first 20 break-fit viewers, and 16 or more of those 20 make a decision. Baseline is 12 of 18; 16 of 20 is a gap a few lucky taps cannot explain. |
| Failure threshold | 12 or fewer of the first 20 make a decision (no better than the baseline). |
| Decision rule | **Success (16 or more of 20):** keep the 12:50 update as the standing process; add a DECISIONS line; build the freshness fix (automatic update or staff dashboard, see `03-build/mvp-boundary.md`) in Sprint 3. **Failure (12 or fewer of 20):** stop the 12:50 updates; the wait number is not the reason. Next experiment: the go and skip buttons on a phone, watching three real visitors and writing where they stop. **Unclear (13 to 15 of 20):** run 10 more weekdays and claim nothing new. **Too few cases (fewer than 20 break-fit viewers by Fri 11 Dec):** the run decided nothing. Claim nothing, and the next task is recruiting (break-readout section 8), not another change. |

**Who runs it:** BR (metric, run log) · **Updater at 12:50:** MT (confirm in team chat before the freeze) · **Starts:** Mon 30 Nov, the morning after the freeze commit · **Ends:** Fri 11 Dec

**What we will not change while it runs:** the canteen page layout and copy, the break-fit calculation, the go and skip buttons, the reason text, the guest and host pages, S4b guest email. Keep sharing the field links the way the field week did, and write any spike in visits in the run log.

## Run log

One line each day it runs: what happened, any case that did not follow the plan.

- Day 1 (Mon 30 Nov): no 12:50 update reached `canteen_status`. The live page, checked Tue 1 Dec at 20:10 Tbilisi time, still showed the 18 Nov row (12 minutes, "stuck at the register"). Checked by BR. MT to confirm whether she set the wait anywhere else.
- Day 1 follow-up (MT): I did not set the wait on Mon 30 Nov, in Neon or anywhere else.
- Day 2 (Tue 1 Dec): missed. No 12:50 update; MT did not set the wait.
- Day 3 (Wed 2 Dec): missed. No 12:50 update; MT did not set the wait. MT starts Thu 3 Dec.
- Day 4 (Thu 3 Dec): set 2 min, no reason, at 12:38. Source: a friend at the canteen (no line, 2 minutes to the counter). Set by MT.
- Day 5 (Fri 4 Dec): set 1 min, no reason, at 12:36. Source: MT in the canteen at 12:30, 2 people ahead, 1 minute to the counter.
- Change during the run (Sun 6 Dec, MT): added one consent sentence under the go/skip buttons (commit ca57b0f), required for Milestone 2. Wait number, layout and buttons unchanged.
- Day 6 (Mon 7 Dec): set 7 min, no reason, at 12:38. Source: MT in the line, 7 minutes to the counter, checked at 12:37. Set by MT.
- Cleanup note (Mon 7 Dec, BR): the frozen "will not change" list still says "the guest and host pages, S4b guest email" (left from the Sakhli template). We only have `/canteen`; those products do not exist in this repo. List treated as: do not change the canteen page layout/copy, break-fit, go/skip, or reason text while the experiment runs.
- Day 7 (Tue 8 Dec): missed. No update; MT had no access to a laptop.
- Day 8 (Wed 9 Dec): missed. No update; MT had no access to a laptop.
- Day 9 (Thu 10 Dec): not set. MT in the canteen at about 12:30: 1 to 2 people, no line (heavy snow, fewer students on campus).
- Day 10 (Fri 11 Dec): set 1 min, no reason, at 13:00. Source: MT in the canteen at about 12:30: 1 to 2 people, no line (heavy snow). Set late, after lunch.

## Result (filled in when it ends, not before)

**The metric:** 1 decision from 2 real people who saw a break fit, not the 20 the rule needs. PostHog SQL, Mon 30 Nov to Fri 11 Dec, internal filter on, decision within 1 hour of first seeing the break fit; read Sat 12 Dec by MT · **Which threshold it met:** too few cases.

**What we did, per the decision rule:** the run decided nothing, so we claim nothing about whether a fresh wait makes students decide. The change itself was also weak: the wait was set on 4 of 10 weekdays (Days 4, 5, 6 and 10, Day 10 after lunch), and on Days 9 and 10 heavy snow left almost no one at the canteen. Per the rule, the next task is recruiting (break-readout section 8), not another change. The `DECISIONS.md` line that records it: `Wk9 · Pivot the roadmap: recruiting before features …` (owner MT).
