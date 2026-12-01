# Skill completion criteria carry a stretch target and its falsifier

Status: accepted

[@poteto's framing](https://x.com/poteto/status/2126754224843473374)
(2026-11-28): "your prompts should feel a little delusional • make this 100x
faster • delete half the codebase without breaking anything • turn every bug
we've ever fixed into a property test • find all implicit invariants, formally
prove them or find counterexamples". Every item pairs an extreme target with
the check that settles it: the benchmark, the still-green suite, the property
test, the proof or the counterexample. The ambition is safe because the check
is exact; alone it is noise, and a reply reports the failure
mode — a larger token bill.

The self-authored skills ended several steps on a bound a lazy run passes: a
surface that satisfies the listed rules, the five slop classes that were
checked, a report of the changes made. Each is satisfiable by re-reading one's
own work and judging it adequate, so the report that follows cannot come out
wrong, and review has nothing to check. (The exact wording this ADR replaces is
in the diff that lands this change.) We adopted one rule for `skills/self/`: **a step's
completion criterion names a result well past adequate and the observable that
would falsify it** — a count, a command's output, a re-run of the audit, a
before → after figure, a pointer that opens, a counterexample hunt. "Looks
right" is not an observable.

**Where it binds**: the steps of self-authored skills. Flat reference (a rule
list, a decision table) binds through "every rule applied" and needs no
per-step criterion. Vendored skills are out of scope — they are patched only
for must-fix platform breakages (ADR-0003), and stronger wording is not a must-fix.

**Considered Options**: leave the criteria advisory (rejected: "every rule
applied" cannot come out false, so review has nothing to check); require every
criterion to be machine-checked (rejected: most of these skills act on prose,
screenshots, or a release page; an observable a human can open is the
achievable bar); repeat the rule as prose in all 13 skills (rejected: one rule
with 13 homes drifts the moment one copy is edited).

**Consequences**: a weak step grows a clause, and those were exactly the steps
whose reports could not be checked; a skill that cannot name a falsifier has
told us the step is not verifiable — report that instead of inventing a
metric; `no-comments` pays a second audit pass over the final diff, the price of
claiming the comments are gone; `de-slop` carries a fact checklist and a length
before/after, so "cleaner" becomes a claim that can fail. Review standard:
"satisfies the rules above" is rejectable the way a missing test is.
