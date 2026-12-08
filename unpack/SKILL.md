---
name: unpack
description: Expand a portable skill concept (a "can") into a skill written for the current repo - survey the environment, answer the can's questions from what is actually here, and write a native skill with no leftover text from other projects. Use when setting up a workflow skill such as orchestrate in a new or existing repo, or re-expanding one after the can or the repo changed. Arg is the can name; with no arg, list the cans and their status here.
argument-hint: [can-name]
disable-model-invocation: true
---

# Unpack a can into this repo

Can requested: `$ARGUMENTS`

A can is a compact description of a workflow: its intent, the invariants that
must survive, and the questions (slots) each environment answers differently.
Cans live in `${CLAUDE_SKILL_DIR}/cans/`. Your job is to write the skill
this repo would have if someone had written it here from scratch, knowing
everything the can knows.

The can is not a template. Do not copy its sentences, and do not leave
placeholders. A reader of the generated skill should not be able to tell it came
from a can.

## With no argument

List each can in `${CLAUDE_SKILL_DIR}/cans/` with its `stamped` date and its status in this repo:
not unpacked, unpacked (show the stamp date from the skill's `can-stamp.md`), or
stale (the can's date is newer than the stamp). Then stop.

## 1. Read the can

Read `${CLAUDE_SKILL_DIR}/cans/<name>.md` in full. Note its expiring assumptions. If anything in your
current session instructions or tool descriptions contradicts one of them, the
current environment wins. Record the contradiction for the report.

## 2. Survey the environment

Find out what is here before deciding anything. Read, do not guess:

- Project instructions: `CLAUDE.md` at the root and in subfolders, rules files,
  any memory index available to this session.
- Existing skills, commands and agents in `.claude/`, including any skill with
  the same name as the can.
- The task runner (run its help: `make help`, `just --list`, package scripts).
- CI and deploy: workflow files, deploy scripts, what triggers them.
- Git: default branch, recent commit style, hook configuration.
- Tools this session has: browser tools, MCP servers, issue tracker access,
  subagent types and models. The session that later runs the skill may have
  different tools, so mark answers that rest on this session alone as assumed.

Use the "where to look" column of the can's slot table as the checklist. For a
large repo, one Explore agent for the survey is reasonable. Do not fan out more
than that.

## 3. Answer the slots

Build a table: slot, answer, evidence (file and line, or command output). Rules:

- An answer needs evidence from this repo. A command counts only if you saw it in
  the task runner or a script.
- "None" is a valid answer and removes that part of the workflow.
- Carry repo-specific gotchas you find (in an existing skill, CLAUDE.md or
  memory) into the matching slot. They are the most valuable part of the result.
- If a slot cannot be answered from the repo and the answer changes the skill,
  collect it. Ask all such questions in one round, then proceed. Do not ask about
  anything with a sensible default.

## 3a. Run the can's setup, if it has one

A can with `has-setup: true` has a Setup section: questions only the user can
answer, and things to create beyond the skill itself. Ask its questions in the
same round as any unanswered slots. Do what it describes after the answers are
in. Anything created outside this repo (a repository, a remote, a hook in
another clone) needs the user's go-ahead first, with exactly what will be
created. Describe scripts and scaffolding in the can's terms, then write them
for this environment; the can holds no code to copy.

## 4. Deal with what already exists

- **A skill with the same name exists.** Treat it as evidence, not as a draft to
  edit. Pull its repo-specific facts into the slots. Note where it disagrees with
  the can's invariants or expiring assumptions. You will replace it, so list in
  the report what the replacement drops or changes.
- **Other skills cover a slot** (deploy, end-to-end run, local run, debugging).
  The generated skill calls them by name. Do not restate what they contain.
- **A slot needs a capability the repo lacks.** Leave it out of the generated
  skill and list it under gaps in the report. Do not create extra skills unless
  asked.

## 5. Write the skill

Write `.claude/skills/<name>/SKILL.md` following the conventions of the skills
already in this repo (frontmatter fields, tone, length). If the repo has no skills
yet, keep the frontmatter minimal, pre-approve no tools, and mark those choices
as assumed in the report. Requirements:

- Invocation follows the can's `invoked-by` header: `user` means only the user
  can start it, `model` means the agent may reach for it. A user-invoked skill
  may call model-invoked skills, never another user-invoked one.
- It is as short as it can be while carrying every invariant. Prefer a repo fact
  (a command, a path, a rule) to a sentence of explanation, and call another
  skill instead of restating it.

- Every invariant from the can is present, expressed with this repo's commands,
  paths and names.
- Phases follow the can's order. A phase with a "none" slot does not appear.
- Only real commands, files, skills and agents.
- The description says what the skill is for and when not to use it.
- No mention of cans, slots, other projects, or this unpack process.

Then write `.claude/skills/<name>/can-stamp.md` beside it:

```markdown
can: <name>
can-stamped: <date from the can>
unpacked: <today>
```

followed by the slot table from step 3 and any contradicted assumptions. This
file is what a later unpack reads to see what changed. It is not loaded when the
skill runs.

## 6. Check it

Run the can's acceptance check item by item, and fix the skill until every item
passes. Report the check results as they are.

## 7. Report

- The skill written and its path.
- The slot table, with "none" answers and assumed defaults marked.
- What changed compared with a skill it replaced.
- Gaps: capabilities the can expects that this repo lacks.
- Assumptions in the can that the current environment contradicted.
- Lessons found in this repo that are general enough to belong in the can. List
  them only. Do not edit the can.

Leave the files uncommitted unless the user asked for a commit.
