---
id: pstack.correct.skill
file: skills/pstack/correct/SKILL.md
upstream:
  source: cursor/plugins
  path: pstack/skills/correct/SKILL.md
verification: diff
summary: >-
  Pi adaptation: encode-lessons-in-structure merged inline; description normalized to a human-facing one-line summary.
---

## Diff

```diff
--- a/pstack/skills/correct/SKILL.md
+++ b/pstack/skills/correct/SKILL.md
@@ -1,6 +1,6 @@
 ---
 name: correct
-description: "Find the mistakes agents keep repeating in this repo and make each one impossible. Try architecture first, then types, then a lint whose error names the fix, then a test, and write docs last. Prove each check fails on a real past mistake. Repeat this each time the operator corrects you. Use for /correct."
+description: "Turn repeated agent mistakes in this repo into enforceable structure."
 disable-model-invocation: true
 ---
 
@@ -10,6 +10,8 @@
 
 Assume every contributor is an agent that sees only the files it opened, copies the nearest example, and takes the shortest path that compiles. Design the repo so a change that looks right from one file is right for the whole repo.
 
+If you catch yourself writing the same instruction a second time, or notice a recurring correction, encode the rule as a lint, metadata flag, runtime check, or script instead of adding more text. If the lesson needs judgment and cannot be encoded, make the instruction more prominent and add an example of the failure mode. If the fix is structural, use only the structural fix; the instruction is the symptom.
+
 ## Find the mistake classes
 
 First, read recent commits, reverts, review comments, agent instruction files, and comments that explain workarounds. Group the mistakes into classes. A class counts once it has happened twice.
```
