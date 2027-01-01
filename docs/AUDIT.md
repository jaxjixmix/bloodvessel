# BloodVessel — full audit (security, performance, UX, packaging), through 0.2.1

Date: 2027-01-02. Scope: the whole repo (`engine.blood`, `ui.blood`, `main.blood`, `bench.blood`, tests, package lock, docs, app bundle, DMG, public repo/release). Load assumed: one user on one Mac, up to a few hundred thousand cache files, single window, no concurrent writers except normal app/daemon activity. Everything below was read and exercised; commercial cleaners were **not** installed or run (see "Not checked").

## 0.2.0 update (2027-01-02, premium loop)

Since the 0.1.1 audit: the window now opens before any disk I/O and scans categories one at a time via `Msg.ScanStep` with a kickoff timer and a Cancel action between categories; Rescan preserves selection/expansion intent and a cancelled Rescan restores the previous complete results; an initial Cancel leaves an honest "Not scanned — Rescan to finish" state. Staged entries are tracked (`StagedEntry`) and the receipt can **Restore** them from Trash while the original path is free and leaf/root identities match; conflicts fail closed and remain retryable. Every item now stores its allowlist root `FileId` captured at scan and the executor re-verifies it (new test covers a different real root directory with the same leaf inode). The confirmation dialog auto-focuses Cancel, strata animate with `v.spring` under `MotionPref.Reduced` (macOS Reduce Motion read at startup), and the 780×580 minimum-size layout is re-verified.
- Findings #1–#5 remain fixed; #6 is now largely addressed (initial frame never waits, Rescan is progressive and cancellable; one category scan still runs synchronously, so a very large category can pause briefly, and there is still no per-file progress or watchdog); #8 root-identity part is closed, while the lstat→rename micro-window and in-place modification/clone/snapshot limits remain; #10 distribution still ad-hoc only (notarization blocked); #11 UI remains screenshot/agent-verified with 20 automated tests (restore, chunked scan, root swap, modal, collision, depth cap, Trash creation added).
- 0.2.0 release artifact: `BloodVessel-0.2.0.dmg`, 1,472,485 bytes, SHA-256 `62b33669f75367e8379df07789783da2b5260030093f800d1636856515de5869`.

## 0.2.1 update (2027-01-02)

Adds an in-app **Open Settings** button in the footer whenever a scan skips unreadable locations (commonly `~/.Trash` without Full Disk Access). It opens `x-apple.systempreferences:com.apple.settings.PrivacySecurity.extension?Privacy_AllFiles` (verified on macOS 26.6) via `/usr/bin/open` with a fixed URL and no shell. `on()` now needs `std.sys.Process`; tests provide `std.sys.Host`; 20 tests still pass. README/site document the 4-step permission flow. 0.2.1 DMG: 1,474,091 bytes, SHA-256 `023bd6cb20f2d73fc27a1f05258e1343181930ba8d3015a351a8ca5b99a3a45e`; updates the Homebrew cask hash.

## Verdict

**Fixed in 0.1.1 and extended in 0.2.1:** all five "Must fix" findings below (root symlink traversal, Trash-root symlink staging, collision-exhaustion overwrite path, modal-state bypass, unused helper), plus fresh-account `.Trash` creation, chunked scan/Cancel, root FileId binding, receipt Restore, dialog auto-focus, and reduce-motion-aware strata. **20 automated tests pass**, `blood check` and `blood lint` are clean, DMG signature/verify/mount/launch smoke test passed at v0.2.1. See "0.2.1 update" above for what changed since 0.1.1.

**Still true (documented limits):** scan is synchronous and single-threaded; app is ad-hoc signed and not notarized; APFS clone overlap and in-place content edits remain unobservable; competitor runtime/RSS numbers are not measured.

## Must fix (all fixed in 0.1.1)

1. **Staging could follow a symlinked Trash root** (`engine.blood: clean_selected` / `verify_and_clean`)
   - What this is: staging moves a selected cache into `~/.Trash/<name>`.
   - Problem: if `~/.Trash` was replaced by a symlink, `exists`/`rename` would resolve through it and place user data outside the real Trash; if `~/.Trash` was missing, every staging attempt failed.
   - Fix: create a missing Trash with mode `0700`; require the Trash root to be a real directory (not symlink) before every rename; fail closed otherwise. Tested with a symlinked Trash root and a missing Trash.
   - If skipped: user data can be moved to an attacker-chosen directory, or staging silently fails on a fresh account.

2. **Allowlisted parent root could be swapped for a symlink between scan and clean** (`engine.blood: allowed_root_ok`)
   - What this is: the executor re-checks the leaf's `(dev, ino)` and the lexical allowlist.
   - Problem: the lexical check did not re-check that `~/Library/Caches`, `~/Library/Logs`, etc. were still real directories. A local attacker with write access to `~/Library` could swap a root for a symlink; leaf identity still constrained the blast radius, but the root boundary was not enforced.
   - Fix: `allowed_root_ok` now requires the matching root to be a real directory (`lstat`, not symlink) and refuses a depth-0 root that became a symlink; used for every executor target. Tested by moving `AppA` outside and pointing `Caches` at it through a symlink.
   - If skipped: a compromised root can redirect where the app reads/moves items from.

3. **Trash collision loop could overwrite an existing Trash item when exhausted** (`engine.blood: unique_trash_dest`)
   - What this is: on a name collision in Trash the destination becomes `Name 2`, `Name 3`, …
   - Problem: after 999 taken names the helper returned the original `Name`, and `rename` replaces an existing destination — a data-loss path (rare, but real).
   - Fix: `unique_trash_dest` returns `Option<str>` and clean fails closed on `None`; tested collision naming (`AppA 3`) and existing items untouched.
   - If skipped: a Trash folder with many same-named items could lose one.

4. **Modal state could be changed by stale/queued messages** (`ui.blood: on`)
   - What this is: `Toggle`, `SelectAll`, `Rescan`, and `ConfirmClean` handlers ran regardless of the confirmation dialog state.
   - Problem: keyboard shortcuts (Cmd+A / Cmd+R) or queued messages could alter selection or start a rescan behind the modal, and `ConfirmClean` could run without a live confirmation. Verified manually that Cmd+A/Cmd+R did not change state after the fix.
   - Fix: while `confirm` is true, toggles/expand/select-all/rescan are ignored; `ConfirmClean` requires `confirm && !scanning && selected_bytes > 0`. Covered by a new UI test.
   - If skipped: stale confirmation could clean a changed selection or race a rescan.

5. **Dead public helper** (`engine.blood: selected_files`)
   - What this is: a selection helper used by nothing, including tests.
   - Problem: extra untested surface in a security-sensitive module.
   - Fix: deleted. Lean change: −9 lines.

## Should fix (remaining, documented)

6. **Initial scan blocks window creation; Rescan blocks the UI** (`main.blood`, `ui.blood`)
   - What this is: scanning runs synchronously before `run_window` and inside the `DoScan` message handler.
   - Problem: on the test Mac the real allowlist took 1.92 s cold / 0.46 s warm; the window does not appear until the first scan finishes and Rescan freezes the UI with no progress indicator (the scanning state renders only for ~30 ms before the blocking work starts). A 500k-file cache could freeze for 10 s+.
   - Fix (for a later version): move scanning to a task/channel or thread with incremental progress and a watchdog. Not done here to keep the scope and single-threaded safety model unchanged.
   - If skipped: acceptable for typical Macs, noticeable on huge developer caches and cold disks.

7. **Scan is single-threaded and syscall-heavy** (`engine.blood: walk_tree`)
   - What this is: one `lstat` per entry, recursive `Fs.list` per directory, path strings rebuilt per child.
   - Problem: 36,718 real files in 0.46–1.92 s (~22–80 µs/file); a million-file cache would be slow. GUI idle RSS 82–94 MB is dominated by the native UI stack, not the scan engine (11.8 MB peak CLI).
   - Fix: acceptable today. If it matters, use the first-party `walk` package's Darwin `getattrlistbulk` listing and bounded workers; keep the existing allowlist/identity checks.
   - If skipped: only affects very large caches.

8. **Residual TOCTOU and clone/snapshot limits** (`engine.blood`)
   - What this is: executor re-checks leaf identity, allowlist, root type, symlink, then calls `rename`.
   - Problem: tiny window remains between `exists`/`lstat` and `rename`; a same-inode content rewrite is not detected; APFS clone extents and snapshots are invisible in user space. Directory-relative syscalls (`openat`/`unlinkat` with `O_NOFOLLOW_ANY`) would close the parent-swap window completely.
   - Fix: documented in README/research notes; operationally bounded by Trash staging (recoverable) and the new root checks. Not fully eliminable without descriptor-relative syscalls.
   - If skipped: low likelihood, recoverable except Trash-emptying.

9. **Non-UTF-8 filenames are skipped silently** (`std.sys.Fs.list` contract)
   - What this is: directory listings omit names that are not valid UTF-8.
   - Problem: those entries are neither counted nor reported as skipped, so a tiny part of a cache can be invisible to the total (honesty edge). macOS GUI apps rarely create them; they are not dangerous.
   - Fix: use `Fs.list_lossless` for exact byte paths in a future version; would require byte-path plumbing through the whole executor.
   - If skipped: under-reporting only, never unsafe action.

10. **Distribution hardening** (`Info.plist`, bundle, DMG)
    - What this is: the app is ad-hoc signed inside a DMG; no Developer ID, hardened runtime, or notarization.
    - Problem: Gatekeeper blocks/quarantines downloads on other Macs until the user overrides, and the binary lacks hardened-runtime protections. The app also has no App Sandbox (it needs broad user-selected paths; Full Disk Access is only needed for Trash visibility).
    - Fix: requires an Apple Developer ID certificate and `codesign --options runtime` + `notarytool`. Not available in this environment; install steps document the right-click Open workaround.
    - If skipped: user friction and weaker defense in depth; code-level safety checks are unaffected.

11. **UI test automation gap**
    - What this is: engine and state-machine tests are automated; native rendering is verified by screenshots and `agent-desktop` interaction, not a headless golden test.
    - Problem: visual regressions (layout/clipping at min size) would be caught only by manual re-verification. Min size 780×580, expanded paths, dialog, receipts, Escape, Tab focus cycling (Cancel ↔ Move to Trash), and Cmd+A/Cmd+R modal blocking were verified this audit.
    - Fix: add headless `ui.Scene`/`Window.headless` frame snapshot tests if this grows. Not needed for v0.1.1.
    - If skipped: small UI-regression risk.

## Performance evidence (measured, Apple M2 · 24 GiB · macOS 26.6)

| Check | Result |
|---|---|
| Real-home allowlist scan | 36,718 files, 11.58 GB candidate; 1.92 s first run, 0.46 s warm |
| Fixture A (10 files, 59.8 MB) | 0–1 ms scan; ~8.7 MB peak RSS (CLI) |
| Fixture B (2,100 × 1 KiB) | 5–8 ms scan; ~9.1 MB peak RSS (CLI) |
| Real-home peak scan RSS | 11.8–11.9 MB (CLI); GUI idle RSS 82–94 MB |
| Release binary / app / DMG (0.2.1) | 1,881,184 B / 2.0 MB on disk / 1,474,091 B |
| Tests / lint | 20 passed; 0 lint findings; `blood check` ok |
| `blood profile` | Not run: tool refused due to package provenance receipt error after `pkg fetch` (`abi` receipt missing/invalid). Timings/RSS measured with `/usr/bin/time -l` instead. |

## Security checks

- **Network / telemetry:** none in source; no HTTP/socket calls; network not used at runtime. Binary links only system frameworks (AppKit, Metal, QuartzCore, CoreText, CoreGraphics, ImageIO, UniformTypeIdentifiers, Carbon, CoreVideo, IOSurface, Foundation, CoreFoundation, libobjc, libSystem) — `otool -L` checked 2027-01-02.
- **Privilege:** no root, no helper, no entitlements (`codesign -d --entitlements` empty); runs as the user. Trash category requires Full Disk Access to list/empty and reports that state.
- **Secrets:** repo scan for private keys/tokens/passwords found none; `.impeccable/review` images use the synthetic `HOME` fixture; benchmark contains only aggregate sizes.
- **Supply chain:** 11 Blood packages pinned in `package.lock` (commit + blake3 hash); `blood pkg fetch` verified them. `allow_ffi` only on `ui`/`ui.app`; callback allowance limited to `blood_ui_live_relayout_cb`.
- **Filesystem safety:** allowlist + symlink refusal + `(dev, ino)` re-check + real-root check + fail-closed Trash collision + separate permanent-Trash warning. Tests: 17 (engine + UI state), including symlinked Trash root, symlinked allowlist root, inode swap, symlink swap, missing target, collision, depth cap, modal guards.
- **Release artifact (0.2.1):** `BloodVessel-0.2.1.dmg`, 1,474,091 bytes, SHA-256 `023bd6cb20f2d73fc27a1f05258e1343181930ba8d3015a351a8ca5b99a3a45e`; DMG verified (`hdiutil verify`), mounted read-only, app launched from the mounted volume, ad-hoc signature verified, detached; Homebrew tap cask audited/fetched.

## Accessibility & UX checks

- Contrast measured: ivory on venous ground 16.2:1; dusty rose on venous ground 8.6:1; panel text on oxblood 11.7:1; ivory on arterial 4.8:1; ivory on danger 4.6:1; ink on ivory primary 15.9:1; danger copy on bar 8.8:1; dialog text ≥7.9:1.
- Keyboard: Tab moves into modal and cycles Cancel ↔ Move to Trash; Escape closes it; Cmd+A/Cmd+R ignored while modal; Cmd+R rescans otherwise; Cmd+A toggles safe categories.
- Minimum window 780×580 screenshot checked: no clipping; paths expansion scrolls; footer and action bar remain visible.
- Accessibility tree exposes switch checkboxes (checked/unchecked/disabled), buttons, labels, and disabled controls; icon use is limited to the native SF Symbol checkmark; no color-only state cues (checkbox + size + text carry state).

## Not checked

- CleanMyMac, CCleaner, DaisyDisk, OnyX, AppCleaner, Lemon were not installed/run: no same-machine runtime/memory numbers for them (licenses, admin helpers, risk to real data). Their prices/features are from the DiskBee survey's vendor-page review (2026-12-22…24); download sizes measured from official URLs on 2027-01-02.
- No Apple notarization/hardened runtime (no Developer ID certificate here).
- No fuzzing of malformed directory entries, permission-denied trees, or multi-million-file load test; no automated golden-image UI test.
- Only macOS 26.6 / Apple Silicon was tested (minimum claimed 15.0+).
- `blood profile` sampler not run (provenance receipt tooling error).
