# CNC Shop Management App - Building Plan (Language Assigned)

SUPERSEDED for the shop app: the plan now reuses code from your existing private repository, so the shop app is TypeScript on Node with PostgreSQL (plan section 3A). The Python versus Rust scores below were made before that find and no longer decide the shop app. The license manager (L1 to L6) language is open: choose in L1 after checking Node's built-in cryptography.

Summary at the time: 66 tasks, all scored Python.

Defaults used: margin 5 points. Team skill, target hardware: unknown. Scorecard unchanged from the skill. Weights come from the task text only.

## T1 - Project skeleton

- Language (before reuse find): Python
- Why: Web framework and test tools are mature in Python. Fast to start.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T2 - Data model and migrations

- Language (before reuse find): Python
- Why: Python database libraries cover SQLite and migrations. Fast to build.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T3 - Machines

- Language (before reuse find): Python
- Why: Nine records, simple updates. Speed does not matter.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T4 - Shift calendar and finish-time calculator

- Language (before reuse find): Python
- Why: Pure date math on a few jobs. Python dates are enough, and correctness is easy to test.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T5 - Jobs

- Language (before reuse find): Python
- Why: Form validation and status rules. Python is quickest to change as rules shift.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T6 - Documents

- Language (before reuse find): Python
- Why: File upload and revision flags. Python web libraries handle uploads.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T7 - Queue

- Language (before reuse find): Python
- Why: Reorder of a short list per machine. No speed need.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T8 - Job run events

- Language (before reuse find): Python
- Why: Event log and recalculation on tiny data. Python is enough.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T9 - Machine board

- Language (before reuse find): Python
- Why: Page and JSON feed for 9 cards. Python templates are quick.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T10 - Job pages

- Language (before reuse find): Python
- Why: Forms and lists. Python templates are quick.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T11 - Schedule page

- Language (before reuse find): Python
- Why: Drag reorder is browser code. Server side is a small Python route.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T12 - Tool control

- Language (before reuse find): Python
- Why: Stock, checkout and life counters. Plain record keeping.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T13 - Material control

- Language (before reuse find): Python
- Why: Lots, issue and allocation. Plain record keeping with arithmetic.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T14 - Job readiness check

- Language (before reuse find): Python
- Why: A few checks across tables. Logic changes often, so Python is easier.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T15 - Shipping

- Language (before reuse find): Python
- Why: Shipments and a print view. Python templates are quick.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T16 - Users, roles, audit log

- Language (before reuse find): Python
- Why: Python has proven login and hashing libraries. Rust gains less than it costs here.
- Scores: Python 79, Rust 68
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T17 - Job traveler

- Language (before reuse find): Python
- Why: Print view that joins job, documents, tools and material.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T18 - Reports

- Language (before reuse find): Python
- Why: Queries over a small database. No speed need.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T19 - Backup and run instructions

- Language (before reuse find): Python
- Why: File copy script. Python runs on the shop PC with no build step.
- Scores: Python 71, Rust 57
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T20 - End-to-end test

- Language (before reuse find): Python
- Why: Same test tools as the rest of the app.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T21 - Customers and rate settings

- Language (before reuse find): Python
- Why: Settings forms and dated rates. Plain records.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T22 - Quote calculator service

- Language (before reuse find): Python
- Why: Money math on a few lines. Needs clear tests and easy rule changes, which Python gives.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T23 - Quote records

- Language (before reuse find): Python
- Why: Forms, versions and status rules.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T24 - Quote material and tool cost lookup

- Language (before reuse find): Python
- Why: Joins across stock and tool tables.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T25 - Quote print view

- Language (before reuse find): Python
- Why: Print page from templates.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T26 - Convert won quote to job and purchase requests

- Language (before reuse find): Python
- Why: Copies fields and compares stock. Plain logic.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T27 - Operator login and My machine

- Language (before reuse find): Python
- Why: PIN login with proven Python libraries, plus a simple page.
- Scores: Python 79, Rust 68
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T28 - Operator job log in / log out with labor time

- Language (before reuse find): Python
- Why: Time entries on tiny data. Python is enough.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T29 - Operator status report

- Language (before reuse find): Python
- Why: Buttons post small records.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T30 - Operator setup instructions and blueprint viewer

- Language (before reuse find): Python
- Why: Serves files and checks revision. Zoom is browser code.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T31 - Capacity planning

- Language (before reuse find): Python
- Why: Sums hours per machine per week for 9 machines and 5 people. No speed need.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T32 - KPI service and dashboard

- Language (before reuse find): Python
- Why: Queries and ratios over a small database.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T33 - Financial

- Language (before reuse find): Python
- Why: Cost sums and CSV export. Python handles both.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T34 - Role permissions and end-to-end test

- Language (before reuse find): Python
- Why: Role checks and test tools are mature in Python.
- Scores: Python 79, Rust 68
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T60 - Settings hub for shifts and rates

- Language (before reuse find): Python
- Why: Settings forms with history. Rule lookup is small.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T35 - Fixture library

- Language (before reuse find): Python
- Why: Records linked to parts and customers. Plain data.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T36 - Quote fixture option and margin floor

- Language (before reuse find): Python
- Why: Three pricing modes and a margin check. Money math is easy to test in Python.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T37 - Labor capacity for people and machines

- Language (before reuse find): Python
- Why: Hours sums for 9 machines and 5 people. No speed need.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T38 - Chart of accounts and general ledger

- Language (before reuse find): Python
- Why: Balanced-entry rule and reversals need careful tests. Python has exact decimal math.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T39 - Vendors, purchase orders, receiving

- Language (before reuse find): Python
- Why: Records and stock updates. Plain logic.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T40 - Vendor bills and accounts payable

- Language (before reuse find): Python
- Why: Due dates, payments, aging. Exact decimal math in Python.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T41 - Tax codes and customer invoices

- Language (before reuse find): Python
- Why: Tax lines and numbering. Exact decimal math in Python.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T42 - Accounts receivable

- Language (before reuse find): Python
- Why: Partial payments and aging. Exact decimal math in Python.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T43 - Automatic postings

- Language (before reuse find): Python
- Why: Rule-driven ledger entries. Rules change often, so Python is easier.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T44 - Expenses

- Language (before reuse find): Python
- Why: Records posted to the ledger with exact decimals.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T45 - Financial statements

- Language (before reuse find): Python
- Why: Sums over ledger lines for one small shop. No speed need.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T46 - Accounting roles and CSV export

- Language (before reuse find): Python
- Why: Role checks and CSV writing are built into Python tools.
- Scores: Python 79, Rust 68
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T47 - End-to-end test quote to cash

- Language (before reuse find): Python
- Why: Same test tools as the rest of the app.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T48 - Machine configuration

- Language (before reuse find): Python
- Why: Settings forms for any machine count. Plain records.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T49 - People configuration

- Language (before reuse find): Python
- Why: Roles, skills, shifts. Plain records and permissions.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T50 - Cavity and load model

- Language (before reuse find): Python
- Why: Small formulas with limits. Python is easy to test and change.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T51 - Quote labor from attended minutes

- Language (before reuse find): Python
- Why: Money math on top of the load model.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T52 - Attendance schedule warnings

- Language (before reuse find): Python
- Why: Overlap checks on a few machines and people.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T53 - Sales tax engine

- Language (before reuse find): Python
- Why: Rules, dates and rounding need exact decimal math, which Python has built in.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T54 - Accrual month-end entries

- Language (before reuse find): Python
- Why: Accrued and prepaid entries with auto-reversal. Rules change, so Python is easier.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T55 - Company settings and setup wizard

- Language (before reuse find): Python
- Why: Forms and defaults.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T56 - Per-company database, license and backup

- Language (before reuse find): Python
- Why: File handling and key checks with mature Python tools.
- Scores: Python 79, Rust 68
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T57 - CSV import and demo data

- Language (before reuse find): Python
- Why: CSV reading is built into Python.
- Scores: Python 75, Rust 63
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T58 - License by machine count

- Language (before reuse find): Python
- Why: Signature check and a counter. Mature Python crypto libraries exist.
- Scores: Python 79, Rust 68
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## T59 - Two-company test

- Language (before reuse find): Python
- Why: Same test tools as the rest of the app.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## L1 - License format and signing library

- Language (before reuse find): Python
- Why: Mature Python signing libraries. Exact tests for dates and limits.
- Scores: Python 79, Rust 68
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## L2 - License manager skeleton and key storage

- Language (before reuse find): Python
- Why: Login and encrypted key storage with proven Python libraries.
- Scores: Python 79, Rust 68
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## L3 - License customers and contacts

- Language (before reuse find): Python
- Why: Plain records.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## L4 - Plans and pricing settings

- Language (before reuse find): Python
- Why: Money math with settings. Exact decimals are built into Python.
- Scores: Python 68, Rust 60
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## L5 - Issue license

- Language (before reuse find): Python
- Why: Builds and signs a key. Uses the shared library.
- Scores: Python 79, Rust 68
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## L6 - Renewals

- Language (before reuse find): Python
- Why: Lists and re-issue.
- Scores: Python 68, Rust 53
- Details from the plan: owner unknown. Plan date 2026-12-05. Dependencies: not stated (tasks are listed in build order). Done-when and test file: see plan section 7.

## Language boundaries

None. No task uses Python + Rust module.

## Open questions

- Team skill level: unknown.
- Target hardware for the shop PC: unknown.
- Owner and due date of each task: unknown.

Not verified: scorecard values are the user's judgment, not benchmarks. Weights are my reading of each task. Nothing was run or measured.
