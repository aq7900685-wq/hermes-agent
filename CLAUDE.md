# CLAUDE.md

Guidance for Claude / AI coding assistants working in the **hermes-agent**
codebase. This is a high-signal summary; the authoritative, exhaustive
contributor guide is **`AGENTS.md`** (read it for any non-trivial change).
`CONTRIBUTING.md` covers the human PR process.

---

## What Hermes Is

Hermes is a self-improving personal AI agent (by Nous Research) that runs the
**same agent core** across a CLI, a messaging gateway (Telegram, Discord,
Slack, WhatsApp, Signal, and ~20 other platforms), an Ink/React TUI, and an
Electron desktop app. It learns across sessions (memory + skills), delegates to
subagents, runs scheduled cron jobs, and drives a real terminal and browser.

It is extended primarily through **plugins and skills, not by growing the
core**. Two properties are the lens for reviewing any change:

- **Per-conversation prompt caching is sacred.** A long-lived conversation
  reuses a cached prefix every turn. Never mutate past context, swap toolsets,
  or rebuild the system prompt mid-conversation — that invalidates the cache
  and multiplies the user's cost. (The only exception is context compression.)
- **The core is a narrow waist; capability lives at the edges.** Every model
  tool ships on every API call, so the bar for a new *core tool* is high. New
  capability should arrive as a CLI command + skill, a service-gated tool, a
  plugin, or an MCP server — see the Footprint Ladder in `AGENTS.md`.

The product expands aggressively at the edges (platforms, providers, models,
desktop/TUI features land routinely). The restraint is aimed only at the core
agent loop and the model-tool schema.

---

## Tech Stack & Layout

- **Python** 3.11–3.13 (capped `<3.14`), managed with **`uv`**. Direct deps are
  exact-pinned in `pyproject.toml`; lockfile is `uv.lock`.
- **TypeScript / Node ≥20** for the TUI (`ui-tui/`, Ink + React), desktop
  (`apps/desktop/`, Electron), and dashboard (`web/`). npm workspaces.
- Entry-point scripts (`pyproject.toml` → `[project.scripts]`):
  `hermes` → `hermes_cli.main:main`, `hermes-agent` → `run_agent:main`,
  `hermes-acp` → `acp_adapter.entry:main`.

```
hermes-agent/
├── run_agent.py          # AIAgent class — core conversation loop (~12k LOC)
├── model_tools.py        # Tool orchestration: discover_builtin_tools(), handle_function_call()
├── toolsets.py           # Toolset definitions, _HERMES_CORE_TOOLS list
├── cli.py                # HermesCLI class — interactive CLI orchestrator (~11k LOC)
├── hermes_state.py       # SessionDB — SQLite session store (FTS5 search)
├── hermes_constants.py   # get_hermes_home(), display_hermes_home() — profile-aware paths
├── hermes_logging.py     # setup_logging() — profile-aware agent/errors/gateway logs
├── batch_runner.py       # Parallel batch trajectory processing
├── agent/                # Agent internals: provider adapters, memory, caching, compression
├── hermes_cli/           # CLI subcommands, setup wizard, plugin loader, skin engine
├── tools/                # Tool implementations — auto-discovered via tools/registry.py
│   └── environments/     # Terminal backends: local, docker, ssh, modal, daytona, singularity
├── gateway/              # Messaging gateway — run.py + session.py + platforms/
│   └── platforms/        # One adapter per platform (see gateway/platforms/ADDING_A_PLATFORM.md)
├── plugins/              # Plugin system: memory/, context_engine/, model-providers/, kanban/, ...
├── skills/               # Built-in skills (procedural memory, agentskills.io standard)
├── optional-skills/      # Heavier/niche skills, shipped but not active by default
├── cron/                 # Scheduler — jobs.py, scheduler.py
├── ui-tui/               # Ink (React) terminal UI — `hermes --tui`
├── tui_gateway/          # Python JSON-RPC backend for the TUI
├── acp_adapter/          # ACP server (VS Code / Zed / JetBrains integration)
├── website/              # Docusaurus docs site
└── tests/                # Pytest suite (~17k tests across ~900 files)
```

The file tree shifts constantly — the filesystem is canonical, not this list.

**User runtime paths** (never hardcode these — see Conventions):
- `~/.hermes/config.yaml` — all behavioral settings.
- `~/.hermes/.env` — **secrets only** (API keys, tokens, passwords).
- `~/.hermes/logs/` — `agent.log`, `errors.log`, `gateway.log`. Browse with
  `hermes logs [--follow] [--level ...] [--session ...]`.

### Key dependency chain

```
tools/registry.py  (no deps — imported by all tool files)
       ↑  tools/*.py each call registry.register() at import time
model_tools.py     (imports registry + triggers tool discovery)
       ↑
run_agent.py, cli.py, batch_runner.py, environments/
```

---

## Development Setup

Work from the full git checkout the installer creates at
`$HERMES_HOME/hermes-agent` (usually `~/.hermes/hermes-agent`) — this matches
the layout used by `hermes update`, the managed venv, and lazy dependencies.

```bash
cd "${HERMES_HOME:-$HOME/.hermes}/hermes-agent"
uv pip install -e ".[all,dev]"
source .venv/bin/activate      # or: source venv/bin/activate
scripts/run_tests.sh
```

CI installs with `uv sync --locked --python 3.11 --extra all --extra dev`.

---

## Testing — ALWAYS use the wrapper

**Run `scripts/run_tests.sh`, never `pytest` directly.** The wrapper enforces
CI-parity: unsets all credential env vars, `TZ=UTC`, `LANG=C.UTF-8`,
`PYTHONHASHSEED=0`, and per-file subprocess isolation. Calling `pytest`
directly on a multi-core machine with API keys set diverges from CI and has
caused repeated "works locally, fails in CI" incidents.

```bash
scripts/run_tests.sh                                   # full suite, CI-parity
scripts/run_tests.sh tests/gateway/                    # one directory
scripts/run_tests.sh tests/agent/test_foo.py::test_x   # one test
scripts/run_tests.sh -v --tb=long                      # pass-through pytest flags
scripts/run_tests.sh --no-isolate tests/foo/           # disable isolation (faster, debugging only)
```

- Each test runs in a freshly-spawned subprocess (`multiprocessing` spawn) via
  `tests/_isolate_plugin.py`, so module-level dicts/sets and ContextVars can't
  leak between tests. Per-test cap: 30s.
- `tests/conftest.py` also enforces the hermetic env as an autouse fixture, so
  even IDE-launched pytest gets the same behavior.
- Integration tests (`-m integration`) are skipped by default (`addopts`).
- **Run the full suite before pushing.**

**Don't write change-detector tests.** Tests that freeze data expected to
change (model catalog snapshots, config version literals, enumeration counts,
hardcoded model lists) add no behavioral coverage and break CI on every routine
update. Assert *invariants* and *behavior contracts* instead. See `AGENTS.md`
for examples.

### Lint & typecheck

- **Python lint (blocking):** `ruff check .` — only rule `PLW1514`
  (unspecified-encoding) is enforced. Always pass an explicit `encoding=` to
  `open()`/`read_text()`/`write_text()` in non-test code (Windows defaults to
  cp1252 and silently corrupts non-ASCII).
- **Python types:** `ty` (Astral) runs as an advisory diff in CI.
- **TypeScript:** `npm run --prefix <package> typecheck` per workspace
  (`ui-tui`, `web`, `apps/desktop`, `apps/shared`, `apps/bootstrap-installer`).

---

## Adding Capability — choose the lowest-footprint rung

Before writing a new **core tool**, settle the footprint question. In order of
preference (least permanent surface first):

1. **Extend existing code** — zero new surface.
2. **CLI command + skill** — `hermes <subcommand>` driven by a skill. Default
   choice for config/state/infra management.
3. **Service-gated tool** (`check_fn`) — appears only when a prerequisite is
   configured. Zero footprint otherwise.
4. **Plugin** — `~/.hermes/plugins/<name>/` (`plugin.yaml` + `__init__.py`,
   register via `ctx.register_tool(...)`). Discovered at runtime; this is the
   route for custom/local-only tools. **Do not edit Hermes core for these.**
5. **MCP server in the catalog** — structured tool that isn't core-fundamental.
6. **New core tool** — last resort; only if fundamental and unreachable via
   terminal + file.

### Adding a built-in/core tool (when explicitly contributing one)

Requires **2 files**:

1. **`tools/your_tool.py`** — define handlers and call `registry.register(name=..., toolset=..., schema=..., handler=..., check_fn=..., requires_env=[...])`. Auto-discovery imports any `tools/*.py` with a top-level `registry.register()` call. **All handlers MUST return a JSON string.**
2. **`toolsets.py`** — add the tool name to `_HERMES_CORE_TOOLS` (all platforms) or a specific toolset. A tool is only *exposed to an agent* once its name is in a toolset; registration alone is not enough.

Toolset keys live in the single `TOOLSETS` dict in `toolsets.py`; enable/disable
per platform via `hermes tools` or `config.yaml`'s `tools.<platform>.enabled/disabled`.

---

## Conventions & Hard Rules

- **`.env` is for secrets only.** Every behavioral setting (timeouts,
  thresholds, feature flags, display prefs) goes in `config.yaml` — **never add
  a new `HERMES_*` env var for non-secret config**, and never tell users to
  "set X in .env" unless X is a credential.
- **Never hardcode `~/.hermes` paths.** Use `get_hermes_home()` for state dirs
  and `display_hermes_home()` for paths shown in tool schemas (profile-aware;
  each profile gets isolated state). `Path.home() / ".hermes"` is a bug.
- **Dependency pinning:** every dep needs an upper bound. PyPI →
  `>=floor,<next_major`; git → commit SHA; GitHub Actions → SHA + version
  comment. After editing `pyproject.toml`, run `uv lock`. No bare `>=X.Y.Z`.
- **Prompt caching / message alternation:** keep the system prompt byte-stable
  for a conversation's life; never inject a synthetic user message mid-loop or
  place two same-role messages in a row.
- **Don't wire in dead code** without an E2E test that exercises the real path.
- **Tests must not write to `~/.hermes/`** — use the temp `HERMES_HOME` the
  fixtures provide.
- Avoid `simple_term_menu` for new code; don't use `\033[K` (ANSI
  erase-to-EOL) in spinner/display code. See "Known Pitfalls" in `AGENTS.md`.

**TypeScript style** (TUI / desktop / website): prefer small nanostores over
prop-drilling; components render from atoms via `useStore`, non-rendering
actions read with `$atom.get()`; keep route roots thin; no monolithic god
hooks; `interface` for public props; table-driven over condition ladders. Full
list in `AGENTS.md`.

---

## Git & PR Workflow

- Default branch is `main`. Branch before committing; never push directly to a
  branch you weren't asked to.
- Use `git push -u origin <branch>`; on network failure retry with exponential
  backoff (2s, 4s, 8s, 16s).
- **Do not open a pull request unless explicitly asked.**
- Preserve contributor credit — salvage external work by cherry-picking
  (rebase-merge), don't reimplement from scratch.
- Beware squash-merging stale branches: it can silently revert recent fixes.

---

## Where to Look for More

- **`AGENTS.md`** — the full development guide: contribution rubric, agent loop
  internals, CLI/TUI architecture, plugins, skills authoring standards, curator,
  cron, kanban, delegation, profiles, known pitfalls, testing deep-dive.
- **`CONTRIBUTING.md`** — human contributor / PR process.
- **`gateway/platforms/ADDING_A_PLATFORM.md`** — new messaging adapters.
- **Docs site:** https://hermes-agent.nousresearch.com/docs/
