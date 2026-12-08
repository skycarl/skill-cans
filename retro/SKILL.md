---
name: retro
description: After a session that used an unpacked skill, work out what the session taught and where each lesson belongs - the repo's skill, the project instructions, or the can it came from. Use at the end of a session where a workflow skill stalled, needed correcting, or discovered something about the repo. Optional arg names the skill to review; with no arg, review every unpacked skill used this session.
argument-hint: [skill-name]
disable-model-invocation: true
---

# Retro

Skill to review: `$ARGUMENTS`

Skills improve only if what a session learns flows back. Your job is to find
those lessons in this conversation and propose where each one goes. You propose;
the user decides.

## 1. Gather evidence from this session

Only this conversation counts. Look for:

- Places the skill's instructions were wrong, missing or ignored.
- Corrections the user made, and decisions the user had to make mid-run that the
  skill should have settled.
- Facts discovered about the repo: a command that behaves oddly, a hook, a
  limit, a precondition.
- Steps that cost a lot and produced little.
- Steps that worked well for a reason worth keeping.

Read the skill's `SKILL.md` and its `can-stamp.md` beside it, and the can it came
from in `${CLAUDE_SKILL_DIR}/../unpack/cans/`.

If the session gives no evidence, say so and stop. Do not invent lessons.

## 2. Sort each lesson

| It is... | It belongs in... |
|---|---|
| True of this repo, and only matters to this skill | the repo's skill |
| True of this repo, and matters beyond this skill | the project instructions |
| True of the workflow in any repo | the can |
| A one-off | nowhere |

Test for the can: would this have happened in a different repo with different
tools? If you cannot say yes with a reason, it is not a can lesson.

## 3. Propose

For each lesson give: what happened (one line, with where in the session), the
destination, and the exact change. Rules:

- Prefer changing or deleting a line to adding one. Say what the new text
  replaces. A skill that only grows stops being read.
- A can change is one of: a new or reworded invariant (with the failure it
  prevents), a new slot, a lesson to carry, or an expiring assumption that no
  longer holds.
- Text for a can names no project, person, product, address or account. Cans are
  public. State the lesson in general terms.
- If a slot answer in `can-stamp.md` turned out wrong, correct the stamp too.

Present the proposals as a short list and ask which to apply.

## 4. Apply what was approved

- Repo skill, stamp and project instructions: edit in place.
- Can: edit the file and set its `stamped` date to today, so repos that unpacked
  the older version show as stale.

Leave everything uncommitted unless the user asks for a commit. Report what
changed and what was declined.
