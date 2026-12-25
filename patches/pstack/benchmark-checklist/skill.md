---
id: pstack.benchmark-checklist.skill
file: skills/pstack/benchmark-checklist/SKILL.md
upstream:
  source: cursor/plugins
  path: pstack/skills/benchmark-checklist/SKILL.md
verification: diff
summary: >-
  Pi adaptation: poteto-mode and external playbook references removed, explain-the-number guidance merged, Linux commands made optional, description normalized to a human-facing one-line summary.
---

## Diff

```diff
--- a/pstack/skills/benchmark-checklist/SKILL.md
+++ b/pstack/skills/benchmark-checklist/SKILL.md
@@ -1,6 +1,6 @@
 ---
 name: benchmark-checklist
-description: "Vet a perf measurement (limiter, tuning, limits, errors, repeatability, relevance, and whether the work happened) before you report or act on it. Use when you run a benchmark or report a speedup or regression you measured."
+description: "Review a performance measurement or claim before acting on it."
 disable-model-invocation: true
 ---
 
@@ -12,13 +12,14 @@
 
 ## Before you run anything
 
-- Write down the claim you expect to make, in the words you would ship ("export is 30% faster at p50 on the 60k-row dataset"). The questions test that sentence.
+- Write down the claim you expect to make, in the words you would ship ("export is 30% faster at p50 on the 60k-row dataset"), and the decision it would change. Name the result that would change your decision and the noise floor; stop when the run-to-run spread is larger than the effect. The questions test that sentence.
+- List what else the number could be measuring (errors, skipped or cached work, code that never ran, an untuned side, noise, a piece too small to matter) and rule out each with evidence.
 - Read the measurement script. Note what it times, counts, and ignores.
-- Check the load average with `uptime` and the core count with `nproc`. If the machine is busy, find out what is running. If you cannot stop it, interleave the sides so both see the same noise, and say so in the report.
+- Check the load average with `uptime` and the core count with `nproc`, or the platform equivalent when those are unavailable; these commands are optional examples, not required. If the machine is busy, find out what is running. If you cannot stop it, interleave the sides so both see the same noise, and say so in the report.
 
 ## The questions
 
-1. **Why not double?** Name the limiter. Profile in a run you do not report, because profilers and tracers slow the work down. Use CPU per process (`top`, `pidstat`), a runtime profiler (`node --cpu-prof`, `py-spy`, `perf`), I/O wait, and syscall counts (`strace -c` on Linux), then map the hot spot to source. Watch the load generator too: if it saturates first, you measured the load generator. If a change did not move the number, the limiter explains why, so find it before you call the change useless.
+1. **Why not double?** Name the limiter. Profile in a run you do not report, because profilers and tracers slow the work down. Use whatever the platform provides: CPU per process (`top`, `pidstat`, Task Manager), a runtime profiler (`node --cpu-prof`, `py-spy`, `perf` if available), I/O wait, and syscall counts where available (`strace -c` on Linux). These commands are optional examples, not required. Then map the hot spot to source. Watch the load generator too: if it saturates first, you measured the load generator. If a change did not move the number, the limiter explains why, so find it before you call the change useless.
 2. **Was it tuned?** Run every side the way production runs it: release builds, production flags and env, batching and transaction settings, connection pools, caches as warm or cold as production sees them, and the same versions and data. If one side runs on defaults, you compared configurations, not implementations. A limiter that is a setting (a commit per row, a debug build, a missing index) means that side is untuned. Tune it and measure again before you pick a winner. If you cannot tune it, do not pick a winner from that run. When the user is choosing what to adopt, narrowing the claim to the code as it ships today does not fix this, because they adopt the option, not today's settings.
 3. **Did it break limits?** Do the arithmetic. Compare bytes per second with disk and network bandwidth, operations per second times cost per operation with your cores, and the time saved with the time the changed piece took. Removing a piece that takes 10% of the run can make the run at most about 11% faster. A result past a limit measured something other than the work, such as a cache, a no-op, or a bug.
 4. **Did it error?** Count failures and non-success responses, and check that outputs are correct, not just present. Rejections are often fast, and timeouts and retries are slow. If the script does not count errors, add the count.
@@ -33,7 +34,6 @@
 - Call the verdict inconclusive when you claim a difference but cannot name the limiter, when a side ran untuned, or when you could not check questions 4 and 7. Name the gap.
 - Keep a PR body to one primary number. Put the runs, range, and limiter evidence in a linked artifact or notes file.
 
-## Other perf material
+## Eval results
 
-- Vet the **Perf issue** playbook's baseline before the playbook plans from it, and every number after that.
-- Vet the **Hillclimb** playbook's harness before it is frozen. The frozen harness then prints error and work counts, so each keep-or-revert checks questions 4 and 7 for free.
+For an eval result, ask whether every run did the task, whether the gap holds across trials and models, and whether the scenario matters.
```
