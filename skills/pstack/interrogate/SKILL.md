---
name: interrogate
description: "Run an adversarial review where only findings proven by execution survive."
disable-model-invocation: true
---

# Interrogate

Adversaries try to break a change or a design. A finding survives only when a run proves it. Report the findings. Do not apply fixes.

## Frame

The scope is what the user names. Otherwise it is the branch diff from its merge base with the base branch, through the working tree. State the intent with the **in-your-own-words** skill, from the user's message, the commits, and the PR description. Ask the user when the intent is unclear.

## Fan out

Every adversary gets the same scope and intent, so the brief is the contract:

1. State the artifact or design under review.
2. Derive a rubric of 3-6 concrete, gradeable criteria for what success looks like on this task. Keep the rubric for verification; adversaries see the scope, intent, and brief, not the rubric.
3. Give each adversary its own output location: its own manual git worktree where practical, otherwise a directory under `/tmp/interrogate-<slug>/adversary-<n>/`. Copy the scope's uncommitted changes into each worktree before spawning.
4. Spawn four adversaries as parallel pi subagents in one batch, using the parent-inherited model unless an explicit override is configured. If a subagent overrides a model, note that the model override behavior is runtime-dependent. Give each adversary the scope, the intent, its output path, and this brief:

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree or output directory. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Also give a short rationale naming the alternatives you considered and rejected. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

If an adversary produces no output, continue with the rest and note the dropout.

## Verify

Verify each finding by rerunning its command in the matching worktree or output directory against the real code. Keep a finding only when the rerun output shows the failure and the failure breaks the intent. Drop the rest. Merge findings that share a root cause. Style, naming, structure, and risks that need a future change to matter are not findings.

## Output

- **Intent**: the restatement.
- **Findings**: for each verified finding, the command, its output, how it breaks the intent, and the adversaries that found it. Say "no verified findings" when none survive.
- **Dropped**: for each adversary, the count of dropped findings and why.
