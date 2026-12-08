---
can: run-e2e
stamped: 2026-12-07
invoked-by: model
---

# run-e2e

## Intent

Run the repo's scripted end-to-end suite (often Playwright): the right subset,
against the right target, with an honest result and nothing left behind.
Checking a new change by driving a browser is a different can,
`verify-in-browser`.

If the repo has no scripted suite, generate nothing and report the gap.

## Assumptions that expire

- A test runner's output is small enough for the main context. If the suite here
  is very noisy, run it in a separate context and return the summary.

## Invariants

The clause after the dash is the failure it prevents.

1. **The target is known and guarded** — a suite pointed at the wrong
   environment, above all production.
2. **Preconditions checked first** — a confusing failure from a missing
   credential or a stopped app. Missing credentials: stop and say what to
   provide. Never print or commit secrets.
3. **Side effects stated before the run** — wiped data or sent mail nobody
   expected.
4. **The subset is an argument, with a default** — a full run when a smoke run
   was wanted.
5. **Expected duration is known** — waiting on a hung run.
6. **Results reported as they are** — "green" over a failed or skipped test.
   Counts, duration, failing step, where the evidence is.
7. **Failures triaged, not silenced** — retries and sleeps hiding a regression.
   Decide: real regression, broken environment, or expected drift.
8. **Cleanup is deliberate** — leftover test data, or a purge nobody reviewed.
   List before deleting; run only after a crashed run.

## Slots

| Slot | Question | Where to look |
|---|---|---|
| suite | Where is it, what framework, is it documented? | test folders, its README |
| commands | Exact command per subset, and from which directory? | package scripts, task runner, CI |
| target | Which environment, and what guard enforces it? | suite config, global setup |
| config | What credentials or config, and from where? | env example file, README |
| preconditions | What must be installed or running? Does the suite start it? | README, global setup |
| side-effects | What does a run create, wipe or send? | global setup, fixtures |
| limits | Does repeated running hit a rate limit? | README, CI notes |
| timings | How long does each subset take? | README, recent CI runs |
| artifacts | Where do traces and reports land, and how are they opened? | suite config |
| cleanup | Is there a purge step with a dry run? | package scripts, README |
| ci | Is it the same suite CI runs, configured the same way? | CI workflow |

## Lessons to carry

Include only where the slot shows it applies.

- A second full run in a short window can hit a rate limit and look like a
  regression.
- Blank pages or sign-in timeouts that appear only in CI are often rate limiting
  in front of the environment.
- A deterministic suite that fails found a real problem. A flaky one needs
  fixing, not retries.

## Anti-goals

- Does not write or redesign tests.
- Does not start or reset an environment it does not own.

## Acceptance check

1. Every command exists and runs from the directory named.
2. The target's guard is named, with the file that enforces it.
3. Every side effect found in setup and fixtures is mentioned.
4. Every invariant can be pointed to.
