# State
Updated: 2026-12-01 · Branch: main · Last commit: 5002368 docs: override agent model routing for this repo

## Now
Clean-room Vise Transcoder (target: reference transcoder 1.11.2). All 21 roadmap groups and 187/187 outcomes are checked in `docs/ROADMAP.md`. Encoding runs in a token-authenticated loopback worker (`vise-worker`, `vise-ipc`); the desktop shell is `apps/vise-desktop`. Windows, macOS and Linux installers build and package.

## Done this session
- Boot: rebuilt this missing file from git log, `docs/CONTEXT.md` and `docs/ROADMAP.md`. No source changes.

## Next
1. User picks the next task: the roadmap has no unchecked outcomes, so new work needs an explicit goal.
2. Optional docs fix: `docs/ROADMAP.md` still says "Last updated: 2026-10-18" despite later verified work.
3. Optional baseline (not run this session): `cargo test --workspace` and `cargo clippy --workspace --all-targets -- -D warnings`.

## Blockers
- No boot blocker. `docs/DECISIONS.md` and `docs/PLAN.md` are absent, so there is no decision or open-task history.
- Verification limits recorded in the roadmap: no physical disc to exercise; tray, notification balloon, power hold, processor placement, disk-space reading and update transport verified by unit tests/inspection only; several page slices verified with a stubbed bridge rather than a launched window.

## Open decisions
- None recorded (no `docs/DECISIONS.md`). The repo-level model routing override in `AGENTS.md` wins over kit `local/MODELS.md`.

## Related threads
- none
