# Product development plan

Each round completes one feature or repair. Future items are planned, not implemented claims.

## Current round

fix-eval-nonzero-exit-false-trigger

## Roadmap

### fix-skill-creator-parallel-eval — Isolate eval queries per temporary project to avoid cross-matching

Status: done

Acceptance:
- Each query command file is isolated in its own temporary directory
- Parallel runs do not interfere; each claude -p invocation sees only its own command

Implementation: `skill-creator/scripts/run_eval.py`

Tests: `python -m py_compile skill-creator/scripts/run_eval.py`

### fix-eval-nonzero-exit-false-trigger — Treat non-zero claude exit codes as not-triggered

Status: done

Acceptance:
- A query whose runner exits non-zero is reported as not triggered even if stdout contains the marker
- Zero-exit runs with the marker still count as triggered

Implementation: `skill-creator/scripts/run_eval.py`

Tests: `skill-creator/tests/test_run_eval.py`

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
