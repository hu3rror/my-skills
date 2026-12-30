---
id: implement-spec.verify-findings
file: skills/mattpocock/engineering/implement-spec/SKILL.md
upstream:
  source: mattpocock/skills
  path: skills/engineering/implement-spec/SKILL.md
verification: diff
after: implement-spec.load-skills-invocation
summary: >-
  After code-review, require loading verify-findings and applying only its
  auto-fix verdicts in a single fresh implementer subagent, then present the
  decision table and stop for needs-user or unverified findings instead of
  fixing all review issues.
---

## Why

The integration branch must not apply every code-review finding directly. Verifying findings first separates confirmed defects from judgement calls, false positives, scope creep, and product decisions that belong to the user.

## Diff

```diff
--- a/skills/engineering/implement-spec/SKILL.md
+++ b/skills/engineering/implement-spec/SKILL.md
@@ -37,3 +37,3 @@
 
-7. Once all tickets are complete, load the `code-review` skill (read its SKILL.md) on the integration branch. Fix all issues raised by the code review in a single fresh **implementer subagent**.
+7. Once all tickets are complete, load the `code-review` skill (read its SKILL.md) on the integration branch. Then load the `verify-findings` skill (read its SKILL.md) and hand it the report, the review fixed point, the spec, and the task graph titles. Apply only its auto-fix verdicts in a single fresh **implementer subagent**, then present its decision table. Stop for its needs-user or unverified findings before any further fix.
 
```
