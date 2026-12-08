# Horizon Fork CI (`fork-ci`)

This orphan branch is the default branch of `Infarctus/horizon` solely to host fork-only GitHub Actions workflows without adding fork-specific commits to `main` or to upstream MR branches targeting `gitlab.com/horizon-rust/horizon:main`.

## Parallel Job & Caching Architecture

Every dispatch runs a lightweight `scope` job (~15s), then fans out across `ubuntu-latest` runners. Concurrency is grouped per `ref` (`fork-pr-checks-<ref>`), so overlapping dispatches on the same branch cancel earlier runs instead of duplicating work or contending for GitHub's cache API.

- **`fast-checks`** (~1m, non-short-circuiting named steps with a Job Summary table): `Cargo.lock`-without-`Cargo.toml`, public tree (working tree + commit range), repository hygiene, layers, addresses, root & launcher rustfmt on changed files (respecting per-crate manifest editions), nested locks, hotspot lists (`check_lists.py`), hotspot stand-ins (`check_stand_ins.py`), and parallel Python unit tests. Skip in `verify`/`quick`/`pr-ready` with `-f skip_fast_checks=true` (always runs in `full`).
- **`verify`** (`fast-checks` + `clippy` + `tests` + auto `launcher` + auto `mod-api` in parallel, ~12–15m): recommended while iterating. `clippy` checks both the full workspace and the `--no-default-features` server crates; `tests` runs lib/bin/integration (parallel via `run_test_binaries.py --jobs 2` on `--workspace`), doc tests, and conditional `tokens.css`, `dispatch-tests`, and `horizon-mod-registry` checks.
- **`pr-ready`** (~30–40m serial): gated on `fast-checks` by default (`fail_fast=true`). Bypass flags in `pr-ready` mode:
  - `-f skip_fast_checks=true`: skips `fast-checks` in `verify`, `quick`, or `pr-ready` and starts downstream jobs immediately.
  - `-f force_pr_ready=true`: skips `fast-checks` in `pr-ready` mode and starts `pr-ready` immediately.
  - `-f fail_fast=false`: still runs `fast-checks` first (~1–2m), then runs `pr-ready` even if `fast-checks` failed.
  Runs `tools/pr_ready.py --base upstream/main` under an 80m soft timeout, writes the scrubbed `## Self-check` Markdown block to Job Summary, and uploads `pr-ready-summary.md`.
- **`quick`** (`fast-checks` + targeted `tests`): targeted check/test using the warm root cache without overwriting it (skips `--all-targets` check when a test filter is given).
- **`full`** (unconditional — runs EVERY job without skipping any): runs `scope`, `fast-checks`, `pr-ready` (even if `fast-checks` fails), `clippy` (workspace + server `--no-default-features`), `tests` (full `--workspace` + `--doc` + `tokens_css_is_up_to_date` + `dispatch-tests` + `horizon-mod-registry`), `launcher` (fmt + clippy + tests), `mod-api` (`tools/check_mod_api_unchanged.py --allow-added`), and `build-fast` (`cargo build --locked --profile fast -p horizon-game`). Ignores `skip_fast_checks`, `force_pr_ready`, and `fail_fast`.
- **`mod-api`** (`-f run_mod_api=true`, auto in `verify` when mod API is touched, always in `full`): runs `tools/check_mod_api_unchanged.py --allow-added` in parallel, reading the shared tests cache without writing.
- **`build-fast`** (`-f build_fast=true`, always in `full`): runs `cargo build --locked --profile fast -p horizon-game` in parallel on its own runner.

### Upstream Base Fallback & Deterministic Pinning

`scope` tries to fetch `gitlab.com/horizon-rust/horizon` (`base`, default `main`) first and automatically falls back to fork `origin/<base>` with a prominent warning banner in the Job Summary if upstream cannot be fetched (`allow_fork_base_fallback=true` by default). Pass `-f allow_fork_base_fallback=false` (`--strict-upstream`) to fail closed instead. Downstream jobs pin `refs/remotes/upstream/<base>` directly to `scope`'s `merge_base` SHA so there are no duplicate network fetches or mid-run base drift.

### Caching (Split `Swatinem/rust-cache` Keys + Single Local-Disk `sccache` Archive)

To stay inside GitHub Actions' 10 GiB repository cache limit and maximize reuse across jobs:

1. **Split `Swatinem/rust-cache` keys (`v3`)**: `fork-pr-checks-clippy-v3`, `fork-pr-checks-tests-v3`, `fork-pr-checks-fast-v3`, and `fork-pr-checks-launcher-v3`.
2. **Single local-disk `sccache v0.20.1` archive**: `fork-sccache-v1-<rustc_hash>-<lockfile_hash>` restored by all Rust jobs and saved once per toolchain/lockfile pair (`SCCACHE_GHA_ENABLED` is intentionally off).
3. Uniform `RUSTFLAGS` (`-C linker-features=-lld -C link-arg=-fuse-ld=mold`) keep cache keys identical across jobs.

## Usage

```sh
# Fast parallel iteration (fast-checks + clippy + tests + auto mod-api + auto launcher)
gh workflow run fork-pr-checks.yml --repo Infarctus/horizon -f ref=<branch> -f mode=verify

# Skip only fast-checks in verify/quick/pr-ready
gh workflow run fork-pr-checks.yml --repo Infarctus/horizon -f ref=<branch> -f mode=verify -f skip_fast_checks=true

# Standard PR self-check (fast-checks gate -> pr-ready; run once at the end for "## Self-check")
gh workflow run fork-pr-checks.yml --repo Infarctus/horizon -f ref=<branch>

# Fail closed if upstream gitlab.com/horizon-rust/horizon cannot be fetched
gh workflow run fork-pr-checks.yml --repo Infarctus/horizon -f ref=<branch> -f mode=verify -f allow_fork_base_fallback=false

# Quick targeted test (fast-checks + single filtered test)
gh workflow run fork-pr-checks.yml --repo Infarctus/horizon -f ref=<branch> -f mode=quick -f crates="horizon-client-lib" -f test_filter="my_test"

# Full check (runs EVERY job unconditionally without skipping any)
gh workflow run fork-pr-checks.yml --repo Infarctus/horizon -f ref=<branch> -f mode=full
```
