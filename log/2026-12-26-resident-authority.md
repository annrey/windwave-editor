# 2026-12-26 | Resident authority contract

## Objective and evidence
Base: d2b75efc6eeb7b08eef07fbf574e4ac97d047cc2.
RustAI lessons: host-owned decisions, read-only projections, deterministic replay timestamps, evidence that can refute success.
WindWave core adjudicated templates and stored events, but Bevy reconstructed a fixture each frame, selected the first eligible schedule action, and used elapsed renderer time for guards. SceneIndex patrol_t was not updated. Core bundle could pass after a single denied event. Main app has no AiResidentPlugin registration; headless integration is not GUI acceptance.

## Intervention and acceptance
- Retain authoritative sandbox and ledger; invalidate expired actions; preserve accepted explicit actions that are still valid.
- Project only currently adjudicated state, derive patrol position/progress from simulation timestamp.
- Check typed scenario receipts, not non-empty text alone.
- Regression acceptance: approved HoldPost persists; identical simulation time gives identical transform and progress; off-window actions cease; deny-only bundle fails; fallback obeys policy; fixture setup preserves resident entity IDs; replay clock projection does not create fresh adjudications; full Slice01 playtest and prior main path still pass.
- No new dependencies, no changes to main-world gameplay, no assertion of visual QA or full replay persistence.

## Verification
Run from repository root:
```sh
cargo fmt --all --check
cargo test --locked -p agent-core ai_resident
cargo test --locked -p agent-core verification_bundle_passes_open_world_slice01_main_path
cargo test --locked -p bevy-adapter ai_resident
```
Cloud environment lacked Rust and its official distribution endpoint timed out. The exact patch was transferred to an isolated Mac checkout, with base commit checked before application. Mac Rust toolchain (cargo 1.99.0-nightly) compiled the locked dependency graph. Results on code commit `33869fa`:

| Check | Actual result |
| --- | --- |
| `cargo fmt --all --check` | Passed |
| `git diff HEAD --check` | Passed |
| `cargo check --locked -p agent-core -p bevy-adapter` | Passed |
| Strict Clippy, both crates, all targets, `-D warnings` | 5 existing lints in unchanged cli_defs/mod.rs and director/plan_executor.rs |
| Same Clippy command, diagnostic only with `-A clippy::useless_format -A clippy::drain_collect` | Passed |
| `cargo test --locked -p agent-core ai_resident` | 10 passed |
| `cargo test --locked -p agent-core verification_bundle_passes_open_world_slice01_main_path` | 1 passed |
| `cargo test --locked -p bevy-adapter ai_resident` | 6 passed |
| `cargo test --locked -p agent-core --lib` | 728 passed, 0 failed |
| `cargo test --locked -p bevy-adapter` | 22 unit + 65 integration passed, 0 failed; 1 doctest ignored |

Targeted tests are included in the broader counts; 815 total passing tests across the two broader commands (not additive with targeted runs). Upstream dependency future-compatibility warnings were reported by cargo. New framebuffer evidence and complete cold replay were not captured; actual app integration remains a separate acceptance step. Full workspace CI has not been certified by these runs.
