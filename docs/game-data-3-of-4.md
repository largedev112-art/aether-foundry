# Aether Foundry — game-data part 3 of 4

Current spec only: detailed pixel art (Tyler-approved Dec 17, 2026), Barnaby prop law, 302 PNGs, numbers dataVersion 47 (1,841 mission Gems / 32 Shards). Store this part; do not build, summarize, or rewrite anything until the build prompt. Reassembly: strip this header and the BEGIN/END markers, then concatenate parts 1-4 in order to recover the complete game-data exactly (306760 characters). Token rule: short replies; stop at a safe checkpoint and report done vs remaining if running low.

<!-- BEGIN game-data PART 3 BODY -->
  "cascadeRule":"Cumulative catch-up is INTENTIONAL for Chapters 21-33: the Ascension-count path uses the lifetime ascensionsCompleted total, so if the player already meets it when the chapter starts, that path is already satisfied and the chapter can complete on the next active-play evaluation. This is declared design (catch-up for players who Ascended ahead of the story), not a cascade bug; Chapters 19 and 35/36/38/39 are the protected exceptions that additionally require ascensionAfterChapterStart. Chapter 19 requires ascensionAfterChapterStart to protect the Vex reveal; Chapters 35/36/38/39 likewise. Chapter 40 keeps its own allOf form."
 },
 "offline":{
  "baseCapMinutes":5,
  "hardCapMinutes":60,
  "timerLevels":11,
  "minutesPerLevel":5,
  "baseEfficiency":0.2,
  "maxEfficiency":1.0,
  "earns":"sparksOnly",
  "canUnlockChapters":false,
  "countsTowardTriggers":false,
  "capFormula":"capMinutes = 5 + 5*timerLevel, timerLevel 0..11, hard max 60",
  "overflowToEfficiency":{
   "rule":"Offline-cap bonuses (auto_offline_cap Offline Timer, ast_chronometer Offline Chronometer, relic_offline_vault Deep Battery, arch_boon_long_shift Long Shift) can only bring the cap up to the 60-minute hard maximum. Any cap bonus beyond 60 minutes converts to offline efficiency instead; the cap itself never moves.",
   "hardCapMinutes":60,
   "overflowTarget":"offlineEfficiency",
   "overflowEfficiencyPctPointsPerExcessEquivalent":2,
   "formula":"overflowEfficiencyPctPoints = 2 * excessEquivalents, where excessEquivalents = sum over the four sources of (source cap minutes beyond the 60-minute hard cap / source minutes per level-or-boon), allocating cap minutes in the order auto_offline_cap (+5m/level), ast_chronometer (+10m/level), relic_offline_vault (+10m/level), arch_boon_long_shift (+15m, one boon = one equivalent). A fully excess level/boon therefore grants +2 percentage points of offline efficiency; a partially excess level grants the same fraction of +2. Total offline efficiency is still capped at maxEfficiency (100%).",
   "sources":[
    {
     "id":"auto_offline_cap",
     "minutesPerLevel":5,
     "overflowEfficiencyPctPointsPerExcessLevel":2
    },
    {
     "id":"ast_chronometer",
     "minutesPerLevel":10,
     "overflowEfficiencyPctPointsPerExcessLevel":2
    },
    {
     "id":"relic_offline_vault",
     "minutesPerLevel":10,
     "overflowEfficiencyPctPointsPerExcessLevel":2
    },
    {
     "id":"arch_boon_long_shift",
     "minutesPerBoon":15,
     "overflowEfficiencyPctPointsPerExcessBoon":2
    }
   ],
   "appliesTo":[
    "auto_offline_cap",
    "ast_chronometer",
    "relic_offline_vault",
    "arch_boon_long_shift"
   ]
  },
  "expeditionTimers":"Expedition timers may finish while the game is closed, but an expedition only counts and can only be claimed in person during active play: on return it sits finished-and-unclaimed, and its rewards, postcard and every completion counter (Chapter 10 trigger, secondary objectives, Valley Board daily job) advance only at the moment the player claims it in the game. Offline time itself never completes, counts or claims an expedition."
 },
 "relics":{
  "costScalingPerLevel":1.7,
  "items":[
   {
    "id":"relic_prism_lens",
    "name":"Prism Lens",
    "baseGems":10,
    "maxLevel":6,
    "gateChapter":5,
    "effect":"+15% Tap/level",
    "effectStructured":[
     {
      "stat":"tapPower",
      "op":"addPct",
      "valuePerLevel":15,
      "unit":"percent"
     }
    ],
    "effectNote":"effect is the player-facing label (bible prose); effectStructured is the machine form, per level."
   },
   {
    "id":"relic_harmonic_coil",
    "name":"Harmonic Coil",
    "baseGems":12,
    "maxLevel":6,
    "gateChapter":5,
    "effect":"+12% global CPS/level",
    "effectStructured":[
     {
      "stat":"globalCps",
      "op":"addPct",
      "valuePerLevel":12,
      "unit":"percent"
     }
    ],
    "effectNote":"effect is the player-facing label (bible prose); effectStructured is the machine form, per level."
   },
   {
    "id":"relic_orb_crown",
    "name":"Surge Amplifier",
    "baseGems":16,
    "maxLevel":5,
    "gateChapter":5,
    "effect":"+15% Orb and Expedition Sparks/level",
    "effectStructured":[
     {
      "stat":"orbSparks",
      "op":"addPct",
      "valuePerLevel":15,
      "unit":"percent"
     },
     {
      "stat":"expeditionSparks",
      "op":"addPct",
      "valuePerLevel":15,
      "unit":"percent"
     }
    ],
    "effectNote":"effect is the player-facing label (bible prose); effectStructured is the machine form, per level."
   },
   {
    "id":"relic_tap_capacitor",
    "name":"Kinetic Fist",
    "baseGems":18,
    "maxLevel":5,
    "gateChapter":11,
    "effect":"+25% Tap/level",
    "effectStructured":[
     {
      "stat":"tapPower",
      "op":"addPct",
      "valuePerLevel":25,
      "unit":"percent"
     }
    ],
    "effectNote":"effect is the player-facing label (bible prose); effectStructured is the machine form, per level."
   },
   {
    "id":"relic_astral_compass",
    "name":"Astral Compass",
    "baseGems":20,
    "maxLevel":5,
    "gateChapter":5,
    "effect":"+15% Shards on Ascension/level",
    "effectStructured":[
     {
      "stat":"shardsOnAscension",
      "op":"addPct",
      "valuePerLevel":15,
      "unit":"percent"
     }
    ],
    "effectNote":"effect is the player-facing label (bible prose); effectStructured is the machine form, per level."
   },
   {
    "id":"relic_fever_core",
    "name":"Thermal Heart",
    "baseGems":22,
    "maxLevel":5,
    "gateChapter":15,
    "effect":"+0.40x Fever multiplier and +2s Fever duration/level",
    "effectStructured":[
     {
      "stat":"feverMultiplier",
      "op":"add",
      "valuePerLevel":0.4,
      "unit":"x"
     },
     {
      "stat":"feverDuration",
      "op":"add",
      "valuePerLevel":2,
      "unit":"seconds"
     }
    ],
    "effectNote":"effect is the player-facing label (bible prose); effectStructured is the machine form, per level."
   },
   {
    "id":"relic_surge_magnet",
    "name":"Surge Magnet",
    "baseGems":24,
    "maxLevel":5,
    "gateChapter":5,
    "effect":"+8% Ascension surge/level",
    "effectStructured":[
     {
      "stat":"ascensionSurgeBonusPct",
      "op":"addPctPoints",
      "valuePerLevel":8,
      "unit":"percentagePoints"
     }
    ],
    "effectNote":"effect is the player-facing label (bible prose); effectStructured is the machine form, per level.",
    "surgeStacking":"Additive percentage points inside surge (1 + sum bonusPct); see ascension.surgeStructured.bonusStacking."
   },
   {
    "id":"relic_offline_vault",
    "name":"Deep Battery",
    "baseGems":26,
    "maxLevel":4,
    "gateChapter":23,
    "effect":"+10% offline efficiency/level and +10m toward the offline cap/level (never past the 60-minute hard cap; excess converts to +2% efficiency/level)",
    "effectStructured":[
     {
      "stat":"offlineEfficiency",
      "op":"addPctPoints",
      "valuePerLevel":10,
      "unit":"percent"
     },
     {
      "stat":"offlineCapMinutes",
      "op":"add",
      "valuePerLevel":10,
      "unit":"minutes"
     },
     {
      "stat":"offlineCapOverflowEfficiency",
      "op":"addPctPoints",
      "valuePerLevel":2,
      "unit":"percent",
      "condition":"per level whose +10m would exceed the 60-minute hard cap (see offline.overflowToEfficiency)"
     }
    ],
    "effectNote":"effect is the player-facing label (bible prose); effectStructured is the machine form, per level."
   },
   {
    "id":"relic_core_crown",
    "name":"Core Sovereign",
    "baseGems":34,
    "maxLevel":4,
    "gateChapter":29,
    "effect":"+3% global CPS per owned Core/level",
    "effectStructured":[
     {
      "stat":"globalCpsPerOwnedCore",
      "op":"addPct",
      "valuePerLevel":3,
      "unit":"percentPerOwnedCore"
     }
    ],
    "effectNote":"effect is the player-facing label (bible prose); effectStructured is the machine form, per level."
   }
  ],
  "rounding":"per-level ceil(baseGems * 1.7^(level-1)); maxing all 9 Relics = 3261 Gems"
 },
 "contracts":{
  "repeatable":true,
  "repeatTargetMultiplier":1.5,
  "repeatGemBonusCap":10,
  "items":[
   {
    "id":"con_taps",
    "name":"Hands-On Warmup",
    "target":"300 taps",
    "gems":3,
    "overclockMinutes":10,
    "gateChapter":1,
    "targetMetric":"taps",
    "targetAmount":300,
    "repeatRule":"targetAmount * repeatTargetMultiplier^(completions), rounded up; counted during active play only",
    "repeatGemPerRepeat":1
   },
   {
    "id":"con_upgrades",
    "name":"Workshop Tune-Up",
    "target":"50 upgrades",
    "gems":4,
    "overclockMinutes":15,
    "gateChapter":1,
    "targetMetric":"upgradesPurchased",
    "targetAmount":50,
    "repeatRule":"targetAmount * repeatTargetMultiplier^(completions), rounded up; counted during active play only",
    "repeatGemPerRepeat":1
   },
   {
    "id":"con_orbs",
    "name":"Orb Catcher",
    "target":"5 Surge Orbs",
    "gems":5,
    "overclockMinutes":15,
    "gateChapter":5,
    "targetMetric":"surgeOrbsCaught",
    "targetAmount":5,
    "repeatRule":"targetAmount * repeatTargetMultiplier^(completions), rounded up; counted during active play only",
    "repeatGemPerRepeat":1
   },
   {
    "id":"con_fevers",
    "name":"Full Overdrive",
    "target":"4 Fevers",
    "gems":6,
    "overclockMinutes":20,
    "gateChapter":5,
    "targetMetric":"feversTriggered",
    "targetAmount":4,
    "repeatRule":"targetAmount * repeatTargetMultiplier^(completions), rounded up; counted during active play only",
    "repeatGemPerRepeat":1
   },
   {
    "id":"con_tap_blitz",
    "name":"Kinetic Storm",
    "target":"1500 taps",
    "gems":10,
    "overclockMinutes":30,
    "gateChapter":11,
    "targetMetric":"taps",
    "targetAmount":1500,
    "repeatRule":"targetAmount * repeatTargetMultiplier^(completions), rounded up; counted during active play only",
    "repeatGemPerRepeat":1
   },
   {
    "id":"con_upgrade_spree",
    "name":"Mass Expansion",
    "target":"200 upgrades",
    "gems":14,
    "overclockMinutes":40,
    "gateChapter":11,
    "targetMetric":"upgradesPurchased",
    "targetAmount":200,
    "repeatRule":"targetAmount * repeatTargetMultiplier^(completions), rounded up; counted during active play only",
    "repeatGemPerRepeat":1
   },
   {
    "id":"con_fever_marathon",
    "name":"Thermal Endurance",
    "target":"15 Fevers",
    "gems":16,
    "overclockMinutes":45,
    "gateChapter":11,
    "targetMetric":"feversTriggered",
    "targetAmount":15,
    "repeatRule":"targetAmount * repeatTargetMultiplier^(completions), rounded up; counted during active play only",
    "repeatGemPerRepeat":1
   }
  ],
  "repeatGemPerRepeat":1,
  "repeatRule":"After first completion a Contract repeats: target x1.5 per repeat, +1 Gem per repeat (repeatGemPerRepeat) capped at +10 bonus Gems (repeatGemBonusCap)."
 },
 "expeditions":{
  "oneActiveAtATime":true,
  "routeCooldownEqualsDuration":true,
  "items":[
   {
    "id":"exp_scout",
    "name":"Valley Scout Run",
    "minutes":3,
    "cpsSeconds":45,
    "gems":1,
    "shards":0,
    "minAscensions":0
   },
   {
    "id":"exp_rift",
    "name":"Canyon Mine",
    "minutes":15,
    "cpsSeconds":240,
    "gems":2,
    "shards":0,
    "minAscensions":0
   },
   {
    "id":"exp_astral",
    "name":"High-Sky Starfall",
    "minutes":60,
    "cpsSeconds":1200,
    "gems":6,
    "shards":1,
    "minAscensions":1
   },
   {
    "id":"exp_nebula",
    "name":"Nebula Skimmer",
    "minutes":180,
    "cpsSeconds":3600,
    "gems":24,
    "shards":2,
    "minAscensions":2
   },
   {
    "id":"exp_void",
    "name":"Deep Void Relay",
    "minutes":480,
    "cpsSeconds":10800,
    "gems":160,
    "shards":5,
    "minAscensions":4
   },
   {
    "id":"exp_eternity",
    "name":"Celestial Crown Run",
    "minutes":960,
    "cpsSeconds":25200,
    "gems":360,
    "shards":12,
    "minAscensions":6
   }
  ],
  "offlineRule":"Expedition timers may finish while the game is closed, but an expedition only counts and can only be claimed in person during active play: on return it sits finished-and-unclaimed, and its rewards, postcard and every completion counter (Chapter 10 trigger, secondary objectives, Valley Board daily job) advance only at the moment the player claims it in the game. Offline time itself never completes, counts or claims an expedition.",
  "claimRule":"claimInPersonActivePlayOnly"
 },
 "achievements":{
  "total":38,
  "gemTotal":461,
  "items":[
   {
    "id":"ach_1",
    "name":"First Spark",
    "category":"Production",
    "metric":"lifetimeActiveSparks",
    "threshold":100,
    "gems":2,
    "productionPercent":1
   },
   {
    "id":"ach_2",
    "name":"A Working Hum",
    "category":"Production",
    "metric":"peakCps",
    "threshold":10,
    "gems":3,
    "productionPercent":1
   },
   {
    "id":"ach_3",
    "name":"First Million",
    "category":"Production",
    "metric":"lifetimeActiveSparks",
    "threshold":1000000,
    "gems":5,
    "productionPercent":1
   },
   {
    "id":"ach_4",
    "name":"Ten Thousand a Second",
    "category":"Production",
    "metric":"peakCps",
    "threshold":10000,
    "gems":7,
    "productionPercent":1
   },
   {
    "id":"ach_5",
    "name":"The Billion-Spark Gate",
    "category":"Production",
    "metric":"lifetimeActiveSparks",
    "threshold":1000000000,
    "gems":10,
    "productionPercent":1
   },
   {
    "id":"ach_6",
    "name":"A Respectable Roar",
    "category":"Production",
    "metric":"peakCps",
    "threshold":10000000,
    "gems":14,
    "productionPercent":1
   },
   {
    "id":"ach_7",
    "name":"Trillion, Logged Quietly",
    "category":"Production",
    "metric":"lifetimeActiveSparks",
    "threshold":1000000000000,
    "gems":20,
    "productionPercent":1
   },
   {
    "id":"ach_8",
    "name":"The Valley Notices",
    "category":"Production",
    "metric":"peakCps",
    "threshold":100000000000,
    "gems":29,
    "productionPercent":1
   },
   {
    "id":"ach_9",
    "name":"More Light Than Ash",
    "category":"Production",
    "metric":"lifetimeActiveSparks",
    "threshold":1000000000000000000000000,
    "gems":40,
    "productionPercent":1
   },
   {
    "id":"ach_10",
    "name":"Ten Little Heartbeats",
    "category":"Expansion",
    "metric":"maxPulseCoresOwnedAtOnce",
    "threshold":10,
    "gems":2,
    "productionPercent":1
   },
   {
    "id":"ach_11",
    "name":"Three Kinds of Machine",
    "category":"Expansion",
    "metric":"generatorTiersUnlocked",
    "threshold":3,
    "gems":3,
    "productionPercent":1
   },
   {
    "id":"ach_12",
    "name":"Four Shells on the Wall",
    "category":"Expansion",
    "metric":"reactorCoresOwned",
    "threshold":4,
    "gems":5,
    "productionPercent":1
   },
   {
    "id":"ach_13",
    "name":"Half the Workshop",
    "category":"Expansion",
    "metric":"generatorTiersUnlocked",
    "threshold":6,
    "gems":7,
    "productionPercent":1
   },
   {
    "id":"ach_14",
    "name":"Eight Shells, No Apologies Yet",
    "category":"Expansion",
    "metric":"reactorCoresOwned",
    "threshold":8,
    "gems":10,
    "productionPercent":1
   },
   {
    "id":"ach_15",
    "name":"Every Tier Awake",
    "category":"Expansion",
    "metric":"generatorTiersUnlocked",
    "threshold":9,
    "gems":14,
    "productionPercent":1
   },
   {
    "id":"ach_16",
    "name":"Twelve Shells",
    "category":"Expansion",
    "metric":"reactorCoresOwned",
    "threshold":12,
    "gems":20,
    "productionPercent":1
   },
   {
    "id":"ach_17",
    "name":"Sixteen Shells",
    "category":"Expansion",
    "metric":"reactorCoresOwned",
    "threshold":16,
    "gems":29,
    "productionPercent":1
   },
   {
    "id":"ach_18",
    "name":"Twenty, Held by Many Hands",
    "category":"Expansion",
    "metric":"reactorCoresOwned",
    "threshold":20,
    "gems":40,
    "productionPercent":1
   },
   {
    "id":"ach_19",
    "name":"Hands-On",
    "category":"Dedication",
    "metric":"totalTaps",
    "threshold":1000,
    "gems":2,
    "productionPercent":1
   },
   {
    "id":"ach_20",
    "name":"End of the First Shift",
    "category":"Dedication",
    "metric":"chaptersCompleted",
    "threshold":10,
    "gems":2,
    "productionPercent":1
   },
   {
    "id":"ach_21",
    "name":"Ten Hours on Shift",
    "category":"Dedication",
    "metric":"activePlayMinutes",
    "threshold":600,
    "gems":3,
    "productionPercent":1
   },
   {
    "id":"ach_22",
    "name":"The Board Is Never Empty",
    "category":"Dedication",
    "metric":"contractsCompleted",
    "threshold":10,
    "gems":4,
    "productionPercent":1
   },
   {
    "id":"ach_23",
    "name":"Postcards Received",
    "category":"Dedication",
    "metric":"expeditionsCompleted",
    "threshold":10,
    "gems":5,
    "productionPercent":1
   },
   {
    "id":"ach_24",
    "name":"A Week of Deliveries",
    "category":"Dedication",
    "metric":"dailyDropsClaimed",
    "threshold":7,
    "gems":7,
    "productionPercent":1
   },
   {
    "id":"ach_25",
    "name":"Halfway Up the Spire",
    "category":"Dedication",
    "metric":"chaptersCompleted",
    "threshold":20,
    "gems":9,
    "productionPercent":1
   },
   {
    "id":"ach_26",
    "name":"Known at the Bakery",
    "category":"Dedication",
    "metric":"valleyBoardJobsCompleted",
    "threshold":25,
    "gems":11,
    "productionPercent":1
   },
   {
    "id":"ach_27",
    "name":"Thirty Hours on Shift",
    "category":"Dedication",
    "metric":"activePlayMinutes",
    "threshold":1800,
    "gems":13,
    "productionPercent":1
   },
   {
    "id":"ach_28",
    "name":"The Sky Is Coming Back",
    "category":"Dedication",
    "metric":"chaptersCompleted",
    "threshold":30,
    "gems":16,
    "productionPercent":1
   },
   {
    "id":"ach_29",
    "name":"Sovereign of the Spire",
    "category":"Dedication",
    "metric":"chaptersCompleted",
    "threshold":40,
    "gems":19,
    "productionPercent":1
   },
   {
    "id":"ach_30",
    "name":"First Fever",
    "category":"Mastery",
    "metric":"feversTriggered",
    "threshold":1,
    "gems":4,
    "productionPercent":1
   },
   {
    "id":"ach_31",
    "name":"Keeping Barnaby's Tempo",
    "category":"Mastery",
    "metric":"bestCombo",
    "threshold":25,
    "gems":6,
    "productionPercent":1
   },
   {
    "id":"ach_32",
    "name":"Caught, Not Collected",
    "category":"Mastery",
    "metric":"orbsCaughtByHand",
    "threshold":10,
    "gems":8,
    "productionPercent":1
   },
   {
    "id":"ach_33",
    "name":"Fever, On Purpose",
    "category":"Mastery",
    "metric":"feversTriggered",
    "threshold":10,
    "gems":10,
    "productionPercent":1
   },
   {
    "id":"ach_34",
    "name":"Fifty Without Looking",
    "category":"Mastery",
    "metric":"bestCombo",
    "threshold":50,
    "gems":12,
    "productionPercent":1
   },
   {
    "id":"ach_35",
    "name":"Through the Arch, Thrice",
    "category":"Mastery",
    "metric":"ascensionsCompleted",
    "threshold":3,
    "gems":14,
    "productionPercent":1
   },
   {
    "id":"ach_36",
    "name":"A Hundred by Hand",
    "category":"Mastery",
    "metric":"orbsCaughtByHand",
    "threshold":100,
    "gems":16,
    "productionPercent":1
   },
   {
    "id":"ach_37",
    "name":"The Room Changes Color",
    "category":"Mastery",
    "metric":"feversTriggered",
    "threshold":50,
    "gems":19,
    "productionPercent":1
   },
   {
    "id":"ach_38",
    "name":"Twelve Restarts, Still Here",
    "category":"Mastery",
    "metric":"ascensionsCompleted",
    "threshold":12,
    "gems":21,
    "productionPercent":1
   }
  ]
 },
 "caps":{
  "comboMax":65,
  "autoCollectedOrbGems":false,
  "comboCapNote":"65 hard cap from Research; Steady Hands boon may exceed to 75 during its run"
 },
 "research":[
  {
   "id":"kin_resonance",
   "branch":"kinetic",
   "title":"Kinetic Resonance",
   "row":0,
   "parent":null,
   "maxLevel":6,
   "baseCost":150.0,
   "costScale":3.6,
   "effect":"+40% manual tap power",
   "effectStructured":[
    {
     "stat":"tapPower",
     "op":"addPct",
     "valuePerLevel":40,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"kin_tempo",
   "branch":"kinetic",
   "title":"Prism Tempo",
   "row":1,
   "parent":"kin_resonance",
   "maxLevel":5,
   "baseCost":1600.0,
   "costScale":4.0,
   "effect":"+7pp combo milestone bonus/level",
   "effectStructured":[
    {
     "stat":"comboMilestoneBonusPp",
     "op":"addPctPoints",
     "valuePerLevel":7,
     "unit":"percentagePoints"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set.",
   "milestoneSemantics":"See activePlay.combo.milestoneResearchFormula: milestone bonus percentage points, additive; no milestone multiplier."
  },
  {
   "id":"kin_synergy",
   "branch":"kinetic",
   "title":"Flux Coupling",
   "row":1,
   "parent":"kin_resonance",
   "maxLevel":5,
   "baseCost":3200.0,
   "costScale":4.2,
   "effect":"+0.5% of total CPS per tap",
   "effectStructured":[
    {
     "stat":"tapCpsFraction",
     "op":"add",
     "valuePerLevel":0.005,
     "unit":"fractionOfCpsPerTap"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"kin_fever",
   "branch":"kinetic",
   "title":"Thermal Overcharge",
   "row":2,
   "parent":"kin_tempo",
   "maxLevel":5,
   "baseCost":65000.0,
   "costScale":4.6,
   "effect":"+0.50x Fever multiplier",
   "effectStructured":[
    {
     "stat":"feverMultiplier",
     "op":"add",
     "valuePerLevel":0.5,
     "unit":"x"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"kin_supernova",
   "branch":"kinetic",
   "title":"Supernova Pulse",
   "row":3,
   "parent":"kin_fever",
   "maxLevel":3,
   "baseCost":1800000.0,
   "costScale":6.5,
   "effect":"Every 25th tap bursts +6s CPS (+2s per extra level)",
   "effectStructured":[
    {
     "stat":"supernovaEveryNTaps",
     "op":"set",
     "valuePerLevel":25,
     "unit":"taps"
    },
    {
     "stat":"supernovaBurstCpsSeconds",
     "op":"setPerLevel",
     "valuesByLevel":[
      6,
      8,
      10
     ],
     "unit":"cpsSeconds"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set.",
   "supernovaSemantics":"See activePlay.supernova: deepest/min interval wins, levels increase burst, no regress."
  },
  {
   "id":"kin_hyper_tap",
   "branch":"kinetic",
   "title":"Hyper-Arc Coils",
   "row":4,
   "parent":"kin_supernova",
   "maxLevel":5,
   "baseCost":25000000.0,
   "costScale":5.2,
   "effect":"+1.0% of total CPS per tap",
   "effectStructured":[
    {
     "stat":"tapCpsFraction",
     "op":"add",
     "valuePerLevel":0.01,
     "unit":"fractionOfCpsPerTap"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"kin_aftershock",
   "branch":"kinetic",
   "title":"Aftershock Echo",
   "row":4,
   "parent":"kin_supernova",
   "maxLevel":4,
   "baseCost":40000000.0,
   "costScale":5.5,
   "effect":"+100pp combo milestone bonus/level",
   "effectStructured":[
    {
     "stat":"comboMilestoneBonusPp",
     "op":"addPctPoints",
     "valuePerLevel":100,
     "unit":"percentagePoints"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set.",
   "milestoneSemantics":"See activePlay.combo.milestoneResearchFormula: milestone bonus percentage points, additive; no milestone multiplier."
  },
  {
   "id":"kin_omega_core",
   "branch":"kinetic",
   "title":"Omega Pulse Matrix",
   "row":5,
   "parent":"kin_hyper_tap",
   "maxLevel":2,
   "baseCost":80000000000.0,
   "costScale":12.0,
   "effect":"Supernova every 15 taps & +75% burst power/lvl",
   "effectStructured":[
    {
     "stat":"supernovaEveryNTaps",
     "op":"set",
     "valuePerLevel":15,
     "unit":"taps"
    },
    {
     "stat":"supernovaBurstMultiplier",
     "op":"setPerLevel",
     "valuesByLevel":[
      1.75,
      2.5
     ],
     "unit":"x",
     "note":"Multiplier = 1 + 0.75*level; adds no base seconds."
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set.",
   "supernovaSemantics":"See activePlay.supernova: deepest/min interval wins, levels increase burst, no regress."
  },
  {
   "id":"kin_surge_strike",
   "branch":"kinetic",
   "title":"Surge Strike",
   "row":6,
   "parent":"kin_omega_core",
   "maxLevel":5,
   "baseCost":40000000000000.0,
   "costScale":5.5,
   "effect":"+60% manual tap power",
   "effectStructured":[
    {
     "stat":"tapPower",
     "op":"addPct",
     "valuePerLevel":60,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"kin_fever_spark",
   "branch":"kinetic",
   "title":"Fever Capacitor",
   "row":6,
   "parent":"kin_omega_core",
   "maxLevel":4,
   "baseCost":65000000000000.0,
   "costScale":6.0,
   "effect":"+1.0% total CPS per tap during Fever",
   "effectStructured":[
    {
     "stat":"feverTapCpsFraction",
     "op":"add",
     "valuePerLevel":0.01,
     "unit":"fractionOfCpsPerTap"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"kin_quantum_tempo",
   "branch":"kinetic",
   "title":"Quantum Tempo",
   "row":7,
   "parent":"kin_surge_strike",
   "maxLevel":4,
   "baseCost":2e+17,
   "costScale":7.0,
   "effect":"+6pp combo milestone bonus & +250pp milestone echo/level (256pp total)",
   "effectStructured":[
    {
     "stat":"comboMilestoneBonusPp",
     "op":"addPctPoints",
     "valuePerLevel":6,
     "unit":"percentagePoints"
    },
    {
     "stat":"comboMilestoneBonusPp",
     "op":"addPctPoints",
     "valuePerLevel":250,
     "unit":"percentagePoints"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set.",
   "milestoneSemantics":"See activePlay.combo.milestoneResearchFormula: milestone bonus percentage points, additive; no milestone multiplier."
  },
  {
   "id":"kin_cosmic_tap",
   "branch":"kinetic",
   "title":"Cosmic Hammer",
   "row":8,
   "parent":"kin_quantum_tempo",
   "maxLevel":3,
   "baseCost":8e+20,
   "costScale":12.0,
   "effect":"Supernova every 10 taps & +15s CPS burst (+5s per extra level)",
   "effectStructured":[
    {
     "stat":"supernovaEveryNTaps",
     "op":"set",
     "valuePerLevel":10,
     "unit":"taps"
    },
    {
     "stat":"supernovaBurstCpsSeconds",
     "op":"setPerLevel",
     "valuesByLevel":[
      15,
      20,
      25
     ],
     "unit":"cpsSeconds"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set.",
   "supernovaSemantics":"See activePlay.supernova: deepest/min interval wins, levels increase burst, no regress."
  },
  {
   "id":"auto_lubrication",
   "branch":"automation",
   "title":"Precision Bearings",
   "row":0,
   "parent":null,
   "maxLevel":6,
   "baseCost":250.0,
   "costScale":3.8,
   "effect":"+12% generator output",
   "effectStructured":[
    {
     "stat":"generatorOutput",
     "op":"addPct",
     "valuePerLevel":12,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_bulk",
   "branch":"automation",
   "title":"Modular Blueprints",
   "row":1,
   "parent":"auto_lubrication",
   "maxLevel":5,
   "baseCost":3500.0,
   "costScale":4.2,
   "effect":"-4% generator purchase cost",
   "effectStructured":[
    {
     "stat":"generatorCost",
     "op":"addPct",
     "valuePerLevel":-4,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_offline_rate",
   "branch":"automation",
   "title":"Idle Capacitors",
   "row":1,
   "parent":"auto_lubrication",
   "maxLevel":4,
   "baseCost":1800.0,
   "costScale":4.2,
   "effect":"+10% offline production efficiency",
   "effectStructured":[
    {
     "stat":"offlineEfficiency",
     "op":"addPctPoints",
     "valuePerLevel":10,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_offline_cap",
   "branch":"automation",
   "title":"Offline Timer",
   "row":2,
   "parent":"auto_offline_rate",
   "maxLevel":11,
   "baseCost":1200.0,
   "costScale":2.8,
   "effect":"+5m max offline time (5m base up to 1h limit)",
   "effectStructured":[
    {
     "stat":"offlineCapMinutes",
     "op":"add",
     "valuePerLevel":5,
     "unit":"minutes"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_milestones",
   "branch":"automation",
   "title":"Harmonic Milestones",
   "row":2,
   "parent":"auto_bulk",
   "maxLevel":4,
   "baseCost":95000.0,
   "costScale":4.8,
   "effect":"+3% extra bonus per generator milestone",
   "effectStructured":[
    {
     "stat":"milestoneBonus",
     "op":"addPctPoints",
     "valuePerLevel":3,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_perpetual",
   "branch":"automation",
   "title":"Auto-Forge Protocol",
   "row":3,
   "parent":"auto_milestones",
   "maxLevel":1,
   "baseCost":2400000.0,
   "costScale":1.0,
   "effect":"Unlocks Auto-Forge machine auto-buyer",
   "effectStructured":[
    {
     "stat":"autoForgeUnlocked",
     "op":"set",
     "valuePerLevel":true,
     "unit":"bool"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_grid_sync",
   "branch":"automation",
   "title":"Turbine Overdrive",
   "row":4,
   "parent":"auto_perpetual",
   "maxLevel":5,
   "baseCost":35000000.0,
   "costScale":5.2,
   "effect":"+15% generator output",
   "effectStructured":[
    {
     "stat":"generatorOutput",
     "op":"addPct",
     "valuePerLevel":15,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_expedition_gear",
   "branch":"automation",
   "title":"Turbo Thrusters",
   "row":4,
   "parent":"auto_perpetual",
   "maxLevel":3,
   "baseCost":60000000.0,
   "costScale":5.4,
   "effect":"+15% Drone Run Spark rewards",
   "effectStructured":[
    {
     "stat":"expeditionSparkReward",
     "op":"addPct",
     "valuePerLevel":15,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_singularity_cooling",
   "branch":"automation",
   "title":"Zero-Loss Conduits",
   "row":5,
   "parent":"auto_grid_sync",
   "maxLevel":3,
   "baseCost":120000000000.0,
   "costScale":14.0,
   "effect":"+3% multiplicative CPS per unique tier owned",
   "effectStructured":[
    {
     "stat":"cpsPerUniqueTierOwned",
     "op":"addPct",
     "valuePerLevel":3,
     "unit":"percentMultiplicative"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_core_synergy",
   "branch":"automation",
   "title":"Armory Sync",
   "row":6,
   "parent":"auto_singularity_cooling",
   "maxLevel":4,
   "baseCost":55000000000000.0,
   "costScale":5.8,
   "effect":"+2% global CPS per owned Reactor Core look",
   "effectStructured":[
    {
     "stat":"cpsPerCoreOwned",
     "op":"addPct",
     "valuePerLevel":2,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_overclock_amp",
   "branch":"automation",
   "title":"Overclock Turbines",
   "row":6,
   "parent":"auto_singularity_cooling",
   "maxLevel":4,
   "baseCost":80000000000000.0,
   "costScale":6.0,
   "effect":"+25% Overclock duration & +12% machine output",
   "effectStructured":[
    {
     "stat":"overclockDurationBonus",
     "op":"add",
     "valuePerLevel":0.25,
     "unit":"x"
    },
    {
     "stat":"generatorOutput",
     "op":"addPct",
     "valuePerLevel":12,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_chrono_surge",
   "branch":"automation",
   "title":"Perpetual Turbines",
   "row":7,
   "parent":"auto_core_synergy",
   "maxLevel":5,
   "baseCost":2.8e+17,
   "costScale":7.0,
   "effect":"+20% generator output",
   "effectStructured":[
    {
     "stat":"generatorOutput",
     "op":"addPct",
     "valuePerLevel":20,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"auto_stellar_grid",
   "branch":"automation",
   "title":"Stellar Bus Matrix",
   "row":8,
   "parent":"auto_chrono_surge",
   "maxLevel":3,
   "baseCost":1.2e+21,
   "costScale":14.0,
   "effect":"1.25x multiplicative machine production",
   "effectStructured":[
    {
     "stat":"generatorOutput",
     "op":"multiplyPerLevel",
     "valuePerLevel":1.25,
     "unit":"x"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"cat_surge",
   "branch":"catalyst",
   "title":"Aether Lure",
   "row":0,
   "parent":null,
   "maxLevel":5,
   "baseCost":360.0,
   "costScale":3.8,
   "effect":"+2s Surge Orb reward & -4s spawn delay",
   "effectStructured":[
    {
     "stat":"surgeOrbRewardSeconds",
     "op":"add",
     "valuePerLevel":2,
     "unit":"seconds"
    },
    {
     "stat":"surgeOrbSpawnDelay",
     "op":"add",
     "valuePerLevel":-4,
     "unit":"seconds"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"cat_combo",
   "branch":"catalyst",
   "title":"Momentum Chain",
   "row":1,
   "parent":"cat_surge",
   "maxLevel":4,
   "baseCost":5400.0,
   "costScale":4.2,
   "effect":"Up to +15% CPS at max tap combo",
   "effectStructured":[
    {
     "stat":"cpsAtMaxCombo",
     "op":"addPct",
     "valuePerLevel":15,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"cat_gem_magnet",
   "branch":"catalyst",
   "title":"Gem Refraction",
   "row":1,
   "parent":"cat_surge",
   "maxLevel":4,
   "baseCost":8200.0,
   "costScale":4.4,
   "effect":"+10% chance for Surge Orbs to drop 1 Gem",
   "effectStructured":[
    {
     "stat":"surgeOrbGemChance",
     "op":"addPctPoints",
     "valuePerLevel":10,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"cat_chain",
   "branch":"catalyst",
   "title":"Fever Cascade",
   "row":2,
   "parent":"cat_combo",
   "maxLevel":3,
   "baseCost":140000.0,
   "costScale":5.0,
   "effect":"Surge Orbs add +35% Fever charge",
   "effectStructured":[
    {
     "stat":"surgeOrbFeverCharge",
     "op":"addPct",
     "valuePerLevel":35,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"cat_prism_core",
   "branch":"catalyst",
   "title":"Trophy Resonance",
   "row":3,
   "parent":"cat_chain",
   "maxLevel":4,
   "baseCost":3200000.0,
   "costScale":6.0,
   "effect":"+1% global output per unlocked Achievement",
   "effectStructured":[
    {
     "stat":"globalOutputPerAchievement",
     "op":"addPct",
     "valuePerLevel":1,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"cat_orb_twin",
   "branch":"catalyst",
   "title":"Prism Echo Orbs",
   "row":4,
   "parent":"cat_prism_core",
   "maxLevel":4,
   "baseCost":30000000.0,
   "costScale":5.2,
   "effect":"+25% Surge Orb Sparks & +1.5s active Fever",
   "effectStructured":[
    {
     "stat":"surgeOrbSparks",
     "op":"addPct",
     "valuePerLevel":25,
     "unit":"percent"
    },
    {
     "stat":"feverDuration",
     "op":"add",
     "valuePerLevel":1.5,
     "unit":"seconds"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"cat_contract_boost",
   "branch":"catalyst",
   "title":"Master Dispatch",
   "row":4,
   "parent":"cat_prism_core",
   "maxLevel":3,
   "baseCost":55000000.0,
   "costScale":5.5,
   "effect":"+15% Overclock duration",
   "effectStructured":[
    {
     "stat":"overclockDurationBonus",
     "op":"add",
     "valuePerLevel":0.15,
     "unit":"x"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"cat_surge_accelerator",
   "branch":"catalyst",
   "title":"Surge Catalyst",
   "row":5,
   "parent":"cat_orb_twin",
   "maxLevel":4,
   "baseCost":150000000000.0,
   "costScale":12.0,
   "effect":"+12% Ascension surge scaling",
   "effectStructured":[
    {
     "stat":"ascensionSurgeBonusPct",
     "op":"addPctPoints",
     "valuePerLevel":12,
     "unit":"percentagePoints"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set.",
   "surgeStacking":"Additive percentage points inside surge (1 + sum bonusPct); see ascension.surgeStructured.bonusStacking."
  },
  {
   "id":"cat_orb_storm",
   "branch":"catalyst",
   "title":"Orb Magnetron",
   "row":6,
   "parent":"cat_surge_accelerator",
   "maxLevel":4,
   "baseCost":70000000000000.0,
   "costScale":5.8,
   "effect":"+30% Surge Orb Sparks & +8% Gem chance",
   "effectStructured":[
    {
     "stat":"surgeOrbSparks",
     "op":"addPct",
     "valuePerLevel":30,
     "unit":"percent"
    },
    {
     "stat":"surgeOrbGemChance",
     "op":"addPctPoints",
     "valuePerLevel":8,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"cat_combo_max",
   "branch":"catalyst",
   "title":"Hyper Momentum",
   "row":6,
   "parent":"cat_surge_accelerator",
   "maxLevel":4,
   "baseCost":95000000000000.0,
   "costScale":6.0,
   "effect":"+10 Combo Cap & +20% CPS at max combo",
   "effectStructured":[
    {
     "stat":"comboCap",
     "op":"add",
     "valuePerLevel":10,
     "unit":"combo"
    },
    {
     "stat":"cpsAtMaxCombo",
     "op":"addPct",
     "valuePerLevel":20,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"cat_relic_resonance",
   "branch":"catalyst",
   "title":"Relic Harmonics",
   "row":7,
   "parent":"cat_orb_storm",
   "maxLevel":4,
   "baseCost":3.5e+17,
   "costScale":7.2,
   "effect":"+3% global output per non-consumable Vault Relic level",
   "effectStructured":[
    {
     "stat":"globalOutputPerRelicLevel",
     "op":"addPct",
     "valuePerLevel":3,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"cat_singularity_surge",
   "branch":"catalyst",
   "title":"Infinite Surge Engine",
   "row":8,
   "parent":"cat_relic_resonance",
   "maxLevel":3,
   "baseCost":1.6e+21,
   "costScale":14.0,
   "effect":"+15% Ascension surge scaling",
   "effectStructured":[
    {
     "stat":"ascensionSurgeBonusPct",
     "op":"addPctPoints",
     "valuePerLevel":15,
     "unit":"percentagePoints"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set.",
   "surgeStacking":"Additive percentage points inside surge (1 + sum bonusPct); see ascension.surgeStructured.bonusStacking."
  }
 ],
 "constellation":[
  {
   "id":"ast_echoes",
   "title":"Echoes of Creation",
   "tier":0,
   "parent":null,
   "maxLevel":12,
   "effect":"1.18x permanent global output",
   "baseShards":1,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"globalOutput",
     "op":"multiplyPerLevel",
     "valuePerLevel":1.18,
     "unit":"x"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_headstart",
   "title":"Headstart Capacitor",
   "tier":1,
   "parent":"ast_echoes",
   "maxLevel":6,
   "effect":"Start each run with +6 Pulse Cores & +400 Sparks",
   "baseShards":1,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"runStartPulseCores",
     "op":"add",
     "valuePerLevel":6,
     "unit":"count"
    },
    {
     "stat":"runStartSparks",
     "op":"add",
     "valuePerLevel":400,
     "unit":"sparks"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_chronometer",
   "title":"Offline Chronometer",
   "tier":1,
   "parent":"ast_echoes",
   "maxLevel":5,
   "effect":"+10m offline cap (1h limit) & +5% offline rate",
   "baseShards":1,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"offlineCapMinutes",
     "op":"add",
     "valuePerLevel":10,
     "unit":"minutes"
    },
    {
     "stat":"offlineEfficiency",
     "op":"addPctPoints",
     "valuePerLevel":5,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_shard_resonance",
   "title":"Shard Resonance",
   "tier":1,
   "parent":"ast_echoes",
   "maxLevel":6,
   "effect":"+25% Astral Shards gained on Ascension",
   "baseShards":1,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"shardsOnAscension",
     "op":"addPct",
     "valuePerLevel":25,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_fever_core",
   "title":"Overdrive Core",
   "tier":2,
   "parent":"ast_headstart",
   "maxLevel":5,
   "effect":"+3s Fever duration & +0.50x Fever multiplier",
   "baseShards":1,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"feverDuration",
     "op":"add",
     "valuePerLevel":3,
     "unit":"seconds"
    },
    {
     "stat":"feverMultiplier",
     "op":"add",
     "valuePerLevel":0.5,
     "unit":"x"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_quantum_memory",
   "title":"Quantum Memory",
   "tier":2,
   "parent":"ast_chronometer",
   "maxLevel":4,
   "effect":"Retain +1 free root level in all 3 Research branches",
   "baseShards":1,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"retainedResearchRootLevelsPerBranch",
     "op":"add",
     "valuePerLevel":1,
     "unit":"levels"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_discount",
   "title":"Astral Blueprint",
   "tier":2,
   "parent":"ast_shard_resonance",
   "maxLevel":6,
   "effect":"-5% Research Tree Spark costs (floor 65%)",
   "baseShards":1,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"researchCost",
     "op":"addPct",
     "valuePerLevel":-5,
     "unit":"percent"
    },
    {
     "stat":"researchCostFloor",
     "op":"set",
     "valuePerLevel":0.65,
     "unit":"fraction"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_achievement_amp",
   "title":"Achievement Amplifier",
   "tier":3,
   "parent":"ast_quantum_memory",
   "maxLevel":5,
   "effect":"Achievement production bonuses +12% stronger",
   "baseShards":1,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"achievementBonuses",
     "op":"addPct",
     "valuePerLevel":12,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_surge_engine",
   "title":"Surge Engine",
   "tier":3,
   "parent":"ast_quantum_memory",
   "maxLevel":5,
   "effect":"+10% Ascension surge scaling",
   "baseShards":1,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"ascensionSurgeBonusPct",
     "op":"addPctPoints",
     "valuePerLevel":10,
     "unit":"percentagePoints"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set.",
   "surgeStacking":"Additive percentage points inside surge (1 + sum bonusPct); see ascension.surgeStructured.bonusStacking."
  },
  {
   "id":"ast_auto_collector",
   "title":"Auto-Harvester",
   "tier":3,
   "parent":"ast_quantum_memory",
   "maxLevel":1,
   "effect":"Automatically captures expiring Surge Orbs",
   "baseShards":1,
   "costScale":1.0,
   "effectStructured":[
    {
     "stat":"autoCollectExpiringOrbs",
     "op":"set",
     "valuePerLevel":true,
     "unit":"bool"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_cosmic_vault",
   "title":"Cosmic Blueprint",
   "tier":4,
   "parent":"ast_surge_engine",
   "maxLevel":4,
   "effect":"Start each run with +2 Prism Turbines & +1 Flux Loom",
   "baseShards":1,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"runStartPrismTurbines",
     "op":"add",
     "valuePerLevel":2,
     "unit":"count"
    },
    {
     "stat":"runStartFluxLooms",
     "op":"add",
     "valuePerLevel":1,
     "unit":"count"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_singularity_crown",
   "title":"Singularity Crown",
   "tier":4,
   "parent":"ast_achievement_amp",
   "maxLevel":4,
   "effect":"`(1 + 0.03 * lvl)^prestigeCount` global output",
   "baseShards":2,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"globalOutputFormula",
     "op":"set",
     "valuePerLevel":"(1+0.03*level)^prestigeCount",
     "unit":"formula"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_contract_master",
   "title":"Guild Charter",
   "tier":4,
   "parent":"ast_auto_collector",
   "maxLevel":3,
   "effect":"+2 Gems, +10m Overclock & -15% target on Jobs",
   "baseShards":1,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"contractGemBonus",
     "op":"add",
     "valuePerLevel":2,
     "unit":"gems"
    },
    {
     "stat":"contractOverclockBonus",
     "op":"add",
     "valuePerLevel":10,
     "unit":"minutes"
    },
    {
     "stat":"contractTarget",
     "op":"addPct",
     "valuePerLevel":-15,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_eternal_beacon",
   "title":"Eternal Beacon",
   "tier":5,
   "parent":"ast_singularity_crown",
   "maxLevel":5,
   "effect":"1.25x global output (endgame capstone)",
   "baseShards":4,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"globalOutput",
     "op":"multiplyPerLevel",
     "valuePerLevel":1.25,
     "unit":"x"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_core_mastery",
   "title":"Armory Resonance",
   "tier":6,
   "parent":"ast_eternal_beacon",
   "maxLevel":4,
   "effect":"+2% global CPS per owned Reactor Core look",
   "baseShards":7,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"cpsPerCoreOwned",
     "op":"addPct",
     "valuePerLevel":2,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_surge_nova",
   "title":"Starlight Orbs",
   "tier":6,
   "parent":"ast_eternal_beacon",
   "maxLevel":4,
   "effect":"+40% Surge Orb & Drone Expedition Spark rewards",
   "baseShards":7,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"surgeOrbAndExpeditionSparks",
     "op":"addPct",
     "valuePerLevel":40,
     "unit":"percent"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  },
  {
   "id":"ast_hyper_surge",
   "title":"Apex Surge",
   "tier":7,
   "parent":"ast_core_mastery",
   "maxLevel":4,
   "effect":"+12% Ascension surge scaling",
   "baseShards":16,
   "costScale":1.3,
   "effectStructured":[
    {
     "stat":"ascensionSurgeBonusPct",
     "op":"addPctPoints",
     "valuePerLevel":12,
     "unit":"percentagePoints"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set.",
   "surgeStacking":"Additive percentage points inside surge (1 + sum bonusPct); see ascension.surgeStructured.bonusStacking."
  },
  {
   "id":"ast_infinite_spire",
   "title":"Sovereign Flame",
   "tier":7,
   "parent":"ast_surge_nova",
   "maxLevel":3,
   "effect":"1.35x all Spark & Tap output",
   "baseShards":45,
   "costScale":1.8,
   "effectStructured":[
    {
     "stat":"sparkAndTapOutput",
     "op":"multiplyPerLevel",
     "valuePerLevel":1.35,
     "unit":"x"
    }
   ],
   "effectNote":"effect is the player-facing label; effectStructured is the machine form. Values are per level unless op is set."
  }
 ],
 "policies":{
  "saveVersioning":{
   "saveVersionField":"saveVersion",
   "current":1,
   "rules":[
    "every save carries saveVersion and dataVersion",
    "migrations are one-way, tested, and never delete progress",
    "mission rewards pay once: claimedMissionIds persisted",
    "chapter completion is monotonic: completed chapters never re-lock",
    "cloud vs local conflict shows both summaries and lets player choose",
    "balance patches never reduce owned items, currencies, or completed chapters",
    "export/import JSON retained as player backup"
   ]
  },
  "notifications":{
   "expeditionDone":true,
   "dailyDropReady":true,
   "maxPerDay":2,
   "quietHoursRespected":true,
   "noWinBackSpam":true,
   "copyInCharacter":true
  },
  "monetization":{
   "cosmeticOnly":true,
   "sellable":[
    "core skins",
    "reactor-housing paint and nameplate plaques",
    "panel frames",
    "foundry decorations"
   ],
   "neverSell":[
    "offline time",
    "gems",
    "shards",
    "mission skips",
    "chapter unlocks"
   ]
  },
  "stuckPlayerSafetyNet":{
   "hintAfterMinutesNoProgress":10,
   "crewAssistBoostAfterMinutes":25,
   "crewAssistBoost":"temporary +50% CPS until mission completes, framed as crew helping, never shown as pity"
  },
  "accessibility":[
   "reduced motion toggle",
   "text scaling",
   "color never sole signal: icon+label+character point",
   "thumb-sized tap targets",
   "haptics and sound toggles",
   "one-handed play: mission card and tap target in thumb arc"
  ],
  "telemetry":{
   "optIn":true,
   "collect":[
    "chapter completion times",
    "mission stuck points",
    "session length"
   ],
   "neverCollect":[
    "contacts",
    "messages",
    "precise location"
   ],
   "purpose":"pacing tuning only"
  },
  "monetizationLaunchEnabled":false
 },
 "missionMix":{
  "storyMissions":"~half, all of the First Shift",
  "craftMissions":"varied verbs, in-world framing",
  "rules":[
   "no two consecutive missions share a verb",
   "no bare own/ascend mission in Acts III-IV without secondary objective",
   "secondary objectives optional-but-paid"
  ],
  "exceptions":[
   "Ch.3->4 Own/Own (Pulse Cores)",
   "Ch.7->8 Own/Own (Prism Turbines)",
   "Ch.11->12 Own/Own (Reactor Core shells)",
   "Ch.14->15 Own/Own and Ch.15->16 Own/Own (Reactor Cores)",
   "Ch.21->22 Build/Build (Singularity Array, then Quantum Forge)",
   "Ch.29->30 Own/Own (Reactor Cores; Ch.29 also allows Ascend)",
   "Ch.35->36 Ascend/Ascend (9, then 10 total Ascensions)",
   "Ch.38->39 Ascend/Ascend (11, then 12 total Ascensions)"
  ],
  "verbRule":"No two consecutive missions share a verb, except the named exceptions in 'exceptions'.",
  "canonicalPathRule":"Canonical-path rule: the primary objective — the chapter mission / first triggerPredicate anyOf path — defines the canonical story state, and the chapter dialogue and storyboard panels depict that canonical state. An earn alternative (or any other alternative path) is a catch-up route only: completing a chapter through it still plays the canonical dialogue and panels as the story record of what the chapter means, not live state — never a claim that the player performed the primary objective. The mission card shows the primary objective first (with its live progress), the alternative second and smaller; neither path is hidden."
 },
 "endlessMode":{
  "name":"Sovereign Shifts",
  "unlock":"after Chapter 40",
  "features":[
   "Arch Question run boons",
   "Valley Board daily jobs from Act II",
   "Sovereign ranks and cosmetics",
   "Challenge Shifts",
   "crew moments"
  ],
  "offlineCapMinutes":60,
  "offlineAdvancesProgress":false,
  "monetization":"cosmetic only"
 },
 "endings":{
  "circle":"default",
  "keeper":{
   "chaptersCompleted":40,
   "apologyChapters":[
    26,
    38
   ],
   "crewMoments":20
  },
  "knock":{
   "fevers":100,
   "orbsCaughtByHand":200,
   "combo":50
  },
  "tieBreak":"keeper"
 },
 "challengeShifts":[
  {
   "name":"No Hands",
   "rule":"no Auto-Forge, no auto-collector — manual everything",
   "cosmetic":"No Hands badge",
   "clear":"complete a Sovereign Shift under the rule"
  },
  {
   "name":"One Tier",
   "rule":"only Pulse Cores",
   "cosmetic":"One Tier badge",
   "clear":"complete a Sovereign Shift under the rule"
  },
  {
   "name":"Combo Keeper",
   "rule":"fail below 25 combo",
   "cosmetic":"Combo Keeper badge",
   "clear":"complete a Sovereign Shift under the rule"
  },
  {
   "name":"Night Shift Only",
   "rule":"offline efficiency doubled within cap, active CPS halved, efficiency capped 100%",
   "cosmetic":"Night Shift Only badge",
   "clear":"complete a Sovereign Shift under the rule"
  },
  {
   "name":"Soup Run",
   "rule":"10 minute timer",
   "cosmetic":"Soup Run badge",
   "clear":"complete a Sovereign Shift under the rule",
   "timerFreeOption":"With the Timer-free Challenge accessibility setting on, the 10-minute timer is removed; clear condition and cosmetic unchanged."
  },
  {
   "name":"Silent Foundry",
   "rule":"no Orbs — Fever and tapping only",
   "cosmetic":"Silent Foundry badge",
   "clear":"complete a Sovereign Shift under the rule"
  }
 ],
 "specPass":{
  "dataVersion":47,
  "predicateLaw":"Chapter completion = triggerPredicate satisfied during active play. Display text never overrides the predicate. Canonical-path rule: the primary objective — the chapter mission / first triggerPredicate anyOf path — defines the canonical story state, and the chapter dialogue and storyboard panels depict that canonical state. An earn alternative (or any other alternative path) is a catch-up route only: completing a chapter through it still plays the canonical dialogue and panels as the story record of what the chapter means, not live state — never a claim that the player performed the primary objective. The mission card shows the primary objective first (with its live progress), the alternative second and smaller; neither path is hidden.",
  "saveSchema":{
   "saveVersion":1,
   "storage":"local atomic write (temp file + rename) plus optional Firestore cloud copy",
   "fields":[
    "saveVersion",
    "dataVersion",
    "updatedAtEpochMs",
    "currencies",
    "generatorsOwned",
    "coresOwned",
    "researchLevels",
    "constellationLevels",
    "relicLevels",
    "currentChapter",
    "claimedMissionIds",
    "completedChapterIds",
    "ascensionsCompleted",
    "lifetimeActiveSparks",
    "runActiveSparks",
    "activeSparksSinceChapterStart",
    "contractCompletions",
    "expeditionState",
    "settings",
    "endingMetrics",
    "secondaryClaims",
    "challengeState",
    "crewMoments",
    "achievementProgress",
    "dailyDrop",
    "overclockTimers",
    "expeditionTimestamps",
    "notificationState",
    "ascensionAfterChapterStart",
    "feversTriggeredSinceChapterStart",
    "surgeOrbsCaughtSinceChapterStart",
    "expeditionsCompletedSinceChapterStart",
    "totalShardsEarned",
    "syncState",
    "archBoonId",
    "valleyBoardDailyOffer",
    "valleyBoardPickedJobIds",
    "surgeOrbsHandCaughtSinceChapterStart",
    "maxComboSinceChapterStart",
    "valleyBoardDailyDate",
    "feversTriggeredToday",
    "surgeOrbsCaughtByHandToday",
    "expeditionsCompletedToday",
    "generatorsBoughtToday",
    "valleyBoardClaimedJobIds"
   ],
   "autosave":"on every purchase/claim/chapter change and every 8s, cloud 45s of active play; on pause/background immediately",
   "cloud":"one document per account, last-write summary shown on conflict (chapter, ascensions, lifetime sparks, updatedAt); player picks, never silent overwrite; guest play fully supported, account optional, guest-to-account migration uploads local save after confirmation",
   "corruption":"keep previous good save as backup slot; on parse failure restore backup and tell the player plainly",
   "clockTamper":"offline elapsed clamped to [0, capMinutes]; negative or >7d clock jumps earn the cap at most and never advance triggers",
   "deletion":"in-app account+cloud-data deletion; local export/import JSON retained",
   "fieldsNote":"Canonical fields: archBoonId is the only Arch-boon field; Valley Board state is valleyBoardDailyDate + valleyBoardDailyOffer + valleyBoardPickedJobIds + valleyBoardClaimedJobIds, with daily metric counters feversTriggeredToday, surgeOrbsCaughtByHandToday, expeditionsCompletedToday and generatorsBoughtToday resetting at midnight local. Includes every triggerPredicate metric field (ascensionsCompleted, ascensionAfterChapterStart, activeSparksSinceChapterStart, contractCompletions, fevers/Orbs/expeditions since chapter start), totalShardsEarned and syncState (HUD sync indicator). prestigeCount is not stored separately: it is ascensionsCompleted."
  },
  "platformDefaults":{
   "minAndroidApi":26,
   "orientation":"portrait phones; tablets letterboxed portrait at launch",
   "coldStart":"<2.5s to interactive on reference device",
   "downloadSize":"<150MB",
   "billing":"deferred post-launch (cosmetic only when it arrives)",
   "crashReporting":"opt-in, no personal data",
   "responsiveness":"tap feedback under 100ms; no frame over 32ms during Fever on Pixel 6a-class hardware; static presentation, no fps/animation system to tune"
  },
  "accessibilityCriteria":{
   "minTouchTargetDp":48,
   "textContrast":"WCAG AA 4.5:1 body text",
   "textScaling":"usable at 200% system font scale (in-app text scaling capped at 200%)",
   "screenReader":"every interactive element labeled; mission card read before shop grid",
   "flashing":"<3 flashes/sec; Fever/Supernova are static glow states; reduced-motion removes tap floating-number rise and transitions",
   "color":"icon+label+shape+character pointing",
   "haptics":"toggleable, off by default on battery saver",
   "holdToTap":"80% manual rate, combo at half rate, counts toward Supernova, does not count as hand-caught Orbs",
   "extra":"dyslexia font, panel alt-text, flashing limiter (<3 flashes/sec), timer-free Challenge option - all as Settings rows"
  },
  "verticalSlice":{
   "chapters":"1-10 full",
   "full":[
    "tap/combo/Fever",
    "generators+milestones",
    "Contracts",
    "Orbs/Relics",
    "Research rows 0-2",
    "Automation+offline",
    "Expeditions",
    "missions/panels",
    "save/resume",
    "settings/accessibility"
   ],
   "stubbed":[
    "Ascension (visible, locked, explained)",
    "Constellation (preview only)"
   ],
   "hidden":[
    "endless mode",
    "endings",
    "Challenge Shifts",
    "monetization"
   ],
   "exitGate":"single playtest gate set: stranger finishes Chapters 1-10 unaided in 60-90 min, zero soft-locks/double rewards/offline unlocks, Chapter 4 median 15 min or less, at least 70% would return tomorrow for a story reason (Chapter 10 opens Act II, inside the slice)"
  },
  "assetManifest":{
   "manifestVersion":67,
   "finished":"302 detailed pixel PNGs: 49 finished story panels (panels-layered/) + 253 sprites/plates/thumbnails/headshots (pixel-sprites/); every asset carries id/file/size/placement in docs/pixel-manifest.json; inject by ID via src/aether-foundry-pixel-sprites.tsx, preload all 302 via AssetGate; no SVG",
   "iconPolicy":"existing 302 pixel PNGs + shared category icons/text-stamp rows for research/constellation/contracts/expeditions/achievements/relics/boons; no per-entity icon set; canonical IDs only (tabs/*, generators/*, cores/*, location/*, characters/<speaker>/headshot for dialogue avatars; thumbnails are archive/roster only, never avatars)",
   "futureProduction":"none owed by the builder: all 49 story panels ship finished/flattened; backgrounds/* and furniture/* are Muse-production reference-only DO-NOT-RENDER for Gemini, which places finished images only and never assembles art",
   "naming":"panel_opening_5..7, panel_chNN_p1..p4, unlock_chNN; re-sky variants background/<plate>@<sky-state>",
   "gate":"one approved style-test chapter + Foundry screen before mass panel production"
  },
  "localization":{
   "launch":"English only",
   "strings":"stable string IDs with context notes from day one; numbers/dates via locale formatters; layout tolerates +40% text expansion"
  },
  "notifications":{
   "channels":[
    "expedition_done",
    "daily_drop"
   ],
   "maxPerDay":2,
   "permissionAsk":"after first expedition completes, never at first launch",
   "quietHoursDefault":"22:00-08:00 local",
   "capRule":"if both would fire, expedition wins and Daily Drop waits; no win-back, ever"
  },
  "ciValidation":[
   "JSON parses against schema",
   "40 chapters, predicates present, IDs unique",
   "mission totals 1841 Gems / 32 Shards",
   "Constellation max 672 Shards",
   "every gateChapter in 1..40",
   "no chapter gate unreachable in its era",
   "bible numbers match JSON (drift fails build)"
  ]
 },
 "crossRefs":{
  "version":67,
  "precedence":"Tyler's latest ruling > pixel-manifest.json for asset IDs/files/placement (302 PNGs) > game-data JSON (dataVersion 47) for numbers/gates/triggers/totals > bible for story/dialogue/mechanics > PIXEL-ART-INSTRUCTIONS.md + bible Part Two for art direction/presentation > ui-proof-pixel-390.png for layout reference only. Manifest exception: the manifest outranks the JSON/bible only on which sprite ID/crop/view is canonical; it never outranks Tyler, and it carries no numbers, gates, dialogue or story. If JSON numbers/gates and bible dialogue/story disagree, that is an escalate-to-Tyler bug, not a choice the builder makes.",
  "kissStaticLaw":"KISS static presentation law (Tyler): scenes and panels are static. There is no animated-scene, parallax, character-animation or idle-animation system to build. Keep only: tap floating-number rise (the floating number rises and fades), progress-bar fill, switch transitions, instant press (button press state), Fever/Orb timers, Barnaby pulse-ring as a static indicator state (ring shown/hidden, wider in Fever), sky plate swap at chapter boundaries, and the reduced-motion setting. Everything else is a still image, a label, or a number.",
  "tabs":[
   {
    "tab":"Foundry",
    "sprite":"tabs/foundry",
    "visible":"Always visible (from Ch1)",
    "contents":"Tap the Barnaby reactor in its hall spot, generators, mission card. Always visible."
   },
   {
    "tab":"Research",
    "sprite":"tabs/research",
    "visible":"Always visible; locked before Ch3",
    "contents":"Locked cause shown on the tab (Research — Ch3) before Chapter 3; Kinetic branch Ch3, Automation Ch7, Catalyst Ch9; rows gate by chapter (see research row gates)."
   },
   {
    "tab":"Ops",
    "sprite":"tabs/ops",
    "visible":"Always visible (Contracts Ch1)",
    "contents":"Contracts Ch1; Gem Vault/Relics Ch5; Expeditions Ch9; Valley Board Ch10."
   },
   {
    "tab":"Ascend",
    "sprite":"tabs/ascend",
    "visible":"Always visible; locked before Ch17",
    "contents":"Locked cause shown on the tab (Ascend — Ch17) before Chapter 17; Ascension + Constellation preview Ch18; first Ascension is the Ch19 story beat."
   },
   {
    "tab":"Trophies",
    "sprite":"tabs/trophies",
    "visible":"Always visible (from Ch1)",
    "contents":"Achievement stamps file as earned from Ch1; Story Archive hangs off Trophies."
   }
  ],
  "researchRowGates":[
   {
    "row":0,
    "gateChapter":"3 / 7 / 9 by branch",
    "note":"rows 0-2 open with their branch (Kinetic Ch3, Automation Ch7, Catalyst Ch9)"
   },
   {
    "row":1,
    "gateChapter":"3 / 7 / 9 by branch",
    "note":"rows 0-2 open with their branch (Kinetic Ch3, Automation Ch7, Catalyst Ch9)"
   },
   {
    "row":2,
    "gateChapter":"3 / 7 / 9 by branch",
    "note":"rows 0-2 open with their branch (Kinetic Ch3, Automation Ch7, Catalyst Ch9)"
   },
   {
    "row":3,
    "gateChapter":13,
    "note":""
   },
   {
    "row":4,
    "gateChapter":13,
    "note":""
   },
   {
    "row":5,
    "gateChapter":19,
    "note":""
   },
   {
    "row":6,
    "gateChapter":21,
    "note":""
   },
   {
    "row":7,
    "gateChapter":27,
    "note":""
   },
   {
    "row":8,
    "gateChapter":35,
    "note":""
   }
  ],
  "entitySprites":{
   "generators":[
    {
     "entityId":"pulse_core",
     "sprite":"generators/pulse-core",
     "gateChapter":1
    },
    {
     "entityId":"prism_turbine",
     "sprite":"generators/prism-turbine",
     "gateChapter":3
    },
    {
     "entityId":"flux_loom",
     "sprite":"generators/flux-loom",
     "gateChapter":7
    },
    {
     "entityId":"chrono_dynamo",
     "sprite":"generators/chrono-dynamo",
     "gateChapter":9
    },
    {
     "entityId":"astral_condenser",
     "sprite":"generators/astral-condenser",
     "gateChapter":13
    },
    {
     "entityId":"singularity_array",
     "sprite":"generators/singularity-array",
     "gateChapter":17
    },
    {
     "entityId":"quantum_forge",
     "sprite":"generators/quantum-forge",
     "gateChapter":21
    },
    {
     "entityId":"nebula_harvester",
     "sprite":"generators/nebula-harvester",
     "gateChapter":27
    },
    {
     "entityId":"celestial_crown",
     "sprite":"generators/celestial-crown",
     "gateChapter":31
    }
   ],
   "reactorCores":[
    {
     "entityId":"core_01_iron",
     "sprite":"cores/scrap-iron-boiler",
     "gateChapter":1
    },
    {
     "entityId":"core_02_copper",
     "sprite":"cores/copper-coil-vat",
     "gateChapter":3
    },
    {
     "entityId":"core_03_hazard",
     "sprite":"cores/hazard-drum",
     "gateChapter":3
    },
    {
     "entityId":"core_04_coolant",
     "sprite":"cores/coolant-kettle",
     "gateChapter":7
    },
    {
     "entityId":"core_05_turbine",
     "sprite":"cores/blower-turbine",
     "gateChapter":7
    },
    {
     "entityId":"core_06_prism",
     "sprite":"cores/prism-crystal",
     "gateChapter":11
    },
    {
     "entityId":"core_07_deuterium",
     "sprite":"cores/heavy-water-tank",
     "gateChapter":11
    },
    {
     "entityId":"core_08_chrono",
     "sprite":"cores/chrono-gyro",
     "gateChapter":11
    },
    {
     "entityId":"core_09_maglev",
     "sprite":"cores/mag-lock-toroid",
     "gateChapter":15
    },
    {
     "entityId":"core_10_thunder",
     "sprite":"cores/tesla-pylon",
     "gateChapter":15
    },
    {
     "entityId":"core_11_isotope",
     "sprite":"cores/isotope-clover",
     "gateChapter":19
    },
    {
     "entityId":"core_12_tokamak",
     "sprite":"cores/tokamak-cage",
     "gateChapter":19
    },
    {
     "entityId":"core_13_vortex",
     "sprite":"cores/cyclone-plasma",
     "gateChapter":21
    },
    {
     "entityId":"core_14_antimatter",
     "sprite":"cores/antimatter-vault",
     "gateChapter":21
    },
    {
     "entityId":"core_15_pulsar",
     "sprite":"cores/neutron-pulsar",
     "gateChapter":23
    },
    {
     "entityId":"core_16_singularity",
     "sprite":"cores/black-hole-dynamo",
     "gateChapter":23
    },
    {
     "entityId":"core_17_quantum",
     "sprite":"cores/quantum-lattice",
     "gateChapter":29
    },
    {
     "entityId":"core_18_nebula",
     "sprite":"cores/nebula-heart",
     "gateChapter":29
    },
    {
     "entityId":"core_19_supernova",
     "sprite":"cores/supernova-forge",
     "gateChapter":33
    },
    {
     "entityId":"core_20_eternal",
     "sprite":"cores/celestial-crown-core",
     "gateChapter":33
    }
   ],
   "tabs":[
    {
     "entityId":"tab_foundry",
     "sprite":"tabs/foundry",
     "gateChapter":1,
     "page":"foundry"
    },
    {
     "entityId":"tab_research",
     "sprite":"tabs/research",
     "gateChapter":3,
     "page":"research"
    },
    {
     "entityId":"tab_ops",
     "sprite":"tabs/ops",
     "gateChapter":1,
     "page":"ops"
    },
    {
     "entityId":"tab_ascend",
     "sprite":"tabs/ascend",
     "gateChapter":17,
     "page":"ascend"
    },
    {
     "entityId":"tab_trophies",
     "sprite":"tabs/trophies",
     "gateChapter":1,
     "page":"trophies"
    }
   ]
  },
  "plateAssignments":[
   {
    "plate":"location/foundry-spire-lit-valley",
    "locationId":"foundry_spire",
    "pairedBuilding":"buildings/foundry-spire-lit",
    "characterIds":[
     "lyra",
     "echo-7",
     "vex",
     "marta"
    ],
    "nativeSky":"clear-stars",
    "chapterRange":"Ch37-40",
    "neededReskyVariants":[
     "location/foundry-spire-lit@ash",
     "location/foundry-spire-lit@one-star",
     "location/foundry-spire-lit@arch-band",
     "location/foundry-spire-lit@blue-punch",
     "location/foundry-spire-lit@blue-spread"
    ],
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/foundry-spire-ash-valley",
    "locationId":"foundry_spire",
    "pairedBuilding":"buildings/foundry-spire-ash",
    "characterIds":[
     "lyra",
     "echo-7"
    ],
    "nativeSky":"ash",
    "chapterRange":"Ch1-14",
    "neededReskyVariants":[
     "location/foundry-spire-ash@one-star",
     "location/foundry-spire-ash@arch-band",
     "location/foundry-spire-ash@blue-punch",
     "location/foundry-spire-ash@blue-spread",
     "location/foundry-spire-ash@clear-stars"
    ],
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/sister-towers-valley",
    "locationId":"sister_towers",
    "pairedBuilding":"buildings/sister-tower",
    "characterIds":[
     "lyra",
     "echo-7"
    ],
    "nativeSky":"blue-spread",
    "chapterRange":"Ch28-36",
    "neededReskyVariants":[
     "location/sister-towers@ash",
     "location/sister-towers@one-star",
     "location/sister-towers@arch-band",
     "location/sister-towers@blue-punch",
     "location/sister-towers@clear-stars"
    ],
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/tower-4-signal-yard",
    "locationId":"tower_4_signal_yard",
    "pairedBuilding":"buildings/sister-tower-4",
    "characterIds":[
     "lyra",
     "echo-7",
     "sister-tower-4"
    ],
    "nativeSky":"one-star",
    "chapterRange":"Ch15-16",
    "neededReskyVariants":[
     "location/tower-4@ash",
     "location/tower-4@arch-band",
     "location/tower-4@blue-punch",
     "location/tower-4@blue-spread",
     "location/tower-4@clear-stars"
    ],
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/bakery-exterior-street",
    "locationId":"bakery_street",
    "pairedBuilding":"buildings/bakery",
    "characterIds":[
     "marta",
     "lyra"
    ],
    "nativeSky":"blue-spread",
    "chapterRange":"Ch28-36",
    "neededReskyVariants":[
     "location/bakery-exterior@ash",
     "location/bakery-exterior@one-star",
     "location/bakery-exterior@arch-band",
     "location/bakery-exterior@blue-punch",
     "location/bakery-exterior@clear-stars"
    ],
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/bakery-interior",
    "locationId":"bakery_interior",
    "pairedBuilding":"buildings/bakery",
    "characterIds":[
     "marta",
     "lyra"
    ],
    "nativeSky":"interior-lamplight-window",
    "chapterRange":"Ch1-40 (interior)",
    "neededReskyVariants":[
     "location/bakery-interior@blue-spread",
     "location/bakery-interior@clear-stars"
    ],
    "pairedBuildingRole":"cross-reference only; finished location/panel image already contains the room; never layer a building sprite into it",
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/greenhouse-garden",
    "locationId":"greenhouse_garden",
    "pairedBuilding":"buildings/greenhouse",
    "characterIds":[
     "lyra",
     "desk-cactus"
    ],
    "nativeSky":"blue-punch",
    "chapterRange":"Ch27",
    "neededReskyVariants":[
     "location/greenhouse@ash",
     "location/greenhouse@one-star",
     "location/greenhouse@arch-band",
     "location/greenhouse@blue-spread",
     "location/greenhouse@clear-stars"
    ],
    "layerStack":"finished flattened image only: Gemini places panel/location images exactly per placement metadata and never layers or assembles art (backgrounds/furniture are Muse-production reference-only)"
   },
   {
    "plate":"location/bunker-approach",
    "locationId":"bunker_approach",
    "pairedBuilding":"buildings/bunker-door",
    "characterIds":[
     "lyra",
     "echo-7"
    ],
    "nativeSky":"ash",
    "chapterRange":"Ch1-14",
    "neededReskyVariants":[
     "location/bunker-approach@one-star",
     "location/bunker-approach@arch-band",
     "location/bunker-approach@blue-punch",
     "location/bunker-approach@blue-spread",
     "location/bunker-approach@clear-stars"
    ],

<!-- END game-data PART 3 BODY -->
