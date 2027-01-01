---
name: BloodVessel
description: A measured, honest Mac storage cleaner with a night-shift haematology look
colors:
  venous-ground: "#14090B"
  oxblood-panel: "#2B0C11"
  ruby-glass: "#43151C"
  ivory: "#F2E8E1"
  ivory-bright: "#FBF5F0"
  ink-dark: "#1A0A0D"
  dusty-rose: "#C2A6A0"
  panel-text: "#E3CBC5"
  tick-text: "#D8BFBA"
  hairline-wine: "#42282D"
  edge-wine: "#5C353A"
  bar-wine: "#1D0C10"
  pill-wine: "#211014"
  receipt-wine: "#241015"
  receipt-rule: "#4E2A30"
  dialog-wine: "#261117"
  arterial: "#C4212E"
  arterial-hover: "#D32F3C"
  arterial-pressed: "#96151F"
  danger-fill: "#C52C1C"
  danger-hover: "#B72718"
  danger-pressed: "#961D11"
  danger-text: "#FF9380"
  erythrocyte: "#D14A4A"
  plasma: "#E0AE58"
  buffy: "#C98F9A"
  scarlet: "#F04F2E"
typography:
  display:
    fontFamily: "SF Pro (system semibold)"
    fontSize: "44px"
    fontWeight: 600
    lineHeight: 1.05
    fontFeature: "tnum"
  title:
    fontFamily: "SF Pro (system semibold)"
    fontSize: "22px"
    fontWeight: 600
  row-title:
    fontFamily: "SF Pro (system semibold)"
    fontSize: "14px"
    fontWeight: 600
  body:
    fontFamily: "SF Pro (system regular)"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.35
  caption:
    fontFamily: "SF Pro (system regular)"
    fontSize: "11.5px"
    fontWeight: 400
  note:
    fontFamily: "SF Pro (system regular)"
    fontSize: "10.5px"
    fontWeight: 400
rounded:
  chip: "2px"
  checkbox: "5px"
  control: "6px"
  button: "9px"
  panel: "10px"
  vessel: "14px"
  pill: "999px"
spacing:
  hairline: "1px"
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "14px"
  xl: "22px"
  gutter: "26px"
components:
  button-primary:
    backgroundColor: "{colors.ivory}"
    textColor: "{colors.ink-dark}"
    rounded: "{rounded.button}"
    padding: "0 17px"
    height: "40px"
  button-primary-hover:
    backgroundColor: "{colors.ivory-bright}"
    textColor: "{colors.ink-dark}"
    rounded: "{rounded.button}"
  button-danger:
    backgroundColor: "{colors.danger-fill}"
    textColor: "{colors.ivory-bright}"
    rounded: "{rounded.button}"
    padding: "0 17px"
    height: "40px"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.ivory}"
    rounded: "{rounded.button}"
    padding: "0 15px"
    height: "40px"
  checkbox:
    backgroundColor: "{colors.arterial}"
    textColor: "{colors.ivory-bright}"
    rounded: "{rounded.checkbox}"
    size: "22px"
  category-row:
    backgroundColor: "{colors.venous-ground}"
    textColor: "{colors.ivory}"
    padding: "11px 2px"
  scope-pill:
    backgroundColor: "{colors.pill-wine}"
    textColor: "{colors.dusty-rose}"
    rounded: "{rounded.pill}"
    padding: "5px 10px"
  receipt:
    backgroundColor: "{colors.receipt-wine}"
    textColor: "{colors.ivory}"
    rounded: "{rounded.panel}"
    padding: "10px 14px"
---

# Design System: BloodVessel

## Overview

**Creative North Star: "Night-shift haematology"**

BloodVessel looks like a blood bank analyser running after hours: a dark venous canvas, one oxblood panel, and a ruby-glass vessel in which a centrifuged sample has settled into distinct fractions. The blood reference is clinical and exact, never horror: no splatter, no gore, no horror lettering, no decorative red beyond the measured strata and the danger states.

The interface keeps the earlier structural thesis: one calibrated vessel is the entire readout, every stratum matches a category row, and the user drains only what they choose. Expression lives in palette, density, tabular numerals, and the vessel; navigation and controls stay native and standard. The vessel is a readout, never a control — every action is a labeled button, checkbox, or disclosure in the row list.

**Key Characteristics:**
- Night blood bank: venous-ground canvas, oxblood vessel panel, ruby glass vessel, ivory type.
- Centrifuged fractions carry category identity: erythrocyte red, plasma gold, buffy rose, arterial scarlet for Trash.
- Arterial red is the selection mark (checkboxes); deep arterial fill and bright scarlet are reserved for irreversible Trash states.
- Ivory fills the safe primary action with ink-dark text, so the safe path always outranks the danger path.
- Hairlines divide rows; flat surfaces everywhere except the confirmation panel's elevation; dark native window chrome.
- No shadows on content, no gradients, no glass blur, no icons beyond the native checkbox checkmark.

## Colors

A drenched dark-blood palette with clear clinical roles: near-black venous ground, oxblood structural panel, ivory text, dusty-rose secondary text, and three blood-fraction strata colors plus one danger scarlet.

### Structure
- **Venous ground** (`#14090B`): inspector ground and window background.
- **Oxblood panel** (`#2B0C11`): left vessel panel.
- **Ruby glass** (`#43151C`): vessel interior behind the strata, with a 1 px ivory-tinted rim.
- **Action bar wine** (`#1D0C10`): bottom action bar, separated by a hairline-wine border.
- **Pill wine** (`#211014`): "Safe essentials only" capsule.
- **Receipt wine** (`#241015`) and **receipt rule** (`#4E2A30`): the receipt block.
- **Dialog wine** (`#261117`) and **edge wine** (`#5C353A`): confirmation panel and button borders.

### Text and marks
- **Ivory** (`#F2E8E1`): primary text, total, row titles, dialog titles. **Ivory bright** (`#FBF5F0`): safe primary button hover and text on red.
- **Ink dark** (`#1A0A0D`): text on ivory primary buttons.
- **Dusty rose** (`#C2A6A0`): captions, secondary notes, footer, dialog body.
- **Panel text** (`#E3CBC5`) and **tick text** (`#D8BFBA`): vessel header, notes, and scale labels.
- **Hairline wine** (`#42282D`): row and footer rules; **edge wine** (`#5C353A`): button outlines.
- **Arterial** (`#C4212E`): selected checkboxes (hover `#D32F3C`, pressed `#96151F`) and focus accent.

### Blood fractions and danger
- **Erythrocyte** (`#D14A4A`): User caches stratum and chip.
- **Plasma** (`#E0AE58`): Logs & reports stratum and chip.
- **Buffy** (`#C98F9A`): Developer caches stratum and chip.
- **Scarlet** (`#F04F2E`): Trash stratum and chip — the hottest ink on screen.
- **Danger fill** (`#C52C1C`): irreversible button fill (hover `#B72718`, pressed `#961D11`); **danger text** (`#FF9380`): warning copy on the bar.

**The Drawn-Mark Rule.** Arterial red is the selection mark, drawn only inside checkboxes and focus rings. Scarlet and the deeper danger fill belong only to the Trash stratum and irreversible actions; they never decorate a safe control.

**The One Safe Lead Rule.** The safe primary action is ivory with ink-dark text; the danger primary is deep arterial with ivory text. When both are on screen, the safe path is always the brighter, larger-feeling action.

## Typography

System SF Pro at two weights plus tabular numerals for every figure. The total is 44 pt semibold; the wordmark is 22 pt semibold; category titles are 14 pt semibold; captions are 11.5 pt regular; vessel notes are 10.5 pt regular. Tabular digits keep row sizes and scale ticks aligned. All secondary text sits in dusty rose or panel text — never gray.

**The Quiet Instrument Rule.** There is one display moment — the total — and one editorial moment — the vessel caption. Everything else is 13 pt or smaller with plain labels; no micro-headings above headings.

## Layout

Single 840 × 620 pt dark-native window, minimum 780 × 580. The body splits 326 pt (oxblood vessel panel) and remaining width (venous inspector). The action bar spans the full width at the bottom, 68 pt tall. The inspector stacks the wordmark row, total block, optional receipt, scrollable category list, and a two-line allowlist footer. Category rows use 11 pt vertical padding; expanded entries indent 50 pt under a 6 pt blood-fraction dot.

## Elevation & Depth

Flat by default: the vessel reads as glass through its ruby fill and 1 pt ivory-tinted rim, not through glow. The only elevation is the confirmation panel — `shadow_blur: 32`, `shadow_dy: 14`, `shadow_alpha: 0.5` over a 68% near-black venous scrim — because it must sit above and interrupt the flow. The receipt is tonal (receipt wine with a 1 pt lighter rule), not floating.

## Shapes

Corners are modest and functional: 2 pt category chip, 5 pt checkbox, 6 pt small text buttons, 9 pt action buttons, 10 pt receipt, 14 pt vessel and dialog, 999 pt capsule for the scope pill. Vessel strata use 4 pt rounded corners with 2 pt ruby-glass gaps so the stack reads as settled layers rather than a flat bar. No squircles, no sharp controls, no decorative geometry.

## Components

- **Primary button** — ivory fill, ink-dark semibold label, 9 pt radius, 40 pt tall, 17 pt horizontal padding; hover ivory-bright, pressed `#D8CCC4`. Disabled drops to 36% opacity and becomes inert.
- **Danger button** — same geometry, deep arterial fill (`#C52C1C`), ivory label; used only when Trash is selected or as the confirmation's final action.
- **Secondary button** — transparent fill, 1 pt edge-wine border, ivory label; used for Rescan and Cancel; hover ivory at 8%, pressed at 15%.
- **Checkbox** — 22 pt rounded square, arterial fill with an ivory checkmark when selected; 1.5 pt ivory 42% border when unselected; 36% opacity and inert when the category is empty or unreadable. Checkmark is the native SF Symbol `checkmark`.
- **Category row** — checkbox, 4 pt blood-fraction chip, title + dusty-rose caption stack, tabular ivory size, and a 58 pt "Paths/Hide" ghost button. Hairline-wine rules divide rows; disabled rows drop ivory ink to 36%.
- **Vessel** — 158 × 384 pt ruby-glass card on the oxblood panel, bottom-aligned strata proportional to allocated bytes (316 pt usable budget, 8 pt minimum) that settle/drain via a `REFLOW` spring and snap under Reduce Motion, 54 pt graduated scale with ticks in ivory 26% and labels in tick text (total, half, zero).
- **Receipt** — receipt-wine block with ivory "Receipt" title, a Restore outline button while staged entries remain, Dismiss ghost button, and one sentence of facts: moved bytes/entries, permanently removed bytes, skipped entries. Restore conflicts stay in the staged list for retry.
- **Confirmation dialog** — 440 pt dialog-wine panel over a 68% venous scrim with title, dusty-rose consequence copy, selected-category list with blood-fraction dots and ivory sizes, Cancel and primary/danger confirm. Cancel receives initial keyboard focus, Tab cycles Cancel ↔ confirm, Escape cancels, and clicks/shortcuts behind the scrim are blocked.

**The Honest Figure Rule.** Every byte count is an allocated-block measure of what is actually on disk; the vessel notes state hard-link dedupe and APFS clone limits. UI copy never says "freed" for staged entries — "moved to Trash" and "permanently removed" stay distinct everywhere.

## Do's and Don'ts

- Do keep scarlet and the deep danger fill only for Trash and irreversible consequences.
- Do keep the safe primary ivory with ink-dark text.
- Do keep arterial red as the selection mark in checkboxes and focus rings.
- Do use erythrocyte, plasma, buffy, and scarlet only for the category strata and their chips/dots.
- Do keep all secondary text in dusty rose or panel text.
- Don't add gore, splatter, blood drips, horror type, or decorative red.
- Don't add gradients, glow, glass blur, or extra shadows.
- Don't add icon buttons, emoji, or decorative glyphs; the checkbox check is the only icon.
- Don't call staged bytes "freed" or show an unreadable category as "0 B".
- Don't turn the vessel into a clickable file map or add a second visualization.
- Don't add cards inside cards; rows and hairlines carry the inspector.
