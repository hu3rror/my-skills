---
id: pstack.technical-writing.skill
file: skills/pstack/technical-writing/SKILL.md
upstream:
  source: cursor/plugins
  path: pstack/skills/technical-writing/SKILL.md
verification: diff
summary: >-
  Pi adaptation: unslop reference replaced with de-slop; description normalized to a human-facing one-line summary.
---

## Diff

```diff
--- a/pstack/skills/technical-writing/SKILL.md
+++ b/pstack/skills/technical-writing/SKILL.md
@@ -1,6 +1,6 @@
 ---
 name: technical-writing
-description: "Layered technical-writing standard: Diátaxis structure, Google developer style sentences, STE instruction rules, Global English syntax. Use for /technical-writing or when writing or reviewing docs, RFCs, readmes, PR descriptions, or commit messages."
+description: "Write and review technical prose with a layered style standard."
 disable-model-invocation: true
 ---
 
@@ -64,7 +64,7 @@
 
 ## Voice and repo specifics
 
-- Apply the **unslop** skill to every doc this skill touches. That skill owns the slop-pattern catalog: AI vocabulary, filler, hedging, formatting tells.
+- Apply the **de-slop** skill to every doc this skill touches. That skill owns the slop-pattern catalog: AI vocabulary, filler, hedging, formatting tells.
 - PR descriptions and commit messages are writing too. Every layer except Diátaxis applies to them. A PR body is a briefing that a reviewer can read in under a minute. Do not paste swarm logs, SHA lists, or metric tables. Link them.
 - Product UI strings are not documentation. Use your product's copy guidelines for those.
 - Indent code snippets with tabs. Write real paths. Make every count or tree claim true at the commit that lands it, and include the command that regenerates it.
```
