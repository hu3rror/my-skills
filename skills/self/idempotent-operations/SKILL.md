---
name: idempotent-operations
description: Make scripts, migrations, and state-changing operations safe to rerun. Use when an operation may be retried, interrupted, or run against partially changed state, or when updating files, databases, or infrastructure.
---

# Idempotent Operations

A rerunnable operation computes each step from the current state, not from the assumption that the previous attempt completed.

## Design rules

- Read the current state before writing. Compare it with the desired goal and apply only the difference.
- Derive each step from observable state, not from a remembered intent or a prior run's plan.
- Make generated or temporary artifacts recognizable so stale copies can be identified and replaced. Write to a temporary path in the destination directory, then rename atomically.
- Treat every partial outcome as a possible starting state. If the process crashes between any two steps, rerunning from the start must converge to the same result.
- Prefer idempotent primitives: replace, upsert, create-if-missing, ensure, reconcile. Avoid blind appends and blind increments unless the target stores a natural key or ledger entry that prevents duplicates.
- Make the verification run twice. The second run should report no changes. If it does not, the operation is not idempotent.

## Reconciliation

When the old state cannot be safely overwritten, add a reconciliation step: detect drift, report what differs, and resolve each item deterministically. Do not add a cleanup pass that hides a non-idempotent step; fix the step instead.