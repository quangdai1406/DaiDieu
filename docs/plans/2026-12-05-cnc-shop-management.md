# CNC Shop Management App: Build Plan

Date: 2026-12-05 (rewritten, simplified, deeper)
Branch: `claude/cnc-shop-management-lofi2q`
Code folders when built: `cnc-shop/` (the shop app), `license-manager/` (your private license tool)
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
| Stack | Python 3.11, FastAPI, SQLite (one file per company), server-rendered pages with a little JavaScript. |
| Machine status | Entered by people on tablets. Automatic machine data is later. |
| Monthly minimum | $50 (the price of 5 machines). |
| Annual plan | Pay 10 months, get 12: $100 per active machine per year, minimum $500 per year. |
| Trial | 30 days, up to 20 machines, then read-only. |
| Grace after a license ends | 14 days, then read-only. Data is never deleted or locked from export. |
| Renewal | A key you issue, or automatic when the app is online. |
| Margin definition | Margin on price (gross margin), not markup. Price = cost with overhead / (1 - margin). |
| Payroll | Out of scope. Logged labor hours export to CSV. |
| Language, units | English first. Inch or metric, set per company. |
| Tablets | Operators use a tablet or PC browser at each machine. |

---

## 2. Build order and milestones

| Milestone | Tasks | You get | Gate before the next one |
|---|---|---|---|
| M1 Shop floor | T1 to T20 | Machine board, jobs with documents, queue, tools, material, shipping, traveler, reports, backup | Run it on your own 9 machines for at least 2 weeks. Write down what you changed. |
| M2 Quote and operators | T21 to T34 | Quoting, operator screens, capacity, KPIs, job costing | Quote 10 real jobs. Compare to your own numbers. |
| M3 Money | T35 to T47 | Fixtures, purchase orders, bills, invoices, ledger, statements | Run next to your current records for one month-end. Accountant reviews the account setup. |
| M4 Sellable | T48 to T59 | Configurable machines and people, cavities, tax engine, accrual entries, company setup, license check, two-company test | A second shop installs it from the guide with no help from you. |
| M5 License manager | L1 to L6 | Issue and renew keys | Issue a trial key, install on a clean PC, see it expire into read-only. |

Rule: M1 is what you first asked for. Do not start M2 until the M1 gate is passed. L1 (key format) is built before T58 because T58 needs it.

---

## 3. Conventions that apply to every task

- **Process:** failing test first, minimum code, run the task test and the full suite, run `python tools/nocomments.py check` (no comments or docstrings in code), commit with the PROGRESS update.
- **Money:** exact decimal math, stored as integer cents or decimals, never floating point. Rounding rule is a company setting.
- **Time:** stored in UTC, shown in the company time zone. Shift hours drive all finish-time math.
- **No shop values in code:** no rates, no tax rates, no account numbers, no machine names. Demo data is a separate loadable file.
- **Audit log:** every create, change, status move and money posting records user, time, old value, new value.
- **Files:** uploads go in the company's uploads folder with a content hash. Replacing a file creates a new revision. Nothing is overwritten.
- **Roles:** Admin, Office, Accounting, Scheduler, Operator, Shipping. Operators never see price, cost, margin or rates.
- **Errors:** every action that can fail returns a plain-language message and leaves data unchanged.
- **Read-only mode:** when the license is expired, all screens still open and export works. All create, edit and post actions are refused with a clear banner.

---

## 4. Modules in detail

### 4.1 Machines (T3, T48)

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

**Fields:** name, one or more roles, PIN (operators) or password (office), weekly shift pattern, time off, labor rate (Admin only), machine certifications (run, setup).

**Rules**
- PIN is 4 to 6 digits, stored hashed. Five wrong tries lock that login for `[minutes]`. An Admin can unlock.
- Operator sessions end after idle time `[minutes]`, and when the shift ends.
- Permissions are role-based and editable per company. Cost and price are visible only to Admin, Office and Accounting.
- The scheduler warns when a job's machine has nobody certified on the shift.

**Done when:** an Operator cannot open a quote, a price or a rate by typing the URL, and gets a plain refusal.

### 4.3 Shift calendar and finish-time calculation (T4, T8)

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

- **Tool master:** code, type, size, holder, supplier, cost, storage location, minimum stock, life limit (parts or minutes), life used.
- **Job tool list:** tool code, tool number in the program, offset note.
- **Checkout and return:** who took which tool to which machine and job. Open checkouts older than a shift are flagged.
- **Life:** parts made on a job add to the life used of each tool on that job's list. At 80% of life a warning shows on the operator screen; at 100% the job's readiness check fails for the next run.
- **Broken or worn:** operator reports it, with a reason. The tool is retired or its life reset, and stock drops.
- **Reorder:** stock below minimum creates a purchase request (4.12).

**Done when:** tests prove life accumulates per job, the 80% and 100% thresholds fire once, and a retired tool blocks readiness.

### 4.9 Raw stock material (T13)

- **Material master:** grade, shape, size, unit (inch or mm, feet or meters, pounds or kg), supplier, cost per unit, minimum stock.
- **Lots:** lot or heat number, received date, quantity on hand, location, certificate file (stored as uploaded, not interpreted).
- **Moves:** receive, issue to job, return from job, scrap, adjust. Every move is logged with who and why. Quantity never goes below zero without an Admin adjustment.
- **Allocation:** a job reserves material. Reserved stock cannot be issued to another job. Short allocation shows on the job and in readiness.
- **Cost:** weighted average or lot cost, set per company. Issue to job uses the lot cost.

**Done when:** tests prove a second job cannot take reserved stock, a return restores the lot, and issue cost matches the rule.

### 4.10 Shipping (T15)

- Create a shipment from a Completed job: quantity, boxes, weight, carrier, tracking number, ship date, customer PO.
- Partial shipments are allowed. Shipped quantity cannot exceed made quantity. The job becomes Shipped when the sum equals the ordered quantity.
- Packing list print view: customer, ship-to, job, part, revision, quantity, boxes, weight.
- Certificate or inspection paperwork: attach files. The content is what you supply. The app does not generate quality documents.
- Status: To ship, Packed, Shipped, Delivered.

**Done when:** tests prove partial shipments, the over-ship refusal, and the job status change.

### 4.11 Cavities, loads and unattended time (T50, T52)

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
cost_with_oh   = direct_cost * (1 + overhead_pct)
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

- **Company settings:** name, logo, address, currency, units, date and number format, time zone, language, fiscal year start, accounting basis (accrual), rounding rules.
- **Setup wizard (first run):** company info, units, shifts, machines, people, tax codes, chart template, rates, license key. Every step can be skipped and finished later from a checklist.
- **Import:** CSV for machines, customers, materials, tools, vendors, open jobs, tax codes. A dry run shows errors before anything is saved.
- **Demo data:** loadable and removable in one click.
- **One company per install:** one database file and one uploads folder. A second company is a second install or a second data folder. Data never mixes.
- **Backup and restore:** a daily backup of the database and uploads, restorable per company. One copy should be kept off the PC.
- **Support package:** written install, setup and backup guide, so a shop can start without you.

**Done when:** the two-company test (T59) runs a 3-machine, 2-person shop and a 20-machine, 30-person shop with different units, tax and currency, and proves no data crosses.

### 4.19 Licensing (T58 and L1 to L6)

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
| Quoting | rate card (dated), quote, quote revision, quote line, quote line tool, quote cost snapshot, fixture, quote line fixture | A sent revision is frozen. Rates are versioned by date. |
| Purchasing | vendor, purchase request, purchase order, purchase order line, receipt | Receipts add stock and post to the ledger. |
| Accounting | account, account role map, journal entry, journal line, accounting period, invoice, invoice line, payment, bill, expense, tax code, tax jurisdiction, customer tax exemption, adjusting entry (accrual, prepaid) | Entries balance and are never edited. Locked periods refuse posts. |
| Licensing (shop) | license record, public key, last-seen date | Public keys only in the shop app. |
| License manager | customer, license, price setting, audit log | Private key stored encrypted, never in the shop app. |

---

## 6. Architecture

```
Browser (office PCs, operator tablets, wall screen)
        |
   FastAPI app (cnc-shop/app)
     routers:   machines, jobs, queue, board, tools, material, shipping,
                quotes, operator, capacity, kpi, accounting, purchasing,
                settings, license
     services:  shifts and finish time, load model, inventory, quote calculator,
                capacity, kpi, job costing, ledger and postings, tax engine,
                license check
        |
   SQLite (one file per company) + uploads folder + daily backup
```

- Services are plain functions, tested without a browser. Routers stay thin.
- The finish-time walker, quote calculator, load model, tax engine and ledger are pure functions with fixed test cases from this plan's worked examples.
- The license manager is a separate small app with its own database, sharing only the license format library from L1.

---

## 7. Tasks with a "done when" for each

Run command for a task: `python -m pytest cnc-shop/tests/<file> -q` (license manager: `license-manager/tests/<file>`). After each task: full suite and `python tools/nocomments.py check`.

### M1 Shop floor

| ID | Task | Done when | Test file |
|---|---|---|---|
| T1 | Skeleton: FastAPI app, SQLite setup, health route, test config, folder layout | Health route returns OK, test DB is created and removed per test | test_health.py |
| T2 | Data model and migrations for M1 entities | Fresh DB builds from migrations, a second run changes nothing, foreign keys enforced | test_models.py |
| T3 | Machines: demo seed (4 lathes, 5 vertical mills), list, update status | Seed creates 9, status change is logged, retired machine hidden from board | test_machines.py |
| T4 | Shift calendar and finish-time walker | Worked example in 4.3 gives Wednesday 10:00 and 11:30; weekend, holiday, pause cases pass | test_scheduler.py |
| T5 | Jobs: create, edit, validate, status machine | Every row of the 4.4 table has an allowed and a refused test | test_jobs.py |
| T6 | Documents: upload, revisions, superseded flag | Revision B hides A from operators, file hash stored, nothing overwritten | test_documents.py |
| T7 | Queue: assign, reorder, chained start times with change-over | Moving a job updates both queues and finish times | test_queue.py |
| T8 | Job run events: start, pause, resume, count, finish, recompute | Finish moves with each event, open pause pushes finish out | test_job_events.py |
| T9 | Machine board page and JSON feed, late flag, 10-second refresh | Feed equals card values for a seeded shop, Late flag shows hours late | test_board.py |
| T10 | Job form and job list pages | Create and edit through the form, validation messages show | test_job_pages.py |
| T11 | Schedule page with drag reorder | Drag posts the same move action as T7, preview shows lateness change | test_schedule_page.py |
| T12 | Tool control | Life accumulates per job, 80% and 100% thresholds fire once, retired tool blocks readiness | test_tools.py |
| T13 | Material control | Reserved stock cannot be taken, return restores lot, issue cost matches rule | test_material.py |
| T14 | Job readiness check | Each of the six checks fails and passes independently and is listed by name | test_readiness.py |
| T15 | Shipping | Partial shipments work, over-ship refused, job becomes Shipped at full quantity, packing list prints | test_shipping.py |
| T16 | Users, roles, login, audit log | Lockout after 5 tries, operator cannot open cost screens, audit rows written | test_auth.py |
| T17 | Job traveler print view | Prints drawing revision, setup text, tools, material, fixture on one page | test_traveler.py |
| T18 | Reports: due this week, late jobs, utilization by day, low stock, shipments by date | Each report matches hand counts on seeded data | test_reports.py |
| T19 | Backup script, restore, run guide | Backup then restore into a clean folder gives identical data | test_backup.py |
| T20 | End-to-end: create job, queue, run, ship | Whole path passes on the seeded shop | all tests |

### M2 Quote and operators

| ID | Task | Done when | Test file |
|---|---|---|---|
| T21 | Customers and rate cards (dated, no defaults) | Rates saved with effective date, the right card is used by date | test_rates.py |
| T22 | Quote calculator service | The 4.13 example matches to the cent for every line | test_quote_calc.py |
| T23 | Quote records: lines, quantity breaks, revisions, status, lost reason | Sent revision is frozen, edit creates the next revision | test_quotes.py |
| T24 | Material and tool cost lookup from stock and tool masters | Costs update from the latest lot and tool price | test_quote_costs.py |
| T25 | Quote print view | Shows price per break, lead time, validity, terms; shows no cost lines | test_quote_print.py |
| T26 | Won quote to job and purchase requests | All fields copied, requests created only for the shortfall | test_quote_convert.py |
| T27 | Operator login and My machine | Shows current and next jobs, loads left and next visit time | test_operator_home.py |
| T28 | Job log in/out with labor entries | Clock books to person, job, machine; auto-close at shift end flags review | test_labor.py |
| T29 | Status report: parts, scrap, downtime reason, pause, help call | Each report updates the board and the KPI inputs | test_operator_status.py |
| T30 | Setup instruction screen and blueprint viewer with revision guard | Latest revision only, revision-changed prompt appears | test_operator_docs.py |
| T31 | Capacity planning service and screen | The 4.15 example gives 83% machines, 130% people, names people | test_capacity.py |
| T32 | KPI service and dashboard (8 KPIs) | Each KPI matches a hand-calculated case | test_kpi.py |
| T33 | Job costing, margin, revenue, WIP, quoted vs actual, CSV export | Actual vs quote variance correct on a seeded job | test_finance.py |
| T34 | Role rules for cost and price; end-to-end quote to ship | Operator sees no money anywhere, full path passes | all tests |

### M3 Money

| ID | Task | Done when | Test file |
|---|---|---|---|
| T35 | Fixture library | Create, link to part and customer, reuse on a second job | test_fixtures.py |
| T36 | Quote fixture option, three pricing modes, margin floor, sensitivity line | Charge, Spread, Absorb give the stated totals; the 8% to 3.9% example appears | test_quote_fixture.py |
| T37 | Labor capacity from computed attended time | People load uses attended minutes, tighter limit named | test_labor_capacity.py |
| T38 | Chart of accounts, account roles, ledger, balance rule, reversal, period lock | Unbalanced entry refused, reversal nets to zero, locked period refuses | test_ledger.py |
| T39 | Vendors, purchase requests, purchase orders, receiving | Two-part receipt updates stock and remaining quantity | test_purchase_orders.py |
| T40 | Vendor bills, payables, payments out, aging | Bill from receipt clears Received-not-billed; aging buckets correct | test_payables.py |
| T41 | Tax codes (empty start), invoices from shipments, fixture line, print view | Invoice totals right, gapless numbers, void keeps the number | test_invoices.py |
| T42 | Receivables: payments in, partial payments, aging | Partial payment leaves the right balance, aging correct | test_receivables.py |
| T43 | Automatic postings (all rows of the 4.17 table) | Each event produces the stated balanced entry | test_postings.py |
| T44 | Expenses (one-off entries with receipt file) | Expense posts to the chosen account and payables or bank | test_expenses.py |
| T45 | Financial statements and tax report | Trial balance sums to zero, P&L and balance sheet tie to ledger | test_statements.py |
| T46 | Accounting roles and CSV export | Only Admin and Accounting open the ledger; export matches ledger totals | test_accounting_access.py |
| T47 | End-to-end: quote with fixture, win, PO, receive, run, ship, invoice, pay, statements | Full path passes and the ledger balances | all tests |

### M4 Sellable

| ID | Task | Done when | Test file |
|---|---|---|---|
| T48 | Machine configuration: any count, types, limits, rates, status list | Board adapts to 3, 9 and 30 machines | test_machine_config.py |
| T49 | People configuration: roles, certifications, shifts, permissions | Uncertified assignment warns, permission edits take effect | test_people_config.py |
| T50 | Cavity and load model | Each limit binds in some test, 4-hour cap holds, 4.11 example matches | test_load_model.py |
| T51 | Quote labor from attended minutes and the 1, 2, 4 cavity comparison | Unit price falls with cavities as the formulas say | test_quote_cavities.py |
| T52 | Attendance warnings: return time, two machines at once, nobody certified | Overlap case warns, no-overlap case does not | test_attendance_schedule.py |
| T53 | Sales tax engine: many taxes, compound, inclusive, effective dates, jurisdiction rule, exemptions, rounding, CSV import | The 4.17 example gives $71.00 of tax; expired exemption stops applying | test_tax_engine.py |
| T54 | Accrual month-end entries: accrued expenses with auto-reversal, prepaid with monthly release | Reversal on day 1, prepaid fully released after its term | test_accrual.py |
| T55 | Company settings and setup wizard | Wizard completes with steps skipped and resumed | test_company_settings.py |
| T56 | Per-company database and uploads, per-company backup, restore, data export | Two folders stay separate, restore matches export | test_multi_company.py |
| T57 | CSV import with dry run, demo data and wipe | Bad rows reported before any save, wipe removes only demo rows | test_import_demo.py |
| T58 | License check by machine count, trial, grace, read-only, clock safety | All four states reached by moving the date, limit blocks adding a machine | test_license.py |
| T59 | Two-company test: 3 machines and 2 people vs 20 machines and 30 people | Different units, tax, currency; no data crosses | all tests |

### M5 License manager

| ID | Task | Done when | Test file |
|---|---|---|---|
| L1 | License format and signing library, shared with T58 | Signed key verifies; edited key, wrong key ID, bad version all fail | test_license_format.py |
| L2 | App skeleton: database, owner login, private key stored encrypted | Wrong passphrase cannot sign, right one can | test_skeleton.py |
| L3 | Customers | Create, edit, list, search | test_customers.py |
| L4 | Pricing settings and calculator | The five 4.19 cases match | test_pricing.py |
| L5 | Issue license: trial, monthly, annual, as text and file | Key accepted by the shop-app check, end date and price correct | test_issue.py |
| L6 | Renewals list and renewal key, audit log, end-to-end with the shop app | Renewal key restores a read-only shop app | test_renewals.py |

---

## 8. Later (v2 backlog, not scheduled)

Bank reconciliation, depreciation, recurring expenses, credit notes, weighted what-if for open quotes, TV mode and card grouping on the board, setup-step check-off, quote turnaround and labor-by-person KPIs, orders and payments tracking in the license manager, support log, recurring-revenue reports, key rotation screens and revoke list, payroll, barcode and QR scanning, maintenance schedule, late alerts, bank feed import, automatic machine data (MTConnect, FOCAS), hosted multi-company version, more languages, customer portal, DXF and STEP preview.

---

## 9. Top risks

| Risk | Why it matters | Guard |
|---|---|---|
| Wrong quotes from bad cycle times or rates | Margins are thin, a few percent decides profit | Sensitivity line on every quote, quoted vs actual report, rates dated |
| Operators skip start and finish | Finish times and costs drift | Big buttons, tablet at each machine, auto-close of labor at shift end, flagged for review |
| Accounting setup errors | Wrong books are worse than none | Accountant reviews accounts and tax first, balanced entries only, period lock, one month side by side |
| Too much built before use | Plan has many tasks | Milestone gates in section 2 |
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
7. Do you want to start building M1 now?
