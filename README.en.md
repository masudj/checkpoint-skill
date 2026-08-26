# checkpoint

**A [Claude Code](https://claude.com/claude-code) skill that saves the state of your work before you lose it.**

*[Leer en español](README.md)*

### Install — paste this into Claude Code

```
Install the checkpoint skill: clone https://github.com/masudj/checkpoint-skill
into ~/.claude/skills/checkpoint
```

Restart Claude Code and type **`/checkpoint`**. Nothing else to do.

---

You're about to `/compact` (compress the conversation so it can keep going, once the context window
fills up). Or it's eleven at night and you're closing the session. You type
`/checkpoint` and, within a minute, this is written down:

- **Where things stand** — what works, what doesn't yet, what's half-finished.
- **What's left**, in priority order, one line of context each.
- **What you decided and why** — the part no commit ever records.
- **What's uncommitted**, grouped by topic with the commit message already drafted.
- **A prompt ready to paste** into the next session, with the expensive findings flagged so nobody
  re-investigates them.

Tomorrow, or three weeks from now, or in a session that starts with no context at all: you open **one
file** and you're productive again in five minutes.

Without it, what you lose isn't the commits — it's the reasoning that produced them.

## What it writes, and where

| What | Where | When |
|---|---|---|
| **A state snapshot** | `docs/checkpoints/YYYY-MM-DD-slug.md` | Always |
| **An index** of every checkpoint, newest first | `docs/checkpoints/README.md` | Always |
| **A dated CHANGELOG entry** | `CHANGELOG.md` → `[Unreleased]` | Only if something changed for a user |
| **A prompt to paste into the next session** | In the chat | Always |

The snapshot is the centerpiece: it holds what happened, what works and what doesn't, the pending items in priority order,
the decisions made and why, the known debt, and — most important — **a single line naming the next
step**.

It isn't a release. It's a savepoint, like in a video game.

## Why

There are two ways to lose a session's work, and neither feels like a loss at the time.

**The compact.** The context window fills, you compact, and the expensive part is gone: the finding
that took two hours, the thing blocked on someone else, the build trap you already stepped in once.
The commits survive. The reasoning that produced them doesn't.

**The dirty tree.** Across 78 real checkpoints in 11 repositories, **a third were written with zero
commits** — all of that session's work was sitting uncommitted. That work is invisible to `git log`,
so any tool that summarizes from the log alone describes a session in which nothing happened.

This skill reads both: the log **and** the working tree.

## What it does not do

**It never writes to git.** No `commit`, `add`, `push`, `tag`, `stash`, `branch`, or `reset`.

What it does instead is show you the uncommitted work, sorted, with the commits already drafted:
grouped by topic, with a suggested message and the exact paths. Executing them is your call, or your
agent's. That's what turns a checkpoint into the natural moment to decide whether to commit — with
nobody touching your repo on their own initiative.

It sorts every dirty path into four buckets:

- **Worth committing** — finished work that forms a coherent unit.
- **Do not commit** — secrets (`.env`, `*.pem`, `*.key`), build artifacts, scratch files. If it finds
  a tracked secret, that becomes the headline of the report.
- **In flight** — half-done or known-broken. Never proposed for a commit; described in the snapshot
  so the next session knows what it is and whether it should live.
- **Needs your call** — finished work whose *relevance* is in doubt: the artifact of an approach you
  later dropped, a heavy image directory, a document another one already superseded. It doesn't
  commit it, doesn't discard it, and doesn't decide for you.

It also tells you about unpushed commits, without pushing them.

## Install

Personal, available in every project:

```bash
git clone https://github.com/masudj/checkpoint-skill ~/.claude/skills/checkpoint
```

Or scoped to one project, versioned with the repo:

```bash
git clone https://github.com/masudj/checkpoint-skill .claude/skills/checkpoint
```

Restart Claude Code.

## Usage

Type `/checkpoint`, or just say it in your own words: *"let's checkpoint this"*, *"save the state"*,
*"let's get organized before I lose this"*.

If you tell the agent you're about to compact or wrap up, it will usually offer the skill on its own.
What it does **not** do is get in the way: type `/compact` and it compacts — nothing fires
automatically. Worth building the habit of checkpointing first.

## Requirements

None.

**Git is optional**: in a non-repo directory it anchors the range to the previous checkpoint's date
and reads the filesystem instead. `CHANGELOG.md` is optional too — it's only touched if one already
exists, and only created when there's something real to put in it.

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
    src/catalog/*, tests/catalog.test.ts → "feat: catalog against real data"
    docs/img/                            → "docs: player screenshots"
  Needs your call:
    docs/old-guide.html (1.0 MB) → documents the approach dropped in July
  Do not commit: .env.local, dist/
  In flight: src/experimental/player-v2 — half-migrated, see snapshot

Next step
  Close #142 — the gate still lets a refunded purchase through.
```

Then the continuation prompt, in a fenced code block, **last** — right where your cursor lands when
you go to copy it.

## Output language

The skill file (`SKILL.md`) is in English, but **the output isn't**. The snapshot, the CHANGELOG and
the prompt are written in whatever language you're speaking. If that's ambiguous, it matches the
language already in the repo's `CHANGELOG.md` or `README.md`.

## Design notes

- **A checkpoint is not a release, but everything still gets a date.** Entries land under
  `[Unreleased]`, each checkpoint in its own `### YYYY-MM-DD` subsection — `[Unreleased]` means *not
  shipped yet*, never *undated*. When something does ship, the whole block is promoted to a dated
  heading with those day subsections intact.
- **Skipping the CHANGELOG is a valid outcome.** Docs sessions, research, refactors and internal
  tooling often change nothing observable. Writing an entry anyway is how a changelog becomes noise.
- **Each snapshot carries a `head:` SHA in its frontmatter.** That's the anchor the *next* checkpoint
  uses to compute its range — no guessing from file timestamps.
- **The work doesn't always happen where you're standing.** If a session edited a global skill, a
  dotfile or a sibling repo, the checkpoint reports that location's state too — otherwise it
  describes a session in which nothing happened while the real work sits uncommitted one directory
  over.
- **Uncommitted work is the fragile part.** Commits survive on their own. Everything else lives or
  dies by whether the snapshot mentions it.

## License

MIT
