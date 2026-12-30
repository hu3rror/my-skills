---
id: implement.verify-findings
file: skills/mattpocock/engineering/implement/SKILL.md
upstream:
  source: mattpocock/skills
  path: skills/engineering/implement/SKILL.md
verification: diff
after: implement.no-comments-before-review
summary: >-
  Require loading verify-findings after code-review and before fixing findings:
  apply only its auto-fix verdicts, present the decision table, and stop for
  needs-user or unverified findings instead of committing fixes for every review issue.
---

## Why

Code-review reports contain unverified claims, false positives, scope creep, and product choices. Fixing all issues directly applies bad changes and misses decisions the user must own; routing the report through verify-findings filters it first.

## Diff

```diff
--- a/skills/engineering/implement/SKILL.md
+++ b/skills/engineering/implement/SKILL.md
@@ -15,4 +15,6 @@ Run typechecking regularly, single test files regularly, and the full test suite
 
 Once done, commit your work to the current branch.
 
-Then load the "no-comments" skill (read its SKILL.md), then load the "code-review" skill (read its SKILL.md) to review all commits made in this session. Commit any fixes on top.
+Then load the "no-comments" skill (read its SKILL.md), then load the "code-review" skill (read its SKILL.md) to review all commits made in this session.
+
+Then load the "verify-findings" skill (read its SKILL.md) and hand it the code-review report, the review fixed point, this ticket's spec, and the task graph titles. Apply only its auto-fix verdicts, commit them on top, and present its decision table. Stop for its needs-user or unverified findings before any further fix.
```
