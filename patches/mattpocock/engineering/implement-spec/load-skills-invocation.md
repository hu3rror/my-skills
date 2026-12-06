---
id: implement-spec.load-skills-invocation
file: skills/mattpocock/engineering/implement-spec/SKILL.md
upstream:
  source: mattpocock/skills
  path: skills/engineering/implement-spec/SKILL.md
verification: diff
summary: >-
  Invocation wording rewritten in steps 4 and 7: Skill tool -> load the skill by reading its SKILL.md (tdd, code-review); 2 lines replaced.
origin: "PATCHES.md A-class row #21"
---

## Why

pi has no Skill tool; sub-agent instructions must use the load-by-reading mechanism this runtime documents.

## Diff

```diff
--- a/skills/engineering/implement-spec/SKILL.md
+++ b/skills/engineering/implement-spec/SKILL.md
@@ -28,14 +28,14 @@ Communication to and from subagents should be sparse. Communicate primarily thro
 
 4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. Each implementer subagent:
    - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
-   - calls the Skill tool with `tdd` to build the ticket;
+   - loads the `tdd` skill (reads its SKILL.md) to build the ticket;
    - merges the integration branch tip into its own branch before reporting done
 
 5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**.
 
 6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.
 
-7. Once all tickets are complete, call the Skill tool with `code-review` on the integration branch. Fix all issues raised by the code review in a single fresh **implementer subagent**.
+7. Once all tickets are complete, load the `code-review` skill (read its SKILL.md) on the integration branch. Fix all issues raised by the code review in a single fresh **implementer subagent**.
 
 8. If a draft PR exists, rewrite its body (keeping the closing references), comment the code review's reports on it and mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch.
 
```
