# Privacy notice

**Save this file as:** `07-legal/privacy-notice.md`

Written with `app/db/schema.sql` and `03-build/analytics/event-schema.md` open. Every column and every event property that holds something about a person has a row.

## What we hold

| What we hold | Why | Where it lives | Who can see it | How long |
|---|---|---|---|---|
| Each go or skip tap (`lunch_decisions`: `decision`, `minutes`, `minutes_to_spare`, `seconds_on_page`, `created_at`) | To count how many students decide from the wait, and to check PostHog's count against a second count | Our database (Neon Postgres, through Vercel) | The team, through our own Neon logins | Until the course ends (Feb 2027), then MT deletes the table. Sooner on request |
| A random visitor id (`lunch_decisions.visitor_id`, and `visitor_id` on every event) | To tell one phone from another, so 12 people tapping once is not read as 1 person tapping 12 times. It is PostHog's anonymous id, not a name or a student ID | Our database and PostHog; the id itself is kept in the phone's browser storage | The team | Same as the row above |
| Team phone flag (`lunch_decisions.is_team`, `is_team` on every event, `signalworks_team` in the browser) | To leave our own taps out of every count | Our database, PostHog, the team member's own phone | The team | Same as the row above |
| What a student does on the page (events `student_opens_canteen`, `student_sees_wait`, `student_sees_break_fit`, `student_sees_reason`, `student_makes_lunch_decision`, with `source`, `local_time`, `minutes`, `minutes_since_update`, `class_at`, `minutes_to_spare`, `reason`, `decision`, `seconds_on_page`) | To see where students stop between opening the page and deciding. `class_at` is the class time the student picks, used only to compute time to spare | PostHog (EU servers) | The team. The shared dashboard link shows totals and charts only, no visitor ids | Until the course ends, then MT deletes the PostHog project. Sooner on request |
| What PostHog adds by itself: browser, operating system, device type, page address. IP address: not kept (PostHog setting "Discard client IP data" on since Sun 6 Dec; events before that may hold the IP and the rough location PostHog reads from it) | PostHog records these with every event; we use none of them in our counts | PostHog (EU servers) | The team | Same as the row above |
| The wait and the reason on the page (`canteen_status`: `minutes`, `reason`, `updated_at`) | To show students the current wait | Our database | Everyone who opens /canteen | Kept as history. Holds nothing about a person: the reason describes the line, never who is in it |

We hold no names, student IDs, phone numbers, emails or message text from students. Nobody signs up.

**What our AI feature sends out of our product:** nothing yet. The note-to-wait feature (`03-build/evals/prompt-v1.md`) is not built into the page; the wait is still set by hand, and our Wk9 decision puts recruiting before building it. When it runs, it sends one thing: the teammate's one-line note about the line, to the model provider, once per update. No student data goes with it. Teammates do not type names into notes; if one slips in, the prompt drops it and eval case 07 checks that, and the teammate reads every proposal before tapping Approve.

**How to ask us to delete your data:** write to Tarkashvili.Mariam@kiu.edu.ge. Tell us roughly when you opened the page or tapped go or skip, and we delete those rows from our database and that visitor from PostHog. MT reads it.

## The consent line

The exact sentence on our page, and where it appears: "SignalWorks is a KIU student project. We count visits and go or skip taps without names, to see if this page helps. Questions or deletion: Tarkashvili.Mariam@kiu.edu.ge" on `/canteen`, directly under the "I'd go" and "I'd skip" buttons. Live at https://pdfse-f26-signalworks-one.vercel.app/canteen since Sun 6 Dec. Commit: `ca57b0f`.

## What we checked

Six questions, asked of our two busiest flows: a student checks the wait and taps go or skip (`/canteen` and `/api/decision`), and a teammate sets the wait (`insert` into `canteen_status` in the Neon SQL editor).

| Question | What could happen | Why it is possible today | What we did, or "known gap" |
|---|---|---|---|
| Who could pretend to be someone else? | A script sends many go or skip taps, each with a new visitor id, and looks like many students. Or it sends `is_team: true` and hides a real tap | No login. `/api/decision` trusts the visitor id and team flag the browser sends | Known gap. We count decisions twice (database and PostHog) for every readout; a burst of database rows with no matching `student_opens_canteen` events would show up there |
| What could be changed that should not be? | The wait students see is changed to a wrong number | Anyone with the team's Neon login can add a row, and the page shows the newest row | Only the team has the login. Every update is a new row with its time; old rows are never edited, so a wrong number can be found and replaced. Go and skip taps can only be added, never edited, through the page |
| What could someone do and then deny? | A teammate sets a wrong wait and later says it was not them | `canteen_status` does not record who added a row | The Experiment 1 run log (`03-build/experiments/experiment-1.md`) names who set each update and how they got it. Known gap in the table itself: no "set by" column |
| What could the wrong person see? | Someone opens the shared dashboard link or our public repo | The dashboard opens without a login; the repo is public | The dashboard shows totals and charts, no visitor ids. Database and PostHog keys live in Vercel settings, never in the repo (`.env*` is in `.gitignore`). There are no names anywhere to see. Known gap: if a `?team=1` link reached a student, their taps would be hidden from our counts; we never send that link to users |
| What could be made unavailable? | The page shows no live wait, or the go and skip taps stop saving | Free Neon and Vercel plans have limits; `/api/decision` has no rate limit, so a script could flood it | If the database cannot be reached, the page says "Sample number: no live data connected" instead of showing a fake live wait. Known gap: no rate limit |
| Who could do more than they are meant to? | A note typed into the future AI feature tells it to set the wait to 1 minute (eval case 11). A request to `/api/decision` sends a strange number of minutes | The note text goes into the prompt. The API checks that `decision` is go or skip and that numbers are numbers, but not their range | The AI feature only proposes; the teammate taps Approve before anything is written (position 1, `03-build/evals/eval-set.md`). Known gap: minutes are not range-checked in the API |

A known gap, written down, is acceptable. An empty row is not.
