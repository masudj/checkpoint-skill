# checkpoint

A Claude Code skill that saves a **savepoint** of your work — not a release.

When a long session ends, or right before you `/compact`, it writes down what a
fresh session needs to pick the work back up: a state snapshot, a CHANGELOG
entry when something user-facing actually changed, and a ready-to-paste prompt
for the next session.

It reads git. **It never writes to git** — no commits, no pushes, no tags. What
it does is surface the uncommitted work with a suggested grouping and commit
messages, so committing becomes a decision you make on purpose instead of one
you forget.

## Why

Two failure modes eat a session's work:

**The compact.** The context window fills, you compact, and the expensive part —
the finding that took two hours to reach, the thing that's blocked on someone
else, the trap in the build — is gone. The commits survive. The reasoning
doesn't.

**The dirty tree.** Across 78 real checkpoints in 11 repositories, **a third of
them ran with zero commits** — all the session's work was sitting uncommitted.
That work is invisible to `git log`, so any tool that summarizes from the log
alone describes a session in which nothing happened.

This skill reads both: the log *and* the working tree.

## What it writes

| File | When |
|---|---|
| `docs/checkpoints/YYYY-MM-DD-slug.md` | Always. The state snapshot. |
| `docs/checkpoints/README.md` | Always. An index, newest first — so the live checkpoint is findable among forty. |
| `CHANGELOG.md` → `[Unreleased]` / `### YYYY-MM-DD` | Only when something changed for a user of the product. Created if missing — never empty. |
| A continuation prompt | Always, in the chat. Copy it into the next session. |

Nothing else. No commits, no branches, no network.

## Install

Personal, available in every project:

```bash
git clone https://github.com/masudj/checkpoint-skill ~/.claude/skills/checkpoint
```

Or scoped to one project, committed with the repo:

```bash
git clone https://github.com/masudj/checkpoint-skill .claude/skills/checkpoint
```

Restart Claude Code. Run it with `/checkpoint`, or just say "let's checkpoint
this" — the skill triggers on its own before a `/compact`.

## Requirements

None. Git is optional: in a non-repo directory it anchors the range to the
previous checkpoint's date and reads the filesystem instead. A `CHANGELOG.md`
is optional too — it's only touched if one exists or the work warrants one.

## What it looks like

```
Checkpoint — Real content wired into the course player

Wired the catalog to real data and closed the ownership gate.

Written
  docs/checkpoints/2026-08-26-real-content.md
  CHANGELOG.md → [Unreleased], 3 entries
  docs/checkpoints/README.md → index updated

Git — my-app (cwd)
  main · 2 commits not pushed · 14 files uncommitted
  Worth committing:
    src/catalog/*, tests/catalog.test.ts → "feat: catálogo contra datos reales"
    docs/img/                            → "docs: capturas del player"
  Needs your call:
    docs/old-guide.html (1.0 MB) → documents an approach dropped in July
  Do not commit: .env.local, dist/
  In flight: src/experimental/player-v2 — half-migrated, see snapshot

Next step
  Close #142 — the gate still lets a refunded purchase through.
```

Then the continuation prompt, in a code block, last — right where your cursor
is when you go to copy it.

## Output language

The skill file is in English. **The output isn't, necessarily.** It writes the
snapshot, the CHANGELOG and the prompt in the language you're speaking, falling
back to the language already in the repo's `CHANGELOG.md` or `README.md`.

## Design notes

- **A checkpoint is not a release, but everything still gets a date.** Entries
  land under `[Unreleased]`, each checkpoint in its own `### YYYY-MM-DD`
  subsection — `[Unreleased]` means *not shipped yet*, never *undated*. When it
  ships, the block is promoted to a dated release heading with those day
  subsections intact.
- **Skipping the CHANGELOG is a valid outcome.** Docs sessions, research,
  refactors and internal tooling often change nothing observable. Writing an
  entry anyway is how a changelog becomes noise.
- **Each snapshot carries a `head:` SHA in its frontmatter.** That's the anchor
  the *next* checkpoint uses to compute its range — no guessing from file
  timestamps.
- **Uncommitted work is the fragile part.** Commits survive on their own.
  Everything else lives or dies by whether the snapshot mentions it.
- **The work doesn't always happen where you're standing.** If a session edited
  a global skill, a dotfile or a sibling repo, the checkpoint reports that
  location's state too — otherwise it describes a session in which nothing
  happened while the real work sits uncommitted one directory over.

## License

MIT
