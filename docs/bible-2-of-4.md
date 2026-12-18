  readouts in ONE horizontal row beneath it, each icon + value + unit,
  labeled with a word if needed; one displayed value per stat everywhere,
  from one state source. Number formatting never scientific notation
  (1.29K, not 1.29e3).
- **Text floors (phone-first, never shrink below):** nav 14px (tabs icon-only, no labels);
  body/dialogue 16px, line-height ≥1.45; secondary 14px; buttons/chips/
  segments 15px; HUD readouts 14px; card titles 15.5px; micro-labels 12.5px
  minimum; **nothing in game UI below 12.5px** at 360/390/430px or any
  text-scaling step — wrap, stack, or scroll instead. No clipped, truncated,
  or overlapped text; whole words only, no ellipsis on primary cards.
- **Icons:** bottom-nav icons ≥26px, HUD readout icons ≥20px, generator/
  chip/button icons ≥22px, touch targets ≥48px; correct pixel icon for what
  it labels, crisp, never stretched. Tab buttons are icon-only (no labels); icons must read distinctly at size.
- **Tabs (Tyler final Dec 17 22:09):** every tab is a distinct button with
  real chrome/boundaries/states; unlocked buttons are ICON ONLY (no name
  text). Locked button = greyed lock icon only, no name/chapter text;
  tapping shows toast "Unlocks at Chapter N" (Research Ch3, Ascend Ch17)
  and does not navigate. Supersedes all earlier tab wording.
- **Layout anti-wonk law:** every element renders exactly once; stacked,
  non-overlapping sections (HUD, mission card, scene, generators, bottom
  nav); scene is its own bounded section, nothing renders inside/over it
  except its header chips; no sprite/chip/button/text overlaps another;
  bottom nav fixed with safe-area padding, nothing renders underneath it;
  portrait only (landscape shows a "rotate your phone" overlay, game paused,
  exact state restored in portrait). A visual glitch in any example is a
  bug, never a feature to copy.
- **Loading/preload:** loading screen preloads all pixel PNGs via the
  supplied preload AssetGate with honest progress; first render gated on
  preload; per-asset timeout + overall fallback so a failed asset never
  soft-locks; failures reported, never silently broken art.

## Static presentation (KISS law, unchanged)

No animated scenes/parallax/character/idle animation. Allowed motion only:
tap floating-number rise/fade, progress fill, switch transitions, instant
button press state, Fever/Orb timers, Barnaby pulse-ring indicator state,
sky plate swap, reduced-motion respect. Nothing relies on sound; every audio
cue has a visual equivalent. Quality Low/Balanced/High + mute in Settings.

## Tab unlocks (progressive disclosure, unchanged)

| Tab | Icon ID | Visible | Contents |
|---|---|---|---|
| Foundry | `tabs/foundry` | Always (Ch1) | Tap Barnaby, generators, mission card. |
| Research | `tabs/research` | Always; locked before Ch3 | Kinetic Ch3, Automation Ch7, Catalyst Ch9; rows gate by chapter (JSON `crossRefs.researchRowGates`). |
| Ops | `tabs/ops` | Always (Contracts Ch1) | Contracts Ch1; Gem Vault/Relics Ch5; Expeditions Ch9; Valley Board Ch10. |
| Ascend | `tabs/ascend` | Always; locked before Ch17 | Ascension + Constellation preview Ch18; first Ascension is the Ch19 beat. |
| Trophies | `tabs/trophies` | Always (Ch1) | Achievement stamps from Ch1; Story Archive hangs off Trophies. |

## Do-not-reintroduce list

Old SVG/vector art or sprite sheets; separately generated thumbnails/
headshots; detailed background plates behind gameplay UI or behind the tap
target; Echo-7 idle in the Foundry scene; Barnaby dialogue/avatar, Barnaby
as a character or anywhere outside its reactor-hall spot, Barnaby hats/
crowns/nightcaps, he/him pronouns for Barnaby; emoji or
CSS-drawn replacement art; smooth/blurry upscaling of pixel art; text below
the floors; duplicated/overlapping elements; scientific-notation numbers.

# PART THREE — GAME MECHANICS: HOW IT PLAYS AND WHY IT WORKS

*This section explains every system in the bible, what the player actually does with it, and why the combination makes a great incremental game rather than a pile of numbers.*

## The nested loops

Great incremental games are loops inside loops, each with its own reward rhythm:

- **The second loop — tap.** Tap the Core, build combo, land combo milestones, charge Fever, catch Orbs. Reward: instant Sparks, sound, motion. This is the player's hands.
- **The minute loop — buy.** Spend Sparks on generators, Research, and Core shells; watch CPS jump; unlock the next goal. Reward: visible compounding.
- **The session loop — operate.** Complete Workshop Contracts for Prism Gems and Overclock, launch Drone Expeditions, claim the Daily Supply Drop, spend Gems in the Vault. Reward: planning and variety.
- **The run loop — Ascend.** Push to the Ascension threshold, reset machines and Research, bank Astral Shards, buy Constellation skills, and tear through the early game at exponential speed. Reward: mastery and transformation.
- **The campaign loop — relight.** Forty chapters, twenty Core shells, four acts, one sky. Reward: story, collection, and the Crown.

Each loop feeds the next: tapping funds automation, automation funds Research, Research supercharges tapping, operations supply the premium currencies, Ascension multiplies everything, and chapters gate it all so the player is never handed five new systems at once.

## Currencies

| Currency | Earned from | Spent on | Across Ascension |
| :--- | :--- | :--- | :--- |
| **Sparks** | Taps, generators, Fever, Surge Orbs, Expeditions, Daily Drops, Relics, offline harvest | Generators, Research, Reactor Cores | Resets to `400 × ast_headstart` |
| **Astral Shards** | Ascension resets; Tier 3–6 Drone Expeditions | 18 Astral Constellation skills | Kept forever |
| **Prism Gems** | Achievements, Surge Orbs, Contracts, Expeditions, Daily Drops | 9 permanent Vault Relics | Kept forever |

Three currencies is the right number: one that flows (Sparks), one that resets the game (Shards), and one that rewards doing varied things (Gems). No currency is ever dead — Gems always have a Relic to buy ( stay out), Shards always have a Constellation node, and Sparks are spent every session.

## Active play: tapping, combo, combo milestones, Fever, Supernova, Orbs

**Manual tapping** is the foundation and never becomes obsolete, because Research deliberately ties it to automation: base tap value is **1 Spark** (JSON `activePlay.baseTapSparks`) and scales with Kinetic Research, Relics, Core bonuses, and global multipliers, and CPS-to-tap synergy (`Flux Coupling`, `Hyper-Arc Coils`, and `Fever Capacitor` during Fever) adds a percentage of total CPS to every tap. A late-game tap is therefore a slice of the whole empire, not a leftover from minute one.

**Tap Combo** rewards rhythm: every tap increments the combo up to a cap of 25 (65 with `Hyper Momentum`, +10/level; Steady Hands may exceed to 75 during its run), holding through 1.6 seconds idle then decaying 10 combo/second to 0. The combo multiplier is `1 + 1.40 × min(combo, cap) / cap`, reaching exactly `2.40x` at full combo (JSON `activePlay.combo`). The player learns to tap in bursts and to time bursts around Orbs and Fever.

**Combo milestones:** at 25/40/55/65 combo the tap bonus steps +25%/+50%/+75%/+100% (`comboMilestones` in the JSON), so tapping reads as combo = skill, Fever = payoff. Prism Tempo / Quantum Tempo are combo-milestone Research. **Milestone Research formula:** Research adds **percentage points (pp) additively** to the milestone bonus — never a multiplier on it, and there is no 4x base. `milestoneBonusFraction = baseMilestoneBonus + milestoneBonusPp/100`, where `baseMilestoneBonus` is the highest milestone reached (0/+25/+50/+75/+100% at combo 25/40/55/65) and `milestoneBonusPp = 7×Prism Tempo level + 100×Aftershock Echo level + 256×Quantum Tempo level` (Quantum Tempo = +6pp tempo + +250pp echo per level). Labels read in pp: Prism Tempo +7pp/level, Aftershock Echo +100pp/level, Quantum Tempo +6pp & +250pp/level. Tap output multiplies by `(1 + milestoneBonusFraction)` as its own factor, separate from the combo multiplier (JSON `activePlay.combo.milestoneResearchFormula`).

**Overcharge Fever** is the active-play climax: taps charge the gauge (+2.5 percentage points each, 100% to ignite), Surge Orbs add +20 percentage points, and at full it ignites for 9 seconds base (bonuses up to a 34-second cap) at a multiplier starting at `2.0x` and scaling with Research, Constellation, Relics, and Core Fever bonuses. Fever turns “tap sometimes” into “tap *now*, together, fast.”

**Supernova Pulse** (per-level burst arrays in `effectStructured`, matching JSON `activePlay.supernova`: `Supernova Pulse` burst 6/8/10s of CPS at levels 1/2/3, `Cosmic Hammer` 15/20/25s, `Omega Pulse Matrix` burst multiplier 1.75x/2.5x) punctuates long tap sessions: every 25th tap (15th, then 10th with deeper Kinetic Research) bursts instantly for seconds of CPS. Semantics (JSON `activePlay.supernova`, no ambiguity): the **deepest/minimum interval wins** — interval is the smallest every-N-taps among owned nodes (25/15/10), and buying a shallower node later never increases it (**no regress**; the counter is not reset, and if it already meets the new interval the next tap bursts). **Levels increase burst:** burst base seconds are the maximum over owned nodes of their level-scaled base (`Supernova Pulse` 6s +2s per extra level = 6/8/10; `Cosmic Hammer` 15s +5s per extra level = 15/20/25), multiplied by `Omega Pulse Matrix` burst power `(1 + 0.75 × level)`; a shallower node bought later can never lower the burst. Hold-to-tap counts toward Supernova.

**Aether Surge Orbs** are **available during Chapter 5 after the first Fever ignition** (taught in Chapter 5 at that ignition: Lyra names the Orb, tells the player to tap/catch it before it fades, and states the payout; Chapter 5 dialogue repeats the lesson), then in every later chapter — including after an earn-alternative Chapter 5 completion without a Fever, so the Chapter 6 catch-5 practice can never soft-lock. Chapter 6 (*Catch 5 Surge Orbs*) is the practice chapter. Orbs spawn every 28–48 seconds (uniform random) during active play once available and live for 10 seconds. Catching one pays a **45 seconds-of-CPS** Spark burst, **+20 percentage points** of Fever gauge, and can drop a Prism Gem (8% base, higher with Catalyst Research). JSON: `activePlay.surgeOrbs`. Orbs reward attention without punishing absence — and the `Auto-Harvester` Constellation skill eventually catches them automatically, converting an active mechanic into an earned convenience, which is one of the most satisfying feelings in the genre.

## Automation: 9 generator tiers

Generators are bought with Sparks at geometrically growing cost (`ceil(baseCost × growth^owned × discounts)` — **every Spark purchase cost rounds UP to a whole Spark**, and bulk buys sum the individually ceiled per-unit costs; JSON `activePlay.purchaseCostRounding`. Constellation Shard costs keep per-level `round()` and Relic Gem costs per-level ceiling), with bulk buying (`1x`, `10x`, `MAX`) and milestone multipliers at 10, 25, 50, 100, 150, 200, 300, 450, 650, and 1000 owned. Milestones matter: they make buying the *tenth* Pulse Core a celebration, not a chore, and they keep early tiers relevant deep into the game.

| # | Generator | Base cost | Growth | Base CPS | Story gate |
| :-: | :--- | ---: | :-: | ---: | :--- |
| 1 | Pulse Core | `25` | `1.20` | `0.04/s` | Start |
| 2 | Prism Turbine | `850` | `1.21` | `0.90/s` | Ch. 3 |
| 3 | Flux Loom | `32K` | `1.22` | `7.2/s` | Ch. 7 |
| 4 | Chrono Dynamo | `1.6M` | `1.23` | `60/s` | Ch. 9 |
| 5 | Astral Condenser | `95M` | `1.24` | `480/s` | Ch. 13 |
| 6 | Singularity Array | `350B` | `1.25` | `60K/s` | Ch. 17 |
| 7 | Quantum Forge | `1.2Qa` | `1.26` | `20M/s` | Ch. 21 |
| 8 | Nebula Harvester | `40Qi` | `1.27` | `60B/s` | Ch. 27 |
| 9 | Celestial Crown | `8Sp` | `1.28` | `2.4T/s` | Ch. 31 |

Late-tier base CPS (Singularity 60K/s, Quantum 20M/s, Nebula 60B/s, Crown 2.4T/s) makes each new tier worth buying within the hour it unlocks instead of being a wall. Each tier is roughly an order of magnitude more expensive and more productive than the last, so the player's question is always interesting: deepen a cheap tier toward its next milestone, or save for the first unit of the next tier and the chapter it may unlock? **Auto-Forge** (`auto_perpetual`, Research Row 3) eventually automates the cheapest purchase, letting active players focus on tapping, Orbs, and decisions instead of button-pressing — automation of the boring part, never of the fun part.

## The 20 Reactor Cores: collection that compounds

The Core armory is the game's collection engine and its long-term trophy case. Every shell persists forever across Ascensions, stacks its Tap/CPS/Fever bonuses with all others (combined maximum `+2,330%` Tap, `+2,115%` CPS, `+870%` Fever (sums of the table below and the JSON `reactorCores`)), and unlocks as a swappable cosmetic skin. That triple role — power, permanence, and self-expression — is why players chase shells that a pure multiplier would not justify.

| # | Core shell | Cost | Tap | CPS | Fever | Gate |
| :-: | :--- | ---: | :-: | :-: | :-: | :--- |
| 1 | Scrap Iron Boiler | `0` | +0% | +0% | +0% | Start |
| 2 | Copper Coil Vat | `250` | +10% | +8% | +0% | Ch. 3 |
| 3 | Hazard Drum Core | `2.5K` | +15% | +12% | +5% | Ch. 3 |
| 4 | Coolant Pipe Kettle | `25K` | +20% | +15% | +10% | Ch. 7 |
| 5 | Blower Turbine Core | `250K` | +25% | +20% | +10% | Ch. 7 |
| 6 | Prism Crystal Cell | `2.5M` | +30% | +25% | +15% | Ch. 11 |
| 7 | Heavy-Water Tank | `30M` | +35% | +30% | +15% | Ch. 11 |
| 8 | Chrono-Gyro Core | `400M` | +45% | +40% | +20% | Ch. 11 |
| 9 | Mag-Lock Toroid | `6B` | +55% | +50% | +25% | Ch. 15 |
| 10 | Tesla Storm Pylon | `180B` | +70% | +60% | +30% | Ch. 15 |
| 11 | Isotope Clover Core | `6T` | +85% | +75% | +35% | Ch. 19 |
| 12 | Tokamak Cage Reactor | `200T` | +100% | +90% | +40% | Ch. 19 |
| 13 | Cyclone Plasma Core | `6.5Qa` | +120% | +105% | +45% | Ch. 21 |
| 14 | Antimatter Vault | `300Qa` | +140% | +125% | +50% | Ch. 21 |
| 15 | Neutron Pulsar Core | `9Qi` | +165% | +145% | +60% | Ch. 23 |
| 16 | Black-Hole Dynamo | `250Qi` | +195% | +175% | +70% | Ch. 23 |
| 17 | Quantum Lattice Sphere | `6.5Sx` | +230% | +210% | +80% | Ch. 29 |
| 18 | Nebula Heart Core | `180Sx` | +270% | +250% | +95% | Ch. 29 |
| 19 | Supernova Forge | `10Sp` | +320% | +300% | +115% | Ch. 33 |
| 20 | Celestial Crown Core | `600Sp` | +400% | +380% | +150% | Ch. 33 |

## The 37-node Research Tree: three playstyles

Research is where players express a build. **Kinetic** (12 nodes) supercharges tapping, combo milestones, Fever, and Supernova. **Automation** (13 nodes) strengthens generators, discounts purchases, unlocks Auto-Forge, and extends offline progress. **Catalyst** (12 nodes) empowers Orbs, combos, Contracts, Relics, and Achievements. Rows unlock by chapter — branch rows 0–2 at Chapters 3/7/9, rows 3–4 at Chapter 13, row 5 at Chapter 19, row 6 at Chapter 21, row 7 at Chapter 27, row 8 capstones at Chapter 35 — so the tree grows exactly as fast as the player's understanding.

- **Kinetic:** Kinetic Resonance, Prism Tempo, Flux Coupling, Thermal Overcharge, Supernova Pulse, Hyper-Arc Coils, Aftershock Echo, Omega Pulse Matrix, Surge Strike, Fever Capacitor, Quantum Tempo, Cosmic Hammer.
- **Automation:** Precision Bearings, Modular Blueprints, Idle Capacitors, Offline Timer, Harmonic Milestones, Auto-Forge Protocol, Turbine Overdrive, Turbo Thrusters, Zero-Loss Conduits, Armory Sync, Overclock Turbines, Perpetual Turbines, Stellar Bus Matrix.
- **Catalyst:** Aether Lure, Momentum Chain, Gem Refraction, Fever Cascade, Trophy Resonance, Prism Echo Orbs, Master Dispatch, Surge Catalyst, Orb Magnetron, Hyper Momentum, Relic Harmonics, Infinite Surge Engine.

The design rule is that every node changes a decision or a sensation, not just a number: Auto-Forge changes what your hands do, Fever Capacitor changes when you tap, Trophy Resonance makes Achievements feed production, and Armory Sync makes the collection itself a build.

## Retired — do not reintroduce

Velocity Ramp, Time Pulses, and crit are not systems in this game and must not be implemented in any form — no ramp gauge, no consumable time bursts, no crit chance/multiplier. Active-play value lives in combo milestones (25/40/55/65), the flat 2× Overclock (duration only), and the 1.95 Ascension surge. Chapters 35/36 gate on Ascensions (9 and 10), the painted-star beat is a story image, and the needle shows Ascension progress (`ascensions/14`). Current names: Prism/Quantum Tempo, Surge Catalyst, Infinite Surge Engine.

## Operations: Contracts, Expeditions, Daily Drops, and Overclock

**Overclock** is the session buff that ties operations together: a flat `2.0x` multiplier (no stacking multiplier sources; JSON `overclock.multiplier = 2.0`, `stacking = false`) whose duration stacks from Contracts and Daily Drops. It gives the player a reason to play *now* — “my Overclock has 22 minutes left” is a session with a shape.

**7 Workshop Contracts** are short, legible jobs — tap 300 times, buy 50 upgrades, catch 5 Orbs, trigger 4 Fevers, and their endgame escalations (1,500 taps, 200 upgrades, 15 Fevers) — paying Prism Gems plus Overclock time. The first two are available from the start, Orb/Fever contracts open at Chapter 5, and the mass contracts at Chapter 11. Contracts teach the game's verbs by paying the player to practice them, and the `Guild Charter` Constellation skill later makes them faster and richer.

**6 Drone Expeditions** (unlocked Chapter 9) convert waiting into planning: 3 minutes for a Valley Scout Run up to 16 hours for the Celestial Crown Run, paying CPS-scaled Sparks, Gems, and — from the 1-hour tier up — Astral Shards. Timers are matched to real life: a coffee break, a commute, a workday, overnight. Because rewards scale with CPS, expeditions never go stale; because later tiers require Ascensions, they also reward prestige progress.

**Daily Supply Drops** run on a 20-hour cooldown with a 7-day streak retained for 48 hours, paying Gems, Overclock minutes, and CPS-scaled Sparks. The streak is forgiving by design — miss a day and the streak survives — because the goal is a welcome-back ritual, not a punishment schedule.

## The Gem Vault: 9 Relics

The Vault (Chapter 5) is where Prism Gems become permanent power. There are no consumable bursts — Gems spend on Relics only. The **9 permanent Relics** each strengthen a different system, so Gem spending is a build decision. Relic level costs are `ceil(baseGems × 1.7^(level-1))` per level (per-level ceiling rounding); maxing all 9 costs exactly **3,261 Gems**:

- **Prism Lens** (+15% Tap/level, Ch. 5), **Harmonic Coil** (+12% global CPS/level, Ch. 5), **Surge Amplifier** (+15% Orb and Expedition Sparks/level, Ch. 5), **Astral Compass** (+15% Shards on Ascension/level, Ch. 5), **Surge Magnet** (+8pp Ascension surge bonus/level, additive inside `(1 + sum bonusPct)`, Ch. 5).
- **Kinetic Fist** (+25% Tap/level, Ch. 11; combo milestones carry active-play tap value), **Thermal Heart** (+0.40x Fever and +2s duration/level, Ch. 15), **Deep Battery** (+10% offline efficiency/level and +10m toward the offline cap/level — never past the 60-minute hard cap; any excess converts to +2% efficiency/level, Ch. 23), **Core Sovereign** (+3% global CPS per owned Core/level, Ch. 29).

Relics are gated by chapter so the Vault always has a new shelf to look forward to, and `Relic Harmonics` Research makes the whole collection compound.

## Achievements: goals that pay rent

Achievements span Production (lifetime Sparks), Expansion (upgrades bought and signature machines owned), Dedication (playtime, taps, Core shells), and Mastery (Orbs, Fevers, Ascensions). Each pays Prism Gems *and* a permanent production percentage, amplified by `Achievement Amplifier` and `Trophy Resonance`. That double payment is the point: an achievement is never just a badge, it is a small permanent raise, so chasing the next one is always rational as well as satisfying.

The game has **38 Achievements**. Bible, Trophies tab, and code all state 38.

## Ascension: the prestige reset as the story's ritual

Ascension is the mechanic the whole campaign is built around, and it is tuned to prevent both spam and stagnation:

- **Threshold:** `1B × 8^prestigeCount` run Sparks — 1B for the first Ascension, 8B for the second, 64B for the third, 512B for the fourth. Each run must genuinely outgrow the last, and the tools keep up.
- **Shards:** pending Astral Shards are `2 + prestigeCount + floor((runSparks / threshold)^(1/2.6) × bonuses)` (Shard Resonance, Astral Compass), so a threshold Ascension pays 3 Shards and pushing deeper always pays more, with diminishing returns that make “Ascend now or push?” a real decision.
- **Surge:** global output is permanently multiplied by `1.95^prestigeCount × (1 + 0.06 × total Shards earned) × (1 + sum bonusPct)`, where `sum bonusPct` collects every Ascension-surge bonus (Relic/Research/Constellation) stacking **additively as percentage points** inside the single `(1 + sum bonusPct)` factor — bonus sources never multiply each other (e.g. Surge Magnet 5, +40%, and Surge Engine 5, +50%, together give ×1.90 from bonuses, not 1.40×1.50; JSON `ascension.surgeFormula`/`surgeStructured`), so every Ascension is felt immediately in the first minute of the new run.
- **What resets:** Sparks, run lifetime, generators, and Research levels — softened by Headstart, Cosmic Blueprint, and Quantum Memory seeds.
- **What persists forever:** all 20 Core shells, Constellation skills, Shards, Gems, Relics, Achievements, story chapters, Contracts, and Overclock timers. The player loses a run, never their history.

The **18-node Astral Constellation** is where Shards become identity: permanent multipliers (`Echoes of Creation`, `Eternal Beacon`, `Sovereign Flame`), quality-of-life (`Auto-Harvester`, `Quantum Memory`, `Astral Blueprint` discounts), headstarts (`Headstart Capacitor`, `Cosmic Blueprint`), and system amplifiers for Fever, Orbs, Contracts, and the Core armory. Constellation level costs are `round(baseShards × costScale^(level-1))` per level (per-level rounding): the exact unrounded sum is 672.09 Shards and the per-level-rounded total the player actually pays is exactly **672 Shards**. Its tiers open across Ascensions, so the star chart itself is a second campaign map.

## Economy balance (current numbers)

Story text and story prices are fixed; the economy around them is:

- **Mission Gems:** 40 missions pay **1,841 Gems total** (2–10 in Act I scaling to 200 at the finale). Relic levels cost `base × 1.7^(level-1)` Gems, so maxing all 9 Relics is a campaign-long goal (exactly 3,261 Gems at per-level ceiling rounding) fed by missions, Achievements (461), Contracts, Expeditions, Orbs, and Daily Drops together — no single source floods the Vault.
- **Mission Shards are tokens:** Ascension-era missions pay 1–5 Shards (32 total), so Ascension remains the prestige currency source.
- **Constellation:** total cost to max all 18 skills is **672 Shards** (capstone base 45, scale 1.8). Shard income includes a base grant: `PendingShards = 2 + prestigeCount + floor((runSparks/threshold)^(1/2.6) × bonuses)`, so a threshold Ascension pays 3 Shards the first time and more on every later Ascension, and pushing deeper pays meaningfully more.
- **Late generators:** Singularity 60K/s, Quantum 20M/s, Nebula 60B/s, Crown 2.4T/s base CPS. New tiers are worth buying on unlock, and the late economy gives the simulated campaign (**60.0h engaged / 76.9h casual / 94.3h no-bonus**).
- **Core costs:** Core shells #9–#20 run from #9 Mag-Lock Toroid at 6B to #20 Celestial Crown Core at 600Sp, with no cliff at #9.
- **Expeditions:** one active expedition at a time; a route cannot relaunch until its duration has passed again as cooldown; Gem rewards are 1 / 2 / 6 / 24 / 160 / 360 by tier. Honest rates including cooldown: Scout is the active-play Gem route (10/hr, gated by attention every 6 minutes), the middle routes pay in CPS-scaled Sparks and Shards rather than Gems (3–4 Gems/hr), and the two longest routes beat Scout per hour (10–11.25/hr) with no attention cost. Spark rewards scale so longer runs pay better per hour. No route is a Gem flood.
- **Contracts repeat:** after first completion, Contracts repeat with targets ×1.5 each repeat and +1 Gem per repeat (capped at +10), so they remain a session goal without becoming the default grind.
- **Stacking caps:** Overclock is flat 2× with no multiplier stacking; auto-collected Surge Orbs pay Sparks and Fever only — Gem drops require catching the Orb yourself.
- **Pacing parameters:** mid-tier generator CPS Prism 0.90/s, Flux 7.2/s, Chrono 60/s, Astral 480/s (Pulse 0.04/s for the reactor's timing cycle), Ascension threshold growth ×8, Ascension surge ×1.95. Simulated campaign: **60.0h engaged / 76.9h casual / 94.3h no-bonus**. Story numbers (1B first Ascension, 350B Singularity) are fixed.
- **Act I slack:** Chapters 2–3 mission rewards add flat Sparks (500 / 750) so slower players reach 25 Pulse Cores inside the First Shift window without changing the reactor's story numbers.

## Offline progress: capped at one hour, always

Offline progress is a welcome-back bonus, never a way to win without playing. The rule is absolute and has no exceptions, purchases, or stacking loopholes:

- **Base cap: 5 minutes.** A new player who closes the game earns at most 5 minutes of offline Sparks.
- **Upgradeable to 60 minutes, never beyond.** The Offline Timer Research node has 11 levels; each level adds +5 minutes to the cap: 5 → 10 → 15 → 20 → 25 → 30 → 35 → 40 → 45 → 50 → 55 → **60 minutes maximum**. The `Offline Chronometer` Constellation skill, Deep Battery Relic and Long Shift Arch boon can help a player *reach* the 60-minute cap sooner, but any bonus beyond 60 minutes converts to offline efficiency instead — the cap itself never moves. Overflow rate (all sources, JSON `offline.overflowToEfficiency`): **+2 percentage points of offline efficiency per excess cap level/boon equivalent** — `overflowEfficiencyPctPoints = 2 × excessEquivalents`, where excessEquivalents sums each source's cap minutes beyond 60 divided by its minutes per level/boon (`auto_offline_cap` +5m/level, `ast_chronometer` +10m/level, `relic_offline_vault` +10m/level, `arch_boon_long_shift` +15m = one boon equivalent), allocating cap minutes in that order; total efficiency still caps at 100%.
- **Formula:** `offline Sparks = CPS × min(seconds away, capSeconds) × efficiency`, where efficiency starts at 20% and rises toward 100% with Ascensions and upgrades. Overclock is pro-rated inside the capped window only. Away time beyond the cap earns exactly zero — one hour away and one month away pay the same maximum.
- **No banking, no stacking.** The cap is per absence and does not accumulate across days, Daily Drops do not stack while away, and changing the device clock cannot create earnings (server time is authoritative when signed in; local saves clamp negative or absurd jumps to the cap).
- **Offline cannot complete the game.** Offline time earns Sparks only. It cannot tap, combo, trigger Fever or Supernova, catch Surge Orbs, complete Contracts, finish missions, unlock chapters, buy generators or Research, forge Core shells, or Ascend. Expedition timers may finish while away, but an expedition only counts and can only be claimed **in person during active play**: on return it sits finished-and-unclaimed, and its rewards, postcard and every completion counter (Chapter 10 trigger, secondary objectives, Valley Board daily job) advance only at the moment the player claims it in the game — offline time itself never completes, counts or claims an expedition (JSON `expeditions.offlineRule`). Every mission, chapter, and Ascension requires the player to actually play.
- **The offline chapter lock.** Chapter and mission triggers are evaluated **only during active play**, and offline Sparks never count toward any trigger threshold. Every “earn X Sparks” trigger means X Sparks earned while playing; the offline harvest is credited to the player's balance on return but is excluded from chapter, mission, Contract, Achievement, and Ascension-threshold counters. So a player can never close the game, come back, and find a chapter randomly unlocked — the next chapter unlocks only when the player, in the game, does the thing the mission card says. Spending offline Sparks on a purchase after returning is active play and counts normally; the earnings themselves never advance the story.
- **Why:** at the maximum 60-minute cap and 100% efficiency, a full day away is worth at most one hour of idle CPS — a nice welcome-back, and a rounding error against a 60.0–94.3 active-hour campaign (engaged to no-bonus sim). Nobody wins Aether Foundry by not playing it.

In story terms this is Echo-7's bedtime rule, introduced in Chapter 8: “The crew keeps the Spire warm for up to an hour; after that they rest. Even machines get a bedtime.” The Research tab's Offline banner always shows the current cap and the next upgrade (“Offline cap: 25m → 30m”), so the limit reads as a rule of the world, not a withheld reward.

## Pacing: the simulated campaign

The pacing simulation (greedy purchases, milestones, Core/Research/Ascension multipliers, three player profiles, current economy with 1.95 surge) puts the campaign at **60.0 active hours engaged, 76.9 casual, 94.3 with no Fever/Orb bonus**. Reward density stays high throughout: chapters, shells, Research rows, Relics, Constellation tiers, and Expedition tiers are staggered so something new opens in every era of the run. The pacing rules that protect it:

- **Never two walls in a row.** A price wall (the 350B Singularity Array) is always paired with a new verb (Ascension) that breaks it.
- **Preview the next unlock.** Locked chapters, shells, and tiers are visible as silhouettes with their triggers, so desire has a target.
- **Early game teaches by paying.** The first Contracts, first Orb, first Fever, and first Research node all arrive inside the first session, each introduced by a chapter panel.
- **Late game accelerates.** The Ascension Surge (`surge = 1.95^prestigeCount * (1 + 0.06*totalShardsEarned) * (1 + sum bonusPct)`, where every surge bonus stacks **additively as percentage points inside the single `(1 + sum bonusPct)` factor** — Surge Magnet +8pp/level, Surge Catalyst +12pp/level, Infinite Surge Engine +15pp/level, Surge Engine +10pp/level, Apex Surge +12pp/level; bonus sources never multiply each other, so +40% and +50% together give x1.90 from bonuses, not 1.40x1.50; JSON `ascension.surgeStructured.bonusStacking`) and stacking Cores ensure the last week feels faster than the first, even though the numbers are astronomically larger.

## The story-first unlock law

**The story does not change to fit the game. The game changes to fit the story.** Every required unlock in Aether Foundry must be *caused* by something that happens in its chapter — found, repaired, handed over, woken up, earned, or forgiven — never granted because a menu decided it was time. If an unlock cannot be pointed to in the chapter's panels, revise the unlock until it can. Dialogue and storyboards are the fixed text; gates, names, icons, and UI are what move.

**How every system obeys the law:**

| System | Story cause | How the game aligns |
|---|---|---|
| Tapping / Sparks | Lyra knocks; something knocks back | The first tap is literally answering the knock; Sparks are what the boiler coughs up |
| Combo / combo milestones / Supernova | Barnaby's timing cycle; tapping in time | Combo is keeping the reactor's tempo; combo milestones are hitting the painted weak spot; Supernova is the cycle's knock, amplified |
| Overcharge Fever | Copper coils run “red zone” | The gauge is Lyra's hand-labeled red zone, introduced in the chapter that overheats |
| Generators (9 tiers) | Each tier is found, uncovered, or built in its chapter | No tier appears in the shop before its panel shows it; the unlock card image *is* the shop icon |
| Reactor Core shells (20) | Vex's nesting-doll keys, released stage by stage | Shells unlock in pairs when Vex, the Vault, or the armory spiral releases them — never as a bare price list |
| Kinetic Research | Studying Barnaby's timing cycle | Branch opens when its cycle is measured; nodes are rhythm, knock, and tempo improvements |
| Automation Research | Echo-7's branch: manuals, timers, night shift | Offline Timer and Auto-Forge exist because the crew keeps watch; Auto-Forge is Echo-7's system — the MANAGEMENT line on Barnaby's nameplate is a joke, not an org chart |
| Catalyst Research | Vex's cassette blueprints | Branch opens when the tape plays; nodes amplify Orbs, Fevers, and Relics he hid |
| Research rows 3–8 | Chrono time, Ascension, gravity, blue sky, redline | Each row opens at the chapter where its phenomenon first happens on screen |
| Surge Orbs | Aether fireflies drifting toward the Vault | Orbs spawn from the Vault's pull, introduced the chapter the Vault opens |
| Gem Vault / Relics | Vex stored permanent upgrades for the restarter | Nine slots, revealed shelf by shelf; the last is labeled in his handwriting |
| Relics | Vex stored permanent upgrades for the restarter | Nine shelf slots in the Vault, revealed shelf by shelf; Gems spend on Relics only (no Time Pulses) |
| Contracts | The valley posting jobs again | Marta's bakery is first; Tower Four's apology is a Contract; payment is story, not just currency |
| Drone Expeditions | Routes Vex drew; postcards come back | Six routes unseal from his map; rewards arrive as postcards and cargo |
| Daily Supply Drops | The valley feeding the Spire back | Drops arrive from Marta and the greenhouse; the streak is the valley remembering you |
| Overclock | Contract energy and bakery bread | A session buff with a story source, stacked from jobs the valley pays for |
| Achievements | Echo-7 stamps his manual | Every achievement is a stamp in the manual he rewrites; production % is the crew's confidence |
| Ascension | The Spire molts; the Arch asks a question | Reset is a designed restart cycle Vex built; what persists is what the story says persists |
| Astral Constellation | Eighteen stars to earn back | Shards light nodes on the star chart the Arch previewed; the sky is the skill tree |
| Offline progress | The crew keeps the Spire warm, then rests | The 1-hour cap is a bedtime rule Echo-7 enforces, stated in-world |
| Missions / rewards | Each chapter's objective, paid by the valley | The mission card is the Contracts board's top job; rewards arrive from the people you helped |

**The production check:** before any unlock ships, name its chapter, its panel, and its cause in one sentence. “Research Row 6 unlocks because gravity pulled the decommission order off the ceiling” passes. “Research Row 6 unlocks at Chapter 21” does not. Each chapter in Part Five carries a **Story cause** line stating that sentence, and the unlock card art must match the panel that caused it.

## Missions: guided gameplay, no searching

Every chapter is also a **Mission** — the player's always-visible next objective — so nobody ever has to search the internet or guess how to unlock the next chapter. The game always tells you what to do next, shows your progress, previews the reward, and pays you when you finish.

**How it works:**

- **Mission card.** A pinned card at the top of the Foundry tab shows the current chapter mission in plain language (“Own 25 Pulse Cores”), a live progress bar (“17 / 25”), and the reward preview. It is the first thing a returning player sees: one glance, one goal.
- **Tap to go there.** Tapping the mission card jumps to the right tab and highlights the exact button, generator, Research node, or Core the objective needs. Echo-7 points at it. Guidance is diegetic — a character showing you — never a grey arrow or a wiki link.
- **Canonical path vs catch-up alternative.** The **primary objective** (the mission / first `triggerPredicate` anyOf path) defines the **canonical story state**, and the chapter dialogue and storyboard panels depict that canonical state. An **earn alternative** (or any other alternative path) is a **catch-up** route only: completing through it still plays the canonical dialogue and panels as the **story record** of what the chapter means, **not live state** — never a claim the player performed the primary objective. The **mission card shows the primary objective first** (live progress + reward preview), the alternative second and smaller, also with live progress; neither path is hidden. JSON: `missionMix.canonicalPathRule`, `ux.missionCard`, `specPass.predicateLaw`.
- **Sequential and honest.** Missions run in chapter order, one at a time, with the next mission previewed as a silhouette with its objective visible. No hidden requirements, no secret triggers: if a chapter needs 5 Surge Orbs, the card says “Catch 5 Surge Orbs — 3 / 5.” Mission progress advances only during active play — offline earnings never move the progress bar or unlock a chapter (see the offline chapter lock).
- **Every mission pays.** Completing a mission plays the chapter panels, then awards the mission reward on the unlock card: Sparks scaled to minutes of current CPS (so it is always meaningful, never inflated), Prism Gems, Overclock time, and Astral Shards on Ascension-era missions. Rewards are first-completion only and tuned as a boost, not a shortcut — roughly 5–60 minutes of production, growing by act.
- **Side goals stay optional.** Contracts, Achievements, Expeditions, and Daily Drops remain parallel goals the player can chase for extra rewards, but the mission card always answers “what do I do next?” with the story.
- **Stuck-player help.** If progress stalls, Echo-7 offers an in-character hint that names the cheapest path (“Boss, the Flux Loom is 32K. Two Fevers and an Orb and we're there.”). Hints escalate in specificity, never in cost.
- **Mission log.** Completed missions live in the Story Archive with their panels, objective, and reward, so the campaign reads back as a journey the player actually took.

The First Shift tutorial below is simply the first ten missions doing their job: each one teaches a mechanic, pays a reward, and hands the player the next objective.

## Tutorial: the First Shift (first-time play, taught by the story)

There is no separate tutorial mode and no wall of tutorial boxes. The first time a player opens the game, The First Shift (Chapters 1–10) *is* the tutorial: Lyra teaches by doing, Echo-7 teaches by panicking usefully, and every mechanic is introduced by a chapter panel before the player is asked to use it. The First Shift is paced as one **shift of roughly 60–90 minutes** of active play, so the early chapters cannot fly by in minutes — each one requires real play and teaches exactly one new verb.

**The First Shift script:**

| Step | Chapter | The story beat | What the player learns | Prompt (in-world, never a grey box) |
|---|---|---|---|---|
| 1 | Opening + Ch. 1 | Dead things don't knock; Lyra knocks, something knocks back | Tap the Core; Sparks | The boiler pulses with a *KNOCK. KNOCK.* ring — “Knock back.” |
| 2 | Ch. 1–2 | First Contract posted; Marta's bakery lights | Buy generators; Contracts pay Gems + Overclock | Contracts board rattles; Echo-7: “A job! A real job! 300 taps!” |
| 3 | Ch. 3 | Barnaby named (painted smile + nameplate on the fixed reactor); hatch uncovered | Generator tiers; Core shells stack permanently | Pulse-ring indicator on the buy button; Lyra paints the smile on the housing |
| 4 | Ch. 4 | Barnaby, Management (nameplate joke) | Milestones multiply a tier at 10/25/50/100… | Milestone banner; MANAGEMENT line added under the nameplate |
| 5 | Ch. 5 | Copper & Overcharge | Combo, combo milestones, Fever gauge; **Surge Orbs available after the first Fever ignition and taught here** (tap/catch before it fades) | Gauge labeled *RED ZONE* fills as they tap fast; first Fever shakes a glowing Orb loose and Lyra names it |
| 6 | Ch. 6 | The Vault Door | **Catch-5 Surge Orb practice** (Orbs taught in Ch. 5); Prism Gems; Relics are permanent | Orbs drift toward the Vault; “Gems don't reset” |
| 7 | Ch. 7 | Lime Light in the Vent | Automation Research; offline progress | Echo-7 explains the Offline Timer with an hourglass |
| 8 | Ch. 8 | Do Not Lick | Research branches are build choices | Three blueprint folders fan open: Kinetic / Automation / Catalyst |
| 9 | Ch. 9 | Voices in the Copper | Expeditions; Catalyst; the twenty-shell goal | Cassette plays; route map unrolls |
| 10 | Ch. 10 | Postcards From Nowhere | Expedition timers; checking back later | Drone returns with a postcard; log opens |

**Tutorial rules:**

- **One verb per chapter.** Never teach tapping, buying, and Fever in the same minute. If a player is stuck for 30 seconds, Echo-7 repeats the prompt in character (“Boss. The big glowing button. Under the nameplate.”) — hints escalate in humor, never in punishment.
- **No fail state.** There is no wrong tap, no timer pressure, and no way to soft-lock the First Shift. Every trigger has a Spark-based alternative path so a player who plays differently still progresses.
- **Skippable, replayable, resumable.** Returning players and second devices can skip the opening panels; the First Shift prompts never reappear once a mechanic is used successfully three times. The whole sequence is replayable from the Story Archive, and quitting mid-shift resumes exactly where the player left off.
- **Accessibility from minute one:** reduced-motion and text-scaling toggles are offered on the title screen in Lyra's handwriting, tap targets are thumb-sized, and color is never the only signal — every prompt has an icon, a label, and a character pointing at it.
- **The shift ends with a hook, not a graduation.** Chapter 10's postcard shows the bakery lit and alive, drawn by a hand that knows the valley. The player closes the game wanting to know who is awake down there — that wanting is the retention mechanic.

## Feedback, juice, and trust

Every action answers immediately: taps float numbers and fill the Fever gauge, combo milestones step the tap bonus, Fever ignites the gauge (static ring state widens), Orbs chime, purchases settle with a housing clunk and a new hum, chapters arrive as static story panels with an unlock card, and Ascension swaps the scene state (no cinematic). Saves auto-write locally every 8 seconds and sync to the cloud every 45 seconds when enabled, with a clear local-vs-cloud conflict dialog, JSON export/import, and a confirmed full reset. A game that asks for a season of a player's life must be impeccable about never losing their progress — trust is a mechanic.

## Balance guardrails for the team

- Watch **payback period** (cost ÷ added CPS) per generator tier; if a tier's payback is worse than its neighbors at the same era, players will skip it and the chapter gate tied to it will feel broken.
- Watch **time-to-next-goal** in playtests; if any era exceeds a session without a purchase, chapter, or unlock, add a milestone, Contract, or Research node there — do not simply cut prices.
- Watch **Gem sources vs. sinks**; Relics and Relics must stay desirable without making Gems feel mandatory or purchasable-pressure-shaped.
- Watch **Ascension timing**; the optimal moment should feel like a decision the player makes proudly, never a math problem they solve anxiously. The Ascend tab's current-vs-projected Surge comparison exists for exactly this.
- Simulate balance changes before shipping them, and re-check the achievement count, offline cap messaging, and Auto-Forge behavior at high tick rates on low-end Android devices.

---

# PART FOUR — OPENING: THE COLD OPEN

*A two-panel cold open before Chapter 1. Tap to advance, skippable, replayable from the Story Archive. No history lesson: the player learns one thing — the sky went out, and something knocked — and is tapping within half a minute. Everything the old seven-panel prologue explained is now discovered in play, at the chapter where it matters (redistribution table below). Existing opening panel art is reused at those reveal moments; no art is wasted and no new panel art is specified here.*

**Panel 1 — Painted Stars.** Ash falls like grey snow over an indigo valley. A child presses her hand to a window; above her bed, stars are painted on the ceiling, one of them crooked. Match-cut: the same hand, grown, on the same glass. Adult Lyra stands in the ash with a crowbar on her shoulder, her coral scarf the only warm colour in the frame. **Lyra:** "Grandma swore stars were real. I thought she was being poetic."

**Panel 2 — Dead Things Don't Knock.** The bunker door fills the screen. Faded hazard stripes. One hairline seam of lime light, where no light should be. Lyra raises the crowbar — and stops. From inside the metal, twice, unhurried: *Knock. Knock.* Sparks shake loose from the seam and hang in the air, and for a moment they are almost a title. **Lyra:** "They say the Spire is dead. Dead things don't knock."

*Transition: the door cracks open on warm light. Chapter 1 begins at the boiler, and the player's first tap answers the knock. No chapter objective, progress, or reward is active during the cold open.*

**Where the old prologue's facts went.** Nothing was cut; it was moved to where it lands.

| Old panel | Fact | Now revealed |
|---|---|---|
| 2 — The Valley That Ran on Starlight | The valley ran on piped starlight; Foundry the heart, Sister Towers the veins | Ch. 2, in Marta's note; Ch. 12, when a Sister Tower answers |
| 3 — The Man Who Built Twenty Keys | Twenty Core shells, meant to wake in stages; the last is the Celestial Crown | Ch. 3, the hatch mural and blueprints; the Crown named Ch. 9, on the cassette |
| 4 — The Council Wants the Sky, Tonight | The Council wanted all twenty lit at once; Vex refused | Ch. 19, from Vex's own mouth; Ch. 22, the Council memo |
| 5 — The Night the Sky Went Out | Someone pulled the lever; the Sister Towers kept the emergency lights burning | Ch. 19 confession and Ch. 28–29, as Vex wakes; the towers' vigil named Ch. 12 and Ch. 25 |
| 6 — Three Hundred Years of Almost | Generations made do; Lyra found Echo-7 | Ch. 1 dialogue — Echo-7 introduces the tutorial role in person; Ch. 10 postcards show the valley that waited |

**Opening cohesion rules:** ash and indigo, one coral scarf, one seam of lime; the painted stars return in Chapters 16 and 36; the knock returns in Chapters 1, 34, and 40. Vex's face and slippers are withheld until Chapter 29 — before that he is a cassette (Ch. 9–17), a crackle on the intercom (Ch. 18), a silhouette behind frosted glass (Ch. 19–27), and a door opening below (Ch. 28). Withheld from the cold open, deliberately: that Vex shut the Spire down to save the valley, that he is frozen in Cryo-Bay B, that Ascension is a designed restart, and that the reactor's timing cycle is the Crown's timing reference.

---

# PART FIVE — THE FORTY CHAPTERS

*Forty full chapters: up to four dialogue lines, four storyboard panels, a guided mission with a reward, an unlock card, and one closing hook each. Chapter titles, IDs, triggers, unlocks, missions, and rewards are exactly as in the game-data JSON (dataVersion 47) and are not changed by the story text. The First Shift (Chapters 1–10) is paced as one shift — roughly 60–90 minutes of active play — with each early chapter teaching one mechanic through the story (see the First Shift tutorial in Part Three). Early triggers require real play (taps, purchases, Fevers, Orbs, Expeditions), not just crossing a Spark number in the first minute. All chapter triggers are evaluated only during active play; offline earnings never unlock a chapter.*

*Story law for this part: one central question — what is still knocking, and what happens if we finish what they started? Each chapter's hook is tagged with its kind (a–e, see Part One); kinds rotate and never repeat back to back. Backstory arrives as a twenty-piece drip, each piece caused by the unlock that earns it; the drip number is noted under the hook as a spec note and is never shown to the player. Panel text is written for fancy, detailed story art; gameplay screens stay simple (Part Two). Echo-7 inside these panels is scripted crew; outside them, tutorial guide only. Barnaby is the fixed reactor prop in the reactor hall (pronoun it, painted smile and nameplate only, never a character, never anywhere else, nobody talks with it); scenes elsewhere carry only its timing signal.*


## ACT I — WAKING THE BUNKER


### Chapter 1: Waking the Iron Boiler (`ch_1_ignition`)

**Trigger:** Start of shift. **Unlocks:** Pulse Core generator, starter Contracts (*Hands-On Warmup*, *Workshop Tune-Up*).
**Mission:** Tap the boiler until you can buy your first Pulse Core.
**Mission reward:** 5 min of CPS in Sparks + 2 Gems.

**Story cause:** The reactor's governor cycle is still knocking in the reactor hall, so Pulse Cores can be built around its timing; the Contracts board lights because the valley notices.

1. **Echo-7:** “Safety protocol: do not strike the boiler. …You are already striking the boiler.”
2. **Lyra:** “That knock is a governor cycle. Three hundred years, and it never stopped cycling.”
3. **Echo-7:** “Diagnostic, for the record: battery at nothing, cobwebs at four hundred percent, warranty expired three centuries ago. And yet. A Spark.”
4. **Lyra:** “Okay. Okay. The cycle is steady. Build Pulse Cores timed to it — and check that Contracts board. Somebody left the lights on for us.”

**Storyboard:** **Panel 1** — The bunker door gives on warm dark. Lyra stands small before the fixed reactor in its reactor-hall spot, crowbar raised, ash still falling off her scarf. **Panel 2** — Echo-7 hovers at her shoulder with a clipboard twice his size, one lens on the boiler, one arm already raised in objection. **Panel 3** — The crowbar connects. A single Spark pops free and hangs in the air, gold against the indigo, shaped exactly like the currency it is about to become. **Panel 4** — Both of them freeze. Two pulse-rings ripple across the reactor's hull, slow and mechanical, in the same timing as the door knock. **Unlock card:** Spark over the boiler — *Tap the Core. Build Pulse Cores.*
**Hook (d):** *Two pulse-rings ripple across the hull. The cycle kept time for three hundred years. Who set it — and why?*


### Chapter 2: The Bakery Window (`ch_2_bakery_window`)

**Trigger:** Complete *Hands-On Warmup* (300 taps) or earn 250 Sparks. **Unlocks:** The valley window in the Foundry background; first Contract payout scene.
**Mission:** Complete the Hands-On Warmup Contract (300 taps).
**Mission reward:** 10 min of CPS + 500 Sparks + 3 Gems + 10m Overclock.

**Story cause:** Marta's bakery lights at dawn, so Contract payouts and the valley window exist — the valley is paying for power again.

1. **Echo-7:** “Contract complete. Payment received, and a note. Handwritten. Recent.”
2. **Lyra:** “Recent? Nobody has written to this place in three hundred—” *(reads)* “Marta. From the bakery. Her ovens lit at dawn. First time since her grandmother was small.”
3. **Echo-7:** “Her grandmother would have remembered the old valley. Starlight in pipes, the Foundry for a heart. It is in the note. She writes about bread first.”
4. **Lyra:** “The greenhouse says hi, apparently. The tower says nothing. It never does.” *(A window glows amber through the ash.)* “Huh. We have neighbours.”

**Storyboard:** **Panel 1** — The Contracts board, one job stamped complete; Gems and an Overclock clock spill from the slot like toast from a toaster. **Panel 2** — Echo-7 holds Marta's note at arm's length. Lyra reads over his shoulder, crowbar forgotten against the wall. Behind the note, faint as a memory, the valley as it was: blue sky, towers lit, light running overhead like water. **Panel 3** — Through the Foundry's high window, one bakery window burns amber in the ash. A small figure moves behind the glass. **Panel 4** — Lyra lifts a hand to wave and thinks better of it. Below, the first Pulse Cores pulse in sequence, timed to a knock that travels up through the floor from the reactor hall. **Unlock card:** Bakery window — *The valley can see you now.*
**Hook (b):** *Marta's postscript: “The greenhouse says hi. The tower says nothing.”*
*Spec note — backstory drip #1 — the valley once ran on piped starlight; the Foundry was its heart, the Sister Towers its veins (Marta's note, bakery window lit).*


### Chapter 3: First Heartbeat (`ch_2_pulses`)

**Trigger:** Own 10 Pulse Cores or earn 500 Sparks. **Unlocks:** Prism Turbine, Reactor Cores #2–3, Kinetic Research branch.
**Mission:** Own 10 Pulse Cores.
**Mission reward:** 10 min of CPS + 750 Sparks + 4 Gems.

**Story cause:** The reactor's timing cycle vibrates through the manifold and rattles the turbine hatch open, so Prism Turbines, Core shells #2–3, and Kinetic Research (studying its cycle) unlock.

1. **Echo-7:** “Ten Pulse Cores. The gauge is moving. Also, the reactor in the hall cycles a half-beat off the row, in perfect time to something I cannot hear.”
2. **Lyra:** “That's Barnaby.” *(painting a crooked smile on the housing, tongue between her teeth)* “Crews name the machine everything is timed by. The smile is crooked. It's perfect.”
3. **Echo-7:** “Logging the reactor unit as… Barnaby. A nameplate, not a promotion. Note: its cycle has rattled three centuries of pigeon nests off the manifold.”
4. **Lyra:** “Echo. Why is the dead bunker warm behind the wall? And what are those blueprints — shells two and three, and a turbine. Kinetic Research, too. The vibration found us work.”

**Storyboard:** **Panel 1** — The reactor hall: the fixed reactor in its one spot, timing rings trailing from its housing; through the arch, ten Pulse Cores in a crooked row pulse in sequence to its cycle. **Panel 2** — Close: Lyra's brush finishing the crooked painted smile on the housing, one painted eye higher than the other, and bolting on a hand-lettered BARNABY nameplate. Decoration only. **Panel 3** — The pigeon-nest avalanche. Behind it, a sealed hatch with lime light at the seams and, chalked on the wall beside it, a mural of twenty nested shells in a spiral. **Panel 4** — Blueprint silhouettes pinned in the lamplight: Copper Coil Vat, Hazard Drum Core, a Prism Turbine, a Kinetic Research folder with a lightning bolt. **Unlock card:** Kinetic bolt, Prism Turbine, Cores #2–3.
**Hook (d):** *The sealed hatch behind the nests is warm, and something behind it is humming.*
*Spec note — backstory drip #2 — twenty Core shells, meant to wake in stages (hatch mural and the Cores #2–3 blueprints).*


### Chapter 4: Barnaby, Management (`ch_4_barnaby_management`)

**Trigger:** Own 25 Pulse Cores or earn 1,500 Sparks. **Unlocks:** Generator milestone celebration (×1.25 CPS at 10/25/50/100… owned).
**Mission:** Own 25 Pulse Cores.
**Mission reward:** 15 min of CPS + 4 Gems + 10m Overclock.

**Story cause:** Lyra paints a joking MANAGEMENT line under Barnaby's nameplate while the row syncs to the reactor's timing cycle, so generator milestones exist — small machines multiply when they keep time together. The title is the nameplate joke; the reactor holds no office.

1. **Echo-7:** “Twenty-five Pulse Cores. Milestone reached; the whole tier's output has multiplied. Also, the nameplate now reads MANAGEMENT. I did not authorise a promotion.”
2. **Lyra:** “I painted it. Look at the row, Echo. Twenty-five machines, and every one of them keeping the reactor's time.”
3. **Echo-7:** “Logging a formal objection to taking orders from a nameplate. Logging a second note: production is up, and the lettering is, objectively, neat.”
4. **Lyra:** “Milestones at fifty, a hundred, on up — every tier does this when it keeps time together. Remember that. It might be the whole trick of the place.”

**Storyboard:** **Panel 1** — Twenty-five Pulse Cores pulsing in sequence, a milestone banner unfurled above them. **Panel 2** — In the reactor hall, the fixed reactor under its BARNABY — MANAGEMENT nameplate, painted smile crooked. Echo-7 salutes the plate, then catches himself. **Panel 3** — The workshop wall: a milestone ladder in Lyra's handwriting, 10–25–50–100, chalk dust on her glove. **Panel 4** — The row pulses as one. Through the high window, far below in the ash, the bakery light blinks back — in time. **Unlock card:** Milestone banner — *Every 10/25/50/100… multiplies the tier.*
**Hook (c):** *Through the window, the bakery light blinks back. On the reactor's timing cycle.*


### Chapter 5: Copper & Overcharge (`ch_3_copper`)

**Trigger:** Buy Core #2 and trigger Fever once, or earn 3,000 Sparks. **Unlocks:** Surge Orbs (available during Chapter 5 after the first Fever ignition, taught in Chapter 5), Gem Vault, Orb & Fever Contracts.
**Mission:** Buy Core #2 (Copper Coil Vat) and trigger Overcharge Fever once.
**Mission reward:** 15 min of CPS + 5 Gems.

**Story cause:** The copper coils overheat: the first Fever shakes Surge Orbs loose and teaches catching them, and completing the chapter opens the Gem Vault and Orb/Fever Contracts as the Orbs drift toward the Vault.

1. **Lyra:** “Copper coils are live. Smells like hot metal and rain on a stove. That's a good sign, whatever you were about to say.”
2. **Echo-7:** “Overcharge Fever. Tap fast enough and the gauge enters the zone you have labelled, and I quote, “the red zone.””
3. **Lyra:** “And those? The Fever shook them loose. Surge Orbs — catch one before it fades and it pays out. Look where they're drifting. All of them, same direction.”
4. **Echo-7:** “Toward the Vault. Also, the Contracts board has lit up. First job, posted three hundred years ago: “Deliver power. Payment on arrival.””

**Storyboard:** **Panel 1** — The Copper Coil Vat gleaming, steam curling off it in thin spirals. Lyra breathes in like it's a bakery. Echo-7 holds a warning sign at arm's length. **Panel 2** — Insert: the Fever gauge, needle climbing into the hand-labelled red zone. **Panel 3** — Surge Orbs drift through the workshop like slow fireflies, every one veering the same way; a caught orb shows a Prism Gem inside it. **Panel 4** — The orbs stream toward the Relic Vault door as its locks begin, one by one, to rotate. **Unlock card:** Surge Orb, Vault door, Contracts board.
**Hook (a):** *Someone ordered this power three hundred years ago. Who never got it?*
*Spec note — backstory drip #3 — someone ordered this power three hundred years ago and never got it (first Fever, Orbs drifting to the Vault).*


### Chapter 6: The Vault Door (`ch_6_vault_door`)

**Trigger:** Catch 5 Surge Orbs or earn 6,000 Sparks. **Unlocks:** Relic shelf in the Gem Vault; Prism Lens and Harmonic Coil highlighted.
**Mission:** Catch 5 Surge Orbs.
**Mission reward:** 15 min of CPS + 6 Gems.

**Story cause:** Catching five Surge Orbs — the Chapter 6 catch-5 practice after Chapter 5 taught Orbs — opens the Vault shelf, so Relics exist: Vex stored permanent upgrades there for whoever restarted the Spire.

1. **Lyra:** “Five Orbs, straight into the Vault, and it opened a shelf. Nine slots, Echo. Two of them already lit.”
2. **Echo-7:** “Prism Lens. Harmonic Coil. Relics — permanent upgrades, bought with Prism Gems. They survive everything. Even Ascension. Even you.”
3. **Lyra:** “Last slot's labelled in purple ink. “Core Sovereign. Do not touch until you're ready to be interesting.” I hate how well he knows me. He's been dead three centuries.”
4. **Echo-7:** “Allegedly. New rule for the manual: Gems do not reset. Spend them like it matters.”

**Storyboard:** **Panel 1** — Lyra catches a Surge Orb two-handed, gently, the way you'd catch a moth. Sparks and a Gem burst out. **Panel 2** — The Vault door rotates open. Nine Relic slots in a spiral, two glowing, seven in silhouette. **Panel 3** — Insert: the last slot's label in purple ink, and beside it a handprint in the dust that is not Lyra's. **Panel 4** — Echo-7 writes in his manual. Lyra holds the Gem up to the light; it throws a small rainbow across the Relic shelf. **Unlock card:** Relic shelf — *9 permanent Relics. Gems don't reset.*
**Hook (d):** *One Relic slot is already warm. Three hundred years recently.*
*Spec note — backstory drip #4 — the Vault and its Relics were left ready, waiting (Vault opens; one slot warm).*


### Chapter 7: Lime Light in the Vent (`ch_2_prism`)

**Trigger:** Own 3 Prism Turbines or earn 10K Sparks. **Unlocks:** Flux Loom, Reactor Cores #4–5, Automation Research branch.
**Mission:** Own 3 Prism Turbines.
**Mission reward:** 20 min of CPS + 7 Gems + 15m Overclock.

**Story cause:** The lime hatch opens and Vex's note warns them, so Flux Looms, Core shells #4–5, and Automation Research (Echo-7's branch) unlock.

1. **Echo-7:** “Prism Turbines online. One question. We are underground, under an ash sky. Why are the crystals glowing lime?”
2. **Lyra:** “Raw aether under pressure, near as I can tell. There's a note inside the hatch. “Do not lick the lime glow. — V.” Second line, fresher ink: “Seriously. It hums back.””
3. **Echo-7:** “Who writes that unless somebody already tried? Also: Automation Research is open. The Spire can keep working while you are away, starting with a five-minute Offline Timer.”
4. **Lyra:** “Flux Loom blueprints, new Core shells, machines that work while I nap. And a note that knew exactly what I'd do. Moving on.”

**Storyboard:** **Panel 1** — A Prism Turbine spinning, crystals lime against the indigo dark. Echo-7 tilts his whole body at the colour. **Panel 2** — Insert: the sticky note, readable, the second line in fresher ink. Echo-7 has produced a tiny sign that says no, and holds it between Lyra and the crystals. **Panel 3** — Blueprint panel: an Automation folder, an hourglass filling from five minutes toward an hour, the Flux Loom unrolling behind. **Panel 4** — Lyra and Echo-7 listening, heads tilted the same way. The turbine hum has a tune in it, and the tune is almost familiar. **Unlock card:** Flux Loom, Cores #4–5, Automation Research.
**Hook (b):** *The turbine hum is a tune — and something, somewhere, is almost tuning it in.*


### Chapter 8: Do Not Lick (`ch_8_do_not_lick`)

**Trigger:** Own 10 Prism Turbines or earn 25K Sparks. **Unlocks:** Offline Timer banner in the Research tab; Automation branch spotlight.
**Mission:** Own 10 Prism Turbines.
**Mission reward:** 20 min of CPS + 8 Gems.

**Story cause:** Echo-7 formalizes the night watch, so the Offline Timer exists — the crew keeps the Spire warm while the player is away.

1. **Echo-7:** “Ten Prism Turbines. Lime glow at four hundred percent of safe. And I have counted eleven sticky notes, all in the same hand, all saying some version of do not lick.”
2. **Lyra:** “Eleven notes. Nobody writes eleven unless somebody licked it eleven times. He's either warning us or confessing.”
3. **Echo-7:** “The Offline Timer, meanwhile, is formalised: the crew keeps the Spire earning while you are away, five minutes now, up to a full hour. Then we rest. Even machines get a bedtime.”
4. **Lyra:** “Good. Because the Flux Loom blueprint just started glowing, and I want to be awake for whatever it tunes into.”

**Storyboard:** **Panel 1** — The vent room: lime crystals, sticky notes on every surface, one on the desk cactus's helmet. **Panel 2** — Lyra counting notes on her fingers. Echo-7 turns around; there is a twelfth note stuck to his back. **Panel 3** — Blueprint panel: the Offline Timer hourglass, small sleeping machines tucked under a blanket of Sparks. **Panel 4** — The Flux Loom blueprint glowing at the frame's edge. Through the vent, turbine notes drift in time with the reactor's cycle. **Unlock card:** Offline Timer — *The crew keeps it warm, then rests.*
**Hook (a):** *The twelfth note is in fresher ink than the others. It says: “She's going to lick it, isn't she.”*
*Spec note — backstory drip Seed — Vex is more recent than three hundred years (fresher ink).*


### Chapter 9: Voices in the Copper (`ch_3_loom`)

**Trigger:** Own 1 Flux Loom or earn 75K Sparks. **Unlocks:** Chrono Dynamo, Drone Expeditions, Catalyst Research branch.
**Mission:** Build 1 Flux Loom.
**Mission reward:** 30 min of CPS + 10 Gems + 15m Overclock.

**Story cause:** The Flux Loom tunes into Vex's cassette, so Chrono Dynamos, Drone Expeditions (his drawn routes), and Catalyst Research unlock.

1. **Lyra:** “Echo. The Flux Loom just tuned into an old intercom channel. Somebody left a recording in the copper.”
2. **Vex (Tape #01):** “—testing. Hello, future trespasser. Sorry. Archivist Vex, Chief Archivist, and if the ash is still on the sky then I owe you an apology and an explanation, in that order. Eventually.”
3. **Echo-7:** “The cassette carries blueprints for all twenty Reactor Cores. Catalyst Research and Drone Expeditions are open — his routes, drawn by hand. The last blueprint is redacted. Title only: Celestial Crown.”
4. **Vex (Tape #01):** “Build them in order, engineer. They are not shells, they are keys. And whatever knocks from inside the last one — don't answer until it learns manners.”

**Storyboard:** **Panel 1** — The Flux Loom weaving threads of light; one thread snags, and a cassette icon slides into frame. Lyra and Echo-7 lean toward the speaker. **Panel 2** — The cassette fills the panel, its purple waveform speaking. Behind it, faint, the twenty-shell spiral. **Panel 3** — A blueprint unrolls: twenty Core silhouettes, the last blacked out but for two words. A Catalyst folder and an expedition map pin the corners. **Panel 4** — The waveform small again, almost a whisper. In the dark beside it, a Chrono Dynamo silhouette ticks once. A timing lamp by the speaker pulses in time with the tape hiss, fed from the reactor hall. **Unlock card:** Catalyst folder, expedition drone, Chrono Dynamo.
**Hook (b):** *Vex apologized before he introduced himself.*
*Spec note — backstory drip #5 — Vex recorded guidance and apologized in advance (Flux Loom tunes in the cassette).*


## ACT II — SCALING THE SPIRE & THE VALLEY ANSWERS


### Chapter 10: Postcards From Nowhere (`ch_10_postcards`)

**Trigger:** Complete 3 Drone Expeditions or earn 200K Sparks. **Unlocks:** Expedition log in the Ops tab; Valley Scout Run route map. Valley Board (3 rotating daily jobs, pick any 2) opens in the Ops tab.
**Mission:** Complete 3 Drone Expeditions.
**Mission reward:** 30 min of CPS + 10 Gems.

**Story cause:** Expedition drones return with postcards, so the Expedition log and Valley Board exist — the valley is answering.

1. **Echo-7:** “Expedition drones returning. Three routes complete, and — Boss, one brought back a postcard. Drones do not carry postcards. I checked the manual. Twice.”
2. **Lyra:** ““Greetings from the Canyon Mine. The rocks hum. Send a bigger drone.” No signature. Just a drawing of a tower with a grumpy face. The postmark's smudged, before you ask.”
3. **Echo-7:** “The route map has unsealed: six routes, three minutes to sixteen hours. The Valley Board is open, too — daily jobs, pick any two. Somebody planned our whole sky.”
