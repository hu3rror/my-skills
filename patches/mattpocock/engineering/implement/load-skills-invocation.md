---
id: implement.load-skills-invocation
file: skills/mattpocock/engineering/implement/SKILL.md
upstream:
  source: mattpocock/skills
  path: skills/engineering/implement/SKILL.md
verification: diff
summary: >-
  Invocation wording rewritten in 2 places: Skill tool -> load the skill by reading its SKILL.md (tdd, code-review); 2 lines replaced.
---

## Why

pi has no Skill tool; cross-skill invocation means loading each skill by reading its SKILL.md and following it.

## Diff

```diff
--- a/skills/engineering/implement/SKILL.md
+++ b/skills/engineering/implement/SKILL.md
@@ -8,10 +8,10 @@ Implement the work described by the user in the spec or tickets.
 
 If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.
 
-Call the Skill tool with "tdd" where possible, at pre-agreed seams.
+Load the "tdd" skill (read its SKILL.md) where possible, at pre-agreed seams.
 
 Run typechecking regularly, single test files regularly, and the full test suite once at the end.
 
 Once done, commit your work to the current branch.
 
-Then call the Skill tool with "code-review" to review the work. Commit any fixes on top.
+Then load the "code-review" skill (read its SKILL.md) to review the work. Commit any fixes on top.
```
