# Aether Foundry — File 1 of 2: Bible (story, pixel-art direction, mechanics, UI law)

**Current spec only.** Detailed pixel art (Tyler-approved Dec 17, 2026) is the
game's art and supersedes all previous SVG/vector art for this build; pixel
PNGs ship in `public/`, indexed by `docs/pixel-manifest.json`
(302 assets), injected by ID via `src/aether-foundry-pixel-sprites.tsx`,
preloaded via `src/aether-foundry-pixel-preload.tsx`. All numbers/gates/
totals come from File 2's game-data JSON (dataVersion 47), never hand-typed
from prose: 40 chapters, 1,841 mission Gems / 32 Shards, 672-Shard
Constellation. Precedence: Tyler's latest ruling > pixel manifest (asset
IDs/files) > File 2 JSON (numbers) > this bible (story/dialogue/mechanics) >
PIXEL-ART-INSTRUCTIONS.md (art placement). Story text is the approved rewrite (2-panel cold
open, one central question, hook discipline; story add-on parts carry the
same replacement sections), with Tyler's Dec 17 Barnaby prop law applied
throughout: Barnaby is the fixed reactor prop in its one reactor-hall spot,
pronoun it, never a character or anywhere else. Build/apply in small complete steps, save and
verify each, stop early at a safe checkpoint if tokens run low, and report
done vs remaining. If a design question is not answered here, ask Tyler — do
not invent systems, numbers, story, or art.

# Aether Foundry — Complete Story, Visual Style & Game Mechanics Bible

*One long, cohesive production document for a grounded incremental reactor game with a clean, minimal visual style: the opening lore, the full forty-chapter story with storyboard panels, the complete visual style, and an explanation of how every mechanic works together to make a great game.*

**Version basis:** `1.2-beta` (`versionCode = 3`) · Android · Kotlin + Jetpack Compose + Material 3 · Firebase Auth / Firestore cloud sync  
**Campaign shape:** 40 story chapters across four acts, 9 generator tiers, 20 Reactor Core shells, a 37-node Research Tree, an 18-node Astral Constellation, 7 Workshop Contracts, 6 Drone Expeditions, 9 permanent Vault Relics, and repeated Ascension resets across a simulated 60.0 active-hour engaged / 76.9 casual / 94.3 no-bonus campaign.

## Campaign shape

Forty full chapters carry the simulated 60.0/76.9/94.3 active-hour campaign (engaged/casual/no-bonus). Chapter IDs, unlocks and story gates are exactly as listed in Part Five and the game-data JSON; every machine tier, Reactor Core, Research node, Constellation skill, Relic, Contract, Expedition, currency, formula and pacing target in this bible is current spec. The story dialogue is one escalating narrative, the opening lore sits before Chapter 1, every chapter is storyboarded panel by panel, and the visual style and mechanics are explained as a single production-ready design.

---

# PART ONE — THE GAME AT A GLANCE

**Barnaby prop law (Tyler, Dec 17, 2026 — supersedes every earlier Barnaby
beat).** Barnaby is not a character. It is the fixed main reactor unit, a
prop, bolted in its one spot in the reactor hall — the Foundry tap position —
for the whole game, and it is never anywhere else. Its pronoun is **it/its**,
always; never he/him/his. It never speaks, acts, intends, feels, holds office,
or wears anything; it has no dialogue, avatar, headshot, or place in the cast,
and nobody talks *with* it — people may talk *about* it affectionately, as a
named machine, the way crews name a boiler. The crooked smile is paint on the
housing and BARNABY is a nameplate Lyra bolts on in Chapter 3; from Chapter 4
the plate carries a second, joking line — MANAGEMENT — which is decoration,
not authority: Echo-7 and the Auto-Forge do the managing. The knock and the
"rhythm" are the reactor's governor timing cycle, a mechanical pulse other
machines and towers can sync to; they are not a heartbeat, a voice, or a sign
of life, and the cycle's signal travels by pipe, wire, gauge, and light while
the unit itself stays put. It is never moved, carried, plugged in, cradled,
sacrificed, or used up; stage upgrades are in-place housing refits in the same
spot at the same size and tap target. Any scene outside the reactor hall shows
at most its timing signal (a gauge, a lamp, rings in pipework) — never the
unit. Chapter 4's title, *Barnaby, Management*, is kept as the nameplate joke
and means nothing more.


## The fantasy

You are the unseen operator who helps Lyra, a wrench-happy lead engineer, restart a reactor spire that has been dark for 300 years. You begin by knocking on a rusted boiler until a single Spark pops out. You end by lighting a Celestial Crown above a valley whose sky you personally gave back.

That sentence is the whole design. Every mechanic, panel, color, sound, and unlock exists to make the player feel three things, in order:

1. **“I made that happen.”** Tapping, combos and combo milestones, Fever, Supernova Pulses, and Surge Orbs make the player's hands the first engine.
2. **“It keeps happening without me — and faster because of my choices.”** Generators, Research, Relics, Contracts, Expeditions, and Auto-Forge turn effort into a machine that compounds.
3. **“Resetting is not losing. It is how we climb.”** Ascension, Astral Shards, the Constellation, and the permanent Core armory turn the genre's prestige reset into the story's central ritual.

## Design pillars

- **Story gates are gameplay gates.** A chapter never unlocks “because the plot says so.” It unlocks because the player built the machine, bought the Core, or Ascended — and the new system it opens is shown in the panels before it is named in dialogue.
- **Always three goals.** At any moment the player can see a goal for the next minute (a purchase, a Fever, an Orb), a goal for the session (a Contract, an Expedition, a Research node), and a goal for the run (the next chapter, the next Core shell, the Ascension threshold). If the player ever asks “what am I doing?”, the design has failed.
- **Numbers with faces.** Sparks are not abstract points; they are light the valley eats by. Barnaby is not a generator icon or a character; it is the fixed reactor in the reactor hall, a named prop with a painted smile and a nameplate. Every system has a character, prop, or place attached to it, so optimization and affection grow together.
- **Color is progress.** The game begins in indigo and rust and ends in clear daylight and warm gold. Saturation is a progress bar the player feels before they read it.
- **Cozy danger.** Black holes are double-bolted, antimatter is kept in a floating vault with laser prongs, and the scariest thing in the game is a grumpy neighboring tower sending an invoice. Nothing is grimdark; everything is warm.

## The story on one page

**Premise.** Three hundred years after the sky went out, a dead reactor knocks twice — a governor timing cycle, still cycling in the dark. The only way to learn why it never stopped is to rebuild the machine that killed the sky — carefully this time, and not alone.

**The central question.** *What is still knocking — and what happens if we finish what they started?* Every chapter answers a small piece of it and sharpens the rest. The knock is a timing cycle, set into the reactor's governor, and the whole valley once ran on it. Someone is still alive who remembers why everything else stopped. He stopped it on purpose, and he would do it again. Finishing the Crown the Council's way repeats the disaster; finishing it together is the only safe way through. The player is never grinding toward a number alone. The number is how the next door opens.

**Beginning — Act I, Chapters 1–9: something is still cycling in there.** Lyra breaks into the bunker expecting scrap and a story her grandmother told. In the reactor hall, the old reactor knocks on its governor cycle. She builds Pulse Cores around its timing, and the valley notices: a bakery window lights at dawn, then a greenhouse answers. The machines fall into step with a cycle nobody taught them, and Lyra gives the reactor a name — Barnaby, painted smile, bolted nameplate — because crews name the machine everything else is timed by. Behind the pigeon nests there is a sealed hatch, warm at the seams. Behind that: copper, Fever, a Vault that was left ready and waiting, and a cassette tape in a dead man's voice. He apologizes before he introduces himself. *End of act: Vex left instructions. For whom?*

**Middle — Acts II–III, Chapters 10–27: someone is still in there.** The valley starts answering — postcards from the canyon, a signal that blinks three times and waits, windows lit at three in the morning. The roof shutters crack and one star appears. It blinks on Barnaby's timing cycle, which means it was never a star. The Arch shows a finished Spire and, briefly, a man in bunny slippers. Then the intercom crackles live. Vex froze himself beside the controls after shutting the Spire down to stop the Council lighting all twenty shells in one night. He welded a governor into the heart of the place so nobody could ever do it alone, and he built Ascension as stairs: climb in stages, prove each one, come back stronger. Tower Four, who kept the valley's emergency lights burning for three hundred years and never got so much as a thank-you, demands proof before she joins. Lyra pays her invoice in full. The ash cracks. Blue. *End of act: can the valley hold the Crown together, or does someone grab it alone again?*

**End — Act IV, Chapters 28–40: nobody lights the sky alone.** Vex wakes and joins the crew, slippers first. The final blueprint has changed; its slots are shaped like people. The Crown was always a circle the valley holds, timed by the reactor's cycle carried up a signal line from the reactor hall — the unit itself is never moved, plugged in, or used up; it stays in its one spot. The apology is delivered in person. Every Sister Tower answers at once. The twentieth shell is forged, the Crown is lit by many hands, and the sky clears to real stars. Below, in the reactor hall, the cycle knocks twice. This time, you tap back first. Three finale flavours — Circle, Keeper, Knock — all end on that knock and open Sovereign Shifts.

**How the story is told.** Withheld at the start: everything about three hundred years ago except that the sky went out and they blame Vex. History arrives only when a machine, a door, or a person forces it into the present, and each reveal is caused by the unlock that earns it (the twenty-piece backstory drip is mapped in Story payoffs, Part Six). The opening is a two-panel cold open; the player is tapping within half a minute, knowing one thing — the sky is out, and something knocked. Side-gags (the cactus, Gerald the wrench, the soup) live inside chapters as texture. They are never the closing hook.

**Hook discipline.** Every chapter ends on exactly one hook, of one of five kinds, never the same kind twice in a row: **(a)** a question answered wrong — a revelation that reframes what came before; **(b)** a voice or message from someone new; **(c)** the sky or the valley visibly changes; **(d)** a door, hatch, or slot that should not be warm, knocking, or open; **(e)** a character chooses something that costs them.

**Voice.** Crafted like a good book: deliberate, polished prose in the panel text, controlled imagery, exact words. Dialogue is natural and character-specific, but every line is chosen; nobody explains the theme, nobody speaks in neat triads, and some moments end flat, the way real moments do. Lyra is plain and direct — she says the thing and reaches for a tool. Echo-7 is precise and dry, a safety manual learning to care. Vex is dry as paper; he deflects with jokes and goes quiet when it matters. Marta is warm and practical; her notes talk about bread first. Tower Four is terse to the point of rudeness and means every word. Barnaby is a prop and never speaks; it has no voice, only a timing cycle other people talk about. Max one exclamation per chapter; no ALL-CAPS dialogue. Echo-7 outside story panels is tutorial guide only — appears, teaches, leaves; inside panels, scripted crew. Lyra's coral scarf is the warm accent until the sky returns the colour.

---

# PART TWO — VISUAL STYLE BIBLE: DETAILED PIXEL ART (current spec, Tyler-approved Dec 17, 2026)

## Art direction — the ruling

**Detailed pixel art is the game's art.** Tyler approved the detailed pixel-art
direction on Dec 17, 2026; it supersedes the previous SVG/vector art for the
Gemini build in full. The old SVG sheets, sprite component, headshot sheet and
Barnaby-stage sheet are **purged from the project** and must never be rendered,
referenced, or used as a style reference. (The SVG files stay in Muse's
workspace as history; the separate Godot build is untouched by this ruling.)
Every visual in the game — characters, the Barnaby reactor prop, buildings, generators, cores,
icons, props, tabs, locations, story panels, thumbnails, headshots — is a
detailed pixel-art PNG from `public/` (see inventory below), injected by asset
ID through `src/aether-foundry-pixel-sprites.tsx` and preloaded by
`src/aether-foundry-pixel-preload.tsx`. Do not redraw, recolor, filter,
smooth, or substitute any asset; do not draw replacement art in code (no
emoji icons, no CSS-drawn characters, no placeholder shapes). If an asset ID
is missing, report it — never invent art.

Style character (what the approved art looks like, so layout choices match
it): richly detailed pixel art with visible pixel texture, warm lamplight
against ash/slate/rust/indigo, fully fleshed-out forms with baked-in shading
and detail — never basic shapes, never flat vector, never smooth/blurry
upscaling. Render PNGs with `image-rendering: pixelated` when scaled up and
preserve aspect ratio always (never stretch or squash). Serious but warm,
grounded, Spaceplan-like tone; warmth is reserved for Sparks, lamplight,
the reactor's core window, and the returning sky. No squash-and-stretch, no animated
scenes (KISS static presentation below).

## Reference anchors and consistency verification

Each character has **one full-body reference sprite** and each place has **one
full location reference plate**; those anchors are the single source of truth
for what that character/place looks like:

- Character anchors: `characters/child-lyra`, `characters/council`, `characters/desk-cactus`, `characters/echo-7`, `characters/gerald`, `characters/lyra`, `characters/marta`, `characters/sister-tower-4`, `characters/vex-cassette`, `characters/vex-cryo`, `characters/vex-in-person` — full-body,
  transparent background. Child Lyra is genuinely a younger child (not a
  scaled adult); Vex has three era anchors (cassette / cryo / in person);
  Echo-7 and Sister Tower #4 are machines with faces as drawn.
- Barnaby reactor-prop anchors: `barnaby/stage-1` … `barnaby/stage-8` (stages below) — one fixed unit, shown only in its reactor-hall spot / Foundry tap position, never as a character and never in any other place.
- Location anchors: `location/bakery-exterior-street`, `location/bakery-interior`, `location/bunker-approach`, `location/council-chamber`, `location/cryo-bay-interior`, `location/foundry-spire-ash-valley`, `location/foundry-spire-lit-valley`, `location/greenhouse-garden`, `location/painted-stars-room`, `location/reactor-hall`, `location/roof-arch`, `location/sister-towers-valley`, `location/tower-4-signal-yard`, `location/valley-house-ash-garden`, `location/valley-house-lit-garden`, `location/workshop-interior`, `location/vault-antechamber`, `location/vent-room`, `location/armory-spiral`, `location/catwalk`, `location/dispatch-room`, `location/generator-hall`, `location/vault-interior`, `location/antimatter-chamber`, `location/observatory-underside`, `location/gauge-room`, `location/canyon-mine`, `location/greenhouse-interior`, `location/valley-village-street`, `location/tower-4-interior`, `location/vex-cryo-quarters`, `location/kitchen-evening-room`, `location/historical-controls`, `location/historical-workshop-kitchen`, `location/future-spire-vision`, `location/crown-sky-circle`, `location/stardust-sky`, `location/childhood-home-exterior`, `location/foundry-spire-blue-valley`, `location/research-archive` — full plates,
  finished location plates for story/chapter headers only, never gameplay backdrops behind UI (Gemini places finished images; it never layers or recomposes them).
- Building/machine anchors: `buildings/*`, `generators/*`, `cores/*`,
  `props/*`, `icons/*`, `tabs/*` as inventoried below.

**Consistency law:** every appearance of a character or place uses its anchor
asset (or a thumbnail/headshot/panel derived from that anchor by the rules
below) — the same face, hair, outfit, proportions, palette and silhouette
every time. Before shipping any screen, verify side-by-side against the
anchor: same character, no drift, no swapped outfit/prop/hand, no resized-
instead-of-redrawn detail. Any version that drifts from its anchor is
rejected and replaced with the anchor asset — consistency is verified, never
assumed. Poses, if supplied (`pixel-sprites/poses/`), are variants of the
anchor character and must pass the same side-by-side check; a pose never
replaces the anchor as the identity reference.

## Asset inventory (pixel-manifest.json, 302 assets)

- **characters** (11): `characters/child-lyra`, `characters/council`, `characters/desk-cactus`, `characters/echo-7`, `characters/gerald`, `characters/lyra`, `characters/marta`, `characters/sister-tower-4`, `characters/vex-cassette`, `characters/vex-cryo`, `characters/vex-in-person`
- **barnaby** (8): `barnaby/stage-1`, `barnaby/stage-2`, `barnaby/stage-3`, `barnaby/stage-4`, `barnaby/stage-5`, `barnaby/stage-6`, `barnaby/stage-7`, `barnaby/stage-8`
- **buildings** (24): `buildings/bakery`, `buildings/bunker-door`, `buildings/cryo-bay`, `buildings/foundry-spire-ash`, `buildings/foundry-spire-lit`, `buildings/greenhouse`, `buildings/roof-arch`, `buildings/sister-tower-4`, `buildings/sister-tower`, `buildings/valley-house-ash`, `buildings/valley-house-lit`, `buildings/workshop`, `buildings/armory`, `buildings/canyon-mine`, `buildings/catwalk`, `buildings/council-chamber`, `buildings/dispatch-room`, `buildings/gauge-room`, `buildings/generator-hall`, `buildings/kitchen-evening-room`, `buildings/research-archive`, `buildings/tower-4-interior`, `buildings/vault`, `buildings/vent-room`
- **generators** (9): `generators/astral-condenser`, `generators/celestial-crown`, `generators/chrono-dynamo`, `generators/flux-loom`, `generators/nebula-harvester`, `generators/prism-turbine`, `generators/pulse-core`, `generators/quantum-forge`, `generators/singularity-array`
- **cores** (20): `cores/antimatter-vault`, `cores/black-hole-dynamo`, `cores/blower-turbine`, `cores/celestial-crown-core`, `cores/chrono-gyro`, `cores/coolant-kettle`, `cores/copper-coil-vat`, `cores/cyclone-plasma`, `cores/hazard-drum`, `cores/heavy-water-tank`, `cores/isotope-clover`, `cores/mag-lock-toroid`, `cores/nebula-heart`, `cores/neutron-pulsar`, `cores/prism-crystal`, `cores/quantum-lattice`, `cores/scrap-iron-boiler`, `cores/supernova-forge`, `cores/tesla-pylon`, `cores/tokamak-cage`
- **icons** (5): `icons/astral-shards`, `icons/fever-gauge`, `icons/prism-gems`, `icons/sparks`, `icons/surge-orb`
- **props** (12): `props/ascension-arch`, `props/contract`, `props/crowbar`, `props/crown-circle`, `props/do-not-lick-note`, `props/gem-vault`, `props/postcard`, `props/safety-manual`, `props/soup-pot`, `props/vex-cassette`, `props/expedition-drone`, `props/auto-forge-arm`
- **tabs** (7): `tabs/ascend`, `tabs/foundry`, `tabs/ops`, `tabs/research`, `tabs/trophies`, `tabs/locked`, `tabs/locked-greyed`
- **location** (40): `location/bakery-exterior-street`, `location/bakery-interior`, `location/bunker-approach`, `location/council-chamber`, `location/cryo-bay-interior`, `location/foundry-spire-ash-valley`, `location/foundry-spire-lit-valley`, `location/greenhouse-garden`, `location/painted-stars-room`, `location/reactor-hall`, `location/roof-arch`, `location/sister-towers-valley`, `location/tower-4-signal-yard`, `location/valley-house-ash-garden`, `location/valley-house-lit-garden`, `location/workshop-interior`, `location/vault-antechamber`, `location/vent-room`, `location/armory-spiral`, `location/catwalk`, `location/dispatch-room`, `location/generator-hall`, `location/vault-interior`, `location/antimatter-chamber`, `location/observatory-underside`, `location/gauge-room`, `location/canyon-mine`, `location/greenhouse-interior`, `location/valley-village-street`, `location/tower-4-interior`, `location/vex-cryo-quarters`, `location/kitchen-evening-room`, `location/historical-controls`, `location/historical-workshop-kitchen`, `location/future-spire-vision`, `location/crown-sky-circle`, `location/stardust-sky`, `location/childhood-home-exterior`, `location/foundry-spire-blue-valley`, `location/research-archive`
- **poses** (16): `poses/child-lyra-pointing`, `poses/child-lyra-reaching`, `poses/child-lyra-sitting`, `poses/echo-7-alarmed-curled`, `poses/echo-7-pointing`, `poses/lyra-kneeling`, `poses/lyra-looking-up`, `poses/lyra-pointing`, `poses/lyra-working`, `poses/marta-hands-on-hips`, `poses/marta-note-wave`, `poses/sister-tower-4-annoyed`, `poses/sister-tower-4-smiling`, `poses/vex-cryo-frosted`, `poses/vex-gesturing`, `poses/vex-spoon`
- **furniture** (33): `furniture/bakery-counter`, `furniture/bakery-oven`, `furniture/blueprint-table`, `furniture/bookshelf`, `furniture/cafe-table-chairs`, `furniture/child-bed`, `furniture/council-chair`, `furniture/council-table`, `furniture/crates-barrel`, `furniture/cryo-pod`, `furniture/desk-cactus-unflowered`, `furniture/desk-lamp`, `furniture/gauge-console`, `furniture/greenhouse-beds`, `furniture/hammock`, `furniture/intercom-speaker`, `furniture/plant-pots`, `furniture/roof-arch-fixture`, `furniture/signal-dish`, `furniture/sticky-note-board`, `furniture/tool-shelves`, `furniture/vault-door`, `furniture/wall-gears`, `furniture/workbench`, `furniture/writing-desk`, `furniture/armory-shell-spiral`, `furniture/catwalk-railing`, `furniture/contracts-board`, `furniture/drone-pad`, `furniture/vent-crystal-cluster`, `furniture/valley-board`, `furniture/story-archive-shelf`, `furniture/research-drawer-wall`
- **backgrounds** (41): `backgrounds/bakery-exterior-street-shell`, `backgrounds/bakery-interior-shell`, `backgrounds/bunker-approach-shell`, `backgrounds/council-chamber-shell`, `backgrounds/cryo-bay-interior-shell`, `backgrounds/foundry-spire-ash-valley-shell`, `backgrounds/foundry-spire-lit-valley-shell`, `backgrounds/greenhouse-garden-shell`, `backgrounds/painted-stars-room-shell`, `backgrounds/reactor-hall-shell`, `backgrounds/roof-arch-shell`, `backgrounds/sister-towers-valley-shell`, `backgrounds/tower-4-signal-yard-shell`, `backgrounds/valley-house-ash-garden-shell`, `backgrounds/valley-house-lit-garden-shell`, `backgrounds/workshop-interior-shell`, `backgrounds/vault-antechamber-shell`, `backgrounds/vent-room-shell`, `backgrounds/armory-spiral-shell`, `backgrounds/catwalk-shell`, `backgrounds/reactor-hall-tap-strip`, `backgrounds/dispatch-room-shell`, `backgrounds/generator-hall-shell`, `backgrounds/vault-interior-shell`, `backgrounds/antimatter-chamber-shell`, `backgrounds/observatory-underside-shell`, `backgrounds/gauge-room-shell`, `backgrounds/canyon-mine-shell`, `backgrounds/greenhouse-interior-shell`, `backgrounds/valley-village-street-shell`, `backgrounds/tower-4-interior-shell`, `backgrounds/vex-cryo-quarters-shell`, `backgrounds/kitchen-evening-room-shell`, `backgrounds/historical-controls-shell`, `backgrounds/historical-workshop-kitchen-shell`, `backgrounds/future-spire-vision-shell`, `backgrounds/crown-sky-circle-shell`, `backgrounds/stardust-sky-shell`, `backgrounds/childhood-home-exterior-shell`, `backgrounds/foundry-spire-blue-valley-shell`, `backgrounds/research-archive-shell`
- **panel** (49): `panel/panel-co01-painted-stars`, `panel/panel-co02-knock`, `panel/panel-ch01-first-spark`, `panel/panel-ch02-bakery-window`, `panel/panel-ch03-heartbeat`, `panel/panel-ch04-management`, `panel/panel-ch05-copper-fever`, `panel/panel-ch06-vault-door`, `panel/panel-ch07-lime-light`, `panel/panel-ch08-do-not-lick`, `panel/panel-ch09-cassette`, `panel/panel-ch09b-twenty-shells`, `panel/panel-ch10-postcards`, `panel/panel-ch11-unsigned-contract`, `panel/panel-ch12-sister-signal`, `panel/panel-ch12b-valley-starlight`, `panel/panel-ch13-through-night`, `panel/panel-ch14-night-shift`, `panel/panel-ch15-roof-shutter`, `panel/panel-ch16-one-star`, `panel/panel-ch17-the-arch`, `panel/panel-ch18-doorbell`, `panel/panel-ch19-intercom`, `panel/panel-ch19b-council-flashback`, `panel/panel-ch20-cactus-seniority`, `panel/panel-ch21-bending-gravity`, `panel/panel-ch22-council-memo`, `panel/panel-ch23-lightning`, `panel/panel-ch24-rule-one`, `panel/panel-ch25-distant-signals`, `panel/panel-ch26-invoice`, `panel/panel-ch27-blue-hole`, `panel/panel-ch28-cryo-seal`, `panel/panel-ch29-vex-joins`, `panel/panel-ch29b-blueprint`, `panel/panel-ch30-slipper-tour`, `panel/panel-ch31-stardust-tides`, `panel/panel-ch32-metronome`, `panel/panel-ch33-soup-spoon`, `panel/panel-ch34-heart-slot`, `panel/panel-ch35-redline`, `panel/panel-ch36-painted-star`, `panel/panel-ch37-crown-stars`, `panel/panel-ch37b-apology-sent`, `panel/panel-ch38-apology`, `panel/panel-ch39-heart-slot-hatch`, `panel/panel-ch39b-lever`, `panel/panel-ch40-sovereign`, `panel/panel-ch40b-knock-back`

- **headshots** (8): `characters/child-lyra/headshot`, `characters/echo-7/headshot`, `characters/lyra/headshot`, `characters/marta/headshot`, `characters/sister-tower-4/headshot`, `characters/vex-cassette/headshot`, `characters/vex-cryo/headshot`, `characters/vex-in-person/headshot`
- **thumbnails** (19): `characters/<name>/thumbnail` (11) + `barnaby/stage-1/thumbnail` … `barnaby/stage-8/thumbnail` (8) — archive/roster only, never avatars

Files live under `public/pixel-sprites/<group>/<name>.png`, panels under
`public/panels-layered/`, thumbnails under `public/pixel-sprites/thumbnails/`.
`docs/pixel-manifest.json` is the machine-readable index (ID, file, size,
thumbnail crop box). The manifest outranks prose on which file/ID is
canonical; it carries no numbers, gates, or story.


### Placement table — every category has exactly one surface (or is reference-only)

| Category (count) | Surface |
|---|---|
| panel (49) | Story panel screen / Story Archive, finished flattened image at its chapter beat |
| characters (11) | REFERENCE-ONLY DO-NOT-RENDER (identity anchors), except `characters/echo-7` as tutorial guide only |
| poses (16) | Story/dialogue moment beside dialogue text; `poses/echo-7-*` tutorial-guide only, never gameplay/idle |
| headshots (8) | Dialogue avatar only via `PixelAvatar` (`characters/<speaker>/headshot`, shipped circle, `object-fit: contain`, no cover crop) |
| thumbnails (19) | Archive/roster tile only, NEVER a dialogue avatar; non-speaker thumbnails (Barnaby stages, Council, Gerald, desk cactus) never avatars, Barnaby thumbnails reference-only DO-NOT-RENDER |
| barnaby (8) | Foundry tap scene only: UI B tap box: hero-sized filling whole gold-framed box, whole box = tap target; panels: reactor-hall centre circular plinth only (tap-screen spot); nowhere else |
| buildings (24) | Ops Valley Board / building cards |
| generators (9) | Foundry generator cards |
| cores (20) | Research Core armory cards |
| icons (5) | HUD readouts / Fever bar (icon + value + unit) |
| props (12) | Story/dialogue prop inset + Story Archive |
| tabs (7) | Distinct tab BUTTON, icon only, no name; locked = greyed lock icon only + toast "Unlocks at Chapter N" |
| location (40) | Story/chapter location header plate only; never gameplay background |
| backgrounds (41) | REFERENCE-ONLY DO-NOT-RENDER (Muse production empty shells, already inside finished panels/locations) |
| furniture (33) | REFERENCE-ONLY DO-NOT-RENDER (Muse production premade furniture/fixtures, already inside finished panels/locations) |

Total 302 PNGs. `docs/pixel-manifest.json` records this placement on every asset.
Dialogue avatars are **headshots**, not thumbnails — the terms are not interchangeable.
Council never speaks: its words arrive as letter/memo text, with no avatar.
`furniture/vault-door` carries 7 decorative gem insets on the door; the nine Relic
slots (two glowing, seven in silhouette, Ch6) are story/UI state, not that sprite's insets.

## Thumbnails and headshots — cropped from the full sprite, circle law

Thumbnails and dialogue headshots are **cropped from the full-body anchor
sprite, never separately generated or redrawn** (19 thumbnails ship in
`pixel-sprites/thumbnails/`, each manifest entry records its crop box).
Speaking roles only get dialogue avatars: Lyra, child Lyra, Echo-7, Vex
(cassette/cryo/in-person by era), Marta, Sister Tower #4. Barnaby (a reactor prop, never speaks, not in the cast), Gerald, the desk cactus, and the Council (orders/letters,
no spoken lines) get **no avatar circle**; Barnaby stage thumbnails are prop icons for the tap target only, never a roster portrait or dialogue avatar.

**Circle law:** the thumbnail/headshot fits **inside** its circular frame,
**centered**, with the image **cropped to the circle's border**
(`border-radius:50%; overflow:hidden`, image fills the circle edge-to-edge).
The complete face is visible inside the circle — never clipped by the border,
never shrunk into a small island with empty ring around it, never overflowing
or overlapping the frame, the name label, or the dialogue text. Echo-7 is
framed face-first (antenna may leave the frame; the face never does). No
extra zoom/crop beyond the shipped thumbnail; correct character for every
line, name shown beside the circle.

## FULL LAYERED-ASSET LAW — backgrounds alone, premade assets layered on top (Tyler, Dec 17 21:05)

**Every building, room, and location is built from premade layers — nothing
is regenerated per scene.** This is how full consistency is kept throughout:

1. **Background plates alone (empty shells).** Each room/location background
   is its own plate containing ONLY the empty shell: walls, floor, ceiling,
   sky, and fixed architecture (door/window openings, arches, structural
   beams). No furniture, fixtures, machines, props, or characters baked into
   the shell. One shell per room/location, one reference; the same shell is
   reused by Muse in production every time that room appears (sky-state variants are premade shell variants, never a regenerated room). This layered pipeline is Muse production only — Gemini receives finished flattened images only.
2. **Premade furniture/fixtures library.** All furniture, fixtures, machines,
   and props for each room/location are individual transparent-background
   pixel sprites (`pixel-sprites/furniture/`, plus `buildings/`, `generators/`, `cores/`, `props/`), each with a single
   reference anchor. A desk, oven, cryo chamber, lamp, shelf, gauge, or
   machine is made ONCE and layered in wherever it belongs — identical pixels
   on every recurrence, verified side-by-side vs its reference like
   characters. State variants (lit/unlit, open/closed, damaged/restored,
   ash/lit, era/sky states) are **premade variant sprites**, swapped in —
   never regenerated, recolored in code, or redrawn for a new scene.
3. **Scene/panel composition order, always:** empty-shell background →
   furniture/fixtures/machines/props → characters (anchor/pose sprites) →
   effects (contact shadows under every placed layer, spark/light accents
   last). Placement data (asset ID, x, y, w, h, layer order) is recorded per
   panel/scene (`docs/layered-panels.json` and any scene placement files) so
   a scene can be recomposed exactly; shipped panels are flattened from
   exactly these layers.
4. **Manifest records the layering.** `pixel-manifest.json` records each
   asset, its single reference, and where it is layered (room/location/panel
   placements). If a needed furniture/fixture/shell asset is missing, report
   the gap — never regenerate, redraw, or substitute furniture or
   backgrounds, and never bake furniture into a background to fill a scene.
5. **Consistency check:** before shipping any scene, verify each layer
   against its reference (same shell, same furniture, same characters, same
   state variant for the chapter/sky) — recurrence means Muse reuses the same premade asset in production; Gemini only places finished images.

**Muse builds every panel/scene finished (Tyler Dec 17 21:07 CST).** The
layered pipeline above is Muse's internal production method. Gemini NEVER
assembles art: it receives completed flattened panel/scene PNGs plus
placement instructions (chapter/moment/screen, display size/aspect,
crop/fit rules, dialogue pairing, preload list) in `docs/layered-panels.json`
and the manifest placement fields, and places finished images exactly as
instructed. Gemini does not generate, crop, recompose, or substitute art;
a missing or mismatched file is reported, never improvised around. Gameplay
sprites (Barnaby stages, thumbnails/headshots, icons, generators/cores/tabs)
are delivered as finished sprites with placement rules (size, position,
tap target, circle frame) in the manifest/instructions.

**Picture-book panel law (Tyler, Dec 17 21:17–21:20 CST; supersedes layered
character sprites inside panels).** People and Echo-7 are generated INTO each
panel scene fresh every time — a new natural pose/expression for that moment,
never cut-and-paste repeats of a standing sprite. Generation starts from the
premade background plate (empty shell + premade furniture/fixtures) with the
premade character sprites as identity references; characters must inhabit the
room at correct scale/perspective with planted feet, contact shadows and
matched light, faces readable, nobody randomly hidden behind furniture.
Barnaby appears in a panel only when the panel is set in the reactor hall,
in its one fixed spot, identical every time; in every other location it is
absent entirely — at most a gauge, lamp, or pipework ring carries its timing
signal. Each panel depicts its
chapter's actual story moment like a picture-book page (action, emotion, key
prop/event, sky state) — not characters posed in a room. Consistency gate:
every generated character checked vs its premade reference and the room vs
its plate; drift or room mutation is rejected/regenerated. The finished
panel is exported as ONE flattened image; intermediate generated character
sprites are not kept as assets. Premade reference sprites stay for
gameplay/dialogue use. Gemini only places the completed images.


## SET BIBLE — every scene is a named set (Tyler, Dec 17 22:00 CST; 41 sets, location-coverage lock Dec 18 04:30 CST)
"Things just randomly appear in rooms where they don't seem like they belong."
Every scene is built on a NAMED SET. A set has a fixed layout, a fixed
furniture/fixture inventory (premade assets only), era/state variants gated by
chapter, and a never-belongs list. If an object is not in the set inventory and
is not the chapter's named story prop/machine, it does not appear. Same set =
same layout, same furniture, same positions every visit; only the gated state
changes listed here may differ. People/Echo-7 are generated fresh per panel;
the SET is never regenerated. Barnaby is a reactor prop ("it"), one spot in
the reactor hall only, never anywhere else, never a character/speaker, no
hat/crown/nightcap on it at any stage. Sky law per bible Part Two.


**No-forced-reuse law (Tyler, Dec 18 04:30 CST).** More backgrounds/buildings,
no forced reuse: every distinct place gets its own named set, plate, shell and
reference. A panel/scene must use the set where its story moment actually
happens; never shoehorn a beat into an existing room (workshop/reactor/cryo)
because that plate already exists. If a needed place has no set, that is a
missing-asset gap to report — not a licence to reuse the wrong room. There are
now **41 named sets** (1-21 original, 22-41 location-coverage build).


**Distinct-rooms law (Tyler, Dec 18 04:50 CST).** No two rooms/backgrounds may read as the same place. Each set has a signature palette + architecture + fixtures: dispatch teal map/pigeonholes, workshop orange pegboard/gears (only room with gears), kitchen cream hearth, bakery checker floor/oven, historical sepia chart/stove, research drawer-wall library, Tower 4 round stone porthole, gauge room one huge star-gauge, vault black/gold SQUARE lockers, armory ROUND shell spiral (only socket wall), generator copper/teal housings, observatory dome+starlight shaft, antimatter violet ring, vent lime crystals/grille, cryo bay pod row, Vex quarters bunk/desk. Sky law: blue-valley = ash + blue hole (Ch27, no green/daylight), stardust = night. Barnaby rechecked Dec 18: only reactor hall centre plinth + tap box, 6 panels, nowhere else.

**Panel consistency law (Tyler, Dec 18 05:18 CST).** Barnaby is ALWAYS dead-centred on its pedestal/plinth, same spot and scale in all 6 panels (Ch1,3,4,31,39,40b) and the tap box; it is never shifted or resized to make room for a character — move the character, or let the character overlap in front of Barnaby. People sizes are fixed against reference sprites: Echo-7 ≈45% of adult height (head top ~hip), child Lyra ~60% of adult, Vex moderately taller than Lyra; feet planted with contact shadows, scale consistent vs doors/furniture/Barnaby/each other. Echo-7 identity is canonical in every scene: huge cream helmet, ONE glowing teal-cyan central eye lens with dark ring (never pale/blue/realistic eyeball), orange ear discs with teal centres, navy/cream body, orange trim, teal chest light, clipboard, grey boots; antenna straight with teal bulb before Ch23, curled hook from Ch23 onward. Any drift = regenerate.
**Cryo emergence law (Tyler, Dec 18 06:28-06:29 CST).** Vex (he/him) is THAWED by the time the pod opens — no frozen emergence, no frost on his body/hair/clothes; cold vapor spills from the pod interior only. Ch28: seal pops, obscured silhouette behind frost, face withheld. Ch29: he steps out of the open hero pod awake, dry and functional, in sleepwear (striped pajamas + bunny slippers), hands on the pod frame, one slipper stepping onto the floor, antimatter vault behind; later scenes dressed normally. Same-room law (Tyler, Dec 18 06:48 CST): the room outside/around the pod is identical in Ch28 and Ch29 — same architecture, walls, floor, antimatter ring position, lighting, pod design/position/scale and camera framing; only story state changes. Consecutive panels in the same set never drift to a different room.

## The sets

### 1. Painted-stars bedroom (CO-1)
Layout: child bed left, writing desk centre-right under window, bookshelf right
wall, painted stars + one crooked star on ceiling/wall, rug. Inventory:
furniture/child-bed, furniture/writing-desk, furniture/bookshelf, desk lamp.
Never: real sky/stars/moon (paint only — a painted crescent is paint, keep it
small and clearly painted or omit), machinery, adult furniture, other people.
Era: memory only. Child/adult Lyra only as split-frame match-cut/reflection.

### 2. Bunker approach (CO-2)
Layout: riveted bunker door centre in rock face, hazard stripes, wheel handle,
lime seam (CO-2 only), red lamp right, warm lamp left, crates+barrel left
foreground, ash, dead brush. Inventory: buildings/bunker-door,
furniture/crates-barrel. Never: Echo-7 before Ch1 introduction beat is allowed
only as scripted; no Barnaby, no green growth, no other buildings.
Era: ash always.

### 3. Reactor hall (Ch1,3,4,31,39,40b ONLY — Ch5/35 generator hall, Ch36 gauge room, Ch39b historical controls, no Barnaby there)
Layout: blue riveted hall, copper pipe runs both walls, huge round teal core
window centre-back, raised platform + centre steps, gauge console RIGHT,
crates/barrel left foreground, Barnaby in its ONE spot CENTRE on the circular plinth (same spot as tap screen), base ON plinth, front-facing, same scale every panel (stage look changes at gates
1/5/10/16/19/28/37/40 only). Inventory: barnaby/stage-N,
furniture/gauge-console, furniture/crates-barrel, timing rings (effect).
Story machines may stand centre platform ONLY in their chapter (Ch21
Singularity Array is workshop — not here; Ch35/36 gauge is the fixed console,
never a second giant gauge). Never: hammock, soup, blueprint table, vault
door, safe/gem pile, crown/hat on Barnaby, people-sized second reactor,
window to sky/city (core window is teal glass, not a view), Ch14 hammock
belongs to workshop night variant. *Ch14/Ch21 panels are workshop set.
Era: nameplate blank Ch1-2, BARNABY Ch3, +MANAGEMENT line Ch4+.

### 4. Workshop (Ch9,9b,13,14,21,22,29b,33; Ch2 dispatch, Ch7/8 vent, Ch11 armory, Ch24/30 vault, Ch34 kitchen — see binding assignments)
Layout: wood-plank room, window LEFT wall, workbench RIGHT with drawers,
pegboard + tool shelf above bench (5 wrenches, jars/tins), two wall gears
MOUNTED upper-left wall (never floating, never absent), desk lamp on bench,
crate under window, wood floor. Inventory: furniture/workbench,
furniture/tool-shelves, furniture/wall-gears, furniture/desk-lamp,
furniture/crates-barrel, furniture/blueprint-table (blueprint beats only,
centre), furniture/sticky-note-board (Ch8/Ch30 note beats only, right wall,
modest size), furniture/hammock (night variant Ch13/14, strung left),
desk cactus on bench (its home; helmet Ch20+), cassette player on bench
(Ch9+), soup pot on bench (Ch33/36 beats, never floor). Story machines on
bench/floor centre only in their chapter (Prism Turbine is vent room;
Singularity Array Ch21, black-hole dynamo Ch33 on containment stand).
Never: Barnaby, gauge console, vault/safe, heart-slot hatch (reactor hall),
bakery oven/counter, cryo pod, council furniture, floating gears/objects.
*Binding assignments govern: Ch2 dispatch room, Ch7/8 vent room, Ch11 armory, Ch24/30 vault interior, Ch34 kitchen evening room.

### 5. Bakery interior (coverage set; Ch2 panel is dispatch room with bakery-window beat — see binding assignments)
Layout: checkered floor, display counter left with bread, shelves of loaves
back-left, stone oven back-right with fire, cafe tables right, window with red
curtain centre-back, contracts board by the door (Ch2 beat). Inventory:
furniture/bakery-counter, furniture/bakery-oven, furniture/cafe-table-chairs.
Never: workbench/tools/gears, machinery, Barnaby. Marta's place; warm light
is lamplight/oven, not daylight before Ch28.

### 6. Bakery exterior street (Ch10*,12b background,28)
Layout: cobbled street, bakery left with striped awning + lit window, houses
right, lamp post, crates/barrel by bakery. Inventory: buildings/bakery,
furniture/crates-barrel. Era: ash Ch1-26, blue spread Ch28+, clear stars
37+; historical variant only captioned flashback. Never: greenhouse in same
frame as hero (greenhouse is its own set), river (no river in valley sets).

### 7. Vault antechamber — NEW SET (Ch6)
Layout: dark blue riveted chamber, the Vault door fills centre-back wall
(nine Relic slots spiral: two glowing, seven silhouette at Ch6; more lit at
later gates), gauge console small right, crates left, platform steps.
Inventory: furniture/vault-door, furniture/gauge-console,
furniture/crates-barrel. Never: Barnaby (not reactor hall), core window,
safe/gem pile, workshop furniture. Era: slots lit count = story state.

### 8. Vent room — NEW SET (Ch7,8)
Layout: narrow riveted vent chamber, big vent grille + lime crystal cluster
centre-back, pipes both walls, sticky-note board right wall (Ch8), small
workbench right, crate left. Inventory: generators/prism-turbine (Ch7 beat,
centre), furniture/sticky-note-board, furniture/workbench (small),
furniture/crates-barrel, desk cactus with note (Ch8). Never: wall gears,
tool shelf, Barnaby, bakery items. Lime light is crystal glow, not sky.

### 9. Armory spiral — NEW SET (Ch11,12,19*,29*)
Layout: dark hall, spiral of 20 Core shells on back wall (lit count = story
state), contract board left (unsigned contract pinned apart Ch12), hazard
drums + blower fans row right (Ch11), platform. Inventory: cores/* shell
display, props/contract, cores/hazard-drum, cores/blower-turbine.
Never: Barnaby, workshop bench/gears, soup, blueprint table.
*Ch19/Ch29 shell beats may use this set; intercom/cryo beats stay cryo bay.

### 10. Drone pad garden (Ch10,13)
Layout: valley house ash garden, stone path, fence, drone landing pad centre
(Ch10), crates, dead brush, ash sky; night variant windows lit (Ch13).
Inventory: buildings/valley-house-ash, furniture/crates-barrel, drone +
postcard (Ch10 story prop). Never: observatory interior, river, greenhouse
hero, green lush growth before blue era.

### 11. Historical valley (Ch12b, captioned 300 years ago)
Layout: lit valley street, bakery + greenhouse as background buildings, star
arch in blue historical sky, lamps. This is the ONLY set with blue+stars
before Ch37, and only as captioned memory. Never: present-day characters
interacting with historical people; Lyra/Echo only as memory-frame observers
or absent. No river unless established — remove river.

### 12. Roof deck / arch (Ch12*,15,16,17,23,27*,37)
Layout: stone-slab terrace, low parapet, stone-and-copper arch centre-left
with hanging chain + two hanging lanterns, flower pots at arch base, crate +
coal barrel right, city/valley skyline beyond parapet, signal dish corner
(Ch12 beat only, fixed right corner). Inventory: buildings/roof-arch,
furniture/roof-arch-fixture, furniture/plant-pots, furniture/crates-barrel,
furniture/signal-dish (Ch12/25 beats), generators/astral-condenser (Ch17+
beat, right), cores/tesla-pylon (Ch23 beat only, mounted on stone plinth
right — never before Ch23, never a plasma lantern). Lead shutters: closed/
straining Ch15, cracked Ch16, open Ch17+. Never: Barnaby/reactor lantern,
silhouette people, crystal furnace, telescope (not established), blue sky
before Ch27, stars off arch band Ch17-26. Sky per era table.

### 13. Cryo bay (Ch19,20,28,29; Ch18 roof deck/arch — see binding assignments)
Layout: frozen metal hall, intercom speaker LEFT wall (fixed), ONE hero cryo
pod RIGHT (tall, arched frosted window, copper U-pipe top, same shape/scale/
orientation every panel; row of lesser pods receding behind), icy floor,
ceiling vents + cyan strips + icicles, duct back wall. Inventory:
furniture/cryo-pod, furniture/intercom-speaker. Vex silhouette inside pod
Ch18-28 (face hidden), pod empty/open only Ch29+. Desk cactus Ch20 sits on a
crate beside intercom wearing helmet — never on top of intercom, never in
Vex's hand. Never: moss/greenery, Barnaby, workshop items, second intercom.

### 14. Council chamber (Ch19b,39b*)
Layout: domed stone hall, arched windows + red/blue banners between them,
braziers, long oval hollow-centre table, EIGHT red chairs, circular rug.
Inventory: furniture/council-table, furniture/council-chair x8, scroll +
candle on table. Historical era only. Never: Lyra/Echo/Barnaby, modern tech.
*Ch39b lever is historical reactor hall.

### 15. Greenhouse garden (Ch27,28)
Layout: glass greenhouse right, garden beds + plant pots foreground, stone
path, fence, lamp post, trees. Inventory: buildings/greenhouse,
furniture/greenhouse-beds, furniture/plant-pots. Era: ash before Ch27;
Ch27 blue hole + radiant shaft (no disc); blue spread Ch28+. Never: generator
machines (nebula harvester etc.) in garden, Barnaby, bakery crates.

### 16. Sister towers valley (Ch25,32)
Layout: ash valley, FOUR sister towers receding, fence line, dirt path,
signal dish on tripod foreground right (Ch25), Sister as hologram/signal
only until Ch38. Inventory: buildings/sister-tower, buildings/sister-tower-4,
furniture/signal-dish. Era: arch sky Ch25, blue spread Ch32 (no stars).
Never: lush green field before blue era, duplicate dish systems, in-person
Sister before Ch38, number markings on hologram.

### 17. Tower 4 signal yard (Ch26,38*)
Layout: fenced gravel yard, lattice mast + signal hut centre, dishes on hut,
crates, invoice printer/console on hut wall (Ch26 beat), Tower Four signal
face/hologram above mast; Ch38 in-person Sister at yard edge + catwalk.
Inventory: furniture/signal-dish, furniture/crates-barrel. Era: arch Ch26,
clear stars Ch38. Never: rooftop setting, mailbox, green field.
*Ch38 may use catwalk set facing yard.

### 18. Catwalk — NEW SET (Ch38,40*)
Layout: riveted catwalk platform + railing overlooking canyon/valley, signal
mast behind, Sister Tower Four across canyon, crates/barrel at platform end.
Inventory: furniture/crates-barrel, Gerald beside Vex (Ch38). Era clear
stars. Never: Barnaby, Crown ring floating at path level (Crown is above
roof/sky), mailbox, cactus in garden.

### 19. Foundry spire ash valley (Ch13*,37b*)
Layout: spire tower centre, ash valley, dead brush, path, mountains. Era ash
only; never used after blue era begins. *Ch37b is lit valley set.

### 20. Foundry spire lit valley (Ch37b,40)
Layout: spire centre, green valley, path, flower pots by path, clear starry
sky, Crown halo above spire (Ch40, in sky — never a floating ring at ground
level), desk cactus in pot by path only if story beat (Ch40 archive beat:
omit). Never: pond/river (not established), mailbox, Barnaby outdoors.

### 21. Historical reactor hall (Ch39b)
Reactor hall layout, historical colour/lime overload, young Vex + lever +
gauge console; Barnaby ABSENT (historical, pre-install; empty housing only). Never: modern crew, clear stars.

### 22. Dispatch room (dispatch-room; Ch2,10,12,26,32)
Layout: timber dispatch office, valley map table centre, note/contracts board
left wall, tall arched window centre-back, valley painting right wall, desk +
lamp right, crates/scrolls foreground. Inventory: furniture/valley-board,
furniture/contracts-board, furniture/writing-desk, furniture/desk-lamp,
furniture/crates-barrel, props/postcard + props/expedition-drone (Ch10 beat),
props/contract (Ch26 invoice beat). Belongs: postcards, signal notes, invoice,
metronome tempo map. Never: Barnaby, bakery oven/counter, workbench gears,
cryo pod, council furniture. Era: lamplight, ash sky in window Ch1-26; blue
spread Ch28+ only in later visits.

### 23. Generator hall (generator-hall; Ch5,35)
Layout: riveted copper hall, row of teal generator housings back wall, pipe
runs overhead, banner centre-back, crates/barrel foreground, pressure gauge
right. Inventory: generators/* housings (story machine centre only in its
chapter), furniture/crates-barrel, furniture/gauge-console (small, right).
Belongs: copper/Fever surge, redline throttle beat. Never: Barnaby (not the
reactor hall — timing signal only), hammock, soup, blueprint table, vault
door. Era: ash era lamplight; no sky window.

### 24. Vault interior (vault-interior; Ch24,30)
Layout: black-and-gold corridor inside the Vault, walls of small SQUARE lockers with brass dials, gold floor inlay, crates left. Round shell sockets belong to armory only. Inventory: furniture/vault-door (behind camera side / door frame),
props/gem-vault, props/safety-manual (Ch24 Rule One beat). Belongs: manual-as-
shield, slipper tour of the lockers. Never: Barnaby, workshop bench/gears,
bakery items, safe/gem pile loose on floor. Era: socket glow only; no sky.

### 25. Antimatter chamber (antimatter-chamber; location/building coverage; Ch29 glimpse)
Layout: dark containment chamber, floating antimatter vault ring centre on a
pedestal, laser prongs, control consoles both sides, copper pipes. Inventory:
cores/antimatter-vault, furniture/gauge-console. Belongs: antimatter
containment beats only. Never: Barnaby, people-sized second reactor, domestic
furniture, greenery. Era: violet containment glow, no sky.

### 26. Observatory underside (observatory-underside; Ch15)
Layout: domed riveted chamber under the roof shutters, crystal/jar benches
both sides, light shaft from the cracked shutter centre, pipes + crates.
Inventory: furniture/vent-crystal-cluster (bench crystals), furniture/crates-
barrel, generators/astral-condenser (only from its Ch17 beat, not Ch15).
Belongs: shutter strain, first-star shaft. Never: telescope as hero prop
unless established, Barnaby, bakery/workshop furniture. Era: one-star era
begins Ch15-16; shaft is starlight, not daylight.

### 27. Gauge room (gauge-room; Ch36)
Layout: timber-and-copper room, huge round star gauge/clock centre-back wall,
writing desk + chairs foreground, arched window left, pipework right.
Inventory: furniture/gauge-console, furniture/writing-desk, furniture/desk-
lamp. Belongs: painted-star-on-the-gauge beat, soup mugs raised (props/soup-
pot as mugs only in that beat). Never: Barnaby unit (its timing signal is the
gauge), second giant gauge elsewhere, council furniture. Era: arch/blue era
lamplight; painted stars on the gauge face are paint, not sky.

### 28. Canyon mine (canyon-mine; expedition/location coverage)
Layout: ash canyon, mine adit centre-left in rock face, track + carts, crystal
outcrops, dead brush, distant spire. Inventory: buildings/canyon-mine,
furniture/crates-barrel, props/expedition-drone (expedition beats). Belongs:
drone expeditions, postcard country. Never: river, lush growth before blue
era, Barnaby, village houses as hero. Era: ash Ch1-26, blue spread Ch28+.

### 29. Greenhouse interior (greenhouse-interior; greenhouse beats; exterior garden is set 15)
Layout: glasshouse interior, arched glass roof, planted beds both sides,
stone path centre, hanging lamps, watering cans/pots. Inventory:
furniture/greenhouse-beds, furniture/plant-pots. Belongs: Marta/greenhouse
growth beats. Never: generator machines, Barnaby, bakery crates, ash drifts
inside. Era: growth follows sky law — sparse before Ch27, blue-era lush Ch28+.

### 30. Valley village street (valley-village-street; Ch12b historical; village coverage)
Layout: cobbled village street receding, timber houses + bakery awning left,
greenhouse right background, lamp posts, gardens. Inventory: buildings/bakery,
buildings/greenhouse (background only), buildings/valley-house-lit.
Belongs: historical valley that ran on starlight (captioned 300 years ago),
village life. Never: present-day crew interacting with historical people,
river, Barnaby outdoors. Era: historical blue+arch only as captioned memory;
present-day visits follow sky law.

### 31. Tower 4 interior (tower-4-interior; Tower Four coverage)
Layout: stone tower room, bookshelves + drawer wall left, signal desk/console
centre-right, arched window right overlooking valley, rug, crates. Inventory:
furniture/bookshelf, furniture/research-drawer-wall, furniture/signal-dish
(window side), furniture/writing-desk. Belongs: Tower Four's own room, invoice
records. Never: Lyra's workshop gear wall, Barnaby, cryo pod. Era: sky in
window per chapter (arch Ch26, clear stars Ch38+). Note: buildings/tower-4-
interior is a cutaway-style card — flag for Tyler's eye, not a street building.

### 32. Vex cryo quarters (vex-cryo-quarters; coverage set, no panel — Ch29 is cryo bay, same room as Ch28)
Layout: frost-rimed metal quarters beside the cryo bay, bunk left, small desk
+ lamp right, frosted window centre-back, sealed door right, icicles/steam at
threshold. Inventory: furniture/cryo-pod (adjacent bay glimpse only),
furniture/writing-desk, furniture/desk-lamp. Belongs: Vex joins in person,
slippers first. Never: Barnaby, workshop bench, greenery/moss. Era: blue era
begun (Ch28+); frost is cryo, not weather.

### 33. Kitchen evening room (kitchen-evening-room; Ch34)
Layout: warm timber kitchen, hearth/stove left, round table + chairs centre,
shelves of jars right wall, window centre-back, hanging lamp. Inventory:
furniture/cafe-table-chairs, props/soup-pot, furniture/bookshelf (jar
shelves). Belongs: heart-slot knock heard from the kitchen, evening crew
beats, soup. Never: Barnaby unit (timing signal only), machinery rows, cryo
pod, council furniture. Era: lamplight/hearth warmth, not daylight before Ch28.

### 34. Historical controls (historical-controls; Ch39b)
Layout: historical control gallery, great arc of round shell sockets curving
over a lever console centre, valley window beyond, copper pipework. Inventory:
furniture/gauge-console (lever console), cores/* socket display. Belongs:
young Vex chooses — the lever flashback. Never: modern crew, Barnaby, clear
stars. Era: historical, lime overload; socket count in plate reads ~24 —
story count is twenty shells (flag for Tyler's eye).

### 35. Historical workshop kitchen (historical-workshop-kitchen; Ch9b)
Layout: historical timber workshop-kitchen, blueprint table centre with the
twenty-shells chart on the wall behind, stove + shelves left, window right.
Inventory: furniture/blueprint-table, furniture/workbench, props/vex-cassette
(era form). Belongs: twenty shells flashback, Vex silhouette at blueprint,
Echo asleep. Never: present-day Lyra interacting, Barnaby, modern tech. Era:
historical captioned memory only.

### 36. Future spire vision (future-spire-vision; vision coverage)
Layout: stone arch foreground framing a distant lit spire on its hill, starry
valley, path of lights. Inventory: furniture/roof-arch-fixture (arch),
buildings/foundry-spire-lit (distant). Belongs: Arch vision of the finished
Spire only. Never: crew standing in the vision as if present, Barnaby, blue
daylight. Era: vision/arch sky, never a literal chapter sky.

### 37. Crown sky circle (crown-sky-circle; Ch40)
Layout: green valley hilltop under clear stars, great golden Crown circle in
the sky above, light beams to the valley, crew silhouettes below. Inventory:
props/crown-circle, props/ascension-arch (ground arch only if beat). Belongs:
Sovereign finale, Crown lit by many hands. Never: Crown ring floating at
ground/path level, Barnaby outdoors, ash sky. Era: clear stars Ch37-40 only.

### 38. Stardust sky (stardust-sky; stardust/location coverage)
Layout: valley rooftops + signal tower with great dish, rivers of stardust
light flowing through the valley under stars. Inventory: furniture/signal-
dish, buildings/sister-tower. Belongs: stardust tides / signal sky beats.
Never: Barnaby, daylight before its era, literal river water. Era: arch-to-
clear-star sky per chapter; stardust is light, not weather.

### 39. Childhood home exterior (childhood-home-exterior; memory coverage)
Layout: small stone cottage centre, ash garden, dead brush, mountains behind,
one warm window. Inventory: buildings/valley-house-ash, furniture/crates-
barrel. Belongs: childhood/memory exterior beats. Never: adult crew posing as
present-day, green lush growth, Barnaby. Era: ash memory; painted-stars
bedroom (set 1) is its interior.

### 40. Foundry spire blue valley (foundry-spire-blue-valley; Ch27)
Layout: spire tower centre in ash valley, blue hole + radiant shaft in the sky
above, dead brush foreground. Inventory: buildings/foundry-spire-ash (spire
form), furniture/plant-pots (sparse). Belongs: blue hole beat, blue era
begins. Never: full blue daylight spread before Ch28, clear stars, Barnaby
outdoors, pond/river. Era: Ch27 only — blue hole, no disc; blue spread Ch28+.

### 41. Research archive (research-archive; research/story-archive coverage)
Layout: timber archive room, drawer wall + bookshelves both sides, blueprint
table centre, ladder, telescope by window. Inventory: furniture/research-
drawer-wall, furniture/story-archive-shelf, furniture/bookshelf, furniture/
blueprint-table. Belongs: Research/Story Archive surfaces, records beats.
Never: Barnaby, bakery/cryo items, loose gem pile. Era: lamplight; window sky
per chapter.

## Panel → set assignment (binding)
CO-1 painted-stars bedroom · CO-2 bunker approach · Ch1 reactor hall ·
Ch2 dispatch room · Ch3 reactor hall · Ch4 reactor hall ·
Ch5 generator hall · Ch6 vault antechamber · Ch7 vent room · Ch8 vent room ·
Ch9 workshop · Ch9b historical workshop kitchen · Ch10 dispatch room ·
Ch11 armory spiral (shells grid in plate — see flag) · Ch12 dispatch room ·
Ch12b valley village street (historical) · Ch13 workshop night ·
Ch14 workshop night · Ch15 observatory underside · Ch16 roof deck/arch ·
Ch17 roof deck/arch · Ch18 roof deck/arch · Ch19 cryo bay ·
Ch19b council chamber · Ch20 cryo bay · Ch21 workshop · Ch22 workshop ·
Ch23 roof deck/arch · Ch24 vault interior · Ch25 sister towers valley ·
Ch26 dispatch room · Ch27 foundry spire blue valley · Ch28 cryo bay ·
Ch29 cryo bay (same room as Ch28) · Ch29b workshop · Ch30 vault interior ·
Ch31 reactor hall · Ch32 dispatch room · Ch33 workshop ·
Ch34 kitchen evening room · Ch35 generator hall · Ch36 gauge room ·
Ch37 roof deck/arch · Ch37b foundry spire lit valley · Ch38 catwalk ·
Ch39 reactor hall · Ch39b historical controls · Ch40 crown sky circle ·
Ch40b reactor hall.
Sets with no panel (location/building/header coverage, still binding sets):
antimatter chamber, canyon mine, greenhouse interior, tower 4 interior,
future spire vision, stardust sky, childhood home exterior, research archive.

## UI set (Foundry screen, direction B Picture-Book)
Plain dark UI, not a room: currency hero top, sky-progress strip (40 dots +
Ch x/40), one-row readouts, Lyra-headshot mission card, gold-framed tap box
(~half previous height) with Barnaby hero-sized filling the whole box in its
reactor-hall spot (tight reactor-hall backdrop inside box only, whole box =
tap target, TAP/Fever chips overlaid corners, floating +N), Fever bar below,
Generators header + buy toggle x1/x5/x10/Max, generator rows, next-upgrade
row, 5 icon-only tab buttons (locked = greyed lock only, toast). Text floors per
bible. Echo-7 tutorial overlay only.

## Foundry UI — Direction B Picture-Book (Tyler-picked Dec 17, 2026)

Visual spec: `docs/ui-b-picture-book-360.png`, `-390.png`, `-430.png`
(mockups in bundle; build to match B exactly at 360/390/430px). Genre layout
order, top to bottom, nothing reordered: slim status row (Synced left) →
Spark hero count with icon → **sky-progress strip: 40 dots (filled = chapters
complete) + "Ch x/40"** → one horizontal readout row (per-second, Gems,
Shards, Fever multiplier; icon+value+unit) → **mission card with Lyra
headshot circle** (chapter title, objective + progress, reward, progress
bar; always visible) → **gold-framed tap box, about half the previous scene
height**: Barnaby hero-sized filling the whole box in its reactor-hall spot,
tight reactor-hall backdrop inside the box only, whole box is the tap target,
TAP +N and Fever % chips overlaid in box corners, floating +N on tap, no
other text/characters/props inside box → Fever bar + status line below box →
Generators header with **buy quantity toggle x1 / x5 / x10 / Max** (all four,
in that order, fits 360px without clipping; selected state clear) →
generator rows (icon, name, owned + per-second, Buy button with exact cost
for selected quantity; locked rows greyed + padlock + unlock chapter) →
next-upgrade row → 5-tab bottom nav (Foundry/Research/Ops/Ascend/Trophies;
locked tab greyed lock icon only, toast "Unlocks at Chapter N"). Gameplay surfaces stay plain dark Quiet Foundry; picture-
book identity lives in chrome (gold frame, sky strip, headshot card) only.
Echo-7 tutorial overlay only, never idle in scene, never covering tap box.
Buy math: x5 buys exactly 5 at exact summed cost, x10 exactly 10, Max true
maximum affordable; unaffordable disabled-looking and non-responsive; owned/
per-second update immediately and agree everywhere.

**Late UI lock (Tyler, Dec 17 22:15–22:25 — governs over older mockups):**
one spacing scale everywhere (8/12/16/24px at 1x: sections 16, cards/rows/
chips/buttons 12, card padding 12, page margin 16); text centred in chips,
toggle, buttons, nav and status lines. The Sparks NUMBER itself is centred
on screen with the word "Sparks" centred beneath it; the sparks icon is NOT
part of the centring — fixed 8px gap left of the number, moving with it as
digits change (never centre icon+number as a group). Extra 12px padding
between the chapter dot row and the Fever/readout chip row. Tap box clips
ALL contents to its rounded frame (backdrop, Barnaby incl. steam, chips,
floating +N) — nothing paints outside its bounding box, on any framed art.
Anything tappable is a distinct BUTTON with chrome, centred text and ≥48px
target — generator/research Buy, ops Claim/Go/Launch, upgrades, Ascend,
settings toggles/actions, story Continue — states: gold primary, teal
go/claim/open/on, grey disabled, owned outline, locked dark with chapter.
Never bare action text anywhere.

## SKY LAW — sky timeline (unchanged, applies to every plate/panel/thumbnail)

The sky is the master progress indicator: it only ever gains, and nothing may
show a sky ahead of its chapter. Ascension resets machines, not the sky.

| Chapters | Sky |
| :--- | :--- |
| Ch1–14 | Ash sky. **No real stars, no moon, no blue.** Falling ash is grey streaks/flakes, never white star-points. |
| Ch15–16 | Exactly **one** real star in an ash-dark sky. No moon, no blue. |
| Ch17–26 | Starlight **arch band on ash-dark**: stars only along the band. **No blue, no moon**, no stars off the band. |
| Ch27 | A **blue hole punched in the ash** with a radiant shaft through it, **no sun/moon disc**; blue only inside the hole; 0 stars. The greenhouse plate carries this shaft. |
| Ch28–36 | **Blue spread** across the sky. 0 stars, no moon. |
| Ch37–40 | **Clear sky, real stars.** No moon. |
| Historical | Blue + starlight only as 300-years-ago memory (flashback insets); never a present-day sky before Ch37. Painted stars are paint, not real sky; bakery window is warm lamplight, not daylight; cryo/council show no sky; the Ascend constellation is a chart, not tonight's sky. |

Location anchors already carry their chapter's sky (e.g.
`location/foundry-spire-ash-valley` early, `location/foundry-spire-lit-valley`
late). Use the plate whose sky matches the current chapter; if a location is
needed in another era and no matching plate ships, use a plain surface or
report the gap — never show blue sky or real stars before their chapter, and
never a moon.

## Barnaby stages (visual only, unchanged mapping)

Barnaby's tap-target sprite upgrades at story milestones — the same fixed
reactor unit refitted in place in its one reactor-hall spot, each stage a
drastic but sensible functional upgrade that always reads first as a
reactor/boiler machine (pressure-vessel body, core window, pipes/valves/
gauges/stacks), never as a building and never as a character; identity
anchors (painted smile with one eye higher, round core window, nameplate)
never move, and it wears no hat or nightcap; the stage-7/8 integral crown fittings are part of the approved reactor stages, not clothing; detail is redrawn per
stage in the pixel art, never a recolor. Stage 1 Scrap (Ch1), Stage 2
Copper-Banded (Ch5), Stage 3 Bakery-Warm (Ch10), Stage 4 First Star (Ch16),
Stage 5 Forged Anew (Ch19), Stage 6 Blue (Ch28), Stage 7 Crown Among the
Stars (Ch37), Stage 8 Sovereign (Ch40). Asset IDs `barnaby/stage-1` …
`barnaby/stage-8`. Stage derives from the highest chapter completed (never
regresses on reload/Ascension); swap during the chapter-complete moment with
a short "Barnaby upgraded" notice naming the new stage; visual only, no stat
changes; Barnaby never speaks at any stage (a prop: timing cycle only, no
dialogue lines, no avatar, pronoun it).

## UI, text floors, layout law (unchanged)

- **HUD:** Spark count alone at top as hero number (≥28px); all other
