---
id: pstack.interrogate.skill
file: skills/pstack/interrogate/SKILL.md
upstream:
  source: cursor/plugins
  path: pstack/skills/interrogate/SKILL.md
verification: diff
summary: >-
  Pi adaptation: arena phases inlined for four parallel pi subagents with manual worktrees/output dirs and parent-inherited models; arena, setup-pstack, and generalPurpose references removed; verification reruns each finding command; description normalized to a human-facing one-line summary.
---

## Diff

```diff
--- a/pstack/skills/interrogate/SKILL.md
+++ b/pstack/skills/interrogate/SKILL.md
@@ -1,6 +1,6 @@
 ---
 name: interrogate
-description: "Use for \"interrogate\", \"adversarial review\", \"multi-model review\", \"challenge this\", \"stress test this code\", \"find blind spots\", or \"tear this apart\". Adversaries try to break a change or design, and only findings proven by a run survive."
+description: "Run an adversarial review where only findings proven by execution survive."
 disable-model-invocation: true
 ---
 
@@ -14,15 +14,20 @@
 
 ## Fan out
 
-Run Phase A steps 3 and 4 and Phase B of the **arena** skill, with four changes. Read the `interrogate reviewers` line in place of `arena runners`. Copy the scope's uncommitted changes into each worktree. Spawn each adversary as `generalPurpose`. In place of the arena task and rationale, give each adversary the scope, the intent, and this brief:
+Every adversary gets the same scope and intent, so the brief is the contract:
 
-> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.
+1. State the artifact or design under review.
+2. Derive a rubric of 3-6 concrete, gradeable criteria for what success looks like on this task. Keep the rubric for verification; adversaries see the scope, intent, and brief, not the rubric.
+3. Give each adversary its own output location: its own manual git worktree where practical, otherwise a directory under `/tmp/interrogate-<slug>/adversary-<n>/`. Copy the scope's uncommitted changes into each worktree before spawning.
+4. Spawn four adversaries as parallel pi subagents in one batch, using the parent-inherited model unless an explicit override is configured. If a subagent overrides a model, note that the model override behavior is runtime-dependent. Give each adversary the scope, the intent, its output path, and this brief:
 
-## Verify
+> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree or output directory. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Also give a short rationale naming the alternatives you considered and rejected. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.
+
+If an adversary produces no output, continue with the rest and note the dropout.
 
-Verify each finding per arena Phase F by rerunning its command. Keep a finding when the output shows the failure and the failure breaks the intent. Drop the rest. Merge findings that share a root cause.
+## Verify
 
-Skip arena Phases C, D, and E. Adversaries find different failures, so the verdict keeps every verified finding, not one adversary's list.
+Verify each finding by rerunning its command in the matching worktree or output directory against the real code. Keep a finding only when the rerun output shows the failure and the failure breaks the intent. Drop the rest. Merge findings that share a root cause. Style, naming, structure, and risks that need a future change to matter are not findings.
 
 ## Output
 
```
