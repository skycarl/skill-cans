---
can: orchestrate
stamped: 2026-12-07
---

# orchestrate

## Intent

Take one whole development task from request to verified and shipped in a single
handoff. Ask questions once at the start, then run without check-ins through
planning, implementation, review, verification and shipping, and end with a
report that states plainly what passed, what failed and what was assumed.

## Assumptions that expire

Re-check these against current guidance each time this can is unpacked. If one no
longer holds, say so in the unpack report and adjust the generated skill.

- **The main agent implements.** As of late 2026, one agent in one context does
  better than handing implementation to a subagent. Subagents are worth their cost
  for three things only: tracks that are truly independent and can run in
  parallel, review by an agent that did not write the code, and black-box
  verification whose output is noisy (screenshots, logs).
- **Context size is rarely the constraint.** Delegation is not justified by
  "keeping the main context clean" alone.
- **Model tiers** for subagents change every few months. Fill the slot from what
  the environment offers today; never copy model names from an older skill.

## Invariants

These must all be present in the generated skill, in the repo's own words.

1. **Clarify once, then go.** Ambiguity is resolved in one round of questions
   before work starts. After that, make reasonable assumptions, record them, and
   report them at the end.
2. **Acceptance criteria come before code.** The plan states what "done" looks
   like in observable terms. Review and verification check against those
   criteria, not against a general sense that it looks right.
3. **The source of truth wins.** If the task conflicts with it, stop and surface
   the conflict before building. If the task changes behavior, the source of
   truth is updated in the same change.
4. **Fan out only for real parallelism.** Parallel subagents need tracks that
   share no files, have an agreed contract between them, and are each sizeable.
   Keep the count small. Who does the work when there is nothing to parallelize
   is the `implementer` slot.
5. **Briefs stand alone.** A subagent knows only its brief: goal, scope, what not
   to touch, acceptance criteria, definition of done, and "return a short summary
   with evidence, not file dumps".
6. **Review with fresh eyes and explicit criteria.** The reviewer did not write
   the code. It gets the diff scope, the acceptance criteria and the bar for a
   finding (a concrete failure scenario, not a preference). The main agent
   triages and fixes. Re-review only after substantial fixes, and stop after a
   fixed number of rounds and escalate.
7. **Verify real behavior, not only tests.** Exercise the change in the running
   app against each acceptance criterion. The verifier returns pass or fail per
   criterion with evidence paths. A shared browser is used by one agent at a time.
8. **Gates actually pass.** Quote the real output. Never move past a red gate,
   and never accept "should pass" from yourself or a subagent.
9. **Confirm the commit landed before pushing or deploying.**
10. **Shared environments change only through the repo's guarded path.** No
    ad-hoc mutating commands, from the main agent or in any brief.
11. **The final report is honest.** What changed, assumptions made, every gate's
    status stated plainly, anything skipped and why, commits and branch.
12. **Stop on a hard blocker.** A deploy that cannot be fixed or a product
    decision with real consequences goes back to the user. No endless loops.

## Phase order

The order is fixed. What each phase contains comes from the slots, and a phase
whose slot is empty is left out entirely.

clarify → plan → implement → local gates → review and fix → run and verify →
commit and ship → verify what was shipped → end-to-end suite → report

The plan lives in the conversation by default. It becomes a file only when the
task will span sessions or fans out to parallel tracks, and then it goes wherever
the repo keeps plans.

## Slots

Each slot is a question the environment answers. "None" is a valid answer.

| Slot | Question | Where to look |
|---|---|---|
| source-of-truth | What defines correct behavior, and what must be updated when behavior changes? | specs or docs folders, architecture or requirements files, CLAUDE.md |
| plan-tracking | Does the repo track plans or work items that must be updated as part of the change? | plans or features folders, issue tracker, CLAUDE.md |
| local-gates | Which commands must pass before a commit (tests, lint, types, infra validation)? | task runner help output, CI workflow steps, CLAUDE.md |
| run-locally | How is the app started and exercised locally? | existing skills, task runner, compose files |
| branch-policy | Which branch does work land on, and is a pull request expected? | CLAUDE.md, recent git history, memory |
| commit-rules | Trailers, hooks that rewrite files, rules on amending or rebasing | hook config, CLAUDE.md, recent commits |
| ship-path | What gets a change onto a shared environment (push, manual dispatch, script), how is it watched, and is shipping the default or only when asked? | CI workflows, deploy scripts, existing deploy skill |
| verify-surface | Where is real behavior checked (local or deployed), at what address, with what login, using which browser tool? | existing skills, CLAUDE.md, memory, available tools |
| e2e | Is there an end-to-end suite, where does it run, and what does it leave behind or rate-limit? | existing skills, test folders, CI |
| reviewers | What does the review: a review command built into the environment, or a repo agent or skill? What is the repo's bar for a finding? | this session's built-in skills first, then agents and skills folders, CLAUDE.md |
| guardrails | Which accounts, environments or commands are off limits, and what is the guarded path? | deploy scripts, CLAUDE.md, memory |
| incidental-findings | Where do out-of-scope bugs go? | CLAUDE.md, issue tracker |
| implementer | Does the main agent implement (the default), or does this repo's owner want invoking the skill to mean "delegate implementation"? | an existing orchestrate skill and its git history; ask if the two disagree |
| subagent-models | Which model tiers can subagents use today, and can effort be set per agent? | the Agent tool's own description in this session |
| invocation | Should the model be able to start this on its own, or only the user? Which tools does it need? | how the repo's other skills are configured; ask if unclear |
| extras | Does this repo need a phase the others do not (evals, a requirements audit, a decision log, cost checks)? | CLAUDE.md, existing workflow docs |

Two slots are covered by cans of their own. If the repo has a skill for running
the scripted suite (`run-e2e`) or for checking a change in a browser
(`verify-in-browser`), call it by name and do not restate it.

## Lessons to carry

General lessons that hold across repos. Include each one only where its slot
shows it applies here.

- A formatting hook can abort or follow the first commit. Check `git log -1` and
  `git status` before relying on the committed state, and never chain commit and
  push in one command.
- Path-filtered pipelines run fewer jobs for narrow changes. Fewer jobs is not a
  failure.
- A subagent's report is a claim. For a gate, read the evidence it points to.
- End-to-end suites create data. Know the cleanup step, and know whether a second
  full run in a short window hits a rate limit.
- Prefer a built-in review command over a custom reviewer agent. Repo-specific
  review rules belong in the project instructions, where every reviewer reads them.
- A verifier with no criteria approves everything. A verifier told only "check it
  works" runs one check and stops.

## Anti-goals

- Not for small or single-area tasks. The description of the generated skill must
  say when not to use it.
- No agents split by role (planner, implementer, tester). Split by independent
  track or not at all.
- No phase, command, skill or agent that does not exist in the repo.
- No text copied from this can. The generated skill reads as if written for this
  repo from scratch.

## Acceptance check

The generated skill passes when:

1. Every command in it exists (confirmed by running the task runner's help or
   reading the script) and every referenced file, skill and agent exists.
2. Every invariant above can be pointed to in the text.
3. No phase appears whose slot answer is "none".
4. Its description says what it is for and when not to use it.
5. Walking a recent real task from this repo through it on paper gives a concrete
   action at every phase.
6. If it replaces an existing skill, it is no longer than that skill.
