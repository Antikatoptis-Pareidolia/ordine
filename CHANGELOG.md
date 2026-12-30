# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.2] - 2026-12-30

### Fixed

- `llm.generate_image` no longer sends `response_format` to `gpt-image*` models, which reject it with HTTP 400 ("Unknown parameter: 'response_format'"); other models still receive it. The default model `gpt-image-1` failed on every request before this fix.

### Added

- `llm.generate_image` takes an optional `quality` (`low`, `medium`, `high`, `auto`), sent to the provider only when set; `ordine check` refuses any other value.

## [0.3.1] - 2026-10-22

### Security

- Pillow 12.3.0 → 13.0.0, closing 25 published advisories (e.g. CVE-2026-112895, High 8.7: denial of service via a crafted file). Pillow reads every file the watched-folder image steps receive, so every v0.3.0 install carried this exposure. The `Pillow` constraint moves from `<13` to `<14`.
- anyio 4.14.1 → 4.15.1 (3 advisories) and certifi 2026.6.17 → 2026.10.19 (1 advisory) in the lock file.

### Fixed

- `core/heartbeat.py` now has direct unit tests, so the 85% core coverage gate no longer depends on the CI runner (the v0.3.0 `test (3.13)` job failed on it while all tests passed).

## [0.3.0] - 2026-09-14

### Added

- Schema migration framework with SQLite `user_version` N→N+1 runner; trivial `1→2` meta-table migration; fresh installs stamp latest (A2).
- Single-writer advisory lock (`{db}.lock`) for `serve` / `run`; second writer exits non-zero. `status` stays read-only (S13).
- Hard refuse for non-loopback bind unless `web.i_understand_no_auth` or `--i-understand-no-auth` (S1).
- Lab / `dry-run` stub `shell.run` by default; `--allow-shell` / lab allow-shell + ack for real execution (S5).
- Optional `shell.run` `env_mode: allowlist` + `env_allowlist` to avoid full `os.environ` inheritance (S4).
- Worker alive / last activity heartbeats in `ordine status --json` (`workers`) and dashboard chips (A6).
- CLI `approve-branch` parity with web AI Approve (`--apply` / `--yes`) (A7).
- Secondary coverage floors for `web/security.py` and `shell.py` (B3).
- Python 3.13 on the CI test matrix (B4).
- Examples: `examples/text-stamp/` (non-image) and `examples/shell-caution/` (annotated `shell.run`) (D2).
- Layer boundary test: `core` must not import `executors` / `llm` / `web` / `cli` (D3).

### Changed

- Lab shell trust UX: default is stub (stronger than Phase 1 ack-only); enabling real shell still requires acknowledgment (S5).
- `docs/upgrade.md` documents migrations, single-writer lock, and non-loopback ack (A2/S13/S1).

### Fixed

- `PipelineService.stop()` no longer drops a live worker thread after the join timeout; ServiceManager surfaces `degraded` / `stop_failed` instead of claiming a clean pause (A1).

### Changed (Phase 1 carry-forward)

- Split `web.bind` (listen address) from `web.allowed_hosts` (HTTP Host allowlist). Settings refuses wildcard allowlist entries; bind/port changes flash a restart-required notice. CLI `--host` is bind-only (S2/A3).
- Lab start, dashboard register, and AI Approve require explicit acknowledgment when playbooks include `shell.run`; AI Approve shows a danger callout and second confirm (S5/S6/S7/D5).
- Release workflow now runs the same core coverage gate as CI (`coverage.json` + `check_core_coverage.py`) (B2).

### Added (Phase 1 carry-forward)

- `docs/upgrade.md` covering DB/workdir backup, schema mismatch symptoms, and pipx/deb upgrade (D1).
- Systemd unit comments and install notes documenting localhost-first assumptions plus optional `Protect*` drop-in example (S12/B5).

### Documentation

- Security docs clarify `shell.run` env inheritance / allowlist, plugins-as-code, non-loopback bind policy, and preferring keyring over plaintext `.env` (S1/S4/S9/S10).
- Release checklist no longer treats the historical 0.1.0 naming gate as a blocker (D4).

## [0.2.2] - 2026-08-19

The issues addressed here were identified, reproduced, and resolved during a follow-up audit with
OpenAI Codex.

### Fixed

- `shell.run` passes placeholder values through the subprocess environment instead of embedding
  their contents into shell source; commands combining placeholders and heredocs are rejected.
- The LLM token cap is shared per application data directory, reserves capacity atomically across
  concurrent calls, and releases reservations after failed calls.
- Environment and `.env` API-key fallbacks remain usable when the operating-system keyring backend
  is unavailable.
- Cross-format image export creates new nested destination directories before conversion.
- Concurrent file moves and image exports using `suffix` or `fail` collision handling publish
  without overwriting a path another worker created after the collision check.
- Step log file handlers are closed after every engine attempt, including exceptional exits.
- Direct TOML loading and the Settings UI consistently reject invalid hosts, ports, providers,
  recovery intervals, and non-positive LLM limits.
- CI uses read-only repository permissions and non-persistent checkout credentials; publishing
  disables dependency caching to reduce credential and cache-poisoning exposure. Release reruns
  safely refresh an existing draft and tolerate artifacts already published to PyPI.

## [0.2.1] - 2026-08-18

The security and reliability issues addressed in this release were identified during an
audit performed with OpenAI Codex, then reproduced, highlighted, and resolved with
Codex-assisted analysis and implementation.

### Fixed

- Shell placeholders received initial quote-aware escaping for ordinary command arguments.
- All web requests reject untrusted Host headers, and mutations additionally enforce same-origin
  checks, closing read and write paths through localhost DNS rebinding.
- `file.move` keeps its source until the destination is atomically published, preventing data loss when the final rename fails.
- Manifest tasks and ordinal-name reservations are now committed in one SQLite transaction.
- Debian packages are built from the tested wheel and exact locked runtime dependencies, require
  the Python minor version they were built for, and no longer embed a build-host interpreter;
  release artifacts are built before any publication begins.
- The locked transitive `cryptography` dependency is updated to 50.0.0, resolving
  `PYSEC-2026-3552` in the Linux keyring dependency path.
- The vendored HTMX browser dependency is updated from 2.0.4 to 2.0.10.

### Changed

- Public documentation now distinguishes at-most-once task admission from at-least-once crash replay and marks `0.2.x` as the supported security line.
- Runtime dependencies have compatible-major upper bounds; Starlette tests use the maintained `httpx2` transport path.
- GitHub Actions dependencies and the Debian packaging tool are pinned to reviewed versions.

## [0.2.0] - 2026-07-14

### Added

- `shell.run` built-in step — arbitrary shell commands with template placeholders, captured stdout/stderr, and optional declared output files
- `examples/docs-pipeline/` — document stamping chain (shell → manifest rename → move)
- `ordine --version` prints the installed package version and exits 0
- README demo GIF (`demo/demo.gif`) recorded from `demo/demo.tape`

### Changed

- README reframes Ordine as a universal watch → transform → deliver engine; image/CSV workflow remains the founding example
- README quickstart correctly describes six sample images in the built-in example

## [0.1.0] - 2026-07-14

### Added

- Repo scaffold, tooling, CI (Step 1)
- Playbook schema, loader, JSON Schema export, and validation tests (Step 2)
- SQLite ledger with task state machine, branch attempts, flags, and name reservations (Step 3)
- Step contract, plugin registry, headless engine, and task workdirs (Step 4)
- Headless image steps (`image.validate`, `image.white_to_alpha`, `image.trim`, `image.export`) with ImageMagick/Pillow backends (Step 5)
- Folder watch and manual triggers with settle detection, startup rescan, and ledger sink (Step 6)
- `Ledger.create_task_arrival` — atomic arrival-order ordinal assignment + insert (planned Step 3 amendment, landed Step 6)
- Pipeline runner with retries, recovery branches, flag escalation, manifest naming, and `PipelineService` (Step 7)
- `file.rename_from_manifest` and `file.move` built-in steps; `LedgerNamingService`; job manifest parsing (CSV/JSON/txt)
- Typer CLI (`ordine`) with XDG app config, `--json` output contract, and `run --oneshot` (Step 8)
- Ledger read helpers for CLI (`list_pipelines`, `find_pipeline_id`, `list_branch_attempts`, `list_open_flags`)
- `StepRegistry.list_step_metadata()` for plugin visibility
- FastAPI web UI (`ordine serve`) with ServiceManager, dashboard, tasks, flags, settings, and vendored HTMX 2.0.4 (Step 9)
- Pipeline editor with form ⟷ YAML conversion, immutable version history, diffs, revert, and branch-from-version (Step 10)
- `dump_playbook()` in core with round-trip guarantee; `docs/editor.md`
- Form-tab recovery branch editing (step-level and pipeline-level) with HTMX add/remove fragments (Step 10 follow-up)
- Semantic version diffs, metadata-only diff notice, and editor form labeling polish (Step 10 follow-up 2)
- Structured change summary and side-by-side diff view (`web/diffing.py`; Step 10 follow-up 3)
- Dry-run lab with step-through, sandbox isolation, checkpoint resume, and `ordine dry-run` CLI (Step 11)
- Provider-agnostic LLM connector: raw REST adapters (Anthropic/OpenAI/compatible), keyring keys, JSONL audit log, token budget, settings UI, and `ordine llm check` (Step 12)
- AI drafting, failure diagnosis, and learned recovery branches with explicit approval only (Step 13)
- Manifest trigger (`ManifestTriggerService`) with row ordinals, mrow dedup keys, and reservation-at-creation sink (Step 14)
- `llm.generate_image` step with mock and OpenAI image providers, `ImageBudget`, and `session_image_cap` config (Step 14)
- Chained example under `examples/chain/` and `docs/chaining.md` (Step 14)
- Workdir retention cleanup (`ordine cleanup`, `[retention]` config, `Ledger.clear_workdir`) (Step 15)
- `ordine example` quickstart scaffolder with CI-guaranteed oneshot test (Step 15)
- Release tooling: `scripts/bump_version.py`, `scripts/build_deb.sh`, `release.yml`, deb-smoke CI, version sync test (Step 15)
- Docs index, install/security/release guides, community files, `demo/demo.tape`, naming checklist (Step 15)

### Changed

- Product renamed to **Ordine**: PyPI/deb/CLI/import package `ordine`, config/data dirs, keyring service, entry-point groups `ordine.steps`/`ordine.engines`, CI Python matrix via `uv python install` (Step 15 naming)
- Pre-public polish completed for service transitions, runtime checks under `python -O`, logging, and duplicate cleanup
- Repository identity transferred to `Antikatoptis-Pareidolia/ordine` with final license attribution and release URLs
- Final audit hardening added output-name containment, full-origin POST checks, HTMX restrictions, secret redaction, first-contact errors, documentation truth fixes, packaging assertions, and per-core-module coverage floors
- Pillow white-to-alpha uses `get_flattened_data()`; diagnosis repair calls use `repair_diagnose` purpose tag (Step 15)
- Flags inbox shows one-line hints per known flag kind (Step 15)

- Step 14 follow-up: manifest `build_trigger_service` rejects caller sinks; `manifest_sink` caches rows by mtime; trigger/chaining docs corrected
- Chain example uses `on_collision: replace` for regeneration; `ordinal_regex` skips non-matching files with explicit warning
- Mock image provider varies PNG bytes with prompt (sha256 fill + prompt text); deterministic for same ordinal/prompt/size
- Mock image provider keeps a white background with a prompt-keyed accent band so chain cleanup rehearsals exercise white_to_alpha/trim
- Test convention rule 21: no patching the subject under assertion; monkeypatch reserved for externals or delegating counters
- Step 13 follow-up: web wiring scope convention, full-stack draft MockTransport test, CI `llm_live` filter

### Fixed

- Deb build uses fpm `--deb-recommends` (not invalid `--recommends`); deb-smoke CI logs `fpm --version` (Step 15 follow-up)
- CI deb-smoke container steps use `shell: bash` so `set -euo pipefail` works (Step 15 follow-up 3)
- `/usr/bin/ordine` deb symlink uses absolute `/opt/ordine/bin/ordine`; build asserts package contents (Step 15 follow-up 4)
- Deb build/CI assertions capture producer output before `grep -q`/`head` to avoid SIGPIPE under pipefail (Step 15 follow-up 5)
- Deb venv uses `--copies` (real interpreter binary); removed self-referential python3 symlink (Step 15 follow-up 6)
- Sigint integration test prints full subprocess stderr on failure (Step 15 follow-up 6)
- Lab dry-run ordinals now mirror production trigger semantics (no false pass for ordinal-dependent playbooks)
- Drafting prompts instruct models to configure ordinal sources when manifest/numbered files are implied
- Dry-run and lab runner-equivalent paths now report real step failure messages (not "no attempts executed") when the primary attempt fails before branch retries
- Flag escalation groups primary attempts by failing step (`last_step_id`) so multi-step tasks raise level 1+ flags correctly
- Ladder-scoped flag escalation counts only the failing step's primary and branch groups; unfinished attempt rows are ignored
- Recovery branch names must be unique across the entire playbook (not only within one `on_failure` block)
- Dashboard start/pause shows pending disabled state; paused pipelines display "last ran" version wording

- Startup rescan seeds the settle tracker instead of emitting partial files (Step 6 follow-up)
