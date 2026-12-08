---
can: orchestrate
stamped: 2026-12-07
invoked-by: user
calls: verify-in-browser, run-e2e
---

# orchestrate

## Intent

Take one whole task from request to verified and shipped in a single handoff:
questions once at the start, no check-ins after, and a final report that says
plainly what passed, what failed and what was assumed.

## Assumptions that expire

Re-check on every unpack. Report any that no longer hold.

- One agent in one context implements better than a delegated implementer.
  Subagents pay for themselves only for truly parallel tracks, fresh-eyes
  review, and noisy black-box verification.
- Context size is rarely the constraint, so "keeping the main context clean" is
  not a reason to delegate.
- Model tier names change every few months. Never copy them from an older skill.

## Invariants

Each must appear in the generated skill, in the repo's words. The clause after
the dash is the failure it prevents.

1. **Clarify once, then go** — a run that stalls on questions, or guesses
   silently. Record assumptions and report them.
2. **Acceptance criteria before code** — review and verification with nothing
   concrete to check against.
3. **The source of truth wins** — building something that contradicts it. Stop
   on a conflict; update it in the same change when behavior changes.
4. **Fan out only for real parallelism** — coordination cost with no speed gain.
   Tracks must share no files, meet at an agreed contract, and be sizeable.
5. **Briefs stand alone** — a subagent working from context it never received.
   Goal, scope, what not to touch, criteria, definition of done, short summary
   back.
6. **Fresh-eyes review with criteria and a bar** — rubber-stamping, and nitpick
   loops. A finding needs a concrete failure scenario. Bounded rounds.
7. **Verify real behavior** — green tests on a change that does not work.
   Verdict per criterion, with evidence.
8. **Gates actually pass** — "should pass". Quote real output; never pass a red
   gate.
9. **Confirm the commit landed before pushing or deploying** — shipping a stale
   state.
10. **Shared environments change only through the guarded path** — an ad-hoc
    command damaging something shared.
11. **Honest final report** — a summary that hides a skipped or failed step.
12. **Stop on a hard blocker** — endless loops and unilateral product decisions.

## Phase order

clarify → plan → implement → local gates → review and fix → verify in the app →
commit and ship → verify what shipped → end-to-end suite → report

A phase whose slot is "none" is left out. The plan stays in the conversation
unless the task spans sessions or fans out.

## Slots

| Slot | Question | Where to look |
|---|---|---|
| source-of-truth | What defines correct behavior, and what gets updated when it changes? | spec or docs folders, project instructions |
| plan-tracking | Are plans or work items tracked somewhere that must be updated? | plan folders, issue tracker |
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
| implementer | Main agent (default), or does the repo's owner want this skill to delegate? | an existing skill and its history; ask if they disagree |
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

- Not for small tasks. The description says when not to use it.
- No agents split by role (planner, implementer, tester).
- Nothing that does not exist in the repo, and no text copied from this can.

## Acceptance check

1. Every command, file, skill and agent it names exists.
2. Every invariant can be pointed to.
3. No phase for a "none" slot.
4. A recent real task, walked through on paper, has a concrete action at every
   phase.
5. If it replaces a skill, it is no longer than that skill.
