
# get latest here: https://docs.google.com/presentation/d/1SN0quesu7F6EFkFNrn4G97AoUU_rhAo0Q65-qJgfKSs/edit (last synced 2026-12-06, deck modified 2026-12-03 23:59 UTC)
# when he changes this presentation - update this file. 


# Requirements — Sonia's Expeditions

Source: Google Slides "Sonia's Expedition - Game Design: Whole Guide" (owner: Daniel Prikhodko; read 2026-11-11), which supersedes `Game Design - The Whole Guide.pdf` in this folder. The PDF is an older snapshot without the Game Basics, Characters or Corruptions sections.

Conventions: **MUST** = stated in the design. **TBD** = the design explicitly defers it ("later"). **ASSUMPTION** = not in the design; a placeholder chosen so work can proceed. IDs are stable so code and issues can reference them.

Target: Godot 4.x, GDScript, multiplayer (see `scripts/round_manager.gd`, `scripts/map_picker.gd`).

---

## 1. Overview

- **R-1.1** The game is called **Sonia's Expeditions** (the repo name `game-godot-dandy` is not the game title).
- **R-1.2** Multiplayer co-op survival game: players ride an elevator to a themed floor, complete tasks, then must return to the elevator before time runs out or die.
- **R-1.3** The loading screen shows the logo with the "i" in "Sonia" drawn as Sonia's head, sideways.
- **R-1.4** Currency is **Sonium**, earned in runs and spent in lobby shops.

## 2. Lobby

- **R-2.1** On first launch the player sees a screen offering **two starting characters** (designs TBD).
- **R-2.2** The lobby contains: a spawn/starting area, a hallway with **four elevators** and two doors, and three shops:
  - **Shop 1** — character shop (shopkeeper: Sonia)
  - **Shop 2** — character skin shop (shopkeeper: Serrani)
  - **Shop 3** — player card shop
- **R-2.3** Entering an elevator starts a short countdown (duration TBD, ASSUMPTION 5 s).
- **R-2.4** Each elevator is a separate group/match; players inside the same elevator play the same run together.

## 3. Run flow (round loop)

States, in order:

1. **R-3.1 Countdown** — after entering the elevator (R-2.3).
2. **R-3.2 Selection** — UI to pick **character, skin, and utilities**. Ends when all players are ready **or** a timer expires (duration TBD, ASSUMPTION 30 s).
3. **R-3.3 Pre-floor elevator** — all players are placed in one elevator for about **15 seconds**.
4. **R-3.4 Floor** — doors open onto a **random map chosen by RNG** (section 4). Players complete the floor's tasks (section 5).
5. **R-3.5 Panic mode** — starts as soon as the floor's tasks are complete.
6. **R-3.6 Return** — everyone has **90 seconds** to run back to the elevator they originally came from. **Anyone not in the elevator when time ends dies.**
7. **R-3.7 Repeat** — the loop repeats after everyone is in the elevator; floor number increases each time.

- **R-3.8** Floor number drives map eligibility (R-4.2) and Corruption spawns (R-6.3).
- **R-3.9** Open: what happens when all players die, when a run ends, and what the results screen shows are not specified.

## 4. Maps (floors)

- **R-4.1** About **24 floors**. Categories:
  - 15 regular floors (themed rooms)
  - **4 character floors** (CH1–CH4) — "the most important to the game"
  - **3 shop-character challenge floors** (CL1–CL3) — challenges with a reward for beating them (reward TBD)
  - **2 lore floors** (LR1–LR2) — explain what happened in this place
- **R-4.2** Each map has a **minimum floor** at which it can appear and a **rarity** (percentage odds).
- **R-4.3** Rarity values are the odds **at or after floor 30**. Before floor 30 the odds are "higher for certain maps" (exact pre-30 odds TBD; the current code uses the floor-30 odds at every floor).
- **R-4.4** Map table (order follows the design). The code in `scripts/map_picker.gd` implements this table.

| Map | Min floor | Rarity |
|---|---|---|
| Library | 0 | 8% |
| Laboratory | 0 | 4% |
| Train Station | 0 | 6% |
| Kitchen | 0 | 10% |
| Warehouse | 5 | 5% |
| Aquarium | 0 | 2% |
| Diner | 0 | 5% |
| Museum | 0 | 3% |
| Art Gallery | 0 | 5% |
| Rainbow Room | 5 | 10% |
| School | 0 | 7% |
| Factory | 10 | 4% |
| Gardens | 5 | 5% |
| Playhouse | 0 | 4% |
| Gift Shop | 0 | 2% |
| CH1 Floor | 15 | 3% |
| CH2 Floor | 15 | 4% |
| CH3 Floor | 15 | 4% |
| CH4 Floor | 15 | 6% |
| CL1 Floor | 20 | 0.5% |
| CL2 Floor | 20 | 0.75% |
| CL3 Floor | 20 | 0.75% |
| LR1 Floor | 25 | 0.5% |
| LR2 Floor | 30 | 0.5% |

- **R-4.5** The rarities sum to 100%. When some maps are ineligible (below their min floor), selection must renormalize over the eligible maps.
- **R-4.6** The deck does not say which map is which category beyond the CH/CL/LR prefixes, nor whether a map can repeat on consecutive floors. TBD.

## 5. Tasks and completion

- **R-5.1** A floor is completed by finishing its task(s). **Most floors have one task: fix the machines** on the floor.
- **R-5.2** Other floors have other tasks, for example **open every storage container**, or **everyone is spotted by all the Corruptions**.
- **R-5.3** Machine types: **regular, hard, treadmill, clicker, search** (the deck says "they are sorted"; meaning unclear, TBD).
- **R-5.4** Machines, Corruptions and storage containers **spawn on every floor even when they are not the required task**.
- **R-5.5** Storage containers are **hidden** around the map.
- **R-5.6** A progress **bar at the top of the screen** fills slightly each time a task is completed, and is **shared by every player in the run**.
- **R-5.7** When the tasks are complete, panic mode starts (R-3.5) and the 90-second return begins (R-3.6).
- **R-5.8** Number of machines/containers per floor and how many complete a task: TBD (the code uses a placeholder of 3 tasks).

## 6. Characters and Corruptions

Three antagonists, all labeled "Fatal", appear in the design. All can **kill a character instantly**.

- **R-6.1 Sonia** — shopkeeper of the character shop and the most important character.
  - Appearance: syringe head, human body, a suit with blue/green gradient stripes, blue/green gradient gloves.
  - Story: the **Incident** is all her fault. Overwhelmed by insanity, she haunts the floors and tries to catch the others. In the shop she pretends to be nice, then turns insane.
  - Behavior: **targets the healthiest player** in the run.
- **R-6.2 Serrani** — shopkeeper of the character skin shop.
  - Story: worked with Sonia during the Incident; when Sonia went insane he ran and never turned back, and is overwhelmed by guilt.
  - Behavior: hunts the others and **runs toward any noise he hears**.
- **R-6.3 Surrena** — side/main character.
  - Story: worked with Serrani and Sonia; searched for Serrani and was caught by Sonia.
  - Behavior: **hides inside the walls** and jumps out to kill players who are **alone** and off guard.
- **R-6.4** Corruptions spawn on the map **depending on the floor and the number of players** in the run (formula TBD).
- **R-6.5** "Spotted by a Corruption" is a tracked event (gives Sonium, R-7.2, and can be a task, R-5.2). The detection rule (line of sight, range) is TBD.
- **R-6.6** The deck's "Corruptions" section is **empty** ("a guide on the corruptions, after characters are shown"). Specific Corruption types are TBD.
- **R-6.7** The two starting characters, character designs, and which characters the shop sells are TBD. Note that Sonia's shop sells characters, but the deck doesn't say whether Sonia/Serrani/Surrena are themselves playable (they are described as enemies).

## 7. Economy (Sonium)

- **R-7.1** Sonium is the game's currency.
- **R-7.2** Earning:
  - Each **machine** gives about **10 Sonium**. The reward is **reduced if another player did part of the machine**.
  - Being **spotted by any Corruption** gives **1–2 Sonium**.
  - **Opening a storage container** gives about **5 Sonium** to the player who opened it.
- **R-7.3** Spending: **characters** (Shop 1), **skins** (Shop 2) and **player card decorations** (Shop 3).
- **R-7.4** Prices, split rules for shared machines, and whether Sonium is awarded on death are TBD.
- **R-7.5** Rewards must be granted by the server only, never by a client.

## 8. UI

- **R-8.1** Starting screen with two character choices (R-2.1).
- **R-8.2** Selection screens: **character**, **skin**, **utility** (utilities TBD).
- **R-8.3** In-run HUD: shared task progress bar at the top (R-5.6) and the return timer (R-3.6).
- **R-8.4** Loading screen with the logo (R-1.3).
- **R-8.5** Player cards exist (R-2.2) but what a card shows and where it is displayed are TBD.

## 9. Technical notes (from engineering, not the design deck)

- Server-authoritative: task progress, Sonium, deaths and map choice are decided on the server.
- Round loop is an autoload state machine (`scripts/round_manager.gd`); map selection is `scripts/map_picker.gd`.
- Persistence needed for Sonium balance, owned characters/skins/decorations and the selected loadout.

## 10. Open questions for the designer

1. Playable characters: what are the two starting characters, and what does Shop 1 sell?
2. What are "utilities", and how are they used or earned?
3. Corruptions section: which types exist, and how do they differ from the three Fatal characters?
4. Pre-floor-30 map odds: which maps are boosted, and by how much?
5. What do the shop-character challenge floors (CL1–CL3) reward?
6. What happens when all players die or the run ends? Is there a results screen?
7. How many players per elevator/run (min/max)?
8. What is the meaning of "machine types … are sorted"?
9. How many machines/containers per floor, and how are Corruption counts scaled by player count?
10. Does the Sonium reward for a shared machine split proportionally?

---

## 11. Implementation status and design decisions (single-player build)

Decisions made where the deck was silent. Change any of these by editing `scripts/game_data.gd` or `scripts/round_manager.gd`.

**Implemented and tested headless (Godot 4.7.2)**
- R-2: lobby with 4 elevators and 3 shops; title screen with the two-starter choice on first launch (R-2.1); the logo's "i" is a sideways head (R-1.3).
- R-3: full round loop (countdown, selection, 15 s elevator, floor, panic, 90 s return, death if not back, next floor).
- R-4: all 24 maps with min-floor gating and weighted odds; each has its own palette, prop layout and task type (procedural placeholder geometry).
- R-5: three task types, **machines**, **containers** (hidden, hold E) and **spotted** (be seen by every Corruption). All five machine kinds exist (regular, hard, treadmill, clicker, search). Machines and containers spawn on every floor and pay Sonium even when not the task.
- R-6: Sonia, Serrani and Surrena behave as described; they kill instantly. Spotting = line of sight within 14 m.
- R-7: Sonium for machines (10), containers (5) and being spotted (1-2); shops spend it; ownership and loadout are saved.
- R-8: selection screen, shop windows, HUD, shared task progress readout.

**Placeholders chosen (not in the deck)**
- Starting characters: Recruit (balanced) and Scout (+15% speed). Shop also sells Engineer (100, fixes 30% faster) and Ghost (250, half the noise). The unchosen starter costs 60.
- Utilities (all free): Sprint Boots, Lantern, Earplugs. Skins and card decorations are cosmetic with invented prices.
- Timers: 5 s elevator countdown, 30 s selection, 5 s results.
- Task counts: machines 3 (+1 per 8 floors, max 6); containers 5; Corruptions 1 (+1 per 6 floors, max 4; spotted floors at least 2; challenge floors +1). Sonia only appears from floor 8.
- Challenge floors (CL1-CL3) give +100 Sonium on completion. Lore floors (LR1-LR2) show a short invented note.
- Pre-floor-30 odds: the floor-30 table is used at every floor (deck says some maps are higher earlier; not specified which).
- Corruption AI is simple direct steering (no navmesh); props are kept sparse so they rarely get stuck.

**Not done**
- **Multiplayer.** Every system is server-authoritative in design but currently runs single-player. It needs decisions (host vs dedicated server, player count, lobby/elevator grouping) and is the largest remaining task. "Healthiest player" targeting for Sonia, shared Sonium split on machines and the shared progress bar across players all depend on it.
- Real art, models, animation, sound and music; hand-built maps to replace the procedural ones.
- Per-map task mixes and Corruption rosters beyond the rules above (the deck's Corruptions section is empty).

---

## 12. Deck update: character art and the "Stalk" enemy class (2026-11-11)

The deck now includes drawings. The in-game models follow them (`scripts/character_model.gd`):
- **Common body (Fatal three):** black suit, two white chest stripes, white belt, grey legs, black arms with a white stripe and blue gradient-cuffed gloves.
- **Sonia:** wide white head, syringe needle on one side, seven rainbow tabs on top, two big ringed eyes, small black mouth.
- **Serrani:** TV head with a black-to-white frame and blue rim, black screen, two antennas, wide smile.
- **Surrena:** spiky flame head (red at the top, yellow at the bottom), big eyes, wide black mouth.
- **Rencha:** wrench head (ring on one end, open jaw on the other), dark-grey torso, light-blue trousers, one arm raised.
- **Machines** are black cabinets with three lights on top (red broken, green fixed); **storage containers** are grey chests with a yellow lock ring. Faces are painted into textures at runtime, so no art files are needed; swap in real art later.

**New requirements from the updated deck**
- **R-6.8 Stalk class.** A second kind of Corruption that does *not* kill instantly:
  - **Rencha** (implemented): mutated from fear of failure; stalks the halls. Once it has seen you, you are slowed for the whole floor (placeholder: 0.8x speed). In-game it follows at about 5-7 m and never attacks. Appears from floor 4.
  - **Cybot 1.2.7** (not implemented, deck art is only a placeholder): a cyborg who was Rencha's friend and was forgotten. It can **break machines**, which spill their Sonium and make filling them harder.
- Surrena's text now says she "lies inside the walls" and jumps out on characters who are alone. This matches the existing implementation.

---

## 13. Deck update 2026-11-15: rename, six new Corruptions, health, minigames, spawning, research

Source: the deck re-read on 2026-11-15 (25 slides, modified 2026-11-15 18:12 UTC). Everything below is implemented in the single-player build unless marked otherwise.

- **R-13.1 Rename.** The game and its shopkeeper are now **Sonia** ("Sonia's Expeditions"), not "Soria". The "i" in Sonia is still her head sideways on the loading screen. All code, UI text and docs were renamed (`soria` -> `sonia`).
- **R-13.2 Characters (all "Corrupted": covered in Sonium, red glowing eyes).** Drawn as the deck art (`scripts/character_model.gd`):
  - Fatal: **Sonia**, **Serrani**, **Surrena** (kill instantly).
  - Stalk: **Rencha**, **Cybot 1.2.7** (top hat, breaks machines, emits lots of light), **Ivina** (leaf head, plants, poison), **Bolten** (lightning head, very fast, lights up dark areas).
  - Friendler: **Dreina** (water-drop head; "lesser important").
- **R-13.3 Corruption stats.** Each has speed, detection radius (sight), hearing radius and damage. **Fatal = instant kill, Stalk = 2 damage, others = 1 damage.** Values are in `GameData.CORRUPTIONS` (the deck gives the concept, not the numbers: PLACEHOLDER).
- **R-13.4 Health.** Damage implies health. PLACEHOLDER: **6 HP**, 1.2 s invulnerability after a hit, +2 HP when you reach the elevator, healing items (medkits) on every floor. HP and status are shown bottom-left.
- **R-13.5 Eyes.** Red, glowing; each Corruption carries a red light so it shows in poor lighting. Cybot and Bolten carry a big bright light.
- **R-13.6 Behaviours.**
  - **Sonia** hunts the healthiest player (solo: you), instant kill. **Serrani** runs to noise. **Surrena** lies in a wall and pops out on a lone player.
  - **Rencha**: stalks at a distance; once she has seen you, you are slowed for the floor and she chases for 20 s (2 damage).
  - **Cybot**: follows Rencha, breaks machines (they leak Sonium slowly; progress drains), chases when he sees you.
  - **Ivina**: hangs on the ceiling, drops on you when you walk under her, grows poison plants (poison + slow).
  - **Bolten**: dashes at you at 8 m/s (you sprint at 9), recoils after a hit.
  - **Dreina**: drops Sonium puddles (slow + dim screen); some contain a hard chunk that sticks to you (12 s) and makes her chase 1.5x faster.
- **R-13.7 Minigames.** **Surrena's grab**: alternate A and D 18 times in 4 s or die; success stuns her and gives 2 s of safety. **Ivina's thorns**: click all 3 red points in 5 s or take 2 damage and get poisoned. Counts/timings are PLACEHOLDERS (`scripts/minigame.gd`).
- **R-13.8 Surrena warning.** A purple **ichor puddle on the wall** marks where Surrena lies.
- **R-13.9 Interactions.**
  - Cybot and Rencha follow each other; Cybot breaking a machine within 7 m of Rencha gives her a speed boost (8 s).
  - Surrena turns aggressive if Sonia is within 14 m: she pops out and stuns Sonia for 4 s.
  - Serrani and Cybot hold **staring contests** (about 30 s, every ~2 min) while you are far away; if you interrupt (come within 6 m or make noise) both get a 15 s speed boost; if not, you get a quiet half minute.
  - Sonia poisons some healing items when she is on the floor: they make you ill (slowed 15 s) instead of healing.
- **R-13.10 Spawning (deck table).** Sonia/Serrani/Surrena from **floor 20** at 1% each; Rencha/Cybot/Ivina/Bolten from **floor 10** at 1.5% each; the table's many "WIP" rows are unfinished Corruptions. PLACEHOLDER: only **Dreina** (floor 0, 4.55%) fills the always-available slot, so **floors 1-9 spawn only Dreina**. Weights renormalise over eligible kinds (`GameData.pick_corruption`). The deck says earlier-floor odds are higher "for certain Corruptions" but not which: TBD. For testing, PageUp/PageDown in the lobby set the starting floor (+/-5).
- **R-13.11 Research.** Each Corruption has four tasks (found x10, follow within 5 m for 30 s straight, a specific task, chased for N s); finish them and **Claim** the reward in the lobby (press **R**). Progress and claims are saved.
  - Rewards: Rencha = immunity to her slowness (**5 jars**), Ivina = poison immunity (**10 jars**), Bolten = +8% speed; Cybot = a utility (machines leak 50% slower); Sonia/Serrani/Surrena/Dreina = a title and a guide. All claimed = **Master Researcher**.
  - PLACEHOLDERS: **1 jar = 10 Sonium** (the deck says "explained later"); tasks 3 of Serrani, Surrena, Cybot, Ivina, Bolten, Dreina are invented; Sonia's "chosen over another person in a chase" counts when she first hunts you solo (needs multiplayer).
  - TBD: "buy any items at the start of the game" for the full-research title (only the title is implemented), perks and guides ("explained later").
- **R-13.12 Open questions added.** How much health do players have? What do jars of Sonium look like and where do they come from? What do the WIP Corruptions look like? Which Corruptions are boosted before floor 20/30? What do research utilities, perks and guides do?


---

## 14. Deck update 2 (2026-11-15, 31 slides): max health 3, detection time, Shovelina, Lim & Lem, Minchei

Source: deck modified 2026-11-15 22:28 UTC. Supersedes the matching items in section 13.

- **R-14.1 Health is 3** ("a max of three health during the entire session of a run"); it no longer refills at the elevator. Medkits heal **1**. Some Corruptions change how damage is dealt.
- **R-14.2 Detection time** is a new stat: how long a Corruption keeps chasing after you are hidden from its view (`detect_time` in `GameData.CORRUPTIONS`; values are PLACEHOLDERS).
- **R-14.3 Three new Friendlers** (drawn from the deck art; Corrupted look added):
  - **Shovelina**: digs under the ground (shown as a dirt mound), follows noise and nearby players, pops up and grabs your legs. Shake-free minigame (A/D, 12 presses) like Surrena, but failure costs 1 damage, not death. Her research makes research quests finish at **triple pace**.
  - **Lim & Lem**: two fused siblings (lemon and lime heads). They sit in one spot and attack anyone who comes within about 3 m (leash 7 m), then go back. Damage 1.
  - **Minchei**: blind mitten who roams, feels for noise and anything close. Grab minigame: mash A/D **and** press SPACE when the needle is in the green (2 hits in 7 s). Success: she gets mad (faster chase). Failure: 1 damage and she drags you next to another Corruption (a Fatal if present).
- **R-14.4 Spawning.** Dreina, Shovelina, Lim & Lem, Minchei: floor 5+, 2.5% each. The table's WIP rows keep their share; PLACEHOLDER: a WIP roll spawns one of the four finished Friendlers. Rows with "Can Always Spawn" are WIP, so **floors 1-4 spawn only Dreina** (the only Friendler available before floor 5), floors 5-9 spawn the four Friendlers, floor 10+ adds Stalks, floor 20+ Fatals.
- **R-14.5 Corruptions per floor.** "The first couple floors have two Corruptions, then more": 2 on floors 1-2, then 3 rising to 6 (every 5 floors). PLACEHOLDER numbers.
- **R-14.6 Research** for the three new kinds uses the same four-task shape (found x10, follow 30 s, a specific task, chased 30 s). Task 3 (shake free x3 / escape Lim & Lem's space x3 / escape Minchei x3) is invented. Dreina's WIP-era rows are gone; the table now names Dreina, Shovelina, Lim & Lem and Minchei.
- **R-14.7 Open questions.** What happens to damage "changed" by some Corruptions? What do the three "???" Friendlers look like? What do Lim & Lem's and Minchei's research rewards give (placeholders: titles)? Multiplayer behaviours (Minchei "to the other Corruptions", Sonia's target) still need multiplayer.


---

## 15. Deck update 3 (2026-11-15, 34 slides): bug list and Littay

- **Bug fixes done:** the elevator cabin is now 8 m x 8 m so 10 players fit; the floor's elevator is a real alcove (8 x 6 m) and walking into it during the return phase ends the floor at once (no more waiting out the timer); lobby shops open with F or E near each of the three shops; only one of each Corruption spawns per floor (so floors 1-4 have a single Corruption, Dreina, and the "spot them" task shrinks to match); every Corruption now has its painted model exported as a file under `assets/characters/` (`tools/export_models.gd` regenerates them; the in-game models are still drawn from the same code).
- **Not built yet:** **Littay** (new Friendler: nightlight, lights dark areas, drags you to the darkest part of the map and leaves you in an ichor tank; escape by a hard minigame or another player pulling you out) and Bolten's "can catch up and attack" text. Needs multiplayer for the rescue.

---

## 16. Deck update 4 (2026-11-15, 36 slides): character shop, Littay, rarity scaling, bug list

- **R-16.1 Character shop.** Sonia, Serrani and Surrena are admin-only (never sold); every other character is bought with Sonium, about **500 (worst) to 4000 (best)**, with stats shown as **1-5 stars** in the shop and the selection menu. Implemented with the placeholder roster (Recruit 500, Scout 500, Engineer 1500, Ghost 4000; stars Speed/Fixing/Stealth). Daniel has not listed the real characters yet.
- **R-16.2 Littay** (Friendler, floor 10+, 2.5%, replaces a WIP row): nightlight with a spiky sun head, lights dark areas, roams. Catching you drags you to the **darkest depths of the map** (far end from the elevator) into an **ichor tank**; escape by a **difficult minigame** (24 A/D presses plus 3 SPACE timing hits in 9 s; failure costs 1 HP and retries) or **another player pulling you out** (needs multiplayer, not built). Research task 3: climb out twice (placeholder); reward is a title (placeholder).
- **R-16.3 Spawn odds scale with floor.** Higher floors boost the rare Corruptions and thin the common ones, "eventually having Fatals spawning almost always" (stalks x1.07 per floor from 10, fatals a further x1.12 per floor from 20; about 35% Fatal at floor 40, over 90% by floor 70). PLACEHOLDER curve.
- **R-16.4 Corrupted look.** Models are now mutated, not just normal figures with goo: bodies are swallowed by black Sonium, with spikes on shoulders/back/hips, goo blotches, and red glowing eyes. Still blocky placeholders, not the deck's art.
- **R-16.5 Minchei drag fix.** She now drops you in front of the target (in front of Surrena's wall hole), inside the playable bounds, instead of at its position (fixes falling out of the map, seen on floor 51).
- **R-16.6 Not done.** "Maps need to look way better": the 24 maps are still plain themed boxes and need real art. Multiplayer rescue from Littay's tank.


## 17. Floors must be done in sequence (hash chain)

- **R-17.1** (Stas, 2026-11-15, after the game crashed on floor 1000): a run must go floor by floor. Every run starts at floor 1; reaching a floor appends a block to a **hash chain** (SHA-256 over the previous hash, floor, map, run id and time; `scripts/floor_chain.gd`). Floor N starts only if the chain holds exactly floors 1..N-1 with valid links, otherwise the run is cancelled and the error is logged. The best floor in the save carries a seal hash, so hand-editing it resets it to 0. The PageUp/PageDown "start floor" debug keys were removed.
- **R-17.2** The check runs on the client, so it stops accidents and casual edits only. With multiplayer, the server must re-verify the same chain.
- **R-17.3** The spawn-odds exponent is capped (floor 150) so absurd floors cannot overflow to infinity; the cause of the floor-1000 crash is unconfirmed (no log yet), so after the next crash commit `logs/<pc>/_log_errors.txt`.

## 18. Deck update 5 (deck re-read 2026-11-19, 39 slides)
- Playable characters are the story characters. Each has five stars (1-5): Timing Size, Movement Speed, Stamina, Stealth, Machine Speed. Deck gives Sonia, Bolten, Littay, Shovelina, Lim & Lem, Dreina; the others are PLACEHOLDER stars. Prices 600-2600 in the shop (placeholder).
- Stars drive gameplay (`GameData.speed_mult/fix_mult/quiet_mult/sprint_seconds/timing_zone_px`): walk/sprint speed, machine fix speed, noise radius, sprint stamina (drains while sprinting, refills 0.6x while not; shown in the HUD), and green-zone width in the timing minigame.
- Free starters (pick one on first play): Ghouliean or Dreina (placeholder). Old saves are migrated: removed character ids are dropped and the starter pick is shown again.
- Admin unlock: Sonia, Serrani and Surrena are never sold; they are selectable when `RoundManager.is_admin` (launch with `--admin`, env `SONIA_ADMIN=1`, or an `admin.txt` file in the project folder, which is gitignored).
- New Friendler Ghouliean: harmless (damage 0), flees from anyone within about 9 m, appears from floor 5 (replaces a WIP row), has Corrupted art and placeholder research tasks.
- The lobby mirror shows the selected character's body and head.
- NOT implemented: lore relationships as targeting (e.g. Sonia hitting certain friends harder), multiplayer, better map art.

## 19. Deck update 6 (deck re-read 2026-12-06, 47 slides, modified 2026-12-03)
- New Friendler **Pretcha** (a cat, the cast's painter; the spawn table calls her "Scretcha", a typo). Her clawing opens Sonium leaks in the walls: stand within 2.5 m of a leak for 3 s to patch it; if any leak stays open 60 s the floor floods and everyone is mutated (run over). Timings are PLACEHOLDERS. She fills the last floor-5 WIP row.
- New class **Fletterings** ("the most public characters"): Glowley (star, Littay's brother), Geordie (crystal bunny, slow, ambushes at corners), Clettai (cloud, flies above), Glessa (beaker, smashed by Sonia and Ivina; lore only, not a spawn). Four more are "???" in the deck. The deck's spawn table does not list them, so they spawn from floor 15 as PLACEHOLDERS that roam, listen and chase like Minchei. Their special abilities are NOT built (Glowley's light bulbs / darkening, Geordie's corner ambush, Clettai flying and grabbing loose things). Their stats and research tasks are placeholders. Corrupted art and head PNGs added.
- Playing Shovelina makes research quests finish about 3x faster (deck: "with her, research quests finish at around triple the pace"); the Shovelina research reward still gives it too.
- The deck now spells Shovelina "Chovelina" on her own slide and Ghouliean's; the stats slide still says Shovelina, so the code keeps Shovelina.
- Lore only (no code): Ivina's limbs were mutated, but the ones she gave Minchei stayed unbroken; Chovelina gifted Ghouliean his uniform; Lim & Lem are friends with Ghouliean.
- Bugs slides unchanged (models, Minchei drag fix, better maps). Maps are still plain boxes.
