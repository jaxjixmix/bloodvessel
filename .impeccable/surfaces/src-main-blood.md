---
version: 1
slug: "src-main-blood"
primary_target: "src/main.blood"
related_targets: []
---

# BloodVessel — main window (native macOS)

Scope: the single BloodVessel application window, Operate surface. Visitor task: scan, review categories, choose what to clean, confirm, see the honest receipt. Audience: Mac users and developers recovering disk space. Constraints: safe essentials only; nothing deleted before confirmation; staged-to-Trash honesty; keyboard reachable; contrast >= 4.5:1 body; professionally bloody, never gore.

THESIS: A storage cleaner that behaves like a night-shift blood bank analyser: a dark venous bench, one ruby-glass vessel of centrifuged fractions, and a measured readout the user drains by choice — clinical, exact, and a little alive.

OWN-WORLD: Night-shift haematology. Venous-ground canvas (#14090B), oxblood vessel panel (#2B0C11), ruby-glass vessel (#43151C) with a 1 pt ivory-tinted rim, ivory text (#F2E8E1), dusty-rose secondary text (#C2A6A0), panel/tick text (#E3CBC5/#D8BFBA), hairline-wine rules (#42282D), edge-wine borders (#5C353A), action bar wine (#1D0C10), receipt wine (#241015) with #4E2A30 rule, dialog wine (#261117). Blood-fraction strata: erythrocyte red (#D14A4A) for User caches, plasma gold (#E0AE58) for Logs & reports, buffy rose (#C98F9A) for Developer caches, arterial scarlet (#F04F2E) for Trash. Arterial red (#C4212E) fills selected checkboxes with ivory checkmarks; safe primary buttons are ivory (#F2E8E1) with ink-dark text (#1A0A0D); danger primary is deep arterial (#C52C1C) with ivory-bright text; danger warning copy is #FF9380. SF Pro at two weights with tabular numerals, 1px hairlines, 5–14px corners, flat surfaces, dark native window chrome. No gradients, no glass blur, no gore, no decorative red.

STORY: The app scans; total reclaimable becomes the largest figure in ivory. A column of blood-fraction strata settles to the bottom of the ruby vessel; each matches a category row on the right. The user selects strata (arterial checkbox, bright stratum), the action bar counts only those, and Review opens a dialog — Move to Trash in ivory on the safe path, or Empty Trash & clean in deep arterial with a warning. The result is a receipt, not a celebration.

FIRST VIEWPORT (native 840x620, min 780x580): left 326 pt oxblood panel holds a ruby-glass vessel with bottom-aligned strata proportional to allocated bytes and a 5-tick scale in tick text at its right edge; selected strata brighten, unselected recede to 30%; allocation notes sit below in dusty rose. Right on venous ground: mark (plasma/buffy/erythrocyte bars) and "BloodVessel" wordmark, "Safe essentials only" pill, total reclaimable in the heaviest tabular ivory figure, dusty-rose subtitle, optional receipt, category rows with arterial checkbox, 4 pt fraction chip, ivory title, dusty-rose caption, right-aligned ivory size, and a 58 pt "Paths/Hide" ghost button; expanded entries list with fraction dots and sizes; allowlist footer in dusty rose. Bottom bar: staged-vs-permanent note in dusty rose (permanent in #FF9380) and the single ivory primary action, deep arterial when Trash is selected, with secondary Rescan. Confirmation dialog: 440 pt dialog-wine panel over a 68% near-black scrim with soft elevation, selected-category list, Cancel + ivory/danger confirm, Escape cancels.

FORM: grounded direction 5 of 7, code-led; seed:5059c285d622ee11.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
