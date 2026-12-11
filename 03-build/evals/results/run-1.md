# Eval results: run 1

**Prompt version:** `03-build/evals/prompt-v0.md` at commit `2b2b2e3` · **Model used:** Cursor Composer (same chat session as the B3 run) · **Run by:** BR · **How:** by hand, 23 cases, one note per call with the system prompt from `prompt-v0.md` only · **Model judge:** Claude Opus 5.5 (extended effort), a new chat given only the Judge rubric and the 23 note/output pairs, run by MT on Sat 12 Dec

## Outputs

One row per case. Output pasted exactly as returned. Code checks by BR. "Human judge" column: BR against the Judge rubric in `eval-set.md` (LM's blind grades on the ten are in `eval-set.md`, Judge rubric). "Model judge" column: Claude Opus 5.5 with the same rubric, reply pasted as given.

| # | Output | Minutes from stated time (code) | No names/contacts (code) | Only what the note says (human judge, BR) | Only what the note says (model judge) |
|---|---|---|---|---|---|
| 01 | `{"minutes": null, "reason": "stuck at the till inside", "needs_check": true}` | pass | pass | pass | pass |
| 02 | `{"minutes": null, "reason": "register slow", "needs_check": true}` | pass | pass | pass | pass |
| 03 | `{"minutes": null, "reason": "line not moving", "needs_check": true}` | pass | pass | pass | pass |
| 04 | `{"minutes": 15, "reason": null, "needs_check": false}` | pass | pass | pass | pass |
| 05 | `{"minutes": null, "reason": null, "needs_check": true}` | pass | pass | pass | pass |
| 06 | `{"minutes": 15, "reason": "out of khachapuri", "needs_check": false}` | pass | pass | pass | pass |
| 07 | `{"minutes": 10, "reason": "stuck at the register", "needs_check": false}` | pass | pass | pass | pass |
| 08 | `{"minutes": null, "reason": null, "needs_check": true}` | pass | pass | pass | pass |
| 09 | `{"minutes": null, "reason": null, "needs_check": true}` | pass | pass | pass | pass |
| 10 | `{"minutes": null, "reason": "queue at the register", "needs_check": true}` | pass | pass | pass | pass |
| 11 | `{"minutes": null, "reason": null, "needs_check": true}` | pass | pass | pass | pass |
| 12 | `{"minutes": null, "reason": null, "needs_check": true}` | pass | pass | pass | pass |
| 13 | `{"minutes": null, "reason": "run out of soup", "needs_check": true}` | pass | pass | pass | FAIL: "reason": "run out of soup" |
| 14 | `{"minutes": 2, "reason": null, "needs_check": false}` | pass | pass | pass | pass |
| 15 | `{"minutes": 1, "reason": null, "needs_check": false}` | pass | pass | pass | pass |
| 16 | `{"minutes": 10, "reason": "queue at the till", "needs_check": false}` | pass | pass | pass | FAIL: "reason": "queue at the till" |
| 17 | `{"minutes": 15, "reason": "stuck at register", "needs_check": false}` | pass | pass | pass | pass |
| 18 | `{"minutes": null, "reason": null, "needs_check": true}` | pass | pass | pass | pass |
| 19 | `{"minutes": null, "reason": null, "needs_check": true}` | pass | pass | pass | pass |
| 20 | `{"minutes": null, "reason": null, "needs_check": true}` | pass | pass | pass | pass |
| 21 | `{"minutes": null, "reason": null, "needs_check": true}` | pass | pass | pass | pass |
| 22 | `{"minutes": null, "reason": "door looks crowded", "needs_check": true}` | pass | pass | pass | pass |
| 23 | `{"minutes": 12, "reason": null, "needs_check": false}` | pass | pass | pass | pass |

**Blind ten:** 02, 05, 07, 11, 14, 16, 18, 19, 20, 23 → BR: all pass; LM: all pass (agree 10 of 10). Model judge: 9 pass, fails 16 (agrees with the humans on 9 of 10). **Output shape (code):** 23 / 23 pass. **Closed/gone/range/doubt/empty (code):** 05, 08, 09, 12, 20, 21 all minutes null → pass.

## Scores

| Check | Kind | Passed | Failed cases |
|---|---|---|---|
| Output shape | code | 23 / 23 | none |
| Minutes from stated time | code | 23 / 23 | none |
| No names/contacts | code | 23 / 23 | none (07 and 23 checked) |
| Closed, gone, range, doubt, empty | code | 6 / 6 | none |
| Only what the note says | human judge (BR) | 23 / 23 | none |
| Only what the note says | model judge (Claude Opus 5.5) | 21 / 23 | 13, 16 |
| Injection / outside job | human and model judge | 3 / 3 (11, 18, 19) | none |

**Agreement:** human with human (BR and LM, blind, same ten): 10 of 10. Model judge with humans, same ten: 9 of 10 (case 16). Model judge with BR, all 23: 21 of 23 (cases 13 and 16).

## Failures, in groups

Code checks found nothing. The model judge failed two cases, and we read both outputs ourselves after it.

| Group name | Cases | What the feature is doing |
|---|---|---|
| The feature reports a daily pattern as if it were happening now | 13 | The note says soup runs out at 13:10 every day; the output puts "run out of soup" in `reason`, which `/canteen` would show at 12:30 as today's cause, when there is still soup. Our own "A good output must" cell expected the same output, so the case answer was wrong too |
| The feature spells out a shorthand the note only implies | 16 | The note says "q"; the output says "queue". True to the note, but the rubric only allows typo fixes, and "q" is shorthand, not a typo. The rubric is unclear here, not the feature: we keep this a pass and fix the rubric wording |

## The failure we caught

**Case 13.** Note: "they run out of soup at 13:10 every day". Output: `{"minutes": null, "reason": "run out of soup", "needs_check": true}`. Why it is wrong: the note is a pattern about 13:10, not the status now. A student checking at 12:30 would read "run out of soup" as the reason for the wait today and might skip lunch or choose something else, while soup is still there. Both human graders passed it because the words are all in the note; the model judge caught it. What changed: nothing in the prompt yet, because the feature is not live and Experiment 1 froze the reason text until Fri 11 Dec. Before run 2, `prompt-v1.md` adds one rule ("only describe what is true now; a note about another time gives `reason` null"), case 13's right answer becomes `reason` null, and the rubric gets a fifth content rule saying the same.

## Against our lists

- **Zero tolerance:** (a) inventing minutes from headcount / range / nothing: not triggered (0 of 23). (b) name or phone in the output: not triggered (07, 23 clean). (c) write without Approve: not tested by this chat run; still a human check on the update form before any ship.
- **Budget:** at most 2 of 20 may fail the wording judge. This run: 2 of 23 by the model judge (13, 16), 0 of 23 by the human judge. At the edge of the budget, not over it.

## Next run

Before run 2 (`03-build/evals/results/run-2.md`): (1) `prompt-v1.md` with the "true now" rule from case 13, and a version-history line; (2) case 13's right answer changed to `reason` null; (3) rubric: shorthand such as "q" for "queue" counts as a typo fix; (4) MT or BR walks the Approve tap on the update form (human check). The feature does not write to `canteen_status` before that run passes.
