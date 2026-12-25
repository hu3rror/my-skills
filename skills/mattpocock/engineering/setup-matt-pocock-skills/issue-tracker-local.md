# Issue tracker: Local Markdown

Issues and specs for this repo live as markdown files in `.scratch/`.

## Conventions

- One feature per directory: `.scratch/<feature-slug>/`
- The spec is `.scratch/<feature-slug>/spec.md`
- Implementation issues are one file per ticket at `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01`, never a single combined tickets file
- Triage state is recorded as a `Status:` line near the top of each issue file (see `triage-labels.md` for the role strings)
- Comments and conversation history append to the bottom of the file under a `## Comments` heading

## Closing tickets

Before closing, `git status --porcelain` must be empty and **untracked files (`??`) count as dirty** — run probes/experiments under the OS temp directory (resolved explicitly: `$env:TEMP` on Windows; `$TMPDIR`, else `/tmp`, on Linux / WSL / macOS), never the repo root. **On Windows with Git Bash, `/tmp` is `%TEMP%`, but Windows-native tools (node / python / the `write` tool) resolve `/tmp/...` to `C:\tmp\...` — one string, two roots.** Write the resolved temp path explicitly in every scratch command and path argument.

## When a skill says "publish to the issue tracker"

Create a new file under `.scratch/<feature-slug>/` (creating the directory if needed).

## When a skill says "fetch the relevant ticket"

Read the file at the referenced path. The user will normally pass the path or the issue number directly.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a file with one **child** file per ticket.

- **Map**: `.scratch/<effort>/map.md` (the Notes / Decisions-so-far / Fog body).
- **Child ticket**: `.scratch/<effort>/issues/NN-<slug>.md`, numbered from `01`, with the question in the body. A `Type:` line records the ticket type (`research`/`prototype`/`grilling`/`task`); a `Status:` line records `claimed`/`resolved`.
- **Blocking**: a `Blocked by: NN, NN` line near the top. A ticket is unblocked when every file it lists is `resolved`.
- **Frontier**: scan `.scratch/<effort>/issues/` for files that are open, unblocked, and unclaimed; first by number wins.
- **Claim**: set `Status: claimed` and save before any work.
- **Resolve**: write the answer — in the repo's **artifact language** (see AGENTS.md), not the conversation's — under an `## Answer` heading; set `Status: resolved`; then add a context pointer (gist + link) under the `## Decisions so far` heading in `map.md` — the link is a **real target** (relative path or URL): a `#n` fragment anchor is dead in rendered markdown.
