---
name: build-the-lever
description: Replace repeated manual work with a small rerunnable tool. Use when the same edit, check, or migration will be performed more than once or must be repeated across many targets.
---

# Build the Lever

Doing the same thing twice by hand is a signal to build a tool. The lever is a script, codemod, generator, check, or one-off CLI that makes the next repetition cheap and consistent.

## Approach

1. Do the first unit by hand or on one target. That proves the change is understood and gives a reference output.
2. Turn the lesson into a small deterministic tool. Prefer a script over a long prompt, and fan-out over a clever agent loop when the work is mechanical.
3. Rerun the tool on the reference target and compare against the hand-built result. Do not trust the tool until it reproduces the known result.
4. Run it across the remaining targets. Keep the tool's recipe and fence in the diff or a delegated read-only skill so another person can rerun it.
5. Stop at the smallest script that does the job. Do not build a framework, plugin system, or configuration layer for a one-time task. Commit the tool when it will outlive the session or when the diff is the only durable record of the operation.

## Delegation

When a subagent performs the work, give it the recipe and the prohibited changes explicitly. Keep its scope narrow and read-only where possible. The tool or codemod that remains in the diff is the artifact; do not rely on prose describing what was done.