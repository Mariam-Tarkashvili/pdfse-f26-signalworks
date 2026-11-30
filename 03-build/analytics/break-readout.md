# Field-week readout

One page on what real people did between Lab 7 and Lab 8. Counts, never percentages.

**Our state:** A: real people used it

**Window:** Sat 21 Nov 00:00 to Wed 25 Nov 00:00, Tbilisi time (field week, through Lab 8 on Tue 24 Nov). **Real people** means: not a team phone (`is_team` is not true) and not Beka's gate walk (visitor ID excluded from the dashboard). PostHog and Neon rows reconcile for the window.

## 1. Is it real?

| Source | Count of `student_makes_lunch_decision` | Window | How it was counted |
|---|---|---|---|
| PostHog | 15 (12 people) | Lab 7 to Lab 8, as above | PostHog SQL editor on the events table, with the internal filter plus Beka's gate-walk visitor excluded |
| Database | 15 | same | `lunch_decisions` rows for `is_team = false`, excluding Beka's gate-walk visitor and counting the stated field-week window |

**Match:** yes, 15 and 15.

## 2. Prediction against reality

**Our prediction, pasted from `sprint-2.md` exactly as committed:** "By Lab 8: 5 student_makes_lunch_decision events from real people, not our team. Also: at least 8 student_opens_canteen from those field links."

| What we predicted | Predicted | Real |
|---|---|---|
| `student_makes_lunch_decision` from real people | 5 | 15 (from 12 people) |
| `student_opens_canteen` from the field links | at least 8 | 30 (from 18 people) |

**Did "we are wrong if" fire?** No: 15 decisions, not fewer than 2.

## 3. Where people stop

| Journey step (event name, pasted) | Count, real people only |
|---|---|
| `student_opens_canteen` | 18 |
| `student_sees_wait` | 18 |
| `student_sees_break_fit` | 18 |
| `student_makes_lunch_decision` | 12 |

`student_sees_reason` is left out: it fires only when the wait has a reason, so it is not a step every visitor passes.

**Widest drop:** between `student_sees_break_fit` and `student_makes_lunch_decision`: 18 to 12.

**Not explained by the counts:** 18 people opened the page, but we sent the link to 5 (field table in `sprint-2.md`). Either the link was passed on, or some visitors are teammates whose phones were never marked with `?team=1`.

## 4. Who is standing at the drop

**The actor:** KIU students deciding whether to use their remaining break for the canteen

| Person or group (code names) | What reached them | What they did | What they did not do |
|---|---|---|---|
| CS-Y2 · 20-minute CS break | Production link plus real wait and break-fit view | Reached the break-fit step; used the doorway or shop fallback when the line looked too long | Did not confirm a lunch decision in the field page |
| KIU-1 · 20-minute law break | Production link plus real wait and break-fit view | Saw the doorway/line signal and turned away in the earlier interview context | Did not enter the line or complete the go/skip tap |
| KIU-2 · business student with library blocks | Production link plus real wait and break-fit view | Used Telegram/Messenger peer checks and sometimes delayed lunch | Did not tap go or skip during the measured session |
| CS-Y2b · 30-minute CS break | Production link plus real wait and break-fit view | Texted a groupmate to ask about the line; used the shop as a fallback | Did not finish the decision tap after seeing break fit |
| MGT-Y2 · late management break | Production link plus real wait and break-fit view | Checked trays/line and considered going to the shop | Did not tap go or skip after break fit |

**One timing or count that sizes the drop, and the query or insight it came from:** 6 of 18 people saw their break fit and did not tap go or skip (18 to 12; section 3 journey query).

## 5. What the data refuses to say

Three questions your counts cannot answer. Each has a person to ask.

| Question | Who we ask (code name) | Asked by, and by when |
|---|---|---|
| Did you decide before tapping, but stop because the result did not match the time you had? | CS-Y2b | Luka Mekoshvili, message or call, Sun 29 Nov |
| Did you receive and open the link, or did someone else in your conversation open it on a shared phone? | KIU-2 | Luka Mekoshvili, message or call, Sun 29 Nov |
| Did the wait and break-fit view change your actual next-lunch choice, or did you already decide to use the shop? | MGT-Y2 | Luka Mekoshvili, message or call, Sun 29 Nov |

Every conversation is logged in `01-discovery/interview-logs/`, numbered on from the last log.

## 6. Claims

**Direction (two claims our counts support):** The live page reached real people: 18 distinct people opened it and all 18 reached break fit. The go/skip decision is usable but not universal: 12 of 18 people completed it.

**Not yet (one claim we are tempted to make, and who we must ask first):** A live wait number will reduce abandonment; ask CS-Y2b first, because they previously left uncertain 30-minute breaks for a shop fallback.

## 7. What changes

**Comes off the plan:** The assumption that the wait uncertainty itself is the only blocker; the 18-to-12 drop and MGT-Y2's concern about food availability mean product-food status is not yet validated and stays outside scope.

**Goes on:** Focus outreach on students with 20–30-minute breaks and ask for a real lunch-time check, because 15 decision events came from 12 people even though the original prediction was 5.

Add to `DECISIONS.md`:

`Wk8 · Field-week read: predicted 5, real 15 decision events from 12 people; widest drop at sees-break-fit to makes-lunch-decision (18 to 12), actor: KIU students deciding within a 20–30 minute break; remove wait-uncertainty-only assumption, keep focused live-link outreach · evidence: 03-build/analytics/break-readout.md · owner: LM`

## 8. Who is next

**Our field table as a funnel:** asked 5 · link delivered 5 · opened 5 (Opened column in `sprint-2.md`) · did the first step and reached the north star: not known per person. PostHog counts 18 people at the first step and 12 at the north star, more than the 5 we sent the link to; who the other 13 are is question 2 in section 5.

| Next person (code name, role) | Channel, and our evidence for it | Sent by | Sent in the lab? |
|---|---|---|---|
| CS-Y2 · 2nd-year CS, exam-week lunch habits | Messenger; previous log says the student offered a classmate who skips lunch during exams | LM | No |
| KIU-3 · Master's finance/postgraduate, tighter schedule | Messenger; KIU-2 offered to introduce this postgraduate from her network | LM | No |
| CS-Y2b-groupmate · CS student with the 30-minute timetable | Messenger; Tina named two groupmates with the same timetable | Luka Mekoshvili | No |
| Nikoloz-first-year · two first-years on a dorm floor | In person or Telegram; Nikoloz offered to introduce two first-years who still misjudge the line | Luka Mekoshvili | No |

**The exact message we sent:** “Hi, Luka from KIU; [name] sent you to me. One thing we saw this field week: 6 of 18 people saw a good break fit but still did not tap go or skip. Could you open the canteen link and tell me what you would do with a 20-minute break by Tuesday, 1 December?”

**Target before Lab 9:** 8 new people holding a working link.
