---
can: verify-in-browser
stamped: 2026-12-07
invoked-by: model
---

# verify-in-browser

## Intent

Check a change against its acceptance criteria by driving the real app in a
browser as a user would, in a context of its own that is thrown away afterwards.
Only a verdict per criterion comes back. A scripted suite proves known flows
still work; this proves the new thing does what was asked.

## Assumptions that expire

- Browser work is expensive in tokens. That is the reason for the separate
  context.
- At the stamp date a skill can declare a forked context in its frontmatter.
  Confirm the current mechanism before using it.
- A separate context has no history, so everything arrives in the argument.

## Invariants

The clause after the dash is the failure it prevents.

1. **Separate, disposable context** — screenshots and page dumps filling the
   caller's context.
2. **Refuse without acceptance criteria** — a verifier that clicks around once
   and reports success.
3. **One verdict per criterion, with evidence** — a vague "looks good". Pass,
   fail, or could not verify.
4. **Beyond the happy path** — a broken empty or error state shipping. Check
   those states, the console and failed requests.
5. **Black box** — approving code because the diff looks right. No reading the
   diff to decide what is correct; no fixes.
6. **One browser, one agent, its own tab** — two agents fighting over a browser,
   or the user's tabs disturbed.
7. **Explicit environment rules** — test data in the wrong place. Where it may
   sign in, where it may change data, where it must ask.
8. **Evidence saved outside the repo** — screenshots committed by accident.
9. **Bounded attempts** — a retry loop on a stuck page.
10. **Short, complete report** — unreported gaps. Verdicts, issues with steps,
    what was not checked.

## Slots

| Slot | Question | Where to look |
|---|---|---|
| browser-tool | Which browser automation is available? | this session's tools, existing skills |
| isolation | How does a skill get its own context here? | current skill documentation |
| addresses | Where does the app run, and which target is the default? | project instructions, existing skills |
| sign-in | How does it sign in? Which test accounts or roles exist? | project instructions, env example files |
| ready-signals | How can it tell a page has loaded? | existing skills, the app's loading states |
| known-noise | Which console errors are already there? | issue tracker, existing skills |
| data-rules | Where may it change data, and how is that cleaned up? | project instructions, guardrails |
| evidence | Where do screenshots go? | session scratch directory |
| shortcuts | Is there a faster data check than clicking? | existing skills, API docs |
| design-standards | Is there a reference for judging how a UI change looks? | design specs |

## Lessons to carry

Include only where the slot shows it applies.

- For data checks, one script run in the page returning a compact summary beats
  dozens of clicks.
- Unlisted console noise gets reported as a finding on every run.
- A check worth repeating belongs in the scripted suite. Report candidates.

## Anti-goals

- Not a replacement for the scripted suite.
- No "explore the app" mode.

## Acceptance check

1. The separate-context mechanism exists in this environment, confirmed against
   current documentation.
2. It refuses to proceed without criteria.
3. Addresses, sign-in and data rules are real and sourced.
4. Every invariant can be pointed to.
