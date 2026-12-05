# CNC Shop Management App: Plan

Date: 2026-12-05
Branch: `claude/cnc-shop-management-lofi2q`
Location of code (when built): `cnc-shop/`

## 1. Goal

One web app that runs a CNC shop with 9 machines and 5 people. The owner, scheduler, machinists and shipping clerk see the same live truth: what each machine runs, when it finishes, what is next, whether tools and material are ready, and what ships.

## 2. Assumptions (change any of these before build starts)

| # | Assumption |
|---|---|
| A1 | Stack: Python 3.11, FastAPI, SQLite (file DB), server-rendered pages with a small amount of JavaScript. Chosen for the simplest deploy: one process, one file. |
| A2 | Runs on one PC or mini-server in the shop, opened from any browser on the shop LAN. |
| A3 | Machine state is entered by people at first (start, pause, finish). Automatic machine data (MTConnect, FOCAS, OPC UA) is a later phase. |
| A4 | Drawings and blueprints are uploaded files (PDF, PNG, DXF, STEP). Stored on disk, linked to the job. |
| A5 | Single shop, single site, no customer login in MVP. |
| A6 | Roles: Admin, Scheduler, Operator, Shipping. Simple login with a PIN or password. |
| A7 | Shifts: one default calendar (for example Mon-Fri 06:00-16:00) kept in settings. Finish-time estimates use it. `[confirm shift hours]` |
| A8 | No customer quality requirements are built in. Inspection and certificate fields are free-form until you give your customer's own documents. |
| A9 | All rates are placeholders you enter in Settings: `[shop labor rate]`, `[setup labor rate]`, `[machine hourly rate per machine]`, `[overhead %]`, `[margin %]`, `[scrap allowance %]`. The app ships with no rate values. |
| A10 | Operators log in at shop-floor tablets or PCs with a PIN (badge scan later). Office users log in with a password. |
| A11 | The app includes its own accounting (section 5.13): invoices, payments, vendor bills, purchase orders, expenses, general ledger, financial statements. You have no accounting software. |
| A13 | Your shop: 9 machines (4 lathes, 5 vertical mills), 5 people. These are settings, not built in. Machines and people are configurable for any shop (5.14). Capacity planning counts both machine hours and people hours (5.11). |
| A14 | Overhead and margin are low. Quotes show cost to the cent, warn below a margin floor `[minimum margin %]`, and never hide a loss. |
| A15 | Fixtures are optional per quote line. Most jobs have none. A fixture is a one-time cost, charged to the customer or absorbed, and reusable on repeat jobs. |
| A16 | Accounting basis: accrual (answered). Chart of accounts, sales tax and fiscal year start are settings you or your accountant enter. No tax rates or account numbers are built in. A CPA should review the setup before you rely on the books. |
| A17 | Payroll is out of scope. Logged labor hours export to CSV for whoever runs payroll. |
| A18 | The app will be sold to other machine shops. Each shop runs its own install on its own computer (answered). Each company has its own settings and database file, so data never mixes. One code base. A hosted version is a later step. |
| A19 | Nothing shop-specific is hard coded: machine count, machine types, people, roles, shifts, units (inch or metric), currency, date format, tax rules, accounts. Defaults come from a setup wizard and demo data. |
| A20 | Unattended time is not a fixed setting. It is computed per job from cavities per load, loads that can be staged, and cycle time (5.15). |
| A22 | Price is by machine count: $10 per active machine per month (your decision). A signed license key sets how many active machines a shop may have and how long it is valid. The price is not built into the app code. It lives in your own sales records and the key. Minimum monthly fee: $50 (the price of 5 machines), so a 1 to 5 machine shop pays $50 a month. Annual plan: pay 10 months, get 12 (about 17% off, 2 months free): $100 per machine per year, minimum $500 per year. These were picked for you as sensible defaults and are not market-tested. Optional one-time setup fee: $250 per shop (import of machines, customers and tools, tax and account setup help, one training session). Also picked as a default, not market-tested. |
| A24 | 30-day free trial (your proposal). A trial key works with all features and up to 20 machines. At expiry the app becomes read-only: data stays visible and exportable, nothing is deleted. Entering a paid key restores full use. |
| A23 | Your shop: the longest safe unattended time is 4 hours (240 minutes), set as the default limit on each of your machines. Other shops set their own per machine. |
| A21 | Selling software means license terms, support and tax or accounting rules per country. Those are outside this plan and need your own legal and accounting advice. |
| A12 | Quotes are for the shop's own use and a printable PDF for the customer. No customer portal. |

## 3. Research: what popular machine shop software offers

Sources are third-party roundups and vendor listings. Search results were thin on tool management and shipping detail, so features marked "verify" need a vendor demo or documentation check before you rely on them.

| Product | Notable functions | Idea for us | Source |
|---|---|---|---|
| E2 Shop System | Scheduling whiteboard showing machine availability | Our machine board and drag-to-reorder queue | [SelectHub](https://www.selecthub.com/manufacturing/top-job-shop-software/) |
| JobBOSS² | Job shop ERP for custom manufacturers and machine shops, make-to-order | Job, routing and cost tracking | [G2 compare](https://www.g2.com/compare/fulcrum-fulcrum-vs-jobboss2) |
| Fulcrum | Cloud ERP, MRP and MES in one, real-time production tracking, automated data collection, job costing | Real-time status, job costing | [G2 compare](https://www.g2.com/compare/fulcrum-fulcrum-vs-jobboss2) |
| MachineMetrics | Job-level monitoring and downtime analytics for CNC; connects to ERPs | OEE and downtime reasons; later machine data link | [Software Advice](https://www.softwareadvice.com/ca/manufacturing/job-shop-software-comparison/) |
| Paperless Parts | Quoting, digital job travelers, document traceability | Digital traveler (job packet) printed or shown at the machine | [Software Advice](https://www.softwareadvice.com/ca/manufacturing/job-shop-software-comparison/) |
| ProShop | Paperless web ERP, MES and QMS for regulated industries | Paperless work instructions, tool and inspection records on the job | [SourceForge compare](https://www.sourceforge.net/software/compare/JobBOSS-vs-ProShop-Adion-Systems) |
| Workflow overview | Quote, schedule, purchase, inventory (material and tooling), job tracking, quality, shipping | Confirms our module list | [GuideFlow](https://www.guideflow.com/blog/machine-shop-software) |

Not found in the searches: pricing (vendors list "contact us"), and detail on ShopVue. Both are left out.

### Extra functions to add, drawn from the research

1. Downtime reason capture with Pareto chart (MachineMetrics idea).
2. OEE per machine: availability, performance, quality (MachineMetrics idea).
3. Digital job traveler: one printable page with drawing, setup sheet, tools and material (Paperless Parts, ProShop idea).
4. Job costing: planned vs actual hours and material (Fulcrum, JobBOSS² idea).
5. Late-job alerts and "will this job make its due date" check.
6. Drag-and-drop schedule with change-over time included (E2 whiteboard idea).
7. Document revision control: only the latest drawing revision is shown at the machine, old ones are marked superseded.
8. Barcode or QR on traveler, tools and material lots for fast scanning.
9. Maintenance schedule per machine (hours-based and date-based).
10. Scrap and rework counts per job.
11. Audit log: who changed what and when.
12. Quote and customer order capture. Now in scope, see sections 5.8 to 5.11.

## 4. Scope and priorities

### MVP (what you asked for)

- Machine board for 9 machines (visual, live).
- Job create, edit, queue, status.
- Expected finish for the running job and ordered next jobs.
- Tool control.
- Raw stock control.
- Shipping.

### Phase 2 (added): quoting, shop-floor screens, office screens

- Quoting for labor, raw material and tool cost (5.8), with purchase requests for won jobs.
- Operator screens: log in to a job, report status, read setup instructions, read blueprints (5.9).
- Office screens: quote jobs, capacity planning, KPI dashboard, financial (5.10 to 5.12).

### Phase 3 (added): fixtures, purchasing and accounting

- Optional one-time fixtures on quotes, with a fixture library (5.8).
- Purchase orders with receiving (5.13).
- Built-in accounting: invoices, payments, vendor bills, expenses, general ledger, statements (5.13).
- Labor capacity for 5 people on 9 machines (5.11).

### v2

Maintenance schedule, barcode scanning, alerts, payroll, bank feed import, automatic machine data.

### Later

Automatic machine data (MTConnect or FOCAS), customer portal, accounting export, mobile app.

## 5. Features in detail

### 5.1 Machine board (home page)

- One card per machine, in an auto-fit grid that works for any machine count (your shop: 9, 3 x 3). Cards can be grouped by machine type or cell. Machine name, type, state color:
  - Running (green), Setup (blue), Idle (grey), Down (red), Maintenance (amber).
- Each card shows:
  - Current job number, part name, customer.
  - Progress bar: parts done / quantity.
  - Expected finish time and time left.
  - Late flag if the finish time is after the due date.
  - Next 2 queued jobs with their expected start time.
- Click a card: full job detail, drawing viewer, setup sheet, start/pause/finish buttons.
- Auto-refresh every 10 seconds.
- Large-screen mode for a shop TV (big fonts, no menus).

### 5.2 Expected finish calculation

```
run_minutes   = cycle_time_min * (quantity - parts_done)
finish_time   = max(now, setup_end) + run_minutes, skipping non-shift time
next_start    = finish_time + changeover_min of the next job
```

- `setup_end` = setup start + planned change-over, or the actual end if setup is finished.
- Pauses and downtime extend the finish time.
- The estimate is recalculated on every status change or parts-count update.

### 5.3 Job (create / edit)

| Field | Notes |
|---|---|
| Job number | Auto, editable prefix |
| Customer, part number, part name, revision | Text |
| Quantity | Integer |
| Cavities (parts per load), loads staged, load/unload time | See 5.15. Copied from the quote line. |
| Cycle time | Minutes per part, decimal allowed |
| Expected change-over time | Minutes (setup and teardown) |
| Drawing | File upload, with revision |
| Blueprint | File upload, with revision |
| Setup sheet instructions | Rich text plus optional file and photos |
| Program name / number | Text (the CNC program) |
| Assigned machine and queue position | Set by the scheduler |
| Due date, priority | Date, 1-3 |
| Material | Link to stock item and quantity needed |
| Tools required | Link to tool list, with tool number and offset |
| Status | See below |
| Notes | Free text |

Job status flow:

`Draft -> Ready -> Queued -> Setup -> Running -> Paused -> Completed -> Shipped`
and `On hold`, `Cancelled` from most states.

Rules: a job moves to Ready only when drawing, setup sheet, material and tools are all present. The app warns, and an Admin can override.

### 5.4 Tool control

- Tool master list: tool ID, type, size, holder, supplier, cost, min stock, storage location.
- Tool life: counts parts or minutes of use per tool, shows remaining life, flags at a set threshold.
- Checkout and return: who has which tool, which machine, which job.
- Tool lists per job: required tools, with a check that each is available.
- Reorder alert when stock falls below minimum.
- Broken or worn tool log with reason.

### 5.5 Raw stock material control

- Material master: grade, shape, size, unit, supplier, cost per unit, minimum stock.
- Stock lots: lot or heat number, received date, quantity on hand, location, certificate file (kept as uploaded, no interpretation).
- Receive, issue to job, return, scrap. Every move is logged.
- Allocation: reserve material for a job. The job shows a short-material warning.
- Reorder alert for items below minimum.
- Purchase request list. Purchase requests become purchase orders (5.13).

### 5.6 Shipping

- Ship from a completed job: choose quantity, create a shipment.
- Packing list (printable): customer, job, part, quantity, packing details.
- Fields: carrier, tracking number, ship date, box count, weight, customer PO.
- Partial shipments tracked against job quantity.
- Status: To ship -> Packed -> Shipped -> Delivered.
- Certificate of conformance and other paperwork: attach files. The template content is `[supplied by you]`.

### 5.7 Reports (MVP basics)

- Jobs due this week and late jobs.
- Machine utilization by day.
- Material and tool low-stock list.
- Shipments by date range.

### 5.8 Quoting system

Purpose: price a job from real labor, raw material and tool costs, and turn a won quote into a job.

Quote inputs per line (one part, one or more quantity breaks, for example 10 / 50 / 200):

| Input | Source |
|---|---|
| Part, revision, customer, drawing file | Quote form, uploaded drawing |
| Quantity breaks | Quote form |
| Cycle time per part, setup time, change-over time | Quote form, or copied from an earlier job of the same part |
| Material, size, amount per part, scrap allowance | Material master (cost per unit from latest stock lot) |
| Tools used, tool cost, tool life in parts | Tool master |
| Outside services (heat treat, plating) and cost | Quote form |
| Fixture (optional, most lines have none) | Fixture library or a new one-time fixture |
| Cavities (parts per load), cycle time per load, load/unload time | Quote form, or copied from an earlier job. See 5.15. |
| Overhead % and margin % | Settings, overridable per quote |

Cost build-up (all rates come from Settings, none built in):

```
loads           = ceil(qty / cavities)
labor_cost      = setup_min/60 * setup_rate + attended_min_per_load*loads/60 * labor_rate
machine_cost    = (setup_min + cycle_min_per_load*loads)/60 * machine_rate
material_cost   = qty * material_per_part * (1 + scrap%) * unit_cost
tool_cost       = qty * (tool_price / tool_life_parts)   summed over tools
outside_cost    = sum of outside services
direct_cost     = labor + machine + material + tool + outside + fixture_per_part
price           = direct_cost * (1 + overhead%) * (1 + margin%)
unit_price      = price / qty
```

Features:

- Cost breakdown shown per line and per quantity break, so the office sees where money goes.
- Margin floor: the quote shows margin in dollars and percent. It turns red and asks for a reason to save if the margin is under `[minimum margin %]` or below zero. Because margins are low, a wrong cycle time or rate is the biggest risk, so the quote shows how much price changes for 10% more cycle time.

Fixtures (optional, per quote line):

- A line has "No fixture" by default. Add one only when needed.
- Fixture choices: use an existing fixture from the library (repeat job, cost already paid), or add a new one-time fixture with design hours, build hours, material and purchased parts.
- Pricing choice per fixture: charge the customer as a one-time line `[fixture charge]`, spread over the quantity break `[parts to spread over]`, or absorb it in the price. The quote shows which.
- Fixture is not charged again on repeat jobs that reuse it, unless you add wear or repair.
- Library keeps: fixture ID, part number, customer, storage location, cost, who paid, last used. It is linked to the job and shown on the operator setup screen.
- Quote versions (rev A, B, C) and status: Draft, Sent, Won, Lost, Expired. Reason code on Lost.
- Printable quote for the customer: price per break, lead time, terms `[your terms text]`.
- Lead time estimate from capacity planning (5.11): earliest finish given current load.
- Copy from a past job or quote to start fast.
- Won quote converts to a Draft job with all fields filled (cycle time, quantity, material, tools, drawing).
- Purchase requests on win: raw material to buy (short vs stock), tools to buy (short vs stock or below life). Lists feed material and tool control. Requests turn into purchase orders (5.13).
- Quoted vs actual: after the job ships, show quoted cost against actual cost (5.12) so cycle times and rates can be corrected.

### 5.9 Operator screens (shop floor)

Built for a tablet at the machine: large buttons, high contrast, few taps, works with gloves.

1. **Login:** PIN pad, shows name and assigned machine. Auto logout after idle time `[minutes]`.
2. **My machine:** the current job and next jobs for the chosen machine, with expected finish.
3. **Log in to job:** pick a job from the machine queue, press "Start setup" or "Start run". Time is booked to that operator, job and machine as labor time. Press "Log out of job" to stop the clock.
4. **Report status:** one-tap buttons: Running, Paused, Down, Waiting for material, Waiting for tool, Inspection, Complete. Down and Paused ask for a reason from a short list. Enter parts completed and scrap count. Each report updates the machine board.
5. **Setup instructions:** the setup sheet for the job: text, photos, program name, tool list with tool numbers, material, fixtures, change-over notes. Operator ticks setup steps off.
6. **Blueprint viewer:** latest drawing revision full screen, pinch zoom and pan, page switch. Superseded revisions are blocked, with a banner showing the current revision.
7. **Call for help:** flag to the scheduler or supervisor (material missing, tool broken).

### 5.10 Office screens: quote and job desk

- Quote list with filters (status, customer, age) and quote editor (5.8).
- Win/loss list with reason codes.
- Customer list and customer history (quotes, jobs, shipments).
- Rate settings: labor, setup, machine rates, overhead, margin.
- Purchase request list for material and tools.

### 5.11 Office screens: capacity planning

- Load per machine per week: planned hours (setup + run + change-over of queued jobs) against available hours from the shift calendar. Shown as bars, over 100% in red.
- Load by machine type, so you see which kind of machine is the bottleneck.
- Weeks-ahead view, default 8 weeks.
- People hours: your people against your machines (today 5 against 9, both configurable). Weekly people load = setup hours + attended run hours + inspection hours. It is compared with available people hours (shift calendar minus time off `[entered by you]`).
- Attended time per job is computed from the job's cavities and loads (5.15), not typed in as a percent. More cavities per load means fewer loads, less loading time per part, and longer unattended stretches.
- The screen shows both limits and names the tighter one: machines or people.
- What-if: add an open quote (optionally weighted by `[win probability %]`) and see the new load.
- Promise-date check: for a new quote, the earliest finish date given the load.
- Overdue and at-risk jobs list.
- Shows the effect of moving a job to another machine before you do it.

### 5.12 Office screens: KPI and financial

KPI dashboard (date range filter, by machine, customer, part):

| KPI | Definition |
|---|---|
| Machine utilization | Run hours / available shift hours |
| OEE | Availability x performance x quality, using logged run time, cycle time and scrap |
| On-time delivery | Jobs shipped by due date / jobs shipped |
| Setup time actual vs planned | Logged setup minutes against planned change-over |
| Cycle time actual vs quoted | Logged run minutes per part against quote |
| Scrap rate | Scrap parts / parts made |
| Downtime by reason | Pareto of downtime minutes per reason |
| Quote win rate | Won / (Won + Lost) |
| Quote turnaround | Hours from request to quote sent |
| Labor hours by operator | Logged hours (for scheduling, not for ranking people) |

Financial screens:

- Job cost: actual labor, machine time, material issued and tools used, against the quoted cost, per job.
- Margin per job, per customer, per part, per month.
- Revenue shipped by month and by customer.
- Open quote value, and weighted pipeline.
- Work in progress value (cost booked on jobs not yet shipped).
- Late jobs and their money at risk.
- CSV export for your accounting software.
- Role rule: only Admin and Office roles see cost and margin. Operators never see prices or margin.

### 5.13 Built-in accounting (accrual basis)

Goal: replace accounting software for a small shop. Money records come from the shop events, so nobody types the same thing twice.

Modules:

| Module | What it does |
|---|---|
| Chart of accounts | Account list you set up: assets, liabilities, equity, revenue, cost of goods, expenses. Starter list is offered as an editable template `[reviewed by your accountant]`. |
| General ledger | Double entry. Every posting has equal debits and credits. The app refuses an unbalanced entry. Entries are never deleted: fix with a reversing entry. Audit log on every change. |
| Customer invoices | Create from a shipment or a job. Lines from quote price. One-time fixture line when charged. Sales tax lines from your tax settings. Print or PDF. Numbering in sequence. |
| Accounts receivable | Open invoices, payments received (cash, check, transfer), partial payments, credit notes, aging report (current, 30, 60, 90). |
| Purchase orders | Create from purchase requests (material, tools, fixtures, outside services). Send, receive against stock, partial receipts. Receiving updates material and tool stock. |
| Vendors and bills | Vendor list. Bill entered from a PO receipt or by hand. Attach the bill file. |
| Accounts payable | Open bills, due dates, payments made, aging report. |
| Expenses | Rent, utilities, insurance, software and similar. Category, vendor, date, amount, receipt file. Recurring entries. |
| Bank accounts and reconciliation | Record deposits and payments. Mark items cleared against a bank statement balance you type or import as CSV. |
| Job costing link | Material issued, tools used, labor hours at the labor rate, outside services and fixtures post to the job. Shipping a job posts cost of goods sold. |
| Financial statements | Profit and loss, balance sheet, trial balance, cash position, by month, quarter, year. Gross margin by job, customer and part. |
| Sales tax | Fully changeable tax engine (see below). Tax collected report by period. |
| Period close | Lock a closed month so old entries cannot change. |
| Export | CSV of the ledger, invoices, bills and the tax report, for your accountant. |

Sales tax engine (all values are settings, none built in, so it fits any state, province or country):

- Tax codes: name, rate, effective-from date. Old rates stay for old invoices.
- Several taxes on one invoice (for example state plus city), with optional compound tax.
- Jurisdictions and a rule that picks the tax code from the customer ship-to address or a code you set per customer.
- Taxable or non-taxable per invoice line type (parts, services, fixture charge, freight).
- Customer exemptions with a certificate number, file and expiry date.
- Tax-inclusive or tax-exclusive pricing, and the rounding rule (per line or per invoice).
- Tax payable account per code, and a tax report by code and period.
- Rate changes take effect by date, with no code change.
- Every shop sets up its own tax in its own install: tax codes start empty, the wizard asks for them, and a CSV import is offered. Nothing is shared between shops, and nothing is built in.

Automatic postings (the rules are settings, with no built-in account numbers):

- Material received: stock up, payable up.
- Material issued to a job: work in progress up, stock down.
- Labor logged: work in progress up (hours x labor rate).
- Job shipped: cost of goods sold up, work in progress down.
- Invoice created: receivable up, revenue up, tax payable up.
- Payment received: bank up, receivable down.
- Bill paid: payable down, bank down.

Accrual rules:

- Revenue is recorded when the invoice is created (job shipped), not when paid.
- Expenses and material cost are recorded when the bill is entered or goods are received, not when paid.
- Month-end entries: accrued expenses (bills not yet received), prepaid expenses, and optional depreciation `[asset list entered by you]`, with reversing entries next month.
- Work in progress and finished-goods value follow job costing (labor, material, tools, fixtures).
- Cash position is shown separately from profit, so you see both.

Rules:

- Only Admin and Office-Accounting roles see or post to the ledger.
- No card numbers or bank logins are stored.
- Payroll is not included (A17).
- Not tax or legal advice. Have your accountant check the account setup, tax settings and year-end.

### 5.14 Configuration for any shop (sold to other companies)

Everything below is a setting. Another shop with 3 machines and 2 people, or 20 machines and 30 people, uses the same code.

Company settings:

- Company name, logo, address, currency, units (inch or metric), date and number format, time zone, language `[English first]`.
- Setup wizard on first run: company info, units, shifts, machines, people, tax, chart of accounts template, rates. Skippable steps with a checklist.
- Demo data you can wipe in one click.
- CSV import for machines, customers, materials, tools, vendors, open jobs.

Machine configuration (add, edit, retire, any count):

- Name, make, model, type (for example lathe, vertical mill, horizontal mill, 5-axis, swiss, other `[your list]`; your shop uses 4 lathes and 5 vertical mills), control, axes.
- Capabilities and limits: work envelope, spindle, bar feeder or pallet changer, number of pallets or bar length, tool pocket count, maximum unattended hours `[set per machine]`.
- Hourly machine rate, shifts it works, cell or group, display order and color.
- Status workflow can be edited (add a state like "Waiting for inspection").
- Retired machines keep their history.

People configuration (any number of people):

- Name, role (operator, setup person, programmer, inspector, shipping, office, owner), PIN, login.
- Skills and machine certifications: who may run or set up which machine. The scheduler warns on a job with nobody certified.
- Shifts and weekly hours, time off, labor rate (visible to Admin only).
- Several roles per person.
- Permissions are role-based and editable.

Multi-company:

- One database file and one uploads folder per company. No shared data.
- A license key per company, checked offline on the shop's own computer, that sets the company name, the number of active machines allowed, and the end date (price by machine count, A22; trial, A24).
- Renewal: a monthly or annual key you issue, or an automatic renewal when the app is online. Grace period after the end date: 14 days, then read-only. Payment is collected by you outside the app, using your own invoices.
- Adding a machine past the licensed count is blocked with a clear message and a link to upgrade. Retired machines do not count. Existing data stays readable and the app never deletes data when a license ends.
- Upgrade means entering a new key. No internet needed to run.
- Backup and restore per company.
- Admin can export all company data.
- The app never contains one company's rates, tax rules, accounts or customers in its code.

### 5.15 Cavities, loads and unattended time

Unattended time depends on the job, not on the machine alone.

Per job (or quote line) inputs:

| Input | Meaning |
|---|---|
| Cavities per load | Parts made per cycle in the fixture or on the pallet |
| Cycle time per load | Minutes for one load, so cycle time per part is this divided by cavities |
| Load/unload time | Minutes a person must be at the machine per load |
| Loads staged | How many loads can run before a person must come: pallets, bar feeder length, parts per bar, tombstone sides, robot or part catcher |
| Limits | Tool life, chip bin or coolant limit, inspection interval `[from machine and job]`. Machine maximum unattended time: 240 minutes on your machines (A23). |

```
parts_per_cycle      = cavities
loads                = ceil(qty / cavities)
unattended_minutes   = min(loads_staged * cycle_min_per_load,
                           tool_life_limit, machine_max_unattended, other limits)
attended_per_load    = load_unload_min + inspection_min_per_load
attended_share       = attended_per_load / cycle_min_per_load
```

Uses:

- Quote: labor cost counts attended minutes, not full cycle time. More cavities lowers labor per part. The quote shows cost per part at 1, 2, 4 cavities if the fixture allows it.
- Fixture: library stores cavity count the fixture supports, so the quote can pick it.
- Capacity: attended minutes drive people hours. One person can cover several machines when the attended share is low.
- Schedule: shows when a person must return to a machine (end of unattended stretch) and warns when two machines need a person at the same time.
- Operator screen: shows loads left and time until the next load or inspection.
- Actual vs planned: logged attended time and parts per load feed back into the next quote.

### 5.16 License manager app (separate app, for you only)

A second small app that you run on your own PC. Shops never get it. It sells and tracks licenses for the shop app.

Why separate: the private signing key must stay with you. The shop app only holds the public key and can check a key but never make one.

Features:

| Area | What it does |
|---|---|
| Customers | Shop name, contact, address, notes, install date, machine count history |
| Plans and pricing | Settings you edit: price per machine per month, monthly minimum, annual factor (10 for 12), trial days and machine limit, grace days, setup fee. Defaults from A22 and A24. Price math uses these settings. |
| Issue a license | Choose customer, plan (trial, monthly, annual), machine count, start date. The app computes the price, end date and signs a license key. Shows the key as text to paste and as a file to send. |
| Renewals | List of licenses ending in the next 60 days. One click to issue the renewed key. Change machine count up or down at renewal. |
| Trials | Trials running, days left, trials ending this week, convert to paid in one step |
| Orders and payments | Record each sale: license fee, setup fee, amount, date due, date paid, method. Open and paid lists. CSV export for your own bookkeeping. |
| Setup fee | Optional line on an order. Mark done when the setup is delivered. |
| Support log | Date, customer, minutes spent, topic. Shows support hours per customer against revenue, so you can check the price. |
| Reports | Monthly recurring revenue, annual recurring revenue, active machines, trial to paid rate, renewals due, customers by machine count, support hours per customer |
| Keys | Sign with a private key stored encrypted, unlocked with your passphrase. Key ID in every license. The shop app can hold several public keys so you can rotate. |
| Safety | Audit log of every key issued. Backup and restore. A short license term is the revoke method, because shop apps run offline. A signed revoke list file can be imported by a shop if needed. |

License contents (signed): company name, machine limit, plan, start date, end date, key ID, format version. No personal data beyond the company name.

How it connects to the shop app (T58): same shared signing and verifying code, so a key issued here is accepted there, and a trial or expired key puts the shop app in read-only mode.

Not included: taking card payments, emailing customers from the app, a customer portal, automatic online renewal service (later step).

## 6. Data model (core tables)

| Table | Key columns |
|---|---|
| `machine` | id, name, type, status, notes |
| `job` | id, number, customer, part_no, part_name, revision, qty, qty_done, cycle_min, changeover_min, due_date, priority, status, machine_id, queue_pos, setup_notes, program, created_at |
| `job_event` | id, job_id, machine_id, type (start, pause, resume, finish, count), qty, reason, at, user_id |
| `document` | id, job_id, kind (drawing, blueprint, setup, cert), revision, path, superseded, uploaded_at |
| `tool` | id, code, type, size, holder, location, qty_on_hand, min_qty, life_limit, life_used |
| `job_tool` | job_id, tool_id, tool_no, offset_note |
| `tool_checkout` | id, tool_id, user_id, machine_id, job_id, out_at, in_at |
| `material` | id, grade, shape, size, unit, min_qty |
| `stock_lot` | id, material_id, lot_no, qty_on_hand, location, received_at, cert_path |
| `job_material` | job_id, material_id, qty_needed, lot_id, qty_issued |
| `stock_move` | id, lot_id, job_id, kind, qty, at, user_id |
| `shipment` | id, job_id, qty, carrier, tracking, ship_date, boxes, weight, status |
| `user` | id, name, role, pin_hash |
| `audit_log` | id, user_id, entity, entity_id, action, at |
| `shift_calendar` | weekday, start, end |
| `customer` | id, name, contact, terms_note |
| `rate_card` | id, name, labor_rate, setup_rate, overhead_pct, margin_pct, scrap_pct, effective_from |
| `machine_rate` | machine_id, hourly_rate, effective_from |
| `quote` | id, number, customer_id, revision, status, lost_reason, created_by, sent_at, valid_until, job_id |
| `quote_line` | id, quote_id, part_no, part_name, qty, cavities, cycle_min_per_load, load_unload_min, setup_min, changeover_min, material_id, material_per_part, outside_cost, drawing_doc_id |
| `quote_line_tool` | quote_line_id, tool_id, tool_price, tool_life_parts |
| `quote_cost` | quote_line_id, labor, machine, material, tool, outside, overhead, margin, unit_price, total_price |
| `purchase_request` | id, kind (material, tool), item_id, qty, quote_id, job_id, status, requested_at |
| `labor_entry` | id, user_id, job_id, machine_id, kind (setup, run), start_at, end_at |
| `downtime_event` | id, machine_id, job_id, reason, start_at, end_at |
| `scrap_entry` | id, job_id, qty, reason, at, user_id |
| `setup_step_check` | id, job_id, step_no, done_by, done_at |
| `help_call` | id, machine_id, job_id, message, raised_at, closed_at |
| `fixture` | id, code, part_no, customer_id, location, cost, design_hours, build_hours, paid_by, created_at, last_used_at |
| `quote_line_fixture` | quote_line_id, fixture_id, pricing (charge, spread, absorb), spread_qty, charge_amount |
| `job_fixture` | job_id, fixture_id |
| `job_load_plan` | job_id, cavities, cycle_min_per_load, load_unload_min, inspection_min_per_load, loads_staged, unattended_limit_note |
| `time_off` | id, user_id, start_date, end_date |
| `company` | id, name, logo_path, currency, units, date_format, time_zone, language, fiscal_year_start, license_key |
| `machine_type` | id, name |
| `machine_limit` | machine_id, max_unattended_min, pallets, bar_feeder_mm, tool_pockets |
| `person_role` | user_id, role |
| `person_skill` | user_id, machine_id, level (run, setup) |
| `tax_jurisdiction` | id, name, rule |
| `customer_tax_exemption` | customer_id, certificate_no, file_path, expires_on |
| `adjusting_entry_rule` | id, kind (accrual, prepaid, depreciation), account_id, reverses_next_period |
| `account` | id, code, name, type, active |
| `journal_entry` | id, date, memo, source (invoice, bill, payment, stock, manual), source_id, reversed_by, locked |
| `journal_line` | id, entry_id, account_id, debit, credit |
| `vendor` | id, name, contact, terms |
| `purchase_order` | id, number, vendor_id, status, ordered_at |
| `purchase_order_line` | id, po_id, kind (material, tool, fixture, service), item_id, qty, unit_cost, received_qty |
| `bill` | id, vendor_id, po_id, number, date, due_date, total, status, file_path |
| `invoice` | id, number, customer_id, job_id, shipment_id, date, due_date, tax_total, total, status |
| `invoice_line` | id, invoice_id, description, qty, unit_price, tax_code_id |
| `payment` | id, kind (received, paid), invoice_id, bill_id, bank_account_id, amount, date, method |
| `tax_code` | id, name, rate, compound, inclusive, jurisdiction_id, effective_from |
| `expense` | id, vendor_id, account_id, date, amount, receipt_path, recurring_rule |
| `bank_account` | id, name, account_id, statement_balance, reconciled_through |
| `accounting_period` | id, start, end, closed_at |

## 7. Architecture

```
Browser (shop PCs, tablets, TV)
        |
   FastAPI app (cnc-shop/app)
     routers: machines, jobs, tools, material, shipping, reports, auth,
              quotes, operator, capacity, kpi, finance
     services: scheduler (finish time), inventory, shipping,
               quote calculator, capacity, kpi, job costing
        |
   SQLite DB + uploads folder (cnc-shop/data)
```

- Service layer holds all rules, so it is easy to test without a browser.
- The scheduler service is pure functions: input jobs and shift calendar, output start and finish times.
- Daily backup of the DB file and uploads folder.

## 8. Screens

1. Machine board (home).
2. Job list with filters, and job create/edit form.
3. Schedule view: per-machine queue, drag to reorder.
4. Job traveler (print view).
5. Tools: list, detail, checkout, job tool list.
6. Material: list, lots, receive/issue.
7. Shipping: ready to ship, shipments, packing list.
8. Reports.
9. Settings: machines, shifts, users, rates.

Phase 2 screens:

10. Operator: login, my machine, job log in/out, status report, setup instructions, blueprint viewer, call for help.
11. Office: quote list, quote editor, quote print view, customers, purchase requests.
12. Office: capacity planning, what-if.
13. Office: KPI dashboard.
14. Office: financial (job cost, margin, revenue, pipeline, WIP).

## 9. Phased tasks

Each task: failing test first, then code. The test command runs from the repo root.

| ID | Task | Test command |
|---|---|---|
| T1 | Project skeleton: FastAPI app, SQLite setup, health route, test config | `python -m pytest cnc-shop/tests/test_health.py -q` |
| T2 | Data model and migrations for all core tables | `python -m pytest cnc-shop/tests/test_models.py -q` |
| T3 | Machines: demo seed of machines, list and update status (full machine configuration is T48), list and update status | `python -m pytest cnc-shop/tests/test_machines.py -q` |
| T4 | Shift calendar and finish-time calculator | `python -m pytest cnc-shop/tests/test_scheduler.py -q` |
| T5 | Jobs: create, edit, validate required fields, status transitions | `python -m pytest cnc-shop/tests/test_jobs.py -q` |
| T6 | Documents: upload drawing, blueprint, setup sheet, revision and superseded flag | `python -m pytest cnc-shop/tests/test_documents.py -q` |
| T7 | Queue: assign job to machine, reorder, next-jobs start times with change-over | `python -m pytest cnc-shop/tests/test_queue.py -q` |
| T8 | Job run events: start, pause, resume, count parts, finish; recompute finish time | `python -m pytest cnc-shop/tests/test_job_events.py -q` |
| T9 | Machine board page and JSON feed, late flag, auto-refresh, TV mode | `python -m pytest cnc-shop/tests/test_board.py -q` |
| T10 | Job form page and job list page | `python -m pytest cnc-shop/tests/test_job_pages.py -q` |
| T11 | Schedule page with drag reorder | `python -m pytest cnc-shop/tests/test_schedule_page.py -q` |
| T12 | Tool control: master list, job tool list, checkout/return, life, low stock | `python -m pytest cnc-shop/tests/test_tools.py -q` |
| T13 | Material control: lots, receive, issue, return, allocation, shortage warning | `python -m pytest cnc-shop/tests/test_material.py -q` |
| T14 | Job readiness check (drawing, setup, material, tools) | `python -m pytest cnc-shop/tests/test_readiness.py -q` |
| T15 | Shipping: shipments, partial shipping, packing list print view | `python -m pytest cnc-shop/tests/test_shipping.py -q` |
| T16 | Users, roles, login, audit log | `python -m pytest cnc-shop/tests/test_auth.py -q` |
| T17 | Job traveler print view | `python -m pytest cnc-shop/tests/test_traveler.py -q` |
| T18 | Basic reports | `python -m pytest cnc-shop/tests/test_reports.py -q` |
| T19 | Backup script and run instructions | `python -m pytest cnc-shop/tests/test_backup.py -q` |
| T20 | End-to-end test: create job, queue, run, ship | `python -m pytest cnc-shop/tests -q` |

After each task: run the full suite `python -m pytest cnc-shop/tests -q` and `python tools/nocomments.py check`.

### Phase 2 tasks: quoting, operator screens, office screens

Start after T20 passes. Same rule: failing test first.

| ID | Task | Test command |
|---|---|---|
| T21 | Customers and rate settings (labor, setup, machine, overhead, margin, scrap), no default values | `python -m pytest cnc-shop/tests/test_rates.py -q` |
| T22 | Quote calculator service: pure cost functions and quantity breaks | `python -m pytest cnc-shop/tests/test_quote_calc.py -q` |
| T23 | Quote records: create, edit, lines, versions, status, lost reason | `python -m pytest cnc-shop/tests/test_quotes.py -q` |
| T24 | Quote pulls material cost and tool cost per part from stock and tool masters | `python -m pytest cnc-shop/tests/test_quote_costs.py -q` |
| T25 | Quote print view for the customer | `python -m pytest cnc-shop/tests/test_quote_print.py -q` |
| T26 | Convert won quote to job and create purchase requests for material and tools | `python -m pytest cnc-shop/tests/test_quote_convert.py -q` |
| T27 | Operator login (PIN) and My machine screen | `python -m pytest cnc-shop/tests/test_operator_home.py -q` |
| T28 | Operator job log in / log out with labor time entries | `python -m pytest cnc-shop/tests/test_labor.py -q` |
| T29 | Operator status report: parts, scrap, downtime reason, pause, help call | `python -m pytest cnc-shop/tests/test_operator_status.py -q` |
| T30 | Operator setup instruction screen with step check-off, and blueprint viewer with revision guard | `python -m pytest cnc-shop/tests/test_operator_docs.py -q` |
| T31 | Capacity planning service and screen: weekly load, what-if, promise date | `python -m pytest cnc-shop/tests/test_capacity.py -q` |
| T32 | KPI service and dashboard | `python -m pytest cnc-shop/tests/test_kpi.py -q` |
| T33 | Financial: job cost vs quote, margin, revenue, pipeline, WIP, CSV export | `python -m pytest cnc-shop/tests/test_finance.py -q` |
| T34 | Role permissions for cost and price, plus end-to-end test quote to ship | `python -m pytest cnc-shop/tests -q` |

### Phase 3 tasks: fixtures, purchasing, accounting

Start after T34 passes. Same rule: failing test first.

| ID | Task | Test command |
|---|---|---|
| T35 | Fixture library: create, link to part and customer, reuse | `python -m pytest cnc-shop/tests/test_fixtures.py -q` |
| T36 | Quote fixture option (none by default), three pricing modes, margin floor warning and sensitivity | `python -m pytest cnc-shop/tests/test_quote_fixture.py -q` |
| T37 | Labor capacity: people hours vs machine hours from computed attended time, tighter-limit display | `python -m pytest cnc-shop/tests/test_labor_capacity.py -q` |
| T38 | Chart of accounts, general ledger, balanced-entry rule, reversing entries, period lock | `python -m pytest cnc-shop/tests/test_ledger.py -q` |
| T39 | Vendors, purchase orders, receiving into stock | `python -m pytest cnc-shop/tests/test_purchase_orders.py -q` |
| T40 | Vendor bills, accounts payable, payments made, AP aging | `python -m pytest cnc-shop/tests/test_payables.py -q` |
| T41 | Tax codes, customer invoices from shipments, one-time fixture line, print view | `python -m pytest cnc-shop/tests/test_invoices.py -q` |
| T42 | Accounts receivable: payments received, partial payments, credit notes, AR aging | `python -m pytest cnc-shop/tests/test_receivables.py -q` |
| T43 | Automatic postings from stock, labor, shipping, invoices and payments | `python -m pytest cnc-shop/tests/test_postings.py -q` |
| T44 | Expenses, recurring entries, bank accounts and reconciliation | `python -m pytest cnc-shop/tests/test_expenses_bank.py -q` |
| T45 | Financial statements: P&L, balance sheet, trial balance, cash, margin by job, tax report | `python -m pytest cnc-shop/tests/test_statements.py -q` |
| T46 | Accounting roles and CSV export | `python -m pytest cnc-shop/tests/test_accounting_access.py -q` |
| T47 | End-to-end test: quote with fixture, win, PO, receive, run, ship, invoice, pay, statements | `python -m pytest cnc-shop/tests -q` |

### Phase 4 tasks: configurable product for other shops

Start after T47 passes. Do T50 early if quoting is built first, since quotes and capacity use it.

| ID | Task | Test command |
|---|---|---|
| T48 | Machine configuration: add, edit, retire any number, types, limits, rates, status list; board adapts to the count | `python -m pytest cnc-shop/tests/test_machine_config.py -q` |
| T49 | People configuration: roles, skills and machine certifications, shifts, time off, editable permissions | `python -m pytest cnc-shop/tests/test_people_config.py -q` |
| T50 | Cavity and load model: loads, unattended minutes, attended share, limits | `python -m pytest cnc-shop/tests/test_load_model.py -q` |
| T51 | Quote labor from attended minutes and cost per part at several cavity counts; fixture cavity count | `python -m pytest cnc-shop/tests/test_quote_cavities.py -q` |
| T52 | Schedule warnings: when a person must return, two machines needing a person together, nobody certified | `python -m pytest cnc-shop/tests/test_attendance_schedule.py -q` |
| T53 | Sales tax engine: per-company tax codes (start empty), many taxes, compound, inclusive, effective dates, jurisdiction rule, exemptions, rounding, CSV import of codes | `python -m pytest cnc-shop/tests/test_tax_engine.py -q` |
| T54 | Accrual month-end entries: accrued expenses, prepaid, depreciation option, auto-reversal | `python -m pytest cnc-shop/tests/test_accrual.py -q` |
| T55 | Company settings, units, currency, date format, setup wizard | `python -m pytest cnc-shop/tests/test_company_settings.py -q` |
| T56 | One database and uploads folder per company, license key, per-company backup and restore, data export | `python -m pytest cnc-shop/tests/test_multi_company.py -q` |
| T57 | CSV import for machines, customers, materials, tools, vendors; demo data and wipe | `python -m pytest cnc-shop/tests/test_import_demo.py -q` |
| T58 | License by machine count: signed key checked offline, active-machine limit, end date, 30-day trial key, grace period, read-only mode after expiry, block adding past the limit, retired machines do not count, data kept readable and exportable | `python -m pytest cnc-shop/tests/test_license.py -q` |
| T59 | Two-company test: a 3-machine 2-person shop and a 20-machine 30-person shop, different tax and units, no data mixing | `python -m pytest cnc-shop/tests -q` |

### Phase 5 tasks: license manager app

Separate folder `license-manager/`. Start after T58, or earlier, since T58 needs the key format from L1.

| ID | Task | Test command |
|---|---|---|
| L1 | License format and signing library: sign, verify, key ID, version, end date, machine limit; shared with T58 | `python -m pytest license-manager/tests/test_license_format.py -q` |
| L2 | App skeleton: database, owner login, private key stored encrypted with a passphrase | `python -m pytest license-manager/tests/test_skeleton.py -q` |
| L3 | Customers and contacts | `python -m pytest license-manager/tests/test_customers.py -q` |
| L4 | Plans and pricing settings with price calculator (per machine, monthly minimum, annual factor, setup fee) | `python -m pytest license-manager/tests/test_pricing.py -q` |
| L5 | Issue license: trial, monthly, annual; key as text and file | `python -m pytest license-manager/tests/test_issue.py -q` |
| L6 | Renewals list, renew, change machine count | `python -m pytest license-manager/tests/test_renewals.py -q` |
| L7 | Trials list, expiry alerts, convert to paid | `python -m pytest license-manager/tests/test_trials.py -q` |
| L8 | Orders and payments, setup fee, CSV export | `python -m pytest license-manager/tests/test_orders.py -q` |
| L9 | Support log and support hours per customer | `python -m pytest license-manager/tests/test_support_log.py -q` |
| L10 | Reports: MRR, ARR, active machines, trial conversion, renewals due | `python -m pytest license-manager/tests/test_reports.py -q` |
| L11 | Key rotation, several public keys, optional revoke list | `python -m pytest license-manager/tests/test_key_rotation.py -q` |
| L12 | Audit log, backup and restore, end-to-end test: issue trial key, shop app accepts it, expiry makes it read-only, renewal key restores it | `python -m pytest license-manager/tests license-manager/tests/test_e2e_shop_app.py -q` |

v2 tasks (not scheduled yet): maintenance schedule, barcode and QR scanning, late alerts, payroll, bank feed import, automatic machine data, hosted multi-company version, more languages.

## 10. Risks

| Risk | Mitigation |
|---|---|
| Operators forget to press start or finish, so finish estimates drift | Big buttons, tablet at each machine, v2 machine data link |
| Cycle time estimates are wrong | Show planned vs actual per job and learn from history (v2) |
| Old drawing revision used on the floor | Superseded flag, only latest shown at the machine |
| Data loss on a single PC | Daily backup task (T19) |
| Scope creep from the full ERP feature list | MVP list in section 4 is the gate; extras go to v2 |
| Accounting mistakes (wrong accounts, tax, year-end) | Starter accounts and tax settings are reviewed by your accountant first. Balanced entries only, locked periods, reversing entries instead of deletes. Run the app books next to a spreadsheet for one month. |
| Low margins hide small errors | Margin floor warning, quoted vs actual per job, review of the 10 worst jobs each month |
| People cannot cover all machines | People-hours capacity view and computed attended time from cavities (5.11, 5.15) |
| One shop's numbers leak into another company's install | Per-company database, no shop values in code, T58 tests two companies |
| Tax rules differ by country and change | Tax engine is all settings with effective dates (5.13); each buyer's accountant reviews setup (A21) |
| $10 per machine may not cover support for small shops | Minimum monthly fee, annual billing, written install guide, wizard and demo data to cut support time. Track support hours per customer for the first 10 customers. |
| License key bypassed or lost | Signed key checked offline, easy re-issue by you, no data ever locked or deleted |
| Private signing key stolen or lost | Encrypted with a passphrase, off-site backup, key ID and rotation (L11). Never shipped inside the shop app. |
| Support load when selling to other shops | Setup wizard, CSV import, demo data, written install and backup guide |
| Cavity and unattended assumptions are wrong for a job | Limits shown on the quote, logged actuals feed the next quote |
| Fixture cost forgotten on repeat jobs | Fixture library shows who paid and last use; quote asks again when a fixture is reused |
| No backups of financial data | Daily backup (T19) includes the ledger; keep one copy off the PC |
| Old machine controls cannot supply data | Keep manual entry as the base path |
| Wrong quotes from bad rates or cycle times | Quoted vs actual report (T33), rates versioned by date, no built-in defaults |
| Operators see prices or margin | Role rule in T34, tested |
| Labor clock left running at shift end | Auto logout and auto close of open labor entries at shift end, flagged for review |
| Tablet use with dirty hands | Large buttons, PIN login, few taps |
| Labor data used to rank people | KPI screen shows labor by operator for scheduling only, visible to Admin |

## 11. Open questions (defaults used until answered)

1. Preferred stack? Default: A1.
2. Machine makes, models and controls (Fanuc, Haas, Mazak)? Needed only for the later machine-data phase.
3. Shift hours? Default: A7.
4. Do you use CAM or ERP software now that this app should import from or export to?
5. Which customer documents or certificates must be on the shipment? Left as `[supplied by you]`.
6. Your labor, setup and machine rates, overhead and margin? Left as placeholders (A9). Answered so far: overhead and margin are low (A14).
7. Fixtures: answered. Optional per line, one-time (A15).
8. Accounting: answered. Built in, accrual basis (A11, A16, 5.13). Still needed: sales tax rules for your state, fiscal year start, who is your accountant.
9. Tablet or PC at each machine? Default: tablet browser.
10. How many of the 5 people run machines, and how many do office, shipping and inspection?
11. Per machine: bar feeder, pallet changer or robot, and the longest safe unattended time? (Entered as machine settings. Cavities per job set the rest, 5.15.)
13. Selling: answered. Own install per shop, $10 per machine per month, 30-day trial (A18, A22, A24). Defaults picked: $50 monthly minimum, annual = 10 months for 12, 14 grace days, trial up to 20 machines, renewal by a key you issue or auto-renew when online. Setup fee: $250 optional, one time (A22). Still needed: your confirmation of all price defaults.
14. Unattended limit: answered, 4 hours (A23). Still needed: which machines have a bar feeder, pallet changer or robot, since staged loads set the real unattended time.
12. Do you pay by payroll service? (Payroll is out of scope, A17.)
