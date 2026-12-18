# Aether Foundry — game-data part 4 of 4

Current spec only: detailed pixel art (Tyler-approved Dec 17, 2026), Barnaby prop law, 302 PNGs, numbers dataVersion 47 (1,841 mission Gems / 32 Shards). Store this part; do not build, summarize, or rewrite anything until the build prompt. Reassembly: strip this header and the BEGIN/END markers, then concatenate parts 1-4 in order to recover the complete game-data exactly (306760 characters). Token rule: short replies; stop at a safe checkpoint and report done vs remaining if running low.

<!-- BEGIN game-data PART 4 BODY -->
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/workshop-interior",
    "locationId":"workshop_interior",
    "pairedBuilding":"buildings/workshop",
    "characterIds":[
     "lyra",
     "echo-7"
    ],
    "nativeSky":"interior-ash-grey-window",
    "chapterRange":"Ch1-14",
    "neededReskyVariants":[
     "location/workshop-interior@one-star",
     "location/workshop-interior@arch-band",
     "location/workshop-interior@blue-punch",
     "location/workshop-interior@blue-spread",
     "location/workshop-interior@clear-stars"
    ],
    "pairedBuildingRole":"cross-reference only; finished location/panel image already contains the room; never layer a building sprite into it",
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/cryo-bay-interior",
    "locationId":"cryo_bay_b",
    "pairedBuilding":"buildings/cryo-bay",
    "characterIds":[
     "vex",
     "lyra",
     "echo-7",
     "desk-cactus"
    ],
    "nativeSky":"interior-no-window",
    "chapterRange":"Ch1-40 (interior)",
    "neededReskyVariants":[],
    "neededReskyVariantsNote":"none - explicit: interior with no window/sky, no re-sky variants in any chapter",
    "pairedBuildingRole":"cross-reference only; finished location/panel image already contains the room; never layer a building sprite into it",
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/roof-arch",
    "locationId":"roof_arch",
    "pairedBuilding":"buildings/roof-arch",
    "characterIds":[
     "lyra",
     "echo-7"
    ],
    "nativeSky":"arch-band",
    "chapterRange":"Ch17-26",
    "neededReskyVariants":[
     "location/roof-arch@ash",
     "location/roof-arch@one-star",
     "location/roof-arch@blue-punch",
     "location/roof-arch@blue-spread",
     "location/roof-arch@clear-stars"
    ],
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/reactor-hall",
    "locationId":"reactor_hall",
    "pairedBuilding":null,
    "characterIds":[
     "lyra",
     "echo-7"
    ],
    "nativeSky":"interior-ash-grey-window",
    "chapterRange":"Ch1-14",
    "neededReskyVariants":[
     "location/reactor-hall@one-star",
     "location/reactor-hall@arch-band",
     "location/reactor-hall@blue-punch",
     "location/reactor-hall@blue-spread",
     "location/reactor-hall@clear-stars"
    ],
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)",
    "pairedBuildingRole":"cross-reference only; finished location/panel image already contains the room; never layer a building sprite into it"
   },
   {
    "plate":"location/valley-house-lit-garden",
    "locationId":"valley_house_garden",
    "pairedBuilding":"buildings/valley-house-lit",
    "characterIds":[
     "marta",
     "lyra"
    ],
    "nativeSky":"blue-spread",
    "chapterRange":"Ch28-36",
    "neededReskyVariants":[
     "location/valley-house-lit@ash",
     "location/valley-house-lit@one-star",
     "location/valley-house-lit@arch-band",
     "location/valley-house-lit@blue-punch",
     "location/valley-house-lit@clear-stars"
    ],
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/valley-house-ash-garden",
    "locationId":"valley_house_garden",
    "pairedBuilding":"buildings/valley-house-ash",
    "characterIds":[
     "lyra"
    ],
    "nativeSky":"ash",
    "chapterRange":"Ch1-14",
    "neededReskyVariants":[
     "location/valley-house-ash@one-star",
     "location/valley-house-ash@arch-band",
     "location/valley-house-ash@blue-punch",
     "location/valley-house-ash@blue-spread",
     "location/valley-house-ash@clear-stars"
    ],
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/painted-stars-room",
    "locationId":"painted_stars_room",
    "pairedBuilding":null,
    "characterIds":[
     "lyra",
     "child-lyra"
    ],
    "nativeSky":"interior-painted-stars",
    "chapterRange":"Ch1-40 (interior)",
    "neededReskyVariants":[
     "location/painted-stars-room@blue-spread",
     "location/painted-stars-room@clear-stars"
    ],
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)",
    "pairedBuildingRole":"cross-reference only; finished location/panel image already contains the room; never layer a building sprite into it"
   },
   {
    "plate":"location/council-chamber",
    "locationId":"council_chamber",
    "pairedBuilding":null,
    "characterIds":[
     "council",
     "vex"
    ],
    "nativeSky":"interior-no-sky",
    "chapterRange":"Ch1-40 (interior)",
    "neededReskyVariants":[],
    "neededReskyVariantsNote":"none - explicit: interior with no window/sky, no re-sky variants in any chapter",
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)",
    "pairedBuildingRole":"cross-reference only; finished location/panel image already contains the room; never layer a building sprite into it"
   }
  ],
  "stateSwaps":[
   {
    "entity":"Echo-7 antenna",
    "before":"Straight Ch1-22",
    "after":"Curled Ch23-40, all views",
    "sprites":"Echo-7 antenna curls at Ch23 (finished panels/poses already show the curled state from then on; poses/echo-7-alarmed-curled). Guide-only outside panels."
   },
   {
    "entity":"Vex phase",
    "before":"Cassette Ch9-17; Ch18 first intercom crackle (cassette + live voice, no face)",
    "after":"Intercom/cryo silhouette Ch19-27; Ch28 arrival approach (doors/intercom closer, still no in-person design); in person Ch29-40",
    "sprites":"characters/vex-cassette/headshot, characters/vex-cryo/headshot, characters/vex-in-person/headshot by era. Never show in-person design before Ch29."
   },
   {
    "entity":"Barnaby nameplate decoration",
    "before":"Painted crooked smile + BARNABY nameplate on the fixed reactor housing (Ch3); no hat ever",
    "after":"MANAGEMENT line added under the nameplate (Ch4+) as a joke; no crown, nightcap, or hat at any chapter, day or night",
    "sprites":"barnaby/stage-1..8 only, in the reactor-hall / Foundry tap spot; hat-variants reference is superseded and must not be used"
   },
   {
    "entity":"Gerald",
    "before":"Orbits unnamed from Ch21 (plain wrench, no flag)",
    "after":"Named Gerald + paper flag Ch22-40",
    "sprites":"characters/gerald (reference anchor, paper flag); characters/gerald/thumbnail is archive/roster only. Gerald never speaks and has no avatar/headshot."
   },
   {
    "entity":"Desk cactus",
    "before":"Hazard helmet always, no flower Ch1-38; budding (one bud, helmet on) Ch39",
    "after":"Flowers Ch40",
    "sprites":"desk cactus flowering is the Ch40 finished-panel state only; furniture/desk-cactus-unflowered is Muse-production reference-only. No avatar/headshot."
   },
   {
    "entity":"Sister Tower #4 face",
    "before":"Annoyed (lime) through Ch37; Ch37 the apology letter is sent and received — no smile, not accepted yet",
    "after":"Smiling (gold) Ch38-40, apology accepted Ch38",
    "sprites":"sister-tower-4/annoyed -> sister-tower-4/smiling at Ch38, not Ch37."
   },
   {
    "entity":"Sky plate",
    "before":"Per SKY LAW timeline row for the chapter",
    "after":"Swap the sky band / whole plate at chapter boundaries",
    "sprites":"Variant ID background/<plate>@<sky-state>; composition unchanged, sky band is the swap layer. Ascension never resets the sky."
   }
  ],
  "iconPolicy":[
   {
    "system":"Generators (9)",
    "art":"generators/* sprites (9)",
    "rule":"Shop row + unlock card use the same sprite."
   },
   {
    "system":"Reactor Cores (20)",
    "art":"cores/* sprites (20)",
    "rule":"Armory/shop/skin; unlock card reuses the shell sprite."
   },
   {
    "system":"Currencies / Fever / Orb",
    "art":"icon/sparks, icon/prism-gems, icon/astral-shards, icon/surge-orb, icon/fever-gauge",
    "rule":"HUD + reward rows."
   },
   {
    "system":"Tabs (5)",
    "art":"tabs/* sprites",
    "rule":"Bottom nav, icon + label always."
   },
   {
    "system":"Research (37 nodes)",
    "art":"Shared branch marker (pulse-ring timing icon = Kinetic, echo-7 = Automation, vex-cassette = Catalyst; Barnaby is a prop, never a branch portrait) + text-stamp node rows",
    "rule":"No per-node icon set. Row = branch marker, node title, level pips, effect text."
   },
   {
    "system":"Constellation (18 nodes)",
    "art":"Star-chart nodes (drawn chart) + icon/astral-shards + text rows",
    "rule":"No per-node icon set; the chart is a chart, not tonight's sky."
   },
   {
    "system":"Contracts (7)",
    "art":"prop/contract shared category icon + text-stamp job rows",
    "rule":"No per-contract icon set."
   },
   {
    "system":"Expeditions (6)",
    "art":"prop/postcard shared category icon + text-stamp route rows",
    "rule":"No per-route icon set; rewards arrive as postcards."
   },
   {
    "system":"Achievements (38)",
    "art":"prop/safety-manual + FILED/NOT-YET text stamps",
    "rule":"No per-achievement icon set; Echo-7 stamps the manual."
   },
   {
    "system":"Relics (9)",
    "art":"prop/gem-vault shared category icon + text-stamp shelf rows",
    "rule":"No per-relic icon set."
   },
   {
    "system":"Arch boons (6)",
    "art":"prop/ascension-arch + one existing prop sprite per boon card (e.g. soup-pot, gerald/flag, prop/postcard — canonical IDs only) + text",
    "rule":"Reuse existing 302 pixel PNGs only; no new boon icon set."
   },
   {
    "system":"Characters / buildings / plates",
    "art":"151-sprite manifest views (canonical IDs only, e.g. gerald/flag, soup-pot), building sprites, background plates",
    "rule":"Plate + building (exterior only) + character/prop; interiors room-itself, pairedBuilding cross-reference only. Aliases index-only."
   }
  ],
  "panelProduction":{
   "existing":"opening panels 1-4 finished",
   "future":"panel_opening_5..7, panel_chNN_p1..p4 (160), unlock_chNN (40), composed plate -> building (exterior plates only; interior plates are the room itself, character/prop only, pairedBuilding cross-reference only, never a building inside) -> character/prop -> UI",
   "chapterFeatureSprites":{
    "1":{
     "feature":"generators/pulse-core + barnaby/stage-1 (reactor hall only)",
     "plate":"location/workshop-interior",
     "sky":"ash"
    },
    "2":{
     "feature":"prop/contract + building/bakery",
     "plate":"location/bakery-exterior-street",
     "sky":"ash"
    },
    "3":{
     "feature":"generators/prism-turbine + cores/copper-coil-vat + cores/hazard-drum",
     "plate":"location/workshop-interior",
     "sky":"ash"
    },
    "4":{
     "feature":"reactor nameplate with MANAGEMENT line (reactor hall only; no hat variants)",
     "plate":"location/workshop-interior",
     "sky":"ash"
    },
    "5":{
     "feature":"icon/surge-orb + icon/fever-gauge + prop/gem-vault",
     "plate":"location/reactor-hall",
     "sky":"ash"
    },
    "6":{
     "feature":"prop/gem-vault (Relic shelf)",
     "plate":"location/reactor-hall",
     "sky":"ash"
    },
    "7":{
     "feature":"generators/flux-loom + cores/coolant-kettle + cores/blower-turbine",
     "plate":"location/workshop-interior",
     "sky":"ash"
    },
    "8":{
     "feature":"prop/do-not-lick",
     "plate":"location/workshop-interior",
     "sky":"ash"
    },
    "9":{
     "feature":"generators/chrono-dynamo + prop/vex-cassette",
     "plate":"location/workshop-interior",
     "sky":"ash"
    },
    "10":{
     "feature":"prop/postcard (Expedition log / Valley Board)",
     "plate":"location/valley-house-ash-garden",
     "sky":"ash"
    },
    "11":{
     "feature":"cores/prism-crystal + cores/heavy-water-tank + cores/chrono-gyro",
     "plate":"location/workshop-interior",
     "sky":"ash"
    },
    "12":{
     "feature":"buildings/sister-tower (faint signal)",
     "plate":"location/sister-towers-valley",
     "sky":"ash"
    },
    "13":{
     "feature":"generators/astral-condenser",
     "plate":"location/roof-arch",
     "sky":"ash"
    },
    "14":{
     "feature":"Auto-Forge arm (no Barnaby portrait)",
     "plate":"location/workshop-interior",
     "sky":"ash"
    },
    "15":{
     "feature":"cores/mag-lock-toroid + cores/tesla-pylon",
     "plate":"location/tower-4-signal-yard",
     "sky":"one-star"
    },
    "16":{
     "feature":"location/tower-4 (one star)",
     "plate":"location/tower-4-signal-yard",
     "sky":"one-star"
    },
    "17":{
     "feature":"generators/singularity-array + prop/ascension-arch",
     "plate":"location/roof-arch",
     "sky":"arch-band"
    },
    "18":{
     "feature":"prop/vex-cassette (first intercom crackle)",
     "plate":"location/cryo-bay-interior",
     "sky":"arch-band"
    },
    "19":{
     "feature":"cores/isotope-clover + cores/tokamak-cage + characters/vex-cryo/headshot",
     "plate":"location/cryo-bay-interior",
     "sky":"arch-band"
    },
    "20":{
     "feature":"thumbnail/colour/desk-cactus (helmeted, unflowered) + characters/vex-cryo/headshot",
     "plate":"location/cryo-bay-interior",
     "sky":"arch-band"
    },
    "21":{
     "feature":"generators/quantum-forge + cores/cyclone-plasma + cores/antimatter-vault",
     "plate":"location/reactor-hall",
     "sky":"arch-band"
    },
    "22":{
     "feature":"gerald/flag",
     "plate":"location/workshop-interior",
     "sky":"arch-band"
    },
    "23":{
     "feature":"cores/neutron-pulsar + cores/black-hole-dynamo + poses/echo-7-alarmed-curled (curled antenna)",
     "plate":"location/roof-arch",
     "sky":"arch-band"
    },
    "24":{
     "feature":"prop/safety-manual",
     "plate":"location/workshop-interior",
     "sky":"arch-band"
    },
    "25":{
     "feature":"buildings/sister-tower (valley network)",
     "plate":"location/sister-towers-valley",
     "sky":"arch-band"
    },
    "26":{
     "feature":"prop/contract (Tower Four) + sister-tower-4/annoyed",
     "plate":"location/tower-4-signal-yard",
     "sky":"arch-band"
    },
    "27":{
     "feature":"generators/nebula-harvester + background/greenhouse (blue-punch radiant shaft, no sun/moon disc)",
     "plate":"location/greenhouse-garden",
     "sky":"blue-punch"
    },
    "28":{
     "feature":"location/bakery-exterior (blue-spread) + Vex arrival approach (vex/back, back approach state; in-person design not shown before Ch29)",
     "plate":"location/bakery-exterior-street",
     "sky":"blue-spread"
    },
    "29":{
     "feature":"cores/quantum-lattice + cores/nebula-heart + characters/vex-in-person",
     "plate":"location/cryo-bay-interior",
     "sky":"blue-spread"
    },
    "30":{
     "feature":"characters/vex-in-person (workshop corner)",
     "plate":"location/workshop-interior",
     "sky":"blue-spread"
    },
    "31":{
     "feature":"generators/celestial-crown + props/crown-circle",
     "plate":"location/roof-arch",
     "sky":"blue-spread"
    },
    "32":{
     "feature":"buildings/sister-tower (rhythm map)",
     "plate":"location/sister-towers-valley",
     "sky":"blue-spread"
    },
    "33":{
     "feature":"cores/supernova-forge + cores/celestial-crown-core",
     "plate":"location/reactor-hall",
     "sky":"blue-spread"
    },
    "34":{
     "feature":"soup-pot + characters/vex-in-person",
     "plate":"location/workshop-interior",
     "sky":"blue-spread"
    },
    "35":{
     "feature":"prop/safety-manual (Echo-7 name on cover)",
     "plate":"location/workshop-interior",
     "sky":"blue-spread"
    },
    "36":{
     "feature":"location/painted-stars-room",
     "plate":"location/painted-stars-room",
     "sky":"blue-spread"
    },
    "37":{
     "feature":"generators/celestial-crown + sister-tower-4/annoyed (letter received, no smile)",
     "plate":"location/foundry-spire-lit-valley",
     "sky":"clear-stars"
    },
    "38":{
     "feature":"sister-tower-4/smiling",
     "plate":"location/tower-4-signal-yard",
     "sky":"clear-stars"
    },
    "39":{
     "feature":"cores/celestial-crown-core (Crown Core preview)",
     "plate":"location/roof-arch",
     "sky":"clear-stars"
    },
    "40":{
     "feature":"cores/celestial-crown-core + desk cactus flowering (finished Ch40 panel) + props/crown-circle",
     "plate":"location/foundry-spire-lit-valley",
     "sky":"clear-stars"
    }
   }
  },
  "pageDemoStates":[
   {
    "page":"title",
    "demoState":"Continue at Ch5",
    "notes":"Panel 1 ash art (painted stars are paint); crew thumbnails Lyra/Echo-7/Marta (Barnaby is a prop, no thumbnail portrait)."
   },
   {
    "page":"story",
    "demoState":"Prologue Panel 1 of 7",
    "notes":"Ash sky, painted stars; skip = flavour only."
   },
   {
    "page":"foundry",
    "demoState":"Ch5 Copper & Overcharge",
    "notes":"Barnaby reactor in its hall with MANAGEMENT nameplate (Ch4+), Echo-7 straight antenna, ash-grey reactor window; Pulse/Prism owned, Flux locked Ch7, later tiers dimmed with causes."
   },
   {
    "page":"research",
    "demoState":"Kinetic branch selected (opened Ch3)",
    "notes":"Branch folders preview Automation (Ch7) and Catalyst (Ch9) as locked-cause folders; Supernova row locked to Ch13. Independent demo state, not the Ch5 save."
   },
   {
    "page":"ops",
    "demoState":"Composite later state (post-Ch10)",
    "notes":"Contracts + Scout expedition + Valley Board (Ch10) + Vault Relics shown together so every Ops section is visible at once. Independent demo state."
   },
   {
    "page":"ascend",
    "demoState":"First-Ascension threshold reached (1B), 7/18 constellation lit",
    "notes":"Arch-band era; constellation is a chart, not tonight's sky. Independent demo state."
   },
   {
    "page":"trophies",
    "demoState":"9/38 stamps filed",
    "notes":"Manual-stamp rows; Archive entry card. Independent demo state."
   },
   {
    "page":"archive",
    "demoState":"Ch5 in progress, Ch1-4 done",
    "notes":"Acts II-IV previewed locked with causes (Ch10/19/28/40)."
   },
   {
    "page":"settings",
    "demoState":"Timeless (no chapter)",
    "notes":"Mute all ON in the demo: Music (40) and Effects (65) sliders dimmed and disabled with values retained; unmuting re-enables them at 40/65. Quality/Battery/Reduced-motion copy is the current static definition; Gerald-flag thumb is the Ch22+ prop state, shown as a prop reference."
   },
   {
    "page":"unlock",
    "demoState":"Ch4 complete",
    "notes":"Pulse Core shop icon = panel object; milestone unlock; next Ch5."
   },
   {
    "page":"offline",
    "demoState":"Return after cap reached (25m cap)",
    "notes":"Ash variants only (valley-house-ash, foundry-spire-ash, bakery lamplight); chapters/missions did not advance."
   },
   {
    "page":"arch",
    "demoState":"Ch19+ boon choice",
    "notes":"Three boons, Warm Start chosen; roof-arch thumb = arch-band era. Independent demo state."
   }
  ],
  "playedBeatDefinitions":{
   "blue_sky_live_background":"beat ID kept; means the sky plate swap to the chapter SKY LAW row during play (static plate swap, not a live animated background)"
  },
  "rounding":{
   "constellationShards":"per-level round; total 672 (exact 672.09)",
   "relicGems":"per-level ceil; total 3261"
  },
  "pacingSimHours":{
   "engaged":60.0,
   "casual":76.9,
   "noBonus":94.3
  },
  "counts":{"pixelPngs":302,"panels":49,"spritesAndPlates":253,"dialogueHeadshots":8,"thumbnails":19,"dataVersion":47,"svg":0},
  "packageInventory":{
   "deliverables":[
    {
     "path":"aether-foundry-1-of-2-bible.md + aether-foundry-2-of-2-game-data.md",
     "role":"laptop bundle: docs/ bible + game-data splits (dataVersion 47), public/ 302 pixel PNGs, src/ pixel component + preload; no SVG"
    },
    {
     "path":"SUPERSEDED blueprint PDF — purged, not in package",
     "role":"SUPERSEDED — not in the package; pixel manifest + PIXEL-ART-INSTRUCTIONS.md are the art spec",
     "pages":85
    },
    {
     "path":"SUPERSEDED example HTML — purged, not in package",
     "role":"SUPERSEDED — not in the package; src/aether-foundry-pixel-sprites.tsx is the art injection route"
    }
   ],
   "notDeliverables":[
    {
     "path":"~/workspace/your_files/aether-foundry-sprite-sheets/aether-foundry-sprite-sheets.pdf",
     "role":"22-page companion sprite-sheets PDF — visual companion only, NOT part of the package",
     "pages":22
    },
    {
     "path":"~/workspace/your_files/aether-foundry-complete-story-style-mechanics.md",
     "role":"standalone bible source, source of File 1 of 2"
    },
    {
     "path":"~/workspace/your_files/aether-foundry-game-data.json",
     "role":"standalone game-data JSON source, source of File 2 of 2 — not a separate deliverable"
    },
    {
     "path":"SUPERSEDED old SVG sprite-manifest.json — purged, replaced by docs/pixel-manifest.json",
     "role":"SUPERSEDED old SVG sprite manifest — purged; docs/pixel-manifest.json (302 PNGs) replaces it"
    }
   ],
   "inventory":"Package inventory (exact, dv47): one laptop bundle, 337 files — public/ 302 pixel PNGs, src/ 2 tsx (pixel sprites component + preload), docs/ 33 files (bible-1..4-of-4, game-data-1..4-of-4, story-addon-01..03, pixel-manifest.json, layered-panels.json, PIXEL-ART-INSTRUCTIONS.md, SET-BIBLE.md, MASTER-SEND-SEQUENCE.txt, UI-PAGES-README.md, ui-proof-pixel-390.png, ui-b-picture-book-360/390/430.png, ui-pages/ 12 page mockups). No SVG, no blueprint PDF, no example HTML, no standalone game-data/complete-story duplicates in the package.",
   "precedence":[
    "Tyler's latest ruling",
    "pixel-manifest.json for asset IDs/files/placement (302 PNGs)",
    "game-data JSON (dataVersion 47) for numbers/gates/triggers/totals",
    "bible for story/dialogue/mechanics",
    "PIXEL-ART-INSTRUCTIONS.md + bible Part Two for art direction/presentation",
    "ui-proof-pixel-390.png for layout reference only",
    "manifest exception: the manifest outranks the JSON/bible only on which sprite ID/crop/view is canonical; it never outranks Tyler, and it carries no numbers, gates, dialogue or story",
    "JSON-vs-dialogue disagreement = escalate-to-Tyler bug, builder does not choose"
   ],
   "askTyler":"Do not invent systems, numbers, story beats or art; ask Tyler."
  },
  "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)",
  "antiGlitchLayoutLaw":"Anti-glitch layout law: chrome (status+HUD on every tab; pinned mission below the HUD on Foundry only) sits outside the scrolling screen, nothing sticky/fixed inside the scroll region and headings never slide under the HUD; compact tab bar (52px tabs, 4px padding/gap, host bottom padding capped 12px, safe-area capped 20px, no excess empty padding below tab buttons); unlock modal backdrop near-opaque 0.93 outside the modal scroll region (covers the whole phone including the tab bar at every text step/scroll position; plain backdrop, no page content behind it, no HUD/row text) with internal modal scroll at large text; tabs icon-only with no labels at any text step (nothing below 12.5px anywhere). Example glitches are bugs, not features - never copy sticky overlap, excess bottom padding or half-visible backdrop content. Verify with ?check=1 LAYOUTCHECK (chromeInScroll/hudInScroll/stickyInScroll/headingUnderChrome/tabbarH/tabBottomGap/tabMinH/modalBackdropCover/captionClip/textOverlap/textSpill/longestWordClip): chromeInScroll/hudInScroll false, stickyInScroll/headingUnderChrome 0, tabBottomGap <=24, tabMinH >=48, modalBackdropCover true/na, captionClip/textOverlap/textSpill/longestWordClip 0 on every page/width/text step. Text never spills into a neighbour: keeps/resets columns stack at narrow 200% text, chapter/row tags or actions drop below the name when space is tight, segment labels and pill tags wrap whole words inside their controls (segment buttons never shrink below their longest word, extra options reflow whole to a second row; longestWordClip measures the longest word), and thumb-strip captions wrap whole words only (caption column minimum grows with text scale; captionClip measures the longest word). Sprite tiles are seamless (tile backing matches the sprite card colour; tab/currency icons are rounded chips, never pasted squares). The Foundry speech bubble sits top-left, clear of the Barnaby crown and Echo-7, and the scene asset carries no baked bubble/text; the code wording is Tap Barnaby. Fast. Red zone, Boss - Echo-7 is pointing at the gauge. Archive Panel-1 crop keeps child Lyra whole. Delivered 430x932 page screenshots end at a clean boundary: no sliced card, button, pill, row or text line and no next-card/next-row sliver at the tab bar. Scroll-edge law: in real use at arbitrary heights and scroll positions a card/row cut by the scroll edge is the normal scroll affordance (more below), not a glitch and not a layout to reproduce; the clean whole-element boundary is required only for the delivered 430x932 page screenshots at their initial position, and a half-sliced element there is never a designed layout or feature to copy. Fever track law: at 115-200% text the Fever track takes its own full-width line at every width (label + hint share the next line), never a stub squeezed beside the label; ?check=1 feverTrack reports track width / Fever-row inner width and feverTrackMin the required minimum (0.95 at 115-200% text on Foundry, 0 at 100% text and on pages without a Fever row), so feverTrack >= feverTrackMin must hold. Builder check method: run ?check=1 under device emulation (CDP Emulation.setDeviceMetricsOverride or equivalent) at each target width/height/text step and assert viewportW equals the target width exactly before trusting any field; a naive --window-size launch can silently run at a wider minimum window width, so a clean result from it at 320/360px is a false clean and proves nothing. Tab law (Tyler final): distinct icon-only tab buttons, no labels at any text step; locked tab = greyed lock icon only, tap toast 'Unlocks at Chapter N'; nothing below 12.5px anywhere. Fever track visibility: the unfilled remainder stays visibly lighter than the Fever row with an outline, the final 85-100% segment is a hatched red zone, and a tick marks the 100% ignite threshold, so charge-to-ignite reads without colour alone. HUD icon+number policy: HUD readouts are icon + number by design (Sparks hero, then CPS/Gems/Shards/Combo/Overclock in one row) with no visible tiny labels, because the vertical-economy law reserves that height for content; every readout carries its full name in its accessibility name (sr-only text + title), so no meaning rides on the icon alone. Research branch selection is one control: the three folder cards (Kinetic/timing cycle, Automation/Echo-7, Catalyst/Vex) are the selector (aria-pressed, selected card marked in words), with no duplicate segmented control. Screenshot endings: every delivered 430x932 screenshot (and Foundry at 200% text) ends on a whole section/element with a breathing gap above the tab bar; a section heading or lead-in line never orphans at the bottom - it stays with its section below the boundary. ?check=1 rows reports the HUD readout rows and is 0 on pages without a HUD. No horizontal overflow ever: the phone frame must fit the viewport at every width - stage/builder-notes/sheet grids use minmax(0,1fr) columns (never content-sized, so a column can shrink below the phone max-width), phone width:min(100%,430px), overflow-x clipped; a max-width phone in a content-sized grid is prohibited because it can overflow and clip the HUD/mission/reactor on the right. ?check=1 LAYOUTCHECK also reports viewportW/docScrollW/phoneW/phoneLeft/phoneRight/phoneOverflowPx/stageOverflowPx/clippedRight (plus hOverflow): hOverflow false, phoneOverflowPx=0, stageOverflowPx=0, clippedRight=0 at every width (required at 320/360/390/430px). Tab check fields: tabOverflow/tabLabelMaxPx/tabFontPx/feverTrack/feverTrackMin (tabOverflow=0 at every width/text step; tabs icon-only, no labels; feverTrack >= feverTrackMin, feverTrackMin = 0.95 at 115-200% text on Foundry, 0 at 100% text and on pages without a Fever row) and screenH/chromeH/missionH/missionClip (missionClip must be 0: the pinned mission is never height-capped, internally scrolled or sliced - chrome grows to fit the whole card with objective/progress/reward/story question fully visible, and at 150/200% text mission/HUD/tab type and spacing shrink with viewport height and width instead, keeping screenH >= ~180px at 600px height and >= 300px at 932px, widths 320-430px).",
  "artFrozen":"Art is final and locked; greenhouse radiant shaft through the Ch27 blue hole, no sun/moon disc. Do not reintroduce: Velocity Ramp, Time Pulses, crit, any animated-scene/parallax/character/idle-animation system, generic valley panorama plates, a sun/moon disc in the greenhouse sky, sticky/fixed chrome inside the scroll region, content-sized grid columns around the phone frame, text spilling into neighbours or breaking captions or control labels mid-word, pasted-square sprite tiles, a modal backdrop that leaves the tab bar uncovered, sliced cards/buttons/rows or next-element slivers at the delivered-screenshot tab-bar boundary (ordinary scroll-edge cuts in real use are the scroll affordance, never a feature), a stub Fever track beside its label at 115-200% text, or a ?check=1 result trusted without device emulation and viewportW equal to the target width, a baked Foundry bubble or a bubble over the Barnaby crown/Echo-7, an Archive crop slicing child Lyra, or old art. Build only from the current sheets, plates, panels and code in this package."
 },
 "archBoons":[
  {
   "name":"Warm Start",
   "unlockChapter":19,
   "effect":"+25% CPS this run",
   "id":"arch_boon_warm_start",
   "effectStructured":[
    {
     "stat":"globalCps",
     "op":"addPct",
     "value":25,
     "unit":"percent",
     "scope":"thisRun"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form, for the run the boon is chosen."
  },
  {
   "name":"Steady Hands",
   "unlockChapter":19,
   "effect":"+10 combo cap",
   "id":"arch_boon_steady_hands",
   "effectStructured":[
    {
     "stat":"comboCap",
     "op":"add",
     "value":10,
     "unit":"combo",
     "note":"may exceed the 65 Research hard cap, to 75, during its run"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form, for the run the boon is chosen."
  },
  {
   "name":"Long Shift",
   "unlockChapter":19,
   "effect":"+15m offline cap toward 60",
   "id":"arch_boon_long_shift",
   "effectStructured":[
    {
     "stat":"offlineCapMinutes",
     "op":"add",
     "value":15,
     "unit":"minutes",
     "towardHardCapMinutes":60
    },
    {
     "stat":"offlineCapOverflowEfficiency",
     "op":"addPctPoints",
     "value":2,
     "unit":"percent",
     "condition":"if the +15m falls beyond the 60-minute hard cap (one excess boon equivalent; see offline.overflowToEfficiency)"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form, for the run the boon is chosen."
  },
  {
   "name":"Orb Magnet",
   "unlockChapter":25,
   "effect":"Orbs drift toward tap point",
   "id":"arch_boon_orb_magnet",
   "effectStructured":[
    {
     "stat":"orbDriftToTapPoint",
     "op":"set",
     "value":true,
     "unit":"bool"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form, for the run the boon is chosen."
  },
  {
   "name":"Fever Keeper",
   "unlockChapter":29,
   "effect":"Fever decays 50% slower",
   "id":"arch_boon_fever_keeper",
   "effectStructured":[
    {
     "stat":"feverDecayRate",
     "op":"multiply",
     "value":0.5,
     "unit":"x"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form, for the run the boon is chosen."
  },
  {
   "name":"Soup's On",
   "unlockChapter":35,
   "effect":"+50% Contract Gems",
   "id":"arch_boon_soups_on",
   "effectStructured":[
    {
     "stat":"contractGems",
     "op":"addPct",
     "value":50,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form, for the run the boon is chosen."
  }
 ],
 "accessibility":{
  "signals":[
   "icon",
   "label",
   "shape",
   "character pointing"
  ],
  "contrastBody":4.5,
  "contrastLarge":3.0,
  "holdToTap":{
   "setting":"holdToTap",
   "rateFractionOfManual":0.8,
   "comboRateFraction":0.5,
   "countsTowardSupernova":true,
   "countsAsHandCaughtOrb":false,
   "rule":"Hold-to-tap runs at 80% manual rate, builds combo at half rate, counts toward Supernova, and does not count as hand-caught Orbs."
  },
  "dyslexiaFont":{
   "setting":"dyslexiaFont",
   "rule":"Dyslexia-friendly font option for all UI and panel text; layout tolerates the wider letterforms."
  },
  "panelAltText":{
   "setting":"panelAltText",
   "rule":"Every story panel and unlock card carries alt-text describing the scene, speakers and story beat for screen readers."
  },
  "flashingLimiter":{
   "setting":"flashingLimiter",
   "maxFlashesPerSecond":3,
   "rule":"Flashing limiter caps flashes below 3 per second; Fever/Supernova are static glow states, never strobes."
  },
  "timerFreeChallenge":{
   "setting":"timerFreeChallenge",
   "rule":"Timer-free Challenge option: timed Challenge Shifts (Soup Run) can be played with the timer removed; clear condition and cosmetic are unchanged."
  },
  "textScaling":{
   "setting":"textScaling",
   "maxPercent":200,
   "rule":"Text scaling is capped at 200% (100/115/130/150/200%); every screen, HUD included, stays usable at every step with no horizontal overflow and no label/control overlap at 360/390/430px widths - HUD readouts wrap to a second row or abbreviate rather than clip (see ux.hudLargeText), Settings segmented rows stack label above control at scaled steps and at narrow widths (control full card width, buttons share/wrap width, never below 48px touch), tags wrap at scaled steps, the Foundry buy-amount seg wraps under its head at narrow widths, tabs icon-only with no labels at any text step (nothing below 12.5px anywhere) (compact tab bar: 52px tabs, 4px padding, capped safe-area), hero numbers scale strictly monotonically (40/46/52/56/64px) and every UI text element scales strictly at every step except the panel-art-locked speech bubble (tabs are icon-only, no labels). Tab law (Tyler final): distinct icon-only tab buttons, no labels at any text step; locked tab = greyed lock icon only, tap toast 'Unlocks at Chapter N'; nothing below 12.5px anywhere.",
   "optionsPercent":[
    100,
    115,
    130,
    150,
    200
   ]
  },
  "minFontSizes":{
   "bodyDialoguePx":16,
   "secondaryPx":14,
   "tabLabelPx":14,
   "lockCausePx":12.5,
   "buttonChipPx":15,
   "hudReadoutPx":14,
   "microLabelPx":12.5,
   "rule":"Nothing in game UI below 12.5px at 360/390/430px or any text-scaling step; wrap/stack/scroll instead of shrinking. Tabs are distinct icon-only buttons (Tyler final law): no tab labels anywhere; locked tab = greyed lock icon only, tap toast 'Unlocks at Chapter N'."
  },
  "contrast":{
   "slateDim":"#93a7c9",
   "slateDimMinContrast":4.5,
   "rule":"slate-dim (#93a7c9) holds >=4.5:1 against bg-0/card/card-2; body text WCAG AA 4.5:1."
  }
 },
 "notifications":{
  "capPerDay":2,
  "delayedDailyDrop":"next morning, does not consume next cap",
  "quietHours":"defer not drop",
  "permissionReaskDays":7
 },
 "archBoonRules":{
  "choicePool":3,
  "onePerAscension":true,
  "stacking":false,
  "rerollGems":5
 },
 "dailyDrops":{
  "cooldownHours":20,
  "streakRetentionHours":48,
  "streakDays":7,
  "note":"Daily Supply Drops: 20-hour cooldown between claims; the 7-day streak is retained for 48 hours after a claim, so missing a day does not break it. No streak punishment.",
  "days":[
   {
    "day":1,
    "gems":2,
    "overclockMinutes":10,
    "cpsMinutes":15
   },
   {
    "day":2,
    "gems":3,
    "overclockMinutes":15,
    "cpsMinutes":30
   },
   {
    "day":3,
    "gems":4,
    "overclockMinutes":20,
    "cpsMinutes":45
   },
   {
    "day":4,
    "gems":5,
    "overclockMinutes":25,
    "cpsMinutes":60
   },
   {
    "day":5,
    "gems":6,
    "overclockMinutes":30,
    "cpsMinutes":75
   },
   {
    "day":6,
    "gems":7,
    "overclockMinutes":35,
    "cpsMinutes":90
   },
   {
    "day":7,
    "gems":8,
    "overclockMinutes":40,
    "cpsMinutes":105
   }
  ]
 },
 "valleyBoard":{
  "unlockChapter":10,
  "pick":2,
  "of":3,
  "poolSize":4,
  "dailyOfferCount":3,
  "reset":"midnight local",
  "selectionRule":"Each day 3 jobs are offered from the pool of 4; the player picks any 2. Rewards are Gems plus Overclock and/or a cosmetic as structured per job; pick-2 Gem yield is 7-9 Gems/day (bible ~6-10). No streak punishment; unfinished jobs expire silently at reset.",
  "jobs":[
   {
    "id":"valley_job_fever_3",
    "objective":"Trigger Fever 3 times",
    "metric":"feversTriggeredToday",
    "target":3,
    "gems":3,
    "rewards":{
     "gems":3,
     "overclockMinutes":15,
     "cosmeticId":null
    }
   },
   {
    "id":"valley_job_orbs_5",
    "objective":"Catch 5 Orbs by hand",
    "metric":"surgeOrbsCaughtByHandToday",
    "target":5,
    "gems":4,
    "rewards":{
     "gems":4,
     "overclockMinutes":0,
     "cosmeticId":null
    },
    "note":"Hold-to-tap Orbs do not count as hand-caught."
   },
   {
    "id":"valley_job_expedition_1",
    "objective":"Complete an expedition",
    "metric":"expeditionsCompletedToday",
    "target":1,
    "gems":5,
    "rewards":{
     "gems":5,
     "overclockMinutes":0,
     "cosmeticId":"cosmetic_valley_postcard_frame"
    },
    "note":"Expedition timers may finish while the game is closed, but an expedition only counts and can only be claimed in person during active play: on return it sits finished-and-unclaimed, and its rewards, postcard and every completion counter (Chapter 10 trigger, secondary objectives, Valley Board daily job) advance only at the moment the player claims it in the game. Offline time itself never completes, counts or claims an expedition. expeditionsCompletedToday increments at the in-person claim, on the claim day."
   },
   {
    "id":"valley_job_generators_25",
    "objective":"Buy 25 generators",
    "metric":"generatorsBoughtToday",
    "target":25,
    "gems":4,
    "rewards":{
     "gems":4,
     "overclockMinutes":20,
     "cosmeticId":null
    }
   }
  ]
 },
 "crewMoments":{
  "preFinalePool":24,
  "perSession":1,
  "fromChapter":10,
  "collectOnView":true,
  "pool":[
   {
    "id":"crew_moment_1",
    "character":"Lyra",
    "era":"Act II+ (Ch. 10-40, night)",
    "line":"The painted smile is crooked again. Leave it. It has seniority.",
    "minChapter":10,
    "stateGate":"Night/rest scene only; reactor shown only in its hall if shown at all."
   },
   {
    "id":"crew_moment_2",
    "character":"Echo-7",
    "era":"Act II (Ch. 10-18)",
    "line":"Rule of the week: if it hums in tune, do not tap it to check.",
    "minChapter":10,
    "stateGate":"Act II foundry running; Echo-7 antenna straight (pre-Ch23) if shown."
   },
   {
    "id":"crew_moment_3",
    "character":"Marta",
    "era":"Act II (Ch. 10-18)",
    "line":"Bread is on the sill. Whoever fixed the oven light gets the first slice. That was you.",
    "minChapter":10,
    "stateGate":"Bakery lit and Marta in contact (from Ch2); ash sky era, lamplight window."
   },
   {
    "id":"crew_moment_4",
    "character":"Vex (cassette)",
    "era":"Act II (Ch. 10-17, cassette)",
    "line":"If the soup timer rings twice, ignore the second one. It lies when it is lonely.",
    "minChapter":10,
    "stateGate":"Vex phase = cassette only (Ch9-17); never intercom or in-person Vex. Eligible Ch10-17 only."
   },
   {
    "id":"crew_moment_5",
    "character":"Sister Tower #4 (signal)",
    "era":"Ch. 12-37 (Tower signal)",
    "line":"LIGHT RECEIVED. WINDOWS OPEN. DO NOT MAKE IT A HABIT.",
    "minChapter":12,
    "stateGate":"Sister Tower #4 faint signal known (Ch12 unlock); Tower face annoyed, apology not accepted. Eligible Ch12-37 only."
   },
   {
    "id":"crew_moment_6",
    "character":"Lyra",
    "era":"Ch. 22-40 (Gerald named)",
    "line":"Gerald is orbiting the kettle again. I am choosing to call that supervision.",
    "minChapter":22,
    "stateGate":"Gerald named with paper flag (orbits unnamed Ch21, named Ch22); never named Gerald before Ch22."
   },
   {
    "id":"crew_moment_7",
    "character":"Echo-7",
    "era":"Ch. 10-38 (cactus helmeted)",
    "line":"The cactus has been issued a helmet. It has not filed a complaint.",
    "minChapter":10,
    "stateGate":"Desk cactus helmeted and unflowered (Ch1-38 state; budding Ch39, flowers Ch40). Eligible Ch10-38 only."
   },
   {
    "id":"crew_moment_8",
    "character":"— (reactor prop, no speaker)",
    "era":"Act II (Ch. 10-18)",
    "line":"Two soft pulses, then a third half a beat late. The whole row answers in time.",
    "minChapter":10,
    "stateGate":"Reactor pulse-ring state in its hall; no sky/phase constraint beyond pool start."
   },
   {
    "id":"crew_moment_9",
    "character":"Vex (intercom)",
    "era":"Act III (Ch. 19-27, intercom)",
    "line":"You Ascended. Good. I built the Arch for restarts, not surrender. There is a difference.",
    "minChapter":19,
    "stateGate":"Vex phase = live intercom / cryo silhouette (Ch19-27), after the first Ascension. Eligible Ch19-27 only."
   },
   {
    "id":"crew_moment_10",
    "character":"Lyra",
    "era":"Act IV (Ch. 37-40, clear stars)",
    "line":"The stars are not painted up here. I checked twice. Still not used to it.",
    "minChapter":37,
    "stateGate":"Clear sky with real stars (clear-stars, Ch37-40) only; never under ash, one-star, arch-band, blue-punch or blue-spread sky."
   },
   {
    "id":"crew_moment_11",
    "character":"Echo-7",
    "era":"Ch. 24-40 (Rule #1)",
    "line":"Manual correction, page forty-one: crew first, property second. Initialled.",
    "minChapter":24,
    "stateGate":"Echo-7 manual Rule #1 rewritten to 'protect the crew' (Ch24); Gerald named (Ch22+) if shown."
   },
   {
    "id":"crew_moment_12",
    "character":"Marta",
    "era":"Act IV (Ch. 28-40, blue sky)",
    "line":"Greenhouse tomatoes this week. The ash sky owed us a few.",
    "minChapter":28,
    "stateGate":"Blue-spread sky Ch28-36 (0 stars), clear sky with real stars only Ch37-40; greenhouse producing after the ash — never under the ash sky it owed them for."
   },
   {
    "id":"crew_moment_13",
    "character":"Sister Tower #4 (signal)",
    "era":"Ch. 37 only (letter received)",
    "line":"APOLOGY DRAFT RECEIVED. SPELLING ACCEPTABLE. CONTINUE.",
    "minChapter":37,
    "stateGate":"Apology letter sent and received in Ch37, Tower reading, no smile and not accepted yet. Eligible in Ch37 only."
   },
   {
    "id":"crew_moment_14",
    "character":"Vex (intercom)",
    "era":"Act III (Ch. 19-27, intercom)",
    "line":"Soup report: edible. Morale report: also edible, apparently.",
    "minChapter":19,
    "stateGate":"Vex phase = live intercom (Ch19-27) only; soup pot present. Eligible Ch19-27 only."
   },
   {
    "id":"crew_moment_15",
    "character":"Lyra",
    "era":"Act III (Ch. 19-27)",
    "line":"I used to fix things by hitting them. Now I ask first. Progress, probably.",
    "minChapter":19,
    "stateGate":"Act III Lyra; no sky/phase constraint beyond Act III start."
   },
   {
    "id":"crew_moment_16",
    "character":"— (reactor prop, no speaker)",
    "era":"Act III (Ch. 19-27)",
    "line":"Its pulse-ring widens until the newest machine falls into step. Nobody taught the row. The cycle did.",
    "minChapter":19,
    "stateGate":"Act III reactor hall; pulse-ring state, newest machine in step."
   },
   {
    "id":"crew_moment_17",
    "character":"Vex",
    "era":"Act IV (Ch. 29-40, Vex in person)",
    "line":"Bunny slippers are formal wear if you have been frozen for three centuries. I will not be taking questions.",
    "minChapter":29,
    "stateGate":"Vex in person wearing bunny slippers (physically joins Ch29; slippers revealed Ch29, tour Ch30); never cassette/intercom/approach Vex."
   },
   {
    "id":"crew_moment_18",
    "character":"Echo-7",
    "era":"Act IV (Ch. 28-40)",
    "line":"Rule #1, final wording: protect the crew. The manual agrees with me now.",
    "minChapter":28,
    "stateGate":"Rule #1 final wording after Ch24, Act IV; Echo-7 antenna curled (Ch23+)."
   },
   {
    "id":"crew_moment_19",
    "character":"Lyra",
    "era":"Act IV (Ch. 28-40, blue sky)",
    "line":"Blue sky again today. Grandmother would have pretended not to cry, then cried.",
    "minChapter":28,
    "stateGate":"Blue sky returned (blue-spread Ch28-36 or clear-stars Ch37-40); never ash/arch-band sky."
   },
   {
    "id":"crew_moment_20",
    "character":"Sister Tower #4 (signal)",
    "era":"Act IV (Ch. 38-40, account settled)",
    "line":"ACCOUNT SETTLED. RECIPE INTEREST ACCEPTED. VISIT SOON.",
    "minChapter":38,
    "stateGate":"Apology accepted Ch38 and soup recipe received; Tower Four smiling (gold). Never before Ch38."
   },
   {
    "id":"crew_moment_21",
    "character":"Marta",
    "era":"Ch. 34-39 (last shell remaining)",
    "line":"Named a pastry after the last shell. It is mostly air and confidence, like the rest of us.",
    "minChapter":34,
    "stateGate":"Nineteen shells owned, one shell left to forge (Ch34): pastry named after the last remaining shell, pre-finale. Not the Ch40 twentieth shell; eligible Ch34-39 so it stays collectible before Chapter 40."
   },
   {
    "id":"crew_moment_22",
    "character":"Vex",
    "era":"Act IV (Ch. 33-40, Crown as circle)",
    "line":"I kept the Crown as a circle in every drawing. Took me three hundred years to say why out loud.",
    "minChapter":33,
    "stateGate":"Vex in person (Ch29+) and Crown-as-circle stated aloud (Ch33); never cassette/intercom Vex."
   },
   {
    "id":"crew_moment_23",
    "character":"— (reactor prop, no speaker)",
    "era":"Act IV (Ch. 28-40)",
    "line":"The MANAGEMENT nameplate hangs slightly crooked. The cycle pulses once, exact as ever.",
    "minChapter":28,
    "stateGate":"Act IV reactor hall; MANAGEMENT nameplate state (Ch4+)."
   },
   {
    "id":"crew_moment_24",
    "character":"Lyra",
    "era":"Act IV (Ch. 28-39, pre-finale)",
    "line":"When this is done, we are having evenings again. Actual ones. With chairs.",
    "minChapter":28,
    "stateGate":"Pre-finale Act IV (Ch28-39): evenings still ahead, story not yet complete. Eligible Ch28-39 only."
   }
  ],
  "gatingRule":"Every crew moment carries minChapter + stateGate: a moment is eligible only when the current chapter is at least minChapter AND its stateGate holds (character phase, sky state, prop/continuity state, and any eligible chapter window named in the gate). Era is a display grouping only and never overrides minChapter/stateGate. All 24 moments follow continuity/sky/phase: Gerald named Ch22 (unnamed Ch21), Tower signal Ch12, apology draft/letter received Ch37, account settled Ch38, real stars Ch37, Vex slippers in person Ch29, last-shell pastry Ch34 (one shell remaining, pre-finale, collectible before Ch40 — not Ch40)."
 },
 "sovereignRanks":[
  {
   "shifts":0,
   "challengeShiftsCleared":0,
   "name":"Sovereign of the First Shift"
  },
  {
   "shifts":5,
   "challengeShiftsCleared":0,
   "name":"Keeper of the Warm Hour"
  },
  {
   "shifts":10,
   "challengeShiftsCleared":0,
   "name":"Warden of the Bakery Window"
  },
  {
   "shifts":20,
   "challengeShiftsCleared":0,
   "name":"Archivist, Second Chair"
  },
  {
   "shifts":35,
   "challengeShiftsCleared":0,
   "name":"Counter of Painted Stars"
  },
  {
   "shifts":50,
   "challengeShiftsCleared":0,
   "name":"Holder of the Circle"
  },
  {
   "shifts":75,
   "challengeShiftsCleared":6,
   "name":"Sovereign of the Settled Account"
  },
  {
   "shifts":100,
   "challengeShiftsCleared":0,
   "name":"The One Who Knocks Back"
  }
 ],
 "settings":{
  "muteAll":true,
  "musicSlider":true,
  "sfxSlider":true,
  "muteAllDimsSliders":true,
  "muteAllDisablesSliders":true,
  "muteAllRetainsSliderValues":true,
  "muteAllSliderBehavior":"Mute all dims and disables the Music and Effects sliders while it is on; their values are retained unchanged (never zeroed), and unmuting re-enables them at those same values.",
  "vibration":true,
  "quality":[
   "low",
   "balanced",
   "high"
  ],
  "qualityAffectsNumbers":false,
  "reducedMotion":true,
  "textScaling":true,
  "batterySaver":true,
  "leftHanded":true,
  "soundReliance":"none - every audio cue has visual equivalent",
  "qualityDefinition":"static image quality + glow/shadow richness only (Low = smaller plate/sprite decode + flat glow; High = full-resolution plates + full glow); never numbers/timers/rewards/story cues",
  "batterySaverDefinition":"dims the static background plate and slows timer polling/UI refresh; no background animation exists to slow",
  "reducedMotionDefinition":"removes tap floating-number rise and switch/fill transitions; timers/gauges/state swaps still read by label and number",
  "holdToTap":true,
  "dyslexiaFont":true,
  "panelAltText":true,
  "flashingLimiter":true,
  "timerFreeChallenge":true,
  "textScalingMaxPercent":200,
  "syncStatusIndicator":true,
  "accessibilityNote":"Settings rows: Hold to tap (80% rate, half combo, counts toward Supernova, Orbs still need a hand), Dyslexia font, Panel alt-text, Flashing limiter, Timer-free Challenge, Text scaling capped at 200%. See accessibility object for the binding definitions.",
  "textScalingOptionsPercent":[
   100,
   115,
   130,
   150,
   200
  ]
 },
 "playedBeats":[
  "ascension_reveal_on_press",
  "barnaby_visual_sync",
  "ch38_no_reward_preview",
  "blue_sky_live_background",
  "finale_knock_back_tap",
  "vex_arrival_build"
 ],
 "returnScreen":{
  "crewNote":true
 },
 "chapterReplay":{
  "cleanPanels":true
 },
 "saveSlots":[
  "First Shift",
  "Night Shift",
  "Sovereign Shift"
 ],
 "ux":{
  "lockedSilhouetteFill":true,
  "crewRosterFromChapter":29,
  "ascensionPreviewPlainLanguage":true,
  "comboDecayBarOnTarget":true,
  "dailyDropSenders":[
   "Marta",
   "Greenhouse",
   "Tower Four"
  ],
  "photoMode":true,
  "recapAfterDays":3,
  "tapTargetSizeSetting":true,
  "numberFormatSetting":[
   "suffix",
   "scientific"
  ],
  "confirmBeforeAscendDefault":true,
  "orbShapesColorblindSafe":true,
  "sessionReminderMinutes":90,
  "pinnedChrome":{
   "hud":"in the chrome root (#chromeRoot) OUTSIDE the scrolling screen, above the scroll region on every tab page; never sticky inside the scroll region, headings clip at the scroll edge below the chrome and never slide under the HUD",
   "missionCard":"pinned in the chrome root directly below the HUD on the Foundry tab, outside the scrolling screen (objective/progress/reward always visible)",
   "tabBar":"compact bar below the scroll region, always visible including in screenshots (52px tabs, 4px padding, 4px bottom gap; host bottom padding capped 12px, safe-area inset capped 20px - no excess empty padding below the tab buttons); the list/content region scrolls between the chrome root and the tab bar",
   "scrollRegion":"only the content/list region (.screen) scrolls; status+HUD live in #chromeRoot on every tab (pinned mission below the HUD on Foundry only) outside it and the tab bar sits below it, so chrome and tab bar never scroll away and nothing sticky/fixed sits inside the scroll region",
   "lockedTabToast":"Locked-tab toast: an overlay above the tab bar, never in flow - showing it never shrinks the scroll screen and never clips or covers the pinned mission (objective/progress/reward/story question stay fully visible at 320-430px wide x 600/932px tall x every text step, scrolled or not) or the tab bar; its height is capped to the space between the mission bottom and the tab bar and it scrolls internally at large text; aria-live polite (unhide empty, set the text next frame so screen readers announce it); auto-dismiss after 6s. Pinned chrome and the HUD carry an opaque backing - no transparent gap strip or side strip for scrolled content to ghost through.",
   "backing":"opaque: pinned chrome (HUD on every tab; mission below it on Foundry only) and the HUD carry a solid backing across the full phone width, including the HUD/mission gap and side strips, so scrolled content never ghosts through a transparent strip",
   "chromeOutsideScroll":"status+HUD are extracted into #chromeRoot on every tab (pinned mission below the HUD on Foundry only) outside the scrolling .screen; nothing sticky/fixed inside the scroll region; headings clip at the scroll edge below the chrome, never under the HUD (LAYOUTCHECK: chromeInScroll/hudInScroll/stickyInScroll/headingUnderChrome/tabbarH/tabBottomGap/tabMinH/modalBackdropCover/captionClip/textOverlap/textSpill/longestWordClip - chromeInScroll/hudInScroll false, stickyInScroll/headingUnderChrome 0, tabBottomGap <=24, tabMinH >=48, modalBackdropCover true/na, captionClip/textOverlap/textSpill/longestWordClip 0)",
   "compactTabBar":"52px tabs, 4px padding, tabBottomGap=4; --safe-bottom capped (host --bottom-padding capped 12px, safe-area capped 20px) so there is no huge empty padding below the tab buttons; tabs icon-only with no labels at any text step (nothing below 12.5px anywhere) text and stay single-line",
   "modalBackdrop":"unlock modal backdrop near-opaque 0.93 outside the modal scroll region, covering the whole phone including the tab bar at every text step/scroll position, plain backdrop, no page content behind it (no HUD/row text, no half-visible content); the modal scrolls internally at large text",
   "antiGlitchLayoutLaw":"Anti-glitch layout law (Tyler): the example is the spec for the builder, so a visual glitch in the example is a bug to fix/escalate, never a feature to copy. Status bar + HUD live in a chrome root on every tab, pinned mission below the HUD on Foundry only, OUTSIDE the scrolling screen - nothing sticky/fixed inside the scroll region, never sticky chrome overlapping content; headings clip at the scroll edge below the chrome, never slide under the HUD. The tab bar is compact (52px tabs, 4px padding, bottom gap 4px): host bottom padding capped at 12px and safe-area inset capped at 20px, so no huge empty padding below the tab buttons. The unlock modal backdrop is near-opaque (0.93), sits outside the modal scroll region, covering the whole phone including the tab bar at every text step/scroll position with plain backdrop, no page content behind it (no HUD/row text) - no half-visible content behind it - and the modal scrolls internally at large text. tabs icon-only with no labels at any text step (nothing below 12.5px anywhere). Builder instruction: do not reproduce sticky-overlap headings, excess bottom padding, or half-visible backdrop content in any build; if the example shows a layout glitch, treat it as a bug, fix it or escalate to Tyler, and never copy it as intended design. Verify with ?check=1 LAYOUTCHECK (chromeInScroll/hudInScroll/stickyInScroll/headingUnderChrome/tabbarH/tabBottomGap/tabMinH/modalBackdropCover/captionClip/textOverlap/textSpill/longestWordClip): chromeInScroll/hudInScroll false, stickyInScroll/headingUnderChrome 0, tabBottomGap <=24, tabMinH >=48, modalBackdropCover true/na, captionClip/textOverlap/textSpill/longestWordClip 0 on every page/width/text step. Text never spills into a neighbour: keeps/resets columns stack at narrow 200% text, chapter/row tags or actions drop below the name when space is tight, segment labels and pill tags wrap whole words inside their controls (segment buttons never shrink below their longest word, extra options reflow whole to a second row; longestWordClip measures the longest word), and thumb-strip captions wrap whole words only (caption column minimum grows with text scale; captionClip measures the longest word). Sprite tiles are seamless (tile backing matches the sprite card colour; tab/currency icons are rounded chips, never pasted squares). The Foundry speech bubble sits top-left, clear of the Barnaby crown and Echo-7, and the scene asset carries no baked bubble/text; the code wording is Tap Barnaby. Fast. Red zone, Boss - Echo-7 is pointing at the gauge. Archive Panel-1 crop keeps child Lyra whole. Delivered 430x932 page screenshots end at a clean boundary: no sliced card, button, pill, row or text line and no next-card/next-row sliver at the tab bar. Scroll-edge law: in real use at arbitrary heights and scroll positions a card/row cut by the scroll edge is the normal scroll affordance (more below), not a glitch and not a layout to reproduce; the clean whole-element boundary is required only for the delivered 430x932 page screenshots at their initial position, and a half-sliced element there is never a designed layout or feature to copy. Fever track law: at 115-200% text the Fever track takes its own full-width line at every width (label + hint share the next line), never a stub squeezed beside the label; ?check=1 feverTrack reports track width / Fever-row inner width and feverTrackMin the required minimum (0.95 at 115-200% text on Foundry, 0 at 100% text and on pages without a Fever row), so feverTrack >= feverTrackMin must hold. Builder check method: run ?check=1 under device emulation (CDP Emulation.setDeviceMetricsOverride or equivalent) at each target width/height/text step and assert viewportW equals the target width exactly before trusting any field; a naive --window-size launch can silently run at a wider minimum window width, so a clean result from it at 320/360px is a false clean and proves nothing. Tab law (Tyler final): distinct icon-only tab buttons, no labels at any text step; locked tab = greyed lock icon only, tap toast 'Unlocks at Chapter N'; nothing below 12.5px anywhere. Fever track visibility: the unfilled remainder stays visibly lighter than the Fever row with an outline, the final 85-100% segment is a hatched red zone, and a tick marks the 100% ignite threshold, so charge-to-ignite reads without colour alone. HUD icon+number policy: HUD readouts are icon + number by design (Sparks hero, then CPS/Gems/Shards/Combo/Overclock in one row) with no visible tiny labels, because the vertical-economy law reserves that height for content; every readout carries its full name in its accessibility name (sr-only text + title), so no meaning rides on the icon alone. Research branch selection is one control: the three folder cards (Kinetic/timing cycle, Automation/Echo-7, Catalyst/Vex) are the selector (aria-pressed, selected card marked in words), with no duplicate segmented control. Screenshot endings: every delivered 430x932 screenshot (and Foundry at 200% text) ends on a whole section/element with a breathing gap above the tab bar; a section heading or lead-in line never orphans at the bottom - it stays with its section below the boundary. ?check=1 rows reports the HUD readout rows and is 0 on pages without a HUD. No horizontal overflow ever: the phone frame must fit the viewport at every width - stage/builder-notes/sheet grids use minmax(0,1fr) columns (never content-sized, so a column can shrink below the phone max-width), phone width:min(100%,430px), overflow-x clipped; a max-width phone in a content-sized grid is prohibited because it can overflow and clip the HUD/mission/reactor on the right. ?check=1 LAYOUTCHECK also reports viewportW/docScrollW/phoneW/phoneLeft/phoneRight/phoneOverflowPx/stageOverflowPx/clippedRight (plus hOverflow): hOverflow false, phoneOverflowPx=0, stageOverflowPx=0, clippedRight=0 at every width (required at 320/360/390/430px). Tab check fields: tabOverflow/tabLabelMaxPx/tabFontPx/feverTrack/feverTrackMin (tabOverflow=0 at every width/text step; tabs icon-only, no labels; feverTrack >= feverTrackMin, feverTrackMin = 0.95 at 115-200% text on Foundry, 0 at 100% text and on pages without a Fever row) and screenH/chromeH/missionH/missionClip (missionClip must be 0: the pinned mission is never height-capped, internally scrolled or sliced - chrome grows to fit the whole card with objective/progress/reward/story question fully visible, and at 150/200% text mission/HUD/tab type and spacing shrink with viewport height and width instead, keeping screenH >= ~180px at 600px height and >= 300px at 932px, widths 320-430px).",
   "feverTrackLaw":"Fever track law: at 115-200% text the Fever track takes its own full-width line at every width (label + hint share the next line), never a stub squeezed beside the label; ?check=1 feverTrack reports track width / Fever-row inner width and feverTrackMin the required minimum (0.95 at 115-200% text on Foundry, 0 at 100% text and on pages without a Fever row), so feverTrack >= feverTrackMin must hold.",
   "builderCheckMethod":"Builder check method: run ?check=1 under device emulation (CDP Emulation.setDeviceMetricsOverride or equivalent) at each target width/height/text step and assert viewportW equals the target width exactly before trusting any field; a naive --window-size launch can silently run at a wider minimum window width, so a clean result from it at 320/360px is a false clean and proves nothing. Tab law (Tyler final): distinct icon-only tab buttons, no labels at any text step; locked tab = greyed lock icon only, tap toast 'Unlocks at Chapter N'; nothing below 12.5px anywhere. Fever track visibility: the unfilled remainder stays visibly lighter than the Fever row with an outline, the final 85-100% segment is a hatched red zone, and a tick marks the 100% ignite threshold, so charge-to-ignite reads without colour alone. HUD icon+number policy: HUD readouts are icon + number by design (Sparks hero, then CPS/Gems/Shards/Combo/Overclock in one row) with no visible tiny labels, because the vertical-economy law reserves that height for content; every readout carries its full name in its accessibility name (sr-only text + title), so no meaning rides on the icon alone. Research branch selection is one control: the three folder cards (Kinetic/timing cycle, Automation/Echo-7, Catalyst/Vex) are the selector (aria-pressed, selected card marked in words), with no duplicate segmented control. Screenshot endings: every delivered 430x932 screenshot (and Foundry at 200% text) ends on a whole section/element with a breathing gap above the tab bar; a section heading or lead-in line never orphans at the bottom - it stays with its section below the boundary. ?check=1 rows reports the HUD readout rows and is 0 on pages without a HUD.",
   "scrollEdgeLaw":"Scroll-edge law: in real use at arbitrary heights and scroll positions a card/row cut by the scroll edge is the normal scroll affordance (more below), not a glitch and not a layout to reproduce; the clean whole-element boundary is required only for the delivered 430x932 page screenshots at their initial position, and a half-sliced element there is never a designed layout or feature to copy.",
   "tabScalingException":"Tab law (Tyler final): distinct icon-only tab buttons, no labels at any text step; locked tab = greyed lock icon only, tap toast 'Unlocks at Chapter N'; nothing below 12.5px anywhere.",
   "feverTrackVisibility":"Fever track visibility: the unfilled remainder stays visibly lighter than the Fever row with an outline, the final 85-100% segment is a hatched red zone, and a tick marks the 100% ignite threshold, so charge-to-ignite reads without colour alone.",
   "hudIconNumberPolicy":"HUD icon+number policy: HUD readouts are icon + number by design (Sparks hero, then CPS/Gems/Shards/Combo/Overclock in one row) with no visible tiny labels, because the vertical-economy law reserves that height for content; every readout carries its full name in its accessibility name (sr-only text + title), so no meaning rides on the icon alone.",
   "researchBranchControl":"Research branch selection is one control: the three folder cards (Kinetic/timing cycle, Automation/Echo-7, Catalyst/Vex) are the selector (aria-pressed, selected card marked in words), with no duplicate segmented control.",
   "screenshotEndingLaw":"Screenshot endings: every delivered 430x932 screenshot (and Foundry at 200% text) ends on a whole section/element with a breathing gap above the tab bar; a section heading or lead-in line never orphans at the bottom - it stays with its section below the boundary."
  },
  "tabBar":{
   "tabsAlwaysVisible":5,
   "rule":"All five tabs (Foundry, Research, Ops, Ascend, Trophies) are always visible from the vertical slice on, including before they unlock. Research is locked before Chapter 3 and Ascend is locked before Chapter 17; a locked tab shows the greyed lock icon only (no name, no chapter text on the tab) and tapping it shows toast 'Unlocks at Chapter N' instead of navigating. Tapping a locked tab shows the cause in an aria-live overlay toast above the tab bar (never in flow, never shrinking the screen or covering the pinned mission/tab bar, capped height with internal scroll at large text, auto-dismiss 6s). The tab bar itself is compact (52px tabs, 4px padding/gap, host bottom padding capped 12px, safe-area capped 20px) with no excess empty padding below the labels.",
   "locked":[
    {
     "tab":"Research",
     "lockedBeforeChapter":3,
     "cause":"Kinetic Research branch opens in Chapter 3"
    },
    {
     "tab":"Ascend",
     "lockedBeforeChapter":17,
     "cause":"Ascend tab opens in Chapter 17 (Constellation preview Ch18, first Ascension Ch19)"
    }
   ]
  },
  "syncStatus":{
   "indicator":"HUD top row, opposite the settings gear; icon + text label, never colour alone",
   "states":[
    {
     "id":"guest_local",
     "label":"On this device",
     "meaning":"Guest play; save is local only, no account"
    },
    {
     "id":"synced",
     "label":"Synced",
     "meaning":"Cloud copy matches the local save"
    },
    {
     "id":"syncing",
     "label":"Syncing",
     "meaning":"Cloud sync in progress (every 45s of active play when enabled)"
    },
    {
     "id":"offline_pending",
     "label":"Offline - will sync",
     "meaning":"Changes saved locally, waiting for connection"
    },
    {
     "id":"conflict",
     "label":"Save conflict",
     "meaning":"Local and cloud saves differ; player picks from the last-write summary, never silent overwrite"
    },
    {
     "id":"error",
     "label":"Sync failed",
     "meaning":"Last sync failed; local save is safe and sync retries"
    }
   ]
  },
  "hudLargeText":"At large text scaling (up to the 200% cap; options 100/115/130/150/200%, same selected value on the title screen and in Settings) HUD readout items take flex-basis 30% and wrap 3+2 to two rows, values abbreviate on the compact suffix ladder rather than clipping or shrinking below the minimum font sizes; the Sparks hero number stays on its own row. HUD + mission card sit in the chrome root (#chromeRoot) outside the scrolling screen, so the mission offset never depends on a fixed pixel top and nothing sticky overlaps scrolled content. Settings segmented rows stack label above control at every scaled step (115%+) and at narrow widths (360/390px, incl. 100%) so no control overflows or overlaps its label; required across 360/390/430px x 12 pages x 5 steps with no h-overflow/clipped labels, touch >=48px, tabs icon-only, no labels. Hero numbers (Ascend/Offline) scale 40/46/52/56/64px across the five steps.",
  "missionCard":{
   "order":"primary objective first, alternative second and smaller",
   "rule":"Mission card shows the primary objective first with live progress and the reward preview; any earn/alternative path is shown second, smaller, also with live progress. Canonical-path rule: dialogue/panels depict the primary objective's canonical story state; an alternative completion is catch-up and the panels are the story record, not live state."
  },
  "dialogueHeadshots":{
   "speakingRolesOnly":[
    "lyra",
    "child-lyra",
    "echo-7",
    "echo-7-curled",
    "vex-cassette",
    "vex-cryo",
    "vex-in-person",
    "marta",
    "sister-tower-4",
    "sister-tower-4-smiling"
   ],
   "noAvatar":[
    "barnaby",
    "desk-cactus",
    "gerald",
    "council"
   ],
   "rule":"Avatar circles use headshot/<entity> only, square at circle exact size, face complete inside circle; Echo-7 face-first, antenna may leave frame. Non-speakers get no avatar."
  },
  "layoutAntiWonkLaw":"Every screen: one instance per element/character/heading/bar, duplicates never disagree; hard scene bounds, sprites never outside container or over text/buttons; document-flow layout, no absolute section overlapping following content; z-order background<scene art<chips<dialogue<HUD/nav<toast<modal; scene chips reserved corner slots <=40px tall/<=40% width, no primary button in scene, one staged tap target never covered; compact top chrome (Spark alone, one labelled readout row, small corner icons, safe-area top); bottom-nav scroll padding; badges/gates/objective wording reflect actual progress; no ellipsis truncation mid-name; no debug/placeholder text."
 },
 "optimization":{
  "tapBatching":true,
  "uiUpdateHz":10,
  "frameBudgetMs":16,
  "qualityAutoDetect":true,
  "assetPreload":{
   "files":12,
   "rule":"Loading screen preloads all 302 pixel PNGs with honest progress before first render; per-asset timeout + overall deadline/fallback, failures reported, never soft-lock. Implementation: src/aether-foundry-pixel-preload.tsx AssetGate."
  }
 },
 "trimmedSystems":[
  "velocityRamp",
  "timePulses",
  "crit"
 ],
 "overclock":{
  "multiplier":2.0,
  "stacking":false
 },
 "progressiveDisclosure":{
  "allCoreFeaturesByChapter":18,
  "tutorialAtIntroduction":true,
  "surgeOrbs":"Surge Orbs are available during Chapter 5 after the first Fever ignition and taught in Chapter 5; Chapter 6 (Catch 5 Surge Orbs) is the practice chapter. JSON activePlay.surgeOrbs."
 },
 "needleScale":"ascensions/14",
 "comboMilestones":[
  {
   "combo":25,
   "tapBonus":0.25
  },
  {
   "combo":40,
   "tapBonus":0.5
  },
  {
   "combo":55,
   "tapBonus":0.75
  },
  {
   "combo":65,
   "tapBonus":1.0
  }
 ],
 "activePlay":{
  "baseTapSparks":1,
  "baseTapNote":"Base tap = 1 Spark before Research/Relic/Core/global multipliers and CPS-to-tap synergy.",
  "combo":{
   "baseCap":25,
   "researchCap":65,
   "hardCap":65,
   "capNote":"Cap 25 base, +10/level from Hyper Momentum (cat_combo_max, 4 levels) to 65; Steady Hands boon may exceed to 75 during its run.",
   "decayIdleSeconds":1.6,
   "decayPerSecondAfterGrace":10,
   "decayNote":"Combo holds through 1.6s idle, then decays 10 combo/second to 0.",
   "multiplierFormula":"comboMultiplier = 1 + 1.40 * min(combo, comboCap) / comboCap",
   "multiplierMax":2.4,
   "milestonesNote":"Combo-milestone tap bonuses (comboMilestones 25/40/55/65 -> +25/+50/+75/+100%) are separate from the combo multiplier. Milestone Research adds percentage points (pp) additively to the milestone bonus — never a multiplier on it.",
   "milestoneResearchFormula":"milestoneBonusFraction = baseMilestoneBonus + milestoneBonusPp/100, where baseMilestoneBonus is the highest comboMilestones tapBonus reached (0 / 0.25 / 0.50 / 0.75 / 1.00 at combo 25/40/55/65) and milestoneBonusPp = 7*kin_tempoLevel + 100*kin_aftershockLevel + 256*kin_quantum_tempoLevel (Quantum Tempo = +6pp tempo + +250pp echo per level). All Research terms are percentage points added to the bonus; there is no milestone multiplier and no 4x base. Tap output multiplies by (1 + milestoneBonusFraction) as its own factor, separate from comboMultiplier.",
   "milestoneResearchSources":[
    {
     "id":"kin_tempo",
     "bonusPpPerLevel":7,
     "maxLevel":5
    },
    {
     "id":"kin_aftershock",
     "bonusPpPerLevel":100,
     "maxLevel":4
    },
    {
     "id":"kin_quantum_tempo",
     "bonusPpPerLevel":256,
     "maxLevel":4,
     "note":"+6pp tempo and +250pp echo per level, summed as 256pp/level."
    }
   ]
  },
  "fever":{
   "gaugeMaxPct":100,
   "chargePerTapPctPoints":2.5,
   "durationBaseSeconds":9,
   "durationMaxSeconds":34,
   "multiplierBase":2.0,
   "note":"Taps charge +2.5 percentage points each; at 100% Fever ignites 9s base (bonuses up to 34s cap) at 2.0x base, scaling with Research/Constellation/Relics/Core Fever bonuses."
  },
  "surgeOrbs":{
   "unlockChapter":5,
   "spawnIntervalSeconds":[
    28,
    48
   ],
   "spawnNote":"One Orb spawns every 28-48s (uniform random) during active play once available (during Chapter 5 after the first Fever ignition, then every later chapter).",
   "lifetimeSeconds":10,
   "gemChanceBasePct":8,
   "burstCpsSeconds":45,
   "feverChargePctPoints":20,
   "note":"Catching an Orb pays a 45s-of-CPS Spark burst, +20 percentage points of Fever gauge, and 8% base Prism Gem chance (higher with Catalyst Research).",
   "availableDuringChapter":5,
   "availabilityGate":"Surge Orbs spawn during Chapter 5 after the first Fever ignition (currentChapter == 5 AND feversTriggered >= 1), and in every later chapter (currentChapter >= 6, so an earn-alternative Chapter 5 completion without a Fever can never soft-lock the Chapter 6 catch-5 practice). No Orbs before Chapter 5, and none in Chapter 5 before the first Fever ignition.",
   "taughtChapter":5,
   "teachingPrompt":"Taught in Chapter 5 at the first Fever ignition: Lyra's in-world prompt names the glowing Surge Orb, tells the player to tap/catch it before it fades, and states the payout (Sparks, sometimes a Prism Gem); Chapter 5 dialogue repeats the lesson.",
   "practice":{
    "chapter":6,
    "objective":"Catch 5 Surge Orbs.",
    "metric":"surgeOrbsCaughtSinceChapterStart",
    "target":5,
    "note":"Chapter 6 is the catch-5 practice for the Orbs taught in Chapter 5."
   }
  },
  "supernova":{
   "intervalRule":"deepest/min interval wins",
   "intervalNote":"Interval = the smallest every-N-taps among owned Supernova nodes (kin_supernova 25, kin_omega_core 15, kin_cosmic_tap 10). Buying a shallower node later never increases the interval: no regress. The tap counter is not reset by a purchase; if it already meets the new interval, the next tap bursts.",
   "burstRule":"levels increase burst; deepest base wins, no regress",
   "burstNote":"Burst base seconds = max over owned nodes of their level-scaled base: kin_supernova 6s +2s per extra level (6/8/10), kin_cosmic_tap 15s +5s per extra level (15/20/25); kin_omega_core adds no base seconds but multiplies burst power by (1 + 0.75 * level). Burst = burstBaseSeconds * omegaMultiplier seconds of CPS. A shallower node bought later can never lower the burst: no regress.",
   "nodes":[
    {
     "id":"kin_supernova",
     "everyNTaps":25,
     "burstBaseSecondsLevel1":6,
     "burstSecondsPerExtraLevel":2,
     "maxLevel":3,
     "burstBaseSecondsByLevel":[
      6,
      8,
      10
     ]
    },
    {
     "id":"kin_omega_core",
     "everyNTaps":15,
     "burstMultiplierPerLevel":0.75,
     "maxLevel":2,
     "burstMultiplierByLevel":[
      1.75,
      2.5
     ]
    },
    {
     "id":"kin_cosmic_tap",
     "everyNTaps":10,
     "burstBaseSecondsLevel1":15,
     "burstSecondsPerExtraLevel":5,
     "maxLevel":3,
     "burstBaseSecondsByLevel":[
      15,
      20,
      25
     ]
    }
   ],
   "countsHoldToTap":true
  },
  "purchaseCostRounding":{
   "rule":"ceil",
   "note":"Every Spark purchase cost is rounded UP to a whole Spark: cost = ceil(baseCost * growth^owned * discounts). Bulk buys (10x/MAX) sum the individually ceiled per-unit costs. Constellation Shard costs keep per-level round() and Relic Gem costs keep per-level ceiling."
  }
 }
}
```

<!-- END game-data PART 4 BODY -->
