# Unit economics

Labels used in this file: **observed** (it happened and you counted it), **decided** (you chose it), **guessed** (nobody has seen it yet).

## 1. What we believed (pause 1, pasted unchanged)

| | Our gut number |
|---|---|
| Cost to get one person using it | 140 GEL (Luka Mekoshvili; guessed) |
| What they would pay per month | 120 GEL (Luka Mekoshvili; guessed) |
| How many months they would stay | 2 months (Luka Mekoshvili; guessed) |
| The one we were least sure of | Customer retention, represented by months stayed; Luka gave no other team values in this checkout |

Mariam and Beka's gut numbers are not present in the repository or this workspace; they must not be inferred.

## 2. What one active user cost us

| | Amount |
|---|---|
| Hours spent getting people to use it: Luka Mekoshvili reported 15 hours for field-week links, canteen, setup, messages and interviews | 15 hours x 15 GEL guessed hourly rate = 225 GEL |
| Cash spent: Luka Mekoshvili reported | 40 GEL, observed/self-reported |
| **Total known Luka cost** | 265 GEL (225 guessed labor + 40 observed cash) |
| People reached (given a working link or account): field-week table | 5 people, observed |
| Active users (used it for its purpose at least once): `student_makes_lunch_decision` | 12 people, observed 21–25 November 2026 |
| **Cost per active user** | 265 / 12 = 22.08 GEL, guessed because the 15 GEL hourly rate is a guess and team hours/cash are incomplete |

## 3. Our inputs, labelled

| Input | Value | Label | If observed: how many, and when. If guessed: why this number |
|---|---|---|---|
| Reach: new people per month | 5 | guessed | Field-week reached 5 people, but no monthly run rate has been observed |
| Cost to reach one person, GEL | 140 | guessed | Luka Mekoshvili's Week 10 gut estimate |
| Activate: share who become active | 0.667 | observed | 12 of 18 people reached the north-star decision step 21–25 November 2026 |
| Pay: share of active users who pay | 0.667 | observed | 2 of 3 completed priced asks gave a February 2027 pay date as of 22 December 2026 |
| Price per month, GEL | 1 | decided | Committed in `04-gtm/pricing-test.md`; 1 GEL/month |
| Cost to serve one customer per month, GEL | 0.10 | guessed | Modest hosting and handling allowance; no measured per-customer cost |
| Leave: share of paying customers who leave each month | 0.50 | guessed | Luka's 2-month gut retention implies 50% monthly leave |

Guesses counted: 4 of 7 (reach, cost to reach, cost to serve, leave).

## 4. One customer

| Result | How | Value | Label |
|---|---|---|---|
| Margin per month | price minus cost to serve | 0.90 GEL | guessed |
| Months a customer stays | 1 divided by Leave | 2 months | guessed |
| Lifetime value (LTV) | margin x months | 1.80 GEL | guessed |
| Cost per paying customer (CAC) | cost to reach one, divided by (Activate x Pay) | 314.49 GEL | guessed |
| LTV to CAC | LTV divided by CAC | 0.006 to 1 | guessed |
| Payback, in months | CAC divided by margin | 349.43 months | guessed |

What changed from section 1, in one sentence: Luka's 140 GEL CAC gut is reduced to 314.49 GEL in this model only after the 66.7% activation and 66.7% observed pay evidence are applied.

## 5. The kill assumption

| The guess | Worst value we could plausibly see | LTV to CAC then |
|---|---|---|
| Cost to reach one person | 280 GEL | 0.0029 to 1 |
| Activate share | 0.20 | 0.0017 to 1 |
| Pay share | 0.10 | 0.0009 to 1 |
| Price per month | 0.50 GEL | 0.0025 to 1 |
| Cost to serve per month | 0.90 GEL | 0.0006 to 1 |
| Monthly leave share | 1.00 | 0.0029 to 1 |

**The business fails if:** the cost to serve one paying student reaches 0.90 GEL per month and leaves the company unable to recover acquisition cost.
**We will know by:** 11 February 2027, the first dated commitment, or by observing actual monthly service cost before then.
**Who finds out:** LM
**Our counter-move, if we have one:** keep the test price unchanged and measure actual hosting, support and data cost per paying customer before recruiting more.

## 6. The investor's three questions

| The cell they will push on | Our answer: "It is a guess. We find out by ___, by ___." |
|---|---|
| Cost to reach one person | It is a guess. We find out by counting team outreach time and cash per paying customer, by 11 February 2027. |
| Pay share | It is observed for 3 completed asks, but only 2 of 5 people have been asked. We find out by completing all five asks, by 24 December 2026. |
| Cost to serve | It is a guess. We find out by measuring hosting, model/API and support cost per paying student, by 11 February 2027. |

Default alive or default dead, on today's costs and today's revenue: dead on the model's 0.006-to-1 LTV/CAC result, because modeled lifetime value is far below acquisition cost.
The question we could not answer in the lab: How much does it actually cost to serve one paying student per month? LM will answer it from measured hosting, API and support records.

## 7. One salary

One modest salary for a year: unknown; no team salary number was provided.
What one customer brings in a year, after the cost of serving them: 10.80 GEL, guessed.
Customers needed to pay one person: unknown until a salary is decided.
Customers like this that exist and that we can reach: unknown; no validated addressable-customer count is in the repository.
