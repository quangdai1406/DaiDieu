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
12. Quote and customer order capture (v2).

## 4. Scope and priorities

### MVP (what you asked for)

- Machine board for 8 machines (visual, live).
- Job create, edit, queue, status.
- Expected finish for the running job and ordered next jobs.
- Tool control.
- Raw stock control.
- Shipping.

### v2

Downtime reasons and OEE, job costing, maintenance schedule, barcode scanning, alerts, quotes and customers.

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

## 7. Architecture

```
Browser (shop PCs, tablets, TV)
        |
   FastAPI app (cnc-shop/app)
     routers: machines, jobs, tools, material, shipping, reports, auth
     services: scheduler (finish time), inventory, shipping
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
9. Settings: machines, shifts, users.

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

v2 tasks (not scheduled yet): downtime reasons and OEE, job costing, maintenance schedule, barcode and QR scanning, late alerts, quotes and customers.

## 10. Risks

| Risk | Mitigation |
|---|---|
| Operators forget to press start or finish, so finish estimates drift | Big buttons, tablet at each machine, v2 machine data link |
| Cycle time estimates are wrong | Show planned vs actual per job and learn from history (v2) |
| Old drawing revision used on the floor | Superseded flag, only latest shown at the machine |
| Data loss on a single PC | Daily backup task (T19) |
| Scope creep from the full ERP feature list | MVP list in section 4 is the gate; extras go to v2 |
| Old machine controls cannot supply data | Keep manual entry as the base path |

## 11. Open questions (defaults used until answered)

1. Preferred stack? Default: A1.
2. Machine makes, models and controls (Fanuc, Haas, Mazak)? Needed only for the later machine-data phase.
3. Shift hours? Default: A7.
4. Do you use CAM or ERP software now that this app should import from or export to?
5. Which customer documents or certificates must be on the shipment? Left as `[supplied by you]`.
