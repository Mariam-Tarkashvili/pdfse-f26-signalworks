# Unit economics

Labels used in this file: **observed** (it happened and we counted it), **decided** (we chose it), **guessed** (nobody has seen it yet). The model is `04-gtm/financials/model-12-month.csv`; the sheet link is in the README.

## 1. What we believed (pause 1, pasted unchanged)

| | MT | BR | LM |
|---|---|---|---|
| Cost to get one person using it | 0 to 1 GEL | 0 GEL | 140 GEL |
| What they would pay per month | 0.05 GEL ("nothing really") | 1 GEL | 120 GEL |
| How many months they would stay | During their studies at KIU, so it varies | 4 | 2 |
| The one we were least sure of | The price: "I wouldn't pay for this, but it would be super nice to have" | The price: we have never asked anyone to pay | Retention: the product has not been watched over months |

## 2. What one active user cost us

| | Amount |
|---|---|
| Hours spent getting people to use it: MT 1.1 (group chats, telling people in person, wait updates for Experiment 1), BR 1.5 (messaging field-week people, reminding them to open the link), LM 15 (field-week links, canteen, setup, messages and interviews) | 17.6 hours x 15 GEL = 264 GEL |
| Cash spent: LM 40 GEL, MT 0, BR 0 | 40 GEL |
| **Total spent** | **304 GEL** |
| People reached (opened `/canteen`, team phones filtered out), 21 Nov to 20 Dec 2026, PostHog | 25 |
| Active users (tapped go or skip at least once, `student_makes_lunch_decision`), same window | 17 |
| **Cost per active user** | **304 / 17 = 17.9 GEL**, observed |

The hourly rate, 15 GEL, is the course's rate for a founder hour (decided). Hours are as each of us reported them; LM's include interviews, so the cost may be a little high. Only counting cash, it would read 40 GEL in total: wrong by a factor of more than seven.

## 3. Our inputs, labelled

| Input | Value | Label | If observed: how many, and when. If guessed: why this number |
|---|---|---|---|
| Reach: new people per month | 25 | observed | 25 real people opened `/canteen`, 21 Nov to 20 Dec 2026 (PostHog, team filtered out) |
| Cost to reach one person, GEL | 12.16 | observed | 304 GEL for 25 people reached (section 2) |
| Activate: share who become active | 0.68 | observed | 17 of 25 people reached tapped go or skip, 21 Nov to 20 Dec 2026 |
| Pay: share of active users who pay | 0.67 | observed | 2 of 3 students asked gave a February 2027 date to pay 1 GEL (`04-gtm/pricing-test.md`, 22 Dec 2026). Dates, not payments: nobody has paid yet, and 3 is a small number |
| Price per month, GEL | 1 | decided | The price in `04-gtm/pricing-test.md`. Nobody has paid it yet |
| Cost to serve one customer per month, GEL | 0.10 | guessed | Hosting is on free tiers (Vercel, Neon, PostHog). This leaves out the teammate who sets the wait by hand every weekday |
| Leave: share of paying customers who leave each month | 0.25 | guessed | About 4 months, one semester (BR's gut number). Students stop needing it in exam breaks and summer; the product is weeks old |

Guesses counted: 2 of 7 (cost to serve, leave).

## 4. One customer

| Result | How | Value | Label |
|---|---|---|---|
| Margin per month | price minus cost to serve | 0.90 GEL | guessed |
| Months a customer stays | 1 divided by Leave | 4 months | guessed |
| Lifetime value (LTV) | margin x months | 3.60 GEL | guessed |
| Cost per paying customer (CAC) | cost to reach one, divided by (Activate x Pay) | 26.69 GEL | observed inputs, small numbers |
| LTV to CAC | LTV divided by CAC | 0.13 to 1 | guessed |
| Payback, in months | CAC divided by margin | 29.7 months | guessed |

What changed from section 1, in one sentence: our gut said getting a student costs 0 to 140 GEL; counted, it is 17.9 GEL per active student and 26.69 GEL per paying one, and at 1 GEL a month a student never pays that back.

## 5. The kill assumption

| The guess | Worst value we could plausibly see | LTV to CAC then |
|---|---|---|
| Cost to reach one person | 24.32 GEL (twice the hours) | 0.07 to 1 |
| Activate share | 0.33 (1 in 3) | 0.07 to 1 |
| Pay share | 0.20 (1 of 5 keeps the date) | 0.04 to 1 |
| Cost to serve per month | 1.20 GEL (the hand update: about 10 minutes a weekday, about 55 GEL a month of our time, shared by about 45 paying students in month 12) | below 0: we lose money on every student, every month |
| Monthly leave share | 0.50 (2 months, LM's gut) | 0.07 to 1 |

At today's numbers we are already under 1 to 1 (0.13). Cost to serve is the one row that turns each student into a loss every month, the MoviePass shape: the more students, the more update hours.

**The business fails if:** the cost to serve one paying student reaches 0.90 GEL per month, because the margin, lifetime value and LTV-to-CAC ratio become too small to recover acquisition cost.
**We will know by:** 11 February 2027, the first stated payment date, or by observing actual monthly cost to serve.
**Who finds out:** LM
**Our counter-move, if we have one:** the wait has to come from someone who is at the canteen anyway (canteen staff, or the AI note feature with staff approving), not from a teammate walking over; if that cannot happen, the student should not be the one who pays.

## 6. The investor's three questions

| The cell they will push on | Our answer: "It is a guess. We find out by ___, by ___." |
|---|---|
| Pay share | It is 2 dated commitments out of 3 asks, not payments. We find out by asking the last two of our five and seeing who pays on their date, by 11 February 2027. |
| Cost to serve | It is a guess, and it leaves out our own update time. We find out by logging every minute spent setting the wait for four weeks, by 31 January 2027. |
| Leave | It is a guess: the product is weeks old. We find out by counting how many of February's payers pay again in March, by 31 March 2027. |

Default alive or default dead, on today's costs and today's revenue: dead. Every month we spend about 304 GEL of time and cash reaching 25 people and earn about 11 GEL in month one.
The question we could not answer in the lab: who could set the wait every weekday without it costing us an hour of our own time? MT asks the canteen staff.

## 7. One salary

One modest salary for a year: 30,000 GEL (2,500 GEL a month, decided). What one customer brings in a year, after the cost of serving them: 3.60 GEL (0.90 GEL a month for 4 months). Customers needed to pay one person: about 8,300 paying students, every year. Customers like this that exist and that we can reach: KIU has about 1,500 students in total (Wikipedia, "Students: 1500+", checked 25 Dec 2026), and only some eat at the canteen. Even if every one of them paid for 4 months, that is about 5,400 GEL a year (1,500 x 3.60), under a fifth of one salary: the student cannot be the only payer.
