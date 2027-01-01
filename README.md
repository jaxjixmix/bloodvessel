# BloodVessel

[Website](https://jaxjixmix.github.io/bloodvessel/) · [Download latest DMG](https://github.com/jaxjixmix/bloodvessel/releases/latest) · [Benchmarks](benchmarks/README.md) · [Audit](docs/AUDIT.md)

A safe, honest Mac storage cleaner written in [Blood](https://blood-lang.org) 0.0.30. It reads a small allowlist of regenerable user-level locations, shows allocated bytes per category before touching anything, moves selected entries to the Trash, and reports what was staged instead of pretending the space is already free.

![BloodVessel main window](.impeccable/review/desktop.png)

## Run it

macOS 15+ on Apple Silicon with Xcode Command Line Tools and Blood 0.0.30 on `PATH`:

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood lint
blood build bloodvessel.main -o bloodvessel
./bloodvessel
```

The window opens after the first scan completes (typically a few seconds for large caches). Dependencies lock to `ui`, `ui.app`, and `ui.tokens` in `package.lock`; no network access happens at runtime.

## Install from DMG

Grab `BloodVessel-0.2.1.dmg` (1.47 MB) from the GitHub Releases page (maintainer local copy: `dist/BloodVessel-0.2.1.dmg`):

1. Open the DMG and drag `BloodVessel.app` to `Applications`.
2. Or with Homebrew:

```sh
brew tap jaxjixmix/tap
brew install --cask bloodvessel
```

The app is **ad-hoc signed but not notarized** (no Apple Developer ID yet). On first launch, right-click `BloodVessel.app` → **Open**, or approve it in System Settings → Privacy & Security → **Open Anyway**. If macOS quarantined a downloaded copy: `xattr -dr com.apple.quarantine /Applications/BloodVessel.app`.
3. Requires macOS 15+ on Apple Silicon.

DMG SHA-256: `023bd6cb20f2d73fc27a1f05258e1343181930ba8d3015a351a8ca5b99a3a45e`.

## What it scans

| Category | Allowlisted locations | Notes |
|---|---|---|
| User caches | direct children of `~/Library/Caches` | Excludes `com.apple.*`, browser cache stores (`Google`, `Firefox`, `BraveSoftware`, `com.brave.Browser`, `Microsoft Edge`, `com.microsoft.Edge`, `Arc`, `company.thebrowser.Browser`, `Chromium`, `Mozilla`), and `Homebrew` / `pip` (counted under Developer caches) |
| Logs & reports | direct children of `~/Library/Logs` | Includes `DiagnosticReports` |
| Developer caches | direct children of `~/Library/Developer/Xcode/DerivedData`, `~/Library/Developer/CoreSimulator/Caches`, `~/Library/Caches/Homebrew`, `~/Library/Caches/pip`; whole `~/.npm/_cacache` directory | Never Xcode Archives, project sources, `node_modules`, or container VM disks |
| Trash | direct children of `~/.Trash` | The only permanent action. Usually needs Full Disk Access to inspect; without it BloodVessel reports the category as unreadable rather than empty |

Nothing else is read or changed. No Documents, Desktop, browser profiles, Application Support, preferences, `/Library`, or system files.

## Flow and safety

1. **Scan** measures allocated blocks (`st_blocks × 512`, matching how much disk the bytes occupy) rather than logical file length, counts hard-linked files once by `(device, inode)`, does not count directory inode blocks, and never follows symbolic links.
2. **Review** shows each category's size, file count, and top-level entries (`Paths`). Unreadable subtrees are counted and reported; unreadable is not shown as zero.
3. **Confirm** lists exactly what will move. Safe categories move to `~/.Trash` with collision-safe names and stay recoverable. Selecting Trash switches the primary action and confirmation copy to a permanent, vermilion warning.
4. **Execute** re-validates every target at the boundary: it must still be a direct, non-excluded child of an allowlisted root, must not be a symlink, and its `(device, inode)` must match the scan. Anything changed or moved is skipped and reported in the receipt.
5. **Receipt** reports staged bytes, permanently removed bytes, and skipped entries separately. Staging does not free space; the copy says to empty Trash to reclaim it. A rescan after cleaning refreshes the categories while preserving the user's selection intent.

The app uses user-level permissions only: no root, no privileged helper, no TCC Full Disk Access requirement (granting it only makes the Trash category readable and cleanable). It never sends telemetry and has no update/rule downloads.

## Permissions

BloodVessel needs no special permission to clean the safe cache and log categories — it runs as your user and touches only the allowlist. **Full Disk Access is optional** and only needed to inspect and permanently empty `~/.Trash` (and any other protected folder that shows as unreadable).

1. Scan. When a location is unreadable, the footer shows **Open Settings** next to "Unreadable places (like Trash) need Full Disk Access."
2. Click **Open Settings** — it opens System Settings → Privacy & Security → Full Disk Access. (Or open that pane manually.)
3. Turn **BloodVessel** on (click **+** and pick `/Applications/BloodVessel.app` if it is not listed yet).
4. Quit and relaunch BloodVessel, then press **Rescan**. Trash should now show its contents; skipped counts drop.

The app cannot toggle this permission itself — macOS only allows the user to grant it. Do not confuse this with the first-launch Gatekeeper step (right-click → Open) for the ad-hoc signed DMG; that is separate from Full Disk Access.

## Honest limitations

- Staging moves entries into `~/.Trash` with a plain same-volume `rename`, so Finder's "Put Back" metadata is not written; restore manually from Trash if needed.
- APFS clone extents shared between files are counted per inode because user space cannot observe clone overlap. Local Time Machine snapshots can keep deleted blocks allocated until they expire.
- In-place content changes to the same inode between scan and clean are not detected; replacement, removal, and symlink swaps are refused.
- A successful `rename` into Trash does not mean space is free. Only emptying Trash (and releasing snapshots/clones/open descriptors) returns blocks; BloodVessel never claims otherwise.
- `~/.Trash` is TCC-protected. Without Full Disk Access, BloodVessel cannot list or permanently clean Trash; it shows that state explicitly. Moving other categories into Trash still works.
- Scanning is single-threaded and blocking; a cold scan of a large `~/Library/Caches` can take several seconds. Project build outputs such as `target/` and `node_modules/` are intentionally out of scope, and browser cache stores are excluded by name.
- Only the default home-relative macOS locations are supported; non-default `HOME` works (used by the test fixture), other platform layouts are out of scope.

## Benchmark (BloodVessel vs other Mac cleaners)

Measured on Apple M2 · 24 GiB · macOS 26.6: BloodVessel scans the real allowlisted home in **0.46 s warm / 1.92 s first run** (36,718 files, 11.58 GB candidate bytes), with a **1.47 MB DMG**, **2.0 MB app bundle**, **11.8 MB peak scan RSS**, and **82–94 MB idle window RSS**. Official downloads for comparison: CleanMyMac 261.2 MB, CCleaner 39.1 MB, DaisyDisk 8.1 MB, OnyX 7.8 MB, AppCleaner 4.1 MB. Competitor scan speed and RSS were **not measured** — running commercial cleaners behind licenses/admin helpers was out of scope for this read-only benchmark. Full tables, feature differences, prices, and caveats: [`benchmarks/README.md`](benchmarks/README.md).

## Research basis

- DiskBee Engineering Team, *Reclaiming Storage on macOS: A Mechanism-Level Survey of Space Accounting, Reclamation Safety, and Ecosystem Garbage Collection*, technical report, Zenodo, 2026-12-24. DOI [10.5281/zenodo.25592432](https://doi.org/10.5281/zenodo.25592432), OpenAlex [W7254334744](https://openalex.org/W7254334744). Downloaded PDF and notes: `docs/research/macos-reclamation.md`.
- Browser caches contain user data and are forensic artifacts: Chand, Sharma, Kabir (2025), *Advancing Web Browser Forensics*, SN Computer Science 6(4):355, DOI 10.1007/s42979-025-03921-6, OpenAlex W4409191816; Aas (2025), *Analysis and identification of novel forensic artifacts in macOS*, University of Oslo, OpenAlex W7236888915.

The paper's invariants that the code implements: allocated vs logical accounting; hard-link dedup; no symlink traversal; unreadable ≠ zero; scan-time identity capture plus execution-time revalidation and allowlist enforcement; staged Trash semantics with no freed-space claim; exclude system caches, browser user data, Xcode Archives, Docker images, and shared CAS internals.

## Design

- Product truth: `PRODUCT.md` (native macOS window, safe essentials, scan → review → clean).
- Visual system: `DESIGN.md` and `.impeccable/design.json` — "night-shift haematology": a dark venous bench, oxblood vessel panel, ruby-glass vessel with blood-fraction strata (erythrocyte red, plasma gold, buffy rose, arterial scarlet for Trash), ivory type with tabular numerals, arterial checkboxes, ivory safe primary actions, and deep-arterial danger states. Professionally bloody, never gore.
- Surface brief: `.impeccable/surfaces/src-main-blood.md`.
- Design roll: `.impeccable/questions/roll.json` (seed `seed:5059c285d622ee11`).
- Review evidence: `.impeccable/review/*.png`, captured from the built native window. Data in those captures comes from a synthetic `HOME` fixture (labeled demo data); sizes are real allocated-block measurements of that fixture.

## Audit

Security, performance, accessibility, and packaging audit report with remediation log: [`docs/AUDIT.md`](docs/AUDIT.md). Latest release: `v0.2.1` (non-blocking progressive scan with Cancel, receipt Restore, root FileId binding, dialog focus, reduce-motion-aware strata, 20 tests).

## Tests

`blood test` runs 20 tests:

- `engine_tests.blood`: decimal byte formatting and rounding; real temp-directory scan with excluded stores, hard-link dedupe, symlink refusal, allocated bytes; allowlist path checks; staging clean; permanent Trash clean; inode-change refusal; symlink-swap refusal; selection helpers.
- `ui_tests.blood`: honest receipt/caption copy; confirm/cancel/clean/scan state transitions, selection preservation, and post-clean Trash accounting.

A scan-only benchmark entry lives in `bench.blood` (`blood build bloodvessel.bench.main -o /tmp/bv-bench`; run with `HOME=<dir> /tmp/bv-bench`).

Tests cover Trash-root and allowlist-root symlink refusal, root-directory replacement, Trash collision naming, missing targets, depth-cap reporting, missing-Trash creation, modal-state guards, chunked scan/cancel/rescan restore, and receipt Restore conflicts/retry.

The native window itself was verified interactively with the `agent-desktop` accessibility tree and window screenshots: expand/collapse paths, toggle categories, Cancel and Escape in the confirmation dialog, move to Trash, permanent Trash clean, receipt display and Dismiss, and auto-rescan.
