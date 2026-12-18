# Aether Foundry — game-data part 1 of 4

Current spec only: detailed pixel art (Tyler-approved Dec 17, 2026), Barnaby prop law, 302 PNGs, numbers dataVersion 47 (1,841 mission Gems / 32 Shards). Store this part; do not build, summarize, or rewrite anything until the build prompt. Reassembly: strip this header and the BEGIN/END markers, then concatenate parts 1-4 in order to recover the complete game-data exactly (306760 characters). Token rule: short replies; stop at a safe checkpoint and report done vs remaining if running low.

<!-- BEGIN game-data PART 1 BODY -->
# Aether Foundry — File 2 of 2: Game Data JSON (dataVersion 47) + build instructions

**Send this file SECOND**, after File 1 (`aether-foundry-1-of-2-bible.md`: story, style, mechanics, UI/anti-glitch law, sprite index tables). Current spec only. This file is the exact-numbers source: 40 chapters, 1,841 mission Gems / 32 Shards, secondary 539 Gems, achievements 38/461, Constellation max 672 Shards, 302 detailed pixel-art PNGs in public/ (49 finished panels + 253 sprites/plates; 8 dialogue headshots for speaking roles only; no SVG) indexed by docs/pixel-manifest.json, preloaded (302 files) by src/aether-foundry-pixel-preload.tsx. Extract the JSON block below verbatim as the game data; do not retype numbers. Build Chapters 1–10 first (60–90 min slice, Ch.4 median <=15 min, zero soft-locks/double rewards/offline unlocks). Precedence and ask-Tyler rule as in File 1. Tyler's Dec 17 Barnaby prop law is in `meta.laws` and applied to every story string: Barnaby is the fixed reactor prop in its one reactor-hall spot, pronoun it, never a character or anywhere else.

---

```json
{
 "meta":{
  "game":"Aether Foundry",
  "dataVersion":47,
  "generatedFrom":"aether-foundry-complete-story-style-mechanics.md",
  "laws":[
   "story-first unlocks: game aligns to story, never reverse",
   "offline cap 5m base, 60m hard max",
   "offline earnings never unlock chapters or advance missions",
   "missions sequential, objective/progress/reward always visible",
   "KISS static presentation: no animated scenes/parallax/character/idle animation; tap floating-number rise (the floating number rises and fades), progress fill, switch transitions, instant press (button press state), Fever/Orb timers, Barnaby pulse-ring indicator state, sky plate swap, reduced motion only",
   "icon policy: 302 pixel PNGs + shared category icons/text-stamp rows; no per-entity icon set",
   "Barnaby prop law (Tyler Dec 17): Barnaby is not a character; it is the fixed main reactor prop in its one reactor-hall / Foundry tap spot, pronoun it/its always, never he/him, never anywhere else, never a speaker/avatar/cast member, nobody talks with it (people talk about it as a named machine); painted smile + BARNABY nameplate (MANAGEMENT line Ch4+) are decoration only, no hats/crowns/nightcaps; knock/rhythm = governor timing cycle (signal travels, unit stays), never heartbeat/alive/voice; never moved, carried, plugged in, cradled, sacrificed or used up; stage upgrades are in-place refits; Ch4 title 'Barnaby, Management' is the nameplate joke only"
  ],
  "package":{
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
  "predicateSchema":"triggerPredicate is the ONLY predicate field (no duplicate 'predicate'). Declared forms: (1) {always:true} - satisfied immediately (Chapter 1 only); (2) {anyOf:[path,...]} - any one path satisfies; a path is either a metric leaf or {allOf:[leaf,...]} where every leaf must hold. Metric leaf: {metric,op,value[,generatorId][,contractId][,offlineCounts]}. generatorId leaf example: {metric:'generatorsOwned',op:'>=',value:10,generatorId:'pulse_core'}. contractId leaf example (Chapter 2): {metric:'contractCompletions:con_taps',op:'>=',value:1,contractId:'con_taps'} - metric is 'contractCompletions:<contractId>' and contractId names the Contract. Boolean leaf: {metric:'ascensionAfterChapterStart',op:'==',value:true}. The Ascension-count metric is 'ascensionsCompleted' everywhere (prestigeCount in formulas = ascensionsCompleted before the Ascension being calculated). Chapters 19/35/36/38/39 use anyOf:[{allOf:[{metric:'ascensionsCompleted',op:'>=',value:N},{metric:'ascensionAfterChapterStart',op:'==',value:true}]}] so pre-chapter Ascensions never cascade-complete them. Chapters 21/23/25/27/29/31/33 Ascension-count paths are cumulative lifetime totals: already-satisfied at chapter start is intentional catch-up, declared in each chapter ascensionCatchUp field and ascension.cascadeRule."
 },
 "chapters":[
  {
   "chapter":1,
   "id":"ch_1_ignition",
   "title":"Waking the Iron Boiler",
   "act":1,
   "trigger":"Start of shift",
   "unlocks":"Pulse Core generator, starter Contracts (*Hands-On Warmup*, *Workshop Tune-Up*).",
   "mission":"Tap the boiler until you can buy your first Pulse Core.",
   "reward":{
    "text":"5 min of CPS in Sparks + 2 Gems.",
    "cpsMinutes":5,
    "flatSparks":0,
    "gems":2,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"The knock wakes the boiler, so Pulse Cores can be built; the Contracts board lights because the valley notices.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Three hundred years of ash, one locked spire, and me with a crowbar. If this boiler wakes up, the whole valley gets its sky back."
    },
    {
     "speaker":"Echo-7",
     "line":"Diagnostic complete: battery at 0.0%, cobweb load at 400%, warranty expired three centuries ago. Recommendation: gently panic."
    },
    {
     "speaker":"Lyra",
     "line":"Nope. Ancient engineering, Echo. When a machine won't listen, you knock.” *(She taps the boiler. A single Spark pops out.)*"
    },
    {
     "speaker":"Echo-7",
     "line":"That is forbidden percussive— wait. It made a Spark. And… Boss? Something inside just tapped back. Twice."
    }
   ],
   "storyboard":"**Panel 1** — Extreme wide: Lyra tiny before the Scrap Iron Boiler, crowbar raised like a conductor, twenty-shell spiral mural half-hidden behind crates. **Panel 2** — Echo-7 foreground, clipboard twice his size, red 0.0% battery reflected in his eye; Lyra winding up behind him. **Panel 3** — Action: crowbar connects, one golden Spark pops with a *TING* starburst; this Spark shape becomes the currency icon. **Panel 4** — Both freeze as two pulse-rings ripple across the boiler hull, matching the opening's knock. **Unlock card:** Spark icon over the boiler — *Tap the Core. Build Pulse Cores.*",
   "hook":"Whatever is in there knows the rhythm. Build it some company.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "always":true
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":2,
   "id":"ch_2_bakery_window",
   "title":"The Bakery Window",
   "act":1,
   "trigger":"Complete *Hands-On Warmup* (300 taps) or earn 250 Sparks",
   "unlocks":"The valley window in the Foundry background; first Contract payout scene.",
   "mission":"Complete the Hands-On Warmup Contract (300 taps).",
   "reward":{
    "text":"10 min of CPS + 500 Sparks + 3 Gems + 10m Overclock.",
    "cpsMinutes":10,
    "flatSparks":500,
    "gems":3,
    "overclockMinutes":10,
    "astralShards":0
   },
   "storyCause":"Marta's bakery lights at dawn, so Contract payouts and the valley window exist — the valley is paying for power again.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Contract complete! Payment received: Prism Gems, Overclock time, and one (1) extremely emotional thank-you note. It is from a bakery."
    },
    {
     "speaker":"Lyra",
     "line":"Read it. Read it out loud. I want to hear what 300 years of waiting sounds like."
    },
    {
     "speaker":"Echo-7",
     "line":"‘Dear Spire: our ovens lit at dawn for the first time since my grandmother was small. The bread rose. So did we. — Marta, Valley Bakery.’ Boss, I am leaking coolant from my eye. This is a malfunction."
    },
    {
     "speaker":"Lyra",
     "line":"That's not coolant, Echo. That's the whole job. Ten Pulse Cores, then we go find out who else is still down there waiting."
    }
   ],
   "storyboard":"**Panel 1** — Contracts board close-up: *HANDS-ON WARMUP* stamped complete, Gems and an Overclock clock popping out like toast. **Panel 2** — Echo-7 holds Marta's note at arm's length, eye huge; Lyra leans in, crowbar forgotten. **Panel 3** — Through the Foundry's high window, one bakery window glows amber in the ash; a tiny figure waves. **Panel 4** — Lyra waves back with the crowbar; below, the Pulse Core row pulses in sequence, timed to a knock travelling up through the floor from the reactor hall. **Unlock card:** Bakery window — *The valley can see you now.*",
   "hook":"Marta's note has a postscript: “The greenhouse says hi. The tower says nothing. It never does.”",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"contractCompletions:con_taps",
      "op":">=",
      "value":1,
      "contractId":"con_taps"
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":250,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":3,
   "id":"ch_2_pulses",
   "title":"First Heartbeat",
   "act":1,
   "trigger":"Own 10 Pulse Cores or earn 500 Sparks",
   "unlocks":"Prism Turbine, Reactor Cores #2–3, Kinetic Research branch.",
   "mission":"Own 10 Pulse Cores.",
   "reward":{
    "text":"10 min of CPS + 750 Sparks + 4 Gems.",
    "cpsMinutes":10,
    "flatSparks":750,
    "gems":4,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"The reactor's timing cycle vibrates through the manifold and rattles the turbine hatch open, so Prism Turbines, Core shells #2–3, and Kinetic Research (studying its cycle) unlock.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Clunk-chug, clunk-chug! Ten Pulse Cores, and the gauge is moving. Also, the reactor in the hall cycles a half-beat off the row, in perfect time to… something I cannot hear."
    },
    {
     "speaker":"Lyra",
     "line":"That's Barnaby. Painted the smile on the housing myself, bolted the nameplate under it. It isn't broken, it's syncopated. There's a difference."
    },
    {
     "speaker":"Echo-7",
     "line":"Its cycle just rattled three centuries of pigeon nests off the manifold — and uncovered a sealed turbine hatch. It is glowing. Lime."
    },
    {
     "speaker":"Lyra",
     "line":"Kinetic Research, Prism Turbines, new Core shells… and a nameplate that says Barnaby. Crews name the machine everything is timed by."
    }
   ],
   "storyboard":"**Panel 1** — The reactor hall: the fixed reactor in its one spot, timing rings trailing from its housing, *CLUNK-CHUG* lettering; through the arch, ten Pulse Cores pulse in sequence to its cycle. **Panel 2** — Lyra paints the crooked smile on the housing, tongue out in concentration; hand-lettered *BARNABY* nameplate bolted beneath it. Decoration only. **Panel 3** — Pigeon-nest avalanche reveals the sealed hatch glowing lime at its seams. **Panel 4** — Blueprint silhouettes of Copper Coil Vat and Hazard Drum Core pinned beside a lightning-bolt Kinetic Research folder, Prism Turbine blueprint peeking behind. **Unlock card:** Kinetic bolt, Prism Turbine, Cores #2–3.",
   "hook":"The hatch is warm. Something behind it is humming.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":10,
      "generatorId":"pulse_core"
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":500,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":4,
   "id":"ch_4_barnaby_management",
   "title":"Barnaby, Management",
   "act":1,
   "trigger":"Own 25 Pulse Cores or earn 1,500 Sparks",
   "unlocks":"Generator milestone celebration (×1.25 CPS at 10/25/50/100… owned).",
   "mission":"Own 25 Pulse Cores.",
   "reward":{
    "text":"15 min of CPS + 4 Gems + 10m Overclock.",
    "cpsMinutes":15,
    "flatSparks":0,
    "gems":4,
    "overclockMinutes":10,
    "astralShards":0
   },
   "storyCause":"Lyra paints a joking MANAGEMENT line under Barnaby's nameplate while the row syncs to the reactor's timing cycle, so generator milestones exist — small machines multiply when they keep time together.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Twenty-five Pulse Cores owned! Milestone reached: the whole tier's output just multiplied. Also, the nameplate now reads MANAGEMENT. I did not authorise a promotion."
    },
    {
     "speaker":"Lyra",
     "line":"I painted it under the nameplate. Look at the row. Twenty-five cores, all pulsing on the reactor's cycle — it isn't the weakest machine here, Echo. It's the metronome."
    },
    {
     "speaker":"Echo-7",
     "line":"Logging a formal objection to taking orders from a nameplate. …Logging a second note: production is up, morale is up, and the lettering is, objectively, neat."
    },
    {
     "speaker":"Lyra",
     "line":"Milestones at fifty, a hundred, a hundred and fifty — every tier, every machine. Remember that, crew. In this foundry, nobody's too small to multiply."
    }
   ],
   "storyboard":"**Panel 1** — Twenty-five Pulse Cores pulsing in sequence; a ×1.25 milestone banner unfurls over them. **Panel 2** — In the reactor hall, the fixed reactor under its BARNABY — MANAGEMENT nameplate, painted smile crooked; Echo-7 salutes the plate, then catches himself. **Panel 3** — Insert: milestone ladder 10–25–50–100–1000 drawn on the workshop wall in Lyra's handwriting. **Panel 4** — The whole row pulses on the reactor's timing cycle; through the window, the bakery light answers with one blink. **Unlock card:** Milestone banner — *Every 10/25/50/100… multiplies the tier.*",
   "hook":"The copper hatch from Chapter 3 is warm again. Something behind it is humming on the reactor's timing cycle.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":25,
      "generatorId":"pulse_core"
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":1500,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":5,
   "id":"ch_3_copper",
   "title":"Copper & Overcharge",
   "act":1,
   "trigger":"Buy Core #2 and trigger Fever once, or earn 3,000 Sparks",
   "unlocks":"Surge Orbs (available during Chapter 5 after the first Fever ignition, taught in Chapter 5), Gem Vault, Orb & Fever Contracts.",
   "mission":"Buy Core #2 (Copper Coil Vat) and trigger Overcharge Fever once.",
   "reward":{
    "text":"15 min of CPS + 5 Gems.",
    "cpsMinutes":15,
    "flatSparks":0,
    "gems":5,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"The copper coils overheat: the first Fever ignition in Chapter 5 shakes Surge Orbs loose and teaches catching them, and completing the chapter opens the Gem Vault and Orb/Fever Contracts as the Orbs drift toward the Vault.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Copper coils are live. Smells like hot metal and ozone. That's… actually a good sign."
    },
    {
     "speaker":"Echo-7",
     "line":"Overcharge Fever. Tap fast enough and the gauge enters the red zone you have labeled, and I quote, ‘the red zone.’"
    },
    {
     "speaker":"Lyra",
     "line":"And those glowing Surge Orbs the first Fever shook loose? Catch one — tap it before it fades — and it pays out in Sparks, sometimes a Prism Gem. Look, they're all drifting toward that Vault. Five of those and that door has to open."
    },
    {
     "speaker":"Echo-7",
     "line":"The Gem Vault just unlocked itself. Also, the Contracts board lit up. First job was posted 300 years ago: ‘Deliver power. Payment on arrival.’"
    }
   ],
   "storyboard":"**Panel 1** — Copper Coil Vat gleaming, steam curling into tiny lightning; Lyra inhaling happily, Echo-7 holding a warning sign at arm's length. **Panel 2** — Insert: Fever gauge needle climbing into the hand-labeled *RED ZONE* red zone. **Panel 3** — Surge Orbs drift like fireflies, all veering one direction; one caught orb shows a Prism Gem inside. **Panel 4** — Wide: orbs stream toward the Relic Vault door as its locks rotate open; Contracts board flickers on beside it. **Unlock card:** Surge Orb, Vault door, Contracts board.",
   "hook":"Someone ordered this power three centuries ago. Who never got it?",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "allOf":[
       {
        "metric":"reactorCoresOwned",
        "op":">=",
        "value":2
       },
       {
        "metric":"feversTriggeredSinceChapterStart",
        "op":">=",
        "value":1
       }
      ]
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":3000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":6,
   "id":"ch_6_vault_door",
   "title":"The Vault Door",
   "act":1,
   "trigger":"Catch 5 Surge Orbs or earn 6,000 Sparks",
   "unlocks":"Relic shelf in the Gem Vault; Prism Lens and Harmonic Coil highlighted.",
   "mission":"Catch 5 Surge Orbs.",
   "reward":{
    "text":"15 min of CPS + 6 Gems.",
    "cpsMinutes":15,
    "flatSparks":0,
    "gems":6,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"Catching five Surge Orbs — the Chapter 6 catch-5 practice after Chapter 5 taught Orbs — opens the Vault shelf, so Relics exist: Vex stored permanent upgrades there for whoever restarted the Spire.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Five Orbs caught! Straight into the Vault — and the Vault just… opened a shelf. Nine empty slots, Echo. Nine."
    },
    {
     "speaker":"Echo-7",
     "line":"Prism Lens. Harmonic Coil. Surge Amplifier. These are Relics, Boss — permanent upgrades bought with Prism Gems. They survive everything. Even Ascension. Even you."
    },
    {
     "speaker":"Lyra",
     "line":"Nine slots and the last one is labeled in Vex's handwriting: ‘Core Sovereign — do not touch until you're ready to be interesting.’ I hate how well he knows me."
    },
    {
     "speaker":"Echo-7",
     "line":"New rule for the manual: Gems don't reset. Spend them like it matters, because it does. Spend them like it."
    }
   ],
   "storyboard":"**Panel 1** — Lyra catches a Surge Orb two-handed like a firefly; Sparks and a Prism Gem burst out. **Panel 2** — The Vault door rotates open; nine Relic slots in a spiral, two glowing, seven silhouetted. **Panel 3** — Insert: the last slot's handwritten label, *CORE SOVEREIGN*, in purple ink. **Panel 4** — Echo-7 writes in his manual while Lyra holds the Gem up to the light; it refracts a tiny rainbow onto the Relic shelf. **Unlock card:** Relic shelf — *9 permanent Relics. Gems don't reset.*",
   "hook":"One Relic slot is already warm, as if something was stored in it recently. Three hundred years recently.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"surgeOrbsCaughtSinceChapterStart",
      "op":">=",
      "value":5
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":6000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":7,
   "id":"ch_2_prism",
   "title":"Lime Light in the Vent",
   "act":1,
   "trigger":"Own 3 Prism Turbines or earn 10K Sparks",
   "unlocks":"Flux Loom, Reactor Cores #4–5, Automation Research branch.",
   "mission":"Own 3 Prism Turbines.",
   "reward":{
    "text":"20 min of CPS + 7 Gems + 15m Overclock.",
    "cpsMinutes":20,
    "flatSparks":0,
    "gems":7,
    "overclockMinutes":15,
    "astralShards":0
   },
   "storyCause":"The lime hatch opens and Vex's note warns them, so Flux Looms, Core shells #4–5, and Automation Research (Echo-7's branch) unlock.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Prism Turbines online. One question: we are underground, under an ash sky. Why are the crystals glowing neon lime?"
    },
    {
     "speaker":"Lyra",
     "line":"There's a note inside the hatch. ‘DO NOT LICK THE LIME GLOW. — VEX.’ …There's a second line, in fresher ink: ‘Seriously. It hums back.’"
    },
    {
     "speaker":"Echo-7",
     "line":"Who writes ‘do not lick’ unless somebody already tried?! Also, Automation Research is open — the Spire can keep working while you're away, starting with a five-minute Offline Timer."
    },
    {
     "speaker":"Lyra",
     "line":"Flux Loom, new Cores, machines that work while I nap… and a 300-year-old note that knew exactly what I'd do. A 300-year-old note that predicted me exactly. Noted. Moving on."
    }
   ],
   "storyboard":"**Panel 1** — Prism Turbine spinning, crystals lime against indigo; Echo-7 tilts his whole body, question mark in his eye. **Panel 2** — Insert: the sticky note, readable, second line in fresher ink; Echo-7 extends a tiny *NO* sign between Lyra's face and the crystals. **Panel 3** — Blueprint panel: Automation folder with clock icon, Offline Timer hourglass filling from 5 minutes toward 1 hour, Flux Loom and Core #4–5 silhouettes behind. **Panel 4** — Lyra and Echo-7 listen, heads tilted the same way, musical notes rising from the turbine in the opening's rhythm. **Unlock card:** Automation clock, Flux Loom, Cores #4–5.",
   "hook":"The turbine is humming a tune. The Flux Loom can almost tune it in.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":3,
      "generatorId":"prism_turbine"
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":10000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":8,
   "id":"ch_8_do_not_lick",
   "title":"Do Not Lick",
   "act":1,
   "trigger":"Own 10 Prism Turbines or earn 25K Sparks",
   "unlocks":"Offline Timer banner in the Research tab; Automation branch spotlight.",
   "mission":"Own 10 Prism Turbines.",
   "reward":{
    "text":"20 min of CPS + 8 Gems.",
    "cpsMinutes":20,
    "flatSparks":0,
    "gems":8,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"Echo-7 formalizes the night watch, so the Offline Timer exists — the crew keeps the Spire warm while the player is away.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Ten Prism Turbines spinning, lime glow at 400% of safe, and I have counted eleven sticky notes. All in the same handwriting. All saying some version of ‘do not lick.’"
    },
    {
     "speaker":"Lyra",
     "line":"Eleven notes, Echo. Nobody writes eleven notes unless somebody licked it eleven times. Vex is either warning us or confessing."
    },
    {
     "speaker":"Echo-7",
     "line":"Automation Research is paying off regardless: the Offline Timer keeps the Spire earning while you're away — five minutes now, up to a full hour with upgrades. The crew keeps it warm, then rests. Even machines get a bedtime."
    },
    {
     "speaker":"Lyra",
     "line":"Good. Because the Flux Loom blueprint just started glowing, and I want to be awake for whatever it tunes into."
    }
   ],
   "storyboard":"**Panel 1** — Ten Prism Turbines spinning lime crystals; sticky notes plastered on every surface, all reading *DO NOT LICK*. **Panel 2** — Lyra counts notes on her fingers; Echo-7 holds up a twelfth note he just found on his own back. **Panel 3** — Blueprint panel: Offline Timer hourglass, 5m filling toward 1h, tiny sleeping machines tucked under a blanket of Sparks. **Panel 4** — The Flux Loom blueprint glows at the edge of frame; musical notes drift from the turbines in time with the reactor's cycle. **Unlock card:** Offline Timer — *Your crew keeps the Spire warm for up to an hour.*",
   "hook":"The twelfth note is in fresher ink than the others. It says: “She's going to lick it, isn't she.”",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":10,
      "generatorId":"prism_turbine"
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":25000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":9,
   "id":"ch_3_loom",
   "title":"Voices in the Copper",
   "act":1,
   "trigger":"Own 1 Flux Loom or earn 75K Sparks",
   "unlocks":"Chrono Dynamo, Drone Expeditions, Catalyst Research branch.",
   "mission":"Build 1 Flux Loom.",
   "reward":{
    "text":"30 min of CPS + 10 Gems + 15m Overclock.",
    "cpsMinutes":30,
    "flatSparks":0,
    "gems":10,
    "overclockMinutes":15,
    "astralShards":0
   },
   "storyCause":"The Flux Loom tunes into Vex's cassette, so Chrono Dynamos, Drone Expeditions (his drawn routes), and Catalyst Research unlock.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Echo, our Flux Loom just tuned into an old intercom channel. Someone left a recording."
    },
    {
     "speaker":"Vex (Tape #01)",
     "line":"Ksssh — testing. Hello, future trespasser. Archivist Vex here. If the ash is still covering the sky, then I owe you an apology and an explanation. In that order. Eventually."
    },
    {
     "speaker":"Echo-7",
     "line":"This cassette holds the blueprints for all twenty Reactor Cores! And it just unlocked Catalyst Research and Drone Expeditions. The last blueprint is redacted. Title only: ‘Celestial Crown.’"
    },
    {
     "speaker":"Vex (Tape #01)",
     "line":"Build them in order, engineer. They're not just shells, they're keys. And whatever knocks from inside the last one… don't answer until it learns manners."
    }
   ],
   "storyboard":"**Panel 1** — Flux Loom weaving light-threads; one thread snags a cassette icon into frame as Lyra and Echo-7 lean toward the speaker. **Panel 2** — Cassette fills the panel, purple waveform speaking, twenty-shell spiral faint behind it. **Panel 3** — Blueprint unrolls: twenty Core silhouettes in a spiral, the last redacted black except *CELESTIAL CROWN*; Catalyst folder and expedition map pin the corners. **Panel 4** — Cassette waveform small, almost a whisper; Chrono Dynamo silhouette ticks once in the dark; A timing lamp by the speaker pulses with the waveform, fed from the reactor hall. **Unlock card:** Catalyst folder, expedition drone, Chrono Dynamo.",
   "hook":"Twenty keys. One redacted crown. And Vex apologized before he introduced himself.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":1,
      "generatorId":"flux_loom"
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":75000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":10,
   "id":"ch_10_postcards",
   "title":"Postcards From Nowhere",
   "act":2,
   "trigger":"Complete 3 Drone Expeditions or earn 200K Sparks",
   "unlocks":"Expedition log in the Ops tab; Valley Scout Run route map. Valley Board (3 rotating daily jobs, pick any 2) opens in the Ops tab.",
   "mission":"Complete 3 Drone Expeditions.",
   "reward":{
    "text":"30 min of CPS + 10 Gems.",
    "cpsMinutes":30,
    "flatSparks":0,
    "gems":10,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"Expedition drones return with postcards, so the Expedition log exists — the valley is answering.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Expedition drone returning! Three routes complete: Sparks, Gems, and — Boss, it brought back a postcard. Drones do not carry postcards. I checked the manual. Twice."
    },
    {
     "speaker":"Lyra",
     "line":"‘Greetings from the Canyon Mine. The rocks hum. Send a bigger drone.’ No signature. Just a drawing of a tower with a grumpy face."
    },
    {
     "speaker":"Echo-7",
     "line":"The route map just unsealed: Canyon Mine, High-Sky Starfall, Nebula Skimmer, Deep Void Relay, Celestial Crown Run. Six routes, three minutes to sixteen hours. Somebody planned our whole sky, Boss."
    },
    {
     "speaker":"Lyra",
     "line":"Then we fly every route he drew. And Echo — start a log. Every postcard, every signal, every grumpy tower. If the valley's talking, we're writing it down."
    }
   ],
   "storyboard":"**Panel 1** — The expedition drone lands with a postcard taped to its hull; Echo-7 inspects it with a magnifying lens. **Panel 2** — Insert: the postcard — canyon, humming rocks, and a small grumpy tower drawn in purple ink. **Panel 3** — Route map unrolls: six expedition routes spiraling from the Spire to the stars, timers marked 3m to 16h. **Panel 4** — Lyra pins the postcard above the Contracts board; Timing rings ripple along the grid toward the canyon, fed from the reactor hall. **Unlock card:** Expedition log — *6 routes. The valley is talking.*",
   "hook":"The postcard's stamp is a Sister Tower. The postmark is dated next week.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"expeditionsCompletedSinceChapterStart",
      "op":">=",
      "value":3
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":200000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count. Expedition timers may finish offline, but expeditionsCompletedSinceChapterStart increments only when the player claims a finished expedition in person during active play — three unclaimed returns do not complete Chapter 10 until claimed."
  },
  {
   "chapter":11,
   "id":"ch_6_steel_cores",
   "title":"Pipes, Drums & Fans",
   "act":2,
   "trigger":"Own 4 Reactor Cores or earn 400K Sparks",
   "unlocks":"Reactor Cores #6–8, Kinetic Fist Relic, endgame Contracts.",
   "mission":"Own 4 Reactor Cores.",
   "reward":{
    "text":"30 min of CPS + 12 Gems + 20m Overclock.",
    "cpsMinutes":30,
    "flatSparks":0,
    "gems":12,
    "overclockMinutes":20,
    "astralShards":0
   },
   "storyCause":"Hazard drums and fans prove the shells stack, so Core shells #6–8, the Kinetic Fist Relic, and endgame Contracts unlock.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Hazard drums, chunky pipes, twin blower fans! We look less like a scrap heap and more like a foundry."
    },
    {
     "speaker":"Echo-7",
     "line":"My chassis is vibrating at 40 hertz. Also, every Reactor Core shell we forge stacks its Tap, CPS, and Fever bonuses permanently — and the Kinetic Fist Relic just woke up in the Vault."
    },
    {
     "speaker":"Lyra",
     "line":"Wait — those are lights. Down in the valley. A bakery. A greenhouse. People saw us turn on."
    },
    {
     "speaker":"Vex (Tape #04)",
     "line":"Haha, knew you'd like the hazard stripes. The Committee wanted a weapon. I built them a lighthouse and hid the good blueprints inside the jokes. Check your Contracts, engineer. The valley remembers."
    }
   ],
   "storyboard":"**Panel 1** — Hazard Drum, Coolant Pipe Kettle, and Blower Turbine Core in a gleaming row; Lyra presents them like a game-show host. **Panel 2** — Echo-7 vibrating with motion lines; inset of the Kinetic Fist Relic clicking into its Vault slot. **Panel 3** — Through a high vent, valley windows flicker on; Lyra's showmanship melts into wonder — first panel where outside is warmer than inside. **Panel 4** — Cassette waveform over a Contracts board covered in fresh job cards; one unsigned card reads *PAYMENT: ONE APOLOGY*; Core #6–8 silhouettes pin the corners. **Unlock card:** Cores #6–8, Kinetic Fist, endgame Contracts.",
   "hook":"One new Contract is unsigned. Payment offered: “One apology.”",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":4
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":400000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":12,
   "id":"ch_12_unsigned_apology",
   "title":"The Unsigned Apology",
   "act":2,
   "trigger":"Own 5 Reactor Cores or earn 750K Sparks",
   "unlocks":"Faint Sister Tower signal on the valley map.",
   "mission":"Own 5 Reactor Cores.",
   "reward":{
    "text":"30 min of CPS + 14 Gems.",
    "cpsMinutes":30,
    "flatSparks":0,
    "gems":14,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"The unsigned apology Contract is recognized, so the faint Sister Tower signal appears on the valley map.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Five Core shells on the spiral, hazard drums drumming, and that unsigned Contract is still on the board. ‘Payment: one apology.’ No name. No date. Just… waiting."
    },
    {
     "speaker":"Echo-7",
     "line":"I have analyzed the handwriting 400 times. It matches the sticky notes. It matches the postcard. Boss, whoever Vex is, he owes somebody an apology and he wrote it on a job board."
    },
    {
     "speaker":"Vex (Tape #05)",
     "line":"Ksssh — if you're reading the board, engineer, then the valley's awake enough to be angry at me. Good. Angry means alive. Don't pay that Contract for me. Some debts you deliver in person."
    },
    {
     "speaker":"Lyra",
     "line":"In person. Right. Because you're definitely not frozen in the basement or anything. Echo, mark the map — that faint signal just blinked again."
    }
   ],
   "storyboard":"**Panel 1** — Five shells gleaming on the armory spiral; the unsigned Contract card pinned apart from the others, spotlit. **Panel 2** — Echo-7 compares handwriting samples — sticky note, postcard, Contract — all matching in purple ink. **Panel 3** — Cassette waveform, smaller and quieter than usual; a desk cactus silhouette behind it. **Panel 4** — Valley map: one faint tower signal blinking in the ash, on the reactor's timing cycle. **Unlock card:** Valley signal — *Somebody out there is owed an apology.*",
   "hook":"The signal blinked three times. Then, for the first time, it waited for an answer.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":5
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":750000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":13,
   "id":"ch_4_chrono",
   "title":"Through the Night",
   "act":2,
   "trigger":"Own 1 Chrono Dynamo or earn 1.5M Sparks",
   "unlocks":"Astral Condenser, Research Rows 3–4 (including Auto-Forge).",
   "mission":"Build 1 Chrono Dynamo.",
   "reward":{
    "text":"45 min of CPS + 16 Gems + 20m Overclock.",
    "cpsMinutes":45,
    "flatSparks":0,
    "gems":16,
    "overclockMinutes":20,
    "astralShards":0
   },
   "storyCause":"The Chrono Dynamo skips Tuesday, so Astral Condensers and Research Rows 3–4 unlock — time itself is now a resource.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Chrono Dynamos online! My clock is disagreeing with itself. Logging it and moving on. Research Rows 3–4 are open, Auto-Forge included, and the Astral Condenser blueprint just unsealed."
    },
    {
     "speaker":"Lyra",
     "line":"Wait. The machines bank Sparks, the drones run expeditions, and I can actually sleep? Chrono and Auto-Forge hold the night shift. Wake me if the timing cycle changes."
    },
    {
     "speaker":"Vex (Tape #07)",
     "line":"Fun fact: I built the Chrono Capacitors to keep my midnight soup hot for eight hours. Then the Committee realized they print power. Win-win."
    },
    {
     "speaker":"Echo-7",
     "line":"Lyra… the soup timer just dinged. It has been counting down for 300 years. And the Chrono display showed tomorrow's sky for three seconds. There were stars. And something answered us."
    }
   ],
   "storyboard":"**Panel 1** — Chrono Dynamo rings spinning, wall calendar flipping two pages alone, Research drawers sliding open, Auto-Forge arm waving a tiny flag. **Panel 2** — Lyra in a hammock between pipes, scarf as blanket; through the vent a timing lamp blinks on the reactor's cycle; Echo-7 dimmed to night mode. **Panel 3** — Cassette waveform over the soup pot on its Chrono warmer, steam curling into stars. **Panel 4** — Chrono display window: stars and a distant spire blinking in Barnaby's rhythm; Lyra bolt upright; soup timer reading *300:00:00 → 0*. **Unlock card:** Astral Condenser, Rows 3–4, Auto-Forge.",
   "hook":"Tomorrow has stars in it. Something out there is already listening.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":1,
      "generatorId":"chrono_dynamo"
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":1500000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":14,
   "id":"ch_14_night_shift",
   "title":"Night Shift",
   "act":2,
   "trigger":"Own 5 Chrono Dynamos or earn 2M Sparks",
   "unlocks":"Auto-Forge spotlight in Automation Research.",
   "mission":"Own 5 Chrono Dynamos.",
   "reward":{
    "text":"45 min of CPS + 18 Gems.",
    "cpsMinutes":45,
    "flatSparks":0,
    "gems":18,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"The night shift is established, so Auto-Forge exists — Echo-7's system buys while Lyra sleeps; the MANAGEMENT nameplate remains a joke, not a manager.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Chrono Dynamos humming, Auto-Forge buying the cheapest machine every tick, drones out on routes — Echo, the Spire runs itself now. I could sleep for a week.",
     "segments":[
      {
       "speaker":"Lyra",
       "line":"Chrono Dynamos humming, Auto-Forge buying the cheapest machine every tick, drones out on routes — Echo, the Spire runs itself now. I could sleep for a week."
      }
     ]
    },
    {
     "speaker":"Echo-7",
     "line":"You may sleep for one (1) night. I have scheduled it. There is a hammock, a blanket, and a MANAGEMENT nameplate in the reactor hall that confers no authority whatsoever. I checked.",
     "segments":[
      {
       "speaker":"Echo-7",
       "line":"You may sleep for one (1) night. I have scheduled it. There is a hammock, a blanket, and a MANAGEMENT nameplate in the reactor hall that confers no authority whatsoever. I checked."
      }
     ]
    },
    {
     "speaker":"Vex (Tape #08)",
     "line":"Ksssh — night shift rules, engineer: soup stays hot, cactus gets watered, and if the Chrono display shows you tomorrow, don't chase it. Tomorrow comes on its own. That's the whole trick of the place.",
     "segments":[
      {
       "speaker":"Vex (Tape #08)",
       "line":"Ksssh — night shift rules, engineer: soup stays hot, cactus gets watered, and if the Chrono display shows you tomorrow, don't chase it. Tomorrow comes on its own. That's the whole trick of the place."
      }
     ]
    },
    {
     "speaker":"Lyra",
     "line":"Wake me if the sky changes, Echo.” **Echo-7:** “Boss. The sky is changing. It has been changing since Chapter 1. Sleep anyway. We've got the watch.",
     "segments":[
      {
       "speaker":"Lyra",
       "line":"Wake me if the sky changes, Echo."
      },
      {
       "speaker":"Echo-7",
       "line":"Boss. The sky is changing. It has been changing since Chapter 1. Sleep anyway. We've got the watch."
      }
     ]
    }
   ],
   "storyboard":"**Panel 1** — The Spire at night: Chrono rings glowing, Auto-Forge arm buying machines, drones as tiny lights on routes. **Panel 2** — Lyra in a hammock between pipes, scarf as blanket; a cutaway to the reactor hall shows the fixed reactor under its painted smile and *MANAGEMENT* nameplate, cycle steady, nobody there. **Panel 3** — Cassette waveform over the soup pot on its Chrono warmer, steam curling into stars. **Panel 4** — Echo-7 dims to night mode, clipboard down, watching the valley windows blink on one by one. **Unlock card:** Auto-Forge — *The Spire keeps working. So can you rest.*",
   "hook":"At 3 a.m., the Chrono display showed tomorrow's sky again. This time, something in it waved.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":5,
      "generatorId":"chrono_dynamo"
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":2000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":15,
   "id":"ch_8_heavy_water",
   "title":"Crystal & Heavy Water",
   "act":2,
   "trigger":"Own 6 Reactor Cores or earn 5M Sparks",
   "unlocks":"Reactor Cores #9–10, Thermal Heart Relic.",
   "mission":"Own 6 Reactor Cores.",
   "reward":{
    "text":"45 min of CPS + 20 Gems + 30m Overclock.",
    "cpsMinutes":45,
    "flatSparks":0,
    "gems":20,
    "overclockMinutes":30,
    "astralShards":0
   },
   "storyCause":"Crystal and heavy water glow mint, so Core shells #9–10 and the Thermal Heart Relic unlock.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Everything's glowing radioactive mint, the Heavy-Water tank sounds like a hot tub, and the hazard sirens are playing smooth jazz. Vex, you beautiful disaster."
    },
    {
     "speaker":"Echo-7",
     "line":"Thermal Heart Relic secured. Also, the lead shutters overhead just twitched. Something massive is bolted to the roof deck… and it is knocking. On the reactor's timing cycle."
    },
    {
     "speaker":"Lyra",
     "line":"Nobody bolts a skylight shut with two-ton locks just for rain. Echo, look. Through the crack. Is that… a star? I've never seen one that wasn't painted on a ceiling."
    },
    {
     "speaker":"Echo-7",
     "line":"It just blinked back, Boss. In time with the reactor's cycle. I am updating my definition of ‘coincidence’ and I do not enjoy it."
    }
   ],
   "storyboard":"**Panel 1** — Prism Crystal Cell and Heavy-Water Tank glowing mint, musical notes drifting from the sirens, Lyra conducting with a wrench. **Panel 2** — Low angle: two-ton lead shutters overhead, dust sifting with each knock; Thermal Heart clicking into its Vault slot in the foreground. **Panel 3** — Quiet panel: shutters cracked one hand's width, a single star through the ash, Lyra's face in its light saying nothing; Core #9–10 silhouettes unnoticed behind her. **Panel 4** — The star blinks on the reactor's timing cycle; on Echo-7's gauge the cycle pulses in the same pattern; Echo-7 stares between sky and gauge. **Unlock card:** Cores #9–10, Thermal Heart, starlight-rimmed.",
   "hook":"Crack the roof. Meet whatever is knocking.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":6
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":5000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":16,
   "id":"ch_16_a_star_probably",
   "title":"A Star, Probably",
   "act":2,
   "trigger":"Own 8 Reactor Cores or earn 10M Sparks",
   "unlocks":"Roof shutter crack in the Foundry background; roof observatory stage.",
   "mission":"Own 8 Reactor Cores.",
   "reward":{
    "text":"60 min of CPS + 22 Gems.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":22,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"The shutters crack and a real star appears, so the roof observatory stage and sky-clearing visuals unlock.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Eight Core shells cataloged. Thermal Heart secured. And the lead shutters overhead have cracked exactly one hand's width. I measured. Twice. With feeling."
    },
    {
     "speaker":"Lyra",
     "line":"That's not a crack, Echo. That's a door somebody bolted shut and the sky is pushing on. Look through it. Tell me what you see."
    },
    {
     "speaker":"Echo-7",
     "line":"A point of light. Steady. Not a machine, not a drone, not a reflection. Boss… I believe that is a star. A real one. The painted ones on your ceiling were underselling it."
    },
    {
     "speaker":"Lyra",
     "line":"Grandma was right. Okay. New plan: we don't just relight the valley. We give it back the whole sky. Astral Condensers first — they drink starlight, right? Then let's pour."
    }
   ],
   "storyboard":"**Panel 1** — Eight shells on the spiral; overhead, the two-ton shutters cracked one hand's width, dust sifting in a beam of light. **Panel 2** — Lyra on a crate, eye to the crack; Echo-7 below holding the crate steady with both tiny arms. **Panel 3** — Quiet panel: one star through ash, Lyra's face in its light, saying nothing. **Panel 4** — Astral Condenser blueprint unseals, starlight already bending toward it. **Unlock card:** First star — *Grandma was right.*",
   "hook":"The star blinked. On the reactor's timing cycle. Stars are not supposed to keep a machine's time.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":8
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":10000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":17,
   "id":"ch_5_astral",
   "title":"The Billion-Spark Gate",
   "act":2,
   "trigger":"Own 1 Astral Condenser or earn 20M Sparks",
   "unlocks":"Singularity Array, Ascension tab.",
   "mission":"Build 1 Astral Condenser.",
   "reward":{
    "text":"60 min of CPS + 25 Gems + 30m Overclock.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":25,
    "overclockMinutes":30,
    "astralShards":0
   },
   "storyCause":"The shutters open and the Arch is revealed, so the Singularity Array and Ascension tab unlock — the wall and the way through it.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Shutters open, Astral Condensers drinking starlight, and there's a giant arch over the roof! The star wasn't a star. It was a doorbell."
    },
    {
     "speaker":"Echo-7",
     "line":"Checking the road ahead: the Singularity Array costs 350 billion Sparks. Without Ascending at 1 billion first, we afford it around the heat death of the sun. I ran the numbers twice."
    },
    {
     "speaker":"Vex (Tape #11)",
     "line":"Hah. Hit the Billion-Spark Wall, did you? Ascension isn't failure, engineer. The Spire molts. Machines and Research reset, your Cores, Relics, and Shards survive, and every run climbs exponentially higher."
    },
    {
     "speaker":"Lyra",
     "line":"Reset everything to come back stronger… and the reactor stays bolted in its hall through all of it? Then we do it properly. One billion Sparks, first Ascension."
    }
   ],
   "storyboard":"**Panel 1** — Roof shutters blown wide, Astral Condensers drinking starlight, star-arch crackling overhead, Lyra and Echo-7 silhouetted small beneath it. **Panel 2** — Echo-7 projects a *SINGULARITY ARRAY: 350B* price tag stretching off-panel; tiny hourglass labeled *HEAT DEATH OF THE SUN*. **Panel 3** — Cassette waveform over a diagram: rusty shell cracking open, gleaming Spire inside, armory and Relics carried through untouched. **Panel 4** — Lyra steps toward the Ascension Arch, the timing lamp steady behind her; through the Arch, ghosted and brief, the finished Spire and a small figure in bunny slippers waving from below. **Unlock card:** Ascension Arch — *Ascend at 1 Billion Sparks.*",
   "hook":"Through the Arch, Lyra glimpsed the finished Spire — and a man in bunny slippers waving from the basement.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":1,
      "generatorId":"astral_condenser"
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":20000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":18,
   "id":"ch_18_the_doorbell",
   "title":"The Doorbell",
   "act":2,
   "trigger":"Earn 500M Sparks",
   "unlocks":"Astral Constellation preview in the Ascend tab.",
   "mission":"Earn 500M Sparks this chapter.",
   "reward":{
    "text":"60 min of CPS + 30 Gems.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":30,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"Halfway to a billion, the Arch chimes, so the Astral Constellation preview unlocks — eighteen stars to earn back.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Five hundred million Sparks. Halfway to the Billion-Spark Gate. The Ascend tab just lit up a preview: a star chart with eighteen empty nodes. It is labeled ‘Astral Constellation.’ It is beautiful and it is locked."
    },
    {
     "speaker":"Lyra",
     "line":"Eighteen stars to light, and the first Ascension buys the first ones. Vex didn't just build a reactor, Echo. He built a sky we have to earn back one constellation at a time."
    },
    {
     "speaker":"Vex (Tape #12, then live intercom crackle)",
     "line":"Ksssh — halfway, engineer. When you hit a billion, the Arch will ask you a question. It asked me once. I answered wrong, alone, in a hurry. You'll answer with a crew. That's the difference. That's the whole design. …Ksssh — wait. Is this thing live?"
    },
    {
     "speaker":"Lyra",
     "line":"Echo. That last bit wasn't on the tape. The intercom just crackled — live. …Then we don't rush the answer. We build to a billion, we look at the Arch together, and nobody — nobody — lights anything alone. Echo, start the countdown."
    }
   ],
   "storyboard":"**Panel 1** — Spark counter at 500M, halfway marker on the Billion-Spark Gate gauge; the Arch crackling faintly overhead. **Panel 2** — Constellation preview: eighteen dark nodes in a spiral, the first few outlined in gold. **Panel 3** — Cassette waveform over a young Vex silhouette standing alone before the Arch, flashback-tinted; at the panel edge the dusty intercom speaker crackles with a live green spark — a voice under the tape, no face. **Panel 4** — Crew together under the Arch, pulse-rings rising through the conduit from the reactor hall below toward the star; Lyra glancing at the intercom light, still faintly green. **Unlock card:** Constellation preview — *18 stars to earn back.*",
   "hook":"The Arch just chimed once, like a doorbell — and under Tape #12, the intercom crackled live. Something on the other side knows we're coming.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":500000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress."
  },
  {
   "chapter":19,
   "id":"ch_6_ascension",
   "title":"Forged Anew",
   "act":3,
   "trigger":"Perform 1st Ascension after this chapter starts",
   "unlocks":"Reactor Cores #11–12, Research Row 5. The Chapter 18 live intercom crackle becomes a full live intercom channel — Vex, awake in Cryo-Bay B, still no face. Arch Questions open: choose 1 of 3 Arch boons on each Ascension; initial boon pool Warm Start, Steady Hands, Long Shift.",
   "mission":"Ascend for the first time at 1B Sparks, after this chapter starts.",
   "reward":{
    "text":"1 Astral Shard + 30 Gems + 30m Overclock.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":30,
    "overclockMinutes":30,
    "astralShards":1
   },
   "storyCause":"Ascension wakes Vex, so Core shells #11–12 and Research Row 5 unlock — he releases the next nesting-doll stage himself.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Ascension complete. Machines and Research reset, Core armory intact, and the Ascension Surge makes everything scale exponentially stronger from here."
    },
    {
     "speaker":"Lyra",
     "line":"Even the reactor gauge reads supercharged. Wait. Why did the dusty intercom light just turn bright green?"
    },
    {
     "speaker":"Vex (live)",
     "line":"Three hundred years in Cryo-Bay B and my back still hurts. Wait — a live channel? Quick question: did anybody water my desk cactus?"
    },
    {
     "speaker":"Lyra",
     "line":"Vex. You froze yourself in the basement and wired the pod to Ascension #1? …Okay. You wired your pod to the first Ascension. All right. Talk. Who shut this place down?"
    }
   ],
   "storyboard":"**Panel 1** — Time folds in visible pleats; machines shrink to basics while the armory spiral stays lit; Echo-7 hovering, antenna high; Research Row 5 drawer opens. **Panel 2** — The reactor hall: the fixed reactor cycling in its spot, light-trails on its gauges, nameplate unchanged by the reset; on the wall the intercom light turns bright green; Lyra turns slowly. **Panel 3** — Intercom speaker fills the panel, waveform green and live; behind frosted glass, a wild-haired silhouette sits up in a cryo pod. **Panel 4** — Lyra face-to-speaker, crowbar lowered; Core #11–12 silhouettes unpin from the wall; the silhouette goes very still. **Unlock card:** Row 5, Cores #11–12, small green *LIVE* light in the corner.",
   "hook":"Vex, very quietly: “I did. And I'd do it again — that's the problem.”",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "allOf":[
       {
        "metric":"ascensionsCompleted",
        "op":">=",
        "value":1
       },
       {
        "metric":"ascensionAfterChapterStart",
        "op":"==",
        "value":true
       }
      ]
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count. The single anyOf path is an allOf: ascensionsCompleted must reach 1 AND that Ascension must be performed after this chapter starts, so a pre-chapter Ascension can never cascade-complete Chapter 19 and skip the Vex reveal. Mission card shows both conditions with live progress.",
   "secondaryObjective":{
    "objective":"Trigger Fever 5 times",
    "rewardGems":19,
    "gatesChapter":false,
    "metric":"feversTriggeredSinceChapterStart",
    "target":5,
    "window":"sinceChapterStart",
    "windowNote":"Counter resets when the chapter starts and advances only during active play in that chapter.",
    "claim":"autoOnTargetMet",
    "claimNote":"Reward Gems are paid automatically the moment the target is met during active play (recorded in save field secondaryClaims, first completion only); no manual claim step, and completing or missing it never gates the chapter.",
    "offlineExcluded":true,
    "handCaughtRequired":false,
    "handCaughtDefinition":"Not applicable to this objective. Hand-caught = the player manually taps the Orb itself during active play. Hold-to-tap, Auto-Harvester auto-collection and offline time never count as hand-caught."
   }
  },
  {
   "chapter":20,
   "id":"ch_20_cactus_seniority",
   "title":"Cactus Seniority",
   "act":3,
   "trigger":"Own Reactor Core #11 or earn 10B Sparks",
   "unlocks":"Vex intercom side conversations in the Story Archive.",
   "mission":"Own Reactor Core #11.",
   "reward":{
    "text":"60 min of CPS + 32 Gems.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":32,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"Vex starts talking, so Story Archive conversations unlock — his evasions are content, not cutscenes.",
   "dialogue":[
    {
     "speaker":"Vex (live)",
     "line":"—and another thing, the cactus has seniority. He was here before the ash. He has seen things. He has a helmet because he earned a helmet."
    },
    {
     "speaker":"Lyra",
     "line":"You've been awake one Ascension and you've given us: one apology with no name, one signed decommission order, and a cactus with seniority. Vex. Talk to me. Who shut this place down?"
    },
    {
     "speaker":"Vex",
     "line":"I did. I told you that. What I haven't told you is what the Council ordered me to build instead — and why the Singularity Array you're saving for has a governor on it that I welded shut myself."
    },
    {
     "speaker":"Echo-7",
     "line":"Logging this conversation in the Story Archive under ‘Vex, evasive but improving.’ Also, Boss: the Array's price tag just flickered. 350 billion. It knows we're coming."
    }
   ],
   "storyboard":"**Panel 1** — Intercom speaker with a tiny hazard helmet balanced on it; Vex's silhouette behind frosted glass gesturing grandly. **Panel 2** — Lyra face-to-speaker, arms crossed; Echo-7 taking minutes on his clipboard. **Panel 3** — Flashback inset: a Council order stamped *WEAPONIZE THE CROWN*, Vex's hand pushing it away. **Panel 4** — Singularity Array silhouette with a welded governor plate; price tag *350B* glowing. **Unlock card:** Story Archive conversations — *Vex, evasive but improving.*",
   "hook":"Vex, quietly: “Ask me what the governor is holding back. Go on. Ask.”",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":11
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":10000000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Complete a Drone Expedition",
    "rewardGems":20,
    "gatesChapter":false,
    "metric":"expeditionsCompletedSinceChapterStart",
    "target":1,
    "window":"sinceChapterStart",
    "windowNote":"Counter resets when the chapter starts and advances only during active play in that chapter.",
    "claim":"autoOnTargetMet",
    "claimNote":"Reward Gems are paid automatically the moment the target is met during active play (recorded in save field secondaryClaims, first completion only); no manual claim step, and completing or missing it never gates the chapter.",
    "offlineExcluded":true,
    "handCaughtRequired":false,
    "handCaughtDefinition":"Not applicable to this objective. Hand-caught = the player manually taps the Orb itself during active play. Hold-to-tap, Auto-Harvester auto-collection and offline time never count as hand-caught.",
    "offlineNote":"Expedition timers may finish while the game is closed, but an expedition only counts and can only be claimed in person during active play: on return it sits finished-and-unclaimed, and its rewards, postcard and every completion counter (Chapter 10 trigger, secondary objectives, Valley Board daily job) advance only at the moment the player claims it in the game. Offline time itself never completes, counts or claims an expedition."
   }
  },
  {
   "chapter":21,
   "id":"ch_11_singularity",
   "title":"Bending Gravity",
   "act":3,
   "trigger":"Own 1 Singularity Array or reach 2 Ascensions",
   "unlocks":"Quantum Forge, Reactor Cores #13–14, Research Row 6.",
   "mission":"Build 1 Singularity Array (350B) or Ascend twice.",
   "reward":{
    "text":"60 min of CPS + 35 Gems + 45m Overclock.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":35,
    "overclockMinutes":45,
    "astralShards":0
   },
   "storyCause":"Gravity bends and pulls the decommission order off the ceiling, so Quantum Forges, Core shells #13–14, and Research Row 6 unlock.",
   "dialogue":[
    {
     "speaker":"Vex (Still Thawing)",
     "line":"Hey! My cryo-coffee just floated into the ceiling fan. Tell me you actually turned on a Singularity Array up there."
    },
    {
     "speaker":"Echo-7",
     "line":"Confirmed: gravity wells are vacuuming loose Sparks into the bus. Research Row 6 open, Quantum Forge unsealed. Also, Lyra's wrench is now technically a moon. I named it."
    },
    {
     "speaker":"Lyra",
     "line":"Remember when scraping up 25 Sparks felt like robbery? Keep orbiting, little moon. We've got Cores #13 and #14 to build."
    },
    {
     "speaker":"Vex",
     "line":"And when you ask why I shut us down, engineer… ask the Council order the gravity just pulled off my ceiling. Read the signature. Then ask me again."
    }
   ],
   "storyboard":"**Panel 1** — Cryo-coffee mug floating sideways toward a ceiling fan; green intercom light blinking in alarm; Singularity Array bending light behind. **Panel 2** — Lyra's plain unnamed wrench orbiting the Array (no flag yet — it is named Gerald and gets its paper flag in Chapter 22); loose Sparks spiraling into the bus; Row 6 and Quantum Forge unsealing. **Panel 3** — Sepia flashback inset of Chapter 1's single Spark inside the present-day counter spinning in huge friendly numerals; Core #13–14 silhouettes orbit past. **Panel 4** — Gravity pulls the sealed Council order into Lyra's hands; insert: *PERMANENT DECOMMISSION*, signed *VEX*; intercom light dims. **Unlock card:** Quantum Forge, Row 6, Cores #13–14, all slightly tilted by gravity.",
   "hook":"The decommission order is signed by Vex himself. He won't say why. Yet.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":1,
      "generatorId":"singularity_array"
     },
     {
      "metric":"ascensionsCompleted",
      "op":">=",
      "value":2
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Hold a 50 combo",
    "rewardGems":20,
    "gatesChapter":false,
    "metric":"maxComboSinceChapterStart",
    "target":50,
    "window":"sinceChapterStart",
    "windowNote":"Counter resets when the chapter starts and advances only during active play in that chapter.",
    "claim":"autoOnTargetMet",
    "claimNote":"Reward Gems are paid automatically the moment the target is met during active play (recorded in save field secondaryClaims, first completion only); no manual claim step, and completing or missing it never gates the chapter.",
    "offlineExcluded":true,
    "handCaughtRequired":false,
    "handCaughtDefinition":"Not applicable to this objective. Hand-caught = the player manually taps the Orb itself during active play. Hold-to-tap, Auto-Harvester auto-collection and offline time never count as hand-caught."
   },
   "ascensionCatchUp":"Cumulative catch-up is INTENTIONAL for Chapters 21-33: the Ascension-count path uses the lifetime ascensionsCompleted total, so if the player already meets it when the chapter starts, that path is already satisfied and the chapter can complete on the next active-play evaluation. This is declared design (catch-up for players who Ascended ahead of the story), not a cascade bug; Chapters 19 and 35/36/38/39 are the protected exceptions that additionally require ascensionAfterChapterStart."
  },
  {
   "chapter":22,
   "id":"ch_22_gravity_mail",
   "title":"Gravity Mail",
   "act":3,
   "trigger":"Own 1 Quantum Forge or earn 50B Sparks",
   "unlocks":"Orbiting wrench named in the Story Archive; gravity props in interior panels.",
   "mission":"Build 1 Quantum Forge, or earn 50B Sparks this chapter.",
   "reward":{
    "text":"60 min of CPS + 38 Gems.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":38,
    "overclockMinutes":0,
    "astralShards":0
   },
   "storyCause":"Gravity mail arrives and Gerald is named, so orbiting props and the Archive entry unlock — the workshop remembers.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Quantum Forge online. Gravity is now a suggestion. Lyra's wrench has achieved stable orbit, the soup ladle is a satellite, and I have received three pieces of mail that were stuck to the ceiling for 300 years."
    },
    {
     "speaker":"Lyra",
     "line":"Read the mail, Echo. And somebody name that wrench, it's crew now."
    },
    {
     "speaker":"Echo-7",
     "line":"Mail one: a birthday card. Mail two: a Council memo, ‘RE: the Crown, final warning.’ Mail three… is addressed to Tower Four. From Vex. Unsent. Boss, it's the apology. The real one. He never sent it."
    },
    {
     "speaker":"Vex",
     "line":"Put it back on the ceiling, kid. Some letters you deliver in person or not at all. …And the wrench's name is Gerald. I named him in 1726. He's senior to the cactus."
    }
   ],
   "storyboard":"**Panel 1** — Quantum Forge pulsing blue shockwaves; wrench, ladle, and envelopes orbiting in a slow ring. **Panel 2** — Echo-7 catches envelopes one by one, reading with his whole eye; Lyra names the wrench with a paper flag. **Panel 3** — Insert: the unsent letter, *TO TOWER FOUR*, purple ink, sealed with a soup stain. **Panel 4** — Intercom light dim and sheepish; the letter floats back up to the ceiling, out of reach, waiting. **Unlock card:** Gerald the wrench — *Crew, technically.*",
   "hook":"The Council memo's final warning is dated the night the sky went out.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":1,
      "generatorId":"quantum_forge"
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":50000000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Catch 5 Surge Orbs by hand",
    "rewardGems":21,
    "gatesChapter":false,
    "metric":"surgeOrbsHandCaughtSinceChapterStart",
    "target":5,
    "window":"sinceChapterStart",
    "windowNote":"Counter resets when the chapter starts and advances only during active play in that chapter.",
    "claim":"autoOnTargetMet",
    "claimNote":"Reward Gems are paid automatically the moment the target is met during active play (recorded in save field secondaryClaims, first completion only); no manual claim step, and completing or missing it never gates the chapter.",
    "offlineExcluded":true,
    "handCaughtRequired":true,
    "handCaughtDefinition":"Hand-caught = the player manually taps the Orb itself during active play. Hold-to-tap, Auto-Harvester auto-collection and offline time never count as hand-caught."
   }
  },
  {
   "chapter":23,
   "id":"ch_12_thunder",
   "title":"Lightning & Isotopes",
   "act":3,
   "trigger":"Own 12 Reactor Cores or reach 3 Ascensions",
   "unlocks":"Reactor Cores #15–16, Deep Battery Relic.",
   "mission":"Own 12 Reactor Cores or Ascend 3 times.",
   "reward":{
    "text":"1 Astral Shard + 40 Gems.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":40,
    "overclockMinutes":0,
    "astralShards":1
   },
   "storyCause":"Tesla lightning curls Echo-7's antenna, so Core shells #15–16 and the Deep Battery Relic (Vex's stored recording) unlock.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Twelve Reactor Cores strong! Tesla Pylon's throwing lightning, Isotope Clover's glowing — Echo, your antenna."
    },
    {
     "speaker":"Echo-7",
     "line":"Bzzzt — my reception improved. Curled. Permanently, I think. Reception is better. I'm keeping it. Also, I have rewritten Safety Rule #1. It used to say ‘protect the property.’ It now says ‘protect the crew.’"
    },
    {
     "speaker":"Vex",
     "line":"That's my nesting-doll design, kids: iron inside copper, copper inside isotope clover. Every shell multiplies the stack. And that Deep Battery Relic? I stored something in it the night we went dark."
    },
    {
     "speaker":"Echo-7",
     "line":"Playing it back… voices. The whole valley, counting down. And young Vex, saying: ‘Tower Four. Forgive me.’ Boss — something just answered the recording."
    }
   ],
   "storyboard":"**Panel 1** — Tesla Storm Pylon zapping comic lightning; one bolt curls Echo-7's antenna permanently; twelve shells gleam on the armory spiral. **Panel 2** — Close on the safety manual: *PROTECT THE PROPERTY* crossed out, *PROTECT THE CREW* written beneath; Echo-7's eye reflecting purple. **Panel 3** — Cutaway diagram in Vex's blueprint hand: iron inside copper inside isotope clover; Core #15–16 silhouettes unseal above the spiral; Deep Battery glowing in the foreground. **Panel 4** — Quiet panel: crew silhouetted around the Deep Battery as waveform voices of the whole valley rise from it, one young voice highlighted in purple. **Unlock card:** Cores #15–16, Deep Battery, lightning-rimmed.",
   "hook":"Three centuries later, Tower Four is answering back.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":12
     },
     {
      "metric":"ascensionsCompleted",
      "op":">=",
      "value":3
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Trigger Fever 3 times",
    "rewardGems":21,
    "gatesChapter":false,
    "metric":"feversTriggeredSinceChapterStart",
    "target":3,
    "window":"sinceChapterStart",
    "windowNote":"Counter resets when the chapter starts and advances only during active play in that chapter.",
    "claim":"autoOnTargetMet",
    "claimNote":"Reward Gems are paid automatically the moment the target is met during active play (recorded in save field secondaryClaims, first completion only); no manual claim step, and completing or missing it never gates the chapter.",
    "offlineExcluded":true,
    "handCaughtRequired":false,
    "handCaughtDefinition":"Not applicable to this objective. Hand-caught = the player manually taps the Orb itself during active play. Hold-to-tap, Auto-Harvester auto-collection and offline time never count as hand-caught."
   },
   "ascensionCatchUp":"Cumulative catch-up is INTENTIONAL for Chapters 21-33: the Ascension-count path uses the lifetime ascensionsCompleted total, so if the player already meets it when the chapter starts, that path is already satisfied and the chapter can complete on the next active-play evaluation. This is declared design (catch-up for players who Ascended ahead of the story), not a cascade bug; Chapters 19 and 35/36/38/39 are the protected exceptions that additionally require ascensionAfterChapterStart."
  },
  {
   "chapter":24,
   "id":"ch_24_rule_number_one",
   "title":"Rule Number One",
   "act":3,
   "trigger":"Trigger Fever 15 times since this chapter started",
   "unlocks":"Echo-7's manual page in the Story Archive.",
   "mission":"Trigger Fever 15 times this chapter.",
   "reward":{
    "text":"60 min of CPS + 42 Gems + 45m Overclock.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":42,
    "overclockMinutes":45,
    "astralShards":0
   },
   "storyCause":"Echo-7 rewrites Rule #1, so his manual page unlocks in the Archive — character growth is a collectible.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Twelve shells on the spiral. Deep Battery humming. Echo, you've been rewriting that manual for weeks. Show me the page."
    },
    {
     "speaker":"Echo-7",
     "line":"Safety Rule #1. Original text: ‘Protect the property.’ I have crossed it out. New text: ‘Protect the crew.’ Sub-clauses: the reactor's nameplate stays. Gerald counts. The cactus has seniority and also counts."
    },
    {
     "speaker":"Vex",

<!-- END game-data PART 1 BODY -->
