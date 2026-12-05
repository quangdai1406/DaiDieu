# CNC Shop Management App - Building Plan (Language Assigned)

Summary: 71 tasks. Python: 71. Rust: 0. Python + Rust module: 0.

Source plan: `docs/plans/2026-12-05-cnc-shop-management.md`. Date: 2026-12-05. T1 to T20 are the first build. T21 to T34 add quoting, operator screens and office screens. T35 to T47 add fixtures, purchasing and built-in accounting. T48 to T59 make the app configurable for other shops, with a license by machine count. L1 to L12 are the separate license manager app.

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
- Why: Nine records, simple updates. Speed does not matter.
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
- Why: Page and JSON feed for 9 cards. Python templates are quick.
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

## T21 - Customers and rate settings

- Language: Python
- Why: Settings forms and dated rates. Plain records.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T22 - Quote calculator service

- Language: Python
- Why: Money math on a few lines. Needs clear tests and easy rule changes, which Python gives.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T23 - Quote records

- Language: Python
- Why: Forms, versions and status rules.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T24 - Quote material and tool cost lookup

- Language: Python
- Why: Joins across stock and tool tables.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T25 - Quote print view

- Language: Python
- Why: Print page from templates.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T26 - Convert won quote to job and purchase requests

- Language: Python
- Why: Copies fields and compares stock. Plain logic.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T27 - Operator login and My machine

- Language: Python
- Why: PIN login with proven Python libraries, plus a simple page.
- Scores: Python 79, Rust 68
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T28 - Operator job log in / log out with labor time

- Language: Python
- Why: Time entries on tiny data. Python is enough.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T29 - Operator status report

- Language: Python
- Why: Buttons post small records.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T30 - Operator setup instructions and blueprint viewer

- Language: Python
- Why: Serves files and checks revision. Zoom is browser code.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T31 - Capacity planning

- Language: Python
- Why: Sums hours per machine per week for 9 machines and 5 people. No speed need.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T32 - KPI service and dashboard

- Language: Python
- Why: Queries and ratios over a small database.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T33 - Financial

- Language: Python
- Why: Cost sums and CSV export. Python handles both.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T34 - Role permissions and end-to-end test

- Language: Python
- Why: Role checks and test tools are mature in Python.
- Scores: Python 79, Rust 68
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T35 - Fixture library

- Language: Python
- Why: Records linked to parts and customers. Plain data.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T36 - Quote fixture option and margin floor

- Language: Python
- Why: Three pricing modes and a margin check. Money math is easy to test in Python.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T37 - Labor capacity for people and machines

- Language: Python
- Why: Hours sums for 9 machines and 5 people. No speed need.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T38 - Chart of accounts and general ledger

- Language: Python
- Why: Balanced-entry rule and reversals need careful tests. Python has exact decimal math.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T39 - Vendors, purchase orders, receiving

- Language: Python
- Why: Records and stock updates. Plain logic.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T40 - Vendor bills and accounts payable

- Language: Python
- Why: Due dates, payments, aging. Exact decimal math in Python.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T41 - Tax codes and customer invoices

- Language: Python
- Why: Tax lines and numbering. Exact decimal math in Python.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T42 - Accounts receivable

- Language: Python
- Why: Partial payments and aging. Exact decimal math in Python.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T43 - Automatic postings

- Language: Python
- Why: Rule-driven ledger entries. Rules change often, so Python is easier.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T44 - Expenses and bank reconciliation

- Language: Python
- Why: Records and matching on small data.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T45 - Financial statements

- Language: Python
- Why: Sums over ledger lines for one small shop. No speed need.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T46 - Accounting roles and CSV export

- Language: Python
- Why: Role checks and CSV writing are built into Python tools.
- Scores: Python 79, Rust 68
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T47 - End-to-end test quote to cash

- Language: Python
- Why: Same test tools as the rest of the app.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T48 - Machine configuration

- Language: Python
- Why: Settings forms for any machine count. Plain records.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T49 - People configuration

- Language: Python
- Why: Roles, skills, shifts. Plain records and permissions.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T50 - Cavity and load model

- Language: Python
- Why: Small formulas with limits. Python is easy to test and change.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T51 - Quote labor from attended minutes

- Language: Python
- Why: Money math on top of the load model.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T52 - Attendance schedule warnings

- Language: Python
- Why: Overlap checks on a few machines and people.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T53 - Sales tax engine

- Language: Python
- Why: Rules, dates and rounding need exact decimal math, which Python has built in.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T54 - Accrual month-end entries

- Language: Python
- Why: Rule-driven entries with auto-reversal. Rules change, so Python is easier.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T55 - Company settings and setup wizard

- Language: Python
- Why: Forms and defaults.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T56 - Per-company database, license and backup

- Language: Python
- Why: File handling and key checks with mature Python tools.
- Scores: Python 79, Rust 68
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T57 - CSV import and demo data

- Language: Python
- Why: CSV reading is built into Python.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T58 - License by machine count

- Language: Python
- Why: Signature check and a counter. Mature Python crypto libraries exist.
- Scores: Python 79, Rust 68
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## T59 - Two-company test

- Language: Python
- Why: Same test tools as the rest of the app.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L1 - License format and signing library

- Language: Python
- Why: Mature Python signing libraries. Exact tests for dates and limits.
- Scores: Python 79, Rust 68
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L2 - License manager skeleton and key storage

- Language: Python
- Why: Login and encrypted key storage with proven Python libraries.
- Scores: Python 79, Rust 68
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L3 - License customers and contacts

- Language: Python
- Why: Plain records.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L4 - Plans and pricing settings

- Language: Python
- Why: Money math with settings. Exact decimals are built into Python.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L5 - Issue license

- Language: Python
- Why: Builds and signs a key. Uses the shared library.
- Scores: Python 79, Rust 68
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L6 - Renewals

- Language: Python
- Why: Lists and re-issue.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L7 - Trials

- Language: Python
- Why: Date lists and conversion.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L8 - Orders and payments

- Language: Python
- Why: Money records with exact decimals and CSV export.
- Scores: Python 75, Rust 63
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L9 - Support log

- Language: Python
- Why: Plain records and sums.
- Scores: Python 68, Rust 53
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L10 - License reports

- Language: Python
- Why: Sums over a small database. No speed need.
- Scores: Python 68, Rust 60
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L11 - Key rotation and revoke list

- Language: Python
- Why: Several public keys, same Python library.
- Scores: Python 79, Rust 68
- Details from the original plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated in the plan (tasks are listed in build order). Test command: see the plan, section 9.

## L12 - Audit, backup and end-to-end test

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
