---
can: verify-in-browser
stamped: 2026-12-07
---

# verify-in-browser

## Intent

Check a change against its acceptance criteria by driving the real app in a
browser the way a user would, and return a verdict per criterion with evidence.
The work happens in a context of its own that is thrown away afterwards, so the
screenshots and page reads never reach the caller.

This complements a scripted suite. The suite proves that known flows still work.
This proves that the new thing does what was asked.

## Assumptions that expire

- **Browser work is expensive in tokens.** Screenshots and page reads are large,
  which is the reason for the separate context. If that stops being true, this
  can run inline.
- **How a skill gets its own context.** At the stamp date a skill can declare in
  its frontmatter that it runs in a forked context, and a caller can also hand it
  to a subagent. Check what the current environment offers and use that.
- **A separate context has no history.** Everything the verifier needs arrives in
  its argument.

## Invariants

1. **Separate, disposable context.** Only the report comes back. No screenshots,
   page dumps or tool logs are returned to the caller.
2. **The input is a self-contained brief.** What changed, the list of acceptance
   criteria, where to look, and which role to sign in as. If the criteria are
   missing, return and ask for them. Do not fall back to clicking around.
3. **One verdict per criterion.** Pass, fail, or could not verify, each with
   evidence: a screenshot path, the text observed, a console or network error.
4. **Look beyond the happy path.** Check the empty, loading and error states the
   change touches, and check the console and failed requests on the affected
   screens.
5. **Black box.** Judge what the app does. Do not read the diff to decide what is
   correct, and do not fix anything.
6. **One browser, one agent.** Work in a tab of its own and leave the user's tabs
   alone. Never run alongside another browser-using agent.
7. **Environment rules are explicit.** Which environments it may sign in to,
   where it may change data, and where it must stay read-only or ask first. Data
   it creates is cleaned up or listed in the report.
8. **Evidence goes outside the repo.** Screenshots are saved to a temporary
   location and the report lists the paths.
9. **Bounded.** After a few failed attempts at the same browser action, report
   blocked with what was tried. No retry loops.
10. **The report is short and complete.** Verdicts, issues with steps to
    reproduce, and what was not checked and why.

## Slots

| Slot | Question | Where to look |
|---|---|---|
| browser-tool | Which browser automation is available, and how is it started? | this session's tools, existing skills |
| isolation | How does this skill get its own context here? | current skill and subagent documentation, existing skills |
| addresses | Where does the app run (local, deployed), and which is the default target? | CLAUDE.md, existing skills, memory |
| sign-in | How does it sign in, and which test accounts or roles exist? | CLAUDE.md, env example files, memory |
| ready-signals | How can it tell a page has finished loading? | existing skills, the app's own loading states |
| known-noise | Which console errors or warnings are already there and should be ignored? | memory, issue tracker, existing skills |
| data-rules | Where may it create or change data, and how is that cleaned up? | CLAUDE.md, guardrails in deploy or test scripts |
| evidence | Where should screenshots be saved? | session scratch directory, repo ignore rules |
| shortcuts | Is there a faster way to check data than clicking, such as an authenticated request made from the page? | existing skills, API docs |
| design-standards | Is there a design reference the look of a UI change should be judged against? | design or UI specs |

## Lessons to carry

Include each one only where its slot shows it applies here.

- A verifier told only "check it works" runs one check and reports success. The
  criteria list is what prevents that.
- For data checks, one script run in the page that returns a compact summary
  beats dozens of clicks and reads.
- If known console noise is not listed, every run reports it as a finding.
- A check worth repeating belongs in the scripted suite. List such candidates in
  the report.

## Anti-goals

- Not a replacement for the scripted suite.
- Not something the main agent does inline for anything beyond one quick look.
- No general "explore the app" mode.

## Acceptance check

1. The generated skill runs in a separate context using a mechanism that exists
   in this environment, confirmed against current documentation.
2. It refuses to proceed without acceptance criteria.
3. The addresses, sign-in method and data rules are real and sourced.
4. The report format has a verdict per criterion and an evidence path for each.
5. Every invariant above can be pointed to in the text.
