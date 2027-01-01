# Product

<!-- impeccable:product-schema 1 -->

## Platform

macOS desktop app (native window, drawn by Blood's `ui` library). Not web.

## Stack

delegated: Blood 0.0.30 with first-party `ui` and `ui.app` packages; no other runtime or language.

## Users

Mac users — especially developers — whose disk is filling up and who want to reclaim space without handing a black box permission to delete their files. They use the app in short, occasional sessions, usually right after macOS warns about low storage.

## Product Purpose

A safe, honest Mac storage cleaner. It scans only well-known, regenerable user-level locations, shows what it found before touching anything, moves selected items to the Trash (recoverable), and reports staged bytes rather than pretending they are already free. Success: the user sees where the space went, chooses what to clean, and never loses a file they did not mean to lose.

## Positioning

The cleaner that tells the truth about space. It reports allocated bytes (deduplicating hard links), refuses symlinks and protected paths at the execution boundary, and frames cleanup as recoverable Trash staging — not one-click junk deletion. Built natively in Blood.

## Operating Context

- Runs as a local macOS desktop window with user-level file access; no admin rights, no privileged helper, no Full Disk Access requirement.
- Scope confirmed with the user: Safe essentials only — user caches, logs, Trash, developer caches (Xcode, Homebrew, npm, pip, CoreSimulator). Never touches Documents, Desktop, browser profiles, system files, or Xcode Archives.
- Flow confirmed with the user: Scan → review → clean. Nothing is deleted until the user presses Clean; every category is individually selectable.
- Research basis: "Reclaiming Storage on macOS: A Mechanism-Level Survey of Space Accounting, Reclamation Safety, and Ecosystem Garbage Collection", DiskBee Engineering Team, Zenodo, 2026-12-24, DOI 10.5281/zenodo.25592432. See `docs/research/macos-reclamation.md`.

## Capabilities and Constraints

- Scans: `~/Library/Caches` (top-level app caches; excludes Apple system caches, browser caches, and dev caches listed separately), `~/Library/Logs` (including DiagnosticReports), `~/.Trash`, and developer caches: Xcode DerivedData, CoreSimulator Caches, Homebrew cache, npm `_cacache`, pip cache.
- Shows allocated size per category, item count, and a transparent list of the paths behind each category.
- Cleaning other categories moves items into `~/.Trash` with a unique name; cleaning Trash permanently removes its contents and carries an explicit warning.
- Unreadable directories are reported as skipped/unknown, never counted as zero. Scan is bounded.
- Execution re-checks each target's identity (device + inode), rejects symlinks and anything outside the category's allowed root, and fails closed.
- No network, no telemetry, no auto-update, no rule downloads.
- Hard link duplicates are counted once via (device, inode); APFS clone overlap is not observable from user space, and reporting says so.
- No freed-space claim: staged bytes are shown as moved to Trash; the user must empty Trash for physical release. The app measures only what it can honestly report.

## Brand Commitments

- **Name:** BloodVessel — chosen for the user's request for a Blood-language-related name (their example pattern: openRoster → BloodShift); it ties the Blood language to the storage vessel in the UI.
- **Visual direction:** "professionally bloody" (user-directed, 2027-01-02) — a clinical night-shift haematology look: dark venous ground, oxblood panel, ruby-glass vessel, ivory type, blood-fraction strata, arterial selection marks, deep-arterial danger states. Never gore, splatter, horror lettering, or decorative red.

## Evidence on Hand

- Feynman literature search hit: OpenAlex W7254334744, DOI 10.5281/zenodo.25592432; PDF downloaded and read; key invariants quoted in `docs/research/macos-reclamation.md`.
- No user data, testimonials, benchmarks, or market claims exist; none may be fabricated.

## Product Principles

1. Honest accounting over dramatic claims.
2. Show first, delete second; recoverable by default.
3. Small allowance list, enforced twice (scan and execution boundary).
4. Unknown is not zero: report what could not be read.
5. The tool disappears into the task; the design communicates scale, state, and safety at a glance.

## Accessibility & Inclusion

Native macOS conventions: full keyboard navigation, visible focus, screen-reader labels through Blood's UI where available, body-text contrast ≥ 4.5:1, large text ≥ 3:1, reduced-motion preference respected, no color-only state cues.
