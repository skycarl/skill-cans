---
can: run-e2e
stamped: 2026-12-07
---

# run-e2e

## Intent

Run the repo's scripted end-to-end suite: the right subset, against the right
target, with preconditions checked first, an honest result afterwards, and
nothing left behind. This is for the repeatable suite that lives in the repo
(often Playwright). Exploratory checking of a change by driving a browser is a
different can, `verify-in-browser`.

## Assumptions that expire

- **The suite's output is small enough for the main agent.** A test runner prints
  a list of results, so this skill runs in the main context. If the suite here is
  very noisy, run it in a separate context and return the summary.

## Invariants

1. **The target is known and enforced.** The skill says which environment the
   suite runs against and what stops it from running anywhere else. It never runs
   against production unless the repo explicitly says so.
2. **Preconditions are checked before the run.** Config and credentials present,
   dependencies and browsers installed, the app or stack reachable. If
   credentials are missing, stop and tell the user what to provide. Never print
   or commit secrets.
3. **Side effects are stated up front.** If a run wipes local data, creates
   records, or sends mail, the skill says so and the user is told before it runs.
4. **The subset is a choice.** An argument selects full, smoke, a single test, or
   whatever subsets the suite defines. The default is stated.
5. **Expected duration is known.** A run far beyond it is surfaced as a problem,
   not waited on.
6. **Results are reported as they are.** Counts, duration, the failing step, and
   where the evidence is (trace, screenshot, report). Never "green" if anything
   failed or was skipped unexpectedly.
7. **Failures are triaged, not silenced.** Decide between a real regression, a
   problem with the environment, and expected drift caused by the change under
   test. Do not add retries or sleeps to make a test pass.
8. **Cleanup is deliberate.** If the suite can leave data behind, the skill knows
   the cleanup step, lists what would be removed before removing it, and runs it
   only when a run crashed or was interrupted.

## Slots

| Slot | Question | Where to look |
|---|---|---|
| suite | Where is the suite, what framework, and is it documented? | test folders, the suite's README, package scripts |
| commands | What are the exact commands for each subset, and from which directory? | package scripts, task runner, CI workflow |
| target | Which environment does it hit, and what guard enforces that? | suite config, global setup, env example file |
| config | What config or credentials does it need, and where do they come from? | env example file, README |
| preconditions | What must be installed or running first, and does the suite start it itself? | README, task runner, global setup |
| side-effects | What does a run create, wipe or send? | global setup, fixtures, README |
| limits | Does repeated running hit a rate limit or quota? | README, memory, CI notes |
| timings | Roughly how long does each subset take? | README, recent CI runs |
| artifacts | Where do traces, screenshots and reports land, and how are they opened? | suite config |
| cleanup | Is there a purge step, and does it have a dry run? | package scripts, README |
| ci | Is this the same suite CI runs, and does CI configure it differently (workers, retries)? | CI workflow, suite config |

If the repo has no scripted suite, do not generate this skill and do not write
one. Report it as a gap.

## Lessons to carry

Include each one only where its slot shows it applies here.

- A second full run within a short window can hit a rate limit and fail in ways
  that look like regressions.
- Failures that appear only in CI as blank pages or sign-in timeouts are often
  rate limiting in front of the environment, not the change.
- A deterministic suite that fails has found a real bug or a broken environment.
  A flaky one needs fixing, not retries.
- Local and CI configuration can differ. Say which one this skill uses.

## Anti-goals

- It does not write or redesign tests.
- It does not start or reset an environment it was not told it owns.
- No subset, script or cleanup command that does not exist in the repo.

## Acceptance check

1. Every command exists and runs from the directory the skill names.
2. The target and its guard are stated, with the file that enforces the guard.
3. Every side effect found in setup and fixtures is mentioned.
4. A missing-credentials path exists and prints no secret.
5. Every invariant above can be pointed to in the text.
