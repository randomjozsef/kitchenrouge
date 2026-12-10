# Kitchen Crawl — Full README and Version History

A kitchen-themed dungeon crawler for solo players and two-player online co-op. Choose a courier, battle through dangerous kitchens, collect recipes that change your attacks, and defeat four campaign major bosses across 12 floors, with two additional optional endgame bosses.

Current browser version: 0.18.2. This is a playable prototype; balancing and browser/device playtesting are still in progress.


## Reading this complete README

This document retains the complete existing gameplay documentation and release notes, adds the corrected v0.18.2 HUD release, and includes hosting instructions and the separate mobile/Unity release history. Nothing in the historical notes implies that an old limitation, economy rule, unlock requirement or networking protocol is still current.

The latest applicable release notes take precedence over earlier descriptions. In particular:

* v0.16.0 introduced successive floor-3, floor-6, floor-9 and floor-12 campaign endings; a fresh profile does not immediately start a full twelve-floor campaign.
* v0.7.0 expanded the roster to eight couriers; v0.16.0 defines their current unlock challenges.
* v0.9.0 expanded completion marks to six per courier, and v0.12.0 added cosmetic mastery.
* v0.18.1 removed repeat recipe collection across the shared run. Older stacking descriptions below are historical.
* v0.18.2 replaces the permanent sidebar/resource-card HUD with compact hearts, counters, recipe icons and a tappable map. Contextual contract and trade controls remain.
* The corrected browser release is 0.18.2, not 0.20.0. The latter was a mistaken label for this same browser HUD update, not an additional browser feature release.
* Mobile-browser alpha and native Unity alpha releases are separate branches, not successive stable browser releases. No version 1.0 has been declared.

## Version index

All numbered browser releases documented in the retained README:

0.2, 0.3.0, 0.4.0, 0.5.0, 0.5.1, 0.5.2, 0.5.3, 0.5.4, 0.6.0, 0.7.0, 0.8.0, 0.9.0, 0.9.1, 0.10.0, 0.11.0, 0.11.1, 0.12.0, 0.13.0, 0.13.1, 0.13.2, 0.13.3, 0.14.0, 0.15.0, 0.15.1, 0.16.0, 0.17.0, 0.17.1, 0.18.0, 0.18.1 and 0.18.2.

The retained menu/usability notes have no original release number; no missing early version number has been invented. Mobile-browser 0.19.0-alpha.1 and Unity alpha.1 through alpha.6 are documented separately in Appendix B.

## How to play

Explore each floor room by room. Defeat every enemy in a combat room to unlock its doors, collect coins and recipes, and look for the floor boss. After beating that boss, collect your rewards and use the blue hatch to descend.

Recipes improve your run with effects such as stronger shots, extra projectiles, and other attack modifiers. Visit shops and rest rooms, and weigh optional boss deals carefully: some cost maximum lives.

Defeat the final boss on floor 12, then use the END SHIFT hatch to finish the campaign and finish your run. There is no floor 13.

## Random maps, cover, chests, and keys

Each floor uses a fixed 6×6 grid. Random branching layouts occupy about 12–18 rooms, occasionally one more to keep the item room optional, leaving empty spaces. Connected routes, optional loops, and a boss dead end make each floor different. The minimap uses compact room letters.

Standard rooms measure 760×440 world units and remain entirely visible with a fixed camera. Each floor also includes larger 1520×880 combat rooms; the four major-boss arenas are large too. Only larger rooms follow your courier, stopping at room boundaries. In co-op, each browser follows its own player in large rooms; a downed player watches the survivor. Off-screen arrows may point to doors, partners, loot, exits, and attack hazards, but NEVER enemies or bosses. Ground attack warnings remain visible. Standard rooms have no edge arrows.

Standard combat rooms contain 4–6 solid crates; large combat rooms contain 8–12, with proportionally larger crates. Use them to hide from incoming shots, but remember that they also block your shots and movement, including Hop's dash. Enemies collide with cover too. Cover does not protect against warning-marked ground attacks. Boss rooms stay open without crates, keeping their attack patterns readable.

Walk near a chest after clearing its room to open it. It scatters 2–4 coins, which you collect by walking over them. An opened chest stays empty when you revisit the room.

* Floor 1: chests and item-room entrances are free.
* Floor 2 onward: each chest and each locked item-room entrance costs 1 key. Approaching the chest or walking into the entrance spends the key automatically if you have one.
* An unlocked item room stays open; returning does not cost another key.
* From floor 2 onward, a free key pickup waits in the starting room. Collect it by walking over it.
* Ordinary enemies can drop keys. Shops offer one key for 10 coins per floor.
* Keys carry between floors during the run but reset when you start a new run. They are not permanent upgrades.
* In co-op, keys are shared: either player can collect or spend them. Chest coins are shared too.
* Locked item rooms are optional dead ends. Reaching the boss never requires a key, even if you spend your keys on chests.

Minimap legend: Start = starting room, F = fight, T = item room, K = locked item room, S = shop, R = rest, B = boss, C = champion boss. Gold K-marked doorways lead to locked item rooms.

## Controls


| Action                      | Control              |
| --------------------------- | -------------------- |
| Move                        | W, A, S, D           |
| Shoot                       | Arrow keys           |
| Active ability              | E or Space           |
| Touch movement and shooting | On-screen touch pads |
| Touch ability               | Ability button       |
| Pause, settings, and help   | In-game Menu button  |


Rook and Frost have passive abilities only. Hop and Ember have active abilities with cooldowns. Settings include volume, audio, touch-pad visibility, and reduced menu motion.

## Choose your courier

Each courier has a different starting kit. Both co-op players choose independently, and duplicate characters are allowed.


| Courier | Starting lives | Play style                     | Ability                                                                                              |
| ------- | -------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Rook    | 3              | Balanced survival              | Heals one life after defeating a boss                                                                |
| Frost   | 2              | Fast-firing crowd control      | Hits slow enemy movement by 35% for 1.2 seconds                                                      |
| Hop     | 2              | Fast movement and evasive play | Double movement speed and damage immunity for 0.4 seconds; 5-second cooldown                         |
| Ember   | 4              | Heavy damage, slower movement  | Extra damage at 3 lives or fewer; active doubles firing rate for 3 seconds with a 12-second cooldown |


Hop cannot move through walls. Frost slows enemy movement, not enemy projectiles.

## Multiplayer responsiveness — v0.5.3

The guest now predicts movement locally instead of waiting for a full round trip. Input commands carry sequence numbers, frame durations, and a room identifier. The host applies validated commands once and acknowledges them; the guest restores authoritative positions and replays unacknowledged movement. Both paths use the same crate collision and room-boundary code. Health, shooting results, pickups, active abilities and room transitions remain host-authoritative, so their confirmation still depends on latency.

State updates target 30 Hz (previously 15 Hz), subject to the host's frame rate. Most updates carry the current room plus combat state instead of retransmitting the whole floor. Full snapshots are sent on layout changes and approximately once a second to recover missing baselines. Guest input batches target 30 Hz, with changes sent sooner. Commands and prediction queues are bounded. Prediction stops after 500 ms without an authoritative update.

Remote courier/enemy positions use render-only smoothing. Guest projectiles are projected forward visually for up to 80 ms between updates. Neither feature changes host collision or damage decisions. Large position corrections snap instead of drifting across rooms. Client/server output queues have lower backpressure thresholds, reducing accumulation of outdated messages on congested connections.

This reduces avoidable input delay, movement stepping, and repeated layout traffic. It does NOT eliminate Internet latency, packet stalls, slow host devices, or server/resource limits. The host must keep the tab active. Client prediction is not an anti-cheat system, and visual corrections can still occur under poor connections or ability/stat changes.

Update the **whole project**, including lobby.cjs, public/game.js, public/coop.js, and the rebuilt public/index.html, then restart/redeploy and refresh BOTH browsers. Start a new room. Do not mix old/new clients or keep an old server running behind the new client. Boss marks and settings retain their save keys.

Automated tests include immediate movement before host delivery, 160 ms simulated round-trip delay with jitter, acknowledgement replay, cover collision, stale-connection limits, compact-state recovery, command validation/deduplication, and backpressure handling. These use simulated clients, not a live Render deployment. The real HTTP/WebSocket test requires installing ws; browser/mobile and Internet multiplayer QA remain outstanding.

## Damage indicators

Projectile hits show floating damage numbers over enemies and bosses. Taking damage shows −1 above the courier and briefly highlights the affected player's own screen with a red border. Numbers use actual projectile damage, including character and recipe bonuses, capped to the target's remaining health. Ongoing burn ticks do not create separate numbers. Invulnerability prevents both damage and duplicate hurt indicators.

Indicators synchronize to the guest, freeze while paused, and clear on room changes. Reduced motion disables the screen flash and the labels' upward movement, while keeping the numbers visible. Very short effects may be missed under severe network loss, since they travel in regular snapshots.

## Pause menu

Press P or Escape, click Pause, or use Pause menu to pause the run. The pause overlay offers Resume, Settings, How to Play, and Quit to Main Menu. Escape returns from settings/help to the pause menu, then resumes from the pause menu. Quitting requires confirmation and loses this run's coins, keys, and recipes, but keeps earned boss marks.

Movement, attacks, hazards, and ability cooldowns stop while paused. In co-op the pause is team-wide, and either player can request resume. Opening settings during a team pause does not restart combat. If the host resumes, both players return to gameplay. Losing focus also requests a pause.

## Solo expedition

Choose Solo expedition and select your courier. Confirming starts your run immediately. There is no starting HQ, prestige system, token currency, or permanent stat shop. Recipes and other pickups improve only the current run.

## Play with a friend

1. Both players open the same hosted game website.
2. Player 1 selects Host co-op, chooses a courier, and creates a room.
3. Player 1 shares the six-character room code privately.
4. Player 2 selects Join a friend, chooses a courier, and joins using the code.
5. Joining starts a fresh co-op run.

Each player has separate lives. If one player goes down, the survivor can revive them with 1 life by clearing the combat room. If both players go down, the run ends.

Coins, keys, rooms, and pedestal choices are shared. Recipes and upgrades belong only to the courier who collects them. Each browser shows its own courier’s recipe inventory. Either living player can move the team through unlocked doors or the next-floor hatch. Maximum-life deals charge only their collector and must leave that courier at least 2 maximum lives. Damage taken by either player during a boss encounter prevents the flawless blessing.

Keep the host's browser tab active. Disconnects, refreshing the page, or a server restart can end the session; reconnecting to an ongoing run is not supported.

## Major bosses

Regular bosses and champions appear between four fixed campaign milestones.


| Floor | Boss            | What to expect                                            |
| ----- | --------------- | --------------------------------------------------------- |
| 3     | Boiler Heart    | Radial barrages and delayed ground explosions             |
| 6     | Ash Warden      | Targeted stomps and furnace columns                       |
| 9     | The Silent Deep | Slow bullet curtains with gaps and paired warning columns |
| 12    | The Unravelled  | Shifting attack forms and telegraphed teleport landings   |


Major bosses enrage below half health. Outlined or dashed ground markers with countdowns warn of upcoming attacks; solid DANGER zones deal damage. Move out of the warning area before it activates.

## Completion marks and saved progress

Each courier has four permanent boss-mark slots beside their portrait: one for each major boss. A faint mark means incomplete; a filled mark means that courier has defeated the boss. There are 32 marks to collect across the eight couriers.

Marks are recorded when the major boss is defeated, even if the run later ends in defeat. In co-op, each player's browser saves marks for their own courier after receiving the host's clear update. These marks track completion only; they do not currently unlock cosmetics or increase stats.

Progress is saved locally in your browser, not to an online account. Clearing site data, changing browser or device, or switching website addresses does not transfer your saves. If browser storage is blocked, marks last only for the current session.

Permanent stat upgrades and token rewards were removed in v0.5.1. Old upgrade data is ignored and does not affect starting health or damage. It is not deleted from browser storage. Courier completion marks, character selection, and settings keep their existing save keys; no account or cloud save is implemented.

## Brutal difficulty and random bosses

Starting lives are 3 for Rook, 2 for Frost, 2 for Hop, and 4 for Ember. These no longer receive permanent HQ bonuses. Completion marks remain saved; there is no difficulty selector or separate hard-mode mark sheet.

* Combat-room clears and advancing floors no longer heal you.
* Rook heals 1 life after a boss, not after normal combat rooms.
* Cafes restore 1 life on the first visit only.
* Enemy healing-drop chance is 8%, down from 40%.
* Warm snacks cost 12 coins and restore 1 life. Healing recipes restore 1 life rather than several.
* Co-op room-clear revives restore 1 life.
* Enemies have more health, faster movement or dashes, faster shooting, and more frequent champions. Later combat rooms can contain up to 10 enemies rather than being capped at six.

Twelve regular boss families are shuffled between the fixed milestone floors. A campaign draws eight of the twelve without repeats, so not every boss appears every run. Regular bosses never award completion marks. The four campaign milestones and two optional endgame bosses award their existing marks. See v0.10.0 below for the expanded roster.


| New regular boss | Attacks                                                              |
| ---------------- | -------------------------------------------------------------------- |
| Cleaver Crab     | Twin staggered projectile fans and warning-marked ground strikes     |
| Pickle Hydra     | Three-headed spread volleys and alternating radial bursts            |
| Pressure Chef    | Warning-marked pressure columns, targeted circles, and aimed spreads |


The six existing regular bosses have increased health, faster projectiles and attack cycles, and additional warning-marked ground strikes. Champions can also appear among the new random bosses. Boss warnings remain visible before hazards activate.

## Update notes

### Version 0.5.3 — Multiplayer responsiveness

* Added local guest movement prediction and host acknowledgements/reconciliation.
* Added render-only smoothing and bounded projectile projection.
* Targeted 30 Hz state updates and compact current-room snapshots with periodic full recovery snapshots.
* Bounded network queues and validated movement command batches.
* Added simulated-latency and networking regression tests.
* Preserved mixed room sizes, damage indicators, completion marks and settings.

### Version 0.5.2 — Room-aware cameras and damage feedback

* Restored full-room fixed views for standard rooms. Only larger battles and major-boss arenas scroll.
* Mixed standard/large room sizes within each floor while preserving the fixed 6×6 map.
* Removed enemy and boss direction arrows.
* Added projectile damage numbers, lost-life indicators, and a brief local-player damage flash.
* Preserved independent co-op cameras, completion marks, settings, and pause behavior.
* Added room-size transition, hidden-marker, damage expiry, pause, and co-op feedback tests.
* Refresh both browsers after deployment; old/new clients cannot share this room-size protocol.
* Browser/mobile visual and balance testing remain outstanding.

### Version 0.5.1 — Pause, explore, repeat

* Replaced the small pause panel with a consistent pause overlay: Resume, Settings, How to Play, and confirmed Quit to Main Menu.
* Removed the starting HQ, permanent stat upgrades, token rewards, and token HUD. Courier selection starts solo runs immediately.
* Preserved courier boss completion marks and browser preferences; legacy prestige data is ignored.
* Fixed floor grids at 6×6 while keeping random branching room layouts.
* Doubled room width and height to 1520×880 world units and added a player-follow camera with boundary clamping.
* Added independent co-op cameras and survivor spectating for downed players.
* Increased ordinary combat-room cover to 8–12 crates while keeping the central cross and door lanes clear.
* Added edge direction markers for off-screen objectives, enemies, and partners.
* Added automated coverage for the new pause flow, removed-upgrade behavior, fixed grids, denser cover, and cameras.
* Refresh both clients after deploying. Browser/mobile visual and balance testing remain outstanding.

Older notes below describe the rules at their release dates; v0.5.2 changes above supersede earlier camera rules; v0.5.1 removed prestige rewards.

### Version 0.5.0 — Branching kitchens and locked loot

* Added randomized 6×6–12×12 floor grids with branching room layouts and empty spaces.
* Updated the minimap, discovery, room transitions, and co-op snapshots for variable map sizes.
* Added solid crate cover to ordinary combat rooms, with body and projectile collisions.
* Added coin-scattering chests that can be opened after combat.
* Added shared run keys, enemy key drops, a shop key, and a guaranteed starting-room key from floor 2 onward.
* Made chests and item-room entrances free on floor 1 and cost 1 key from floor 2 onward.
* Kept boss paths key-free and preserved opened chests, collected coins, and unlocked doors during revisits.
* Preserved courier stats, milestone completion marks, and permanent save keys from the previous update.
* Added regression tests for map connectivity, optional locks, chest rewards, key collection, cover, and larger co-op snapshots. Browser/device playtesting is still required.
* Both players should refresh after deployment to load the same client version. Existing live runs cannot migrate across a server restart.

### Version 0.4.0 — Brutal kitchen shift

* Reduced courier starting lives to 3/2/2/4 and sharply reduced free healing.
* Strengthened ordinary enemies and all six existing regular boss families.
* Added Cleaver Crab, Pickle Hydra, and Pressure Chef to the shuffled regular boss pool.
* Kept milestone floors and their completion marks unchanged.
* Preserved browser save keys and HQ upgrades. Deploy updates between runs; active multiplayer sessions disconnect on server restart.
* Added automated checks for healing limits, all nine regular bosses, mark exclusion, shuffled boss selection, enemy counts, and guest synchronization.
* This is a balance pass, not a browser-playtested difficulty guarantee. Human combat and mobile testing are still needed.

### Version 0.3.0 — Major bosses and completion marks

* Added a fixed 12-floor campaign in place of the endless floor loop.
* Added Boiler Heart, Ash Warden, The Silent Deep, and The Unravelled at milestone floors.
* Added warning-marked ground attacks, boss enrage phases, and telegraphed teleport landings.
* Added permanent completion marks for each courier, including separate co-op browser saves.
* Added the END SHIFT finish hatch after the final boss and a 5-token campaign completion bonus for the host.
* Added automated checks for boss attacks, hazard timing, campaign completion, and mark persistence.

### Version 0.2 — Courier selection

* Added four playable couriers with distinct starting stats and abilities.
* Added a character-selection sheet with portraits, stats, and ability descriptions.
* Added independent character selection for co-op players.
* Added a clearer ability HUD and character-specific combat behavior.

### Menu and usability improvements

* Added solo, hosting, joining, help, and settings screens.
* Added saved audio and touch-control preferences.
* Added team pause controls and confirmation before ending a run.
* Bundled game scripts into the delivered HTML so standalone solo play does not depend on sibling script files. Online co-op still requires the game server.

## Current limitations

* Two players per room; no public matchmaking, accounts, cloud saves, or mid-run reconnect.
* The host runs the combat simulation. This is friendly co-op, not a cheat-proof competitive game.
* Browser/mobile visual checks, Internet co-op testing, and combat balancing remain necessary. Automated checks do not replace playtesting.
* Optional accounts, cosmetic unlocks, and hard mode are ideas for future updates, not features of this release.

## Running or hosting the game

For local setup, Render deployment, and technical details, see Appendix A in this document.

## About this project


## Private co-op inventories — v0.5.4

* Each courier has independent damage, fire rate, movement, extra shots, piercing, burning, ricochets, maximum lives, and recipe history. Shared coins pay for the collecting courier’s purchases; keys remain shared.
* Pedestals are still a shared, one-time choice, not duplicated loot: agree who should collect a recipe. If both couriers overlap it, the nearest collects it; exact ties favor P1. Downed players cannot collect.
* Maximum-life deals charge only the collector. Health upgrades and shop meals heal only the collector; dropped health heals one nearby injured courier. Cafe meals still restore 1 life to each living player on first visit.
* Piercing, burning, ricochet, and spread caps are checked per courier. Already-capped items cannot be collected by that courier; their partner can still take them. Each shot retains the effects it had when fired.
* New runs reset both inventories. Boss completion marks remain saved. Inventory changes are host-authoritative and travel in full and compact snapshots, including guest movement-speed upgrades used by prediction.
* That release used network protocol 3 (superseded by protocol 4 in v0.6.0). Refresh both browsers together; old clients are rejected rather than silently applying shared-upgrade rules.
* Automated checks cover ownership for all 14 recipe/deal types, shared shop payments, personal healing and life costs, guest HUD and snapshot stats, shot effects, caps, and resets. Browser visual/play testing has not been performed.

## Scarcity and twenty new items — v0.6.0

### Scarcer shared coins

* Start with **3 coins**, down from 20.
* Combat-room clear: **3 coins**, down from 15.
* Boss clear: **8 extra coins** (11 including room reward), down from 25 extra. Champion bosses add 4 more, down from 15.
* Kills have a **20% chance to award 1 coin**, replacing the guaranteed 3. Burning kills use the same rule. Boss burn deaths still receive their room-clear reward.
* Chests scatter **2–4 coins**, down from 5–9. Keys still cost 10 and meals 12.
* Shop recipes cost **20 / 24 / 30 / 40** for common / uncommon / rare / legendary. Free treasure recipes and boss rewards remain available, so progress does not depend on affording a shop purchase.

### Twenty new recipes (28 pedestal items total, plus the 6 existing deal items)


| Item              | Rarity    | Effect                                                                                    |
| ----------------- | --------- | ----------------------------------------------------------------------------------------- |
| Compass seasoning | rare      | Fries steer toward enemies in line of sight within 320 units.                             |
| Popcorn core      | legendary | Hits explode in an 80-unit radius for 70% fry damage. No friendly fire.                   |
| Caramel charges   | rare      | Hits attach a charge: after 0.8s it bursts for 80% damage in 60 units. Up to 4 per enemy. |
| Pickled venom     | uncommon  | Hits poison enemies for 3 seconds, dealing 1 damage per second.                           |
| Static salt       | rare      | Hits arc to one other enemy within 130 units for 50% damage. Cover blocks arcs.           |
| Crumb splitter    | rare      | A hit releases two short-lived crumbs dealing 40% fry damage. Crumbs cannot split again.  |
| Heavy cut         | common    | Hits push ordinary enemies 18 units; bosses resist.                                       |
| Lucky sesame      | uncommon  | Each fry has a 15% chance to deal double damage.                                          |
| Last bite         | rare      | Deal 50% more damage to enemies below 25% health.                                         |
| Icebox glaze      | uncommon  | Your fries slow enemies by 35% for 1.2 seconds.                                           |
| Long delivery     | common    | Fries last 40% longer.                                                                    |
| Express oil       | common    | Fries travel 25% faster.                                                                  |
| Thick cut         | common    | Fries have a larger hitbox.                                                               |
| Double dip        | rare      | Add two angled fries, respecting the six-extra-fries cap.                                 |
| Back-order        | uncommon  | Also fire one fry backwards.                                                              |
| Cross-cut         | rare      | Also fire two fries at 45-degree angles.                                                  |
| Foil wrapper      | rare      | Block one hit each combat room. Recharges when entering a new uncleared combat room.      |
| Midnight snack    | legendary | Your direct or secondary-hit kills have a 12% chance to heal you 1 life.                  |
| Garlic crunch     | common    | Add 0.5 damage per fry.                                                                   |
| Kitchen timer     | common    | Shoot 15% faster.                                                                         |


Offers use weighted sampling without replacement: each eligible common item has weight 10, uncommon 4, rare 1, legendary 0.25. These are **per-item weights**, not fixed category percentages; odds change as eligible items are removed. Treasure rooms, shops, and boss recipe rewards use this pool. Existing spicy deals/blessings keep their own pools. Most new special effects are unique per courier; Garlic crunch and Kitchen timer stack, and Double dip can stack to the existing spread cap.

All new effects remain personal. Coins and keys stay shared. Homing and arcs respect cover; blasts respect cover and cannot hurt either player. Sticky charges attach to an enemy, cap at 4, and disappear when a killed ordinary enemy is removed; they are not persistent floor bombs. Poison refreshes rather than stacking damage. Foil shields show a ring and do not recharge by revisiting cleared rooms. Split crumbs cannot spawn more crumbs or inherit recursive explosions/arcs. Vampiric healing is credited by player slot, not courier name, so two players can choose the same character safely; ongoing burn/poison kills do not trigger it. Active projectiles are capped at 180.

Rarity labels and individual symbols appear on pedestals. Homing, explosive, and sticky shots have distinct treatments; sticky enemies show a countdown, blasts show a radius, arcs show their link. All status, projectile, inventory, shield, and coin state is host-authoritative and synchronized in full/compact snapshots. New runs reset the effects; existing boss marks are unchanged.

**v0.6.0 used protocol 4 (superseded by protocol 5 in v0.7.0):** update the full project, refresh both browsers, and start a new room. Mixed client versions are not supported. Automated tests cover the economy, rarity selection, effects, personal ownership, synchronization, and bundled-page startup. Real browser visuals, combat feel, and final difficulty balance still require playtesting. The real WebSocket integration check requires installing the project dependency.

## Four new couriers and ten combination items — v0.7.0

In v0.7.0, all **8 couriers** were available without unlocks; v0.11.0 replaces that with the challenge system documented below. There are now **38 ordinary pedestal items**, plus the 6 existing deal items. Private inventories, shared coins/keys, scarce money, campaign milestones, and existing save keys are unchanged.

### New couriers


| Courier | Role                 | Lives | Damage / move / fire multipliers | Passive                                                    | Active                                                                                           |
| ------- | -------------------- | ----- | -------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Bastion | Tank                 | 5     | 0\.80 / 0.80 / 0.85              | Ordinary enemies are knocked back by fries                 | Brace: damage immunity for 1 second, 12-second cooldown. Cannot pass through walls.              |
| Vex     | Trickster            | 2     | 1\.00 / 1.20 / 1.00              | 15% critical chance; Lucky sesame raises it to 30%         | False delivery: a stationary 3-second decoy attracts nearby enemy aim, 10-second cooldown.       |
| Fuse    | Explosive specialist | 3     | 0\.90 / 0.90 / 0.85              | Every fourth firing volley has explosive hits              | Pressure burst: 150-unit radius, damage 8 + 0.8 per floor, 14-second cooldown.                   |
| Sage    | Support              | 3     | 0\.80 / 1.00 / 1.00              | Receives 1 additional life from healing, capped at maximum | Packed provisions: once per floor, heal each living courier 1 life (Sage receives 2). No revive. |


All four have original portraits, on-arena identifiers, independent abilities, and individual completion sheets. The save reader adds the new couriers while preserving previous courier marks; total mark slots are now 32. Both co-op players can select any courier, including identical ones. The server allowlist accepts all eight IDs.

Decoys do not absorb projectiles or block movement. They affect nearest-target enemy aim, disappear at room changes, and freeze with combat on pause. Fuse explosions and the active burst respect cover and never hurt either player. Fuse's fourth-volley effect does not multiply an existing Popcorn core explosion. Sage cannot spend provisions when everyone living is full, cannot revive downed players, and cannot carry unused charges into a later floor. Sage's passive applies to meals, cafes, recipe healing and vampiric healing, but not room-clear revives or Emergency ration.

### Ten new items


| Item             | Rarity    | Effect                                                                                                |
| ---------------- | --------- | ----------------------------------------------------------------------------------------------------- |
| Return receipt   | uncommon  | Fries turn back toward their firing courier after 0.45s. Each fry can hit each enemy once.            |
| Serrated skewer  | uncommon  | Hits cause 2 seconds of bleeding at 1.5 damage per second; refreshes, does not stack.                 |
| Overtime stamp   | rare      | Every sixth firing volley deals 75% more damage.                                                      |
| Magnetic pouch   | common    | Pull loose coins and keys toward you from 140 units. Cover still blocks them.                         |
| Fermentation jar | rare      | Your direct hits that kill poisoned enemies burst for 2 damage in 85 units. Bursts cannot chain.      |
| Thermal sauce    | rare      | Your hits deal 35% more damage to already chilled enemies. Combines with Frost and Icebox glaze.      |
| Charge card      | rare      | Every eighth direct fry hit arcs for 3 damage to a nearby enemy within 180 units. Cover blocks arcs.  |
| Spiked takeaway  | uncommon  | When you lose a life, retaliate for 3 damage within 90 units. No friendly fire.                       |
| Emergency ration | legendary | Once per run, a fatal hit leaves you at 1 life instead. Does not trigger on maximum-life deals.       |
| Lunchbox drone   | legendary | During combat, fire a small homing fry at a visible enemy every 1.5 seconds for half your fry damage. |


All ten are unique per courier and use the existing weighted rarity pool and rarity-based shop prices. Suggested combinations: Thermal sauce with Frost/Icebox glaze; Fermentation jar with Pickled venom; Overtime stamp with Fuse's fourth volleys; Return receipt with piercing/homing. Returning fries switch from enemy homing to owner tracking after 0.45 seconds, never reset their per-enemy hit history, and still expire normally. Bleed refreshes rather than stacking. Fermentation bursts and capacitor arcs are secondary hits and cannot trigger recursive item procs. Capacitor counts the owner's direct item-bearing fry hits; its charge resets at eight even if no secondary target is available. Drone fries have no recursively inherited item procs and respect the projectile cap. Emergency ration is spent once per run, cannot prevent maximum-life deal costs, and still counts as taking boss damage. Thorn retaliation cannot hurt teammates.

**Network protocol 5:** deploy the complete project including the updated lobby server, refresh both players, and create a fresh room. Older clients are not compatible. No deployment has been performed. Browser visual/play testing and difficulty balancing remain outstanding; automated tests exercise the bundled HTML, new couriers, abilities, personal items, combat combinations, simulated co-op, and existing save migration.

## Viewport UI — v0.8.0

* The run now fills the browser viewport instead of sitting inside a boxed page, with a compact HUD, minimap dock, boss bar, loot readout, and ability control.
* Canvas scaling preserves the 760×440 camera aspect ratio. Standard rooms remain fully visible; large rooms still follow the local courier.
* HUD and controls adapt to narrow and short windows. Touch pads overlay the arena in short landscape windows. Long menus scroll internally instead of extending the page.
* Press **I** or choose **Inventory** to pause and browse your own recipes, four per page. In co-op, opening inventory requests the shared host-authoritative pause.
* The desktop **Fullscreen** button uses the browser fullscreen API when supported. If unavailable, open the game in its own tab and use browser fullscreen.
* Network protocol remains **5**; no gameplay or wire-format changes are introduced by this UI update. Refresh both browsers after updating.

Automated regression checks cover viewport-fit calculations, solo inventory pagination and navigation, guest inventory pause synchronization, bundled-page startup, and existing gameplay. Real-browser visual QA remains outstanding.

## Secret endgame and model refresh — v0.9.0

### The Last Call — timed route

Defeat the floor-9 boss **before 25:00 active run time**. A gold gate appears beside the normal blue hatch. The timer is visible in the HUD and stops during pauses, including inventory browsing. Once earned, the gate stays open: taking time to choose rewards will not close it.

Entering is optional and one-way. The Last Call is an original mechanical closing-bell boss with gapped bullet rings, warned shutter columns, and stamped ground attacks. It becomes faster below half health. Its arena is large and keeps the follow camera.

Defeating it guarantees a violet Banquet rift. You may instead use its normal blue hatch to continue to floor 10. The timed arena does not replace or remove the normal floor-9 boss.

### The Endless Banquet — chance-based final route

A violet rift has a **25% chance** to appear after the floor-12 boss. The roll happens once when the room is cleared: revisiting cannot reroll it. Defeating The Last Call guarantees this rift instead of rolling.

A violet rift is a **one-way optional final route**. The Endless Banquet cycles three original masks with rotating volleys, aimed fans and stamped plates, and a clearly warned teleport landing. Defeat it and use the blue END SHIFT hatch to win the run—even if you entered from the floor-9 timed route. You cannot return to the previous floor after entering either optional arena.

Either co-op player may enter a gate for the team. Arena entry, portal rolls, attacks, rewards, and completion marks remain host-authoritative. Each optional boss adds its own browser-saved, courier-specific completion mark; existing four-boss marks are preserved. There are now six marks per courier. No permanent stat upgrades are added.

### Enemies and props

* Original donut, burger, and pizza enemies remain, with shadows, feet, sprinkles, sesame/lettuce details, or crust/topping details.
* **Pepper Mortar** joins from floor 3: marks a courier's position before an area strike.
* **Pretzel Skirmisher** joins from floor 5: moves across your approach while firing a three-shot fan.
* **Tin Sentry** joins from floor 7: fires a tight triple volley, with a short aim-line warning.
* New types can become champions. Existing enemy types remain in the roster on later floors.
* Crates have reinforced braces, metal bands, shadows and corner details; some are rendered as vented kitchen equipment. Their collision boxes and shot-blocking behavior are unchanged.
* Chests have curved lids, bands, locks, shadows and a distinct open state. Opening rules, key costs, and coin drops are unchanged.

**Network protocol 6:** update the full project, refresh both browsers, and create a new room. Mixed old/new clients are not supported. No deployment has been performed.

Validation: automated tests cover timer boundaries, pause behavior, one-time chance boundaries, guaranteed rifts, optional endings and continuing to floor 10, both bosses' attacks and teleport warnings, gradual enemy unlocks, model drawing paths, simulated guest-triggered arena transitions, mark persistence, and prior gameplay. Browser visual/playtesting and endgame balance testing remain outstanding. The real HTTP/WebSocket integration test requires the project's dependency and is skipped when it is not installed.

## Six new synergy recipes — v0.9.1

The ordinary pedestal/shop recipe pool now contains **44 items** (plus the six existing boss-deal recipes). The six additions are non-stackable per courier, use the normal rarity-weighted offers, and cost 24 coins for uncommon or 30 for rare in shops. Existing items and saves are preserved.


| Item                            | Standalone effect                                                                                                                     | Example combination                                                                                                                                                                                                                                                                  |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Steam sachet · Rare             | Direct fries slow enemies for 1.2 seconds.                                                                                            | Chili drizzle / Inferno sauce, or a target already burning: a 70-unit steam pulse deals 50% hit damage and slows. At most one pulse per 0.6 seconds per firing courier. Cover blocks the pulse; no friendly fire.                                                                    |
| Brine battery · Rare            | Every fourth direct fry hit arcs to another visible enemy within 160 units for 1 damage. Charge is spent even without another target. | Pickled venom / already-poisoned target: arc damage becomes 2. Static salt produces its separate normal arc as well.                                                                                                                                                                 |
| Glaze relay · Rare              | Direct fries bleed for 1 second. Serrated skewer keeps its longer 2-second bleed.                                                     | Your fry arcs, fry explosions, and sticky bursts carry your slow, poison and bleed flags. Works with Frost, Steam sachet, Static salt, Charge card, Brine battery, Popcorn core, Fuse's fourth volley, and Caramel charges as applicable. It does not upgrade active-ability blasts. |
| Wallflower seasoning · Uncommon | Fries bounce once and gain 25% damage on each bounce.                                                                                 | Rubber fries grants a second bounce. Compass seasoning, Return receipt, and other projectile effects remain on the bouncing fry.                                                                                                                                                     |
| Prism wrapper · Rare            | Every fifth firing volley is prismatic. Each prismatic fry's first hit releases three shards dealing 35% hit damage.                  | Shards inherit Compass seasoning's homing and Skewer fries' piercing. Crumb splitter adds its two normal crumbs for five secondary projectiles. Glaze relay can carry statuses onto the prism shards.                                                                                |
| Marinade dust · Uncommon        | Direct hits add seasoning lasting 4 seconds, up to 3 stacks. Each existing stack adds 0.15 damage to that courier's next direct hit.  | Enemies already poisoned or bleeding gain 2 stacks instead of 1. Combines with Pickled venom, Serrated skewer, or Glaze relay. Each courier has separate stacks.                                                                                                                     |


### Visible effects and rules

New recipes have distinct pedestal icons, steam rings, lightning bolts, prism-shaped shot outlines and shard flashes, ricochet sparks, and visible seasoning dots. Inventory browsing shows the combinations currently active on **your** courier; the HUD also shows an active-synergy count. A listed synergy does not mean every shot triggers it: each recipe's description gives its own cooldown or volley/hit count.

Secondary hits cannot recursively trigger on-hit effects, more shards, charges, or arcs. Prism shards count toward the existing 180-friendly-projectile cap, and new visual effect emission is capped. Slow, poison, and bleed refresh rather than stack. A projectile snapshots its effect flags at firing time; later pickups are not retroactive. All damage, cooldowns, charges and stacks are host-authoritative in co-op. Item ownership, battery charge, steam cooldown and seasoning bonuses remain personal; enemies' burn, bleed and poison can enable team combinations. Items and counters reset on a new run.

**Snapshot protocol 7:** deploy the complete update, refresh both players' browsers, and create a fresh co-op room. Mixed client versions are unsupported. No deployment has been performed.

Validation: **102 automated tests passed; 1 dependency-based HTTP/WebSocket integration test skipped**. Tests cover precise damage, cooldowns, cover, personal ownership and resets, relay propagation, non-recursion, actual-update bounce limits, shard and effect limits, snapshots, inventory markup, and existing gameplay. Real-browser visual checks and balance playtesting remain outstanding.

## Boss arsenal expansion — v0.10.0

Three new regular bosses bring the total roster to **18**: twelve regular families, four fixed campaign milestones and two optional endgame bosses. All previous bosses and saved completion marks remain available. No new permanent-stat rewards or completion marks are introduced. The campaign is still twelve floors; it draws eight of the twelve regular families without repeats.

### New bosses

* **Waffle Iron Duke:** alternates vertical and horizontal iron-press bars with a missing lane. Read the dashed waffle grid, then move out of the bars before the press lands.
* **Tempura Tempest:** locks a triangular batter-fan area before releasing a scalding spray. Alternates in aimed projectile fans; at half health, two spread-out batter cones replace the single cone.
* **Neon Noodle:** lashes three locked noodle lanes, alternating with aimed noodle volleys. At half health, its special gains a fourth lane.

Each has its own drawn model, uses ordinary boss HP and champion scaling, and enrages into faster cycles without reducing the special's warning time. Normal specials warn for 1.2–1.3 seconds. Finite lane ends and triangular cone corners are real geometry, not invisible circular approximations. Warning positions and angles lock when created and do not chase players.

### Existing-boss signature attacks

Every existing boss gains the following extra special on every third attack cycle, alongside its previous patterns. HP is not increased by this update.


| Boss                | Added signature special                         |
| ------------------- | ----------------------------------------------- |
| Donut Overlord      | Sugar scissors: two sprinkle lanes with a gap.  |
| Burger Baron        | Grill press: a triangular heated grill zone.    |
| Pizza Supreme       | Cheese cutter: one broad slicing lane.          |
| Sushi Shogun        | Cross-cut: three narrow cleaver lanes.          |
| Gelato Giant        | Deep freeze: five radiating ice-fracture lanes. |
| Espresso Emperor    | Scalding pour: a coffee cone.                   |
| Boiler Heart        | Boiler rupture: twin pressure jets.             |
| Ash Warden          | Furnace breath: a broad flame cone.             |
| The Silent Deep     | Undertow: two opposing tidal arms.              |
| The Unravelled      | Unravelling seams: four rift lanes.             |
| Cleaver Crab        | Twin chop: two diverging cleaver lanes.         |
| Pickle Hydra        | Brine breath: three spread-out cones.           |
| Pressure Chef       | Valve failure: a broad steam jet.               |
| The Last Call       | Final chime: two long bell rays.                |
| The Endless Banquet | Table service: three hunger wedges.             |


### Effects and readability

Boss projectiles now use themed blade, shard, noodle, pickle, batter and other silhouettes rather than identical red circles. Ground attacks retain accurate dashed gold countdown outlines while warning and solid danger outlines when active, with clipped interior effects such as animated flame tongues, ice cracks, flowing steam/noodles, rift seams, grill grids and pressure pulses. Decorative animation cannot extend the damage area. Existing circular attacks keep their honest circular boundaries but gain themed interior effects; not every previous attack was converted into a lane or cone.

Reduced Motion keeps these internal patterns stationary. Pause freezes warnings and active hazards. Existing invulnerability protects against overlapping attacks. Room clears remove boss projectiles and hazards. The existing caps remain **32 hazards** and **420 hostile projectiles**.

**Network protocol 8:** damage and attack creation remain host-authoritative; exact shape geometry, style and projectile skins travel in normal snapshots. Deploy the complete project, refresh both co-op browsers, and start a fresh room. Protocol-7 clients are rejected rather than misrendering the new hazards. No deployment has been performed.

Validation: **113 automated tests passed; 1 dependency-based HTTP/WebSocket integration test skipped.** Tests include all eighteen attack/render paths, all fifteen old-boss specials, warning safety, lane/cone geometry, locked aim, pause, guest-only damage, snapshot fidelity, old-protocol rejection, hazard/projectile caps, campaign selection and prior regressions. Real-browser visual checks and balance playtesting remain outstanding.

## v0.11.0 — themed floors and courier challenges

Eight floor biomes now have distinct palettes, floor patterns, wall accents, obstacle shapes and obstacle artwork. They rotate in order across the existing 12-floor campaign:

1. City Kitchen — tiled floors and delivery crates.
2. Sushi Station — wood boards and sushi counters.
3. Frozen Pantry — frosted floors and freezer cabinets.
4. Midnight Diner — checkerboard floors and diner booths.
5. Spice Market — woven-rug patterns and spice racks.
6. Royal Food Court — diamond floors and crowned plinths.
7. Boiler Works — pipework floors and boiler tanks.
8. Neon Rooftops — ventilation panels and rooftop vents.

These are solid cover, not decorative-only props: existing body/projectile collision applies. Standard combat rooms have 4–6 pieces; large rooms have 8–12. Central crossing lanes and entrances remain open. Optional boss arenas inherit their originating floor biome. Boss rooms remain clear of solid cover.

### Start with Rook; unlock the other seven


| Courier | Unlock challenge                                                      |
| ------- | --------------------------------------------------------------------- |
| Rook    | Starter, available on first launch.                                   |
| Frost   | Defeat the floor 1 boss.                                              |
| Hop     | Clear 10 combat rooms across runs (boss rooms count).                 |
| Ember   | Defeat Boiler Heart on floor 3.                                       |
| Bastion | Defeat 5 bosses across runs.                                          |
| Vex     | Defeat a boss without either courier taking damage in that encounter. |
| Fuse    | Personally collect 12 recipes across runs, including deal recipes.    |
| Sage    | Visit 3 unused cafe breaks while injured across runs.                 |


Locked couriers remain browsable with their kits and challenge progress, but cannot be chosen to start or join a run. Only unlocked selections are remembered. Each browser stores unlocks and cumulative challenge progress under `kitchen-crawl-unlocks-v1`. Progress saves during play, including runs that end in defeat or are abandoned. A new run resets its counters without resetting lifetime progress. Repeated snapshots do not count the same event twice.

In co-op, room/boss clears credit both couriers, recipes credit only the collector, and cafe credit requires that particular courier to be living and injured. Each browser saves only its own courier's progress after receiving host-authored counters. Cumulative run counters let a later snapshot recover missed events. The host cannot unlock characters for the guest's browser merely by already having them unlocked.

On first migration, existing major-boss completion marks provide evidence toward first-boss, Boiler Heart and boss-count challenges; unknown historical room, recipe, cafe and flawless counts are not invented. Completion marks remain intact. A completely fresh browser starts with Rook only. Clearing browser storage clears unlocks; unavailable storage means session-only progress and is reported in the selection screen. There are no accounts or cloud saves, and local saves are not anti-cheat protected.

**Snapshot protocol 9:** update the full project, refresh both browsers, and create a fresh co-op room. Older snapshots are refused by the receiving client. No deployment has been performed.

Validation covers first-launch locks, challenge thresholds, immediate unlocks, reloads, quitting, co-op credit ownership, missed snapshots, all eight biome render paths, clear crossing lanes/spawns, and appearance synchronization. Real-browser visual/playtesting and balance checks remain outstanding; the HTTP/WebSocket integration test requires the project dependency.

Final checks: `node --check public/game.js`, `node build.cjs`, and `node --test` succeeded: **120 passed, 1 dependency-based integration test skipped, 0 failures**.

## v0.11.1 — ordinary bullet freeze fix

Fixed `ReferenceError: circle is not defined` in `drawBossBullet`: ordinary orb bullets and older bullets without a skin now draw directly with the provided canvas context and color resolver instead of calling a helper scoped inside another function. The exception previously stopped animation-frame scheduling during combat. Added direct renderer and solo/co-op frame regressions; both reproduced the error before the fix. Protocol 9 and existing save keys are unchanged. Update `public/game.js` and the rebuilt `public/index.html` together, redeploy, and refresh both co-op browsers. No live deployment has been performed.

Validation: syntax check, self-contained HTML rebuild, and full automated suite succeeded: **122 passed, 1 dependency-based integration test skipped, 0 failures**. Real-browser playtesting remains outstanding.

## v0.12.0 — risk rooms, collections and stability (included)

* Optional challenge rooms: accept a contract explicitly, defeat the encounter, and choose a premium recipe reward.
* Secret pantries: land three direct shots on a cracked wall to reveal the hidden entrance. Rewards are granted once.
* Biome terrain includes conveyors, slippery ice, warning-first steam and intermittent wind.
* Gold-trim mastery outfits unlock after three boss defeats as the courier, with no combat-stat advantages.
* Discovery book tracks collected recipes and discovered synergies without revealing unknown entries.
* Results summarize your damage, room clears, bosses, contracts, secrets and unlocks.
* Unexpected frame errors pause safely, provide a copyable error report, and allow recovery to the menu.

## v0.13.0 — cursed recipes, traveling food truck and recap cards

Daily runs, daily attempt enforcement, accounts and leaderboards are intentionally NOT implemented.

### Cursed recipes

Every shop offers an optional free cursed recipe through the side panel. Choose one and explicitly confirm; no curse is collected by walking into it. One curse choice per courier per floor. You cannot accept a duplicate curse. Drawbacks last for the run, are visible before accepting, and remain readable in Inventory and the discovery book.

* **Glass-sugar glaze:** \+75% fry damage; movement is 20% slower.
* **Overcooked rush:** 60% faster firing; fry damage is 30% lower.
* **Volatile takeaway:** explosive hits; fry flight time is 45% shorter. No friendly fire, consistent with ordinary explosive recipes.

Curses combine multiplicatively and affect only their collector, including in co-op. They reset with the rest of your build on a new run. They do not enter the ordinary 44-item loot pool.

### Traveling food truck

The truck visits the shop on floors **2, 6 and 10**. It has three uncommon/rare recipe offers and charges no coins. Select an eligible owned recipe to give and a displayed recipe to receive, then confirm the permanent exchange. You may leave freely without trading.

Each courier gets one trade per truck per floor, not another trade on revisiting. One owned stack is removed and its effect reversed. Eligible recipes are Extra crispy, Garlic crunch, Rush hour, Kitchen timer, Family portion, Skewer fries, Chili drizzle and Rubber fries. Health, movement, deal and complex special recipes are deliberately excluded from trade-in to avoid undoing healing, caps or maximum-life payments. Already-capped reward recipes and exchanging a recipe for itself are rejected.

All market decisions are host-authoritative. Stale-room, unsupported, duplicate and invalid requests are rejected. Shared coins are untouched; each courier keeps their own rewards and effects.

### Results and shareable recap cards

Death AND victory results show collected recipe glyphs with stack counts. These reuse the pickup glyph vocabulary; tap/click an item for its description and current owned count. Collected counts include recipes later traded away, so history is not lost. Final active synergies appear separately. Each co-op player sees their own collection.

**Save recap image** downloads a PNG with outcome, courier, score, time, floor, run statistics, final synergies, collected recipe icons/counts and version. It does not send or post anything and does not require external hosting. If canvas export/download is unavailable, the results remain available for a screenshot.

### Compatibility and checks

Network protocol is now **11**. Update the full project and refresh both co-op browsers together; mixed client versions are rejected. Existing collection, courier, mastery and completion save keys are unchanged.

Validation: `node --check public/game.js`, `node --check lobby.cjs`, `npm run build`, and `node --test`. The current suite reports **144 tests: 143 pass, 0 fail, 1 skipped**. It covers bundled HTML startup, markets, effect reversals, co-op isolation/synchronization, inventory/result details, export error recovery and extended combat. The real WebSocket integration test is skipped without the `ws` dependency installed. Real browser screenshots, visual/mobile layout and successful PNG downloading remain manual playtest requirements; no browser binary is available in the build environment.

The downloadable standalone HTML supports solo play. For online co-op deploy the complete project and open both players through the hosted service. Nothing is deployed automatically.

## v0.13.1 — coin and key artwork

Replaced letter/currency-symbol floor pickups with font-independent vector artwork: a rimmed gold coin with an embossed diamond and a gold key with a hollow bow, shaft and teeth. Both have ground shadows and subtle bobbing (disabled by reduced-motion settings). Shop key pedestals use the key artwork; HUD counters have matching SVG icons. Pickup ranges, currency values, collision and co-op rules are unchanged. Protocol remains 11. Automated checks: 145 tests, 144 pass, zero failures, one skipped; browser visual playtesting remains pending.

## v0.13.2 — contract board interaction and terrain repetition fix

Your existing README edits have been retained; this section supersedes older contract-acceptance and terrain-frequency descriptions.

### Contract acceptance

Contract rooms contain a drawn noticeboard instead of relying on an immediate-start sidebar action. Approach within 90 world units, then press **F** or tap **Read contract**. A focused confirmation sheet shows the exact modifier, bonus coins, shared reward choice and locked-exit warning. Choose **Accept & start combat** to begin, or **Not now** / Escape to close it without starting anything. Before acceptance the room is safe and its doors remain open. Acceptance remains optional and single-use.

In co-op either living courier near the board may confirm for the team. The host validates the requesting courier's current position, room and offered state; stale, remote, dead-player and duplicate requests are rejected. Room changes, a teammate accepting, pause and other panels close the local preview. The dialog captures movement shortcuts and restores canvas focus when dismissed.

### Repeated BELT rectangle

Diagnosis: terrain was being generated in **every** battle and contract room, causing the same biome patch to reappear repeatedly; this was not evidence of one object persisting between rooms. Generation now selects **one ordinary combat room per floor** for terrain. Shops, cafes, starts, treasure rooms, secret rooms, contract rooms and boss rooms have none. Existing room-local movement and slide reset behavior is preserved and regression-tested through room transitions and co-op snapshots.

Conveyors now look like actual machinery: dark tread slats, gold rails and directional chevrons, rather than a translucent labeled rectangle. Reduced Motion keeps tread animation still. Other selected-room biome mechanics (ice, steam and wind) are retained.

Validation: syntax check, bundled HTML build, **150 automated tests: 149 passed, 0 failed, 1 dependency-based integration test skipped**. New checks cover confirmation/cancellation, board proximity, guest request validation, stale-preview cleanup, one-terrain-room generation and safe-room/co-op isolation. Real browser/mobile visual playtesting remains outstanding. Protocol remains 11; refresh both browsers and start a fresh run to generate the new room layouts. No deployment has been performed.


## v0.13.3 — stronger visual identity for all eight floor biomes

The eight existing biomes now use distinct, higher-contrast materials, larger architectural patterns and recognizable wall fixtures rather than mostly subtle color variations:

* **City Kitchen:** ceramic service tiles, inset metal drains, hazard-striped corner trim and wall strip lights. Delivery crates have shipping labels.
* **Sushi Station:** staggered timber planks with grain marks, inset tatami panels and red noren-style wall curtains. Counters show individual sushi rolls.
* **Frozen Pantry:** broad glacial slabs, branching ice cracks, frost teeth along the perimeter and crystal wall trim. Freezers have snowflake emblems.
* **Midnight Diner:** bolder checkerboard flooring, chrome/pink perimeter stripes and neon wall fixtures. Booths include table surfaces and plates.
* **Spice Market:** staggered sandstone, large woven kilim bands with repeating diamonds and patterned wall goods. Racks have individually outlined spice jars.
* **Royal Food Court:** large marble diamonds, subtle veins, an inlaid crown crest and gold wall ornaments. Plinths have ornamental gold edging.
* **Boiler Works:** riveted steel plates, recessed grates and bundled pipes with valve wheels. Tanks have pressure gauges.
* **Neon Rooftops:** large membrane panels, patched seams, recessed fan markings and perimeter light modules. Vents have fan details.

These are visual changes only. Decorative art is rendered beneath real terrain, hazards, loot and actors; its motifs are not new collisions or damage zones. Existing obstacle boxes, clear crossing lanes, door locations, camera behavior, reduced-motion behavior, progression and saves are unchanged. Props keep their original collision bounds, with extra details clipped inside. No decorative ambient animation was added.

The v0.13.2 contract-board interaction and fix limiting terrain to **one ordinary combat room per floor** remain in place. This update does not introduce terrain patches in every room. Floors 9–12 continue the existing eight-biome rotation; this is not a change to the campaign length or biome order. Network protocol remains 11, with no new dependencies or assets to download.

Validation: JavaScript syntax checks, self-contained HTML rebuild, and **153 automated tests: 152 passed, 0 failed, 1 dependency-based WebSocket integration test skipped**. New tests check unique deterministic geometry across all eight designs, balanced drawing state, bounded drawing calls, no mutation of combat/collision/terrain data, co-op rendering, and retained terrain frequency. Browser/mobile visual playtesting remains pending. Nothing was pushed or deployed automatically.


## v0.14.0 — harder kitchens, twenty food enemies

Twenty total enemy types (six returning, fourteen new), not twenty simultaneous enemies. Each battle mixes two specialists matching the current biome with randomized returning and roaming foes. Counts rise from six on floor 1 to the existing cap of ten. The eight-biome rotation remains unchanged.

Biome specialists:
* City Kitchen: Meatball Bruiser — locked-direction, visibly warned charges.
* Sushi Station: Wasabi Maki — rotating four-way volleys.
* Frozen Pantry: Frost Pop — aimed three-shot ice-style spreads.
* Midnight Diner: Pancake Flanker — fast diagonal approach and aimed shots.
* Spice Market: Curry Cauldron — warned ground bombardment.
* Royal Food Court: Royal Macaron — ring volleys with a two-shot escape gap.
* Boiler Works: Pressure Dumpling — three closely spaced aimed bursts, then recovery.
* Neon Rooftops: Neon Noodle — weaving pursuit and aimed shots.

New roaming food enemies: Taco Outrider (flanker), Popcorn Pouncer (warned charger), Jellybean Artillerist (ground bombardment), Ravioli Ranger (three-shot spread), Croissant Corsair (rotating volley), Pickle Duelist (burst fire). Roamers share tactical archetypes with specialists but have distinct food designs; they are not fourteen entirely unrelated AI systems. Returning doughnut, burger, pizza, pepper, pretzel and soup enemies remain available.

Regular foes have higher base health, stronger champion frequency, faster chasing and attacks. Floor-1 base health rises from 5.4 to 6.65; bruisers have an additional 20% health. New charges lock their direction during a 0.7-second warning and collide with existing cover. Existing player damage, lives, invulnerability, recipe bonuses and save keys are unchanged.

All eighteen bosses gain 30% health before rounding. Attack cooldowns drain 28% faster normally and 48% faster when enraged; movement and warning timers are NOT time-scaled. Below 30% health, bosses periodically add two locked warning lanes that leave the direct center angle open. Existing boss-specific attacks, optional routes, room-clear cleanup, projectile cap (420) and hazard cap (32) remain intact. Increased difficulty is intentional; human balance tuning is still outstanding.

Snapshot protocol is now **12**. Both co-op players must update and refresh together, then start a new room. Enemy identities, charge direction and windup synchronize through the existing host-authoritative snapshots. No new dependencies or external assets. The user's edited HOSTING.md formatting is retained, with a new version note appended.

Validation: **159 automated tests: 158 passed, zero failed, one dependency-based WebSocket test skipped**. Includes all twenty spawn identities across eight biomes, all fourteen new render paths, charge windup/locked aim, extended combat, boss cooldown and warning behavior, full/compact co-op snapshots and previous regression checks. Self-contained HTML rebuilt and JavaScript syntax checked. Real browser/mobile visual checks, live-network WebSocket testing and human difficulty playtesting remain pending. Nothing was pushed to GitHub or deployed to Render.


## v0.15.0 — Know Your Enemy + solo save/resume

Scope: the six approved Know Your Enemy features plus solo saving. No alternate starting weapons, recipe evolution, route-choice system, extra room-layout feature, co-op combo moves or endless mode were added.

### Enemy field guide and practice kitchen

Open **Enemy field guide & practice** from the main menu. Twenty regular food foes and eighteen bosses remain hidden until encountered in a real run. Entries show the foe's identity, attack/counter advice, regular enemies' home biome, and team defeat count. Discoveries and counts persist in this browser; co-op participants each record team defeats without repeated snapshot counting. Boss advice describes the general phase system rather than exhaustively documenting every existing attack. Pagination keeps both collections manageable.

Each discovered foe unlocks its own **Practice** button. Choose difficulty floor 1–12 using the guide selector. Practice uses your selected unlocked courier with a fresh starting kit, an isolated arena and retry/leave controls. Practice is solo only. It changes NO unlock counters, completion marks, mastery, recipe collection, enemy discovery/defeat records or solo checkpoint. Your previous saved run remains available after leaving practice.

### Enemy abilities and elites

* **Neon Noodle:** alternating volleys lay clearly labeled, warned snare circles. Active snares slow movement by 30%, without direct damage; the slow expires after leaving. They do not immobilize players.
* **Royal Macaron:** a pulsing, line-of-sight ally shield reduces nearby allies' incoming projectile/secondary damage by 55%. The Macaron does not shield itself; focus it or wait for the dark interval. Shields do not stack. Existing damage-over-time can continue while a shield is active.
* **Popcorn Pouncer:** locks a direction during a 0.85-second windup, then visibly hops toward a marked landing zone. The landing warns before dealing damage. It does not deal contact damage while airborne and still respects obstacle collision.
* **Pizza Dasher:** now locks its direction during a visible 0.6-second charge windup. Charger origins no longer drift sideways during the warning.
* **Named elites:** from floor 2, a regular/contract encounter has an 18% chance to contain one named elite. Quickfire attacks faster; Sugar-armored has more health and moves slower; Overcooked leaves a warned defeat blast. Elites grant five bonus coins once. Ordinary battle elites reserve one rare-or-better recipe choice until room clear; contract elites keep the existing contract recipe reward rather than duplicating it. Room-clear cleanup still removes remaining hazards.

### Boss phases and combat feedback

All eighteen bosses have visible stage changes: phase 2 at half health, phase 3 at a quarter. Spiked phase outlines/labels change appearance without replacing each boss's original food silhouette. New phase attacks cycle after six seconds: flanking marked plates, forked warning lanes or a broken-wheel pattern, according to boss family. Existing individual boss moves remain in place. These are three phase-attack families, not eighteen wholly new boss movesets. Warning timers stay in real time; player invulnerability rules are unchanged.

Enemy projectiles gain high-contrast borders. Charge direction/countdown labels, shield ranges, elite names, phase indicators and explicitly labeled non-damaging snares improve readability. Defeat results include the local courier's last damaging source; shields/invulnerability do not overwrite attribution. Normal co-op damage attribution travels in the existing host-authoritative player state.

### Solo checkpoints

One solo checkpoint saves automatically on entering a safe room, clearing combat, before leaving a safe room, and approximately every four active seconds while safe. **Pause → Save & quit solo** captures the current safe-room state immediately. **Continue solo** restores your courier, lives, recipes and effects, resources, map/loot/chests, clock, boss deck and optional routes. A recipe already collected remains taken after reload. Behavior is reattached from the trusted current recipe catalog rather than deserialized functions. Progression/mastery/defeat cursors are seeded on resume to avoid re-awarding checkpoint totals.

**No mid-combat save:** reloading during a fight returns to the preceding safe-room checkpoint, losing progress since that checkpoint. Practice and co-op neither overwrite nor load it. A completed or defeated solo run clears its checkpoint (subject to browser storage availability). Starting a new solo run replaces it; the start button explicitly warns when a checkpoint exists. Existing permanent unlocks, marks, mastery, recipes, settings and skins remain compatible.

Checkpoints are local to the same browser profile and site/origin, not a cloud save. Clearing site data removes them; another device, browser, domain, port or private session will not share them. Moving a standalone HTML file can also affect browser storage access. Schema/version mismatches and malformed saves are rejected safely; failed writes show a message instead of claiming success. Only v0.15.0 checkpoints are supported by this release; no earlier mid-run save format existed. Storage is not anti-cheat or tamper-proof. There is no co-op reconnect/save system.

### Compatibility and validation

Version **0.15.0**, snapshot protocol **13**. Refresh both co-op browsers and start a new room after deployment. No added dependencies, external assets, database or environment variables. User-edited hosting instructions retained; no GitHub push or Render deployment was performed.

Validation: JavaScript syntax checks, self-contained HTML rebuild, archive integrity, and **182 automated tests: 181 passed, zero failed, one dependency-based live-WebSocket integration test skipped**. Includes reload/build/resource/map restoration, canonical loot rehydration, already-taken rewards, no duplicate cursor awards, all twelve floors, optional Last Call/Banquet routes, invalid saves/storage quota failure, co-op/solo isolation, practice isolation, twenty-type/18-boss rendering and combat regressions, snares, shields, elite payouts, phase telegraphs and damage attribution. Browser automation dependencies are not installed: real browser/mobile layout/rendering, live-network WebSocket testing and human difficulty playtesting remain pending.


## v0.15.1 — The Midnight Shift interface refresh

Presentation update only: midnight-kitchen main menu with grouped start/co-op actions, a separate between-shifts tools area, redesigned pause-menu frame, responsive resource cards, explicit local life meter and low/down labels, separate partner vitals in co-op, clear combat/doors-open indicator, refined map dock and boss bar, compact loadout summary, and an ability recharge meter with readiness text. All existing IDs and action handlers remain connected. Keyboard focus, reduced-motion preferences, touch controls, character selection and collection screens are retained.

Gameplay, balance and snapshot protocol 13 are unchanged. Existing v0.15.0 solo checkpoints remain supported using their original save release/schema; new error reports and recap images identify v0.15.1. No dependencies or external assets added. Nothing pushed to GitHub or deployed to Render.

Validation: self-contained HTML rebuild; JS syntax; unique HTML IDs; archive integrity; 186 automated tests (185 passed, 0 failed, 1 existing dependency-based test skipped). Added regression checks for low health/door states, host/guest local-versus-teammate vitals, ability readiness/recharge and save compatibility. Visual screenshot verification was attempted but the local renderer could not launch because Chromium is unavailable. Browser/mobile visual QA and human playtesting remain pending.


## v0.16.0 — The First Ending

Only the approved ending progression and harder courier unlocks are included. No mobile controls, Android build, combat-feedback overhaul, tutorial or export/import feature was added. The existing interface is retained apart from campaign/ending information.

### Campaign and endings

Fresh and migrated profiles start with a floor-3 finale: Boiler Heart awards Ending 1 and ends the expedition immediately. The next expedition goes through floor 6 and ends at Ash Warden (Ending 2), the next through floor 9 and The Silent Deep (Ending 3), and the next through floor 12 and The Unravelled (Ending 4). Earlier milestone bosses remain normal progression bosses in longer expeditions. Reaching the finale means a successful run, not an early defeat. Results show the ending number/name, a short text epilogue, the next campaign depth and new courier unlocks. There are no animated ending cinematics.

The campaign tier and final floor are fixed when a run starts. Clearing an ending never extends that same run. Ordinary boss clears, old completion marks, defeat, menu exits and practice cannot advance the campaign. After all four main endings, full-length runs allow the existing timed Last Call and Banquet routes. Their existing access conditions remain; Last Call and Banquet clears are tracked as Endings 5 and 6. Last Call retains its optional continuation/rift behavior; Banquet remains a final route. Earlier discovered secret/future bosses cannot be practiced until their campaign gate is unlocked.

Co-op uses the HOST's campaign tier for the shared run. Both participants receive host-authored ending credit, stored separately in their own browsers; repeated/missed snapshots do not duplicate awards. A guest joining a more advanced host can earn that later ending, but their own solo campaign depth still requires all preceding main endings. Ending-based character challenges credit the ending actually earned in the shared run. All four main endings must be present before secret routes become available to a solo/host profile.

### Harder courier challenges

* Rook: always available.
* Frost: earn Ending 1.
* Hop: clear 15 combat rooms in one expedition (not accumulated across runs).
* Ember: earn Ending 2.
* Bastion: earn Ending 3.
* Vex: defeat 5 bosses flawlessly across runs; damage to either courier invalidates that room.
* Fuse: personally collect 12 recipes in one expedition (not lifetime accumulation).
* Sage: earn Ending 4.

### Intentional migration / compatibility change

As requested, earned characters are re-locked under the new rules, with Rook available. New unlock counters and endings start fresh in `kitchen-crawl-unlocks-v2`; old v1 unlock data is left untouched, but is not imported or used to satisfy challenges. Existing completion marks, collections, bestiary, mastery, skins and settings are retained; they do not grant new endings automatically. Selected locked characters fall back to Rook on load.

Old mid-run checkpoints cannot resume: they could contain locked couriers or previously unrestricted floors. Starting a new run replaces the old checkpoint. New checkpoints use schema 2 / release 0.16.0, preserve the campaign tier at run start and reject an inaccessible tier, locked courier or floor beyond the saved finale. Browser-local saving and storage failure limitations are unchanged. This is not an anti-cheat system.

Version 0.16.0, snapshot protocol 14. Both co-op browsers must refresh and create a new room. No new dependencies, assets, database or environment variables. No GitHub push or Render deployment was performed. A source backup exists locally from before this change; old downloaded release files were not modified.

Validation: full self-contained rebuild, JavaScript syntax, HTML ID uniqueness, ZIP integrity; 197 automated tests (196 pass, 0 fail, 1 pre-existing dependency-based live-WebSocket test skipped). New tests cover all four successive campaigns, first-ending results, persistence/replay safety, defeat, safe checkpoints and invalid legacy saves, old-unlock re-locking, late-boss practice locks, secret gate locks, single-run versus cumulative challenges, guest/host credits with missed snapshots, and practice isolation. Browser/mobile visual testing and human balance playtesting remain pending.

## v0.17.0 — Every Hit Counts

Eight dark-cartoon adventurers now have expressive faces, bold outlines and individual silhouettes: Rook's split scarf, Frost's layered hood, Hop's feathered travel gear, Ember's flame-like hair and shoulder wrap, Bastion's shield and plate armor, Vex's hood and mask, Fuse's goggles and timer, and Sage's staff and field kit. Portraits, roster icons and live sprites share the same locally generated vector geometry. Mastery adds a crown and gold detail without changing stats. Names, abilities, unlock requirements, ending progression and all existing discoveries remain unchanged. Company names, origin labels and brand references have been removed from the game interface, source character metadata and current branding notes.

Combat changes: brief enemy hit highlights, critical-hit number emphasis, two-unit ordinary-enemy recoil (bosses resist; existing stronger knockback remains), thicker danger outlines, and defeat-specific dodge advice. Existing attack silhouettes, projectile shapes and collision rules are retained. Critical hits, shields, phase transitions and rare pickups have different synthesized sound cues. A bounded host event buffer forwards new impact cues to the guest without replaying old snapshot events. No external audio assets or downloads.

Settings independently control screen shake, flashes, numbers and combat sound effects. Reduced motion also suppresses shake, hit flashes and invulnerability blinking. Disabling numbers affects only that browser's drawing, not the other co-op player's feedback. Music and effects can be enabled separately, and volume applies to both. Preferences persist in the existing settings record with defaults for older profiles.

v0.16.0 safe solo checkpoints are accepted, and new checkpoints carry release 0.17.0. Pre-0.16 checkpoints remain incompatible. No progression reset. Snapshot protocol remains 14 with optional sound metadata; refresh both co-op clients to receive all new features. No dependency or environment changes. No deployment was performed.

Validation: syntax checks, standalone HTML rebuild/startup with real element IDs, unique HTML IDs, full regression/feature suite (205 tests: 204 pass, 1 dependency-based live-WebSocket test skipped), ZIP integrity and an inspected raster preview of the shared character geometry. Browser canvas appearance, audio playback and human feel/balance testing remain unverified in a real browser; automated rendering uses a simulated canvas. The art review is generated from the same shape data, not a browser screenshot.


## v0.17.1 — Directional character animation

All eight adventurers now face up, down, left or right. Walking advances alternating footsteps based on actual distance traveled, with a slight body bob. Firing overrides movement facing briefly so players can strafe while aiming. Characters raise a compact kitchen launcher, recoil briefly and show a small muzzle cue aligned with their primary firing direction. Rear views hide facial details; left/right views compress and shift the face. Standing still stops the walking cycle. Downed characters do not walk or fire. Portraits retain their static selection pose.

Pose fields ride with each courier in existing host-authored snapshots; combat authority, projectile origins, damage, abilities and collisions are unchanged. Reduced-motion mode suppresses gait motion and recoil while retaining directional aim. The flashes setting disables the muzzle cue. Game-clock timing freezes animations while paused. Mastery detailing remains. Safe checkpoints from 0.16.0 and 0.17.0 remain compatible; no progression reset or new dependencies.

Validation: 209 tests, 208 passed, 1 dependency-based live-WebSocket test skipped. New tests cover four-way aim, recoil expiry, movement-facing priority, reduced motion, all eight directional/mastery render paths and guest firing synchronization. A raster review of directional body geometry was inspected; this is not a browser screenshot and does not validate real-time animation or launcher layering. Real-browser playtesting remains pending. No external deployment performed.


## v0.18.0 — Build Your Look

Visual-only update to the existing item system. Every one of the 53 recipes, plus keys and meals, now has a dedicated vector illustration rather than a letter/glyph tile. One shared geometry source renders floor and shop pickups, inventory rows, discovered recipe-book entries, curse/trade selection previews, result tiles and downloaded recap images. Unknown discoveries remain hidden. Item names, rarity labels, prices and effect descriptions remain readable text; color is not the sole identifier. Native select controls retain their accessible labels with adjacent art previews that update on selection.

Eight character-specific guns retain the current aiming animation: Rook's compact raised receiver, Frost's angular ice housing, Hop's light stock and fin, Ember's flame-ridged casing, Bastion's plated block, Vex's faceted hooded receiver, Fuse's round chamber, and Sage's curved stock and orb. Guns appear while aiming/firing, with an enlarged current-build preview in inventory. No new weapons, slots, drops or unlock system.

Current equipped effects add compatible details: damage reinforcement, spread barrels, rapid-fire fins, piercing blade, heat port, cold crystal, electrical coils, explosive chamber, poison canister, homing sight, prism core, bounce collar and caramel reservoir. Additional details cover large, range, velocity, rear/diagonal shots, splitting, bleeding, critical hits, execution, thermal damage, returning shots, seasoning and combo volleys. Intrinsic Frost cold shots and Fuse blast volleys have matching visual cues. Attachment rendering is bounded and cosmetic: extra decorations do not alter projectile count, muzzle spawn, damage, range or collision. The base silhouette/palette remains underneath combined upgrades. Health/movement/support pickups do not falsely grant offensive attachments. Trading away an effect removes its visual decoration from the current build; collected-history records still show traded items in results.

Host and guest build ownership stays separate. Gun appearance is derived from synchronized equipment, not newly trusted client input. Existing settings, character abilities, progression and item behavior are unchanged. Safe checkpoints from 0.16.0, 0.17.0 and 0.17.1 remain accepted; no progression reset. Snapshot protocol remains 14; refresh both clients to see matching artwork. No new dependencies or remote assets. No deployment performed.

Validation: full standalone rebuild, syntax and real-ID HTML startup checks, complete regression suite plus artwork uniqueness/coverage, distinct base guns, stat immutability, stacked attachments, removal after item undo, co-op loadout isolation, inventory SVG/preview integration, and compatible save validation. Raster contact sheet of all item art and base/upgraded guns inspected. Canvas timing, readability on actual mobile devices and real-browser rendering remain pending; automated drawing uses a mock canvas and the artwork review is not a browser screenshot.

Final v0.18.0 test result: 216 tests, 215 passed, 0 failed, 1 existing dependency-based live-WebSocket test skipped. Release ZIP integrity and unique HTML IDs verified.


## v0.18.1 — Unique recipes and rare pantry rewards

- Hidden pantries remain behind cracked walls. Each new pantry rolls once at floor generation: 25% chance of one centered recipe, otherwise no recipe. The result is saved and synchronized; revisiting or reloading cannot reroll it. Its existing six coins remain. If all eligible recipes are exhausted, no duplicate is substituted. Normal treasure rooms and contract choices are unchanged.
- Every recipe is collectible only once across the entire shared run. No duplicate stacks, including ordinary stat recipes, blessings and curses. Ownership remains personal; the pool exclusion applies to both players, including a downed partner. History persists across floors, trades and checkpoints. Starting a new run resets the pool.
- Previously generated duplicates disappear from all room pedestals and market lists. Shops, boss blessings/deals, premium rewards and food-truck trades exclude collected recipes. Repeat requests cannot charge or award a duplicate. Keys, coins and healing remain repeatable.
- Four-and-a-half-second pickup feedback shows the local player's item artwork, effect and associated gun detail. Gun cooling fins/coils and the blast chamber are less crowded; a courier-colored receiver strip keeps the base identity visible.
- Fixed a boss-reward crash when no recipes remain; bosses can still finish and open their exit. Updated tests that previously expected stacking or duplicate co-op ownership to assert the new rules.

Compatibility: existing unlocks, discovery book, mastery and settings are retained. Non-stacked solo checkpoints from 0.16–0.18.0 remain accepted. Checkpoints whose build contains stacked recipes are rejected with the existing incompatible-save notice; start a new run, without resetting progression. Previously opened legacy pantries keep at most one uncollected recipe; unopened legacy pantries roll on first entry. New-run pantry rolls are fixed at generation. Co-op snapshot protocol is now **15**: update the entire project and refresh both clients; do not mix with older full-game or mobile-alpha clients. Mobile alpha files are not modified. No deployment performed.

Validation: 224 automated tests, 223 passed, 0 failed, 1 skipped (live WebSocket dependency unavailable). Includes 25% boundary checks, saved empty-pantry outcomes, no-repeat shared pools, exhausted pools, trade-and-reload history, private pickup feedback and expiry. Browser/device visual QA is not performed in this release.

## v0.18.2 — Roguelike HUD

This is a presentation-focused patch after v0.18.1, using original Kitchen Crawl artwork rather than Binding of Isaac assets. The browser layout is intended for desktop and phone screens. Controller support was not added.

### HUD and interaction

* Compact full/empty heart icons replace the large numerical life card. Coin and key artwork remain beside their counters; the current floor remains visible.
* The minimap is a single clickable/tappable target. Opening it pauses into an expanded floor map with the same discovery/fog information; it does not reveal unseen rooms. In co-op, the guest requests an authoritative team pause before opening the map.
* Recent recipe artwork links to the inventory. Narrow screens show fewer preview icons while retaining the recipe count. Full descriptions and build details remain in inventory.
* Active ability controls retain their existing restrictions and recharge meter. A compact kit/status badge appears where space permits. Passive-only couriers do not gain an active ability.
* Room-status text fades after four seconds without changing; unchanged item readouts hide after five seconds. Existing short-lived pickup feedback remains.
* Boss health is a slim, boss-only bar with attack information.
* The permanent map/sidebar column is removed. Contextual contract acceptance, curse choices and food-truck trades remain accessible.
* Safe-area padding and portrait/short-landscape layout rules preserve space for touch controls. These are implemented layouts, not a guarantee of fit or touch quality on every device.

Current browser map symbols: S = start, F = fight, T = recipe, K = locked recipe room, $ = shop, + = cafe, B = boss, C = champion, ! = contract, ? = unexplored or secret depending on discovery state.

### Files and play

Open `public/index.html` for standalone solo play, or use the Node server for online co-op. The built HTML contains the game scripts; you do not need sibling JavaScript files merely to open that built HTML for solo play. Keep the complete project when developing or deploying.

```bash
npm install
npm run build
npm test
npm start
```

Use Node.js 22 or newer. Live hosting is not performed automatically. Refresh both co-op browsers after replacing the deployed project.

### Saves and corrected version label

Gameplay rules, progression storage keys and co-op protocol 15 remain unchanged from v0.18.1. New safe checkpoints identify release 0.18.2. Existing supported non-stacked saves from 0.16.0 onward remain subject to the existing validation rules. The reader also accepts checkpoints written by the mistakenly labelled 0.20.0 HUD build, so correcting the label does not deliberately discard those saves. No new progression reset is introduced.

Version text in the browser artifact, package metadata, README, recap images, crash reports and new checkpoints has been corrected to 0.18.2. The replacement distribution is `kitchen-crawl-v0.18.2-hud.zip`. The separate Unity alpha.6 package was not renamed by that browser correction.

### Validation and limits

The corrected release passed 227 automated tests with zero failures; one live HTTP/WebSocket integration test was skipped because its dependency was unavailable. Added checks cover heart and recipe updates, map discovery parity, paused solo-map navigation, guest-requested team pause, ability readiness and timed item notices. Tests execute game JavaScript against a simulated DOM/canvas, not a real phone browser.

A screenshot-rendering attempt failed because Chromium was unavailable. Browser rendering, actual phone touch behavior, notches/browser chrome, performance and live-network play still require testing. Archive checksums and integrity were verified. Previous browser and Unity alpha.5 files, including the user's edited alpha.5 README, were preserved.


# Appendix A — Complete hosting guide

Current browser release: 0.18.2. The version-specific deployment notes below are retained as history; later notes supersede earlier protocols.

## Local setup

Use Node.js 22 or newer. From the project folder:

```bash
npm install
npm start
```

Open the local address printed by the server. The default port is 3000. The start command automatically builds the bundled HTML before running the HTTP/WebSocket server.

## GitHub folder structure

Extract the distribution ZIP. Upload the contents of the extracted project folder (kitchen_crawl_hud_v0182 in the corrected HUD distribution), preserving the public and test folders. Do not upload only the ZIP or flatten the folders.

```text
package.json
build.cjs
server.cjs
lobby.cjs
render.yaml
README.md
HOSTING.md
public/
    index.html
    game.js
    coop.js
test/
    coop.test.cjs
    page.test.cjs
    transport.test.cjs
```

## Render deployment

Create a Web Service connected to your repository and deployment branch. Do not choose Static Site if you want multiplayer.


| Setting           | Value                                         |
| ----------------- | --------------------------------------------- |
| Root Directory    | Blank when package.json is at repository root |
| Build Command     | npm install                                   |
| Start Command     | npm start                                     |
| Health Check Path | /health                                       |
| NODE_VERSION      | 22                                            |
| NODE_ENV          | production                                    |


Render provides PORT automatically. The server reads it; do not manually override it. If the project is nested inside a repository folder, set Root Directory to that folder instead.

Use one server instance: room state is held in memory and there is no multi-instance coordination. Restarting or redeploying disconnects active sessions. Deploy between games, then have both players refresh to load the same client version.

The service serves both the game and its WebSocket relay from the same origin. No separate frontend API key, database, domain variable, or login secret is needed. Separate frontend hosting requires additional client/server configuration; merely adding an environment variable will not connect it.

## Custom domain

In Render, add the domain under your service's Settings → Custom Domains. At your domain provider, add the exact DNS records Render specifies, then wait for verification and HTTPS certificate provisioning. A play subdomain usually uses a CNAME, but use Render's current instructions for the exact record and target.

No game-code change is required for a same-origin custom domain. Browser saves are origin-specific: progress on the old Render address does not automatically transfer to the custom domain.

## Testing and build

```bash
npm run build
npm test
```

The real HTTP/WebSocket integration test requires the ws dependency from npm install. Other tests use a mocked DOM and simulated clients. These do not replace browser/mobile visual QA, Internet multiplayer testing, or balance playtesting.

## Updating to v0.5.3

Upload the full extracted project contents, including lobby.cjs and both public JavaScript files. npm start rebuilds the inline HTML, but public/index.html must still be included. Redeploy/restart, then refresh both players' browsers and create a new room. Existing live sessions do not migrate. This update changes the input protocol; do not mix versions.

No extra environment variables or larger RAM allocation are required by this update. This is not a guarantee that 512 MB is sufficient for every concurrent load. Check actual CPU/memory metrics before changing the service plan. Guest movement prediction and compact snapshots reduce avoidable lag, but cannot fix distant server regions, slow connections, or a throttled host browser.

## Operational limits

* Two players per room; no account system, matchmaking, or mid-run reconnect.
* The host browser runs the simulation and must remain active. This is not cheat-proof competitive networking.
* Each browser shows standard rooms in full, and renders a local follow camera only in larger rooms. Camera positions are not shared player state.
* Completion marks and settings save locally in each player's browser. There are no permanent stat upgrades or token rewards in v0.5.1.
* The missing public/index.html error means the deployed folder structure or Render root directory is incorrect; the build expects that source file to already exist.

### v0.9.0 endgame update

This release uses snapshot protocol 6 for optional boss arenas and new enemies. Deploy the complete project and refresh both clients before creating a fresh room. Existing runs do not migrate. Browser-saved completion marks remain compatible.

### v0.9.1 synergy update

Snapshot protocol 7 carries new projectile effects and personal synergy counters. Deploy all files together, refresh both clients, and create a fresh room. Existing boss completion marks remain compatible.

### v0.10.0 boss expansion

Use snapshot protocol 8. New lane/cone hazard geometry and boss projectile skins require both players to refresh after the full project is deployed. Start a new room; mixed protocol versions are rejected. Existing browser completion marks remain compatible.

## v0.13.0 deployment note

Deploy the full project, not just `game.js`: `npm run build` refreshes the self-contained HTML. Network protocol 11 requires both players to refresh and start a fresh room. Curses, food-truck trades and recap PNG export need no database or new environment variables. Daily runs and leaderboards are deferred. This package has not been pushed or deployed automatically.

## v0.14.0 combat update

Deploy the full project and refresh both browsers before starting a new co-op room. Snapshot protocol is now 12; older clients are rejected. Saved couriers, recipes, mastery and completion marks remain compatible. No new environment variables or assets are required. This release has not been deployed automatically.


## v0.15.0 — Know Your Enemy and local solo checkpoints

Deploy the full project and rebuild with `npm run build`. Both co-op players must refresh and create a new room: snapshot protocol is now 13. No database, assets, packages or environment variables were added.

Solo checkpoints, enemy discoveries and team defeat counts use browser local storage. Continue works only in the same browser profile at the same site/origin; changing domain, scheme or port, clearing site data, private browsing, or using a different device can make them unavailable. Standalone file storage behavior depends on the browser. These are not cloud saves. Existing courier unlocks, completion marks, mastery, collections and settings keep their prior keys.

Solo saves occur only in safe rooms. Reloading during combat returns to the last safe-room checkpoint. Starting a new solo expedition replaces that checkpoint; completed/defeated solo runs clear it when storage is available. Co-op is not saved. Practice does not overwrite the solo save or change progression. Malformed/incompatible checkpoint data is rejected, and storage write failures are reported.

This package has not been pushed or deployed automatically. Browser/mobile visual checks, live-network testing and human balance playtesting remain pending.


## v0.15.1 interface refresh

Deploy/rebuild the complete project as usual. No new dependencies, environment variables or network changes. Existing v0.15.0 local solo checkpoints are intentionally compatible. Refresh the browser to load the redesigned interface. This package has not been pushed or deployed automatically.


## v0.16.0 progression reset

Deploy the complete project and rebuild normally. Snapshot protocol is 14: refresh both co-op browsers and create a new room. No dependency or environment changes.

IMPORTANT PLAYER NOTICE: Previously earned couriers are intentionally re-locked (Rook stays available). New unlock/ending counters start fresh; old v1 unlock data is not imported. Completion marks, mastery, collections, field guide and settings remain. Old mid-run checkpoints cannot resume, so finish or abandon old runs before updating. New runs start at the floor-3 finale and deeper campaigns unlock through endings. In co-op the host sets the route; each browser saves its own ending credit.

Nothing was automatically pushed or deployed.


## v0.17.0

Rebuild and deploy the complete project normally; refresh both co-op browsers for matching artwork and audio feedback. Protocol 14 is retained. No dependency or environment changes. v0.16 safe solo checkpoints and earned progression are preserved; no new character reset. New combat accessibility/audio settings are browser-local. Nothing was automatically pushed or deployed.


## v0.17.1
Deploy the complete rebuilt project and refresh both co-op clients to see directional animation. Protocol 14 and current progression are retained. Safe 0.16.0/0.17.0 checkpoints remain accepted. No environment changes or automatic deployment.


## v0.18.0
Deploy the complete rebuilt project and refresh both clients. Protocol 14 is retained, with no dependency/environment changes. Safe checkpoints from 0.16.0 through 0.17.1 remain accepted and progression is preserved. All artwork is embedded; no asset hosting needed. No automatic deployment performed.


## v0.18.1
Deploy the full project and refresh both co-op clients: protocol 15 enforces the shared unique-item rules. No environment or dependency changes. Mobile alpha remains separate. No deployment performed.


## v0.18.2 deployment note

Deploy the complete rebuilt project. Protocol 15 is unchanged from v0.18.1, but both browsers should refresh to receive the same HUD. No new dependency or environment variable is required. Existing supported saves remain subject to validation; checkpoints from the mistakenly labelled 0.20.0 HUD build are accepted. This package has not been deployed automatically.

# Appendix B — Separate mobile and Unity version history

These are distinct development branches. A native source ZIP is not an APK, IPA, compiled Unity project, working crossplay implementation or evidence of device testing. Browser features and release numbers must not be read as native feature parity.

## Mobile browser 0.19.0-alpha.1

Based on browser v0.18.0, not stable v0.19.0. Added one captured pointer per pad, independent movement/fire contacts, diagonal movement, four-direction firing, center dead zones, release/cancellation cleanup and fresh-press requirements after transitions. Added mobile safe-area padding, larger targets and portrait/landscape layouts. It uses isolated mobile-alpha storage with fresh progression, leaving full-game saves untouched. No native wrapper, PWA installation, cloud migration or app-store build was included. Real iOS/Android device validation remained outstanding.

## Unity 0.19.0-unity-alpha.1

First separate native C# foundation: five connected deterministic rooms, basic chasing/ranged enemies, keyboard and two-pad touch input, pause/focus cleanup, damage immunity, win/loss and restart. A Rook-inspired courier starts with three lives. Presentation uses simple shapes and Unity IMGUI. Original bosses, recipes, procedural maps, saves, other couriers and networking were not implemented. Landscape was the initial Android target. Delivered as an importable Assets kit, not a completed port or APK.

## Unity 0.19.0-unity-alpha.2

Unity 6.6 / 6000.6.11f1 workbench with the limited five-room foundation, expanded Mac-to-Android instructions, safer scene setup, reference data and protocol-header diagnostics. The 53 recipe definitions and 55 artwork entries were reference data, not completed native gameplay/rendering. Full content, progression, native saves, artwork, hosting and Android/browser gameplay were not implemented. Unity compilation and device validation were not performed in the delivery environment.

## Unity 0.19.0-unity-alpha.3

Expanded native solo source kit: eight test-selectable couriers, twelve-floor branching runs, larger rooms and following camera, cover/doors/keys, 34 native recipes with effects/icons, inventory and discovery journal, shops, treasure, cafes, contracts, secret entrances and boss rewards. Six simplified enemy types and three repeating boss patterns remained approximations. Added manual cleared-room saves, touch/keyboard input, generated sounds and results.

The replacement alpha3-source-r1 package supplied rendering, input and combat files missing from an earlier unfinished alpha.3 archive; the unfinished archive is not a separate completed release. Full browser parity, all 53 recipes, original progression/mastery, networking and crossplay were not delivered. Source checks were not Unity compilation or device checks.

## Unity 0.19.0-unity-alpha.4

Added website-inspired dark/gold menus and 49 exported website-style raster assets, safe-area-relative portrait/landscape layouts, pad sizing, movement dead zone, rotation/focus pause, hit feedback, attack warnings and reduced motion. Six ordinary boss patterns and four milestone identities remained native approximations. Added optional cleared-room autosave and checksum-validated dual-slot checkpoints with newest-valid selection and previous-checkpoint recovery. Browser and alpha.3 saves were not migrated. The main menu explicitly says MULTIPLAYER — COMING SOON.

## Unity 0.19.0-unity-alpha.5

Reworked touch ownership and transition suppression to avoid a single held contact blocking all fresh input; added a legacy/new-input adapter and mouse-drag testing. Removed the separate Interact button: free pickups collect on contact, nearby purchases/contracts require direct taps, and stairs require leaving/re-entering their trigger after spawning/loading. Added compact original heart/counter HUD, tappable minimap, translucent pads and a website-inspired menu. Added iOS/Xcode setup and acceptance guidance while retaining the Android target. Separate alpha.5 save/settings names do not import alpha.4 checkpoints.

The reported phone movement failure was not reproduced in the delivery environment. These source changes were not a device-confirmed fix; Unity compilation, APK/IPA builds and phone testing remained unrun there.

## Unity 0.20.0-unity-alpha.6 — HUD source candidate

This is the existing native source identifier, intentionally unchanged when the browser release was corrected to 0.18.2. It is not a stable browser 0.20.0 release.

Added kit/cooldown status beside health, recent recipe icons and inventory access, a compact floor map, and boss name/health/attack information in readable screen-space UI rather than inside the scaled world rendering. Removed permanent exploration instructions while retaining contextual pickup text and timed notices. Boss-only space is reserved conditionally. Original heart/counter art, touch pads, safe-area handling and the multiplayer placeholder remain.

The update intentionally retains alpha.5 save/settings names and schema. The same app identifier can therefore reach those saves; a different identifier isolates testing. No migration was added. The user-edited alpha.5 README was preserved verbatim in the new kit's History folder.

Validation: static checks across 13 C# files, resource/package checks, independent touch/interaction models and 132 modeled layout combinations, including conditional boss-strip placement. These do not execute C# or render Unity. Unity compilation, editor tests, Xcode signing, Android/iOS builds and physical-device tests remain unrun in the delivery environment.

## Current native setup reminder

Use a separate Unity 6000.6.11f1 2D project. Import only Assets/KitchenCrawl, never multiple source-kit versions together. For alpha.6, use Kitchen Crawl → Create Alpha6 Scene (Safe), then make that scene the only enabled game scene in the active Build Profile. Preserve your working project/app before importing or installing a candidate.

For Android, install Android Build Support, SDK/NDK and OpenJDK; select Android and build an APK using your own package identifier. For iOS, install iOS Build Support, export a new Xcode project, sign with your own team and test on an iPhone. The host Mac does not make a project iOS-only. Neither platform is device-verified merely because source checks pass.
