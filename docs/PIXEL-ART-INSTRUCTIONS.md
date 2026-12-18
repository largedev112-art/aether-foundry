# Pixel art instructions (current spec — detailed pixel art, Tyler-approved Dec 17, 2026)

- Art is detailed pixel-art PNGs in `public/` (302 files: 49 finished panels in
  `panels-layered/` + 253 sprites/plates in `pixel-sprites/`). No SVG anywhere;
  old SVG art is purged and must never be rendered or referenced. Do not
  redraw/recolor/filter/substitute art; no emoji/CSS-drawn replacements.
  Missing ID = report, never invent.
- Inject by asset ID only via `src/aether-foundry-pixel-sprites.tsx`
  (`PixelSprite`, `PixelAvatar`); preload all 302 via
  `src/aether-foundry-pixel-preload.tsx` AssetGate around the app root
  (honest progress, per-asset 8s timeout + 20s overall deadline, never soft-locks).
- `docs/pixel-manifest.json` (302 assets) is the ID/file/size/placement index;
  its `placementTable` is binding. `docs/layered-panels.json` layer lists are
  Muse's production record only (effects baked into the finished panel image);
  Gemini places finished flattened panels and never assembles art.

## Placement — every category, one surface

| Category | Surface |
|---|---|
| panel (49) | Story panel screen / Story Archive at its chapter beat |
| characters (11) | REFERENCE-ONLY DO-NOT-RENDER, except `characters/echo-7` tutorial guide only |
| poses (16) | Story/dialogue moment only; `poses/echo-7-*` guide-only, never gameplay/idle |
| headshots (8) | Dialogue avatar only: `PixelAvatar id="characters/<speaker>/headshot"`, shipped circle, `object-fit: contain`, no cover crop |
| thumbnails (19) | Archive/roster tile only, NEVER an avatar; non-speaker thumbnails never avatars; Barnaby thumbnails reference-only DO-NOT-RENDER |
| barnaby (8) | UI B tap box only: hero-sized filling whole gold-framed box, whole box tap target; panels reactor hall only, dead-centred on circular plinth, same spot/scale (Ch1,3,4,31,39,40b); nowhere else |
| buildings (24) | Ops Valley Board / building cards |
| generators (9) | Foundry generator cards |
| cores (20) | Research Core armory cards |
| icons (5) | HUD readouts / Fever bar (icon + value + unit) |
| props (12) | Story/dialogue prop inset + Story Archive |
| tabs (7) | Distinct bottom-nav BUTTON, icon only, no name; locked greyed lock icon only, toast "Unlocks at Chapter N" |
| location (40) | Story/chapter location header plate only; never gameplay background |
| backgrounds (41) | REFERENCE-ONLY DO-NOT-RENDER except backgrounds/reactor-hall-tap-strip (UI B tap-box backdrop only) |
| furniture (33) | REFERENCE-ONLY DO-NOT-RENDER (Muse production furniture/fixtures, already inside finished images) |

- Barnaby prop law: fixed main reactor prop in its one reactor-hall/Foundry
  tap spot, pronoun it/its, never a character/speaker/avatar/cast member,
  never anywhere else, nobody talks with it; painted smile + nameplate are
  decoration only (no hats/crowns/nightcaps); knock = governor timing cycle.
  Reactor-hall panels that show it: ch01, ch03, ch04, ch31, ch39, ch40b — absent from every other panel.
- Headshots vs thumbnails are different assets: dialogue avatars are the 8
  speaking-role headshots (Lyra, child Lyra, Echo-7, Vex by era, Marta,
  Sister Tower #4), cropped from the full sprite, shipped as finished circles.
  Barnaby/Gerald/desk cactus/Council have no headshot/avatar; Council words
  arrive as letter/memo text only.
- Reference anchors: one full-body sprite per character, one full plate per
  location; every appearance verified side-by-side vs its anchor, no drift.
- Layered-asset law is Muse production only: empty-shell backgrounds +
  premade furniture/fixtures layered by Muse into finished flattened
  panels/locations. Gemini receives finished images only — never assemble,
  generate, crop or recompose art; report missing/mismatched files.
  `furniture/vault-door` has 7 decorative gem insets; the nine Relic slots
  (two glowing, seven in silhouette) are Ch6 story/UI state.
- Gameplay screens plain (flat surfaces, no detailed plates behind UI);
  Echo-7 guide-only outside panels; sky law and Barnaby stages per bible
  Part Two. `image-rendering: pixelated`, aspect ratio always preserved.
- Text floors: nav 14px, body/dialogue 16px, secondary 14px, buttons/chips
  15px, HUD 14px, nothing below 12.5px at 360/390/430px.

- SET BIBLE (docs/SET-BIBLE.md, binding): 41 named sets (1-21 original +
  22-41 location-coverage: dispatch-room, generator-hall, vault-interior,
  antimatter-chamber, observatory-underside, gauge-room, canyon-mine,
  greenhouse-interior, valley-village-street, tower-4-interior,
  vex-cryo-quarters, kitchen-evening-room, historical-controls,
  historical-workshop-kitchen, future-spire-vision, crown-sky-circle,
  stardust-sky, childhood-home-exterior, foundry-spire-blue-valley,
  research-archive), fixed layout + furniture/fixture inventory + era gates;
  panel-to-set assignment in layered-panels.json. Nothing appears in a room
  unless it is in that set's inventory or the chapter's named story
  prop/machine. NO-FORCED-REUSE LAW (Tyler Dec 18 04:30): every distinct
  place has its own set/plate/shell; a panel uses the set where its moment
  happens — never shoehorn a beat into an existing room because that plate
  exists; a missing place is a reported gap, never a reused wrong room.
- UI Direction B Picture-Book (docs/ui-b-picture-book-360/390/430.png,
  binding visual spec): sky-progress strip 40 dots, Lyra-headshot mission
  card, gold-framed half-height tap box Barnaby hero filling box, Fever bar,
  buy toggle x1/x5/x10/Max, generator rows, next-upgrade row, 5 distinct
  icon-only tab buttons (locked greyed lock only + toast).


## FINAL UI LAWS (also in bible) (Tyler, Dec 17 2026 late — binding, supersedes earlier UI wording)
- Direction B Picture-Book. Final page mockups in docs/ui-pages/ (Foundry, Research A/B, Ops A/B, Ascend locked/unlocked, Trophies A/B, Story A/B, Settings) + docs/UI-PAGES-README.md are the binding visual spec; build every page to match. Recommended picks unless Tyler rules otherwise at review: Research A (+B detail card on tap), Ops hybrid (B Overclock banner + A rows), Trophies A, Story A dialogue / B narration.
- Tap box half-height, gold-framed; Barnaby (it, reactor prop, one spot) fills the whole box standing ON the plinth in the reactor-hall tap strip, contact shadow on plinth; ALL tap-box contents (background, sprite incl. steam, chips, floating numbers) clipped inside the rounded bounding box — nothing overflows.
- Buy toggle x1 / x5 / x10 / Max. Anything tappable is a distinct BUTTON with chrome and centred text, min 48px target, enabled/disabled/locked/owned states — never bare action text (Buy prices, Claim, Launch, Open, toggles, Continue).
- Tabs: distinct buttons, ICON ONLY when unlocked (no name); locked = greyed lock icon only (tabs/locked-greyed), no name/chapter on tab, tap toast "Unlocks at Chapter N".
- Spacing system 8/12/16/24 (1x): sections 16, cards/rows/chips/buttons 12, card padding 12, page margin 16 — ample even padding everywhere, cohesive rhythm. Text centred in chips/toggle/buttons/nav/currency/status; left only row titles/subtext/headings. Sky dots evenly distributed left of right-aligned Ch n/40.
- Sparks header: the NUMBER itself centred over the word "Sparks"; icon excluded from centring, fixed 8px gap left of number, moves with digit count (never centre icon+number as group). Extra padding between chapter dot row and Fever/readout chip row.
- Text floors: nav 14, body/dialogue 16, secondary 14, buttons/chips 15, HUD 14, nothing below 12.5 at 360/390/430. No overlap/clipping anywhere; example is the spec.

Same-room law (Tyler Dec 18 06:48 CST): consecutive panels in the same set show the identical room; only story state changes.
