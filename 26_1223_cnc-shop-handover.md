# Handover: CNC shop app and AS9100 quality build
Tag: Claude Maintenance
Date: 2026-12-23. For the next session (Sonnet 5.6).

## Starter prompt (paste this first)
Read `/home/user/DaiDieu/26_1223_cnc-shop-handover.md`. Work in `/home/user/cnc-shop`. Follow its CLAUDE.md. Do the "Next step" below. Do not ask questions unless a rule in the handover says to.

## Project
- App: CNC machine-shop management. Python 3.11+, FastAPI, SQLite WAL, server-rendered Jinja, pytest. Also `license_manager/`.
- Path: `/home/user/cnc-shop`. The shell cwd resets to `/home/user/DaiDieu` after every Bash call, so always `cd /home/user/cnc-shop` first.
- Repo: `quangdai1406/CNC-shop` (private). Default branch has all work merged.

## State
- Gap-fill G16 to G34: merged earlier.
- AS9100 plan `docs/plans/26_1210_as9100-compliance_v2.md`, progress file `docs/plans/26_1210_as9100-compliance_v2-PROGRESS.md`: Phase 1 core, Phase 2 and Q28 (first article, AS9102 layout) done.
- PR #2 "AS9100 quality records: Phase 1 core, Phase 2 and first article (#2)" is squash-merged. CI was green on the last head. The PR subscription is ended.
- Last full suite: 1569 passed. `python tools/nocomments.py check` clean. Code index check clean.
- Install commands for Windows were given to the user (from `docs/INSTALL.md`). They were not run on Windows by me.

## Open items
| Item | Owner | Note |
|---|---|---|
| Q0 clause check against licensed AS9100D and AS9102 | User | Blocked. Needs the licensed text. User fills `docs/plans/as9100/Q0-clause-check.md`. Never claim Q0 done. |
| After Q0: set `confirmed` flags in `cnc_shop/data/qms_clauses.json` and fix the FAI layout in `fai.py` | Claude | Only after the user gives the checked clauses. |
| Q100 to Q106 | Blocked | Wait for IA9100 to be published. |
| G30 key ceremony, G32 Windows run | User | Stay with the user. Never share passphrases or private keys. |
| Delete merged branch `as9100-plan` on GitHub | User | Asked, no answer yet. Do not delete without a yes. |
| Read back the two Drive files | Claude | Not checked. See below. |

## Drive files saved
- Progress: `26_1211_as9100-quality-build_progress.md` in Second Brain Inbox (folder 1URLMoW3izk08eWYuIGgEoUqnbrlPSMaZ, file id 1Nvk4_Ese-lL7LvJKhsHYiIg62vV0uaLq).
- Lessons: `26_1211_as9100-quality-build_lessons.md` in From OpenClaw (folder 1qW3JjPi30-0v2iBI4rGO8Iz5sOwVSEJr, file id 1rYXkjfO6sxPa-BJGrA6rjumHeZJHBTWC), 3 lessons.

## Rules to keep (from the project CLAUDE.md and the user)
- Autonomous: no questions. Pick the simplest option and write the assumption in PROGRESS. Ask only for missing credentials, irreversible actions, or a task blocked 3 times.
- No code comments or docstrings. Run `python tools/nocomments.py check` before every commit. Hook: `git config core.hooksPath .githooks`.
- One task at a time. Failing test first. Show test output. No success claim without it. Never skip or delete tests.
- Commit trailers: `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>` and `Claude-Session: https://claude.ai/code/session_01ABKvCq3URXqVPk4QMWmBQx`. Keep model names out of commit and PR text apart from that trailer.
- Final step when all items are done or blocked: full test run, one review pass, code graph, `docs/CODE_INDEX.md`, push, print exactly `ALL_TASKS_COMPLETE`.

## Gotchas
- `tools/code_index.py` lists only git-tracked files. Run `git add -A`, then `python tools/code_index.py`, then `git add -A`, then `python tools/code_index.py check`. Otherwise `tests/test_code_index.py` and CI fail.
- Code graph: `python3 /home/user/DaiDieu/.claude/skills/code-graph/scripts/codegraph.py --root /home/user/cnc-shop build`. `.codegraph/` is not committed.
- Use sync `def` routes, not async, for anything that touches the sqlite conn.
- `tests/test_sec_injection.py` flags SQL-looking f-strings. Use constants plus concatenation and validated table and column names.
- Access matrix tests walk every route. Operators must get 403 outside `/my-machine`.
- Specific `/quality/...` routes must be declared before the generic `/quality/{section}` route.
- Every new module exception must go in the `ERRORS` tuple in `pages_quality.py`, or the page gives 500 instead of 400.
- New section names go in the section list in `tests/test_quality_pages.py` and the e2e `SECTIONS` list.
- Test helper: `from test_quality_pages import login`. Operators need a 4 to 6 digit PIN.
- `jobs.create_job` uses key `revision`. Gauge column is `gauge_code`.
- The user's app opens only the DaiDieu folder. Files in cnc-shop are not visible to them. Use SendUserFile, or save in `/home/user/DaiDieu`.

## Known accepted review findings
- Management review "open now" counts use current status.
- Calibration KPI trend uses current gauge state.
- Validation test counts are typed by the signer.

## Next step
1. Read the PROGRESS file, `git log` (last 10), and `git status` in `/home/user/cnc-shop`.
2. Wait for the user to return Q0 results. If they give them, update `qms_clauses.json` and the FAI layout with tests, then commit and open a draft PR.
3. If the user asks anything else, follow the rules above.
