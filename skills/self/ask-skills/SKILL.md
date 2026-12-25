---
name: ask-skills
description: Route a task to the right skill in this library.
disable-model-invocation: true
---

# Ask Skills

Find the skill that fits the current task. Read the target skill's `SKILL.md` (and its relevant references) before describing what it does or how to run it. Then tell the user the exact `/skill:<name>` command and the one thing that skill will make them do first.

## Main flow

| Stage | Skill | Use it when |
|---|---|---|
| Idea | `/skill:grill-me` | Stress-test a rough idea one question at a time. |
| Idea | `/skill:grilling` | Interrogate a plan, decision, or design until it is precise. |
| Design | `/skill:domain-modeling` | Sharpen terminology, write `GLOSSARY.md`, or record an ADR. |
| Design | `/skill:codebase-design` | Design a module interface, seam, or deepening opportunity. |
| Design | `/skill:prototype` | Build a throwaway prototype to answer a design question. |
| Spec | `/skill:to-spec` | Turn a settled conversation into a written spec. |
| Tickets | `/skill:to-tickets` | Split a spec into independently grabbable tickets. |
| Tickets | `/skill:grill-with-docs` | Check a plan against the repo's domain docs before splitting. |
| Implementation | `/skill:implement` | Implement a ticket end to end. |
| Implementation | `/skill:implement-spec` | Implement a written spec. |
| Implementation | `/skill:tdd` | Write a failing test at an agreed seam before the fix. |
| Implementation | `/skill:correct` | Encode a repeatable lesson in structure, not prose. |
| Implementation | `/skill:typescript-best-practices` | TypeScript type and boundary design guidance. |
| Implementation | `/skill:build-the-lever` | Build a rerunnable tool instead of doing repeated manual work. |
| Implementation | `/skill:idempotent-operations` | Make a script or operation safe to rerun. |
| Testing | `/skill:create-verification-skill` | Create a project-local behavioral verification skill. |
| Testing | `/skill:maintain-verification-skill` | Update an existing verification skill after features change. |
| Testing | `/skill:benchmark-checklist` | Review a benchmark or performance claim. |
| Review | `/skill:code-review` | Review a branch or diff for standards and spec. |
| Review | `/skill:pr` | Write a pull request body. |
| Retro | `/skill:retro` | Run a session retrospective. |
| Retro | `/skill:improve-codebase-architecture` | Find and improve architecture friction in a codebase. |
| Retro | `/skill:triage` | Triage incoming issues or requests. |

For the mattpocock-only flow above, `/skill:ask-matt` is the specialized router; use it when the user wants that flow's own navigation. This router still covers the whole library.

## Troubleshooting

- `/skill:diagnosing-bugs` — hard bug, failing behavior, or performance regression.
- `/skill:wait-what` — a message or design does not make sense yet.

## Large work

- `/skill:wayfinder` — multi-session discovery or planning work.
- `/skill:figure-it-out` — large ambiguous change that needs structured exploration and verification, including the "prove it works" check.

## Verification and risk review

- `/skill:create-formal-verification-skill` — create a formal verification skill for a high-risk area.
- `/skill:maintain-formal-verification-skill` — maintain an existing formal verification skill.
- `/skill:interrogate` — adversarial review of a plan or claim.
- `/skill:blast-radius` — map what a change can break before making it.
- `/skill:show-me-your-work` — turn a work session into an inspectable decision trail.

## Writing and explanation

- `/skill:technical-writing` — clear technical prose and explanations.
- `/skill:writing-for-agents` — write or edit skills, AGENTS.md, or CLAUDE.md.
- `/skill:de-slop` — remove AI-slop traces, rewrite, or diagnose prose quality.
- `/skill:kill-ai-slop` — rewrite AI-slop prose with the dim-sum style guide.
- `/skill:no-comments` — strip comments from code before review or commit.
- `/skill:no-prose` — stop prose that should be enforced in code or structure.
- `/skill:reframe` — reframe a problem when the current framing is stuck.
- `/skill:sharpen` — tighten a vague claim, plan, or sentence.
- `/skill:in-your-own-words` — restate the user's goal and problem before work starts.
- `/skill:why` / `/skill:how` — ask why or how in a structured way.

## Session and state

- `/skill:handoff` — write a handoff for the next session.
- `/skill:ketchup` — catch up from a shared record and live state.
- `/skill:recall` — recover prior session context with evidence.
- `/skill:reflect` — turn a session into durable skill or instruction improvements.

## Library maintenance and repo operations

- `/skill:my-skills-maintenance` — every maintenance flow for this skill library.
- `/skill:my-pi-extension-maintenance` — maintain a pi extension.
- `/skill:setup-repo` — initialize a repo with agent-ready structure.
- `/skill:setup-coding-standards` — establish coding standards.
- `/skill:setup-matt-pocock-skills` — set up the mattpocock skill workflow in a repo.
- `/skill:research` — investigate a question against primary sources.

## Standalone utilities

- `/skill:create-readme` — create a project README.
- `/skill:ui-visual-polish` — polish UI visuals and accessibility details.
- `/skill:ste` — report in Simplified Technical Chinese per ASD-STE100.
- `/skill:npm-release` — release an npm package.
- `/skill:write-release-notes` — write and publish GitHub release notes.
- `/skill:security-audit` — audit for security issues.
- `/skill:zh-encoding` — fix Chinese encoding problems.
- `/skill:teach` — teach a concept interactively.
- `/skill:reconcile` — verify an artifact against its source.
- `/skill:pi-session-search` — search and inspect pi session transcripts.

## Rules

- Check the skill inventory first. If one fits, name it and explain why; if none fits, say so and suggest the closest one.
- Read the target `SKILL.md` before describing its steps.
- This router itself is `/skill:ask-skills`; keep its map in sync when skills change.
- Never describe a retired or non-existent skill as available. Unadopted upstream skills are out of scope.
