---
can: save-knowledge
stamped: 2026-12-07
invoked-by: model
has-setup: true
---

# save-knowledge

## Intent

Capture something worth keeping (a finding from this conversation, a document
the user points at, how an outside system actually behaves) as a note in a
knowledge base, so the next session or teammate reads it instead of working it
out again. Saving must cost nothing: no review, no pull request, no waiting.

## Assumptions that expire

- Agents do not reliably remember across sessions, so durable facts live in a
  repository every session and person can read. If built-in memory becomes
  shared and trustworthy, this may shrink to an index.
- Agents find knowledge by reading indexes and searching text. If retrieval
  tooling changes, the index rules below may relax.

## Setup

Ask the user which of these applies. This is the one question this can always
asks, because the answer cannot be found in the repo.

1. **Connect an existing knowledge repository.** Get its remote and local path.
   Survey its conventions and follow them; do not impose the practices below on
   a repository that already has its own.
2. **Create a sibling knowledge repository (recommended).** A separate
   repository that holds only knowledge, cloned beside the project. Anyone on
   the team, and any agent, pushes straight to its main branch.
3. **Keep knowledge inside the project repository.** Simplest to find, but every
   note then goes through whatever the project requires for a change. Not
   recommended when the project uses pull requests or runs pipelines on every
   push.

Creating a repository or a remote needs the user's go-ahead, with the name,
owner and visibility stated first. Default to private, with the same audience as
the project.

### When creating a knowledge repository

Build it so an agent can find a note in two or three reads.

- **Front matter on every note.** YAML with at least: title, a one-line summary,
  the date last updated, tags or area, and sources. The summary is what indexes
  show, so it must let a reader decide whether to open the note.
- **An index in every directory, and one at the root.** The root lists the areas
  with a line each. Each directory lists its notes by title and summary. Indexes
  are generated from front matter and never edited by hand.
- **An index script.** It rebuilds every index from front matter and fails,
  naming the file, when a note's front matter is missing or incomplete. Write it
  in whatever the team already has installed, with no dependencies to install.
- **A pre-commit hook** that runs the script and stages the regenerated indexes,
  so an index can never be out of date in a commit. Hooks are not copied by
  cloning: commit the hook to the repository and give one command that turns it
  on, and have the skill check it is on before the first write.
- **Predictable names.** Lowercase, hyphenated file and directory names, one
  topic per note, directories by area.
- **Its own instructions file** stating the scope, the front matter fields, how
  to add a note, and that indexes are generated.
- **No ceremony.** Direct pushes to the main branch, no required reviews, no
  pipeline that can block a note.
- **Not a submodule.** A plain sibling clone. A submodule pins a commit and
  brings the ceremony back.

### Wire it into the project

Whichever option was chosen, the project's instructions file gains a short
section that says:

- where the knowledge base is (local path and, for a separate repository, the
  remote, so a session without the sibling clone can fetch it);
- when to read it: before planning, and before working on an area or outside
  system that is not already familiar;
- how to read it: start at the root index, then the area index, then the note;
- how to add to it: the generated skill.

## Invariants

The clause after the dash is the failure it prevents.

1. **The scope is stated** — a dumping ground nobody trusts. Say what belongs
   and where everything else goes: the project's own behavior, its history,
   personal preferences.
2. **Sources are cited and pinned** — a note nobody can check. URLs with a
   version, commit or date.
3. **Verified and inferred are marked apart** — a guess later treated as fact.
4. **Search before writing; extend before creating** — two notes that
   contradict each other.
5. **Every note is reachable from an index, and the index from the project
   instructions** — knowledge nobody finds.
6. **Opens with what it is and why it matters** — a note that needs a full read
   to judge its relevance.
7. **Correct, do not append** — stale claims beside their corrections. Update
   the date; when a fact changes, change it.
8. **Link large files; never store secrets or personal data** — bloat and leaked
   credentials.
9. **Current before reading, pushed after writing** — working from a stale copy,
   and a note that never leaves one machine. Pull first; commit and push at
   once. If a generated index conflicts, regenerate it; never merge it by hand.
10. **Report the path** — a save the user cannot confirm.

## Slots

| Slot | Question | Where to look |
|---|---|---|
| home | Which setup option, and where is the knowledge base (path, remote)? | ask; then project instructions, sibling directories |
| scope | What belongs, and which other places hold the rest (specs, docs, plans)? | the knowledge base's README, project instructions |
| conventions | Front matter fields, naming, directory areas, index format | existing notes, the knowledge base's instructions |
| index-tooling | Is there an index script and a hook? Is the hook turned on in this clone? | the knowledge repository |
| runtime | What can the index script be written in without installing anything? | the team's toolchain |
| persistence | Which branch, and is a direct push allowed? For an in-repo base, is there a way to skip pipelines for a docs-only change? | branch rules, CI triggers, recent docs commits |
| hooks | Do commit hooks rewrite files? | hook config |
| large-files | What is the rule for binaries and big documents? | ignore rules, existing notes |
| sensitive | What must never be written down, given who can read this repository? | project instructions, repository visibility |
| pointer | Do the project instructions already point here? | project instructions |

## Lessons to carry

Include only where the slot shows it applies.

- A hook that rewrites files aborts the first commit. Re-stage and commit again.
- A docs-only commit should not start a full pipeline if the repo can skip it.
- A separate knowledge repository can have a different audience from the
  project. Check visibility before writing anything about internals.

## Anti-goals

- Not agent memory, and not a place for user preferences.
- Not the project's own specification.
- It does not do the research. It records what was found.
- It does not reorganize an existing knowledge base to match these practices.

## Acceptance check

1. The chosen home exists and the skill can read from and write to it.
2. For a created repository: a note with missing front matter is rejected, and
   committing a new note updates its directory index and the root index.
3. The project instructions point to the knowledge base and say when to read it.
4. The persistence steps match how changes actually land in the chosen home.
5. Every invariant can be pointed to.
