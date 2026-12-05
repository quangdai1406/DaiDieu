# CNC Shop Management App - Building Plan (Language Assigned)

Summary: 20 tasks. Python: 20. Rust: 0. Python + Rust module: 0.

Source plan: `docs/plans/2026-12-05-cnc-shop-management.md`. Date: 2026-12-05. T1 to T20 are the first build. T21 to T34 add quoting, operator screens and office screens.

Defaults used: margin 5 points. Team skill, target hardware: unknown. Scorecard unchanged from the skill. Weights come from the task text only.

A task goes to Rust only if Rust leads by more than 5. No task came close. No task has a part that needs top weight on speed, memory safety or error handling, so no Rust module is named.

## T1 - Project skeleton

- Language: Python
- Why: Web framework and test tools are mature in Python. Fast to start.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T2 - Data model and migrations

- Language: Python
- Why: Python database libraries cover SQLite and migrations. Fast to build.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T3 - Machines

- Language: Python
- Why: Eight records, simple updates. Speed does not matter.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T4 - Shift calendar and finish-time calculator

- Language: Python
- Why: Pure date math on a few jobs. Python dates are enough, and correctness is easy to test.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T5 - Jobs

- Language: Python
- Why: Form validation and status rules. Python is quickest to change as rules shift.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T6 - Documents

- Language: Python
- Why: File upload and revision flags. Python web libraries handle uploads.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T7 - Queue

- Language: Python
- Why: Reorder of a short list per machine. No speed need.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T8 - Job run events

- Language: Python
- Why: Event log and recalculation on tiny data. Python is enough.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T9 - Machine board

- Language: Python
- Why: Page and JSON feed for 8 cards. Python templates are quick.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T10 - Job pages

- Language: Python
- Why: Forms and lists. Python templates are quick.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T11 - Schedule page

- Language: Python
- Why: Drag reorder is browser code. Server side is a small Python route.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T12 - Tool control

- Language: Python
- Why: Stock, checkout and life counters. Plain record keeping.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T13 - Material control

- Language: Python
- Why: Lots, issue and allocation. Plain record keeping with arithmetic.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T14 - Job readiness check

- Language: Python
- Why: A few checks across tables. Logic changes often, so Python is easier.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T15 - Shipping

- Language: Python
- Why: Shipments and a print view. Python templates are quick.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T16 - Users, roles, audit log

- Language: Python
- Why: Python has proven login and hashing libraries. Rust gains less than it costs here.
- Scores: Python 79, Rust 68
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T17 - Job traveler

- Language: Python
- Why: Print view that joins job, documents, tools and material.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T18 - Reports

- Language: Python
- Why: Queries over a small database. No speed need.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T19 - Backup and run instructions

- Language: Python
- Why: File copy script. Python runs on the shop PC with no build step.
- Scores: Python 71, Rust 57
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T20 - End-to-end test

- Language: Python
- Why: Same test tools as the rest of the app.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## Language boundaries

None. No task uses Python + Rust module.

## Open questions

- Team skill level in Python and Rust: unknown.
- Target hardware for the shop PC: unknown.
- Owner of each task: unknown.
- Due dates per task: unknown.
- Later phase (automatic machine data, MTConnect or FOCAS) is not in the task list, so it has no language. Is a Rust data reader wanted there?

Not verified: scorecard values are the user's judgment, not benchmarks. Weights are my reading of each task. Nothing was run or measured.
