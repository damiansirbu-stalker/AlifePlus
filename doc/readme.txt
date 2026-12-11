Version: 1.8.11-snapshot (xlibs 1.10.2, demonized latest)
- Changelog: https://github.com/damiansirbu-stalker/AlifePlus/blob/main/doc/changelog
- Health: https://damiansirbu-stalker.github.io/AlifePlus/health/
- JitProfiler: https://damiansirbu-stalker.github.io/AlifePlus/jitprofiler/
- Bugs: https://github.com/damiansirbu-stalker/AlifePlus/issues
- Russian / На русском: https://github.com/damiansirbu-stalker/AlifePlus/blob/main/doc/readme_ru.txt
- Manifesto: https://github.com/damiansirbu-stalker/AlifePlus/blob/main/doc/manifesto.md

---
Alife mods:
  AlifePlus: https://www.moddb.com/mods/stalker-anomaly/addons/alifeplus-v1-0-01
  AlifeTactics: https://www.moddb.com/mods/stalker-anomaly/addons/alifetactics
  AlifeBalance: https://www.moddb.com/mods/stalker-anomaly/addons/alifebalance
  AlifeGuard: https://www.moddb.com/mods/stalker-anomaly/addons/alifeguard-1001
Diegetic mods:
  DiegeticControl: https://www.moddb.com/mods/stalker-anomaly/addons/diegeticcontrol
  DiegeticAmbience
  DiegeticDread
Tools:
  JitProfiler: https://www.moddb.com/mods/stalker-anomaly/addons/jitprofiler
Libraries:
  xlibs: https://www.moddb.com/mods/stalker-anomaly/addons/xlibs-1001
Engines:
  X-Ray Monolith: https://github.com/themrdemonized/xray-monolith/pulls?q=is%3Apr+author%3Adamiansirbu+is%3Amerged
  OpenXRay: https://github.com/OpenXRay/xray-16/pulls?q=is%3Apr+author%3Adamiansirbu+is%3Amerged
  IX-Ray: https://github.com/ixray-team/ixray-1.6-stcop/commits/develop?author=damiansirbu
Dependents:
  COMPASS: https://github.com/Crimento/COMPASS
  Nemesis Spawn System: https://github.com/SirEndet/Nemesis-Spawn-System
  Word of Mouth: https://www.moddb.com/mods/stalker-anomaly/addons/word-of-mouth
Integrations:
  Warfare (erepb): https://www.moddb.com/mods/stalker-anomaly/addons/warfare-alife-overhaul-new
  Homestead: https://www.moddb.com/mods/stalker-anomaly/addons/homestead-stalker-settlement-builder
  Stealth Overhaul: https://github.com/Alex-leon1594/Stealth_Overhaul_Reworked
  TALKER: https://www.moddb.com/mods/stalker-anomaly/addons/talker-ai-powered-npc-dialogue-beta
  Factions of the Zone: https://github.com/devinhorowitz/factionsofthezone
  Anomaly Radios Extended: https://www.moddb.com/mods/stalker-anomaly/addons/anomaly-radios-extended-full-remaster-152
Collaborations:
  xAGNA: https://www.moddb.com/mods/stalker-anomaly/addons/xagna

[ Hero image: alifeplus-hero.gif - squads react across the Zone ]

My work is free and open source, ships in most modpacks, and integrates with established projects.
An organized group copies my work, defames, impersonates and review-bombs me across platforms.
You can help with a review, a rating, a proper bug report, or a coffee on Ko-fi: https://ko-fi.com/damiansirbu

Every release is stable, and a new one can add whole systems or move their settings.
After every update, open Development in MCM and reset every setting to its default.

You are not special.

AlifePlus implements GSC's original A-Life, the design in their own documents.
Only a fraction ever shipped. The rest sits in the engine source as stubs and commented-out code, with the architect's own notes to finish it.

Anomaly filled the gap with a random mover, the same weighted pick for every squad, so no squad decides for itself.
AlifePlus builds the full design as a reactive architecture on the current engine, events to causes to consequences, each consequence the cause of the next.

Squads investigate massacres, hunt artefact carriers, claim empty territory, and act on hunger, sleep, and social needs.
Everything that happens to the player happens to NPCs and mutants alike, and every action traces back to a cause, a world state, and a mechanic.

AlifePlus draws on Roadside Picnic and the original STALKER vision, where the Zone runs on its own rules and the actor is another entity inside it.
Each faction acts on its identity. Duty holds ground, Bandits ambush and loot, Loners chase artefacts, Monolith never retreats.
Alignment determines what a faction can do at all, and personality how likely it is to act.

Every action has a systemic cause, and the simulation runs whether you are there or not. Structural invariants make this possible:
- Event-driven contract: nothing runs unless the engine says something happened.
- Physical simulation guarantee: consequences use entities already in the simulation, never spawned, teleported, or fabricated.
- Item transfer only: items move between carriers (NPCs, stashes, traders). AlifePlus never invents new section names. Every materialized item is a section the engine knows from vanilla configs.
- Money flows match vanilla: earned selling to traders, spent buying from them. Nothing else moves it.
- Closed economy: what squads loot, trade, and barter reshapes the market you shop at.

---

Example scenario (systemic interaction):

- A stalker on Cordon at dusk spots a stash by the road. His faction's greed is high enough to take it ("Stash Loot").
- A bandit crew saw it first. They ambush him at the cache ("Stash Ambush").
- The player, heading to the same stash, watches the fight and wipes the bandits as the stalker bleeds out.
- The bodies pull cowardly mutants in from the brush ("Massacre" cause, "Scavenge" consequence).
- The dead stalker's faction sends a group to find out what happened ("Investigate" consequence).
- A nearby bandit crew catches the wipe call and turns toward the player ("Squadkill" cause, "Revenge" consequence).
- Loners scouting the area cross the site and shoot the scavenging mutants ("Job Explore").
- They are due for company now ("Needs" cause). They head for a campfire to smoke and tell the story ("Social Campfire").
- None of it was scripted.
- The player walked into something already in motion.

Example scenario (economy loop):

- A loner crew works an anomaly field and fights off the mutants the noise draws in ("Needs" cause, "Money Harvest").
  They strip the dead. The loot policy lets each keep only ammo for his own gun and a fair share of supplies, so a body you reach later still holds its gear.
- They walk out with artefacts, parts, and a spare PMM, hungry from the fight, and stop at the nearest campfire to eat by the fire ("Hunger Campfire").
- Then on to Sidorovich at Cordon ("Supply Trader"). The trade policy has him buy their surplus while they restock AK74 ammo and medkits by rank.
  They sell before buying, so the artefact money pays for the bullets.
- Every loner crew that trades with Sidorovich while you are around lives by the same policy, selling him their finds and buying rifle rounds and medkits.
- Walk into Sidorovich yourself and the market policy makes it show.
  The artefacts and devices those crews sold him sit on his shelf at a premium, gated to your rank, while the ammo and medkits they keep buying have run thin.
- Nothing here is scripted and nothing plays by special rules. The Loners answer to the same loot, trade, and market limits you do, so what they do to their trader is what you find there.

---

What AlifePlus avoids:

A-Life mods often scan the world every frame and take over squads by overwriting engine variables. They swallow crashes silently and accumulate stale state across saves.
The result is poor performance, entity leaks, ghosting, save corruption, and mod conflicts that get worse the longer you play.
AlifePlus is a reactive architecture by design, acting only when an engine callback reports an event, and it leaves every squad in the hands of the engine.
It traces every flow it runs and hides no error, with each record it carries across your saves held under a cap or cleared when it expires or its owner dies.

---

Decision system: nothing is purely random.

Each response is weighed before anyone moves, in turn against his range of sight, radio or scent, his faction's rules, the chance his nature gives, the world's state and tactical sense.
Factions follow GSC's principled, self-serving, unprincipled and outlaw axis, which keeps soldiers from fleeing and ecologists from conquering, and GSC's trait profiles set each chance.
A move that empties his camp of his faction, or crowds a place others head for, is less likely.

---

Systems

Framework

Framework paces the Zone, sharing every minute's turns between your map and the rest, and it leaves alone any stalker or mutant that another mod already drives.

World

Off-map

Off-map sends stalkers across map borders to trade, visit and scout, the sociable and curious most, to settle where they arrive, while the Army, Monolith and Zombified stay home.
Their reach grows once X-16 shuts down, again when the Brain Scorcher falls and for a veteran leader, on routes that follow your installed maps, map packs included.

Emissions

In an emission or a psi storm, stalkers AlifePlus moves near you take shelter with no new orders until it ends, and outpost residents walk to cover and back.

Territory

Conquest: stalker factions take empty camps, never a camp where a trader, medic or mechanic works, the weakest on a map expanding most, and only the winner respawns there, matched to its danger.
A held camp grows into an outpost with a trader, barman, mechanic or medic and its guards, and only when the hold decays does the camp return to its old spawns.
Swarm: pack and lair mutants take empty ground the same way and spawn only their kind there, swarming most where they are few, and lone bosses and vermin never swarm.
Infest: a pack led by an alpha turns its den into a nest, which holds more mutants than a swarm and replaces the spawns the area had until the nest decays.

Creatures

Alpha: a mutant that keeps on killing rises in level, hitting harder, shrugging off more damage and carrying more trophy parts with each one, and it never flees when hurt.

Economy

Loot claim: a kill belongs to whoever made it, and a passing stalker no longer strips the body you dropped. The rule runs the same in every direction, with no privilege for you.
A kill holds while anyone on its side sees the body and hostiles hold none, a PDA tip warns you off, and now and then you overhear a stalker leave a kill to its owner.

Loot policy: a looting stalker keeps ammo for his guns, the best of each kind and an attachment per gun, and discards the rest, where vanilla let him hoard it all.
Worn gear, quest items and your gifts are never touched, and long saves stay clear of loot buildup.

Trade: in vanilla NPC trade is almost dead, because only stalkers posted at a few trader camps ever sell, only items on a fixed list, and they buy only ammo for their best gun.
Now a stalker walks to a trader when he needs to resupply, sells what he has too much of, and with that money buys ammo for the guns he carries, medkits and food.
A veteran also buys grenades, armour-piercing rounds and a scope or silencer that fits his gun, and the rounds and medkits a modpack adds trade like any other.

Barter: a stalker short of supplies seeks out one of his faction, and each hands the other what he lacks from his surplus, with no money changing hands.
Ammo goes only to a gun that fires it, a better spare gun, outfit or helmet changes hands, and a group restocks wherever it can, even across the map border.

Market: a trader's shelf is no longer a fixed list of goods, and what a faction's stalkers sell turns up at its hub traders for a while, at a premium price.
The ammo, medkits and food they keep buying run short there, each trader stocks different goods, and the higher your rank, the pricier the goods he offers you.

News

News: what stalkers really did on your map reaches your PDA from a living stalker, as hearsay, a witness, a survivor or a report naming the leader, and each line says who, what and where.
Monolith, Army, Sin and ISG talk only to their members, and near you, you overhear stalkers restocking, passing a gun or stripping a body, and a trader's rich find or empty shelf.

Causes and consequences

Each response can start another. A massacre draws investigators, and a wiped patrol draws revenge.
Stalkers go only where a real job waits for them, and every campfire, animpoint, patrol path and smartcover the game ships finally sees real use in play.

Reactions:
Alpha: a mutant that keeps killing is promoted, as Creatures describes.
Alphakill: mutants of the alpha's kind near the kill chase its killer wherever he goes.
Massacre: cowardly mutants scavenge the bodies, the victims' faction sends stalkers to look into it, and outlaws strip the corpses for weapons and gear.
Squadkill: stalkers of the dead men's faction chase the killer for revenge wherever he goes.
Basekill: friends rush to a base under attack, and its residents flee to another of their bases.
Wounded: predators close in on the weak, and stalkers of his faction rush to help.
Harvest: hostile outlaws chase whoever took an artefact, and aberrant mutants gather where it lay.

Opportunities:
Area: empty ground draws stalkers to conquer it and mutant packs to swarm it, and a pack led by an alpha turns its den into a nest, as Territory describes.
Stash: a stalker who spots a stash loots it or fills it with his surplus, always leaving quest items alone, and outlaws camp it to ambush the next looter.

Instincts:
Prey scatters when it smells a stronger predator, in the order cowardly, feral, predator, aberrant, and it drifts back to its ground once that predator is dead.
Bloodsuckers and other night hunters feed, roam and join their kin after dark and hole up by day, other mutants the reverse, each sleeping in a field, lair or building by kind.

Needs:
A stalker acts on the need gone longest unmet. Hunger, sleep and rest take him to a campfire, healing to a shelter, and nightfall indoors or to a fire.
By day, money sends him to an anomaly field for artefacts or a lair for trophies, supplies to a trader or a friend to barter with, and work to guard a post, scout or study an anomaly.
Company takes him to a campfire or a base, and supplies, work or company can lead to another map.

Flavor

Dynamic jobs: a calm stalker near you, in camp, on patrol or mid-walk, takes a short job where he stands. Many of the jobs are animations the game carries and vanilla never plays.
He smokes, drinks, checks his PDA or scans with binoculars, and near an anomaly he sweeps a detector or probes the ground, while a mutant nearby makes him wary.
A leader gives orders as his men laugh and spar, Duty, Army, Mercenary and Monolith soldiers salute, squat and do push-ups, and bandits sway drunk until danger ends it.

---

For developers and advanced users:

Architecture:

AlifePlus reworks the signal layer itself.
Where Anomaly and the X-Ray engine offered no signal, AlifePlus added it.
It added a squad-change callback the engine never had, a healing callback the vanilla scripts never fired, and engine additions contributed upstream to the modded exes.
The result is a framework where every action begins with something that really happened in the world.

- The radiant pipeline fires on real squad events.
  AlifePlus watches every squad in the Zone and reacts when one actually did something, a move, a smart-terrain change, or an online or offline switch.
  Quiet squads only fill the spare slots so everyone still gets a turn.
  The A-Life Rate and Ratio settings decide how many events per minute and how they split between your map and the background maps.
  Each event passes a budget and protection gate, then the registered causes try it in shuffled order until one publishes.
- The reactive pipeline listens to engine events that already mean something happened, a death, a healing, an item picked up or used.
  Every registered cause evaluates the event independently, so a single event can set off several consequences.
- The simulation itself stays the engine's. The simulation board still owns squad routing and tracks each squad's location.
  AlifePlus sets a single destination override for one squad and clears it on release.
- Territory conquest and infestation rebuild from vanilla configs on every load. A scanner re-applies them and lets expired ones decay.
- Underneath sits xlibs, an API wrapping the X-Ray engine, built and validated against the engine's C++ source.

Animations, gulag, GOAP: the engine's own chain

AlifePlus chooses the destination and hands the squad to the engine.
From there the engine's own chain takes over. The gulag gives each arriving NPC a job from the smart terrain's catalog.
The scheme system loads the behavior that job points to, and the GOAP planner runs it.
AlifePlus works with that pipeline.
Before sending anyone, each cause asks the engine which smart terrains can actually host the activity, reading the same job catalog the gulag reads, with the same preconditions.
Whatever jobs vanilla Anomaly or a modpack like EFP or Zona ships, the check covers them.
Anomaly carries a deep animation catalog that vanilla rarely shows, because most smart terrains never get occupied.
AlifePlus fills those smart terrains, and every animpoint, patrol path and smartcover the game ever shipped finally runs in play.

Off-map travel works under the hood.

The trip itself is real. The engine walks the squad across the level border, and the smart terrain at the other end gives it work like any local squad. AlifePlus decides only who goes and where.
While squads are on the road, every smart terrain keeps an accurate count of who is stationed there, so a destination never looks fuller or emptier than it really is.
If a smart terrain turns out to have no work for the whole squad, at arrival or later, the squad returns to ordinary A-Life.
When picking a smart terrain on another map, AlifePlus relies only on what the engine truly knows about distant places, which is who owns them and what kind of place they are.

Vanilla fixes:

AlifePlus corrects three long-standing vanilla Anomaly A-Life bugs.
All three are wrapped, so they layer cleanly on any base game or modpack and go inert where a modpack already fixes the same thing.

- Squad chase. Vanilla cannot point one offline squad at another as a moving target.
  AlifePlus rebuilds the pursuit as the target moves, so NPC-versus-NPC and NPC-versus-player chases track its real position.
- Smart terrain squad count. When the engine moves a scripted squad between smart terrains, vanilla forgets to update that terrain's squad count.
  Capacity checks then drift, and a terrain can read as full when it is not. AlifePlus keeps the count correct for every squad move, its own and the engine's.
- Squad spawn crash. Vanilla's create_squad has no guard for an unspawnable squad section, so a respawn that names a missing section crashes the game.
  AlifePlus rejects a missing section, or a smart with an invalid spawn position, and skips the spawn safely.

These patches are global and affect every squad, not only AlifePlus's.

How It's Built:

The code and patterns are original, built on best practices from the best STALKER modders and on hands-on reverse-engineering of X-Ray and the Anomaly scripts.
The design stays engine-native and minimal, with event-native pub/sub not polling, work spread across frames via deferred queues and rate limiters, and per-level caches replacing world scans.
Raycasting and range math are hand-written and load-tested live, on X-Ray's standards and flags.
Where scripting hits an engine limit, the fix is made in X-Ray itself, in the modded exes.
Performance is the first invariant. Every flow stays under 2ms or the build rewrites or drops it, profiled continuously with JitProfiler and hand-tested on unoptimized, single-threaded exes.
Each mod carries OpenTelemetry-style tracing and performance monitoring, spanning world events and every flow, gated by the log level, which skips the tracing work when it is off.
Every commit runs the full pipeline locally and in CI, with luacheck, a custom STALKER selene build, and a load test that runs every script on engine stubs.
Rule layers then check Lua practice, engine truth, conventions, contracts, release, security and docs, and a grade gate fails the build on any code or security finding.
Every rate, threshold and toggle sits in MCM or LTX with nothing hard-coded, and any engine value a mod writes stays within engine bounds, which keeps every save loadable.
It needs only X-Ray and the shared xlibs rulebook beneath it, which gives every mod in the family the same protection, distances, faction logic and combat reads.
It depends on no other mod, the author's other mods included.
See the Health and JitProfiler links up top for every test and smoke result, and for the mod's real CPU and allocation cost, measured in a live game session.

---

Compatibility:
Depends only on xlibs. Install and uninstall mid-save work. Tested: Anomaly 1.5.3, GAMMA, EFP, Zona, Forgotten Zone.
Drop:
- Clash Routing and Alife Pathing manager (CRAP) - it overwrites the squad targets AlifePlus owns to force random squads into fights, and keeps those squads always online.
- Cypret's SafeSpawn - it force-toggles NPC online-switching and sweeps alife on every level change, fighting the AlifePlus squad and online-state handling.
  A save while it hides stalkers leaves them 200m under the map.
- Unofficial bridge or synergy patches for AlifePlus - they cause instability and save corruption.
- siski, ZHOPA, and any renamed clone - unauthorized copies of AlifePlus and xlibs code, so the same systems load twice and corrupt state.
- Any older or modpack-bundled copy of AlifePlus, such as GAMMA's integrated Alife Plus - the same mod loaded twice, so run only the current release of AlifePlus.
Avoid:
- NPC Loot Claim, NPC Loot Claim Remade - they intercept the looting of a claimed corpse themselves, so both mods fight over who owns the loot of the same kill.
- NPC Stop Looting Dead Bodies, and any anti-loot mod - they block NPC looting.
Change:
- Autolooter, Interaction Dot Marks, and any remote auto-loot mod - turn off their remote-transfer option. It bypasses the claim veto, while opening a claimed corpse is already blocked.
- Vanilla NPC loot distance (Options, Gameplay, General) - set it to 0, the claim replaces it.
- Useful Idiots (its MCM) - turn off no-NPC-looting, on by default in GAMMA, which blocks all non-companion looting so nothing feeds trade or the market.
  Turn off Surges kill companions, on by default outside GAMMA, which hides your companions from AlifePlus while an emission or a psi storm kills unsheltered NPCs.
Interferes:
- Better A-Life Overhaul 1.4.4 and older - its own squad driving and offline combat resolution, with no warfare ownership flag, so AlifePlus routes squads it is already driving.
  A squad under both takes orders from both.
- Oleh's Weapons Sounds Tweaks and Fixes (GAMMA) - its shot sounds let NPCs hear an unsilenced rifle from about 5 m and a silenced one from about 100 m, the reverse of vanilla.
  A silencer a veteran buys makes him easier for other NPCs to hear.
Coexists:
- More Aggressive NPC Looting (on by default in EFP) - NPCs keep looting while you stand nearby, and more corpses count as lootable. The loot claim and the inventory bounds apply on top.
- Warfare A-Life Overhaul (Vintar0 via the ownership flag, erepb via the integration API), current Better A-Life Overhaul - AlifePlus recognizes their squads and never routes them.
- GAMMA Ballistics Overhaul, Actor Damage Balancer - both scale the hit power instead of replacing it, so AP's alpha damage modifier survives into final damage.
- New Levels - AlifePlus knows its Promzona, Grimwood, Town Yuzhniy and Bunker A1 maps, their campfires, traders and danger (needs xlibs 1.10.2).
Everything else coexists, as long as it extends X-Ray and Anomaly and never overrides them.

---

Requirements:
- Anomaly 1.5.3
- Modded exes: themrdemonized 20250908 or newer, or AOEngine v0.5.2 or newer. The full feature set needs the latest demonized build. A feature needing a newer one is inactive or reduced on older exes.
- xlibs (https://www.moddb.com/mods/stalker-anomaly/addons/xlibs-1001)
- MCM

Update check:
On the first save load of each game launch, the mod asks GitHub during the loading screen whether a newer release is out. It needs xlibs 1.10.1 or newer.
A newer version shows at the foot of its MCM page. Check for updates at launch in the Development tab turns the check off, and Check for update asks right away, whenever you want.
GitHub sees your IP address and the names of the mods it checks. Each request carries only the mod's name and the word xlibs, with no save data, settings or player name.

---

Configuration:

Each cause and consequence is a module you can turn on or off through MCM.
Gameplay actions (trade, stash looting, supply trader visits) each have their own toggles and tunable values: chances, cooldowns, thresholds, quantities, rate limits, and budgets.
Log level runs silent, warning, or full tracing, with pathing, performance timing, and PDA map markers.

The Development page holds the reset controls.
Reset all restores every setting to factory state and takes effect on the first click.
Reset stateless restores factory state, then disables trade, item consumption, stash fill, stash loot, smart ownership, and alpha creature modifications.
AlifePlus dispatch and travel still run. Use the stateless preset on installs where another mod owns those systems.

Suggested values, set by hand, with every cause budget set to the same value:
  Calm Zone: A-Life Rate 4, cause budgets 5, Consequence budget 1, Global budget 2
  Defaults: A-Life Rate 5, cause budgets 20, Consequence budget 2, Global budget 5
  Chaotic: A-Life Rate 20, cause budgets 30, Consequence budget 5, Global budget 15

---

FAQ:

Does it work with other A-Life mods?
  Warfare and combat AI mods coexist with it, and Compatibility lists the known conflicts.
  It will conflict behavior-wise with mods that script squads heavily.
  Integrators: see integration.md for the ap_api reference and examples.

Do I need offline combat enabled?
  No. The engine setting (alife/general/offline_combat, default full) is independent of AlifePlus.
  Leave it at the default, since it drives the offscreen faction attrition most modpacks rely on. Turning it down produces fewer combat events while AlifePlus keeps generating the rest.

---

Known Issues:
Map markers are debug-only and may glitch on some versions. Each marker shows the squad commander, so the stalker actually running the action may be a different squad member.

---

Localization:
The mod includes English and Russian translations.

Credits:
- Altogolik: support, ideas, and source materials
- Stalker_Boss: Russian translation
- gwalls: English copyediting
- Muratovnik: fixes and bug reports
- Alundaio and Tronex: the NPC trade core that AlifePlus trade builds on

---

Usage and License:
  Modpacks: allowed and encouraged. Keep the readme and license files.
  Addons, patches, integrations: allowed. Credit "AlifePlus by Damian Sirbu" visibly on your mod page.
  Reproducing the implementation in other software: not allowed, even with credit.
  The full license is in the LICENSE file and on GitHub.

Diagnostics and reporting:
Every release goes through careful engineering and testing, but bugs can still slip through.
To report one, reproduce with debug logging on, and the world log where the mod has one.
First rule this mod out: reproduce with it off, then on.
The cleanest test is this mod alone on vanilla and xlibs.
Send the traces to my Anomaly Discord thread: https://discord.com/channels/456765861953536020/1512539453791670402
Join the server first through the Anomaly Discord invite: https://discord.gg/c4RuJNs
Or file a defect with the same information on GitHub: https://github.com/damiansirbu-stalker/AlifePlus/issues
Attach xray.log, the mod log, the engine build, the modlist, and the load order.
For deep technical details and mechanisms, check the architecture docs on GitHub.

Tags: alife, emergent, reactive, radiant, event-driven, sandbox-economy, dynamic-territory, gsc-documents, unscripted, offline, stalker2, engine-native, performance, save-safe, reverse-engineering
