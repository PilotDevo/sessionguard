# SessionGuard

**A system-level daemon that keeps AI coding sessions intact when your projects move.**

> **Archived (2026-12-08). SessionGuard is unmaintained and this repository is read-only.**
>
> - **Do not use it with Codex.** Codex now indexes sessions in versioned SQLite databases and
>   compresses its rollouts with zstd. SessionGuard sees almost none of a Codex user's sessions,
>   and its Codex re-key rewrites rollout files without updating Codex's own index, which
>   leaves the two out of sync.
> - **Why it was archived:** after eleven weeks of running daily on the author's machines, the
>   daemon had not handled a single real project move. The moves that did happen were of Codex
>   projects it could not see. Keeping up with Codex's private storage format at Codex's release
>   pace is not worth it.
> - **What to use instead:** in Claude Code, `/resume` then Ctrl+A lists sessions from every
>   project and reopens one whose folder is gone in the current directory. In Codex,
>   `codex resume --all` turns off the folder filter.
> - The last release, v0.11.1, stays on GitHub Releases and the Homebrew tap. Every version
>   has been yanked from crates.io, so `cargo install sessionguard` no longer works. Its
>   Claude Code and OpenCode re-key (`sessionguard rekey --tool claude_code` or
>   `--tool opencode`) still worked on 2026-12-08. Use it at your own risk.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Rust](https://img.shields.io/badge/Rust-1.85%2B-orange.svg?logo=rust)](https://www.rust-lang.org)
[![Built with Tokio](https://img.shields.io/badge/async-Tokio-blue.svg)](https://tokio.rs)
[![SQLite](https://img.shields.io/badge/storage-SQLite-003B57.svg?logo=sqlite)](https://www.sqlite.org)
[![Platform: macOS | Linux](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-lightgrey.svg)]()
[![Conventional Commits](https://img.shields.io/badge/commits-Conventional-FE5196.svg?logo=conventionalcommits)](https://conventionalcommits.org)

> **Status: v0.11.1** — v0.11 makes SessionGuard safe to actually run. An audit found it had never reconciled a real session on the author's own machines: there was no way to autostart it on macOS, `init` proposed watching all of `/Users`, and the daemon treated every file rename — every git commit, editor save and build — as a project move, spending ~1.2 s and ~3.9 GB per event. Now `init` picks the folders your projects live in, `sessionguard service install` runs the daemon at login on macOS and Linux, the daemon acts only on directories that are (or contain) projects it knows — including whole folders of them — and planning a re-key reads bounded memory. v0.10 added **local observability** (`status --deep`, `log --activity`) so you can see whether it is doing anything; v0.9 shipped **store re-keying** so sessions follow a moved project; v0.8 made session storage **data, not code**. v0.4 shipped **Migrate**; v0.5 **self-update**. Still alpha — use it, report issues. See [ROADMAP.md](ROADMAP.md) for what's next.

---

## The Problem

Modern developers use AI coding assistants daily — Claude Code, Cursor, Gemini Code Assist, Windsurf, Codex, and more. Each of these tools generates session state: context files, project configs, conversation history, and cached embeddings that live alongside your code.

**But none of them survive a `mv`.**

Rename a project folder? Your Claude sessions are orphaned. Restructure a monorepo? Cursor loses its context. Move a project to a new drive? Every tool forgets everything.

There is no system-level awareness that AI session state is a first-class artifact worth preserving.

**SessionGuard fixes this.**

## What It Does

SessionGuard is a lightweight filesystem daemon that:

- **Watches** for project directory moves, renames, and restructuring events
- **Detects** AI tool session files across all major coding assistants
- **Reconciles** broken paths, symlinks, and internal references when projects move
- **Preserves** your accumulated AI context so you never start from zero
- **Stays out of your way** — two commands to set up (`init`, then `service install`), then it runs quietly in the background and ignores the churn of normal work (editor saves, git, builds)

## Supported Tools

Tool support is defined via runtime-loaded TOML patterns — add new tools without recompiling.

Four support levels today:
- **Reconcile** — when a project moves, SessionGuard points the tool's sessions at the new path, atomically and reversibly. Two mechanisms, because tools split into two kinds: **store re-keying** (v0.9) for tools whose sessions live in a home-dir store keyed by absolute project path — the store directory is renamed and the path recorded inside the session files is rewritten — and **in-project rewriting** (v0.1) for tools that embed the path in a file inside the project. Every built-in with a `[tool.session_store]` gets the first; the second is **verified against a real tool's file layout only for the synthetic tool the `dogfood.sh` smoke test declares** (see below).
- **Census** — the tool's sessions live in a home-dir store (not inside the project) that SessionGuard knows how to read via a declared `[tool.session_store]` binding (one of three data-bound layouts — `encoded_dir`, `jsonl_field`, `sqlite_column` — see [`docs/design/session-store-model.md`](docs/design/session-store-model.md)); `sessionguard sessions` groups and reports on them, including orphan detection.
- **Migrate** — the tool stores session data in the user's home directory; SessionGuard can relocate that home-dir store to a new disk/path and repoint the tool (symlink, config edit, or env override), reversibly. This is the v0.4 `migrate` capability — see [Migrate](#migrate-relocate-a-tools-home-dir-data) below.
- **Detect** — SessionGuard recognises the project as using the tool but doesn't rewrite, census, or migrate it yet.

| Tool | Session Artifacts | Support |
|------|------------------|---------|
| **Claude Code** | `.claude/`, `CLAUDE.md`, `.claudeignore` (home store: `~/.claude/projects`) | ✅ Reconcile (re-key) + Census + Migrate |
| **Cursor** | `.cursor/`, `.cursorignore`, `.cursorindexingignore` | 🔍 Detect *(a `path_fields` reconcile target is declared but its file was not found on a real install — unverified)* |
| **Windsurf** | `.windsurf/`, `.windsurfrules`, `.windsurfignore` | 🔍 Detect *(reconcile target unverified — same caveat as Cursor)* |
| **Gemini CLI** | `.gemini/`, `GEMINI.md`, `.geminiignore` | 🔍 Detect *(a previously declared reconcile field was confirmed not to exist on real installs and was removed; no home-dir store declared)* |
| **Aider** | `.aider.chat.history.md`, `.aider.conf.yml` | 🔍 Detect *(text-adapter reconcile target is a real filename but unverified end-to-end)* |
| **Codex (OpenAI)** | `AGENTS.md`, `.codex/` (home: `~/.codex`, `CODEX_HOME`; sessions: `~/.codex/sessions/**/*.jsonl`) | ✅ Reconcile (re-key) + Census + Migrate |
| **OpenCode** | `AGENTS.md`, `opencode.json(c)`, `.opencodeignore` (home: `~/.local/share/opencode/opencode.db`) | ✅ Reconcile (re-key) + Census + Migrate |
| **GitHub Copilot** | `.github/copilot-instructions.md` | 🔜 Planned |
| **Continue.dev** | `.continue/`, `config.json` | 🔜 Planned |
| **Custom / Other** | User-defined patterns via config TOML | ✅ Supported |

None of the built-ins above ships a *verified in-project* reconcile target —
see [`docs/design/session-store-model.md`](docs/design/session-store-model.md)
for the audit that found this and the honesty patch that followed (fictional
`path_fields` on `claude_code` and `gemini_cli` removed rather than left as a
silent no-op). That audit is also what motivated **store re-keying** in v0.9:
for these tools the in-project file was never where the path lived, so
reconciling them means re-keying the home-dir store instead. See
[Re-key](#re-key-make-sessions-follow-a-moved-project).

> **Tool authors:** We'd love your help defining the canonical session artifact list for your tool. See [Contributing](#contributing).

## How It Works

```
┌─────────────────────────────────────────────────────────┐
│                    SessionGuard Daemon                   │
│                                                         │
│  ┌──────────┐   ┌──────────────┐   ┌────────────────┐  │
│  │ Watcher  │──▶│   Detector   │──▶│  Reconciler    │  │
│  │ (notify) │   │ (tool TOML)  │   │ (path rewrite) │  │
│  └──────────┘   └──────────────┘   └────────────────┘  │
│       │                                     │           │
│       ▼                                     ▼           │
│  ┌──────────┐                     ┌────────────────┐    │
│  │ Registry │                     │  Event Log     │    │
│  │ (SQLite) │                     │  (structured)  │    │
│  └──────────┘                     └────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

1. **Watcher** — Listens for filesystem events (FSEvents on macOS, inotify on Linux) targeting registered project roots via the [notify](https://crates.io/crates/notify) crate.
2. **Detector** — Maintains a registry of AI tool session patterns loaded from TOML at runtime. When a move/rename event fires, it identifies which session artifacts are affected.
3. **Registry** — A lightweight SQLite database mapping project roots to their associated session artifacts and tool configurations.
4. **Reconciler** — Uses format-aware adapters (JSON, TOML) to surgically rewrite only the targeted path field in session artifacts, leaving other content untouched.
5. **Event Log** — Structured SQLite log of all reconciliation actions for auditability and undo capability.

## Quick Start

### Homebrew (macOS)

```bash
brew tap PilotDevo/tap
brew install sessionguard
```

### Shell installer (Linux & macOS)

```bash
curl -fsSL https://raw.githubusercontent.com/PilotDevo/sessionguard/main/install.sh | sh
```

Auto-detects your OS and architecture, downloads the right pre-built binary, and installs to `/usr/local/bin` (or `~/.local/bin` as fallback).

### Cargo (any platform with Rust)

Every version was yanked from crates.io on 2026-12-08, so `cargo install sessionguard` fails.
Install the last release from its git tag instead:

```bash
cargo install --git https://github.com/PilotDevo/sessionguard --tag v0.11.1 --locked
```

### Build from source

```bash
# Requires Rust 1.85+
git clone https://github.com/PilotDevo/sessionguard.git
cd sessionguard
cargo install --path .
```

### Set it up (macOS and Linux)

```bash
sessionguard init --dry-run      # preview: which folders it will watch
sessionguard init                # write them to the config
sessionguard service install     # run the daemon now and at every login
sessionguard status --deep       # confirm it is running AND doing its job
```

`init` watches the top-level folders under your home where your projects live
(for example `~/Droco`), found from AI-tool files *and* from your assistants'
session history — never your whole home directory. `service install` writes a
launchd agent on macOS or a systemd user unit on Linux, pointing at the binary
you ran it with, and works the same whether you installed with Homebrew,
`cargo install`, or `install.sh`. Without it, `sessionguard start` runs only
until you log out. `sessionguard service uninstall` removes it.

### Basic usage

```bash
# First-run setup: find your projects and configure watch roots
sessionguard init                        # scan ~ for projects, write watch_roots
sessionguard init --dry-run              # preview without writing config

# Run the daemon at every login (launchd on macOS, systemd on Linux)
sessionguard service install
sessionguard service status              # installed? loaded? running?

# Or start it just for this session (backgrounds; logs to <data-dir>/daemon.log)
sessionguard start
sessionguard start --foreground          # run attached instead
sessionguard logs --follow               # tail the daemon log

# Register a specific project root (notifies a running daemon)
sessionguard watch ~/projects/my-app

# Recursively discover existing AI sessions under a directory
sessionguard scan ~/projects             # recurses (default depth 4)
sessionguard scan ~/work --depth 6

# Per-project session census across home-dir stores (Claude Code, Codex, OpenCode)
sessionguard sessions                    # grouped by project; flags ORPHANED groups
sessionguard sessions --orphans          # only sessions whose project dir is gone
sessionguard sessions --format json      # what the dashboard's Activity tab consumes
sessionguard sessions --tool codex       # only groups with sessions for one tool
sessionguard sessions --project ~/work/x # only the group for one project dir

# Census an arbitrary root instead of $HOME — e.g. a mounted or rsync'd home.
# Note: orphan status is not evaluated for a foreign root, since orphan
# detection requires knowing which projects still exist on the machine the
# sessions came from. Use `--host` or `--all-hosts` for cross-machine orphan
# detection (they compute the verdict on the host where sessions live).
sessionguard sessions --home /mnt/old-mac-home

# Census one or every configured fleet host over ssh (see [[hosts]] below).
# Read-only: the only remote commands run are `--version` and
# `sessions --format json`. Orphan status always comes from the host the
# sessions live on — it is never re-derived against this machine's filesystem.
sessionguard sessions --host build-server
sessionguard sessions --all-hosts        # this machine + every configured host

# Check status of tracked projects + daemon state
sessionguard status
sessionguard status --format json        # machine-readable

# Inspect registered tool patterns (built-in + user + project)
sessionguard tools list
sessionguard tools list --verbose        # include session_patterns + path_fields
sessionguard tools list --format json    # full structured output

# See what would happen if you moved a project (dry run)
sessionguard simulate mv ~/projects/old-name ~/projects/new-name

# View reconciliation history
sessionguard log --last 20
sessionguard log --format json

# Reverse reconciliation actions or a completed migration (undo)
sessionguard undo                        # undo the most recent pending migration, else last reconciliation
sessionguard undo --last 5               # undo the five most recent reconciliations
sessionguard undo --id 42                # undo a specific reconciliation event
sessionguard undo --migration 3          # reverse a specific migration (id from `log`)
sessionguard undo --dry-run              # preview without writing

# Diagnose common issues
sessionguard doctor

# Generate shell completions
sessionguard completions zsh > ~/.zfunc/_sessionguard
```

### Re-key: make sessions follow a moved project

Claude Code, Codex and OpenCode keep **no project path inside your project**.
They key their sessions by absolute path from a store under `$HOME` — Claude
Code names a directory after the path, Codex records a `cwd` field, OpenCode
stores a column. So when a project moves, rewriting files inside the project
reconciles nothing for them: every session stays keyed to the old path and
shows up as an orphan.

The daemon re-keys automatically on a move. When a project moved *without* the
daemon watching — the usual case for history that predates installing
SessionGuard — do it by hand:

```bash
# See what's stranded
sessionguard sessions --orphans

# Preview exactly what would change — nothing is written
sessionguard rekey ~/old/path ~/new/path --dry-run

# Apply it
sessionguard rekey ~/old/path ~/new/path

# Changed your mind
sessionguard undo
```

A dry run states the real blast radius before anything is written:

```
claude_code: 2 action(s)
  - rename store dir ~/.claude/projects/-Users-you-old-path -> -Users-you-new-path
  - rewrite 8279 path reference(s) in ~/.claude/projects/-Users-you-new-path/<session>.jsonl
codex: 1 action(s)
  - rewrite 5 path reference(s) in ~/.codex/sessions/2026/07/04/rollout-….jsonl

--dry-run: nothing changed.
```

Notes on what it will and won't do:

- **It refuses rather than guesses.** If the destination store already exists,
  re-keying would merge two projects' histories with no way to separate them
  again — so it stops and says so. Same for a session database locked by a
  running tool: quit the tool and retry.
- **Stores are independent.** A refusal on one tool is reported and the others
  still proceed; re-keying two of three beats re-keying none. A failure
  partway through one store rolls *that store* back, so none is left half-done.
- **Folders carry their projects.** Moving a folder moves every project in
  it, and so does re-keying one: `sessionguard rekey ~/junk/rndm
  ~/junk/legal` re-keys each project that was under `~/junk/rndm`, as a single
  undo. The daemon does the same when you move a folder while it's watching.
- **Only the key moves.** Path references inside message bodies (a file you
  edited at the old path) are left alone — they are a record of what happened,
  not a key. Sessions belonging to *other* projects are never touched, even if
  they mention the moved path. Matching is whole-token, so `/work/app` never
  rewrites inside `/work/app-two`.
- **History follows; per-project tool settings don't (yet).** Claude Code keeps
  per-project trust, approved tools and MCP servers in `~/.claude.json`, and
  Codex keeps trust levels in `~/.codex/config.toml` — both keyed by the
  project's path, and neither is re-keyed. After a move your session history
  is there, but the tool may ask you to trust the folder again and per-project
  MCP servers need re-adding.
- **It is reversible.** Every re-key is recorded; `sessionguard undo` (or
  `undo --rekey <id>`) reverses it. A re-key → undo round trip on a real 27 MB
  Claude Code transcript leaves the store byte-for-byte as it was.

### Migrate: relocate a tool's home-dir data

Some tools (Codex, OpenCode) keep their session data in your home directory,
not inside the project. `sessionguard migrate` moves that store to another
disk or path and repoints the tool at it — preserving the original and
recording a **reversible** migration.

```bash
# See what's migratable, where it lives, how big it is (read-only)
sessionguard inventory
sessionguard inventory --format json

# Preview every stage of a migration without touching the filesystem
sessionguard migrate opencode --to /mnt/fastpool/opencode --dry-run

# Run it for real. The original is preserved at <src>.migrated-<unix>;
# the tool is repointed (symlink / config edit / CODEX_HOME override).
sessionguard migrate opencode --to /mnt/fastpool/opencode

# Changed your mind? Reverse it (source restored, copy removed).
sessionguard undo                        # the most recent migration
sessionguard undo --migration 3          # a specific one (id from `sessionguard log`)

# Confident it stuck? Reclaim the preserved originals' disk space.
sessionguard migrate-cleanup                    # report what's reclaimable (safe)
sessionguard migrate-cleanup --execute          # delete the preserved originals
```

SessionGuard never auto-deletes the source — `migrate-cleanup --execute` is the
only command that removes a preserved original, and doing so makes that
migration un-undoable (the live data at the destination is untouched). See
[`docs/history/migrate.md`](docs/history/migrate.md) for the full design.

### Update

Keep SessionGuard current — handy across a fleet of machines.

```bash
# Is a newer release out? (read-only; exits non-zero if behind)
sessionguard update --check

# Upgrade to the latest release
sessionguard update

# Preview, or pin a specific version
sessionguard update --dry-run
sessionguard update --to v0.6.2
```

`update` self-replaces a standalone install (the `install.sh` target) — it
verifies the download against the release `SHA256SUMS` (refusing on mismatch),
keeps the previous binary at `<bin>.bak-<version>` for rollback, and restarts a
running daemon. If you installed via **Homebrew** or **cargo**, it defers to
`brew upgrade` / `cargo install --force` rather than fighting the package
manager. Installing a version *older* than the one running is refused unless
you pass `--allow-downgrade`. See
[`docs/history/update.md`](docs/history/update.md) for the design.

### Configure

SessionGuard works out of the box for common setups. For custom configuration:

```toml
# ~/.config/sessionguard/config.toml

# Directories to watch (defaults to ~/projects, ~/repos, ~/code, ~/dev)
watch_roots = [
    "~/projects",
    "~/work",
    "/mnt/dev"
]

# How aggressively to watch (battery-friendly by default)
watch_mode = "balanced"  # "aggressive" | "balanced" | "passive"

# Custom tool definitions (loaded at runtime, no recompile needed)
[[tools]]
name = "my-internal-tool"
display_name = "My Tool"
session_patterns = [".mytool/", "mytool.config.json"]
on_move = "rewrite_paths"

[[tools.path_fields]]
file = "mytool.config.json"
field = "project_root"
format = "json"

# Fleet hosts this machine can census over ssh (`sessionguard sessions
# --host <name>` / `--all-hosts`). Each host must be reachable with
# key-based, non-interactive ssh (BatchMode) and run sessionguard 0.7.0+.
# Read-only: the only commands ever run there are `--version` and
# `sessions --format json` — never anything that mutates.
[[hosts]]
name = "build-server"
ssh = "me@192.0.2.10"

[[hosts]]
name = "workstation"
ssh = "me@workstation.local"
# The remote command runs through that host's NON-interactive shell, whose
# PATH often lacks Homebrew's or cargo's bin dir. If `--host workstation`
# reports `remote command exited 127`, name the binary explicitly:
binary = "/opt/homebrew/bin/sessionguard"
```

`name` is how you refer to the host (`local` is reserved for this machine);
`ssh` is passed to `ssh` verbatim, so anything your `~/.ssh/config` resolves
works. Hosts are censused in `BatchMode`, so key-based auth must already be
set up — SessionGuard never prompts for or stores a password.

Tool patterns can also be placed as individual TOML files in `~/.config/sessionguard/tools/`.

## Dashboard

A lightweight **read-only** local web UI lives in `tools/dashboard/app.py`.
It shows tracked projects, reconciliation events (live + undone), session
stores in `~/.codex`, `~/.claude/projects`, `~/.local/share/opencode`,
and every registered tool pattern. Zero dependencies beyond the Python
standard library — no `pip install`, no `npm`, no build step.

```bash
python3 tools/dashboard/app.py               # localhost:8787
python3 tools/dashboard/app.py --host 0.0.0.0 --port 8787   # LAN access
```

The dashboard opens the SQLite registry with `mode=ro` and talks to
the daemon only via `sessionguard tools list --format json` — no write
paths. Action controls (click-to-undo, click-to-migrate) are intentionally
deferred until the underlying CLI commands they'd drive are fully
designed; see [ROADMAP.md](ROADMAP.md) for later plans.

See [`tools/dashboard/README.md`](tools/dashboard/README.md) for a
systemd `--user` unit if you want it persistent.

## Architecture Decisions

### Why a daemon?

File moves are atomic OS-level events. If we only ran on-demand, we'd have to diff the entire filesystem to figure out what changed. A lightweight daemon catches events in real-time with negligible overhead.

### Why Rust?

SessionGuard needs to be:
- **Fast** — filesystem event processing can't introduce latency
- **Low memory** — it's a background daemon, not a foreground app
- **Cross-platform** — developers use macOS, Linux, and Windows
- **Reliable** — corrupting session state is worse than losing it

### Why SQLite for the registry?

It's the right tool for a single-writer, multi-reader local database. No network. No setup. Battle-tested. The entire registry for thousands of projects fits in a few MB.

### Why runtime TOML patterns?

AI tools evolve fast. New tools appear constantly. By defining tool patterns as data (TOML files) rather than code, anyone can add support for a new tool by dropping a file in their config directory — no recompilation, no PRs required.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the full living document. Short form:

**Shipped** *(v0.1 – v0.6.x)*
- Full watcher → detector → reconciler pipeline, verified end-to-end on
  macOS + Linux with real-data dogfooding (not just unit tests)
- Seven built-in tool patterns
- `sessionguard undo` backed by an append-only event log
- Adapter-based rewriting (JSON, TOML, text fallback) with prefix-safety
  guarantees — `/home/me/code` never rewrites inside `/home/me/code-backup`
- `--format json` on `status`, `log`, `tools`, and `inventory` for tooling
  integration
- **v0.4 "Migrate"** — the thesis shift from *"watches for moves"* to *"moves
  AI dev environments between disks without breaking them"*: `inventory`,
  `migrate <tool> --to <path>` (a nine-stage state machine with quiesce →
  copy → verify → rewrite → validate → retain), fully reversible via
  `undo`, and `migrate-cleanup` to reclaim preserved originals. Dogfooded on a
  multi-GB OpenCode store → fast pool. The source is never auto-deleted.
- **v0.5 "Update"** — `sessionguard update [--check]`: checksum-verified,
  rollback-safe self-update from GitHub releases that defers to brew/cargo
  and refuses dev builds; releases publish a `SHA256SUMS` asset verified by
  both `install.sh` and the updater
- **v0.5.2–v0.6.x hardening arc** — a whole-codebase audit fixed and shipped:
  atomic session-file rewrites, brick-proof update swaps, race-free daemon
  lifecycle with PID-identity checks, real background `start`, an
  un-home-locked watch model with live SIGHUP reload, `init` onboarding,
  recursive `scan --depth`, `logs --follow`, boundary-safe text rewrites,
  per-file migrate verification, and full-graph `export`/`import` (v2 format)
- Read-only local dashboard (`tools/dashboard/`)
- CI matrix on Ubuntu + macOS: fmt, clippy, MSRV, cargo-deny (incl. RustSec
  advisories), coverage baseline, release-metadata consistency gate, and
  three e2e dogfood smokes (reconcile, migrate → undo, self-update)
- Homebrew tap + crates.io publishing, both automated on release
  (see [`docs/ops/homebrew-tap-token.md`](docs/ops/homebrew-tap-token.md)
  for the one-time `HOMEBREW_TAP_TOKEN` setup that activates the tap update)
- **v0.7 "Sessions"** — `sessionguard sessions`: a per-project census across
  the home-dir stores with orphan detection, now the source behind the
  dashboard's Activity tab
- **v0.8 "Session-store model, wave 1"** — session storage becomes data: a
  `[tool.session_store]` schema (three layout kinds — `encoded_dir`,
  `jsonl_field`, `sqlite_column`) drives `sessions.rs` instead of hardcoded
  paths; three-state decode confidence (`exact`/`inferred`/`unresolved`)
  makes deleted Claude Code projects detectable as orphans for the first
  time; `sessions --home <path>` census an arbitrary root; `sessions --host
  <name>` / `--all-hosts` census a fleet over ssh with origin-host orphan
  verdicts; an honesty patch removed `claude_code`/`gemini_cli`
  `path_fields` that named fields absent from real installs

**Next**
Cross-machine session **handoff** — resume the same session on another machine
(design draft in [`docs/design/handoff.md`](docs/design/handoff.md)); btrfs
snapshot integration for the migrate Snapshot stage; tool pattern library
(community contributions); Tauri-based local UI; Windows support. See
[ROADMAP.md](ROADMAP.md).

## Project Philosophy

- **Vendor-neutral.** SessionGuard doesn't favor any AI tool. The tool pattern registry is community-maintained and extensible.
- **Non-invasive.** It never modifies your code. It only touches AI tool session artifacts, and logs every change it makes.
- **Undo-friendly.** Every reconciliation *and every migration* is recorded in an append-only event log. `sessionguard undo` restores the previous state — for reconciliations (`--last N`, `--id <n>`) and for completed migrations (`--migration <id>`), with `--dry-run` to preview. Idempotent — already-undone events won't re-undo. A migration's source is never deleted, so even a failed undo leaves recoverable data.
- **Privacy-first.** SessionGuard never reads your code or session *contents*. It only tracks file paths, timestamps, and structural metadata. Nothing leaves your machine.
- **Unix philosophy.** It does one thing well. It watches for moves and fixes session paths. That's it.

## Contributing

SessionGuard is MIT-licensed and contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide.

### High-Impact Contributions

- **Tool pattern definitions** — Add TOML files to `src/tools/builtin/` for new AI tools
- **Platform support** — Especially Windows filesystem watching
- **Reconciliation logic** — Each tool stores paths differently. PRs that handle edge cases are extremely valuable
- **Testing** — Test fixtures for every supported tool's session format

### Development Setup

```bash
git clone https://github.com/PilotDevo/sessionguard.git
cd sessionguard
cargo build
cargo test

# Run with debug logging
RUST_LOG=debug cargo run -- start --foreground

# If you have `just` installed:
just check   # fmt + clippy + test
just run     # daemon foreground with debug logging
```

### Code of Conduct

Be kind. Be constructive. Ship code. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Supporting the Project

SessionGuard is built and maintained by [Droco](https://droco.io). If you find it useful, consider supporting development:

- **Star the repo** — It helps with visibility
- **Contribute** — Code, tool patterns, bug reports, and docs are all welcome
- **Sponsor** — [GitHub Sponsors](https://github.com/sponsors/PilotDevo)
- **Share** — Tell other developers about SessionGuard

## FAQ

**Q: Does this need root/sudo?**
No. SessionGuard watches directories your user has access to. No elevated privileges required.

**Q: How much battery/CPU does it use?**
Negligible in `balanced` mode. Filesystem event APIs are interrupt-driven, not polling. SessionGuard sleeps until something happens.

**Q: What if a tool changes its session format?**
Tool pattern definitions are versioned TOML files. If a tool updates its format, submit an updated pattern — no code changes needed.

**Q: Can I use this with remote dev environments?**
The daemon itself still runs per-machine — there's no remote agent. But
`sessionguard sessions --host <name>` / `--all-hosts` can *census* other
machines over ssh (read-only, via `[[hosts]]` config), so you can see what
session state exists on a remote box without logging in. Watching, reconciling,
and migrating remain local-only; that's the long-term roadmap.

**Q: What if two tools conflict on session data?**
SessionGuard treats each tool's session artifacts independently. It never merges data between tools.

**Q: How do I add support for a new AI tool?**
Create a TOML file in `~/.config/sessionguard/tools/` following the pattern in `src/tools/builtin/claude_code.toml`. No recompilation needed. Or copy one of the built-ins into `sessionguard.toml` under a `[[tools]]` section in your project.

**Q: What happens to session data my AI tool stores in `~/`, not inside the project?**
That's what `sessionguard migrate` is for. As of v0.4 it safely relocates a tool's home-dir store (e.g. `~/.codex`, `~/.local/share/opencode`) to a new disk/path and repoints the tool — reversibly, never auto-deleting the original. See the [Migrate](#migrate-relocate-a-tools-home-dir-data) section above.

**Q: Is there a GUI?**
Yes — a minimal read-only one. `python3 tools/dashboard/app.py` serves a local web UI on port 8787 with five tabs:
- **Activity** — per-project view across Claude Code / Codex / OpenCode session stores, showing which assistants have touched each project and when (with live indicators for the last 5 min)
- **Projects** — every directory the SessionGuard daemon is tracking
- **Events** — reconciliation history with undone-state badges
- **Sessions** — total store sizes per assistant
- **Tools** — registered tool patterns

No dependencies beyond the Python stdlib. An interactive UI that also drives actions (undo, migrate) is planned for a later version.

## License

MIT — see [LICENSE](LICENSE).

---

**Built by [Droco](https://droco.io) — sovereign infrastructure for builders who ship.**

*SessionGuard is not affiliated with or endorsed by any of the AI tool vendors listed above.*
