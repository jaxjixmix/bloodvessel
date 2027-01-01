# BloodVessel — implementation record

Design was recorded first in `docs/plans/2027-01-01-design.md`, `PRODUCT.md`, and `.impeccable/surfaces/src-main-blood.md`; the palette was later restyled to the user-requested "professionally bloody" night-shift haematology world under the BloodVessel name. This is the executed task/verification record (superpowers-style plan, written up after execution).

## Tasks and files

1. **Product truth + direction** — `PRODUCT.md`, `.impeccable/surfaces/src-main-blood.md`, `docs/plans/2027-01-01-design.md`.
   Verified: user answered native window / safe essentials / scan→review→clean; user locked the assigned settling-column direction.
2. **Research** — `docs/research/macos-reclamation.md`.
   Sources: DiskBee survey DOI 10.5281/zenodo.25592432 (OpenAlex W7254334744); browser-forensics context DOI 10.1007/s42979-025-03921-6 (OpenAlex W4409191816), OpenAlex W7236888915.
3. **Engine** — `engine.blood`.
   Allowlist (`roots_for`), exclusions, allocated-block measurement via `std.os.lstat` + `stat_blocks`, hard-link dedupe by `FileId`, non-following walk, scan (`scan_home`), selection helpers, execution-boundary checks (`is_allowed_target`, `verify_and_clean`), Trash staging with collision-safe names, permanent Trash removal, receipt, decimal `format_bytes`.
4. **Engine tests** — `engine_tests.blood`.
   Temp-directory fixtures: allocated accounting, excluded Apple/browser/dev stores, symlink non-follow, hard-link dedupe, allowlist, staged clean, permanent Trash clean, inode-change refusal, symlink-swap refusal, selection helpers, byte formatting.
5. **Window** — `ui.blood`, `main.blood`, `package.blood`.
   Custom light native window via `ui.app.Runner` (same loop as `ui.app.run`); settling column vessel + scale, category rows, path expansion, receipt, allowlist footer, confirmation dialog with Escape/Cancel and scrim, action bar, keyboard shortcuts (Cmd+R rescan, Cmd+A select-safe-all, Escape cancel), selection-preserving rescan, honest copy.
6. **UI tests** — `ui_tests.blood`.
   Delegate-free tests of receipt/caption copy plus `on()` flow: toggle, AskClean, Cancel, ConfirmClean, auto-rescan, selection preservation, post-clean Trash accounting.
7. **Native verification** — `.impeccable/review/*.png` against a synthetic `HOME=/tmp/bloodvessel-demo-home` fixture (created with `mkfile` for real allocated blocks), driven with `agent-desktop snapshot/click/press` and captured with `screencapture -l <cgwindowid>`.
   Covered: Rescan, expand/collapse Paths, toggle Trash (danger state), confirmation dialog, Escape cancel, Move to Trash + receipt + Dismiss, post-clean auto-rescan, permanent Trash confirmation + receipt, empty Trash. No real user files were cleaned during verification. Screenshots were re-captured after the name change and blood restyle.
8. **Design docs** — `DESIGN.md`, `.impeccable/design.json`.

## Release packaging + benchmark

- `bench.blood`: scan-only benchmark entry printing `scan_ms` and per-category totals for `$HOME`.
- `benchmarks/README.md`: measured BloodVessel speed/RSS/size on Apple M2 + fixture docs, plus sourced comparison table against CleanMyMac, CCleaner, DaisyDisk, OnyX, AppCleaner, Lemon, built-in macOS Storage, with explicit "not measured" for competitor runtime/memory.
- `dist/BloodVessel.app` (ad-hoc signed, Info.plist 0.2.1) + `dist/BloodVessel-0.2.1.dmg`; bundle id `dev.bloodvessel.app`, custom icon from the vessel palette. DMG verified with `hdiutil verify`, mounted, app launched from the mounted volume, signature verified, then detached. SHA-256 `023bd6cb20f2d73fc27a1f05258e1343181930ba8d3015a351a8ca5b99a3a45e`.
- Public repo: https://github.com/jaxjixmix/bloodvessel (main); website https://jaxjixmix.github.io/bloodvessel/; releases `v0.1.0`, `v0.1.1`, `v0.2.0`, `v0.2.1` (current DMG asset); Homebrew tap https://github.com/jaxjixmix/homebrew-tap (`brew tap jaxjixmix/tap && brew install --cask bloodvessel`).
- 0.2.1 premium loop: chunked progressive scan + Cancel, root FileId binding, receipt Restore with verified staging map, dialog auto-focus, reduce-motion-aware strata spring; 20 tests pass; site published from `gh-pages` and assets refreshed.

## Final verification commands

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check     # ok: check
blood test      # 10 passed, 0 failed, 0 refused
blood lint      # ok: 0 lint findings
blood build --dev bloodvessel.main -o /tmp/bloodvessel   # ok: built
```

Native detector (`impeccable detect`) is for HTML/CSS and was not run; native review evidence is the window captures and accessibility tree. No shipping raster assets exist (the UI is drawn in code); `.impeccable/review/*.png` are evidence captures, not shipped assets. A newer Impeccable (v4.13.22) is available; per its instruction the update was not run this session.
