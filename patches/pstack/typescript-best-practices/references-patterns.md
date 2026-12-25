---
id: pstack.typescript-best-practices.references-patterns
file: skills/pstack/typescript-best-practices/references/patterns.md
upstream:
  source: cursor/plugins
  path: pstack/skills/typescript-best-practices/references/patterns.md
verification: diff
summary: >-
  Pi adaptation for `references/patterns.md`: Cursor paths field removed, type-system-discipline and boundary-discipline merged inline, principle references removed, bundled patterns reference kept, explicit-only invocation retained.
---

## Diff

```diff
--- a/pstack/skills/typescript-best-practices/references/patterns.md
+++ b/pstack/skills/typescript-best-practices/references/patterns.md
@@ -1,6 +1,6 @@
 # TypeScript patterns
 
-Code examples for each rule in `SKILL.md`. The underlying principles are language-agnostic. See the **type-system-discipline** and **boundary-discipline** principle skills.
+Code examples for each rule in [SKILL.md](../SKILL.md). The underlying principles are language-agnostic; the rules and boundary checks live in SKILL.md.
 
 ## Branded types
 
@@ -273,7 +273,7 @@
 
 ## Boundary validation
 
-Validate once where data crosses in. Trust types inside. See the **boundary-discipline** principle skill.
+Validate once where data crosses in. Trust types inside. See Boundary discipline in [SKILL.md](../SKILL.md).
 
 - **Wire formats** (proto, JSON-RPC): parse with `ignoreUnknownFields` so forward-compatible changes don't break old clients.
 - **Persisted JSON:** versioned blob with a try/catch around the parse.
```
