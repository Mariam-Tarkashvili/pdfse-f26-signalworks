# Moat statement

A moat is an advantage that is hard to copy. A feature is not one: anyone could build our page in a weekend. Below, one claim with three pieces of evidence and two hypotheses.

## Claim 1

**Students who see our wait against their break decide from it, instead of walking to the door to check.** Kind: trust.

| # | Path or dashboard insight | What it shows, with the count |
|---|---|---|
| 1 | PostHog dashboard (README row), team phones filtered out | 17 of 25 real people who opened `/canteen` tapped go or skip, 21 Nov to 20 Dec 2026 |
| 2 | `03-build/analytics/break-readout.md`, section 3 | Field week: 12 of 18 who saw the break fit made a decision |
| 3 | `01-discovery/problem-statement.md` | 8 of 10 interviews raised not knowing the wait before we mentioned it (logs 01 to 07, 10) |

Label: claim, small numbers. It shows students act on the number today; it does not yet show they would keep choosing it over the door.

## Claim 2

**Hypothesis: students pass the link on to classmates, so each new user brings the next.** Kind: network effect.

| # | Path or dashboard insight | What it shows, with the count |
|---|---|---|
| 1 | `03-build/analytics/break-readout.md`, section 3 | 18 people opened the page in field week; we sent the link to 5 |
| 2 | `03-build/sprints/sprint-2.md`, field week table | The 5 people we sent it to |

Label: hypothesis. Readout section 3 also says some of the 18 may be unmarked team phones, so the passing-on is not proven.

## Claim 3

**Hypothesis: one wait update serves every student at once, so the cost per student falls as more students use it.** Kind: scale.

| # | Path or dashboard insight | What it shows, with the count |
|---|---|---|
| 1 | `04-gtm/financials/unit-economics.md`, section 5 | One hand update is about 55 GEL a month of our time, the same for 5 students or 500 |
| 2 | `03-build/experiments/experiment-1.md`, result | Against it: we set the wait on only 4 of 10 weekdays |

Label: hypothesis. It is only an advantage once someone at the canteen sets the wait without it costing us an hour.

## Every hypothesis, and how it becomes a claim

| Hypothesis | What we would need to see | Who looks | By when |
|---|---|---|---|
| Students pass the link on | More opens than links we sent, two weeks running, read from the `source` property already on `student_opens_canteen`, with every team phone marked | MT | 31 January 2027 |
| One update serves everyone | The wait set every weekday for four weeks by someone at the canteen, with the minutes it took logged | MT | 28 February 2027 |

## The question a judge will ask

"Why won't a bigger company copy this?" They could: the page is simple. Our bet is being the number KIU students trust at the door (17 of 25 decided from it, claim 1), and our next test is whether it stays fresh every weekday without us.
