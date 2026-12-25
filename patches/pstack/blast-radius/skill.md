---
id: pstack.blast-radius.skill
file: skills/pstack/blast-radius/SKILL.md
upstream:
  source: cursor/plugins
  path: pstack/skills/blast-radius/SKILL.md
verification: diff
summary: >-
  Pi adaptation: arena fan-out step replaced with parallel pi subagents and self-verification; unslop reference replaced with de-slop; description normalized to a human-facing one-line summary.
---

## Diff

```diff
--- a/pstack/skills/blast-radius/SKILL.md
+++ b/pstack/skills/blast-radius/SKILL.md
@@ -1,6 +1,6 @@
 ---
 name: blast-radius
-description: "Find what a change could break somewhere else before it ships, beyond the diff, and prove the one fact it's safe because of by running real code instead of writing it up. Use for 'blast radius of X', 'what could this break', or reviewing a small diff you don't trust."
+description: "Find what a change could break outside its diff and prove the critical safety fact by running real code."
 disable-model-invocation: true
 ---
 
@@ -35,7 +35,7 @@
 3. Look where grep stops. Read the source of the library you call, and check its pinned version and any local patch. Work out when things run: microtasks, unmount and teardown, Solid versus React. Follow what a symbol search misses: the JSON an API returns, a DB column, a wire format, another language reading the same bytes, a feature flag, code three hops downstream.
 4. Be honest about each risk. Give it a real chance of happening and a real cost if it does. Keep the risks you confirmed. List the ones you checked and cleared separately. Cite a real `file:line`, a search that finds nothing is still an answer, and never make up a caller or an API.
 5. Prove the one fact. Write a script or test that runs the real code, run it, and paste what happened.
-6. For a big or wide change, run it as an `arena`. Ask more than one model the same question and merge the answers. Different models catch different real bugs.
+6. For a big or wide change, split the risk questions across parallel pi subagents, each with its own output directory, and verify every returned claim yourself by rerunning its command. Different contexts catch different real bugs.
 
 ## What to hand back
 
@@ -45,6 +45,6 @@
 - **Cleared.** What you checked and why it's fine.
 - **Before you merge.** The cheapest test or repro that catches the real bug, including the script you wrote.
 
-Write it through `unslop`, cite real code, and strip anything private before it goes anywhere public.
+Write it through the `de-slop` skill, cite real code, and strip anything private before it goes anywhere public.
 
 **Reply:** the writeup above, with the one safety fact either proven or marked unproven.
```
