# skill-cans

Portable Claude Code skills, stored as concepts instead of finished text.

Think of a can of spray foam insulation. In the can it is compact and has no
shape of its own. Spray it into a wall and it expands to fit whatever is there:
the studs, the pipes, the odd gaps. A skill copied from another project is the
opposite, a rigid panel cut for someone else's wall, and trimming it to fit
always leaves pieces that don't belong. These skills travel as the compact
concept and take their shape from the repo they are opened in: its commands,
its branch rules, its deploy path, its tools.

It is the same idea as carrying dotfiles to a new machine, except that what
arrives adapts to the environment instead of overwriting it.

A **can** describes a workflow compactly: what it is for, the invariants that must
survive, and the questions every environment answers differently. The `unpack`
skill reads a can, surveys the repo it is run in, and writes a skill native to
that repo.

## Layout

- `unpack/SKILL.md`: the user-level skill that expands a can.
- `unpack/cans/`: one file per can.

## Install

```bash
ln -s "$PWD/unpack" ~/.claude/skills/unpack
```

## Use

In any repo:

- `/unpack` lists the cans and whether each is unpacked or stale here.
- `/unpack orchestrate` writes `.claude/skills/orchestrate/` for this repo.

## Writing a can

A can has: intent, assumptions that expire (dated), invariants, slots with where
to look, lessons to carry, anti-goals, and an acceptance check for the generated
skill. It contains no text meant to be copied.

When a project skill learns something general, add it to the can's lessons and
update the `stamped` date.
