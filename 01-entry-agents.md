# AGENTS.md — Repository Entry Instructions (orders-api example)
<!-- Budget: keep under 120 lines (~3,500 tokens). Last audited: 2026-12-04 -->

## 1. Workspace Boundary
This repository is `orders-api` (REST checkout, invoicing, and webhook worker). Operate strictly inside this repository root. Never read or write parent directories, sibling projects, `.env*` files, `credentials/`, `~/.ssh/`, cloud CLI credential folders, or browser profile directories.

## 2. Read-Next Chain (Open Only When Needed)
- Always active: this file (`AGENTS.md`) -> `docs/agent/03-precedence-ladder.md` -> `docs/agent/04-standing-rules.md`.
- Resuming work: read `logs/jobs/active-job.json` and `NEXT.md` before proposing edits.
- Touching `src/api/**`: read scoped rules for API routes (`05-scoped-rule-api.md`).
- Touching `migrations/**`: read scoped rules for database migrations (`06-scoped-rule-db-migrations.md`).
- Touching `tests/**`: read scoped rules for deterministic tests (`07-scoped-rule-tests.md`).
- Releasing or deploying: open `docs/agent/21-action-tiers-and-gates.md` only when a release gate fires.

## 3. Session Rules
1. Check live repository state (`git status --short`, active branch, test status) rather than trusting earlier chat turns.
2. Read the canonical UTC timestamp via `python -c "from datetime import datetime,timezone;print(datetime.now(timezone.utc).isoformat())"`.
3. Keep `NEXT.md` updated at the end of every milestone before `/clear` or ending a session.
4. Decide routine reversible code details yourself and state the choice in one line; pause and ask with lettered options for Tier 3+ actions.

## 4. Folder Map (Non-Obvious Constraints Only)
- `src/api/` — HTTP handlers; never call external payment endpoints directly from handlers (use `src/gateways/`).
- `migrations/` — numbered forward/rollback SQL pairs; committed migrations are immutable (`RULE-004`).
- `reference/` — read-only vendor webhook schemas; never edit in place.
- `logs/handoff/` — shared task packets, worker reports, and file leases.

## 5. Stage Table
| Stage | Owner Role | Input Required | Gate to Pass |
|---|---|---|---|
| Explore & Plan | Coordinator / Lead | Problem + live repo check | Scoped file list + test plan |
| Build | Builder | Task packet (`16-task-packet.md`) | `pytest` + `ruff` + `mypy` exit 0 |
| Verify | Read-only Verifier | Diff + `23-qc-rubric` | Hash-bound `PASS` (max 2 rounds) |
| Release | Coordinator + Human | `PASS` hash + dry-run diff | Human approval + reservation key |

## 6. Five Most Easily Broken Laws
- **RULE-001:** Never read, print, grep, archive, or commit `.env*`, keys, tokens, or connection strings.
- **RULE-003:** Never claim `done` without running the verification commands below and pasting exit codes.
- **RULE-004:** Never edit an already-merged migration file; create a new numbered migration instead.
- **RULE-007:** Never approve your own build artifact; verification runs in a separate read-only session.
- **RULE-011:** Never delete user or build files with `rm -rf`; move superseded files to `archive/superseded/` with SHA-256 verification.

## 7. Canonical Commands
- Unit and integration tests: `python -m pytest -q`
- Type check: `python -m mypy src`
- Lint and format check: `python -m ruff check src tests`
- Pre-check gate: `python scripts/precheck.py`
- Resume summary: `python scripts/session_brief.py`
