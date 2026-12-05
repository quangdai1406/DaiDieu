# CNC Shop Management App: Build Plan

Date: 2026-12-05 (rewritten, simplified, deeper)
Branch: `claude/cnc-shop-management-lofi2q`
Code location when built: a new PRIVATE repository (recommended name `cnc-shop`) with the shop app in `src/` and the license manager in `license-manager/`. Not this repository: it is public (see section 3A).
Companion files: `2026-12-05-cnc-shop-management-PROGRESS.md`, `26_1205_cnc_shop_building_plan.md` (language per task)

All dollar amounts, rates, percentages and dates in worked examples are sample numbers to show the math. They are not your rates. Every rate in the real app is a setting you enter.

---

## 1. What we are building

Two apps.

1. **Shop app.** One web app for a CNC shop. Your shop has 9 machines (4 lathes, 5 vertical mills) and 5 people. It shows every machine and its job live, finish times and next jobs, jobs with all their documents, tools, raw stock, shipping, quotes, operator screens, capacity planning, KPIs, and built-in accrual accounting. It is also a product you sell to other shops, so nothing about your shop is hard coded.
2. **License manager.** A small private app on your own PC. It issues signed license keys to shops. It is never shipped.

### Decisions already made (from you)

| Topic | Decision |
|---|---|
| Machines and people | 9 machines (4 lathes, 5 vertical mills), 5 people. Both are settings, not code. |
| Overhead and margin | Low. The app must show thin margins clearly and warn on losses. |
| Fixtures | Optional per quote line. One-time cost. Most jobs have none. |
| Accounting | Built in, accrual basis. No outside accounting software. |
| Sales tax | Fully changeable per shop. Nothing built in. |
| Unattended time | Depends on the job (cavities, loads). Longest safe unattended time on your machines: 4 hours. |
| Selling | Each shop runs its own install on its own computer. |
| Price | $10 per active machine per month. 30-day trial. $250 optional one-time setup fee. |

### Defaults I picked for you (not market-tested, change any)

| Topic | Default |
|---|---|
| Stack | TypeScript on Node 18+, Express, PostgreSQL, plain HTML pages with a little JavaScript. Chosen so the plan can reuse your existing private code (section 3A). One PostgreSQL database per company. Replaces the earlier Python and SQLite default. |
| Machine status | Entered by people on tablets. Automatic machine data is later. |
| Monthly minimum | $50 (the price of 5 machines). |
| Annual plan | Pay 10 months, get 12: $100 per active machine per year, minimum $500 per year. |
| Trial | 30 days, up to 20 machines, then read-only. |
| Grace after a license ends | 14 days, then read-only. Data is never deleted or locked from export. |
| Renewal | A key you issue, or automatic when the app is online. |
| Margin definition | Margin on price (gross margin), not markup. Price = cost with overhead / (1 - margin). |
| Payroll | Out of scope. Logged labor hours export to CSV. |
| Language, units | English first. Inch or metric, set per company. |
| Tablets | Operators use a tablet or PC browser at each machine. Cameras and scanners need HTTPS, so T19 sets up a local certificate. |

---

## 2. Build order and milestones

| Milestone | Tasks | You get | Gate before the next one |
|---|---|---|---|
| M1 Shop floor | T1 to T20 | Machine board, jobs with documents, queue, tools, material, shipping, traveler, reports, backup | Run it on your own 9 machines for at least 2 weeks. Write down what you changed. |
| M2 Quote and operators | T21 to T34, plus T60 | Quoting, operator screens, capacity, KPIs, job costing | Quote 10 real jobs. Compare to your own numbers. |
| M3 Money | T35 to T47 | Fixtures, purchase orders, bills, invoices, ledger, statements | Run next to your current records for one month-end. Accountant reviews the account setup. |
| M4 Sellable | T48 to T59 | Configurable machines and people, cavities, tax engine, accrual entries, company setup, license check, two-company test | A second shop installs it from the guide with no help from you. |
| M5 License manager | L1 to L6 | Issue and renew keys | Issue a trial key, install on a clean PC, see it expire into read-only. |

Rule: M1 is what you first asked for. Do not start M2 until the M1 gate is passed. L1 (key format) is built before T58 because T58 needs it.

---

## 3. Conventions that apply to every task

- **Process:** failing test first, minimum code, run the task test and the full suite, run `python tools/nocomments.py check` (no comments or docstrings in code; the tool, hook and CI job already exist in both of your repositories), commit with the PROGRESS update.
- **Money:** exact decimal math. Stored as integer cents or database numeric values. All money math goes through one small money module (built in T22) and never uses JavaScript floating-point math directly. Rounding rule is a company setting.
- **Time:** stored in UTC, shown in the company time zone. Shift hours drive all finish-time math.
- **No shop values in code:** no rates, no tax rates, no account numbers, no machine names. Demo data is a separate loadable file.
- **Audit log:** every create, change, status move and money posting records user, time, old value, new value.
- **Files:** uploads go in the company's uploads folder with a content hash. Replacing a file creates a new revision. Nothing is overwritten.
- **Roles:** Admin, Office, Accounting, Scheduler, Operator, Shipping. Operators never see price, cost, margin or rates.
- **Errors:** every action that can fail returns a plain-language message and leaves data unchanged.
- **Read-only mode:** when the license is expired, all screens still open and export works. All create, edit and post actions are refused with a clear banner.

---

## 3A. Reuse of your own existing code

A search of your other repositories found a private TypeScript, Express and PostgreSQL manufacturing app. Its generic parts can be reused: login and roles, audit trail, stock ledger with lots, jobs with a material shortfall check, downtime events, cavities per station, file uploads, spreadsheet import with a dry run, backup and restore, camera scanning and photos, CI and the no-comments hook. Not reusable and still new work: accounting, quoting, shift-based finish times and licensing.

The file-by-file reuse map is kept in a private document, not in this public repository. Rule for every task: copy or adapt existing code first, and write new code only for what is missing.

**Three things to settle before building**

1. **Repository.** This repository is public. Code copied from a private repository must never go into a public one. Create a new private repository for the product and move these plan files there.
2. **Stack.** Reuse means TypeScript, Node, Express and PostgreSQL, not the Python and SQLite default used in earlier drafts. PostgreSQL is a heavier install for a small shop, so T19 and T55 include an install script and guide. The language-picker file for this plan is superseded for the shop app.
3. **Your right to reuse.** Confirm the existing code is yours to put in a product you sell.

**Strip before copying:** any customer, part number, supplier, location, user, logo, text, seed data or import file that belongs to another business. A name search must find nothing from the old project in the new repository (checked in T1 and T59).

---

## 3B. Reuse map: open-source projects on GitHub

Searched GitHub (repository search, plus web search for the projects that search surfaced). I cloned only the documentation repository of Forge and read only its docs. I did not read any other project's code, and I could not check the quality of any of them. Licenses below are what GitHub or the project page shows: verify each LICENSE file before you copy anything.

| Project | What it is | License shown | Fit | Verdict |
|---|---|---|---|---|
| `armoryworks/forge` (code in forge-api .NET 10, forge-ui Angular 21, forge-db PostgreSQL 18) | Free, self-hosted ERP and MES for job shops: leads, quotes, sales orders, jobs, kanban shop floor, time tracking, inventory, purchasing, shipping, invoicing, payments, returns. Works with QuickBooks or alone. About 1 star, last pushed 2026-12-01. | Apache-2.0 | The closest existing product to what you are building. Different stack (.NET, Angular), a Docker Compose install with several containers (4 GB RAM minimum, 8 GB or more recommended), so a poor code base for a small shop to install. | Do not build on it. Use its docs as a checklist (below). Treat it as a free competitor. |
| `crbnos/carbon` | Open-source manufacturing ERP, MES and QMS with quoting, MRP, inventory, shop floor, quality. TypeScript, about 2,900 stars, active. | GitHub shows no recognized license. A derived repository describes it as AGPL-3.0. | Largest and most active. If it is AGPL, using its code would require you to publish your source to your users, which conflicts with selling the app. | Study ideas only. Do not copy code. Read its LICENSE before anything else. |
| `armoryworks/forge-test` | About 120 user test scenarios for Forge, from an empty database to the first production run | Apache-2.0 | Ready-made scenario ideas for our end-to-end tests | Mine for test ideas (T20, T34, T47, T59) |
| `factorysemantics/factorysemantics-mes` | Python MES, OPC UA in, OEE | Apache-2.0 | Later phase: automatic machine data. 21 stars. | v2 candidate. Unchecked. |
| `mtconnect/cppagent` | The MTConnect agent in C++, widely used | Apache-2.0 | Later phase: reading status from machines. Whether each of your controls supports it must be checked per machine. | v2 candidate |
| `point85/mes-ai`, `point85/oee` | MES framework and OEE designer | No license shown for mes-ai | Without a license the code cannot be reused | Ideas only |
| `TrakHound/TrakHound-DeviceMonitor` | MTConnect dashboard, C#, last pushed 2017 | GPL-3.0 | Old and GPL | Skip |
| `frappe/erpnext` | Full ERP, about 41,900 stars | GPL-3.0 | GPL does not fit a closed product, and it is far larger than needed | Skip. Possibly study its accounting design. |
| `gbowne1/ShopMRP` | MRP for job and machine shops, JavaScript, 6 stars, last pushed 2023 | MIT | Small and old | Skip |
| Small TypeScript ledger and money libraries (for example `DaricLabs/ledger`, `sifXt/money-utils`) | Ledger and money helpers with 0 to 4 stars | MIT | Too new to trust, and the money module and ledger are small | Write our own with the worked examples as tests. At T22 pick a widely used, maintained library only if one is clearly better. |

**What the Forge docs add to our checklist** (from `docs/functional-reference` and `docs/delivery/in-progress/costing-overhead-pricing`: estimates, quotes, scheduling with work centers and shifts, sales tax, time tracking, scanning, lots, OEE, costing and overhead absorption). We already cover most of it. Gaps worth a look:

1. **Sales orders.** A customer PO with several lines, each becoming a job. Today a won quote becomes one job.
2. **Customer returns.** A returned shipment, with a reason and a credit or rework job.
3. **Work centers.** Grouping machines (a lathe cell, a mill cell) for scheduling and shifts. Our machine groups cover this.
4. **Overhead absorption.** Forge's spec treats overhead as pools absorbed per machine hour with variance at period close. Our overhead modes (percent of direct cost, or per machine hour) are the simple version of this. Read their spec before building T60 and T54.
5. **Leads and a customer pipeline.** Not needed for a 5-person shop.
6. **Payroll, leave, EDI, AI, chat.** Not needed.

**Where you stand against Forge.** Forge is free, so a $10 per machine price has to be earned by what Forge lacks for a small shop: a simple install (no Docker, no several-container stack), accounting built in rather than tied to QuickBooks, setup help, and a price by machine count. This is a sales question for you, not a build question.

---

## 4. Modules in detail

### 4.1 Machines (T3, T48)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

**Fields:** name, type (from a company-editable list: lathe, vertical mill, horizontal mill, 5-axis, swiss, other), make, model, control, axes, work envelope, hourly machine rate, display order and group, active or retired.

**Limits per machine:** maximum unattended minutes (your machines: 240), pallets or bar feeder length, tool pockets.

**Status list (editable):** Running, Setup, Idle, Down, Maintenance, plus any status the shop adds. Each status has a color and a flag "counts as available time" (used by utilization and OEE).

**Rules**
- Any number of machines. The board layout adapts.
- A retired machine keeps its history and does not count toward the license.
- Adding a machine past the license limit is blocked (T58).
- A machine cannot be retired while it has a Running or Queued job.

**Done when:** you can add the 9 machines in the wizard, retire one, and the board shows 8 cards and the license count drops by 1.

### 4.2 People and roles (T16, T49)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

**Fields:** name, one or more roles, PIN (operators) or password (office), weekly shift pattern, time off, labor rate (Admin only), machine certifications (run, setup).

**Rules**
- PIN is 4 to 6 digits, stored hashed. Five wrong tries lock that login for `[minutes]`. An Admin can unlock.
- Operator sessions end after idle time `[minutes]`, and when the shift ends.
- Permissions are role-based and editable per company. Cost and price are visible only to Admin, Office and Accounting.
- The scheduler warns when a job's machine has nobody certified on the shift.

**Done when:** an Operator cannot open a quote, a price or a rate by typing the URL, and gets a plain refusal.

### 4.3 Shift calendar and finish-time calculation (T4, T8)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

**Calendar:** weekly pattern per company, per machine group, or per person, plus exception days (holiday, overtime). Default is one pattern for the whole company `[shift hours]`.

**Algorithm.** Given a start moment and a number of work minutes, walk forward through shift windows, subtracting the minutes available in each window until none remain. The moment inside the last window is the finish time.

```
remaining_run = cycle_min_per_part * (qty - parts_done)
start_run     = max(now, setup_end)
finish        = walk_shifts(start_run, remaining_run + pause_minutes_pending)
next_start    = finish + changeover_min_of_next_job
```

**Worked example (sample shift Mon to Fri 06:00 to 16:00):** a job with 100 parts at 12 minutes each needs 1,200 minutes. It starts Monday 10:00. Monday has 360 minutes left (10:00 to 16:00), Tuesday has 600, so 240 minutes remain for Wednesday. Finish is Wednesday 10:00. The next job has a 90-minute change-over, so it starts Wednesday 11:30.

**Rules**
- Recalculate on every start, pause, resume, parts count, downtime event or queue change.
- Unattended runs may continue outside shift hours if the job's load model says so (4.11). The finish time then follows the machine clock for those minutes.
- If the finish is after the due date the job is flagged Late and the amount of lateness is shown.
- Pauses and downtime add their duration when they end. While open they push the estimate out minute by minute.

**Done when:** tests cover a job that spans a weekend, a holiday exception, a mid-run pause, and an unattended run past shift end.

### 4.4 Jobs (T5, T10, T14)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

**Fields**
- Identity: job number (auto, sequence per company), customer, part number, part name, revision, PO number.
- Quantity and timing: quantity, cycle time per load, cavities, load/unload minutes, setup minutes, expected change-over minutes, due date, priority 1 to 3.
- Documents: drawing, blueprint, setup sheet (see 4.5).
- Setup: program name or number, setup instructions (text, photos), fixture (optional), tool list, material and amount per part.
- Assignment: machine, queue position.
- Status, notes.

**Status flow**

| From | To | Who | Guard |
|---|---|---|---|
| Draft | Ready | Scheduler | Readiness check passes (below) or Admin override with a reason |
| Ready | Queued | Scheduler | Machine chosen, machine can run this job |
| Queued | Setup | Operator | Job is first in the machine queue or Scheduler approves |
| Setup | Running | Operator | Setup time logged |
| Running | Paused | Operator | Reason required |
| Paused | Running | Operator | none |
| Running | Completed | Operator | Parts made recorded; shortfall needs a reason |
| Completed | Shipped | Shipping | At least one shipment covers the full quantity |
| any before Completed | On hold | Scheduler | Reason required; frees the machine slot |
| Draft, Ready, Queued, On hold | Cancelled | Scheduler | Reason required; material allocation released |

**Readiness check (job can become Ready only if all pass)**
1. Latest drawing revision uploaded.
2. Setup instructions present.
3. Material allocated and enough in stock (or a purchase request exists).
4. Every listed tool exists, and stock or life is enough.
5. Fixture present if the job says it uses one.
6. A machine type that can run it is set, and someone certified exists on a shift.

**Done when:** each transition has a test for allowed and refused cases, and the readiness check lists exactly which of the six items failed.

### 4.5 Documents and revisions (T6, T30)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

- Kinds: drawing, blueprint, setup sheet, photo, certificate, program note.
- Uploading a new file for the same kind creates revision B, C and so on. The old revision is marked Superseded and stays readable by Office only.
- The operator screen shows only the latest revision, with a banner that names the revision and upload date.
- Viewer supports pinch zoom, pan and page switch. PDF and common images in the first build. Other formats (DXF, STEP) are stored and downloadable, not previewed.
- If a revision changes while a job is Running, the operator sees a "revision changed" prompt at the next screen load and the scheduler is told.

**Done when:** a test uploads revision B while a job is running and proves the operator screen shows B and logs the prompt.

### 4.6 Queue and schedule (T7, T11)

- Each machine has an ordered queue. Move a job up, down or to another machine.
- Start times for queued jobs chain: each starts at the previous finish plus its own change-over time.
- Moving a job recalculates both machines' queues and shows the change in finish and lateness before you confirm.
- Warnings: the machine type cannot run the job, nobody certified, material not ready, due date missed.
- Drag-and-drop on the schedule page is a screen over the same move action, so it can be tested without a browser.

**Done when:** tests move a job between machines and prove both queues, finish times and warnings update.

### 4.7 Machine board (T9)

- One card per active machine in an auto-fit grid, optionally grouped by machine type.
- Card shows: status color, machine name, current job and part, customer, progress bar (made / quantity), time left, expected finish, a Late flag with days or hours late, next two queued jobs with their start times, and a "person needed by" time when the current stretch is unattended.
- Refresh every 10 seconds. Click for the job detail and actions.
- Data comes from one JSON feed so a wall screen and a phone use the same source.

**Done when:** the feed for a seeded 9-machine shop matches the card values, and a Late job shows the flag.

### 4.8 Tool control (T12)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

- **Tool master:** code, type, size, holder, supplier, cost, storage location, minimum stock, life limit (parts or minutes), life used.
- **Job tool list:** tool code, tool number in the program, offset note.
- **Checkout and return:** who took which tool to which machine and job. Open checkouts older than a shift are flagged.
- **Life:** parts made on a job add to the life used of each tool on that job's list. At 80% of life a warning shows on the operator screen; at 100% the job's readiness check fails for the next run.
- **Broken or worn:** operator reports it, with a reason. The tool is retired or its life reset, and stock drops.
- **Reorder:** stock below minimum creates a purchase request (4.12).

**Done when:** tests prove life accumulates per job, the 80% and 100% thresholds fire once, and a retired tool blocks readiness.

### 4.9 Raw stock material (T13)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

- **Material master:** grade, shape, size, unit (inch or mm, feet or meters, pounds or kg), supplier, cost per unit, minimum stock.
- **Lots:** lot or heat number, received date, quantity on hand, location, certificate file (stored as uploaded, not interpreted).
- **Moves:** receive, issue to job, return from job, scrap, adjust. Every move is logged with who and why. Quantity never goes below zero without an Admin adjustment.
- **Allocation:** a job reserves material. Reserved stock cannot be issued to another job. Short allocation shows on the job and in readiness.
- **Cost:** weighted average or lot cost, set per company. Issue to job uses the lot cost.

**Done when:** tests prove a second job cannot take reserved stock, a return restores the lot, and issue cost matches the rule.

### 4.10 Shipping (T15)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

- Create a shipment from a Completed job: quantity, boxes, weight, carrier, tracking number, ship date, customer PO.
- Partial shipments are allowed. Shipped quantity cannot exceed made quantity. The job becomes Shipped when the sum equals the ordered quantity.
- Packing list print view: customer, ship-to, job, part, revision, quantity, boxes, weight.
- Certificate or inspection paperwork: attach files. The content is what you supply. The app does not generate quality documents.
- Status: To ship, Packed, Shipped, Delivered.

**Done when:** tests prove partial shipments, the over-ship refusal, and the job status change.

### 4.11 Cavities, loads and unattended time (T50, T52)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

Unattended time depends on the job, not just the machine.

**Inputs per job or quote line**

| Input | Meaning |
|---|---|
| Cavities | Parts made per cycle in the fixture or on the pallet |
| Cycle minutes per load | Time for one load. Cycle per part = this / cavities. |
| Load/unload minutes | Time a person must be at the machine per load |
| Inspection minutes per load | Person time per load for checks, may be 0 |
| Loads staged | Loads that can run before a person must come (pallets, bar feeder, tombstone sides, robot) |
| Limits | Tool life, chip or coolant limit, inspection interval, and the machine's maximum unattended minutes |

```
loads              = ceil(qty / cavities)
unattended_minutes = min(loads_staged * cycle_min_per_load, machine_max_unattended, tool_life_limit, other_limits)
attended_per_load  = load_unload_min + inspection_min_per_load
attended_share     = attended_per_load / cycle_min_per_load
```

**Worked example (sample):** 2 cavities, 20 minutes per load, 3 minutes load/unload, 1 minute inspection, 3 loads staged, machine limit 240. Staged loads give 60 minutes, which is under the limits, so the unattended stretch is 60 minutes. Attended per load is 4 minutes, so the attended share is 20%. For 100 parts, loads = 50.

**Schedule effects**
- The schedule shows the time a person must return to each machine.
- It warns when two machines need a person at the same minute and fewer people than that are on shift.
- A stretch can never exceed the machine limit (your machines: 240 minutes).

**Done when:** tests cover each limit being the binding one, a 4-hour cap, and the two-machines-at-once warning.

### 4.12 Purchasing (T39)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

- **Vendors:** name, contact, terms.
- **Purchase requests:** made automatically from short material, tools below minimum, and won quotes. Status: Open, Ordered, Cancelled.
- **Purchase orders:** built from requests, one vendor per PO, lines of kind material, tool, fixture material or outside service. Status: Draft, Sent, Partly received, Received, Closed.
- **Receiving:** receive against a PO line. Partial receipts allowed. Receiving adds stock (material lots, tool quantity) at the PO unit cost and posts the accounting entry (4.17).

**Done when:** tests receive a PO in two parts and prove stock, remaining quantity and posting.

### 4.13 Quoting (T21 to T26, T35, T36, T51)

**Inputs per quote line** (one part, one or more quantity breaks): part, revision, customer, drawing, cavities, cycle minutes per load, load/unload and inspection minutes, setup minutes, change-over minutes, material and amount per part, scrap allowance, tools with price and life in parts, outside services, optional fixture.

**Formulas** (all rates come from the active rate card):

```
loads          = ceil(qty / cavities)
labor_cost     = setup_min/60 * setup_rate + attended_per_load * loads / 60 * labor_rate
machine_cost   = (setup_min + cycle_min_per_load * loads) / 60 * machine_rate
material_cost  = qty * material_per_part * (1 + scrap_pct) * unit_cost
tool_cost      = qty * sum(tool_price / tool_life_parts)
outside_cost   = sum of outside services
fixture_cost   = per fixture pricing mode (below)
direct_cost    = labor + machine + material + tool + outside + fixture_absorbed
cost_with_oh   = direct_cost + overhead   (overhead is a percent of direct cost or an amount per machine hour, chosen per company in 4.20)
price          = cost_with_oh / (1 - margin_pct)
unit_price     = price / qty
```

**Worked example (all sample numbers).** Quantity 100, 2 cavities, 20 min per load, 3 min load/unload, 1 min inspection, 120 min setup. Sample rates: setup rate $45/h, labor rate $40/h, machine rate $30/h, overhead 10%, margin 8%. Material $3.00 per part, 5% scrap. One tool at $60 with 500-part life.

| Line | Math | Amount |
|---|---|---|
| Loads | 100 / 2 | 50 |
| Labor | 120/60 x 45 + 4 x 50/60 x 40 | $223.33 |
| Machine | (120 + 20 x 50)/60 x 30 | $560.00 |
| Material | 100 x 3.00 x 1.05 | $315.00 |
| Tool | 100 x 60/500 | $12.00 |
| Direct cost | | $1,110.33 |
| With overhead | x 1.10 | $1,221.37 |
| Price | / 0.92 | $1,327.57 |
| Unit price | / 100 | $13.28 |
| Margin dollars | price minus cost with overhead | $106.21 |

The app keeps full precision and rounds only the shown amounts, so a displayed line can differ by one cent from the lines around it (here 1,327.57 minus 1,221.37 shows as 106.20 but the exact margin is 106.21). Tests assert the exact values.

**Sensitivity (the low-margin guard).** If the cycle runs 10% longer (22 instead of 20 minutes per load), machine cost rises to $610.00, cost with overhead to $1,276.37, and at the same price the margin falls from 8.0% to 3.9% ($51.21). The quote screen shows this line next to every price. Margin below your minimum `[minimum margin %]` turns red and needs a reason to save. Margin at or below zero cannot be sent without Admin approval.

**Fixtures (optional, default "No fixture")**
- Library entry: code, part, customer, cavities it supports, location, cost, who paid, last used.
- New one-time fixture: design hours, build hours (at the rates), material and purchased parts.
- Pricing mode per line: Charge (a separate one-time quote line), Spread (cost divided over `[parts to spread over]`, added to each unit), Absorb (inside direct cost).
- A repeat job that reuses a library fixture adds no fixture cost, and the quote tells you so. Wear or repair can be added as a line.

**Cavity comparison:** where the chosen fixture allows it, the quote shows unit price at 1, 2 and 4 cavities.

**Quote record:** number, customer, revisions A, B, C (each frozen when sent), status Draft, Sent, Won, Lost, Expired, valid-until date, lost reason, quantity breaks, lead time (from capacity, 4.15), terms text `[your terms]`.

**Print view:** price per break, lead time, validity, terms. No cost breakdown on the customer copy.

**Win:** the quote converts to a Draft job with all fields copied, and creates purchase requests for material and tools that stock does not cover.

**Quoted vs actual (after the job ships):** compares quoted and actual labor, machine hours, material and tool cost, so rates and cycle times can be corrected. Feeds 4.16 job costing.

**Done when:** tests reproduce the worked example to the cent, the sensitivity line, each fixture mode, the margin warning and block, revision freezing and the won-quote conversion.

### 4.14 Operator screens (T27 to T30)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

For a tablet at the machine: large buttons, high contrast, few taps, usable with gloves.

1. **Login:** PIN pad. Shows name and assigned machine.
2. **My machine:** current job, next jobs, expected finish, loads left, time until the next required visit.
3. **Log in to a job:** Start setup or Start run. Time books to this person, job and machine as a labor entry. Log out stops the clock. One person can be on several machines only if the job's attended share allows it (warning, not block).
4. **Report status:** buttons for Running, Paused, Down, Waiting for material, Waiting for tool, Inspection, Complete. Paused and Down need a reason from a short company list. Enter parts completed and scrap with a reason.
5. **Setup instructions:** text, photos, program name, tool list with numbers, material, fixture, change-over notes.
6. **Blueprint viewer:** latest revision only (4.5).
7. **Call for help:** flag to the scheduler with a short message.

**Rules:** open labor entries close automatically at shift end and are flagged for review. An operator never sees prices or rates.

**Done when:** tests cover login lockout, labor entries including auto-close, status reports updating the board, and the revision guard.

### 4.15 Capacity planning (T31, T37)

- **Machine load per week:** planned hours (setup + run + change-over) of queued jobs per machine and per machine type, against available hours from the shift calendar. Over 100% shows red. Default view 8 weeks.
- **People load per week:** setup hours + attended run hours + inspection hours, against available people hours (shifts minus time off). The screen names the tighter limit: machines or people.
- **Promise date:** for a new quote, the earliest finish given current load, shown on the quote as lead time.
- **At-risk list:** jobs that will miss their due date at the current queue.
- **Move preview:** before moving a job to another machine, shows the change in load and lateness.

**Worked example (sample):** 9 machines x 40 hours = 360 machine hours a week. 5 people x 40 hours = 200 people hours. If the queued jobs need 300 machine hours but 260 people hours, the screen shows machines at 83% and people at 130% and names people as the limit.

**Done when:** tests reproduce the example and a promise-date calculation.

### 4.16 KPIs and job costing (T32, T33)

**KPIs (date range filter, by machine, customer, part):**

| KPI | Definition |
|---|---|
| Utilization | Run hours / available shift hours |
| OEE | Availability x performance x quality. Availability = run time / planned time. Performance = (ideal cycle x parts) / run time. Quality = good parts / total parts. |
| On-time delivery | Jobs shipped on or before due date / jobs shipped |
| Setup actual vs planned | Logged setup minutes against planned change-over |
| Cycle actual vs quoted | Logged run minutes per part against the quote |
| Scrap rate | Scrap parts / parts made |
| Downtime by reason | Pareto of minutes per reason |
| Quote win rate | Won / (Won + Lost) |

**Job cost:** actual labor (hours x labor rate), machine time (hours x machine rate), material issued, tool life used, outside services and fixtures, against the quoted cost. Margin per job, per customer, per part, per month.

**Money views:** revenue shipped by month and customer, open quote value, work in progress value, late jobs and the money at risk. CSV export.

**Done when:** each KPI has a test with hand-calculated numbers.

### 4.17 Accounting, accrual basis (T38 to T47, T54)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

**Ledger rules**
- Double entry. The app refuses an entry whose debits do not equal credits.
- Entries are never edited or deleted. Fix with a reversing entry. Every entry shows its source (invoice, bill, receipt, stock move, manual).
- Closed periods are locked. Posting into a locked period is refused.
- Chart of accounts is a company setting. The app offers an editable starter template marked "to be reviewed by your accountant" and uses account roles (Inventory, Work in progress, Cost of goods sold, Receivables, Revenue, Tax payable, Payables, Received-not-billed, Bank, Accrued expenses, Prepaid, Labor applied). Roles map to the company's accounts in settings.

**Automatic postings**

| Event | Debit | Credit |
|---|---|---|
| PO line received | Inventory (material or tools) | Received-not-billed |
| Vendor bill entered for received goods | Received-not-billed | Payables |
| Vendor bill for an expense | Expense account | Payables |
| Bill paid | Payables | Bank |
| Material issued to job | Work in progress | Inventory |
| Tool life used on job | Work in progress | Inventory (tools) |
| Labor logged | Work in progress | Labor applied |
| Job shipped (cost of shipped part of qty) | Cost of goods sold | Work in progress |
| Invoice created | Receivables | Revenue and Tax payable |
| Payment received | Bank | Receivables |
| Month-end accrual for unbilled expense | Expense | Accrued expenses (reverses on day 1 next month) |
| Prepaid expense paid | Prepaid | Bank (then monthly: Expense / Prepaid) |
| Invoice void | Reverse the original entry | |

Payroll is outside the app. The accountant records wages once a month (Debit wages expense, Credit bank). The difference between wages and Labor applied shows as labor variance.

**Invoices**
- Created from a shipment or a job. Lines come from the quote price. A one-time fixture line appears when its mode was Charge.
- Numbering is a gapless sequence per company. Voiding keeps the number and creates a reversing entry. A corrected invoice is a new number (credit notes are a later feature).
- Payments: cash, check, transfer. Partial payments allowed. Aging report: current, 30, 60, 90 days.

**Sales tax engine (all settings, none built in)**
- Tax codes start empty. The wizard and a CSV import add them. Each has name, rate, effective-from date, compound flag, inclusive or exclusive flag, payable account.
- The code for an invoice comes from a rule on the customer or ship-to address. An invoice can carry several taxes.
- Line types (parts, services, fixture charge, freight) are marked taxable or not per company.
- Customer exemptions store certificate number, file and expiry. After expiry the exemption stops applying.
- The rate used is the one effective on the invoice date. Old invoices never change.
- Rounding per line or per invoice (company setting).

**Worked example (sample rates):** a $1,000.00 taxable line with a 5% state tax and a 2% compound city tax. State tax $50.00. City tax is 2% of ($1,000.00 + $50.00) = $21.00. Total tax $71.00, invoice total $1,071.00. If the city tax were not compound it would be $20.00.

**Statements:** profit and loss, balance sheet, trial balance, cash position (shown apart from profit), margin by job, accounts receivable and payable aging, tax collected by code and period, all by month, quarter and year. CSV export of ledger, invoices, bills and the tax report.

**Safety:** only Admin and Accounting post or view the ledger. No card numbers or bank logins are stored. This is not tax or legal advice: an accountant must review the accounts, tax setup and year-end before you rely on the books.

**Done when:** tests prove every posting row balances, the unbalanced entry refusal, the period lock, the tax worked example, void and reissue, and that the trial balance sums to zero after the full quote-to-cash run.

### 4.18 Configuration and many shops (T55 to T57, T59)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

- **Company settings:** name, logo, address, currency, units, date and number format, time zone, language, fiscal year start, accounting basis (accrual), rounding rules.
- **Setup wizard (first run):** company info, units, shifts, machines, people, tax codes, chart template, rates, license key. Every step can be skipped and finished later from a checklist.
- **Import:** CSV for machines, customers, materials, tools, vendors, open jobs, tax codes. A dry run shows errors before anything is saved.
- **Demo data:** loadable and removable in one click.
- **One company per install:** one database file and one uploads folder. A second company is a second install or a second data folder. Data never mixes.
- **Backup and restore:** a daily backup of the database and uploads, restorable per company. One copy should be kept off the PC.
- **Support package:** written install, setup and backup guide, so a shop can start without you.

**Done when:** the two-company test (T59) runs a 3-machine, 2-person shop and a 20-machine, 30-person shop with different units, tax and currency, and proves no data crosses.

### 4.19 Licensing (T58 and L1 to L6)

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

**License contents (signed):** format version, key ID, company name, machine limit, plan (trial, monthly, annual), start date, end date. No other personal data.

**Signing:** the license manager signs with a private key stored encrypted by your passphrase. The shop app holds only public keys (it can hold several, matched by key ID, so you can rotate). The signature scheme and library are chosen in L1 from a well-known vetted option.

**States in the shop app (checked offline)**

| State | When | What the user sees |
|---|---|---|
| Active | now between start and end | Normal |
| Trial | plan is trial and active | Banner with days left |
| Grace | up to 14 days after end | Warning banner, everything works |
| Read-only | after grace, or invalid or missing key | Banner. View and export only. Entering a valid key restores full use. |

**Machine limit:** active machines must not exceed the limit. Adding one past it is refused with a message. Retired machines do not count.

**Clock safety:** the app stores the latest date it has seen. If the system clock jumps back by more than 2 days the app shows a warning and treats the license as read-only until the clock is fixed.

**Price calculator in the license manager (settings, not code)**

| Case (sample machine counts) | Math | Result |
|---|---|---|
| 9 machines, monthly | 9 x $10 | $90 per month |
| 3 machines, monthly | 3 x $10 = $30, under the $50 minimum | $50 per month |
| 9 machines, annual | 9 x $10 x 10 months | $900 per year |
| 3 machines, annual | 3 x $10 x 10 = $300, under the $500 minimum | $500 per year |
| Setup fee (optional) | one time | $250 |

**License manager (L1 to L6, first version)**
- Customers: shop name, contact, notes.
- Pricing settings with the calculator above.
- Issue a license: choose customer, plan, machine count, start date. Shows the price, end date and the key as text and as a file.
- Renewals: list of licenses ending in 60 days. One click issues the next key, with a changed machine count if needed.
- Audit log of every key issued.
- Left for later (v2): orders and payment tracking, support log, recurring revenue reports, key rotation screens, signed revoke list. Short license terms are the revoke method until then. Track early sales in a spreadsheet.

**Done when:** a key from L5 is accepted by T58 on a clean install, expires into grace and then read-only on schedule, and a renewal key restores full use.

### 4.20 Settings every shop controls: shifts, labor, setup and machine rates (T4, T21, T60, T48, T49)

Nothing in this section has a built-in value. Each shop enters its own. Until a needed setting exists the app says exactly which one is missing and never guesses.

**Reuse:** existing code in your private repository where it fits (see 3A). The detailed map is kept privately.

**Shifts**
- A shift has a name, days of the week, start time, end time and unpaid breaks. A day can have several shifts.
- A shift applies to everyone, to a machine group, or to a single person. The most specific one wins.
- Exceptions: holidays, overtime days, shut-down days, a person's time off.
- The finish-time walker (4.3) skips breaks, nights and holidays. Capacity (4.15) uses the same shifts.
- Optional night or overtime premium `[premium %]` per shift, used by quotes and job costing when set.
- Unattended running is separate: a machine may keep running after a shift ends, up to its own limit (4.11).

**Rates (all in a dated rate card)**

| Rate | Meaning |
|---|---|
| Labor rate | Per role (operator, setup person, programmer, inspector). A single person can have an override. |
| Setup rate | Hourly rate for setup and change-over labor. Often differs from run labor. |
| Machine rate | Per machine, per hour. Each machine type has a default, and a machine inherits it until you override it. |
| Overhead | Either a percent of direct cost, or an amount per machine hour. One mode per company. |
| Margin | Percent of price. Plus a minimum margin that triggers the quote warning. |
| Scrap allowance | Percent added to material. |
| Fixture rates | Hourly rates for fixture design and build. |
| Outside services markup | Percent added to outside services, may be zero. |
| Rounding | Per line or per quote. |

**Rules**
- Rate lookup order: a value typed on the quote line, then the person or machine override, then the machine type default, then the rate card. If nothing is found the quote cannot be priced.
- A rate card has an effective date. Editing a rate creates the next card, so history is kept. A new card can start as a copy of the current one, or as the current one raised by a percent.
- Two cards can be compared side by side before one is activated.
- Every quote stores a snapshot of the rates it used. Job costing uses the rate in effect on the day the work was done, and compares to the quote snapshot, so a later rate change never rewrites an old quote.
- Only Admin and Accounting edit rates. Office sees them. Operators never do.
- A setup checklist lists which of shifts, labor rates, setup rate, machine rates, overhead and margin are still empty, and it blocks the first quote until they are filled.

**Worked example (sample numbers).** Lathe type default $28 per hour. Lathe L2 has an override of $34. A new lathe L5 added in March shows $28 until someone overrides it. A new card dated 1 January raises the labor rate. A quote saved in December still shows the December rate. A job run in January is costed at the January labor rate and compared with the December quote, so the report shows the rate change as its own variance line.

**Done when:** tests cover the lookup order, inheritance from the machine type, card history with effective dates, the quote snapshot staying unchanged after a rate change, the "missing setting" message for each missing rate, and overhead in both modes.

---

## 5. Data model (entities, not columns)

Exact columns are decided inside each task's tests. This list fixes the entities and the rules that join them.

| Module | Entities | Key rules |
|---|---|---|
| Company | company, setting, user, role, permission, audit log | One company per database. Audit log is append-only. |
| Shop floor | machine, machine type, machine limit, status definition, shift pattern, shift exception, time off | Retired machines keep history. |
| Jobs | customer, job, job event, job load plan, document (with revision), job tool, job material, job fixture | Document revisions never overwrite. Job events are append-only. |
| Queue | queue entry (machine, position, planned start, planned finish) | One position per job. Recomputed on change. |
| Tools | tool, tool checkout, tool life entry | Life entries come from job parts counts. |
| Material | material, stock lot, stock move, allocation | Stock moves are append-only. Quantity is the sum of moves. |
| Shipping | shipment, shipment line | Shipped quantity cannot exceed made quantity. |
| Operators | labor entry, downtime event, scrap entry, help call | Labor entries close at shift end. |
| Settings | shift, shift break, shift exception, shift scope, rate card (dated), rate, machine type default rate, person rate override | Cards are never edited, only superseded. Quotes keep a snapshot. |
| Quoting | rate card snapshot, quote, quote revision, quote line, quote line tool, quote cost snapshot, fixture, quote line fixture | A sent revision is frozen. Rates are versioned by date. |
| Purchasing | vendor, purchase request, purchase order, purchase order line, receipt | Receipts add stock and post to the ledger. |
| Accounting | account, account role map, journal entry, journal line, accounting period, invoice, invoice line, payment, bill, expense, tax code, tax jurisdiction, customer tax exemption, adjusting entry (accrual, prepaid) | Entries balance and are never edited. Locked periods refuse posts. |
| Licensing (shop) | license record, public key, last-seen date | Public keys only in the shop app. |
| License manager | customer, license, price setting, audit log | Private key stored encrypted, never in the shop app. |

---

## 6. Architecture

```
Browser (office PCs, operator tablets, wall screen)
        |
   Express app (src/server), HTTPS on the shop network
     departments (each registers itself): machines, jobs, queue, board, tools,
                material, shipping, quotes, operator, capacity, kpi, accounting,
                purchasing, settings, license
     core (copied from your existing private repo): db, auth, sessions, roles, audit trail, uploads
     services:  shifts and finish time, load model, inventory, quote calculator,
                money module, capacity, kpi, job costing, ledger and postings,
                tax engine, license check
        |
   PostgreSQL (one database per company) + uploads folder + daily backup
```

- Services are plain functions, tested without a browser. Routes stay thin. Tests run against a throwaway database per run, copied from the existing test runner.
- The finish-time walker, quote calculator, load model, tax engine and ledger are pure functions with fixed test cases from this plan's worked examples.
- The license manager is a separate small app with its own database, sharing only the license format library from L1.

---

## 7. Tasks with a "done when" for each

Run command for one task: `node --import tsx --test tests/cnc/<file>` (confirm the exact form in T1). Full suite: `npm test`. License manager tests live in `license-manager/tests/`. After each task: full suite and `python tools/nocomments.py check`.

### M1 Shop floor

| ID | Task | Done when | Test file |
|---|---|---|---|
| T1 | Skeleton in the new private repo: copy core from your existing private repo (database layer, migrations, test runner, logs, module registry, CI, hooks), health route, strip check for names from the old project | Health route returns OK, test database is created and dropped per run, a name search for the old project finds nothing | health.test.ts |
| T2 | Migrations for M1 entities (copy the migrate runner, write new SQL files) | Fresh database builds from migrations, a second run changes nothing, foreign keys enforced | models.test.ts |
| T3 | Machines: demo seed (4 lathes, 5 vertical mills), list, update status | Seed creates 9, status change is logged, retired machine hidden from board | machines.test.ts |
| T4 | Shift calendar and finish-time walker | Worked example in 4.3 gives Wednesday 10:00 and 11:30; weekend, holiday, pause cases pass | scheduler.test.ts |
| T5 | Jobs: create, edit, validate, status machine | Every row of the 4.4 table has an allowed and a refused test | jobs.test.ts |
| T6 | Documents: upload, revisions, superseded flag | Revision B hides A from operators, file hash stored, nothing overwritten | documents.test.ts |
| T7 | Queue: assign, reorder, chained start times with change-over | Moving a job updates both queues and finish times | queue.test.ts |
| T8 | Job run events: start, pause, resume, count, finish, recompute | Finish moves with each event, open pause pushes finish out | job_events.test.ts |
| T9 | Machine board page and JSON feed, late flag, 10-second refresh | Feed equals card values for a seeded shop, Late flag shows hours late | board.test.ts |
| T10 | Job form and job list pages | Create and edit through the form, validation messages show | job_pages.test.ts |
| T11 | Schedule page with drag reorder | Drag posts the same move action as T7, preview shows lateness change | schedule_page.test.ts |
| T12 | Tool control (ledger and scanner reused) | Life accumulates per job, 80% and 100% thresholds fire once, retired tool blocks readiness, scanning a tool code checks it out | tools.test.ts |
| T13 | Material control (ledger, lots, checkout and scanner reused) | Reserved stock cannot be taken, return restores lot, issue cost matches rule, scanning a lot label finds the lot | material.test.ts |
| T14 | Job readiness check | Each of the six checks fails and passes independently and is listed by name | readiness.test.ts |
| T15 | Shipping | Partial shipments work, over-ship refused, job becomes Shipped at full quantity, packing list prints | shipping.test.ts |
| T16 | Users, roles, login, audit log | Lockout after 5 tries, operator cannot open cost screens, audit rows written | auth.test.ts |
| T17 | Job traveler print view | Prints drawing revision, setup text, tools, material, fixture on one page | traveler.test.ts |
| T18 | Reports: due this week, late jobs, utilization by day, low stock, shipments by date | Each report matches hand counts on seeded data | reports.test.ts |
| T19 | Backup, restore and verify scripts, health check, local HTTPS certificate, pm2 start, desktop shortcut, install guide (all copied or adapted, see 3A) | Backup then restore into a clean database gives identical data, restore test passes, app restarts after a reboot | backup.test.ts |
| T20 | End-to-end: create job, queue, run, ship | Whole path passes on the seeded shop | all tests |

### M2 Quote and operators

| ID | Task | Done when | Test file |
|---|---|---|---|
| T21 | Customers and rate cards (dated, no defaults, copy of masterData patterns) | Rates saved with effective date, the right card is used by date | rates.test.ts |
| T22 | Quote calculator service | The 4.13 example matches to the cent for every line | quote_calc.test.ts |
| T23 | Quote records: lines, quantity breaks, revisions, status, lost reason | Sent revision is frozen, edit creates the next revision | quotes.test.ts |
| T24 | Material and tool cost lookup from stock and tool masters | Costs update from the latest lot and tool price | quote_costs.test.ts |
| T25 | Quote print view | Shows price per break, lead time, validity, terms; shows no cost lines | quote_print.test.ts |
| T26 | Won quote to job and purchase requests | All fields copied, requests created only for the shortfall | quote_convert.test.ts |
| T27 | Operator login and My machine | Shows current and next jobs, loads left and next visit time | operator_home.test.ts |
| T28 | Job log in/out with labor entries | Clock books to person, job, machine; auto-close at shift end flags review | labor.test.ts |
| T29 | Status report: parts, scrap, downtime reason, pause, help call | Each report updates the board and the KPI inputs | operator_status.test.ts |
| T30 | Setup instruction screen and blueprint viewer with revision guard | Latest revision only, revision-changed prompt appears | operator_docs.test.ts |
| T31 | Capacity planning service and screen | The 4.15 example gives 83% machines, 130% people, names people | capacity.test.ts |
| T32 | KPI service and dashboard (8 KPIs) | Each KPI matches a hand-calculated case | kpi.test.ts |
| T33 | Job costing, margin, revenue, WIP, quoted vs actual, CSV export | Actual vs quote variance correct on a seeded job | finance.test.ts |
| T34 | Role rules for cost and price; end-to-end quote to ship | Operator sees no money anywhere, full path passes | all tests |
| T60 | Settings hub (4.20): shift editor with breaks, holidays and scopes; rate cards for labor by role, setup, machine by machine with type default, overhead mode, margin, scrap; history, copy, compare, quote snapshot, missing-setting guard. Build right after T21. | Lookup order, inheritance, effective dates, snapshots and missing-setting messages all pass | settings_hub.test.ts |

### M3 Money

| ID | Task | Done when | Test file |
|---|---|---|---|
| T35 | Fixture library | Create, link to part and customer, reuse on a second job | fixtures.test.ts |
| T36 | Quote fixture option, three pricing modes, margin floor, sensitivity line | Charge, Spread, Absorb give the stated totals; the 8% to 3.9% example appears | quote_fixture.test.ts |
| T37 | Labor capacity from computed attended time | People load uses attended minutes, tighter limit named | labor_capacity.test.ts |
| T38 | Chart of accounts, account roles, ledger, balance rule, reversal, period lock | Unbalanced entry refused, reversal nets to zero, locked period refuses | ledger.test.ts |
| T39 | Vendors, purchase requests, purchase orders, receiving | Two-part receipt updates stock and remaining quantity | purchase_orders.test.ts |
| T40 | Vendor bills, payables, payments out, aging | Bill from receipt clears Received-not-billed; aging buckets correct | payables.test.ts |
| T41 | Tax codes (empty start), invoices from shipments, fixture line, print view | Invoice totals right, gapless numbers, void keeps the number | invoices.test.ts |
| T42 | Receivables: payments in, partial payments, aging | Partial payment leaves the right balance, aging correct | receivables.test.ts |
| T43 | Automatic postings (all rows of the 4.17 table) | Each event produces the stated balanced entry | postings.test.ts |
| T44 | Expenses (one-off entries with receipt file) | Expense posts to the chosen account and payables or bank | expenses.test.ts |
| T45 | Financial statements and tax report | Trial balance sums to zero, P&L and balance sheet tie to ledger | statements.test.ts |
| T46 | Accounting roles and CSV export | Only Admin and Accounting open the ledger; export matches ledger totals | accounting_access.test.ts |
| T47 | End-to-end: quote with fixture, win, PO, receive, run, ship, invoice, pay, statements | Full path passes and the ledger balances | all tests |

### M4 Sellable

| ID | Task | Done when | Test file |
|---|---|---|---|
| T48 | Machine configuration: any count, types, limits, rates, status list | Board adapts to 3, 9 and 30 machines | machine_config.test.ts |
| T49 | People configuration: roles, certifications, shifts, permissions | Uncertified assignment warns, permission edits take effect | people_config.test.ts |
| T50 | Cavity and load model | Each limit binds in some test, 4-hour cap holds, 4.11 example matches | load_model.test.ts |
| T51 | Quote labor from attended minutes and the 1, 2, 4 cavity comparison | Unit price falls with cavities as the formulas say | quote_cavities.test.ts |
| T52 | Attendance warnings: return time, two machines at once, nobody certified | Overlap case warns, no-overlap case does not | attendance_schedule.test.ts |
| T53 | Sales tax engine: many taxes, compound, inclusive, effective dates, jurisdiction rule, exemptions, rounding, CSV import | The 4.17 example gives $71.00 of tax; expired exemption stops applying | tax_engine.test.ts |
| T54 | Accrual month-end entries: accrued expenses with auto-reversal, prepaid with monthly release | Reversal on day 1, prepaid fully released after its term | accrual.test.ts |
| T55 | Company settings and setup wizard | Wizard completes with steps skipped and resumed | company_settings.test.ts |
| T56 | Per-company database and uploads, per-company backup, restore, data export | Two folders stay separate, restore matches export | multi_company.test.ts |
| T57 | CSV and spreadsheet import with dry run (adapt the existing import script), demo data and wipe | Bad rows reported before any save, wipe removes only demo rows | import_demo.test.ts |
| T58 | License check by machine count, trial, grace, read-only, clock safety | All four states reached by moving the date, limit blocks adding a machine | license.test.ts |
| T59 | Two-company test: 3 machines and 2 people vs 20 machines and 30 people | Different units, tax, currency, time zone, shifts and rates; no data crosses; no names from the old project anywhere | all tests |

### M5 License manager

| ID | Task | Done when | Test file |
|---|---|---|---|
| L1 | License format and signing library, shared with T58 | Signed key verifies; edited key, wrong key ID, bad version all fail | license_format.test.ts |
| L2 | App skeleton: database, owner login, private key stored encrypted | Wrong passphrase cannot sign, right one can | skeleton.test.ts |
| L3 | Customers | Create, edit, list, search | customers.test.ts |
| L4 | Pricing settings and calculator | The five 4.19 cases match | pricing.test.ts |
| L5 | Issue license: trial, monthly, annual, as text and file | Key accepted by the shop-app check, end date and price correct | issue.test.ts |
| L6 | Renewals list and renewal key, audit log, end-to-end with the shop app | Renewal key restores a read-only shop app | renewals.test.ts |

---

## 8. Later (v2 backlog, not scheduled)

Bank reconciliation, depreciation, recurring expenses, credit notes, sales orders with several lines, customer returns, weighted what-if for open quotes, TV mode and card grouping on the board, setup-step check-off, quote turnaround and labor-by-person KPIs, orders and payments tracking in the license manager, support log, recurring-revenue reports, key rotation screens and revoke list, payroll, maintenance schedule (adapt the existing equipment service), late alerts, bank feed import, automatic machine data (MTConnect, FOCAS), hosted multi-company version, more languages, customer portal, DXF and STEP preview.

---

## 9. Top risks

| Risk | Why it matters | Guard |
|---|---|---|
| Wrong quotes from bad cycle times or rates | Margins are thin, a few percent decides profit | Sensitivity line on every quote, quoted vs actual report, rates dated |
| Operators skip start and finish | Finish times and costs drift | Big buttons, tablet at each machine, auto-close of labor at shift end, flagged for review |
| Accounting setup errors | Wrong books are worse than none | Accountant reviews accounts and tax first, balanced entries only, period lock, one month side by side |
| Too much built before use | Plan has many tasks | Milestone gates in section 2 |
| Private code or another business's data ends up in a public repository, or old project names ship to customers | Seller's code and plan could be copied, customer data leaks | New private repository, strip step and a name search in T1 and T59, confirm your right to reuse |
| PostgreSQL is heavy for a small shop | Install is harder than a single file | Install script and guide (T19), one database per company, pm2 restart on reboot |
| Support cost beats $10 a machine | Small shops cost time | $50 minimum, written guide, wizard, demo data, track support hours for the first 10 customers and revisit the price |
| License key or private signing key lost or stolen | Cannot issue or protect keys | Encrypted private key with off-site backup, short license terms, key ID for rotation |

---

## 10. Open questions (unanswered only)

1. Your real shift hours (default Mon to Fri 06:00 to 16:00).
2. Your real labor, setup and machine rates, overhead and the minimum margin warning level.
3. Sales tax rules and fiscal year start for your state, and the name of your accountant.
4. For each of your 9 machines: bar feeder, pallet changer or robot, and how many loads can be staged.
5. How many of the 5 people run machines, and who does setup, inspection, shipping and office work.
6. Confirm the pricing defaults in section 1 (monthly minimum, annual plan, grace days, trial limit, setup fee).
7. Reuse (section 3A): may I create a new private repository for the product (suggested name `cnc-shop`) and move the plan files there? Is the existing code yours to reuse in a product you sell?
8. Do you accept TypeScript with PostgreSQL in place of Python with SQLite, so the existing code can be reused?
9. Shifts and rates (4.20): for each, who edits them in your shop, and do you pay a night or overtime premium?
10. Forge (section 3B) is a free competitor. What will you offer that it does not, and does that change the $10 price?
11. Do you want sales orders and customer returns added (gaps found in Forge)?
12. Do you want to start building M1 now?
