---
id: diagnosing-bugs.merged-principles
file: skills/mattpocock/engineering/diagnosing-bugs/SKILL.md
upstream:
  source: mattpocock/skills
  path: skills/engineering/diagnosing-bugs/SKILL.md
verification: diff
summary: >-
  Merged attack-the-premise into Phase 3 and fix-root-causes into Phase 5; two subsections added.
---

## Why

Adopt the curated pstack principles by merging them into the existing skill that owns the topic instead of shipping standalone principle skills.

## Diff

```diff
--- a/skills/engineering/diagnosing-bugs/SKILL.md
+++ b/skills/engineering/diagnosing-bugs/SKILL.md
@@ -99,6 +99,10 @@
 
 **Show the ranked list to the user before testing.** They often have domain knowledge that re-ranks instantly ("we just deployed a change to #3"), or know hypotheses they've already ruled out. Cheap checkpoint, big time saver. Don't block on it; proceed with your ranking if the user is AFK.
 
+### Attack the premise
+
+When two or more fixes that share one premise have failed the same gate, suspect the premise, not the fixes. Write the premise down: the one sentence every failed fix assumed. Test it before the next fix by making an observation that would come out differently if the premise were false, and look at how the failures are distributed, not only at how large they are. If the evidence contradicts the premise, look for what the failures share that it did not predict. If one part always lands on the losing side, change what puts it there instead of adding a mechanism that cleans up after it. Do not start the next fix before the premise is written down and tested.
+
 ## Phase 4: Instrument
 
 Each probe must map to a specific prediction from Phase 3. **Change one variable at a time.**
@@ -129,6 +133,10 @@
 4. Watch it pass.
 5. Re-run the Phase 1 feedback loop against the original (un-minimised) scenario.
 
+### Fix the root cause
+
+Fix the fault, not the place where it surfaced. The root cause is the first place the system did something it should not do, or failed to handle a state it should handle. Ask whether the state that triggered the symptom is legitimate: if it is, handle it where the code broke; if it should never exist, a check there hides the bug, so find what produced it. Guards, retries, swallowed errors, clamped values, and discarded state are the usual ways to hide a bug. Fix the pattern, not the instance: find every place with the same fault. If the deciding fact took a deep dig, propose the cheap, always-on signal that would have shown it at first look.
+
 ## Phase 6: Cleanup
 
 Required before declaring done:
```
