# Competitive analysis

Our competitor is whatever KIU students do today when they do not know the canteen wait. The rows are their jobs, not our features.

## 1. What they use today

From `01-discovery/competitive-landscape-seed.md`.

| What they use | Kind: direct, indirect, workaround, or nothing | Who told us (log numbers) |
|---|---|---|
| Looking at the line from the door or the glass wall, and guessing | workaround | 01, 04, 05, 10 |
| Texting a friend who is already inside (Messenger, Instagram, Telegram) | indirect | 02, 05, 07 |
| A snack from the shop or vending machine, or Glovo/Wolt ordered ahead | workaround | 01, 03, 04, 06, 07, 08 |
| Skipping lunch until the evening | nothing | 02, 04, 07, 10 |
| A live queue tracker for the canteen | direct | nobody mentioned using one; log 06 asked to be told if one launches |

## 2. The table

| Job (log numbers) | Looking from the door | Texting a friend inside | Snack, vending machine or Glovo | Skipping lunch | SignalWorks |
|---|---|---|---|---|---|
| Know how long until food, before leaving class (04, 05, 07) | No: shows the crowd, not the time. "Looks small from the outside, but inside it gets stuck at the register" (05) | Sometimes: "Sometimes she answers, sometimes not" (07) | Not needed | Not needed | Yes, when we set it that day: 4 of 10 weekdays in Experiment 1. **We lose on reliability** |
| Decide in seconds, for free (01, 04, 10) | **Yes, every time, nothing to open** | Slow: wait for a reply | Yes | Yes | Seconds, but only if the number is fresh. **We lose** |
| Not be late for the next class (01, 05) | No: you find out inside the line | No | Yes, eaten while walking | Yes | Yes: shows when you would have food against your class time |
| Get a real meal inside a 20 to 40 minute break (06, 07, 08) | Sometimes | Sometimes | A snack for 4 to 6 GEL, or delivery for 8 to 10 GEL extra (01, 03, 06) | No | Helps decide; does not bring food. **We lose** |
| Know whether food is still left (03, 08) | No | Sometimes | Yes | Not needed | No: cut on purpose. **We lose** |

Rows we lose: 4 of 5 (one on reliability, three outright).

## 3. What each lost row means

| Row we lose | Next piece of work, or a refusal? | Why, and where it is written (`DECISIONS.md` or `positioning.md`) |
|---|---|---|
| Know how long until food (reliability) | Next piece of work | The wait is only as good as its last update; Experiment 1 set it on 4 of 10 weekdays. `DECISIONS.md` Wk9 and Wk10 kill assumption: the wait must come from someone at the canteen anyway |
| Decide in seconds, for free | Next piece of work | The door is free and always there. We only win if our number is fresh at 13:00; same work as the row above |
| Get a real meal | Refusal | We do not sell or deliver food. `positioning.md`, refusal 3 |
| Know whether food is still left | Refusal, for now | Cut to keep the test about the wait. `03-build/mvp-boundary.md` cut list; `positioning.md`, refusal 2 |

## 4. The one to beat

Looking from the door holds the job today: it is free, takes seconds and every student does it first (01, 04, 10). What it cannot do is turn the crowd into minutes: "you genuinely have no way of knowing if it'll take 5 minutes or 20 minutes" (04). A student switches only if our number is right at 13:00 every weekday, so that checking the phone beats walking to the door.
