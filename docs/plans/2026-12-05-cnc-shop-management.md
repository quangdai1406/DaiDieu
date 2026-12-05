# CNC Shop Management App: Plan

Date: 2026-12-05
Branch: `claude/cnc-shop-management-lofi2q`
Location of code (when built): `cnc-shop/`

## 1. Goal

One web app that runs a CNC shop with 8 machines. The owner, scheduler, machinists and shipping clerk see the same live truth: what each machine runs, when it finishes, what is next, whether tools and material are ready, and what ships.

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
| A11 | "Financial" means job costing, margin, revenue and open-quote value. It is not an accounting system. Invoices and a general ledger stay in your accounting software, with a CSV export. |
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

- Machine board for 8 machines (visual, live).
- Job create, edit, queue, status.
- Expected finish for the running job and ordered next jobs.
- Tool control.
- Raw stock control.
- Shipping.

### Phase 2 (added): quoting, shop-floor screens, office screens

- Quoting for labor, raw material and tool cost (5.8), with purchase requests for won jobs.
- Operator screens: log in to a job, report status, read setup instructions, read blueprints (5.9).
- Office screens: quote jobs, capacity planning, KPI dashboard, financial (5.10 to 5.12).

### v2

Maintenance schedule, barcode scanning, alerts, full purchase orders.

### Later

Automatic machine data (MTConnect or FOCAS), customer portal, accounting export, mobile app.

## 5. Features in detail

### 5.1 Machine board (home page)

- One card per machine, 8 cards in a grid. Machine name, type, state color:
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
- Purchase request list (v2: purchase orders).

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
| Overhead % and margin % | Settings, overridable per quote |

Cost build-up (all rates come from Settings, none built in):

```
labor_cost      = setup_min/60 * setup_rate + cycle_min*qty/60 * labor_rate
machine_cost    = (setup_min + cycle_min*qty)/60 * machine_rate
material_cost   = qty * material_per_part * (1 + scrap%) * unit_cost
tool_cost       = qty * (tool_price / tool_life_parts)   summed over tools
outside_cost    = sum of outside services
direct_cost     = labor + machine + material + tool + outside
price           = direct_cost * (1 + overhead%) * (1 + margin%)
unit_price      = price / qty
```

Features:

- Cost breakdown shown per line and per quantity break, so the office sees where money goes.
- Quote versions (rev A, B, C) and status: Draft, Sent, Won, Lost, Expired. Reason code on Lost.
- Printable quote for the customer: price per break, lead time, terms `[your terms text]`.
- Lead time estimate from capacity planning (5.11): earliest finish given current load.
- Copy from a past job or quote to start fast.
- Won quote converts to a Draft job with all fields filled (cycle time, quantity, material, tools, drawing).
- Purchase requests on win: raw material to buy (short vs stock), tools to buy (short vs stock or below life). Lists feed material and tool control. Full purchase orders are v2.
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
| `quote_line` | id, quote_id, part_no, part_name, qty, cycle_min, setup_min, changeover_min, material_id, material_per_part, outside_cost, drawing_doc_id |
| `quote_line_tool` | quote_line_id, tool_id, tool_price, tool_life_parts |
| `quote_cost` | quote_line_id, labor, machine, material, tool, outside, overhead, margin, unit_price, total_price |
| `purchase_request` | id, kind (material, tool), item_id, qty, quote_id, job_id, status, requested_at |
| `labor_entry` | id, user_id, job_id, machine_id, kind (setup, run), start_at, end_at |
| `downtime_event` | id, machine_id, job_id, reason, start_at, end_at |
| `scrap_entry` | id, job_id, qty, reason, at, user_id |
| `setup_step_check` | id, job_id, step_no, done_by, done_at |
| `help_call` | id, machine_id, job_id, message, raised_at, closed_at |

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
| T3 | Machines: seed 8 machines, list and update status | `python -m pytest cnc-shop/tests/test_machines.py -q` |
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

v2 tasks (not scheduled yet): maintenance schedule, barcode and QR scanning, late alerts, full purchase orders, automatic machine data.

## 10. Risks

| Risk | Mitigation |
|---|---|
| Operators forget to press start or finish, so finish estimates drift | Big buttons, tablet at each machine, v2 machine data link |
| Cycle time estimates are wrong | Show planned vs actual per job and learn from history (v2) |
| Old drawing revision used on the floor | Superseded flag, only latest shown at the machine |
| Data loss on a single PC | Daily backup task (T19) |
| Scope creep from the full ERP feature list | MVP list in section 4 is the gate; extras go to v2 |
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
6. Your labor, setup and machine rates, overhead and margin? Left as placeholders (A9).
7. Do you quote one price per quantity break, or also tooling and fixture one-time charges?
8. Which accounting software should the CSV export match?
9. Tablet or PC at each machine? Default: tablet browser.
