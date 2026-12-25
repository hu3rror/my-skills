---
id: setup-matt-pocock-skills.artifact-language-local
file: skills/mattpocock/engineering/setup-matt-pocock-skills/issue-tracker-local.md
upstream:
  source: mattpocock/skills
  path: skills/engineering/setup-matt-pocock-skills/issue-tracker-local.md
verification: diff
summary: >-
  Resolve step: the answer is written in the repo's artifact language (AGENTS.md), not the conversation's — prevents language drift; the map pointer links to a real target (relative path or URL), since a `#n` fragment anchor is dead in rendered markdown.
---

## Why

Conversation and artifacts have different languages; a resolution that follows the session's language drifts silently. An `#n` fragment anchor has no target element in rendered markdown, so the link does nothing.

## Diff

```diff
--- a/skills/engineering/setup-matt-pocock-skills/issue-tracker-local.md
+++ b/skills/engineering/setup-matt-pocock-skills/issue-tracker-local.md
@@ -27,4 +27,4 @@
 - **Blocking**: a `Blocked by: NN, NN` line near the top. A ticket is unblocked when every file it lists is `resolved`.
 - **Frontier**: scan `.scratch/<effort>/issues/` for files that are open, unblocked, and unclaimed; first by number wins.
 - **Claim**: set `Status: claimed` and save before any work.
-- **Resolve**: append the answer under an `## Answer` heading, set `Status: resolved`, then add a context pointer (gist + link) under the `## Decisions so far` heading in `map.md`.
+- **Resolve**: write the answer — in the repo's **artifact language** (see AGENTS.md), not the conversation's — under an `## Answer` heading; set `Status: resolved`; then add a context pointer (gist + link) under the `## Decisions so far` heading in `map.md` — the link is a **real target** (relative path or URL): a `#n` fragment anchor is dead in rendered markdown.
```
