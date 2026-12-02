---
title: 'Security and correctness audit of the connector, the updater and the server (`main`, no migration)'
date: 2026-12-02
branches: [claude/project-thread-v7dtya, main]
migrations: []
subsystems: ['Connector', 'Updates', 'Docs']
---

An audit of the local server (Host and Origin rules, the control API gate, file serving), the update download and its SHA256SUMS check, the session exports and the connector's input checks. The server, the asset paths, the session file names and the download verification held up. Four defects were fixed, each with a test that fails without the fix.

## What changed

- **`perform` wait total** (`keystage_automation::script::validate`): a click's `wait_idle` was checked against its own 30 s limit but never added to the script's 30 minute total, so 500 clicks could wait about four hours. It now counts like a `wait_idle` action. Test: 61 clicks of 30 s are refused, 60 pass.
- **Path rule** (`keystage_automation::paths::allowed`): reserved Windows device names (`CON`, `NUL`, `AUX`, `PRN`, `COM0` to `COM9`, `LPT0` to `LPT9`, `CONIN$`, `CONOUT$`, with any extension) are refused before anything is opened, so `recording_info` cannot open a serial port or the console inside an allowed folder. A network path (`\\server\share`) is refused without being resolved unless a root is itself on the network, because resolving one makes Windows connect to that server with the user's credentials. ARCHITECTURE.md section 14 says both.
- **Connector token** (`keystage-mcp`, `HttpApp::file`): the token from `control.json` went into the `Authorization` header unchecked, so a damaged file with a line break could add request headers. A token that is not 64 hex digits, or port 0, now reads as "not running" and nothing is sent.
- **Release tag** (`keystage_update::release::Release::verdict`): `Version::parse` strips a `v` of its own, so a tag `vv0.3.0` was taken as 0.3.0. The tag must now be exactly `v` and the version.

## What was measured

- `cargo test` (default members): 328 passed before, 331 after (three new tests, one extended), 0 failed.
- `cargo clippy --all-targets -- -D warnings` and `cargo fmt --all --check`: clean before and after.
- `npm run check`: 0 errors, 0 warnings; `npm test`: 41 files, 695 tests passed; `npm run format:check`: clean. No front-end file changed.

## Not verified

- The app crate (`src-tauri`): `cargo test -p idea-keystage` did not finish building on Linux within 5 minutes and `cargo xwin` is not installed, so neither ran. The device name and network path refusals are tested on Linux as text rules; Windows behavior of `canonicalize` on such paths was not exercised.

## Second pass (2026-12-02)

A deeper pass over `keystage-core` (imports, processor, settings), `keystage-session` (recording clock and every export), `keystage-obs` (auth, reconnect backoff, frame limits, status), the server WebSocket hub (bounded broadcast with a fresh snapshot on lag, send timeouts, message size limits) and `src/lib/protocol.ts` (strict guards and clamped normalizing). Those held up: the import parsers survived 200,000 mutated `.txt`, `.sldreg` and `.reg` inputs in a debug build with no panic. Two defects were fixed, each with a test that fails without the fix.

- **Recording clock and SRT arithmetic** (`keystage_session::clock`, `export::srt`): a session file is read back from disk, so its times are not guaranteed sane. An end before the start made `map` subtract into a negative (`end - session_start`), and a huge OBS duration sample or huge linger and minimum cue settings made `rec_at` and the cue math add past `u64::MAX`. That panics in a debug build and wraps to a near-zero time in a release build. Those sums now saturate. Tests: `an_end_before_the_start_exports_without_panicking` (every format, plus the same session with a sane end still exports the callout) and `huge_times_saturate_instead_of_wrapping`.
- **OBS duration extrapolation** (`keystage_obs::status::Recording::duration_at`): a reported `outputDuration` of `1e300` becomes `u64::MAX`, and adding the time since the sample overflowed. It now saturates. Test: `a_huge_reported_duration_saturates`.

Measured: `cargo test` 334 passed (331 before), 0 failed; `cargo clippy --all-targets -- -D warnings` and `cargo fmt --all --check` clean. No front-end file changed, so `npm run check` and `npm test` were not rerun. Not verified: the app crate (`src-tauri`) on Windows, as in the first pass.

## Third pass (2026-12-02)

The app shell (`src-tauri/src/app/**`, `lib.rs`) and the Windows layer (`src-tauri/src/platform/**`), read against the nine privacy rules. What held up: the hook procedures only stamp the hold word, push into the lock-free queue, unpark and chain (rule 1); pause removes both hooks under the live lock and every install requests a modifier resync (rule 2); the gate starts unidentified, a lock, a password field, an excluded app or an unknown foreground suppress, and a watcher that fails to start leaves the foreground unidentified (rule 3); session ids are checked as plain file names and every command path must be absolute and come from a dialog (rule 4); no `tracing` call in the app or platform code carries a key, caption, setting value or app name (rule 5); the OBS password is only ever stored as the DPAPI blob, kept through saves and imports and left out of exports and the settings event (rule 8); the automation runner checks the abort watch before every move, press and key-down and releases what it holds on drop (rule 9); there is no `unwrap` or `expect` outside tests in either tree. Two defects were fixed:

- **A watcher that stopped while the pipeline ran** (`app/pipeline.rs`): the watcher thread owns the only sender of its channel, and if its message loop failed the pipeline went on trusting the last foreground it heard of, so a switch to an excluded app or a lock after that would have been shown. `drain_context` now turns the disconnected channel into one unknown foreground, so the gate fails closed. Test: `a_stopped_watcher_hides_everything` (the live channel passes a known app and shows shortcuts; the dropped one adds exactly one unknown foreground, once, and nothing shows afterwards).
- **A settings import could turn on input** (`app/settings_store.rs`, and the settings mock): `import_settings` kept the password blob and the finished first run but took `automation.allow_input` from the file, so a settings file shared from another computer silently allowed Claude to move the mouse and type. The import now keeps the current value either way; ARCHITECTURE.md rule 9 says so. Tests: `import_never_turns_on_input` (Rust) and `an imported file never turns input on` (mock; it fails with the mock line removed).

Noted, not changed: the connector's readable roots include the recording folder OBS reports, so a configured OBS host decides one of them; the connector's one-run flag is not reset if a run panics.

Measured: `cargo test` 334 passed, 0 failed (unchanged: the two new Rust tests live in the app crate, which the default members do not build); `cargo clippy --all-targets -- -D warnings` and `cargo fmt --all --check` clean; `npm run check` 0 errors, 0 warnings; `src/settings/mock/backend.test.ts` 19 passed. Not verified: the app crate does not build on this Linux machine (`gdk-3.0` is missing, so `cargo check -p idea-keystage` fails in `gdk-sys`), so both Rust changes and their tests were read-only verified here; the `drain_context` helper and the closure that calls it were compiled and run in a scratch crate against the pinned `crossbeam-channel` 0.5.17. Windows CI runs them.
