# Vise UI/UX revision with the emil skills — design

Date: 2026-12-01
Owner: lead (orchestrator). Decision authority for this session: Advisor, because the user opted out of asking questions and said to ask the Advisor instead.

## Intent

Vise's desktop UI was already rebuilt as a professional media workstation in Group 14 and is covered by Rust view-model tests. Those tests describe the data the page receives, not the page a person touches. The user now wants the interface revised with the newly added emil skills and wants every feature checked and tested. This is a targeted revision of the shipped interface plus a clean verification baseline, not a second redesign.

## Evidence gathered

- Roadmap: Groups 0–20 complete, 187/187 checkboxes verified (`docs/ROADMAP.md`).
- Baseline verification (read-only, `HEAD 5002368`): `cargo build --workspace` exit 0; `cargo clippy --workspace --all-targets -- -D warnings` exit 0; `cargo test --workspace` exit 101 with 1041 passed / 2 failed / 1 ignored. The two failures are timing-sensitive tests in `crates/vise-worker/tests/worker_api.rs` (`encode_contract_runs_pauses_resumes_and_stops`, `a_worker_killed_mid_encode_fails_only_its_job_and_the_next_job_still_runs`); a retry passed 15/15. `cargo run -p vise-cli -- --help` fails because the package declares two binaries; `--bin vise-cli` works.
- UI audit: eight file-evidenced defects in `apps/vise-desktop/ui/`; independent reads confirmed hardcoded English strings (`app.js:258,293,3216`), a dialog rebuilt on every countdown tick (`app.js:3164-3170,3188-3223`), no `:active` state (`styles.css:413-488`), and a layout-animating progress fill (`styles.css:678-682`; width written from `app.js:287,1037,1050,1542`).
- Skills audit: 18 local emil skills read; top set for this plain HTML/CSS/JS desktop UI is break-ui, emil-design-eng, improve-animations, review-animations, with animation-performance as a diagnostic.

## Goals

1. Remove the confirmed accessibility and localization defects from the desktop page: hardcoded strings, a countdown dialog that drops focus and recreates its live region, disabled controls with no readable reason, an aria-live dock rewritten on every poll, toggles without expanded state, and an appearance menu with no trigger origin or Escape dismissal.
2. Make worst-case data legible: long paths and non-Latin titles in the dock, queues with more entries than the dock shows, and right-to-left layout.
3. Apply a small motion cleanup: press feedback on buttons, composite-only progress motion, and a retained reduced-motion opt-in.
4. Leave `cargo test --workspace`, clippy and build green, and make the documented CLI smoke command work as written.
5. Produce runtime evidence (worst-case browser fixtures, screenshots, keyboard pass) in addition to unit tests.

## Non-goals

- No new framework, UI library, dependency, or regression of the Group 14 workstation structure.
- No change to the worker contract, job model, or Rust view-model semantics.
- No custom tooltip system, no new choreography/stagger, no gesture surfaces, no marketing-page treatment. Native `title` stays; adding a tooltip engine is a larger change than this revision.
- No renegotiation of settled product behaviour, theme/direction preferences, or the roadmap.

## Approaches considered

- **Minimal — i18n and focus only.** Cheapest and safest, but leaves the layout-animating progress bar, no press feedback, and unreadable worst-case data; the user asked for a UI/UX revision, not a patch. Rejected.
- **Balanced — targeted revision plus a clean baseline (chosen).** Fix the confirmed defects, add a small motion cleanup, and stabilize the two flaky tests so verification is meaningful. One focused branch, four parallel workers with disjoint file ownership, browser and test evidence. The Advisor recommended this scope: hardened would re-litigate settled behaviour, minimal would leave visible RTL/locale and accessibility gaps.
- **Hardened — full component-system rewrite.** Would touch every surface and require re-verifying all 187 outcomes. Disproportionate to a revision and risks regressed behaviour. Rejected.

## Constraints

- Clean-room project: no copied source, strings, presets or assets from the reference product.
- Core has no UI dependency; frontends call core APIs. Locale resources are owned by `crates/vise-core/data/locales/` and consumed through `strings(key)` in the page.
- Browser support is Baseline Widely available (WebView2, WKWebView, WebKitGTK): no feature without graceful degradation.
- Reduced motion stays an explicit `prefers-reduced-motion: no-preference` opt-in.
- Every locale key must exist in all six locale files with matching placeholders; the localization tests enforce this.
- Work on `fix/ui-ux-emil-revision`; commit only files owned by a task. The user's uncommitted `AGENTS.md` edit is not part of this work.

## Decisions (Advisor ruling, recorded as Decided on delegation)

1. Skill order: `break-ui` (worst-case fixtures first) → `emil-design-eng` (component review with Before/After evidence) → `improve-animations` (read-only audit) → `review-animations` (final gate on any motion diff). `animation-performance` supplies the diagnostic rule for the progress fill. Skipped as not applicable: design-taste-frontend, gestures, apple-design, animate, choreograph, animation-vocabulary, find/remove-animations, prototype, pick-ui-library, ask-emil, learn-taste.
2. File ownership: QA worker owns only `apps/vise-desktop/ui/qa/**`; page worker owns `app.js`, `index.html` and the six locale files; CSS worker owns `styles.css`; baseline worker owns `worker_api.rs` and `crates/vise-cli/Cargo.toml`. No overlapping writes.
3. Motion contract between page and CSS workers: the page writes a `--progress` custom property with a 0–1 fraction; CSS consumes `transform: scaleX(var(--progress, 0))` with `transform-origin: left` and an RTL override to `right`. Neither worker edits the other's file.
4. Verify beyond unit tests: worst-case browser fixtures at 1024×768, 1280×800, 1440×900 and 1920×1080, both themes, German and RTL, clean console, keyboard-only pass, reduced-motion emulation, plus real CLI/Rust command output.

## What is left to the builder

Exact steps, assertions and commit points are in `docs/superpowers/plans/2026-12-01-vise-ui-ux-emil-revision.md`. Anything not named there stays as it is; where a choice is open, follow the existing file's conventions and keep the change reversible.

## Risks

- A locale key added to only some of the six files breaks `cargo test -p vise-core --test localization`; all six must move together.
- Changing progress writes in `app.js` without the CSS counterpart would leave bars static; the two tasks are dependent at integration time even though their files are disjoint.
- The two flaky worker tests are timing-sensitive; the fix must keep pause/resume and crash-restart genuinely exercised, not skipped or weakened.
- Browser fixtures use a stubbed bridge, so they prove rendering and interaction, not the real worker pipeline; the Rust integration tests remain the evidence for pipeline behaviour.
