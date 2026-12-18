# Aether Foundry — game-data part 2 of 4

Current spec only: detailed pixel art (Tyler-approved Dec 17, 2026), Barnaby prop law, 302 PNGs, numbers dataVersion 47 (1,841 mission Gems / 32 Shards). Store this part; do not build, summarize, or rewrite anything until the build prompt. Reassembly: strip this header and the BEGIN/END markers, then concatenate parts 1-4 in order to recover the complete game-data exactly (306760 characters). Token rule: short replies; stop at a safe checkpoint and report done vs remaining if running low.

<!-- BEGIN game-data PART 2 BODY -->
     "line":"Kid… I wrote that manual. Three hundred years ago I wrote ‘protect the property’ because the Council made me. You've just undone the worst sentence of my life with a pencil."
    },
    {
     "speaker":"Lyra",
     "line":"Then write the next page with him, Vex. Rule #2 is yours. And make it a good one — the towers are listening now, all of them."
    }
   ],
   "storyboard":"**Panel 1** — Twelve shells gleaming; Echo-7 holds his manual open like a shield, curly antenna high. **Panel 2** — Close on the page: *PROTECT THE PROPERTY* crossed out, *PROTECT THE CREW* beneath, sub-clauses in tiny print. **Panel 3** — Intercom silhouette very still; a pencil slides under the cryo door from Lyra's side. **Panel 4** — Valley map: tower signals blinking in sequence, listening. **Unlock card:** Rule #1 — *Protect the crew.*",
   "hook":"Rule #2 arrived by intercom at dawn, in purple ink: “Nobody lights the sky alone.”",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"feversTriggeredSinceChapterStart",
      "op":">=",
      "value":15
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Catch 10 Surge Orbs by hand",
    "rewardGems":22,
    "gatesChapter":false,
    "metric":"surgeOrbsHandCaughtSinceChapterStart",
    "target":10,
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
   "chapter":25,
   "id":"ch_7_horizon",
   "title":"Distant Signals",
   "act":3,
   "trigger":"Reach 4 Ascensions or earn 100B Sparks",
   "unlocks":"The valley network opens beyond the bunker. Arch boon pool addition: Orb Magnet joins the Arch Question pool.",
   "mission":"Ascend 4 times or earn 100B Sparks.",
   "reward":{
    "text":"2 Astral Shards + 45 Gems.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":45,
    "overclockMinutes":0,
    "astralShards":2
   },
   "storyCause":"Sister Tower #4 answers, so the valley network opens — towers are places now, not background.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Stop tapping a second — look across the canyon! Spires in the ash desert just blinked lime and copper right back at us."
    },
    {
     "speaker":"Echo-7",
     "line":"Incoming telemetry from Sister Tower #4: ‘WHO TURNED THE GRID ON? ALSO YOU OWE THREE CENTURIES OF LATE FEES.’ Charming."
    },
    {
     "speaker":"Vex",
     "line":"Ha. The network isn't dead. It's owed an apology and three centuries of fees. Fair enough. …Tower Four kept the valley's emergency lights burning for 300 years on fumes, kids. They have earned the grump."
    },
    {
     "speaker":"Lyra",
     "line":"Then we don't hog the sky, we share it. Tell Tower Four their power's coming — and their apology. Vex, you're delivering it in person. Eventually. No hiding under the desk."
    }
   ],
   "storyboard":"**Panel 1** — Wide panorama matching the opening's valley framing: dark spires blinking lime and copper in answer, Lyra and Echo-7 small on the Spire's edge. **Panel 2** — Sister Tower #4's telemetry as a giant stamped message, signal light forming an annoyed face, 300-year invoice unrolling off the panel edge. **Panel 3** — Flashback-tinted inset: Tower #4 alone in the ash dark, emergency lights sheltering tiny valley windows; green intercom light small and sheepish in the corner. **Panel 4** — Lyra points across the canyon, scarf blowing toward the towers; intercom speaker conspicuously hiding under a desk; Timing rings travel along the grid toward the horizon, fed from the reactor hall. **Unlock card:** Valley network map, one tower lit, the rest as outlines.",
   "hook":"Tower Four replies: “Prove it. Wake the sky first.”",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"ascensionsCompleted",
      "op":">=",
      "value":4
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":100000000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Trigger Fever 5 times",
    "rewardGems":22,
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
   },
   "ascensionCatchUp":"Cumulative catch-up is INTENTIONAL for Chapters 21-33: the Ascension-count path uses the lifetime ascensionsCompleted total, so if the player already meets it when the chapter starts, that path is already satisfied and the chapter can complete on the next active-play evaluation. This is declared design (catch-up for players who Ascended ahead of the story), not a cascade bug; Chapters 19 and 35/36/38/39 are the protected exceptions that additionally require ascensionAfterChapterStart."
  },
  {
   "chapter":26,
   "id":"ch_26_late_fees",
   "title":"Late Fees",
   "act":3,
   "trigger":"Own 13 Reactor Cores or earn 250B Sparks",
   "unlocks":"Tower Four Contract on the Contracts board.",
   "mission":"Own 13 Reactor Cores.",
   "reward":{
    "text":"60 min of CPS + 48 Gems + 60m Overclock.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":48,
    "overclockMinutes":60,
    "astralShards":0
   },
   "storyCause":"Tower Four itemizes her invoice, so her Contract unlocks — the apology becomes gameplay.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Incoming telemetry from Sister Tower #4, itemized: ‘300 YEARS OF LATE FEES. 1 APOLOGY, OVERDUE. 1 SOUP RECIPE, PROMISED, NEVER DELIVERED. INTEREST: COMPOUNDING.’"
    },
    {
     "speaker":"Lyra",
     "line":"She kept the valley's emergency lights burning for three centuries on fumes, Vex. She has earned every line of that invoice. What do we send her first?"
    },
    {
     "speaker":"Vex",
     "line":"Power. Then the recipe. Then me. In that order, and the last one scares me more than the black hole we're going to build. Tower Four was my friend, engineer. I shut the sky on my friend."
    },
    {
     "speaker":"Lyra",
     "line":"Then we pay in full, in order, together. Echo — post the Contract. ‘Deliver power to Tower Four. Payment: one apology, delivered in person.’"
    }
   ],
   "storyboard":"**Panel 1** — Tower Four's invoice unrolling off the panel edge, signal-light face annoyed. **Panel 2** — Flashback inset: Tower Four alone in the ash dark, emergency lights sheltering tiny valley windows. **Panel 3** — Intercom silhouette with head in hands; soup pot steaming beside the speaker. **Panel 4** — New Contract card pinned to the board; Timing rings travel along the grid toward the horizon, fed from the reactor hall. **Unlock card:** Tower Four Contract — *Pay in full, in order, together.*",
   "hook":"Tower Four replies within the hour: “Power first. Then we'll talk about the recipe.”",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":13
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":250000000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Complete a Drone Expedition",
    "rewardGems":23,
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
   "chapter":27,
   "id":"ch_9_quantum",
   "title":"Subatomic Sparks",
   "act":3,
   "trigger":"Reach 5 Ascensions or earn 1T Sparks",
   "unlocks":"Nebula Harvester, Research Row 7.",
   "mission":"Ascend 5 times or earn 1T Sparks.",
   "reward":{
    "text":"2 Astral Shards + 50 Gems.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":50,
    "overclockMinutes":0,
    "astralShards":2
   },
   "storyCause":"The Quantum Forge punches blue through the ash, so Nebula Harvesters and Research Row 7 unlock.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"The Forge has been pulsing for weeks and the ash finally gave. Echo… that's sunlight. Real sunlight. It's warm."
    },
    {
     "speaker":"Vex",
     "line":"*(silence on the intercom — the first time in three hundred years he has nothing theatrical to say)*"
    },
    {
     "speaker":"Echo-7",
     "line":"Research Row 7 open. Atmospheric sensors are cheering, and stardust rivers are drifting low enough for a Nebula Harvester to scoop."
    },
    {
     "speaker":"Lyra",
     "line":"Look at the ash falling through the light. It's not ash. It's glittering — and it's falling *up*, toward the Crown blueprint. The sky wants to finish this."
    }
   ],
   "storyboard":"**Panel 1** — Quiet panel: blue circle punched through ash, sunlight pouring down the Spire, Lyra face-up in it, crowbar forgotten at her feet. **Panel 2** — Intercom speaker wearing taped-on sunglasses; silhouette behind frosted glass wiping its eyes and pretending it didn't. **Panel 3** — Row 7 drawer opens as stardust rivers drift low; Nebula Harvester silhouette scoops at their edge; Echo-7's sensors draw happy waveform hearts. **Panel 4** — Ash flakes glitter and rise toward the Crown blueprint; Lyra holds one flake to the light and it does not melt. **Unlock card:** Nebula Harvester, Row 7, framed inside the blue-punch hole - the card's whole frame sits inside the one punched circle of blue, ash-dark sky outside it, no full blue sky yet.",
   "hook":"Through the hole in the ash, one patch of sky is the wrong color. It's blue.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"ascensionsCompleted",
      "op":">=",
      "value":5
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":1000000000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Hold a 50 combo",
    "rewardGems":23,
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
   "chapter":28,
   "id":"ch_28_blue",
   "title":"Blue",
   "act":4,
   "trigger":"Own 1 Nebula Harvester or earn 5T Sparks",
   "unlocks":"Sky-clearing stage two in all backgrounds.",
   "mission":"Build 1 Nebula Harvester, or earn 5T Sparks this chapter.",
   "reward":{
    "text":"60 min of CPS + 55 Gems + 60m Overclock.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":55,
    "overclockMinutes":60,
    "astralShards":0
   },
   "storyCause":"The blue spreads and ash rises, so sky-clearing stage two unlocks in every background.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Nebula Harvester scooping stardust, Quantum Forge punching holes in the ash, and look — look at that. The hole isn't closing. The blue is spreading."
    },
    {
     "speaker":"Vex",
     "line":"Actual blue. I forgot the sky was blue. Three hundred years I told myself grey was safer. Grey was just… quieter. Someone hand me sunglasses, this glare is atrocious and I am definitely not crying."
    },
    {
     "speaker":"Echo-7",
     "line":"Atmospheric sensors report: ash coverage down, sunlight up, valley morale — I do not have a sensor for morale. I am inventing one. It is pinned in the red. The good red."
    },
    {
     "speaker":"Lyra",
     "line":"Marta's bakery sent bread. The greenhouse sent flowers. Tower Four sent one word: ‘More.’ You heard the tower, crew. More sky."
    }
   ],
   "storyboard":"**Panel 1** — Wide valley shot: the blue patch has become a slow river of sky; bakery and greenhouse windows lit below it. **Panel 2** — Lyra on the roof with the crew's lunch, watching shadows exist for the first time; Echo-7 measures his own. **Panel 3** — Bread and flowers arriving by drone; Echo-7's invented morale gauge pinned in the good red; Tower Four blinking MORE. **Panel 4** — Below them, unnoticed, a cryo-bay door seal pops with a small *PSSSH*; a slipper-shaped shadow crosses the frosted glass. **Unlock card:** Blue sky, stage two — *More sky.*",
   "hook":"Below them, a cryo-bay door just popped its seal. Something in bunny slippers is waking up.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":1,
      "generatorId":"nebula_harvester"
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":5000000000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Catch 5 Surge Orbs by hand",
    "rewardGems":24,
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
   "chapter":29,
   "id":"ch_8_architect",
   "title":"The Antimatter Vault",
   "act":4,
   "trigger":"Own 14 Reactor Cores or reach 6 Ascensions",
   "unlocks":"Reactor Cores #17–18, Core Sovereign Relic. Vex physically joins the trio. Arch boon pool addition: Fever Keeper joins the Arch Question pool.",
   "mission":"Own 14 Reactor Cores or Ascend 6 times.",
   "reward":{
    "text":"2 Astral Shards + 60 Gems.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":60,
    "overclockMinutes":0,
    "astralShards":2
   },
   "storyCause":"Cryo-Bay B pops and Vex joins in person, so Core shells #17–18 and the Core Sovereign Relic unlock — he hands over the keys.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Fourteen Reactor Cores cataloged! Cores #17–18 unsealed, Core Sovereign Relic secured — and the shockwave popped Cryo-Bay B's door."
    },
    {
     "speaker":"Vex (On Foot.)",
     "line":"Freedom. …Did I really freeze myself wearing pajamas and bunny slippers? Nobody take a picture. And yes, the cactus survived. He has seniority over all of you."
    },
    {
     "speaker":"Lyra",
     "line":"Too late, Echo saved three screenshots. Welcome to the catwalk, Chief.” *(She holds out a wrench. Then, after a beat, a hug.)* “Now the truth. All of it."
    },
    {
     "speaker":"Vex",
     "line":"The truth: I tried to light all twenty Cores alone, in one night, to prove the Council wrong. It nearly took the valley with it. So I shut us down, staggered the restart across centuries, and froze myself here to face whoever was stubborn enough to try again. The Crown was never meant for one person, engineer. That's the whole design."
    }
   ],
   "storyboard":"**Panel 1** — Antimatter Vault floating between six laser prongs; fourteen shells on the spiral; Core #17–18 unsealing; Core Sovereign clicking into place; Cryo-Bay B's door swinging open behind. **Panel 2** — The pod opens on a thawed, awake Vex — thaw finished before the door opened — stepping out dry in striped pajamas and bunny slippers, hands on the pod frame, no frost on Vex, no cactus in hand; Echo-7's camera flash three times. **Panel 3** — Lyra offers a wrench, then a hug instead; Vex hugs back with the cactus held safely aside; Echo-7's curly antenna droops happily. **Panel 4** — Flashback in opening colors: young Vex alone at the controls, all twenty shells flaring, choosing the emergency lever; present Vex narrates from the panel's edge, small and honest. **Unlock card:** Cores #17–18, Core Sovereign, tiny bunny-slipper watermark.",
   "hook":"The final blueprint just changed. It has slots in it now — shaped like the crew.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":14
     },
     {
      "metric":"ascensionsCompleted",
      "op":">=",
      "value":6
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Trigger Fever 3 times",
    "rewardGems":24,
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
   "chapter":30,
   "id":"ch_30_bunny_slipper_tour",
   "title":"The Bunny Slipper Tour",
   "act":4,
   "trigger":"Own 15 Reactor Cores or earn 50T Sparks",
   "unlocks":"Vex's workshop corner in the Foundry background.",
   "mission":"Own 15 Reactor Cores.",
   "reward":{
    "text":"60 min of CPS + 65 Gems + 60m Overclock.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":65,
    "overclockMinutes":60,
    "astralShards":0
   },
   "storyCause":"Vex gives the tour, so his workshop corner unlocks in the Foundry — the set grows with the cast.",
   "dialogue":[
    {
     "speaker":"Vex",
     "line":"Freedom tour, kids! Cryo-Bay B, where I napped through three centuries. The workshop, where I hid the good blueprints inside the jokes. And this — this is Gerald's parking spot. He orbits. He doesn't park. I respect it."
    },
    {
     "speaker":"Lyra",
     "line":"Fifteen shells on the spiral, the Antimatter Vault floating, and our Chief Archivist is giving tours in bunny slippers. Echo, screenshots. For history."
    },
    {
     "speaker":"Echo-7",
     "line":"Archived. Also archived: Vex hugging the cactus, Vex reading the reactor nameplate twice, Vex crying at the bakery bread. The Story Archive is becoming a family album, Boss."
    },
    {
     "speaker":"Vex",
     "line":"Family. Huh. Three hundred years ago I locked these doors because I thought carrying the sky alone was the same as protecting it. Tour's over, kids. We've got a Crown to build — as a circle this time."
    }
   ],
   "storyboard":"**Panel 1** — Vex mid-tour, slippers first, cactus under one arm, gesturing at Cryo-Bay B like a museum. **Panel 2** — Fifteen shells on the spiral; Lyra and Echo-7 following with clipboard and camera flashes. **Panel 3** — Vex hugging the cactus; Gerald the wrench orbiting overhead with his paper flag. **Panel 4** — Crew together at the Crown blueprint, the throne sketch crossed out, a circle drawn in its place. **Unlock card:** Vex's workshop — *Family, technically.*",
   "hook":"Vex pinned a new note over the old ones: “Do not lick the Crown either. — V.”",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":15
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":50000000000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Catch 10 Surge Orbs by hand",
    "rewardGems":25,
    "gatesChapter":false,
    "metric":"surgeOrbsHandCaughtSinceChapterStart",
    "target":10,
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
   "chapter":31,
   "id":"ch_10_nebula",
   "title":"Stardust Tides",
   "act":4,
   "trigger":"Reach 7 Ascensions or earn 100T Sparks",
   "unlocks":"Celestial Crown generator tier.",
   "mission":"Ascend 7 times or earn 100T Sparks.",
   "reward":{
    "text":"3 Astral Shards + 70 Gems.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":70,
    "overclockMinutes":0,
    "astralShards":3
   },
   "storyCause":"Stardust tides prove the reactor's timing cycle is the metronome, so the Celestial Crown generator tier unlocks.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Nebula Harvesters are taking solar wind at full rate! Counters are into quadrillions. And the Celestial Crown generator tier just unsealed."
    },
    {
     "speaker":"Lyra",
     "line":"Remember when that reactor took twenty-five seconds to make a single Spark? Same spot, same painted smile. Still cycling. Still, according to the nameplate, management."
    },
    {
     "speaker":"Vex",
     "line":"One blueprint left in my secret binder, kids. But read the fine print I hid from the Council: the Crown needs a timing reference that was never shut down. A cycle the whole valley can follow."
    },
    {
     "speaker":"Echo-7",
     "line":"Boss. Every tower we've woken is pulsing on the reactor's cycle. It has been the metronome this entire time. I am vetoing any plan that moves or dismantles that unit. Rule #1, equipment clause."
    }
   ],
   "storyboard":"**Panel 1** — Nebula Harvesters sweeping stardust off orbit like cosmic vacuum cleaners, counters spinning Quadrillions, Celestial Crown silhouette unsealing above the roof. **Panel 2** — The reactor hall: the fixed reactor under its painted smile and nameplate, Lyra reading its timing gauge while stardust light falls through the high window — the smallest machine in the building, and the whole valley is timed by it. **Panel 3** — Vex unrolls the final blueprint; glowing fine print shows a timing slot at the Crown's center labeled *A CYCLE THE WHOLE VALLEY CAN FOLLOW — SIGNAL LINE TO THE REACTOR HALL*. **Panel 4** — Every Sister Tower on the horizon pulses on the reactor's cycle; Echo-7 stands before the rhythm map, manual open to Rule #1, timing slot visible.",
   "hook":"Nobody is moving that reactor. So how does a crown hold a timing cycle without taking the machine?",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"ascensionsCompleted",
      "op":">=",
      "value":7
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":100000000000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Trigger Fever 5 times",
    "rewardGems":25,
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
   },
   "ascensionCatchUp":"Cumulative catch-up is INTENTIONAL for Chapters 21-33: the Ascension-count path uses the lifetime ascensionsCompleted total, so if the player already meets it when the chapter starts, that path is already satisfied and the chapter can complete on the next active-play evaluation. This is declared design (catch-up for players who Ascended ahead of the story), not a cascade bug; Chapters 19 and 35/36/38/39 are the protected exceptions that additionally require ascensionAfterChapterStart."
  },
  {
   "chapter":32,
   "id":"ch_32_the_metronome",
   "title":"The Metronome",
   "act":4,
   "trigger":"Own 18 Reactor Cores or earn 500T Sparks",
   "unlocks":"Valley rhythm map in the Ops tab.",
   "mission":"Own 18 Reactor Cores, or earn 500T Sparks this chapter.",
   "reward":{
    "text":"60 min of CPS + 75 Gems + 90m Overclock.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":75,
    "overclockMinutes":90,
    "astralShards":0
   },
   "storyCause":"Every tower syncs to the reactor's timing cycle, so the valley rhythm map unlocks — the network is one instrument.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Eighteen shells cataloged. Valley rhythm map complete. Boss, I need you to see this: every Sister Tower we've woken is pulsing at the same tempo. It is not the Spire's tempo. It is the reactor's — Barnaby's cycle, from the hall.",
     "segments":[
      {
       "speaker":"Echo-7",
       "line":"Eighteen shells cataloged. Valley rhythm map complete. Boss, I need you to see this: every Sister Tower we've woken is pulsing at the same tempo. It is not the Spire's tempo. It is the reactor's — Barnaby's cycle, from the hall."
      }
     ]
    },
    {
     "speaker":"Lyra",
     "line":"The off-beat cycle. The thing everyone would've called broken. It has kept time for the whole valley since Chapter 3 and none of us heard it but the towers.",
     "segments":[
      {
       "speaker":"Lyra",
       "line":"The off-beat cycle. The thing everyone would've called broken. It has kept time for the whole valley since Chapter 3 and none of us heard it but the towers."
      }
     ]
    },
    {
     "speaker":"Vex",
     "line":"I designed the Crown with a timing slot and never told anyone why. A crown timed like a weapon gets shut down like a weapon. A crown timed to the cycle the valley already trusts… nobody shuts that down. Nobody can. It's already everyone's.",
     "segments":[
      {
       "speaker":"Vex",
       "line":"I designed the Crown with a timing slot and never told anyone why. A crown timed like a weapon gets shut down like a weapon. A crown timed to the cycle the valley already trusts… nobody shuts that down. Nobody can. It's already everyone's."
      }
     ]
    },
    {
     "speaker":"Lyra",
     "line":"Then nobody moves it, plugs it in, or uses it up. A signal line carries the cycle; the reactor stays in its hall. It keeps time, we hold the circle, and the valley dances. That's the design. Say it back, Echo.” **Echo-7:** “Rule #1, Boss. Protect the crew. The nameplate stays.",
     "segments":[
      {
       "speaker":"Lyra",
       "line":"Then nobody moves it, plugs it in, or uses it up. A signal line carries the cycle; the reactor stays in its hall. It keeps time, we hold the circle, and the valley dances. That's the design. Say it back, Echo."
      },
      {
       "speaker":"Echo-7",
       "line":"Rule #1, Boss. Protect the crew. The nameplate stays."
      }
     ]
    }
   ],
   "storyboard":"**Panel 1** — Valley rhythm map: every tower pulsing in one tempo, waveforms converging on one small off-beat cycle. **Panel 2** — The reactor hall: the fixed reactor, painted smile and nameplate, Lyra's hand resting on the timing gauge housing. **Panel 3** — Crown blueprint, timing slot glowing, a signal line drawn down to the reactor hall, Vex's hand resting beside it — not on it. **Panel 4** — Echo-7 stands before the rhythm map, manual open to Rule #1, as the horizon pulses in time. On the map, one tower's trace settles into the rhythm last of all. **Unlock card:** Rhythm map — *The cycle is the way.*",
   "hook":"Tower Four's pulse just synced to the reactor's cycle. She sent one word: “Finally.”",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":18
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":500000000000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Complete a Drone Expedition",
    "rewardGems":26,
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
   "chapter":33,
   "id":"ch_17_blackhole",
   "title":"Event Horizon Dynamo",
   "act":4,
   "trigger":"Reach 8 Ascensions or earn 1Qa Sparks",
   "unlocks":"Reactor Cores #19–20, the final two shells.",
   "mission":"Ascend 8 times or earn 1Qa Sparks.",
   "reward":{
    "text":"3 Astral Shards + 80 Gems.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":80,
    "overclockMinutes":0,
    "astralShards":3
   },
   "storyCause":"The pocket black hole is bolted down, so Core shells #19–20 unlock — the final nesting dolls.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Pocket black hole, double-bolted, contained. Eighteen shells on the spiral, and Cores #19 and #20 are unsealed — the final two to forge!"
    },
    {
     "speaker":"Echo-7",
     "line":"I preemptively drafted my robot will on a sticky note. Then I crossed it out. The Hawking radiation makes the workshop toasty, and I choose to be here. That's new for me."
    },
    {
     "speaker":"Vex",
     "line":"Eighteen Cores built, two ridiculous marvels left to forge: the nineteenth shell, then the Crown itself. And this time we build the Crown as a circle, not a throne. Every tower holds a key. Nobody lights it alone. Nobody shuts it down alone, either."
    },
    {
     "speaker":"Lyra",
     "line":"A crown nobody wears. A heart everybody holds. Vex, that's either genius or the soup talking. Either way — we're building it."
    }
   ],
   "storyboard":"**Panel 1** — Pocket black hole spinning in a hazard-striped frame, Lyra tightening the second bolt with theatrical confidence; eighteen shells gleaming; Core #19–20 silhouettes unsealing above. **Panel 2** — Echo-7 crosses out his sticky-note will, re-pins it as decoration, and warms his tiny hands at the Hawking radiation like a campfire. **Panel 3** — Vex redraws the Crown blueprint live: the Council's throne sketch crossed out, a circle held by many hands in its place; eighteen shells gleaming behind him. **Panel 4** — Crew around the Dynamo like a campfire, soup mugs in hand, as the black hole spits out a 300-year-old soup spoon into Vex's hands. **Unlock card:** Cores #19–20 orbiting a small accretion disk.",
   "hook":"The black hole just spat out a 300-year-old soup spoon. Vex is emotional about it.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"ascensionsCompleted",
      "op":">=",
      "value":8
     },
     {
      "metric":"activeSparksSinceChapterStart",
      "op":">=",
      "value":1000000000000000,
      "offlineCounts":false
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count and activeSparksSinceChapterStart excludes them. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Hold a 50 combo",
    "rewardGems":26,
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
   "chapter":34,
   "id":"ch_34_the_soup_spoon",
   "title":"The Soup Spoon",
   "act":4,
   "trigger":"Own 19 Reactor Cores",
   "unlocks":"Final blueprint slots revealed in the Story Archive.",
   "mission":"Own 19 Reactor Cores.",
   "reward":{
    "text":"60 min of CPS + 85 Gems + 90m Overclock.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":85,
    "overclockMinutes":90,
    "astralShards":0
   },
   "storyCause":"The soup spoon returns and the blueprint slots are crew-shaped, so the final blueprint unlocks in the Archive.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Nineteen shells. One to go. The pocket black hole just spat out a soup spoon and Vex is holding it like it's a wedding ring."
    },
    {
     "speaker":"Vex",
     "line":"This spoon stirred the last soup before the shutdown. I threw it in the singularity housing as a joke in 1726. Three hundred years later it comes back. Everything I hid in this place comes back, kids. That's the foundry's whole religion."
    },
    {
     "speaker":"Echo-7",
     "line":"Final blueprint update: the Crown's slots are crew-shaped. One for Lyra, one for Vex, one for me, one for every Sister Tower — and a timing slot that is, and I quote the blueprint, ‘already occupied.’"
    },
    {
     "speaker":"Lyra",
     "line":"Already occupied — by a timing cycle from a reactor hall. One shell left, crew. Then we light the sky the way it should've been lit the first time: together, in rhythm, with soup."
    }
   ],
   "storyboard":"**Panel 1** — Pocket black hole spitting out a 300-year-old soup spoon into Vex's hands; nineteen shells gleaming behind. **Panel 2** — Flashback inset: young Vex stirring soup, laughing, the night before the shutdown. **Panel 3** — Final blueprint: crew-shaped slots around a timing slot labeled *ALREADY OCCUPIED*, its signal line running down to the reactor hall. **Panel 4** — Crew around the Dynamo like a campfire, soup mugs in hand, one empty spiral slot glowing. **Unlock card:** Final blueprint — *Already occupied.*",
   "hook":"The empty slot's relay just knocked. Twice. On the reactor's timing cycle.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":19
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Catch 5 Surge Orbs by hand",
    "rewardGems":27,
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
   "chapter":35,
   "id":"ch_11_velocity",
   "title":"Full Throttle Spire",
   "act":4,
   "trigger":"Reach 9 Ascensions, with an Ascension after this chapter starts",
   "unlocks":"Research Row 8 capstone nodes. Arch boon pool addition: Soup's On joins the Arch Question pool.",
   "mission":"Ascend to 9 total Ascensions, with an Ascension after this chapter starts.",
   "reward":{
    "text":"4 Astral Shards + 90 Gems.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":90,
    "overclockMinutes":0,
    "astralShards":4
   },
   "storyCause":"The Ascension needle passes the Council's numbers, so Research Row 8 capstones unlock — past the redline are the capstones Vex locked away. Soup's On joins the Arch boon pool.",
   "dialogue":[
    {
     "speaker":"Vex",
     "line":"Look at that needle — nine Ascensions, past where the Council stopped painting numbers. Research Row 8, the capstones, wide open."
    },
    {
     "speaker":"Lyra",
     "line":"Shows what they knew. Research, Constellation stars, Vault Relics, twenty Cores in the making — we're pulling in the same direction."
    },
    {
     "speaker":"Echo-7",
     "line":"Nine Ascensions logged. What took days in week one takes minutes. I deleted my last protocol this morning. I kept the manual."
    },
    {
     "speaker":"Vex",
     "line":"Row 8 was my last drawer. I locked it because nobody should open it alone. Open it together."
    }
   ],
   "storyboard":"**Panel 1** — Extreme close-up: Ascension needle pinned beyond the last painted number, housing ticking with heat. **Panel 2** — The whole Spire as a band: Lyra conducting with two wrenches, machines as instruments, Constellation stars as stage lights, Relics glowing in their Vault slots. **Panel 3** — Echo-7 deletes his last protocol with a flourish, then writes *ECHO-7* on the manual's cover; curly antenna high; goal counters vaporizing behind him. **Panel 4** — Row 8 drawers open in sequence, each lit from inside; crew hands on the last drawer together. **Unlock card:** Row 8 capstones, opened together.",
   "hook":"Past the redline, the gauge has a mark that isn't in the manual. The needle is approaching it.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "allOf":[
       {
        "metric":"ascensionsCompleted",
        "op":">=",
        "value":9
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
   "predicateScope":"Evaluated only during active play; offline earnings never count. The single anyOf path is an allOf: ascensionsCompleted must reach the target AND at least one Ascension must be performed after this chapter starts. Mission card shows both conditions with live progress.",
   "secondaryObjective":{
    "objective":"Trigger Fever 3 times",
    "rewardGems":27,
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
   "idFrozen":"ch_11_velocity is a frozen chapter ID and must not be renamed."
  },
  {
   "chapter":36,
   "id":"ch_36_the_painted_star",
   "title":"The Painted Star",
   "act":4,
   "trigger":"Reach 10 Ascensions, with an Ascension after this chapter starts",
   "unlocks":"the painted-star stage.",
   "mission":"Ascend to 10 total Ascensions, with an Ascension after this chapter starts — the needle crosses Vex's painted star.",
   "reward":{
    "text":"60 min of CPS + 100 Gems + 120m Overclock.",
    "cpsMinutes":60,
    "flatSparks":0,
    "gems":100,
    "overclockMinutes":120,
    "astralShards":0
   },
   "storyCause":"The Ascension needle crosses Vex's painted star at ten Ascensions, so the painted-star stage unlocks.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Ten Ascensions. The needle just crossed the painted star."
    },
    {
     "speaker":"Vex",
     "line":"I painted that star at nineteen. The Council fined me for it. I told them it was a destination."
    },
    {
     "speaker":"Lyra",
     "line":"You aimed three hundred years out and we just arrived. How does it feel, Chief?"
    },
    {
     "speaker":"Vex",
     "line":"Quieter than I expected. Better. I get to watch the rest awake. With soup."
    }
   ],
   "storyboard":"**Panel 1** — Close on the Ascension gauge: needle trembling across a small hand-painted star, paint cracked with age. **Panel 2** — Vex's hand, steady, resting on the gauge housing; his young hand in flashback finishing the star's last point. **Panel 3** — Crew in the gauge room, soup mugs raised, nobody cheering — just watching the needle hold. **Panel 4** — Through the window, blue-spread sky with the ash still thinning - 0 real stars, no clear sky; the painted star's real counterpart stays reserved for Chapter 37. **Unlock card:** Painted-star stage — *A destination, not vandalism.*",
   "hook":"One generator left to build. The sky is holding its breath.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "allOf":[
       {
        "metric":"ascensionsCompleted",
        "op":">=",
        "value":10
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
   "predicateScope":"Evaluated only during active play; offline earnings never count. The single anyOf path is an allOf: ascensionsCompleted must reach the target AND at least one Ascension must be performed after this chapter starts. Mission card shows both conditions with live progress.",
   "secondaryObjective":{
    "objective":"Catch 10 Surge Orbs by hand",
    "rewardGems":28,
    "gatesChapter":false,
    "metric":"surgeOrbsHandCaughtSinceChapterStart",
    "target":10,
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
   "chapter":37,
   "id":"ch_19_crown_gen",
   "title":"Crown Among the Stars",
   "act":4,
   "trigger":"Own 1 Celestial Crown",
   "unlocks":"The sky clears completely; Vex's apology letter is sent to Sister Tower #4 and received — no reply yet, her signal-light face still annoyed; only the final Core trophy remains.",
   "mission":"Build 1 Celestial Crown.",
   "reward":{
    "text":"4 Astral Shards + 110 Gems.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":110,
    "overclockMinutes":0,
    "astralShards":4
   },
   "storyCause":"The Crown array unfolds and Vex finally sends the letter, so the clear sky and final trophy slot unlock — Tower Four has received it, and has not answered.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"The Celestial Crown array just unfolded like a golden halo — and Boss, the letter is sent. Tower #4 confirmed receipt, word for word: ‘Letter received. Reading.’ No smile on that signal-light yet. She is taking her time, and she has earned it."
    },
    {
     "speaker":"Lyra",
     "line":"Look at the horizon, Chief. Zero ash. Every spire sparkling. That's… that's the whole sky. I grew up thinking stars were a story old people told."
    },
    {
     "speaker":"Vex",
     "line":"Three centuries I carried that letter, engineer. Now it's in her hands, where it always belonged. One trophy left on the armory shelf: forge all twenty Reactor Cores and light the Celestial Crown Core."
    },
    {
     "speaker":"Echo-7",
     "line":"Boss. The final Core's hatch relay just knocked. Twice. On the reactor's timing cycle."
    }
   ],
   "storyboard":"**Panel 1** — Celestial Crown unfolding above the roof like a golden mechanical halo; a drone carrying Vex's sealed letter across the canyon, Tower #4's signal-light face still annoyed — receipt confirmed, no smile, no answer yet. **Panel 2** — Lyra and Vex on the roof edge, horizon to horizon: zero ash, every spire sparkling, real stars — the opening's painted-star angle, now real. **Panel 3** — Armory spiral with one empty glowing slot; Vex gesturing like a showman; Celestial Crown Core silhouette waiting, timing slot at its center. **Panel 4** — Close on the final Core's hatch, two pulse-rings rippling on the reactor's timing cycle; crew leaning in exactly as in Chapter 1, Panel 4 — same poses, full color. **Unlock card:** Celestial Crown under a clear sky, one empty spiral slot beside it.",
   "hook":"It knocked back in Chapter 1. Now it's asking to be let in.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"generatorsOwned",
      "op":">=",
      "value":1,
      "generatorId":"celestial_crown"
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count. Mission card shows the single anyOf path (own 1 Celestial Crown) with live progress.",
   "secondaryObjective":{
    "objective":"Trigger Fever 5 times",
    "rewardGems":28,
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
   "chapter":38,
   "id":"ch_38_apology_in_person",
   "title":"Apology, In Person",
   "act":4,
   "trigger":"Reach 11 Ascensions, with an Ascension after this chapter starts",
   "unlocks":"Tower Four reconciliation scene in the Story Archive.",
   "mission":"Ascend to 11 total Ascensions, with an Ascension after this chapter starts.",
   "reward":{
    "text":"5 Astral Shards + 125 Gems + 120m Overclock.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":125,
    "overclockMinutes":120,
    "astralShards":5
   },
   "storyCause":"Tower Four answers the letter Vex sent in Chapter 37 — apology accepted, signal-light smiling — so the reconciliation scene unlocks in the Archive.",
   "dialogue":[
    {
     "speaker":"Lyra",
     "line":"Eleven Ascensions. The Crown array unfolded, the sky cleared, and your letter's been sitting in Tower Four's hands since Chapter 37. In person, remember? Whatever she answers, you face it standing here.",
     "segments":[
      {
       "speaker":"Lyra",
       "line":"Eleven Ascensions. The Crown array unfolded, the sky cleared, and your letter's been sitting in Tower Four's hands since Chapter 37. In person, remember? Whatever she answers, you face it standing here."
      }
     ]
    },
    {
     "speaker":"Vex",
     "line":"I remember. I wrote that rule. Gerald, hold my slippers. …Kids, if she throws it back, she throws it back. I sent it. That's also a rule. I just made it up. It's a good rule.",
     "segments":[
      {
       "speaker":"Vex",
       "line":"I remember. I wrote that rule. Gerald, hold my slippers. …Kids, if she throws it back, she throws it back. I sent it. That's also a rule. I just made it up. It's a good rule."
      }
     ]
    },
    {
     "speaker":"Echo-7",
     "line":"Response incoming from Tower Four. Boss… she's read it. All of it. The signal-light just went soft — and gold.",
     "segments":[
      {
       "speaker":"Echo-7",
       "line":"Response incoming from Tower Four. Boss… she's read it. All of it. The signal-light just went soft — and gold."
      }
     ]
    },
    {
     "speaker":"Lyra",
     "line":"Read her reply, Echo.” **Echo-7:** “‘Apology accepted, old friend. Soup recipe received. Now finish the Crown — and this time, let us hold it with you.’",
     "segments":[
      {
       "speaker":"Lyra",
       "line":"Read her reply, Echo."
      },
      {
       "speaker":"Echo-7",
       "line":"‘Apology accepted, old friend. Soup recipe received. Now finish the Crown — and this time, let us hold it with you.’"
      }
     ]
    }
   ],
   "storyboard":"**Panel 1** — Vex standing at the canyon rail in his bunny slippers, Gerald the wrench holding his place beside him, facing Tower Four in person. **Panel 2** — The crew flanking Vex like an honor guard; Tower Four's signal-light still, reading. **Panel 3** — Her reply blinking across the canyon, valley lights below. **Panel 4** — Tower Four's signal-light face softening into a smile; her pulse syncing to the reactor's timing cycle. **Unlock card:** Apology accepted — *Let us hold it with you.*",
   "hook":"Every Sister Tower just answered at once. The whole valley is holding its breath.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "allOf":[
       {
        "metric":"ascensionsCompleted",
        "op":">=",
        "value":11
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
   "predicateScope":"Evaluated only during active play; offline earnings never count. The single anyOf path is an allOf: ascensionsCompleted must reach the target AND at least one Ascension must be performed after this chapter starts. Mission card shows both conditions with live progress.",
   "secondaryObjective":{
    "objective":"Complete a Drone Expedition",
    "rewardGems":29,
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
   },
   "rewardPreview":"hiddenUntilApologyDelivered",
   "rewardPreviewNote":"Named exception to the mission-card reward-preview law: Chapter 38 shows NO main reward preview on the mission card until after the apology is delivered (the reward itself is unchanged and is revealed on the unlock card). The secondary objective and its Gem reward stay visible small under the main objective."
  },
  {
   "chapter":39,
   "id":"ch_39_the_heart_slot",
   "title":"The Heart Slot",
   "act":4,
   "trigger":"Reach 12 Ascensions, with an Ascension after this chapter starts",
   "unlocks":"Celestial Crown Core preview; final Core hatch in the Foundry background.",
   "mission":"Ascend to 12 total Ascensions, with an Ascension after this chapter starts.",
   "reward":{
    "text":"5 Astral Shards + 150 Gems.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":150,
    "overclockMinutes":0,
    "astralShards":5
   },
   "storyCause":"The final hatch's relay knocks on the reactor's timing cycle, so the Celestial Crown Core preview unlocks.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Twelve Ascensions. The final Core's hatch is visible in the Foundry wall. Its relay is knocking. Twice. On the reactor's timing cycle, Boss, exactly as the tape said."
    },
    {
     "speaker":"Vex",
     "line":"Three hundred years ago I tried to light all twenty shells alone in one night to prove the Council wrong. It nearly took the valley with it. So I shut us down, staggered the restart across centuries, and froze myself here to face whoever was stubborn enough to try again."
    },
    {
     "speaker":"Lyra",
     "line":"And now the stubborn ones are here, the towers are awake, the sky is blue, and the timing slot is already fed by the smallest machine in the building — from its hall, where it stays. Nobody wears this crown, Vex. Everybody holds it."
    },
    {
     "speaker":"Echo-7",
     "line":"Final checklist: crew present, cactus budding — one small bud, helmet still on — Gerald orbiting, soup hot, Rule #1 in effect. Boss… whenever you're ready. The foundry is yours."
    }
   ],
   "storyboard":"**Panel 1** — Close on the final Core's hatch, two pulse-rings rippling on the reactor's timing cycle; crew leaning in exactly as in Chapter 1. **Panel 2** — Flashback in opening colors: young Vex alone at the controls, all twenty shells flaring, choosing the emergency lever. **Panel 3** — The Crown blueprint as a circle held by many hands, timing slot glowing at its center, signal line running down to the reactor hall. **Panel 4** — Crew together before the hatch in the reactor hall; behind them, in its one spot, the fixed reactor under its painted smile and nameplate, the desk cactus budding in its hazard helmet in the foreground. **Unlock card:** The Heart Slot — *Already occupied.*",
   "hook":"Forge the twentieth shell. Light the Crown. Together.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "allOf":[
       {
        "metric":"ascensionsCompleted",
        "op":">=",
        "value":12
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
   "predicateScope":"Evaluated only during active play; offline earnings never count. The single anyOf path is an allOf: ascensionsCompleted must reach the target AND at least one Ascension must be performed after this chapter starts. Mission card shows both conditions with live progress.",
   "secondaryObjective":{
    "objective":"Hold a 50 combo",
    "rewardGems":29,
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
   }
  },
  {
   "chapter":40,
   "id":"ch_12_eternal",
   "title":"Sovereign of the Spire",
   "act":4,
   "trigger":"Own all 20 Reactor Cores, or reach 14 Ascensions and 1Oc Sparks",
   "unlocks":"Story complete; endless Ascension continues with any Core look swappable.",
   "mission":"Own all 20 Reactor Cores — or Ascend 14 times and earn 1Oc Sparks.",
   "reward":{
    "text":"Sovereign of the Spire title + golden Crown Core skin + 200 Gems + 240m Overclock.",
    "cpsMinutes":0,
    "flatSparks":0,
    "gems":200,
    "overclockMinutes":240,
    "astralShards":0
   },
   "storyCause":"All twenty shells are forged and the Crown is held by everyone, so endless Ascension and Core-skin swapping unlock — the foundry is yours.",
   "dialogue":[
    {
     "speaker":"Echo-7",
     "line":"Twenty of twenty. Crown Core is lit. It looks like a second sun, Boss."
    },
    {
     "speaker":"Vex",
     "line":"I locked these doors in the dark because I tried to carry the sky alone. You did it with a crew. Tower Four sends their regards. The account is settled."
    },
    {
     "speaker":"Lyra",
     "line":"A wrench, a cactus, two friends, and a reactor that stayed exactly where it belongs. Nobody wears this crown. Everybody holds it."
    },
    {
     "speaker":"Echo-7",
     "line":"Directive logged. Keep the sky lit. Share it. Rest after an hour."
    }
   ],
   "storyboard":"**Panel 1** — Completed armory spiral, all twenty shells lit, Celestial Crown Core shining like a second sun; Echo-7 glowing, manual held high, curly antenna sparking happily. **Panel 2** — Vex on the catwalk addressing the valley, Sister Towers answering in rhythm, Tower #4's invoice joke arriving as a paper plane; flowered cactus in the foreground. **Panel 3** — The Crown as a circle of light held by many hands — Lyra, Vex, Echo-7's tiny arms, light-beams from every Sister Tower — its timing slot fed by a signal line from far below; Lyra's wrench still orbiting above. **Panel 4** — Midnight soup served at midnight under real stars; the crew toasts; the valley sparkles horizon to horizon, and below, in the reactor hall, the fixed reactor cycles on under its painted smile and MANAGEMENT nameplate, exactly where it has always been. **Unlock card:** Completed spiral — *Story complete. Keep Ascending.*",
   "hook":"Below, in the reactor hall, the cycle knocks twice. This time, you tap back first.",
   "offlineCanUnlock":false,
   "triggerPredicate":{
    "anyOf":[
     {
      "metric":"reactorCoresOwned",
      "op":">=",
      "value":20
     },
     {
      "allOf":[
       {
        "metric":"ascensionsCompleted",
        "op":">=",
        "value":14
       },
       {
        "metric":"activeSparksSinceChapterStart",
        "op":">=",
        "value":1000000000000000000000000000,
        "offlineCounts":false
       }
      ]
     }
    ]
   },
   "predicateScope":"Evaluated only during active play; offline earnings never count. Mission card must display every anyOf path with live progress.",
   "secondaryObjective":{
    "objective":"Catch 5 Surge Orbs by hand",
    "rewardGems":30,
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
  }
 ],
 "generators":[
  {
   "id":"pulse_core",
   "name":"Pulse Core",
   "baseCost":25,
   "growth":1.2,
   "baseCps":0.04,
   "gateChapter":1
  },
  {
   "id":"prism_turbine",
   "name":"Prism Turbine",
   "baseCost":850,
   "growth":1.21,
   "baseCps":0.9,
   "gateChapter":3
  },
  {
   "id":"flux_loom",
   "name":"Flux Loom",
   "baseCost":32000,
   "growth":1.22,
   "baseCps":7.2,
   "gateChapter":7
  },
  {
   "id":"chrono_dynamo",
   "name":"Chrono Dynamo",
   "baseCost":1600000,
   "growth":1.23,
   "baseCps":60,
   "gateChapter":9
  },
  {
   "id":"astral_condenser",
   "name":"Astral Condenser",
   "baseCost":95000000,
   "growth":1.24,
   "baseCps":480,
   "gateChapter":13
  },
  {
   "id":"singularity_array",
   "name":"Singularity Array",
   "baseCost":350000000000,
   "growth":1.25,
   "baseCps":60000,
   "gateChapter":17
  },
  {
   "id":"quantum_forge",
   "name":"Quantum Forge",
   "baseCost":1200000000000000,
   "growth":1.26,
   "baseCps":20000000,
   "gateChapter":21
  },
  {
   "id":"nebula_harvester",
   "name":"Nebula Harvester",
   "baseCost":4e+19,
   "growth":1.27,
   "baseCps":60000000000.0,
   "gateChapter":27
  },
  {
   "id":"celestial_crown",
   "name":"Celestial Crown",
   "baseCost":8e+24,
   "growth":1.28,
   "baseCps":2400000000000.0,
   "gateChapter":31
  }
 ],
 "generatorMilestones":[
  10,
  25,
  50,
  100,
  150,
  200,
  300,
  450,
  650,
  1000
 ],
 "milestoneMultiplier":1.25,
 "reactorCores":[
  {
   "n":1,
   "id":"core_01_iron",
   "name":"Scrap Iron Boiler",
   "cost":0,
   "tapPct":0,
   "cpsPct":0,
   "feverPct":0,
   "gateChapter":1
  },
  {
   "n":2,
   "id":"core_02_copper",
   "name":"Copper Coil Vat",
   "cost":250,
   "tapPct":10,
   "cpsPct":8,
   "feverPct":0,
   "gateChapter":3
  },
  {
   "n":3,
   "id":"core_03_hazard",
   "name":"Hazard Drum Core",
   "cost":2500,
   "tapPct":15,
   "cpsPct":12,
   "feverPct":5,
   "gateChapter":3
  },
  {
   "n":4,
   "id":"core_04_coolant",
   "name":"Coolant Pipe Kettle",
   "cost":25000,
   "tapPct":20,
   "cpsPct":15,
   "feverPct":10,
   "gateChapter":7
  },
  {
   "n":5,
   "id":"core_05_turbine",
   "name":"Blower Turbine Core",
   "cost":250000,
   "tapPct":25,
   "cpsPct":20,
   "feverPct":10,
   "gateChapter":7
  },
  {
   "n":6,
   "id":"core_06_prism",
   "name":"Prism Crystal Cell",
   "cost":2500000,
   "tapPct":30,
   "cpsPct":25,
   "feverPct":15,
   "gateChapter":11
  },
  {
   "n":7,
   "id":"core_07_deuterium",
   "name":"Heavy-Water Tank",
   "cost":30000000,
   "tapPct":35,
   "cpsPct":30,
   "feverPct":15,
   "gateChapter":11
  },
  {
   "n":8,
   "id":"core_08_chrono",
   "name":"Chrono-Gyro Core",
   "cost":400000000,
   "tapPct":45,
   "cpsPct":40,
   "feverPct":20,
   "gateChapter":11
  },
  {
   "n":9,
   "id":"core_09_maglev",
   "name":"Mag-Lock Toroid",
   "cost":6000000000,
   "tapPct":55,
   "cpsPct":50,
   "feverPct":25,
   "gateChapter":15
  },
  {
   "n":10,
   "id":"core_10_thunder",
   "name":"Tesla Storm Pylon",
   "cost":180000000000,
   "tapPct":70,
   "cpsPct":60,
   "feverPct":30,
   "gateChapter":15
  },
  {
   "n":11,
   "id":"core_11_isotope",
   "name":"Isotope Clover Core",
   "cost":6000000000000.0,
   "tapPct":85,
   "cpsPct":75,
   "feverPct":35,
   "gateChapter":19
  },
  {
   "n":12,
   "id":"core_12_tokamak",
   "name":"Tokamak Cage Reactor",
   "cost":200000000000000.0,
   "tapPct":100,
   "cpsPct":90,
   "feverPct":40,
   "gateChapter":19
  },
  {
   "n":13,
   "id":"core_13_vortex",
   "name":"Cyclone Plasma Core",
   "cost":6500000000000000.0,
   "tapPct":120,
   "cpsPct":105,
   "feverPct":45,
   "gateChapter":21
  },
  {
   "n":14,
   "id":"core_14_antimatter",
   "name":"Antimatter Vault",
   "cost":3e+17,
   "tapPct":140,
   "cpsPct":125,
   "feverPct":50,
   "gateChapter":21
  },
  {
   "n":15,
   "id":"core_15_pulsar",
   "name":"Neutron Pulsar Core",
   "cost":9e+18,
   "tapPct":165,
   "cpsPct":145,
   "feverPct":60,
   "gateChapter":23
  },
  {
   "n":16,
   "id":"core_16_singularity",
   "name":"Black-Hole Dynamo",
   "cost":2.5e+20,
   "tapPct":195,
   "cpsPct":175,
   "feverPct":70,
   "gateChapter":23
  },
  {
   "n":17,
   "id":"core_17_quantum",
   "name":"Quantum Lattice Sphere",
   "cost":6.5e+21,
   "tapPct":230,
   "cpsPct":210,
   "feverPct":80,
   "gateChapter":29
  },
  {
   "n":18,
   "id":"core_18_nebula",
   "name":"Nebula Heart Core",
   "cost":1.8e+23,
   "tapPct":270,
   "cpsPct":250,
   "feverPct":95,
   "gateChapter":29
  },
  {
   "n":19,
   "id":"core_19_supernova",
   "name":"Supernova Forge",
   "cost":1e+25,
   "tapPct":320,
   "cpsPct":300,
   "feverPct":115,
   "gateChapter":33
  },
  {
   "n":20,
   "id":"core_20_eternal",
   "name":"Celestial Crown Core",
   "cost":6e+26,
   "tapPct":400,
   "cpsPct":380,
   "feverPct":150,
   "gateChapter":33
  }
 ],
 "ascension":{
  "thresholdBase":1000000000,
  "thresholdGrowth":8,
  "surgeBase":1.95,
  "shardFormula":"2 + prestigeCount + floor((runSparks/threshold)^(1/2.6) * bonuses)",
  "constellationTotalCost":672,
  "shardFormulaStructured":{
   "expression":"pendingShards = 2 + prestigeCount + floor(pow(runSparks / threshold, 1/2.6) * bonuses)",
   "base":2,
   "plusPrestigeCount":true,
   "prestigeCount":{
    "field":"ascensionsCompleted",
    "meaning":"Ascensions already completed before this one"
   },
   "runSparks":{
    "field":"runActiveSparks",
    "meaning":"Sparks earned in the current run"
   },
   "threshold":{
    "expression":"threshold = 1000000000 * 8^prestigeCount",
    "base":1000000000,
    "growth":8,
    "fields":[
     "thresholdBase",
     "thresholdGrowth",
     "prestigeCount"
    ]
   },
   "ratio":{
    "expression":"runSparks / threshold",
    "fields":[
     "runActiveSparks",
     "threshold"
    ]
   },
   "exponent":"1/2.6",
   "exponentValue":0.38461538461538464,
   "bonuses":{
    "expression":"bonuses = (1 + 0.25*ast_shard_resonanceLevel) * (1 + 0.15*relic_astral_compassLevel)",
    "sources":[
     {
      "id":"ast_shard_resonance",
      "pctPerLevel":25
     },
     {
      "id":"relic_astral_compass",
      "pctPerLevel":15
     }
    ],
    "fields":[
     "constellationLevels.ast_shard_resonance",
     "relicLevels.relic_astral_compass"
    ]
   },
   "floor":{
    "appliesTo":"pow(runSparks / threshold, 1/2.6) * bonuses",
    "expression":"floor(pow(runSparks / threshold, 1/2.6) * bonuses)"
   },
   "fields":[
    "ascensionsCompleted",
    "runActiveSparks",
    "thresholdBase",
    "thresholdGrowth",
    "constellationLevels.ast_shard_resonance",
    "relicLevels.relic_astral_compass"
   ],
   "note":"prestigeCount is Ascensions already completed before this one; first threshold Ascension (prestigeCount 0, ratio 1, bonuses 1) pays 2+0+floor(1)=3."
  },
  "constellationRounding":"per-level round(baseShards * costScale^(level-1)); total 672 Shards (exact unrounded 672.09)",
  "surgeFormula":"surge = 1.95^prestigeCount * (1 + 0.06*totalShardsEarned) * (1 + sum bonusPct), where sum bonusPct = 0.08*relic_surge_magnetLevel + 0.12*cat_surge_acceleratorLevel + 0.15*cat_singularity_surgeLevel + 0.10*ast_surge_engineLevel + 0.12*ast_hyper_surgeLevel",
  "surgeStructured":{
   "base":1.95,
   "exponent":"prestigeCount",
   "shardTerm":{
    "coefficient":0.06,
    "metric":"totalShardsEarned",
    "expression":"0.06*totalShardsEarned"
   },
   "bonusStacking":{
    "rule":"additive inside one (1 + sum bonusPct) factor; bonus sources never multiply each other",
    "expression":"1 + sum(bonusPctPerLevel/100 * level) over surgeBonusSources",
    "sources":[
     {
      "id":"relic_surge_magnet",
      "kind":"relic",
      "bonusPctPerLevel":8,
      "maxLevel":5,
      "levelField":"relicLevels.relic_surge_magnet"
     },
     {
      "id":"cat_surge_accelerator",
      "kind":"research",
      "bonusPctPerLevel":12,
      "maxLevel":4,
      "levelField":"researchLevels.cat_surge_accelerator"
     },
     {
      "id":"cat_singularity_surge",
      "kind":"research",
      "bonusPctPerLevel":15,
      "maxLevel":3,
      "levelField":"researchLevels.cat_singularity_surge"
     },
     {
      "id":"ast_surge_engine",
      "kind":"constellation",
      "bonusPctPerLevel":10,
      "maxLevel":5,
      "levelField":"constellationLevels.ast_surge_engine"
     },
     {
      "id":"ast_hyper_surge",
      "kind":"constellation",
      "bonusPctPerLevel":12,
      "maxLevel":4,
      "levelField":"constellationLevels.ast_hyper_surge"
     }
    ]
   },
   "formula":"surge = 1.95^prestigeCount * (1 + 0.06*totalShardsEarned) * (1 + sum bonusPct), where sum bonusPct = 0.08*relic_surge_magnetLevel + 0.12*cat_surge_acceleratorLevel + 0.15*cat_singularity_surgeLevel + 0.10*ast_surge_engineLevel + 0.12*ast_hyper_surgeLevel",
   "note":"prestigeCount = Ascensions already completed; totalShardsEarned = lifetime Astral Shards earned (spent or not). Every Ascension-surge bonus (Relic/Research/Constellation) stacks additively as percentage points inside the single (1 + sum bonusPct) factor — e.g. Surge Magnet 5 (+40%) and Surge Engine 5 (+50%) together give x1.90 from bonuses, not 1.40x1.50."
  },

<!-- END game-data PART 2 BODY -->
