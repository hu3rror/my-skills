---
id: pstack.sharpen.output-format
file: skills/pstack/sharpen/SKILL.md
upstream:
  source: cursor/plugins
  path: pstack/skills/sharpen/SKILL.md
verification: diff
summary: >-
  Final instruction: the rewritten prompt is output in one fenced code block, ready to copy. The bare skill left the format to the model, which defaulted to a blockquote that is awkward to copy.
---

## Diff

```diff
--- a/pstack/skills/sharpen/SKILL.md
+++ b/pstack/skills/sharpen/SKILL.md
@@ -14,3 +14,5 @@
 Then rewrite my prompt to ask for exactly that.
 
 Have the rewritten prompt ask the agent to prototype any choice an experiment can settle and recommend an option based on what it observed. Leave product or preference choices that no experiment can settle for me to make.
+
+Put the rewritten prompt in one fenced code block, ready to copy.
```