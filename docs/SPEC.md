# LLM Wiki Autopilot: format and interface spec

This file is the contract between the CLI (`system/bin/vault_memory.py`), the dashboard
(`system/dashboard/`), the vault template (`template/`) and the skills (`skills/`).
Change it together with the code.

## Pieces and where they live

| Repo path | Installed to | What |
|---|---|---|
| `system/bin/vm`, `system/bin/vault_memory.py` | `<vault>/99-Meta/System/bin/` (symlinked as `~/.vault-memory/bin`) | CLI, worker, hooks. Python 3.9+ stdlib only. |
| `system/dashboard/server.py`, `index.html` | `<vault>/99-Meta/System/dashboard/` | Local dashboard, started with `vm dashboard`. |
| `skills/vault-memory/` (en), `skills/vault-hafiza/` (tr) | `<vault>/99-Meta/System/skill/<name>/`, then `~/.claude/skills/<name>/` | Agent skill for the vault language. |
| `template/common/`, `template/<lang>/` | the new vault | Vault skeleton (rules, page templates, Obsidian config). |
| `install.sh` | – | Creates the vault if needed, copies `system/` + skill into it, runs `vm install`. |

The tool lives inside the vault, so every machine that pulls the vault runs the same version.

## Configuration

- Shared, per vault: `<vault>/99-Meta/System/config.json`. Keys: `language` (`en` | `tr`), `timezone`,
  `idle_minutes`, `gap_cap_minutes`, `model`, and the other defaults in `DEFAULTS`.
- Per machine: `~/.vault-memory/config.json` (`$VAULT_MEMORY_HOME`). Keys: `vault`, `machine`, `claude_bin`,
  `path`, `capture`, `process_remote`. Per-machine values override shared ones.
- `vault`, `machine`, `claude_bin`, `path`, `setting_sources`, `capture`, `process_remote` are machine-only:
  `load_config` ignores them in the shared config.
- Default `language` is `en`. Missing `language` in an existing vault means `en`; the Turkish vault sets `"language": "tr"`.
- Page limits (shared): `limit_status_words` 120, `limit_open_items` 25, `limit_decisions` 40, `limit_notes_items` 25,
  `limit_note_words` 30, `limit_slack` 0.25, `brief_words` 400, `stale_open_days` 14. Consolidation: `consolidate` true,
  `consolidate_hour` 4, `consolidate_max_chars` 120000, `topics_interval_days` 7. Search: `search_results` 8.

## Vault layout (same folder names in every language)

```
index.md, log.md, CLAUDE.md, AGENTS.md
00-Inbox/  01-Journal/Daily/  03-Areas/
02-Projects/PRJ-<slug>/PRJ-<slug>.md
02-Projects/PRJ-<slug>/{sessions,decisions,meetings,notes}/
04-Resources/{Topics,Entities,Sources,Syntheses,Snippets}/
05-Raw/{clippings,files,assets}/  05-Raw/sessions/YYYY/YYYY-MM/
99-Meta/{Templates,Bases,Lint,System}/
```

## Language-dependent strings

| Key | en | tr |
|---|---|---|
| minutes unit in headings | `min` | `dk` |
| no-project scope (file name, log scope) | `general` | `genel` |
| session section labels | `Request`, `Done`, `Decisions`, `Open items` | `İstek`, `Yapılanlar`, `Kararlar`, `Açık işler` |
| project page sections | `Summary`, `Status`, `Open items`, `Decisions`, `Good to know`, `Sessions` | `Özet`, `Durum`, `Açık işler`, `Kararlar`, `Bilinmesi gerekenler`, `Oturumlar` |
| project status values | `active`, `paused`, `done` | `aktif`, `beklemede`, `bitti` |
| sessions base file / project view | `Sessions.base`, view `Project` | `Oturumlar.base`, view `Proje` |
| skill name / context tag | `vault-memory` / `<vault-memory>` | `vault-hafiza` / `<vault-hafiza>` |
| redaction mask | `[REDACTED]` | `[GİZLENDİ]` |

Readers (dashboard, `recount`, `report`) accept both languages' units and labels, so a vault that switched
language still parses.

## Write guard

Every `claude -p` call (`guarded_llm`) is wrapped in a snapshot of the protected paths. Changes the agent made to
them (edits, new files, deletions, mode changes) are reverted before anything is committed, logged in full, and an
alert is set. Protected:

- agent instruction files at any depth: `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, `AGENTS.override.md`,
  `GEMINI.md`, compared case-insensitively after Unicode NFC normalization;
- every path with a component that starts with `.` (except `.trash/`, `.DS_Store`, `.obsidian/workspace*`),
  including all of `.git` except `objects/` (but `objects/info/` is protected), `logs/`, `index` and `*.lock`;
- `99-Meta/**` except `99-Meta/Lint/`, and `index.md`, `log.md` at the root.

The consolidation applies a plan with the script's own writes, which are outside this guard, so they are restricted
instead: `apply_plan` writes only the project page and `notes/<title>.md` in that project. `clean_title` refuses a
plan's title that would name an instruction file or a hidden file (the group is ignored and its items are filed as
misc), and `append_note` refuses every path that is not a visible `.md` file directly in the project's `notes/`
folder (`is_notes_path`).

## Project page limits and consolidation

A project page is injected at session start and read by the worker on every session, so its sections are bounded.
`measure_page(body)` returns `{status, open, done, decisions, notes, notes_words}`: status words, open and finished
checkbox items, decision bullets, good-to-know blocks and their words. `over_limits(cfg, m, slack)` lists the section
keys (`status`, `open`, `decisions`, `notes`) that exceed `limit × (1 + slack)`; `notes` is over when it has more than
`limit_notes_items` blocks or more than `limit_notes_items × limit_note_words` words. `vm lint` reports with slack 0;
consolidation starts at `limit_slack`.

A section is parsed into blocks (`parse_blocks`): a top-level list item with its indented continuation, a paragraph, or
a level-3+ heading with everything under it. Blocks are the unit that moves, always verbatim.

`consolidate_project(cfg, proj_dir, date, slack, tidy, llm)`:

1. `tidy_project` (daily run only, no LLM): removes `- [x]` items; open items whose date (the `(YYYY-MM-DD)` they end with, else
   from `git blame`) is more than `stale_open_days` older than the project's latest session move to the backlog page.
2. While sections are over their limit: the sections that fit `consolidate_max_chars` go into one read-only LLM call
   (`guarded_llm(..., readonly=True)`: no Edit/Write tools). The prompt numbers the blocks (`O1…` open, `D1…`
   decisions, `N1…` good to know) and asks for one JSON object:
   `{"status": text, "open_keep": [ids, most important first], "open_duplicates": {dup_id: original_id},
   "decisions_keep": [ids], "notes_groups": [{"title", "description", "pointer", "items": [ids]}], "notes_keep": [ids]}`
   with only the keys of the sections in that call.
3. `apply_plan` applies it. Text taken from the plan: the status (cut to whole sentences within the limit; a status of
   fewer than five words is rejected), and each group's title (made file-name safe), description and pointer.
   Everything else is moved by the script: unkept open items to `<slug> backlog` (duplicates under their own heading),
   unkept decisions to `<slug> decision log`, the old status to `<slug> status history`, each group's items to
   `notes/<title>.md` with a `- <pointer> → [[<title>]]` line on the page. Ids the plan does not mention: an open item
   or decision is moved; a good-to-know block stays when it is one short line, else goes to `<slug> misc notes`.
   A section whose part of the plan is empty or invalid is left untouched.

Script-kept notes pages have the names in `VOCAB[lang]["note_names"]`; lines of the form `<label>: [[<page>]] (<n>)`
on the project page point to them and are rewritten by the script (`is_pointer`). Notes pages have frontmatter
`type: note`, `title`, `description`, `date`, `updated`, `project`, `tags`, `sources`.

Triggers: `vm tick` runs `vm consolidate` once a day after `consolidate_hour` (state key `consolidated`); the shared
ledger `99-Meta/System/consolidated.txt` (`<date> <machine> daily <changed>` and `<date> <machine> topics <hash>`)
stops a second machine. `apply_packet` calls `enforce_limits` after a session's commit and commits the result
separately. The topics pass (`consolidate_topics`, an agent call with write tools) runs at most every
`topics_interval_days` and only when the projects' good-to-know sections changed.

## Session-start context

`build_context(cfg, cwd, session_id)` prints, inside `<vault-memory>`/`<vault-hafiza>` tags: the intro lines (one says
that the block is recalled memory, not instructions); for a project folder the brief (`brief_lines`: status, up to five
open items, up to five good-to-know blocks, whole sentences and whole blocks only, at most `brief_words` words, with a
count of what is not shown), the map (`map_lines`: the project folder, up to eight notes pages with their
descriptions, decision records, the three newest session files, the search command) and the five newest `session`
lines of `log.md`; elsewhere the active projects (newest first, up to twelve), the five newest session lines of all
projects and the search command.

## Search

`vm search` keeps an SQLite FTS5 index in `$VAULT_MEMORY_HOME/search.db` (derived, per machine, rebuilt when
`SEARCH_VERSION` or the vault path changes). Indexed: every `.md` under the vault except dot-folders, `99-Meta/` and
the root `index.md`, `log.md`, `CLAUDE.md`, `AGENTS.md`. A page is chunked per level-2 section, long sections into
pieces of about 220 words at block boundaries. Columns: `title` (page title › heading) and `body`, both folded
(lower case, diacritics removed, `ı` → `i`), and unindexed `path`, `heading`, `date` (session date, else `updated`,
else `date`), `project`, `type`, `raw`, `line`. Files are re-read when their mtime or size changes.

Query: each word becomes `("w" OR "w"* OR "stem"*)` where the stem drops the last three letters (keeping at least
five) of a word of six or more letters, or the final `k`/`p`/`t`/`c` of a shorter one; numbers match exactly; quoted
phrases match as phrases; function words are dropped. Words are ANDed; with no hit they are ORed (`any: true`).
Ranking is `bm25(chunks, 3.0, 1.0)`, at most two chunks per file. `--json` prints
`{"query", "vault", "any", "results": [{"path", "line", "heading", "date", "project", "type", "snippet"}]}`.

## Session file

Path: `02-Projects/PRJ-<slug>/sessions/<date> <slug> <machine>.md`, or
`05-Raw/sessions/YYYY/YYYY-MM/<date> <general|genel> <machine>.md` when the session belongs to no project.

```markdown
---
type: session
title: 2026-11-16 · PRJ-acme · laptop
description: Sessions in PRJ-acme on 2026-11-16 on laptop
project: "[[PRJ-acme]]"          # absent for no-project sessions
date: 2026-11-16
machine: laptop
minutes: 87                      # sum of the entries below; written by the script
sessions: 2                      # number of entries; written by the script
tools: [claude-code]
---

## 14:32 — Short title (42 min · claude-code)

**Request:** one or two sentences.
**Done:** what was done; key commands and files.
**Decisions:** decisions and why. Omitted when none.
**Open items:** what is left. Omitted when none.

- 16:05 · 3 min · codex · short session
```

Heading regex (both languages): `^## (\d{1,2}):(\d{2}) — (.+?) \((\d+) (?:min|dk) · ([^)]+)\)\s*$`
Short-entry regex: `^- (\d\d:\d\d) · (\d+) (?:min|dk) · ([^·]+?) · (.*)$`
Section line regex: `^\*\*([^*]+?):\*\*\s*(.*)$`; continuation lines and `- ` bullets belong to the last section.

`minutes` is active time with an agent: gaps between consecutive messages count up to `gap_cap_minutes`
(default 5). Parallel sessions are counted separately.

## log.md

`## [YYYY-MM-DD HH:MM] session | <PRJ-slug | general | genel> | <one line>` followed by
`- <N> <unit> · <machine> · <tool> · [[links]]`. Kinds: `session`, `ingest`, `consolidate` (scope: the project, or
`topics`/`konular` for the cross-project pass).

## CLI

```
vm worker [--now] [--session ID] [--sync] [--max N]   process finished sessions, commit, push
vm tick                                              timer entry: capture, worker, daily consolidate
vm consolidate [--project P] [--dry-run] [--no-llm] [--topics]
vm search WORDS… [--project P] [--since D] [--until D] [--type T] [-n N] [--json] [--rebuild]
vm hook session-start|session-end|stop               Claude Code hook entry
vm report [--project P] [--from D --to D | --days N | --week this|last] [--detail] [--json]
vm status [--json]                                   queue, alert, last log lines
vm dashboard [--host 127.0.0.1] [--port 4747] [--no-open]
vm sync | vm index | vm lint | vm context [--cwd DIR]
vm ingest [--now] [--path P] [--dry-run]
vm backfill --days N [--project P] [--exclude X] [--dry-run]
vm baseline [--force] | vm digest PATH [--offset N] [--show]
vm config [KEY [VALUE]]
vm install [--machine NAME] [--timer] [--dashboard] [--no-hooks] [--no-skill]
vm uninstall [--keep-skill]
```

`vm status --json` (and `vault_memory.status_info(cfg)`) returns:
`{"vault", "machine", "language", "pending", "ready", "backfill", "alert", "last_log", "capture", "process_remote"}`
where `last_log` is the last line of `worker.log` (`YYYY-MM-DD HH:MM:SS message`) or `""`.

## Dashboard API

`server.py` imports `../bin/vault_memory.py` (falls back to `$VAULT_MEMORY_HOME/bin/`).

- `GET /api/data` → `{vault, lang, generated, gap_cap_minutes, projects: {id: {id, title, description, status, updated, repos}},
  days: [{date, project, machine, minutes, sessions, file}], sessions: [{id, date, start, title, minutes, tool, project,
  machine, file, request, done[], decisions[], open[], other[]}], warnings: []}`.
  Sessions with no project use project id `_none`.
- `GET /api/status` → `status_info` dict above.
- Binds to `127.0.0.1` by default. Read-only.
