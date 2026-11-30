# Vise UI/UX revision with the emil skills — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Revise the shipped Vise desktop page with the emil skills and leave build, clippy and workspace tests green.

**Architecture:** Four workers with disjoint file ownership: a QA harness under `apps/vise-desktop/ui/qa/`, the page (`app.js`, `index.html`, six locale files), the stylesheet (`styles.css`), and the verification baseline (`worker_api.rs`, CLI manifest). The page and stylesheet meet at one documented contract: the page writes `--progress` as a 0–1 fraction and CSS consumes it with `transform: scaleX(...)`.

**Tech Stack:** Rust workspace (Tauri 2 desktop shell, vise-core/worker/ipc/cli), plain HTML/CSS/JS in `apps/vise-desktop/ui`, six embedded JSON locales, Orca workers in isolated child worktrees.

**Spec:** `docs/superpowers/specs/2026-12-01-vise-ui-ux-emil-revision-design.md`

## Global Constraints

- Clean-room: no copied source, strings, presets or protected assets from the reference product.
- Core has no UI dependency; all page text comes from `strings(key)` backed by `crates/vise-core/data/locales/*.json`.
- Every new message key must be present in all six locale files (`en`, `de`, `es`, `fr`, `ja`, `ar`) with identical placeholders.
- Baseline Widely available browser support: no unguarded modern feature; reduced motion remains an explicit `prefers-reduced-motion: no-preference` opt-in.
- Work on branch `fix/ui-ux-emil-revision`. Commit only the files listed in the owning task, by name. Never `git add -A` or `.`.
- The user's uncommitted `AGENTS.md` edit is not part of this work and must not be staged.
- No new dependencies, no worker-contract or job-model changes, no tooltip engine, no animation framework.

## Review Focus

Five input classes the code review does not naturally cover, each pinned by the named task's verification step:

1. A long unbreakable path or non-Latin job title in the dock — Task 2 must show the full value on hover and not force it to LTR; Task 1 supplies the fixture.
2. A queue with more than three jobs — Task 2 must show an "and N more" readout instead of silently hiding the rest.
3. An encode running while a screen reader is active — Task 2 must stop rewriting aria-live regions on the 1500 ms poll and expose percent through `aria-valuenow` only.
4. A countdown dialog ticking once a second while the user has focus on a button — Task 2 must keep focus and the live-region node stable across ticks.
5. A fast machine that finishes the pause test before the control routes are reached — Task 4 must keep the pause/resume assertion exercised via a longer source or an earlier control, not by deleting the assertion.

---

### Task 1: Worst-case browser fixtures and evidence harness

**Files:**
- Create: `apps/vise-desktop/ui/qa/worst-case.html`
- Create: `apps/vise-desktop/ui/qa/fixtures.js`
- Create: `apps/vise-desktop/ui/qa/README.md`

**Interfaces:**
- Consumes: `apps/vise-desktop/ui/index.html`, `app.js`, `styles.css` as shipped; `window.__TAURI__.core.invoke(command, args)` command names and view-model shapes found in `app.js`.
- Produces: a local HTTP-served page that stubs the bridge, injects worst-case view models, and can be loaded at any viewport/theme/direction using query parameters; a README with the exact serve and browse commands and the screenshot expectations.

Steps:
- [ ] **Step 1: Identify the bridge commands the page calls at startup** by grepping `call(` in `app.js`; list the minimum command names that must be answered for `start()` to reach `renderDock()`.
- [ ] **Step 2: Write `fixtures.js`** exporting a stub `invoke` that returns empty-but-valid answers for catalogue/preferences/tabs commands and worst-case answers for selection and queue: a 50-job queue, a 240-character unbreakable path, an Arabic title, a one-item queue, a zero-item queue, and 1000 log lines.
- [ ] **Step 3: Write `worst-case.html`** which defines `window.__TAURI__` before loading `../app.js`, uses the shipped `../index.html` markup and `../styles.css`, and accepts `?theme=dark|light&dir=rtl|ltr&case=queue|long|empty|logs` to select fixtures. No edits to the shipped three files.
- [ ] **Step 4: Write `README.md`** with the exact commands to serve the `ui` folder over loopback HTTP and open the harness, plus a table of viewport sizes (1024×768, 1280×800, 1440×900, 1920×1080), themes, directions and fixtures to capture.
- [ ] **Step 5: Verify by serving and loading the harness in a browser** at `1280×800?theme=dark&case=queue`; confirm the console is clean and the dock shows the worst-case queue. Save a screenshot under `apps/vise-desktop/ui/qa/` if a browser is available; if not, report the exact blocker.
- [ ] **Step 6: Commit** only `apps/vise-desktop/ui/qa/` with `test(qa): add worst-case UI fixtures and bridge stub`.

---

### Task 2: Page accessibility, localization and worst-case rendering

**Files:**
- Modify: `apps/vise-desktop/ui/app.js` (lines 258, 287, 293, 3216, 138-145, 1015-1054, 1037, 1050, 1085-1098, 1206-1214, 1542, 3164-3223)
- Modify: `apps/vise-desktop/ui/index.html` (lines 80, 98, 581, 587)
- Modify: `crates/vise-core/data/locales/en.json`, `de.json`, `es.json`, `fr.json`, `ja.json`, `ar.json`

**Interfaces:**
- Consumes: `strings(key)` in `app.js` (`app.js:2086`) returns the message for a key or `""`; message keys are dotted strings in the six locale files. The QA harness from Task 1 supplies view models.
- Produces: `--progress` custom property (0–1 fraction) on each `.progress > div`, consumed by Task 3; new message keys `ui.dropMore`, `ui.scanFinished`, `ui.backOut`, `dock.andMore` in every locale file.

Steps:
- [ ] **Step 1: Add the four message keys** to all six locale files with translated values; for `dock.andMore` use a `{count}` placeholder and fill it with `String(count)`. Run `cargo test -p vise-core --test localization` and expect PASS before touching `app.js`.
- [ ] **Step 2: Replace the three hardcoded strings** at `app.js:258`, `:293`, `:3216` with `strings("ui.dropMore") || "Drop another one here"`, `strings("ui.scanFinished") || "Scan finished."`, and `strings("ui.backOut") || "Back out"` respectively.
- [ ] **Step 3: Make `paintAlert()` idempotent** (`app.js:3188-3223`): create the heading, detail, live label, confirm and cancel once per alert identity, then only update their text, `disabled`, and `title`; do not call `clear(host)` on a 1 s tick. Keep `role="status"`/`aria-live="polite"` on one stable node. Verify by reading the function and confirming no `clear(host)` remains in the tick path.
- [ ] **Step 4: Give disabled controls a readable reason** at `app.js:138-145` and `:160-163`: set `aria-label` to the reason (falling back to `title`) and remove the empty `aria-describedby` attribute; keep the existing `title` for sighted users.
- [ ] **Step 5: Fix the dock** at `app.js:1017,1027-1042`: render an "and N more" readout using `dock.andMore` when the queue exceeds three jobs, set each truncated job name's `title` to the full value, and replace the forced `"name ltr"` class with a class that lets non-Latin names keep their own direction (`unicode-bidi: plaintext` will be added by Task 3).
- [ ] **Step 6: Remove high-frequency live announcements**: in `index.html:581` drop `role="status" aria-live="polite"` from `#dockQueue`; in `app.js:1054` stop writing the status live text on every percent change while keeping `#statusState` announcing start and finish. Keep `aria-valuenow` on progress bars.
- [ ] **Step 7: Expose toggle state** by adding `aria-expanded="false"` and `aria-controls="toolbar"` to `#navToggle` and `aria-controls="dock"` to `#dockToggle` in `index.html:80,98`, and updating both attributes in the click handlers at `app.js:1085-1098`. `#toolbar` already exists (`index.html:123`); add `id="dock"` to the `<aside class="dock">` at `index.html:562` without changing its classes. The toolbar is hidden by a class, not the `hidden` attribute, so `aria-expanded` reflects that class.
- [ ] **Step 8: Make the appearance menu dismissible** at `app.js:1068-1083` and `:1206-1214`: close it on Escape, move focus to the first choice when it opens, and restore focus to `#displayToggle` on close. Keep click-outside dismissal.
- [ ] **Step 9: Switch progress writes to the contract** at `app.js:287`, `:1037`, `:1050`, `:1542`: replace `style.width = pct + "%"` with `style.setProperty("--progress", String(pct / 100))`; clamp `pct` to 0–100 and guard missing values as 0. Do not touch `app.js:2203/2299/2308` (the crop overlay is a different control).
- [ ] **Step 10: Verify** with `node --check apps/vise-desktop/ui/app.js`, `cargo test -p vise-core --test localization`, and the Task 1 harness at `1280×800?theme=dark&dir=rtl&case=queue` plus `?case=long`: console clean, dock readable, no hardcoded English label after the bridge supplies strings.
- [ ] **Step 11: Commit** only the files listed above with `fix(ui): localize strings and stabilise focus and live regions`.

---

### Task 3: Component polish and composite-only motion

**Files:**
- Modify: `apps/vise-desktop/ui/styles.css` (lines 413-488, 678-682, 757-768, 1581-1585, 2212-2217)

**Interfaces:**
- Consumes: `--progress` custom property (0–1 fraction) written by Task 2 on `.progress > div`.
- Produces: `:active` press feedback, a composited progress fill, an origin-aware appearance menu entry, and readable overflow classes used by Task 2's dock readout.

Steps:
- [ ] **Step 1: Add press feedback** inside the existing `@media (prefers-reduced-motion: no-preference)` block and outside it for a non-animated border/background change: `button:not(:disabled):active { transform: scale(0.97); }` with a 120–160 ms custom ease-out transition on `transform`; do not add `transition: all` or `ease-in`.
- [ ] **Step 2: Replace the layout animation** at `styles.css:678-682`: `.progress > div` becomes `inline-size: 100%`, `transform: scaleX(var(--progress, 0))`, `transform-origin: left`, and `transition: transform 180ms cubic-bezier(0.23, 1, 0.32, 1)` inside the reduced-motion opt-in; add `[dir="rtl"] .progress > div { transform-origin: right; }`. Remove the old `inline-size` transition on that selector and the `inline-size` transition from the shared button rule at `:2216`.
- [ ] **Step 3: Anchor the appearance menu** at `styles.css:757-768`: give `.display-menu` `transform-origin: var(--transform-origin, top inline-start)` and an opacity/`scale(0.95)` entry of 150–200 ms ease-out inside the reduced-motion opt-in; leave it `hidden` when closed.
- [ ] **Step 4: Make worst-case text readable** at `styles.css:1581-1585`: add `min-inline-size: 0`, `overflow-wrap: anywhere` and `unicode-bidi: plaintext` to the job-name class Task 2 uses; keep the existing `direction` rules for paths and logs intact.
- [ ] **Step 5: Add visible focus states** for `.icon-btn`, tabs and `.catalog-option` using `:focus-visible` with the existing tokens; do not change hover timing or add a tooltip engine.
- [ ] **Step 6: Verify** with a static grep (`grep -n ':active\|scaleX\|transform-origin\|focus-visible' apps/vise-desktop/ui/styles.css`) and the Task 1 harness under `?case=long&dir=rtl` and with reduced-motion emulation: no layout-shifting progress transition remains, no `:hover` rule lacks a press counterpart on buttons.
- [ ] **Step 7: Commit** only `apps/vise-desktop/ui/styles.css` with `fix(ui): composite progress motion and add press and focus states`.

---

### Task 4: Clean verification baseline

**Files:**
- Modify: `crates/vise-worker/tests/worker_api.rs` (lines 713-787 and 422-453)
- Modify: `crates/vise-cli/Cargo.toml` (add `default-run = "vise-cli"` to `[package]`)

**Interfaces:**
- Consumes: existing `generate_source(&dir, name, seconds)`, `wait_until_encoding`, `stop_when_ready`, `poll_until`, `ResumeGuard` helpers in `worker_api.rs`.
- Produces: a workspace where `cargo test --workspace` passes repeatedly and the documented CLI smoke command works without `--bin`.

Steps:
- [ ] **Step 1: Reproduce both failures once** with `cargo test -p vise-worker --test worker_api -- --test-threads=1`; record the exact failing assertions from the baseline report (`the encode finished before it could be paused`, `the replacement accepts the control routes`).
- [ ] **Step 2: Stabilise the pause/resume test** by giving the encode enough runway to be paused (increase the generated source duration from 20 s to at least 120 s at `worker_api.rs:715`, or pause as soon as the encoder exists before any scan-derived delay) while keeping the pause, resume and successful-output assertions intact.
- [ ] **Step 3: Stabilise the crash-restart test** by widening the retry window around `wait_until_encoding`/`stop_when_ready` at `worker_api.rs:443-447` and keeping a long source; the assertion that a fresh process accepts the control routes must remain, not be replaced with a sleep.
- [ ] **Step 4: Add `default-run = "vise-cli"`** to `[package]` in `crates/vise-cli/Cargo.toml` so `cargo run -p vise-cli -- --help` picks one binary and the manifest's duplicate-bin warning is resolved.
- [ ] **Step 5: Verify** by running `cargo test -p vise-worker --test worker_api` three consecutive times (all PASS, 15/15 each), then `cargo run -p vise-cli -- --help` (exit 0), then `cargo test --workspace`, `cargo clippy --workspace --all-targets -- -D warnings` and `cargo build --workspace` (all exit 0). Paste the real command output into the task report.
- [ ] **Step 6: Commit** only the two files above with `fix(verify): stabilise worker timing tests and CLI default binary`.

---

## Integration and final gate

- [ ] Integrate worker branches in this order: Task 4 first (baseline), then Task 2, Task 3, then Task 1's evidence. Resolve only contract mismatches; never overwrite another worker's file.
- [ ] Run the full verification set again on the integrated branch: `cargo test --workspace`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo build --workspace`, `cargo run -p vise-cli -- --help`.
- [ ] Apply `review-animations` as the final gate on the motion diff; record a Before/After table with file:line and a Block/Approve verdict.
- [ ] Update `docs/ROADMAP.md` only if a verified fact changes; update `docs/STATE.md` with the new last commit, results and remaining limits.
- [ ] Merge into `main` only after every check above passes and no worker's report is a failure.
