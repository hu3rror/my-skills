---
id: grilling.question-tool
file: skills/mattpocock/productivity/grilling/SKILL.md
upstream:
  source: mattpocock/skills
  path: skills/productivity/grilling/SKILL.md
verification: diff
summary: >-
  Adds one paragraph before the round template: when the runtime offers an interactive question
  tool (for example ask_user_question), every choice question is asked through it — one tool
  question per ❓, the title and context in the question text, each named alternative an option
  whose description gives its cost or what it enables, and the recommended alternative first with
  (Recommended) in its label. Open questions, single-recommendation questions, and alternatives
  beyond the tool's option limit stay in the text round, and a round can mix both; a round with
  more questions than one tool call allows makes consecutive calls in the same round and still
  waits for every answer before the next round.
---

## Why

The rounds template had no way to use an interactive question tool when the runtime offers one, so choice questions arrived as prose the user had to answer by typing. The new paragraph maps the existing round structure onto such a tool without binding to one harness's schema: it names the tool only as an example and states limits in relative terms.

## Diff

```diff
--- a/skills/productivity/grilling/SKILL.md
+++ b/skills/productivity/grilling/SKILL.md
@@ -8,3 +8,5 @@
 Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.
 
+When the runtime offers an interactive question tool (for example `ask_user_question`), ask every choice question through it: one tool question per ❓, the question text carrying the title and context, each named alternative an option whose description gives its cost or what it enables, and the recommended alternative placed first with `(Recommended)` in its label. Questions the tool cannot hold — open questions, a question with only a recommendation like Q2 below, or alternatives beyond the tool's option limit — stay in the text round, and a round can mix both. If a round has more questions than one tool call allows, make consecutive calls in the same round; still wait for every answer before the next round.
+
 Format a round like so:
```
