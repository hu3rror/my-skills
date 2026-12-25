---
name: no-prose
description: "Replace enforceable agent-facing prose with code, types, lints, and tests."
disable-model-invocation: true
---

# No prose

Audit unstructured agent-facing text in scope, replace enforceable rules with executable code, types, lints, or tests, and keep only prose that checks cannot enforce. Scope defaults to the repository root, or to the directories and files the caller names.

## 1. Inventory and classify

List every unstructured agent-facing file in scope, including `AGENTS.md`, `CLAUDE.md`, `.agents/skills/**`, project instruction files, and architecture or spec docs. Classify each individual claim, not just whole files, into restates code or types, mechanically enforceable, or irreducible judgment call.

## 2. Enforce first and delete dead prose

1. Delete claims that restate code, types, package scripts, or rules an existing linter or compiler check already enforces.
2. Convert remaining mechanically enforceable claims in scope into types, typed APIs, lints whose error messages name the replacement, or tests. Verify each new check fails on a real violation, then delete the replaced prose completely. Never leave duplicate prose beside the check.
3. Never delete an operational, runtime, or security rule based on a speculative sketch for code you did not inspect or edit. Keep operational, risk, and policy guardrails until real enforcing code exists and passes verification.
4. Shrink always-on root files such as `AGENTS.md` and `CLAUDE.md` to concise survivors that checks cannot catch. Keep task-specific judgment calls in on-demand skills or path-scoped rules instead of moving them into always-on root files.

## 3. Stop conditions

Stop and reply concisely when zero prose survives step 2, or when reviewing a single short file whose only survivors are concise unencodable operational or policy guardrails. When the caller asked for an audit and you pruned files across multiple docs, close with a brief next-step pointer for the surviving prose instead of padding the reply with an unrun plan. Do not add prose to fill space, and do not claim a check passed unless you ran it.

## 4. Report

List the changed files, the claims deleted, the checks added with the real failing-before and passing-after evidence, and the surviving prose that needs judgment.
