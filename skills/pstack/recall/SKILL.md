---
name: recall
description: "Reconstruct recent working context from chat history, live state, and shared records."
disable-model-invocation: true
---

# Recall

**Before you start or resume work, you rebuild the user's recent working context and hand back a tight capsule of where things stand now and what to do next.**

Keep it tight and on-topic. Read only what the in-scope threads need, then stop.

Your context lives in two records. Your own chat history holds what you did and decided. The shared record holds everything that happened around the same code under other names: the symptoms users keep reporting, the fixes that shipped and got reverted, the errors still firing in prod. That second record lives in source control, the issue tracker, chat and issue channels, long-form docs, and error tracking. A feature with a long bug tail keeps most of its story there, so don't reconstruct it from your sessions alone.

Chat sessions live in pi session logs under `~/.pi/agent/sessions` (or the directory containing `$PI_SESSION_FILE` when set). Use the `pi-session-search` skill and its `scripts/pi-session-search.py` script: it knows the JSONL event layout, groups hits by session, and accepts `--root DIR` for custom session directories. Never read another project's sessions without being asked.

1. Classify, then route. One specific prior session to resume is a `handoff` task, not recall. Turning habits into a durable skill is `reflect`, not recall. A human-readable summary of your work is a different task. Recall loads working context across recent sessions before you act. If the user already gave you a full state capsule (paths, branch, the change), use it and skip the mining.
2. Lock the scope before searching. Pin the window ("recent" is a real range, default the last 7 days), the topic if named, and the workspace (default the active one. Never read another project's session logs without being asked). State the scope back. Never quietly turn "all" into "recent N".
3. Fan out across your chat history. Spawn parallel pi subagents, each taking a slice of the session files identified with `pi-session-search.py` or the sessions root. Tell every subagent to order candidates by real modification time (newest last, using file mtimes or UTC timestamp prefixes) and never by bare session id, search the topic first with `scripts/pi-session-search.py`, and then read only the matching sessions and only their relevant regions. Skip the current session plus obvious noise (subagent, eval, and test sessions). Each returns the same schema, one block per session: topic, the user's goal, decisions, open threads, struggles and corrections, and artifacts (PRs, tickets, branches), each citing the session file. For one or two sessions, skip the fan-out and search directly. The raw logs stay in the subagents. The main thread gets only their findings. Use parent-inherited subagents unless pi's subagent tool supports an explicit model override and one is configured.
4. Sweep the shared record whenever the topic names a feature, file, subsystem, area, or bug. This is the default, not a judgment call, and "my work on X" does not exempt it. Spawn one investigator pi subagent per available source, in parallel with the chat-history mining, and ask each "what's the current state, what's been tried and didn't hold, and what are users still reporting". Sources include git history and PRs (`git`, `gh`), the issue tracker (`gh`), repository docs, and configured chat or error-tracking tools. Null results are findings. Skip an unavailable source and say so. Fold what comes back into the brief. Skip this step only for pure activity recall with no named target ("what did I do this week"), where your own history and live state are the entire answer.
5. Verify against live state. Take the PRs, branches, and tickets that the mining and the sweep surfaced and check them with `git` and `gh`. When the answer hinges on what an agent actually did (the tools it ran, files it read, errors it hit), read the full pi session log, not just a trimmed snippet.
6. Write the brief to the contract below. Group by thread. Stay on the named topic.

## Output contract

Lead with the capsule, then the thread status, then the problems, then the next move. Deeper detail goes below or gets cut.

- **Capsule.** At most 5 bullets. What this work is and where it stands overall.
- **Threads.** One line each, prefixed with exactly one status tag: `[merged #N]`, `[open PR #N]`, `[in flight <branch>]`, `[verified, uncommitted]`, `[reverted #N]`, or `[planned, not started]`. A thread with no tag is not done yet, so tag it.
- **Problems.** At most 5, the recurring ones. Include the symptoms users keep reporting and any fix that shipped and was reverted, so the next attempt starts where the last one failed.
- **Next move.** The single most useful next action, concrete.

An adjacent feature or ticket stays out unless it blocks this one. When the capsule and thread lines outgrow a screen, cut detail before you cut threads. Write the brief through the **de-slop** skill, cite chat findings by session file and shared-record findings by their source (PR #, ticket ID, chat permalink, error-tracker issue), and sanitize private context before any public output.

**Reply:** the brief, to the contract above.
