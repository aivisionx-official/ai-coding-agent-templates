# Worker Report Contract

Write to the exact `report_path` named in your task packet. The coordinator re-opens every listed file and re-verifies SHA-256 hashes and command exit codes; `STATUS: done` without the files on disk is invalid.

```markdown
# file: logs/handoff/JOB-20261204-018-builder-report.md
WORKSPACE: /repo/orders-api
STATUS: done | partial | blocked
JOB_ID: JOB-20261204-018
ROLE: builder-backend
MODEL: <exact model identifier read from runtime>
COMPLETED_UTC: 2026-12-04T13:09:40Z

## Evidence
- `python -m pytest tests/api/test_refunds.py -q` -> exit `0` (`9 passed in 1.42s`) [confirmed]
- `python -m mypy src` -> exit `0` (`Success: no issues found in 18 source files`) [confirmed]
- `python -m ruff check src tests` -> exit `0` (`All checks passed`) [confirmed]

## Changed Files
| Path | Action | Lines | SHA-256 |
|---|---|---|---|
| `src/api/refunds.py` | created | 88 | `e3b0c44298fc1c14...` |
| `src/services/refunds.py` | created | 134 | `9f86d081884c7d65...` |
| `tests/api/test_refunds.py` | created | 162 | `3a7bd3e2360a3d29...` |

## Blockers / Open Questions
- `Q-024`: Odd-cent partial tax rounding isolated in `calc_refund_tax()`; blocks Tier 3 production release until human selects Option A or B.

## Usage Note
- Completed in 19m (budget 25m); 14 tool calls; zero external network requests.

## What I Did Not Verify
- Live staging gateway sandbox call (tests stub `GatewayClient` per `07-scoped-rule-tests.md`).
- Load concurrency beyond single-process savepoint tests.

## Next Action
- Dispatch read-only Verifier (`19-role-brief-verifier.md`) for Round 1 QC on `JOB-20261204-018`.
```
