---
id: pstack.typescript-best-practices.skill
file: skills/pstack/typescript-best-practices/SKILL.md
upstream:
  source: cursor/plugins
  path: pstack/skills/typescript-best-practices/SKILL.md
verification: diff
summary: >-
  Pi adaptation: Cursor paths field removed, type-system-discipline and boundary-discipline merged inline, principle references removed, bundled patterns reference kept, explicit-only invocation retained, description normalized to a human-facing one-line summary.
---

## Diff

```diff
--- a/pstack/skills/typescript-best-practices/SKILL.md
+++ b/pstack/skills/typescript-best-practices/SKILL.md
@@ -1,13 +1,20 @@
 ---
 name: typescript-best-practices
-description: TypeScript best practices. Use when reading or editing any .ts or .tsx file.
-paths: ["**/*.ts", "**/*.tsx"]
+description: "Guide TypeScript type and boundary design with examples."
 disable-model-invocation: true
 ---
 
 # TypeScript best practices
 
-Apply the **type-system-discipline** principle skill first.
+## Type-system discipline
+
+Encode invariants in types so invalid states cannot be written, then validate raw data once at the system boundary.
+
+## Boundary discipline
+
+Validate, narrow types, and handle errors where data crosses a system boundary (CLI args, config files, external APIs, network). Inside, trust the types: no re-validation and no redundant nil checks. Parse raw data into domain types at the boundary, and keep transport and framework types out of the public surface. Business logic lives in pure functions with no framework dependencies; the shell that calls them is thin.
+
+Two tests: Is this data crossing a boundary right now? If not, the validation is redundant. Can this be a pure function the shell just calls? If yes, extract it.
 
 | Rule | Summary |
 |------|---------|
@@ -22,7 +29,7 @@
 | Type guards | Must verify the claim. A lying guard is worse than `as` because the bug hides behind a name that says it's safe. Name them `isX` or `hasX`. |
 | Exhaustiveness | Inline `const _exhaustive: never = x;` in default arms so the compiler errors when a new variant is added. |
 | `satisfies` over `as` | Validates the value without widening literal types. |
-| Boundary validation | Parse where data crosses in, into a named domain type. `Record<string, unknown>` (however spelled) stops at that parse. Trust types inside. See the **boundary-discipline** principle skill. |
+| Boundary validation | Parse where data crosses in, into a named domain type. `Record<string, unknown>` (however spelled) stops at that parse. Trust types inside. See Boundary discipline above. |
 | Schema-derived types | Reach for `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof` before declaring a new interface. |
 | Object args | Pass objects, not positional, so argument order is self-documenting. Skip on hot paths (per-frame render, tokenizers, parsers). |
 | Real tests | Don't mock what you can run. Prefer the framework's real test primitives with leak/disposable checks, and verify UI in a running build. Mock only what you can't run locally. |
```
