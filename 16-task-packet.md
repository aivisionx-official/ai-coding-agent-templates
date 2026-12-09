# Task Packet and Seven-Part Order Contract

> Worker rule: **refuse and return `STATUS: blocked` immediately** if `workspace_root`, `job_id`, `role`, or `report_path` is missing, or if your active workspace does not match `workspace_root`.

## Packet Header (Machine-Checkable)
- `job_id`: `JOB-20261204-018`
- `workspace_root`: `/repo/orders-api`
- `branch`: `feat/job-018-partial-refunds`
- `role`: `builder-backend`
- `required_model`: `reasoning-tier-high`
- `timebox_minutes`: `25`
- `report_path`: `logs/handoff/JOB-20261204-018-builder-report.md`

## Seven-Part Work Order
1. **Re-read brief & rules:** Read `AGENTS.md`, `18-role-brief-builder.md`, and `05-scoped-rule-api.md` before running edits.
2. **Goal (two lines max):** Implement idempotent `POST /v1/refunds` supporting partial line-item refunds in minor currency units, plus unit and DB savepoint tests.
3. **Approved inputs & exclusions:**
   - `src/services/orders.py` (`sha256: 8f14e45f...`)
   - `reference/gateway-webhook-v2.schema.json` (`sha256: a94f18c2...` — read-only)
   - **Ruled out / off-limits:** Do not modify `migrations/` (`0001`–`0028`), `.env*`, or `src/api/orders.py` checkout routes; add zero external dependencies (`RULE-012`).
4. **Target structure & acceptance criteria:**
   - Create `src/api/refunds.py`, `src/services/refunds.py`, and `tests/api/test_refunds.py`.
   - Require `Idempotency-Key` header (`16`–`128` chars) and return `application/problem+json` on `400/404/409/422`.
5. **Human-specified direction:** Use integer minor units (`DEC-011`). Leave odd-cent multi-item tax splitting isolated in `calc_refund_tax()` pending `Q-024`.
6. **Mandatory verification checks (paste exact exit codes in report):**
   - `python -m pytest tests/api/test_refunds.py -q`
   - `python -m mypy src`
   - `python -m ruff check src tests`
7. **Handoff & time box:** Write completion report to `report_path` within `25` minutes. At the time limit, save clean progress, update `NEXT.md`, and report `STATUS: partial` with remaining items. Ask now before editing if any boundary is ambiguous.
