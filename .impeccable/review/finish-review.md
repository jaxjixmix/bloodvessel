# BloodVessel — finish review (inline)

disposition: ship

No shipped impeccable subagent was available in this harness, so the finish review was run inline from `degraded/finish-reviewer.md` over the final captures. Native surface: `impeccable detect` does not apply (HTML/CSS only); no detector ran. No shipping raster assets exist — the interface is drawn in code, and the PNGs in this directory are evidence captures of a synthetic `HOME` fixture, not product assets.

## persistence
- `PRODUCT.md` exists with platform, users, purpose, scope, constraints, and research evidence.
- Code-led build (Operate surface); no comp-led state file or approved comp required. Surface brief `.impeccable/surfaces/src-main-blood.md` carries all six blocks and `seed:5059c285d622ee11`.
- `DESIGN.md` and `.impeccable/design.json` written from the built world.

## fidelity
- THESIS/OWN-WORLD/STORY/FIRST VIEWPORT match the restyled "night-shift haematology" brief: oxblood panel with ruby-glass vessel and blood-fraction strata; venous-ground inspector; ivory type; arterial-red checkboxes; ivory safe primary; deep-arterial danger only on Trash states; 44 pt tabular total; rows with checkbox/chip/title/caption/size/Paths; dark native window chrome.
- Evidence inspect-register: `desktop.png`, `expanded.png`, `dialog.png`, `receipt.png`, `permanent-dialog.png`, `trash-receipt.png` — all valid, non-blank, top of window visible, matching state names.
- Craft floor: no gradient text, no decorative glass/blur, no hard-offset shadows, no emoji/Unicode icon substitutes (SF Symbol checkmark is the one icon), no nested cards, no kicker above a heading. The 4 pt category chip is a functional color key shared with the strata, not decoration.
- Contrast (measured sRGB): ivory on venous ground 16.2:1; dusty rose on venous ground 8.6:1; panel text on oxblood 11.7:1; dusty rose on oxblood 8.0:1; ivory on arterial checkbox 4.8:1; ivory on deep-arterial danger 4.6:1; ink-dark on ivory primary 15.9:1; danger text on action bar 8.8:1; ivory on dialog wine 14.8:1; dusty rose on dialog wine 7.9:1.

## ceiling
- Reached for the Operate register: the vessel is the single signature move; the rest is disciplined native UI. No unused native devices worth adding (no web motion, no extra charts needed).

## material_fixes
Resolved during the build/review loop:
- Fixed the overlay being laid out below the action bar; confirmation now fills the window as a true modal and centers (re-captured in `dialog.png`, `permanent-dialog.png`).
- Fixed "Paths"/"Dismiss" text clipping by sizing hit targets to content and clearing default button fill.
- Fixed decimal byte rounding carrying `20.97 MB` to `20.0 MB` (now `21.0 MB`); covered in `engine_tests.blood`.
- Preserved category selection across Rescan and the post-clean rescan so a deselected category never re-arms itself.
- Clarified permanent-Trash confirmation copy so it does not say Trash contents "move to Trash".
- Renamed the product to BloodVessel and restyled the whole surface to the user-requested professionally-bloody palette; recaptured all six states in the dark theme without layout regressions.
Open limitations (documented in README/research notes, not defects against the brief): no watchdog thread for a hung syscall; APFS clone overlap not observable; no Finder Put Back metadata on staged entries; Trash needs Full Disk Access to inspect.

## keep
The vessel readout, the honest "moved vs permanently removed" copy, the drawn-mark vs danger rule (arterial selection vs scarlet/deep-arterial Trash), ivory safe-primary lead, and the compact row hierarchy.


## 0.2.0 addendum (2027-01-02)
- Captures refreshed at 840×620 and min size 780×580 (`min-780x580.png`) from the signed 0.2.0 app against synthetic HOME: desktop, expanded, dialog (Cancel focus ring visible), receipt (with Restore), permanent dialog, Trash receipt.
- New states reviewed: chunked scanning/Cancel (state/unit tested; Cancel placeholder verified in AX tree), Restore success note in receipt, focused Cancel on dialog open, reduce-motion-aware strata spring (code path; OS toggle not changed).
- No new visual craft issues. Disposition stays **ship** for the 0.2.0 surface; competitors remain unmeasured; notarization remains blocked.
