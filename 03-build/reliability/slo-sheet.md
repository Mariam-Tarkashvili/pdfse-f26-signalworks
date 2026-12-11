# SLO sheet

**Save this file as:** `03-build/reliability/slo-sheet.md`

One promise. Not a list.

| | |
|---|---|
| **The promise, in our user's words** | "I stand at the door and can't tell whether it's five minutes or twenty-five." (log 07, minute 6, before we said anything about waiting). Our promise back: when a student opens `/canteen` at lunch, the wait they see was set during that lunch, not days ago. A stale number is the same as no number: she skips or is late to class (logs 04, 06, 07). |
| **Indicator (how we measure it)** | `minutes_since_update` on the event `student_sees_wait` (`03-build/analytics/event-schema.md`, Live: yes). Read with the PostHog SQL query below, real people only (`is_team ≠ true`, gate-walk visitor excluded), weekdays 12:00 to 14:59 Tbilisi time. |
| **Target and window** | 90 percent of lunchtime `student_sees_wait` events show `minutes_since_update` of 60 or less, over every 10 weekdays (two weeks). |
| **Error budget** | 1 in 10 lunchtime views may show a wait older than 60 minutes. At field-week traffic (about 30 views in a week) that is about 3 stale views in two weeks. |
| **What we do when the budget is spent** | The 12:50 hand update gets a second one at 13:30, and no new feature work starts until the next 10 weekdays are back inside the target. MT decides, because MT does the updates. |
| **Today, with honest numbers** | 2 real lunchtime views since the hand updates started (Thu 3 Dec to Fri 11 Dec), both within 60 minutes; worst: 5 minutes. Field week (21 to 24 Nov): 0 real views on a weekday between 12:00 and 15:00, so 0 measurements for this promise; all 30 field-week views of the wait showed the row from 18 Nov, days old. Read Sun 6 Dec and again Sat 12 Dec, after Experiment 1 ended, by MT with the query below: the same 2 both times. 2 measurements are far too few to claim 90 percent of anything; the method is set, the claim waits for volume. |
| **Known risk** | The wait is only fresh if one person (MT) is at or near the canteen at 12:50. During Experiment 1 (Mon 30 Nov to Fri 11 Dec) the wait was set on only 4 of 10 weekdays. |

## The query (PostHog → SQL)

```sql
select
  multiIf(timestamp < toDateTime('2026-11-25 00:00:00', 'Asia/Tbilisi'), 'field week',
          timestamp >= toDateTime('2026-12-03 00:00:00', 'Asia/Tbilisi'), 'since 3 Dec',
          'between') as period,
  count() as lunchtime_views,
  countIf(toFloat(properties.minutes_since_update) <= 60) as within_60,
  max(toFloat(properties.minutes_since_update)) as worst_minutes
from events
where event = 'student_sees_wait'
  and properties.is_team != true
  and properties.visitor_id != '01a1fdc4-e63a-7e6a-9ab2-8f5f15706bab'
  and toDayOfWeek(toTimeZone(timestamp, 'Asia/Tbilisi')) <= 5
  and toHour(toTimeZone(timestamp, 'Asia/Tbilisi')) between 12 and 14
  and timestamp >= toDateTime('2026-11-21 00:00:00', 'Asia/Tbilisi')
group by period
order by period
```
