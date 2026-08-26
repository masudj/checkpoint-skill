---
name: checkpoint
description: Save a durable savepoint of the current work — a state snapshot in docs/checkpoints/, a CHANGELOG entry when something user-facing changed, and a ready-to-paste prompt for the next session. Use before /compact, when closing a phase or milestone, at the end of a long session, or when the user says "checkpoint", "save the state", "wrap this up", "summarize before compacting". Surfaces uncommitted work so committing becomes a deliberate decision — it reads git, it never writes to it.
user-invocable: true
---

# Checkpoint

A savepoint, not a release. When a chunk of work ends, write down what a fresh
session — yours, or another one after `/compact` (the step that compresses the
conversation so it can keep going) — needs to pick it up without
re-reading everything.

The reader you are writing for is someone with **zero** context who has to be
productive in five minutes.

## When to run

- Right before the user runs `/compact` (or whatever the harness calls compressing
  the context)
- Closing a phase, a milestone, a big feature
- End of a long session with many commits and decisions
- Context is saturated and it's time to compress

Triggers: "checkpoint", "save the state", "let's wrap up", "summarize this for
compacting", "let's get organized before I lose this".

## Hard rules

- **Never write to git.** No `commit`, `add`, `push`, `tag`, `stash`, `branch`,
  `reset`. You *read* git and *report* what deserves a commit. The human — or
  the agent driving you — decides and executes. This is not a limitation to
  apologize for; it's the boundary that makes the skill safe to run anywhere.
- **Git is optional.** Plenty of projects aren't repos. Every git step below
  degrades to a no-git path. Never fail because `git` isn't there.
- **Never invent.** If you don't know what's pending, ask or leave it out. An
  empty section beats a fabricated one.
- **Never rewrite history in the docs either.** Existing CHANGELOG entries and
  older checkpoints are append-only — you add, you don't edit or reorder. The
  one sanctioned exception is promoting the `[Unreleased]` heading to a dated
  release (Step 4), which moves a heading and touches no entry.

## Language

This file is in English. **The output usually is not.** Write the snapshot, the
CHANGELOG entry, the continuation prompt and the final report in the language
the user is speaking. If that's ambiguous, match the language already used in
the repo's `CHANGELOG.md`, then `README.md`. Match the existing file's register
and formatting too — if it has emoji, keep emoji; if it's plain, stay plain.

## Process

### Step 1 — Sense the ground

Never guess the date, and never assume there's a repo.

```bash
date +%F
git rev-parse --show-toplevel 2>/dev/null || echo "NO-GIT"
git status --short --branch 2>/dev/null     # dirty files + ahead/behind
```

Find the previous checkpoint to anchor the range. Sort by **filename**, not by
mtime — an old file edited yesterday is not the latest checkpoint:

```bash
ls -1 docs/checkpoints/*.md 2>/dev/null | sort | tail -1
```

Read its frontmatter. It carries the `head:` SHA this run should start from.
Fall back, in order: the newest `checkpoint-*` tag, then the last 48 hours,
then the last 20 commits.

```bash
git log <anchor>..HEAD --oneline --no-merges
```

**No git?** The range is "everything since the previous checkpoint's date".
Use the files themselves: `find . -newer <last-checkpoint-file> -type f -not -path "*/.*"`.

**Nothing changed since the last checkpoint** — clean tree, no new commits, no
new files? Say so and stop. Don't write an empty checkpoint.

#### Did the work happen in this repo?

Sessions routinely edit things that live outside the current directory: a global
skill or agent under `~/.claude`, a dotfile, a system config, a sibling repo. If
you only look at the cwd, you write a checkpoint describing a session in which
nothing happened, while the real work sits uncommitted somewhere you never
mentioned. That is the exact failure this skill exists to prevent — don't
reproduce it one directory over.

So before writing: list the paths you actually touched this session. For any
that fall outside the cwd repo, check that location's state too.

```bash
git -C <other-path> status --short --branch 2>/dev/null
```

The checkpoint still gets written in the **cwd repo** — that's the project the
user is working in. But the snapshot and the report both carry a section per
repo, each with its own branch, range and dirty state. Say plainly which repo
holds this session's work.

### Step 2 — Read the material

```bash
git log <anchor>..HEAD --pretty=format:"%h %s%n%b%n---" --no-merges
git diff --stat                      # uncommitted, tracked
git status --short                   # includes untracked
```

Group commits by conventional-commit prefix (feat/fix/refactor/docs/chore). If
the project doesn't use them, infer from the message.

The uncommitted diff matters as much as the log. In practice a large share of
checkpoints run on a dirty tree — that work is invisible to `git log` and is
exactly what gets lost. Read it.

### Step 3 — Triage the uncommitted work

This is the step that makes a checkpoint a moment to *consider* committing.
You are not committing. You are handing over a decision that's already made.

Sort every dirty path into four buckets:

**Worth committing** — finished, verified work that forms a coherent unit.
Propose it grouped by topic, one suggested commit message per group, with the
exact paths. Suggested messages follow the repo's existing commit style.

**Do not commit** — flag loudly, never bury:
- Secrets: `.env*`, `*.pem`, `*.key`, `*credentials*`, tokens in plain files.
  If one of these is staged or tracked, that's the headline of your report,
  above everything else.
- Build output and artifacts: `dist/`, `build/`, `.next/`, `node_modules/`,
  `__pycache__/`, coverage reports.
- Scratch, temp, and large binaries that belong in `.gitignore`.

**In flight** — half-done, experimental, or known-broken. It must **not** be
proposed for a commit, and it must be written into the snapshot under "what's
sitting in the working tree", with enough detail that the next session knows
what it is and whether to keep it. This is the single most valuable line in a
dirty-tree checkpoint.

**Needs the user's call** — finished work whose *relevance* is in doubt, which
is not the same as unfinished. The usual shape: an artifact for an approach that
was later abandoned, a heavy asset directory, a document superseded by another
one, something a sibling file already contradicts. Don't commit it, don't
silently drop it, don't decide for them. Name it, say what makes it doubtful,
and put the question in the report. Watch for the tell: a file whose companion
was marked obsolete while it wasn't.

Also report, without acting on it: commits **ahead of the remote**. Unpushed
work looks committed and safe and isn't backed up anywhere.

### Step 4 — CHANGELOG (conditional)

**Nothing user-facing changed? Write nothing.** Sessions of docs, research,
refactors, marketing assets and internal tooling routinely produce zero
CHANGELOG-worthy lines. Skipping is the correct outcome — say so in the report
instead of manufacturing an entry. This check comes first: it also decides
whether the file gets created at all.

**If `CHANGELOG.md` doesn't exist**, create it — but only once you have at
least one entry to put in it. Never create an empty changelog, and never create
one in a project with no product surface (a notes repo, a docs repo, a scratch
directory). Minimum shape:

```markdown
# Changelog

## [Unreleased]

### YYYY-MM-DD
- First entry.
```

**If it does exist**, read it first and match what's there — heading style,
emoji or no emoji, newest-first or oldest-first, language.

#### Every entry carries its date

`[Unreleased]` says *not shipped yet*. It must never mean *undated*. Each
checkpoint gets its own `### YYYY-MM-DD` subsection inside it:

```markdown
## [Unreleased]

### 2026-08-26
- The catalog now shows real prices instead of placeholders.
- Fixed the crash on the Profile tab.

### 2026-08-21
- Search matches words in any order.
```

Newest date first. Re-running checkpoint the same day **extends that day's
subsection** — never add a second one for the same date, and never duplicate a
line already there.

**A checkpoint is not a release.** Entries stay under `[Unreleased]` until
there's real evidence of one: the user says it shipped, a deploy happened, or a
version tag exists. At that point promote the whole block — `## [Unreleased]`
becomes `## YYYY-MM-DD — Release` (or `## [1.2.0] — YYYY-MM-DD` if the repo
uses versions), keeping the date subsections inside it. Then open a fresh empty
`## [Unreleased]` above it. The dates survive the promotion; that's the point of
writing them per-day in the first place.

If the repo's existing file dates its headings some other way, follow the repo.
Matching what's there beats imposing this layout.

#### What gets in

Observable behavior only. Translate the commit into what a person using the
thing would notice.

- `feat: ownership gate en /curso/*/play` → "Courses now require a purchase to
  reach the classroom"
- `fix: ProfileTab crash (React #482)` → "Fixed the crash on the Profile tab"

Drop pure-internal work — refactors with no visible effect, formatting, CI,
dependency bumps — unless it changes observable behavior.

Existing entries are append-only. You add; you never edit or reorder what's
already there.

### Step 5 — Snapshot

`docs/checkpoints/YYYY-MM-DD-short-slug.md`, or `checkpoints/` if the project
has no `docs/`. Create the directory if needed. On a same-day, same-slug
collision, suffix `-v2`, `-v3`.

The frontmatter is what the *next* checkpoint reads to find its range. It is
not decoration — write it even when the body is short.

The template below — and the report template in Step 8 — is a **shape, not a
string**. The frontmatter keys stay in English because the next run parses them;
every heading and label around them gets written in the output language.

```markdown
---
checkpoint: YYYY-MM-DD
head: <HEAD sha, short — omit if no git>
branch: <branch — omit if no git>
---

# Checkpoint — [short session title]

**Range:** `abc1234..def5678` (N commits) · or "no commits — all work is
uncommitted" · or "not a git repo"
**Uncommitted:** N files (see "Working tree" below) · or "clean"

## What happened

- 3-8 concrete bullets, one line each

## Current state

### Working
- ...

### Not yet
- ...

### Working tree
What's sitting uncommitted and what it is. Omit if clean. One sub-block per
repo when the session touched more than one, and say which holds this session's
work versus which is carry-over from earlier ones.
- `path/to/thing` — what it is, whether it's finished, whether it should live.

## Pending, prioritized

### P0 — blocking
1. **Item** — one line of context.

### P1 — important
1. ...

### P2 — nice to have
- ...

## Decisions made

- Decision → why, and what it forecloses later.

## Debt and risks

- Risk — how it bites, how to mitigate.

## Next step

[One concrete sentence for whoever comes back.]
```

The **next step** is the most important line in the file. Everything else is
recoverable from git and the code; that line is not.

### Step 6 — Index

Keep `docs/checkpoints/README.md` current — one line per checkpoint, newest
first, so a fresh session finds the live one instead of guessing from 40 files:

```markdown
# Checkpoints

- **2026-08-26** — [Title](2026-08-26-slug.md) — next: <the next-step line, trimmed>
```

Prepend the new entry.

**Creating the index for the first time in a repo that already has checkpoints:**
backfill every existing file — they're the reason the index is needed. Read the
"next step" line of the three or four most recent ones; for the older ones, the
date and title are enough. Don't open forty files to write forty subtitles.

### Step 7 — Memory (conditional, only if the harness has memory)

Only durable facts that won't show up in git or docs: user preferences, product
and stack decisions and their reasoning, pointers to external resources. Skip
anything specific to this session.

### Step 8 — Report

One block, this order. The continuation prompt goes **last** — it sits right
where the user's cursor is when they go to copy it.

```
Checkpoint — [title]

[One line: what this batch of work was.]

Written
  docs/checkpoints/2026-08-26-slug.md
  CHANGELOG.md → [Unreleased], 3 entries        (or: skipped, nothing user-facing)
  docs/checkpoints/README.md → index updated
  Memory → 2 facts                              (or omit the line)

Git — <repo> (cwd)
  main · 2 commits not pushed · 14 files uncommitted
  Worth committing:
    docs/report.md, docs/img/ → "docs: informe de julio"
    src/parser.ts            → "fix: tolerar CSV sin header"
  Needs your call:
    docs/old-guide.html + docs/img/old/ (1.0 MB) → documents the approach
      dropped on <date>; its .md companion is already marked superseded
  Do not commit: .env.local, dist/
  In flight: src/experimental/ — half-migrated, see snapshot

Git — <other repo> (where this session's work lives)     ← only if it applies
  main · clean · 3 files uncommitted
  Worth committing:
    skills/foo/ → "feat(skills): ..."

Next step
  [One line.]
```

Then the continuation prompt, in a fenced code block, 10-20 lines. If it
doesn't fit on one screen it won't get used. It carries:

1. **Where things stand**, in one line. Anything live with real users goes first.
2. **What to read**: the checkpoint file you just wrote. If the repo has a
   `CLAUDE.md` / `AGENTS.md` with the working protocol, name it — don't restate
   its rules.
3. **The next task**, concrete, with its issue or ticket number.
4. **What's already known and must not be re-investigated** — the finding that
   was expensive to reach. This is the highest-value thing in the prompt and the
   first thing lost to a compact.
5. **What's blocked on someone else**, marked as such so nobody retries it.
6. **Repo traps** that bite from a cold start — only if they aren't already in
   `CLAUDE.md` / `AGENTS.md`.

It does **not** carry: a recap of what was done (that's the snapshot), process
rules written elsewhere, or context the doc already covers.

**If something repeats across checkpoints, it doesn't belong in the prompt** —
it belongs in the repo's `CLAUDE.md` / `AGENTS.md` or in memory. The prompt is for
this time.

## Principles

- **Don't restate git.** The CHANGELOG is user-facing, the snapshot is state,
  git is the technical record. Three different jobs.
- **Write for future-you.** You'll read this with the context gone. Write for
  that person, not for the one who still remembers.
- **Decisions over events.** "We went with Drizzle, because X" outlives
  "installed drizzle-kit". Events are already in the log.
- **Short.** Over ~250 lines, cut. What matters fits on a page.
- **Uncommitted work is the fragile part.** Commits survive on their own.
  Everything else lives or dies by whether this file mentions it.
