---
id: tdd.merged-principles
file: skills/mattpocock/engineering/tdd/SKILL.md
upstream:
  source: mattpocock/skills
  path: skills/engineering/tdd/SKILL.md
verification: diff
summary: >-
  Merged test-behavior-not-implementation into the good-test section: two imagined edits, behavior-vs-internals checks, and concrete-input/error-type rules.
after: tdd.load-codebase-design
---

## Why

Adopt the curated pstack principles by merging them into the existing skill that owns the topic instead of shipping standalone principle skills.

## Diff

```diff
--- a/skills/engineering/tdd/SKILL.md
+++ b/skills/engineering/tdd/SKILL.md
@@ -15,6 +15,13 @@
 
 See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for mocking guidelines.
 
+Judge each test against two imagined edits:
+
+- **Break the behavior** (a wrong value, a skipped or doubled effect). If the test still passes, it proves nothing. The usual causes are a loose assertion, an expected value computed by the code under test, and an assertion on data the test built itself.
+- **Change the internals** and keep every observable result. If the test fails, it is pinned to the implementation.
+
+Keep a test that catches the first edit and survives the second. Rewrite or delete the rest. Drive the code through its public interface with a concrete input, and derive the expected value from the requirement. What an external service receives is behavior; a call to an internal helper is not. Pair "this never happens" with a case where it does happen. Assert the error type that callers branch on, not the message.
+
 ## Seams: where tests go
 
 A **seam** is the public boundary you test at: the interface where you observe behavior without reaching inside. Tests live at seams, never against internals.
```
