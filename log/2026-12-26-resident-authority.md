# 2026-12-26 | Resident authority contract

## Objective and evidence
Base: d2b75efc6eeb7b08eef07fbf574e4ac97d047cc2.
RustAI lessons: host-owned decisions, read-only projections, deterministic replay timestamps, evidence that can refute success.
WindWave core adjudicated templates and stored events, but Bevy reconstructed a fixture each frame, selected the first eligible schedule action, and used elapsed renderer time for guards. SceneIndex patrol_t was not updated. Core bundle could pass after a single denied event. Main app has no AiResidentPlugin registration; headless integration is not GUI acceptance.

## Intervention and acceptance
- Retain authoritative sandbox and ledger; invalidate expired actions; preserve accepted explicit actions that are still valid.
- Project only currently adjudicated state, derive patrol position/progress from simulation timestamp.
- Check typed scenario receipts, not non-empty text alone.
- Regression acceptance: approved HoldPost persists; identical simulation time gives identical transform and progress; off-window actions cease; deny-only bundle fails; full Slice01 playtest and prior main path still pass.
- No new dependencies, no changes to main-world gameplay, no assertion of visual QA or full replay persistence.

## Verification
Run from repository root:
```sh
cargo fmt --all --check
cargo test --locked -p agent-core ai_resident
cargo test --locked -p agent-core verification_bundle_passes_open_world_slice01_main_path
cargo test --locked -p bevy-adapter ai_resident
```
Current cloud environment has no Rust toolchain; official Rust distribution endpoint timed out. Test completion must be verified separately. No new framebuffer evidence captured.
