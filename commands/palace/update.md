---
description: Flush current session's learnings into the memory palace wing for the active project
---

You are updating the memory palace wing for the active project. The palace lives at `~/obsidian/projects/`. This command requires an existing wing — it never creates one. Execute every step below in order without asking for confirmation unless you hit an ambiguous case.

---

## Step 1 — Identify the project

Run `~/.claude/hooks/palace-map resolve "$PWD"`. It prints the wing slug from `_mapping.json`, the single source of project identity (first matching glob wins). Empty output → fall back to the last path component of `$PWD` as the project name.

Set `WING=~/obsidian/projects/{project-name}`.

---

## Step 2 — Wing exists?

Run `ls "$WING" 2>/dev/null`. If it does not exist, print exactly this and stop:

```
No palace wing for {project-name} at {WING}.
Run /palace:create first.
```

---

## Step 3 — Stamp current session with project

Find this session's own file by its id, never by recency: with parallel sessions, the most recent
untagged file belongs to another project, possibly another client's. The Bash tool exposes the id
as `$CLAUDE_CODE_SESSION_ID`. On the first turn of a session the `Stop` hook has not written the file
yet, so sync it on demand before looking again:
```bash
SID="${CLAUDE_CODE_SESSION_ID:-$CLAUDE_SESSION_ID}"
if [ -n "$SID" ]; then
  f=$(find ~/obsidian/claude-sessions -name "*-${SID:0:8}.md" 2>/dev/null | head -1)
  if [ -z "$f" ]; then
    VAULT_DIR=~/obsidian python3 ~/.claude/skills/sync-claude-sessions/scripts/claude-sessions -q sync --session-id "$SID"
    f=$(find ~/obsidian/claude-sessions -name "*-${SID:0:8}.md" 2>/dev/null | head -1)
  fi
  echo "$f"
fi
```

No id or still no file → skip the stamp and say so in the final report. Never fall back to another
session's file.

Once found, update the `projects` frontmatter field — replace `projects: []` with:
```
projects:
  - {project-name}
```
If `projects` already has entries, append only if not already listed. Do this silently.

Keep the file's name without `.md` as `SESSION_LINK`, e.g. `[[2026-09-25-82de83a0]]`. Step 7 cites a
`SOURCE` on every entry it writes: `SESSION_LINK`, then `, <commit, PR or ticket>` when the fact came
from one. If no session file was found, `SOURCE` is the external evidence alone, never a guessed
filename.

---

## Step 4 — Load the wing

Read all 6 files in parallel: `readme.md`, `ARCHITECTURE.md`, `BUGS.md`, `CONTEXT.md`, `DECISIONS.md`, `GLOSSARY.md`.

---

## Step 5 — Session brief

Output:

```
## 🏛 Palace Brief: {project-name}

**Focus**: {current focus from CONTEXT.md}

**Blocked**: {blocked items, or "nothing blocked"}

**Open bugs**: {count and top severity, or "none"}

**Security**: {critical issues if any, or "clean"}

**Key gotchas**: {top 2-3 from ARCHITECTURE.md Critical Gotchas}

**Next up**: {next 1-2 items from CONTEXT.md}
```

---

## Step 6 — Recent sessions + Open MRs (append to brief)

Same as `/palace:read` Steps 5–6 (recent sessions table from `claude-sessions/`, open MRs/PRs via git remote: `gh` for GitHub, `~/.claude/tokens/{host}` for GitLab).

---

## Step 7 — Update the wing

Explore the current project state for anything new or changed since the wing was last updated:

1. `git log --oneline -10` — recent commits not reflected in CONTEXT.md
2. `git status` — dirty files signalling in-progress work
3. `git branch --show-current` — matches what CONTEXT.md says?
4. Scan for recently added `TODO`, `FIXME`, `HACK`, `XXX` comments

Then update only what actually changed:
- **CONTEXT.md**: Current Focus, Recent Work table, Next Up, Blocked, and replace `## Open MRs` with the freshly-fetched table from Step 6 (add the section if missing)
- **BUGS.md**: newly discovered or resolved bugs. Every row you add or change ends its
  Description cell with `(SOURCE)`.
- **DECISIONS.md**: any decision inferable from recent commits or code patterns.
  Before appending, check whether a listed decision has been reversed by the code —
  if so, mark it `**Status:** Superseded by [[D-nnn]] (date) — reason` rather than
  leaving it standing next to its replacement.
  Every entry you add or rewrite gets `- **Source**: SOURCE`. A superseding entry carries its
  own; the superseded one keeps its original. Never backfill a source on an entry this run did
  not touch: an unknown origin stays unknown.
- **ARCHITECTURE.md / Critical Gotchas**: any new gotcha surfaced during exploration
- **GLOSSARY.md**: invoke the `domain-modeling` skill against this session's conversation and code changes to spot new or changed domain terms. Write resolved terms into `GLOSSARY.md` using its `## [Term]` / `- **Definition**` / `- **Avoid**` / `- **More info**` format — **not** into `CONTEXT.md`, which in this wing already means "current focus," a different file than domain-modeling's own default glossary location. Append only new/changed terms; leave existing ones untouched unless they've demonstrably changed.
- **`anticipated_queries` frontmatter**: for every doc actually rewritten above, regenerate its
  `anticipated_queries` field to 2-5 short questions reflecting the doc's *new* content — replace
  the list wholesale, don't append to it. Leave `anticipated_queries` untouched in docs this run
  didn't touch.
- **Feature docs go to spine, not to the wing.** Feature depth belongs to spine
  (`<wing>/<repo>/<feature>/`); the wing's root docs hold the cross-cutting view and point at it.
  If this session's work clearly centered on one feature, ask the user whether to capture it as a
  spine doc — don't create one unprompted. On confirmation:
  - Pick the feature folder from `_features.md` (the generated spine index); only create a new
    feature when none matches. Write it through `/spine-capture`.
  - Draft real content from what this session already knows (how it works, decisions, gotchas,
    open questions). No empty headings, no speculative or placeholder content. Tell the user the
    doc was auto-drafted from this session and should be reviewed.
  - Declare its scope, so `/spine-scan` can tell when it goes stale: a frontmatter `date:` set
    to today (`YYYY-MM-DD`), and a `**Files changed:**` line of repo-relative paths
    (`lib/widgets/markdown.dart`, never a bare `markdown.dart`). The scan runs `git ls-files` and
    `git log --since=<date>` on those paths from the repo root, so a bare filename reads as deleted.
  - Refresh the index with `python3 ~/.claude/hooks/spine-palace-link.py {project-name}`, then
    point the relevant root-doc line at the new doc with a wikilink.
  - Never create `features/{feature-slug}.md` in the wing. Existing docs there are legacy:
    update them surgically if they are the ones this session touched, but add nothing new.

Be surgical — only write lines that genuinely changed. Do not rewrite files that are already accurate. Tell the user what was updated and what was already current.

---

## Step 8 — Sync to auto-memory

```bash
python3 ~/.claude/skills/sync-claude-sessions/scripts/palace-to-memory --project {project-name} --force
```

Do this silently — no output to the user unless it errors.
