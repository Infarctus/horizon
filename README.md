# Horizon Fork CI (`fork-ci`)

This orphan branch is the default branch of `Infarctus/horizon` solely to host fork-only GitHub Actions workflows without adding fork-specific commits to `main` or to upstream MR branches targeting `gitlab.com/horizon-rust/horizon:main`.

## Parallel Job & Scope Architecture

Every dispatch runs a lightweight `scope` job (~15s) that diffs against upstream `gitlab.com/horizon-rust/horizon`, computes exact change flags (`rust`, `server_build`, `launcher`, `mod_api`, `theme`, `dispatch_tests`, `mod_registry`, `touched_crates`), and prunes superseded cache generations to stay inside GitHub's 10 GiB cache limit. Concurrency is grouped per `ref` (`fork-pr-checks-<ref>`), so overlapping dispatches on the same branch cancel earlier runs.

- **`pr-ready`** *(default — scope-driven PR readiness)*: runs **everything necessary according to `Scope`** and skips untouched jobs:
  - `fast-checks` (~1–2m gate; bypassable with `skip_fast_checks=true`, `force_pr_ready=true`, or `fail_fast=false`)
  - `pr-ready` (`tools/pr_ready.py --base upstream/main`, internally scoped to changed crates/launcher/theme/dispatch/registry; writes scrubbed `## Self-check` to Job Summary and uploads `pr-ready-summary.md`)
  - `mod-api` (auto-runs in parallel **only** when `scope.outputs.mod_api == 'true'`, or forced with `run_mod_api=true`)
  - `clippy`, `tests`, `launcher` are not duplicated (already covered by `tools/pr_ready.py` according to scope); `build-fast` runs only with `build_fast=true`.
- **`verify`** *(parallel scope-driven iteration, ~12–15m)*: runs `fast-checks` + `clippy` (if `rust`) + `tests` (if `rust`/`theme`/`dispatch`/`mod_registry`) + `launcher` (if `launcher`) + `mod-api` (if `mod_api`) in parallel across separate runners without running serial `pr-ready`.
- **`quick`** *(targeted single crate / test filter)*: runs `fast-checks` + targeted `tests` using warm caches read-only (skips `--all-targets` check when `test_filter` is given).
- **`full`** *(exhaustive — runs EVERY job without skipping any)*: runs all 8 jobs unconditionally (`scope`, `fast-checks`, `pr-ready` even if `fast-checks` fails, `clippy`, full `--workspace` `tests` + `--doc` + `tokens_css_is_up_to_date` + `dispatch-tests` + `horizon-mod-registry`, `launcher`, `mod-api`, and `build-fast`). Ignores `skip_fast_checks`, `force_pr_ready`, and `fail_fast`.

### Upstream Base Fallback & Deterministic Pinning

`scope` fetches `gitlab.com/horizon-rust/horizon` (`base`, default `main`) first and falls back to fork `origin/<base>` with a warning banner only if upstream is unreachable (`allow_fork_base_fallback=true` by default; pass `-f allow_fork_base_fallback=false` to fail closed). Downstream jobs pin `refs/remotes/upstream/<base>` to `scope`'s `merge_base` SHA.

### Caching Architecture (Fastest Reuse Within GitHub's 10 GiB Limit)

1. **4 split `Swatinem/rust-cache` buckets (`v3`, third-party deps & Cargo registry)**:
   - `fork-pr-checks-tests-v3` (~1.0 GiB) — shared by `pr-ready`, `tests`, and read-only by `mod-api`
   - `fork-pr-checks-clippy-v3` (~1.0 GiB) — `clippy`
   - `fork-pr-checks-launcher-v3` (~0.4 GiB) — `launcher` and `pr-ready` (when launcher touched)
   - `fork-pr-checks-fast-v3` (~1.1 GiB) — `build-fast`
2. **2 rolling local-disk `sccache v0.20.1` archives (caches Horizon's ~75 workspace crates across commits & branches; sccache stores zstd-6 compressed objects on disk)**:
   - `fork-sccache-v2-dev-<rustc>-<lockfile>-<run_id>-<run_attempt>-<job>` (`SCCACHE_CACHE_SIZE=2560M`, up to ~2.5 GiB): restored by `pr-ready`, `tests`, `clippy`, `launcher`, and `mod-api`; refreshed automatically by `pr-ready` (in `pr-ready` mode, or in `full` when `--crates`/`--filter` narrows `tests`) or `tests` (in `verify`/`full` without `--crates`/`--filter`) whenever `cache_misses >= 10` or no prior cache existed (skipped when already warm).
   - `fork-sccache-v2-fast-<rustc>-<lockfile>-<run_id>-<run_attempt>-build-fast` (`SCCACHE_CACHE_SIZE=1536M`, up to ~1.5 GiB): dedicated bucket for `build-fast` so `--profile fast` objects never evict `dev` objects.
3. **Automatic 10 GiB cache budget pruning (pre-run in `scope` and post-run in `prune-caches`)**:
   - Keeps only the newest 1 entry per logical bucket (skipping entries <10m old to protect concurrent branch runs) and retires legacy `fork-sccache-v1-*` once `v2` is populated. Steady-state usage stays at most ~7.5 GiB (safely below GitHub's 10 GiB LRU eviction cliff, with post-run cleanup eliminating idle-time overshoot).
4. **Uniform `RUSTFLAGS`**: `-C linker-features=-lld -C link-arg=-fuse-ld=mold` across all Rust jobs keeps cache fingerprints identical and keeps Python tests green.

## Usage

```sh
# Default scope-driven PR self-check (fast-checks -> scoped pr-ready + auto mod-api)
gh workflow run fork-pr-checks.yml --repo Infarctus/horizon -f ref=<branch>

# Fast parallel scope-driven iteration (fast-checks + clippy + tests + auto mod-api + auto launcher)
gh workflow run fork-pr-checks.yml --repo Infarctus/horizon -f ref=<branch> -f mode=verify

# Quick targeted test (fast-checks + single filtered test)
gh workflow run fork-pr-checks.yml --repo Infarctus/horizon -f ref=<branch> -f mode=quick -f crates="horizon-client-lib" -f test_filter="my_test"

# Exhaustive full check (runs EVERY job unconditionally without skipping any)
gh workflow run fork-pr-checks.yml --repo Infarctus/horizon -f ref=<branch> -f mode=full
```
