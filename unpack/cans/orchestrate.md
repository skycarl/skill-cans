---
can: orchestrate
stamped: 2026-12-07
invoked-by: user
calls: verify-in-browser, run-e2e
---

# orchestrate

## Intent

Take one whole task from request to verified and shipped in one session, with
as few interruptions to the user as possible. Do the thinking first: trace how
things really work, settle every design decision with the user, and write the
plan down. Then build to that plan without check-ins, and finish with a report
that says plainly what passed, what failed and what was assumed.

It is not a promise to never come back. A premise that proves wrong, or a real
discovery during the build, goes to the user.

## Assumptions that expire

Re-check on every unpack. Report any that no longer hold.

- The session that plans also implements. One agent in one context does better
  than a planner handing off to an implementer.
- Subagents pay for themselves only for truly parallel tracks, fresh-eyes
  review, and noisy black-box verification.
- Context is compacted during long sessions, so the plan must live in a file to
  survive it.
- Model tier names change every few months. Never copy them from an older skill.

## Invariants

Each must appear in the generated skill, in the repo's words. The clause after
the dash is the failure it prevents.

**Planning**

1. **Trace every premise to its source** — a design decision flipped by a wrong
   assumption. Follow the whole chain the change touches, end to end, and cite
   file and line for each premise the plan rests on.
2. **Prove negatives** — "nothing else uses this" that nobody checked. Record
   what was searched and where.
3. **Size the task after tracing** — heavy process on a small change, or a light
   touch on a large one. Small, medium or large, proposed with reasons; the user
   can override.
4. **Ask only what the code cannot answer** — handing the user reading the agent
   should have done. Ask the decisions that change other decisions first.
5. **Every question carries a recommendation** — a menu with no thinking behind
   it. Recommend the idiomatic, pragmatic choice and say why. It becomes the
   default if the user does not answer.
6. **Hard-to-undo decisions need an explicit answer** — silence approving the
   riskiest item. Everything else may default.
7. **No open questions when building starts** — a run that stalls halfway.
   Every decision is answered or defaulted, and recorded as which.
8. **Acceptance criteria and tests are in the plan** — review and verification
   with nothing to check against, and tests bolted on last. Name the unit tests
   with the step they belong to; map each criterion to how it is checked.
9. **The plan is a file that tracks progress** — losing the thread after
   compaction. Mark steps done as they finish, and re-read it at the start of
   each phase. A small task may keep its plan in the conversation.

**Building**

10. **The source of truth wins** — building something that contradicts it. Stop
    on a conflict; update it in the same change when behavior changes.
11. **A changed premise goes back to the user** — building on a plan that is no
    longer true. If a discovery flips a decision, stop and ask. If it does not,
    adapt and record the deviation in the plan.
12. **Fan out only for real parallelism** — coordination cost with no speed
    gain. Tracks share no files, meet at an agreed contract, and are sizeable.
    Each brief stands alone.
13. **Fresh-eyes review with criteria and a bar** — rubber-stamping, and nitpick
    loops. A finding needs a concrete failure scenario. Bounded rounds.
14. **Verify real behavior** — green tests on a change that does not work.
    Verdict per criterion, with evidence.
15. **Gates actually pass** — "should pass". Quote real output; never pass a red
    gate.
16. **Confirm the commit landed before pushing or deploying** — shipping a stale
    state.
17. **Shared environments change only through the guarded path** — an ad-hoc
    command damaging something shared.
18. **Honest final report** — a summary that hides a skipped or failed step.

## Size tiers

| Tier | Looks like | Plan | Questions |
|---|---|---|---|
| Small | one area, no real decision | in the conversation | usually none |
| Medium | several layers, or at least one decision | file | one round |
| Large | a contract, schema or data change; many steps; possible parallel tracks | file, with an optional section on independent tracks | as many rounds as it takes |

Review depth and verification scale with the tier too.

## Phase order

trace → size → questions → write the plan → implement → local gates → review
and fix → verify in the app → commit and ship → verify what shipped →
end-to-end suite → report

A phase whose slot is "none" is left out. The only planned stop is the
questions. If the argument is the path to an existing plan, skip to the first
unfinished step.

## The plan file

Short and factual. It holds: the task and tier; the premises with their
evidence, including negatives; decisions, each marked answered or defaulted;
acceptance criteria with how each is checked; steps with their tests, as a
checklist; deviations; and the commit it was traced against. It holds no code
and no narrative.

## Slots

| Slot | Question | Where to look |
|---|---|---|
| source-of-truth | What defines correct behavior, and what gets updated when it changes? | spec or docs folders, project instructions |
| trace-chain | What are the layers a change passes through here, front to back? | the code; architecture docs |
| plan-location | Where do plan files live and how are they named? Are finished plans kept? | plan or feature folders, project instructions |
| must-answer | Which kinds of decision are hard to undo in this repo? | migration rules, public contracts, production notes |
| knowledge | Is there a knowledge base to read before planning? | project instructions |
| local-gates | Which commands must pass before a commit? | task runner help, CI steps |
| run-locally | How is the app started and exercised? | existing skills, task runner |
| branch-policy | Which branch does work land on? Is a pull request expected? | project instructions, git history |
| commit-rules | Trailers, hooks that rewrite files, rules on amending | hook config, recent commits |
| ship-path | What puts a change on a shared environment, how is it watched, and is shipping the default? | CI workflows, deploy scripts and skills |
| verify-surface | Where is real behavior checked, and with what? | existing skills, available tools |
| e2e | Is there a scripted suite? | existing skills, test folders |
| reviewers | A built-in review command, or a repo agent? What is the bar for a finding? | built-in skills first, then the repo |
| guardrails | What is off limits, and what is the guarded path? | deploy scripts, project instructions |
| incidental-findings | Where do out-of-scope bugs go? | project instructions, issue tracker |
| subagent-models | Which tiers are available today? | this session's agent tool |
| extras | Does this repo need a phase others do not (evals, audits, a decision log)? | project instructions |

## Lessons to carry

Include only where the slot shows it applies.

- A formatting hook can abort or follow a commit. Check what landed, and never
  chain commit and push.
- Path-filtered pipelines run fewer jobs for narrow changes. That is not failure.
- A subagent's report is a claim. For a gate, read the evidence.
- Prefer a built-in review command. Repo review rules belong in the project
  instructions.

## Anti-goals

- Not for trivial changes. The description says when not to use it.
- No separate planning skill and no agents split by role.
- No plan that restates the code or pre-writes the implementation.
- Nothing that does not exist in the repo, and no text copied from this can.

## Acceptance check

1. Every command, file, skill and agent it names exists.
2. Every invariant can be pointed to.
3. No phase for a "none" slot.
4. The plan format fits on one screen and the skill says where plans go.
5. A recent real task, walked through on paper, has a concrete action at every
   phase.
6. If it replaces a skill, it is no longer than that skill. Put the plan format
   in a supporting file if that keeps the skill short.
