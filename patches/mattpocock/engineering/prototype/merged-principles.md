---
id: prototype.merged-principles
file: skills/mattpocock/engineering/prototype/SKILL.md
upstream:
  source: mattpocock/skills
  path: skills/engineering/prototype/SKILL.md
verification: diff
summary: >-
  Merged exhaust-the-design-space and experience-first into a Design decisions section.
---

## Why

Adopt the curated pstack principles by merging them into the existing skill that owns the topic instead of shipping standalone principle skills.

## Diff

```diff
--- a/skills/engineering/prototype/SKILL.md
+++ b/skills/engineering/prototype/SKILL.md
@@ -24,3 +24,9 @@
 4. **Skip the polish.** No tests, no error handling beyond what makes the prototype _runnable_, no abstractions. The point is to learn something fast.
 5. **Surface the state.** After every action (logic) or on every variant switch (UI), print or render the full relevant state so the user can see what changed.
 6. **Capture it when done.** Fold any validated decision into the real code, then capture the prototype itself as a **primary source**: commit it to a throwaway branch, out of main, and leave a context pointer to that branch on the implementation issue. Capture the answer too (the verdict and the question it settled) in the issue or a commit. The main branch keeps only the validated decision.
+
+## Design decisions
+
+- **Exhaust the design space.** When facing a novel UI interaction or architectural decision with no precedent in the codebase, build 2-3 competing prototypes and compare them side by side before committing. This also applies to product design decisions where user experience depends on feel, not logic.
+- **Experience first.** When implementation convenience conflicts with user delight, choose delight. Every feature, control, and option must be justified; ship less and better: a polished experience with three features beats a rough one with ten. Prototype before committing because design decisions are cheaper in throwaway code than production code. Get the details right: transitions, alignment, spacing, feedback, and error states. Tighten the core loop so every feature serves the central workflow or gets out of the way.
+- The user is whoever consumes the work. For a UI that is the end user. For a library or an internal API it is the colleague who imports it. The engineer who maintains the code next is a user too. Weigh their experience the same way, and explain impact from their perspective. Foundations serve the experience; sequence work so foundations land first, then aim at this target.
```
