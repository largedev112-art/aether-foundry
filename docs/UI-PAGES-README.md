# Aether Foundry — page examples (B Picture-Book, example stage)

Tyler picks per page; then bible/prompts/bundle lock. All mockups 390px layout
(rendered 780×1688 @2x), real pixel assets, text floors kept, sky-progress strip,
tabs = distinct BUTTONS, ICON ONLY when unlocked; locked tab = greyed lock icon
only (no name/chapter on tab; tap shows toast "Unlocks at Chapter N").

## Foundry — page-foundry-b-final.png (1 strong)
B final: half-height tap box, Barnaby fills it, x1/x5/x10/Max, mission card,
Fever bar, generator rows, locked row, next-upgrade strip.
Variant notes: Fever chip could move into bar; mission card collapses after Ch 40.

## Research — A branch list (recommended) vs B tree grid
- A: branch tabs + node rows with effect/cost/locked chapter; Echo-7 guide card.
  Readable, buildable, costs always visible.
- B: 3-column tree with connectors + detail card. Shows build shape; node names
  cramped, costs hidden until tap.
Recommendation: A, with B's detail card on node tap.

## Ops — A list (recommended) vs B board
- A: Contracts then Expeditions as rows with progress/rewards; Echo-7 guide.
- B: Overclock banner + 2×2 cards (Contracts/Expeditions/Vault/Daily) + offline card.
Recommendation: B top banner + A rows below it (hybrid): Overclock always visible,
rows carry the detail. Mockups show both halves.

## Ascend — locked + unlocked states (both needed)
- Locked (before Ch 17): arch art, "Unlocks Ch. 17", what persists, threshold preview.
  Note: tab itself shows only greyed lock; this page is the tap-through preview.
- Unlocked: pending Shards hero, threshold progress, kept-vs-reset card,
  Constellation rows, big Ascend button (confirm dialog in build).

## Trophies — A stamps-first vs B archive-first
- A: achievement stamp grid (38), Story Archive card, Core armory card.
- B: Story Archive panel thumbnails first, achievements/armory rows below.
Recommendation: A — achievements are the daily reason to open the tab; archive
one tap away. B if Tyler wants story front and center.

## Story panel + dialogue — A panel+dialogue card (recommended) vs B full-bleed
- A: gold-framed finished panel, chapter title, dialogue card with headshot,
  tap to continue. Picture-book page feel, text never over art.
- B: full-bleed panel, narration block below, Continue button. Bigger art,
  dialogue headshots lost.
Recommendation: A for dialogue beats, B for narration-only beats — same system.

## Settings — page-settings.png (1 strong)
Sound/mute/quality/reduced-motion rows, 3 save slots, export save.
Bible: Quality Low/Balanced/High + mute; nothing relies on sound.
Variant: sliders instead of On/Off for SFX volume if Tyler wants them.

## Tap-area scene asset (Dec 17 late)
- `pixel-sprites/backgrounds/reactor-hall-tap-strip.png` (1448x760): calm wide reactor-hall strip — plain indigo wall, small offset porthole, edge pipes/lanterns, clear stone floor with central plinth. Replaces zoomed portrait shell crop in tap box.
- Placement (all 8 Barnaby stages): trim sprite alpha bbox (all stages share feet baseline), scale to ~92% of tap-box height, center horizontally, feet bottom-aligned on plinth (~93% of box height), soft elliptical contact shadow under feet. Whole box is tap target; TAP/Fever chips in top corners clear of sprite.
- Manifest/bundle: add as backgrounds/reactor-hall-tap-strip, placement Foundry tap area background; Barnaby stage sprite layered on top in code.

## Barnaby set law (Tyler, Dec 17 22:15 CST)
Tap-screen room = reactor hall set everywhere. Barnaby (it/prop) one spot: center, base ON circular plinth top surface (front rim visible below base), contact shadow on plinth. Same room/plinth/spot in every panel showing it; vault/other sets have no Barnaby. Tap placement: stage sprite height 322 (2x render), base y=668 in 780x1688 mockup, shadow ellipse y646-682.

## Spacing system (Tyler, Dec 17 22:17)
One scale everywhere (1x): 8 / 12 / 16 / 24. Major sections 16 apart, cards/rows/chips/buttons 12 apart, card internal padding 12, page margin 16. Text centred in chips, toggle, buttons, nav, currency unit, and status lines; left-aligned only for row titles/subtext and headings. Sky dots evenly distributed across the strip left of the right-aligned "Ch n/40" label, vertically centred on it. Ample, even padding for a cohesive rhythm at 360/390/430.

## Sparks header centring (Tyler, Dec 17 22:23)
The Sparks NUMBER itself is centred on screen, with the word "Sparks" centred
beneath it. The sparks icon is NOT part of the centring calculation: it sits
at a fixed gap (8px at 1x) to the left of the number and moves with the
number as digit count changes, so the number stays centred at any magnitude
(94, 1,294, 128,400 all centre identically). Gemini implementation: centre
the number element; position the icon absolutely offset from the number's
left edge — never centre icon+number as a group. Extra padding (12px at 1x
beyond the section gap) between the chapter dot row and the Fever/readout
chip row.


## Buttons, never bare text (Tyler 2026-12-17 22:25)

Anything tappable renders as a distinct button with chrome and centred text, min 48px target height: generator Buy, research Buy, ops Claim/Go/Launch, upgrades, Ascend, settings toggles/actions, story Continue. States: primary gold (buy/confirm), teal (go/claim/open/on), disabled grey (not yet claimable / off), owned outline, locked dark with chapter. Never bare action text.
