---
id: codebase-design.merged-principles
file: skills/mattpocock/engineering/codebase-design/SKILL.md
upstream:
  source: mattpocock/skills
  path: skills/engineering/codebase-design/SKILL.md
verification: diff
summary: >-
  Merged pre-code thinking rules (architect, foundational-thinking, model-the-domain, redesign-from-first-principles, subtract-before-you-add) and traceability/reader-load rules (laziness-protocol, minimize-reader-load) into the skill; two sections added before Relationships.
after: codebase-design.trimmed-description
---

## Why

Adopt the curated pstack principles by merging them into the existing skill that owns the topic instead of shipping standalone principle skills.

## Diff

```diff
--- a/skills/engineering/codebase-design/SKILL.md
+++ b/skills/engineering/codebase-design/SKILL.md
@@ -94,6 +94,19 @@
 
 3. **Small surface area.** Fewer methods = fewer tests needed. Fewer params = simpler test setup.
 
+## Thinking before code
+
+Before writing code, trace every system the change touches, then sketch two different shapes for it (types, signatures, module boundaries) and pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. Redesign instead of patching if workarounds repeat. For a large or contested design, follow [DESIGN-IT-TWICE.md](DESIGN-IT-TWICE.md) rather than sketching alone.
+
+- **Get the data shape right before logic.** Define core types early, trace every access pattern, and choose structures that match the dominant paths. DRY the structure, not every line. Before sharing state between actors, ask what happens if another actor modifies it concurrently; if the answer is not "nothing", isolate. Scaffold first: remove dead code, then put CI, tests, and shared types before features. Keep commits small and single-purpose.
+- **Model the domain in data.** Encode the domain in a data structure instead of scattering it across conditionals: a state machine instead of scattered booleans or phase checks, a typed model instead of loose parameters, a map, registry, or discriminated union instead of branching spread across files, a reducer instead of ad hoc mutations, and an index, queue, or normalized collection where the access pattern calls for it. Keep boring code when the shape is clear, local, and unlikely to grow, and distrust an abstraction that adds indirection without removing branches or invalid states. The sign that you skipped this is a feature that grows an if/else chain by one more branch, or a second boolean that must stay in sync with the first.
+- **Redesign from first principles.** When integrating a change, don't bolt it onto the existing design. Read all affected files, ask "if we were writing this from scratch with this new requirement, what would we build?", propagate the change through every reference (types, docs, examples, rationale sections), then deliver the redesign incrementally.
+- **Subtract before you add.** Remove complexity first, then build: sequence removal before construction, cut before you polish, design for observed usage not speculative edge cases, and add no speculative validators, parsers, or guards beyond what the spec demands. Simplify prompts by removing redundant instructions and excessive templates, and delete a reference with no novel content rather than leaving a stub. Leave the design slightly simpler and more capable behind the same or smaller surface than you found it.
+
+## Keeping it easy to trace
+
+- **Consolidate decisions and minimize the diff.** Do not repeat the same choice in several places; put it behind one source of truth and pass the result as a simple flag. Make the smallest change that solves the problem; fewer lines beat "elegant" boilerplate.
+- **Minimize reader load.** Collapse layers that only forward: wrappers with one caller, adapters with no second implementation, pass-through methods. Shrink state scope: returns over mutations, locals over fields, fields over module state, module state over globals; derive instead of sync. Name an invariant once at the boundary, not in every consumer. The test: can a new reader answer "where does X come from?" and "what can change X?" in under 30 seconds? If not, cut layers or cut state.
 ## Relationships
 
 - A **Module** has exactly one **Interface** (the surface it presents to callers and tests).
```
