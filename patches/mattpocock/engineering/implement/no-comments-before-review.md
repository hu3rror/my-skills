---
id: implement.no-comments-before-review
file: skills/mattpocock/engineering/implement/SKILL.md
upstream:
  source: mattpocock/skills
  path: skills/engineering/implement/SKILL.md
verification: diff
after: implement.scope-sibling-tickets
summary: >-
  Load the no-comments skill before code-review so the comment audit runs on
  the working tree and the review judges the audited result. The full test
  suite has already run at this point; no-comments reruns the tests its fixes
  touch (its step 6), then code-review reviews the commits made in this session.
---

## Why

Without a load pointer the no-comments audit never runs as a gate. Code-review
comes second so the review sees the audited tree, not the pre-audit one; the
comment audit and the code review stay separate passes with separate concerns.
## Diff

```diff
--- a/skills/engineering/implement/SKILL.md
+++ b/skills/engineering/implement/SKILL.md
@@ -15,4 +15,4 @@
 
 Once done, commit your work to the current branch.
 
-Then load the "code-review" skill (read its SKILL.md) to review all commits made in this session. Commit any fixes on top.
+Then load the "no-comments" skill (read its SKILL.md), then load the "code-review" skill (read its SKILL.md) to review all commits made in this session. Commit any fixes on top.
```