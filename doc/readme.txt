Version: 1.8.10-snapshot (xlibs 1.10.2, demonized latest)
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

Every system in this mod is a behaviour GSC designed, or one the engine left unfinished in code. The manifesto documents the source behind each.

Anomaly filled the gap with a random mover, the same weighted pick for every squad, so no squad decides for itself.
AlifePlus builds the full design as a reactive architecture on the current engine, events to causes to consequences, each consequence the cause of the next.

Squads investigate massacres, hunt artefact carriers, claim empty territory, and act on hunger, sleep, and social needs.
Everything that happens to the player happens to NPCs and mutants alike, and every action traces back to a cause, a world state, and a mechanic.

AlifePlus draws on Roadside Picnic and the original STALKER vision, where the Zone runs on its own rules and the actor is another entity inside it.
Each faction acts on its identity. Duty holds ground, Bandits ambush and loot, Loners chase artefacts, Monolith never retreats.
Alignment determines what a faction can do at all, and personality how likely it is to act.

Every action has a systemic cause, and the simulation runs whether you are there or not. Structural invariants make this possible:
- Event-driven contract: nothing runs unless the engine says something happened.
- Physical simulation: consequences use entities already in the simulation, never spawned, teleported, or fabricated.
- Item transfer only: items move between carriers (NPCs, stashes, traders). AlifePlus never invents new section names. Every materialized item is a section the engine knows from vanilla configs.
- Money flows match vanilla: earned selling to traders, spent buying from them. Nothing else moves it.
- Closed economy: what squads loot, trade, and barter reshapes the market you shop at.

What you'll notice:

Reactive responses:
- Squads reroute after nearby combat deaths.
- Scavengers and investigators converge on massacre sites.
- Allies retaliate after a squad wipe.
- Predators close in on wounded targets.
- Same-faction allies rush to help the wounded.
- Outlaws hunt whoever picked up an artefact.

Active opportunities:
- Squads route only to smart terrains with real animation jobs (campfires, shelters, traders, patrols). Idle parking is filtered out.
- AlifePlus fills the smart terrains Anomaly ships with NPCs, so every animpoint, patrol path, and smartcover the game ever wrote finally gets used.
- NPCs walk to stashes to loot, ambush, or fill them with supplies.

Territory and population:
- Stalkers and mutants claim empty areas.
- A conquered area belongs to the winner alone: only their squads respawn there, matched to the region's danger.
- A held area grows into a mini base: service NPCs (trader, barman, mechanic, or medic) plus resident guards, kept manned by the game's own respawn while the hold lasts.
- Conquests decay if nobody holds them.
- Mutants infest lairs and buildings as nests.
- Radiant dispatches weigh tactical sense. A squad that would leave its base undefended by its faction, or pile onto a destination another scripted squad targets, scores low and usually stays.

Alpha mutants:
- A mutant that survives fights is promoted through alpha levels by its kill count.
- Each level raises the damage it deals and lowers the damage it takes, up to +15% and -15% at max level, both configurable and set separately against you and against NPCs.
- An alpha never panics on hit, and its corpse carries the species hide plus extra trophy parts.
- A dust-shimmer particle marks its body, so you read the pack leader on sight. Killing one draws same-species hunters.

Trade and needs:
- Stalkers sell surplus and restock at traders by rank, rookies on basics and provisions, veterans on premium ammo, grenades, repair supplies, and the scope, silencer or launcher that fits their gun.
- Stalkers barter with their own faction at a friendly area, swapping surplus for what they lack, no money: ammo, meds, grenades, attachments, and a spare weapon or armor better than the other carries.
  Ammo and attachments go only to a stalker whose gun takes them.
- Squads loot stashes and hide supplies in them, leaving quest items alone, then head to campfires and bases to eat, rest, heal, and shelter.

Loot claim (protection):
- A kill belongs to whoever made it. NPCs leave your kills, and a squad's kill stays closed to you while an owner is in range with a clear line to the body.
  A wall or distance between them lifts it. Reach for a claimed kill and they warn you off. Now and then you overhear one leave a kill to its owner. Ranges are set per case in MCM.

Loot policy (what a looter keeps):
- A looting NPC keeps only what fits its gear and a fair share of supplies, so the bodies you reach later are not stripped bare. The toggles sit under the Economy menu.

Dynamic jobs:
- Calm stalkers near you smoke, drink, sweep a detector at an anomaly, drill, or spar, picked by their situation, anywhere, not only at a smart terrain slot.

Day/night cycle:
- Stalkers work and trade by day, then rest and sleep at campfires by night.
- Nocturnal predators hunt after dark and hole up in lairs at dawn, while diurnal mutants run the opposite clock.
- Prey scatters when a predator passes through and drifts back once it dies.

---

Example scenario (systemic interaction):

- A stalker on Cordon at dusk spots a stash by the road ("stash" cause). His faction's greed is high enough to take it ("loot" consequence).
- A bandit squad saw it first. They ambush him at the cache ("ambush" consequence).
- The player, heading to the same stash, watches the fight and wipes the bandits as the stalker bleeds out.
- The bodies pull cowardly mutants in from the brush ("massacre" cause, "scavenge" consequence).
- The dead stalker's faction sends a squad to find out what happened ("investigate" consequence).
- A nearby bandit crew catches the wipe call and turns toward the player ("squadkill" cause, "revenge" consequence).
- Loners on a patrol route cross the area and shoot the scavenging mutants ("job" consequence).
- The patrol is tired now ("needs" cause). They head for a campfire to smoke and tell the story ("social" consequence).
- None of it was scripted.
- The player walked into something already in motion.

Example scenario (economy loop):

- A loner squad works an anomaly field and fights off the mutants the noise draws in ("needs" cause, "money" consequence).
  They strip the dead. The loot policy lets each keep only ammo for his own gun and a fair share of supplies, so a body you reach later still holds its gear.
- They walk out with artefacts, parts, and a spare PMM, hungry from the fight, and stop at the nearest campfire to rest by the fire ("hunger" consequence).
- Then on to Sidorovich at Cordon ("supply" consequence). The trade policy has him buy their surplus while they restock AK74 ammo and medkits by rank.
  They sell before buying, so the artefact money pays for the bullets.
- Every loner crew on Cordon lives by the same trade policy, all selling to Sidorovich and all buying rifle rounds and medkits from him.
- Walk into Sidorovich yourself and the market policy makes it show.
  The artefacts and devices those crews sold him sit on his shelf at a premium, gated to your rank, while the ammo and medkits they keep buying have run thin.
- Nothing here is scripted and nothing plays by special rules. The Loners answer to the same loot, trade, and market limits you do, so what they do to their trader is what you find there.

---

What AlifePlus avoids:

A-Life mods often scan the world every frame and take over squads by overwriting engine variables. They swallow crashes silently and accumulate stale state across saves.
The result is poor performance, entity leaks, ghosting, save corruption, and mod conflicts that get worse the longer you play.
AlifePlus avoids these by construction. The framework runs on engine callbacks.
Squads stay engine-owned. Every call is timed and traced. Every bookkeeping entry carries a TTL.

---

Decision system: nothing is purely random.

Every consequence runs through four gates before it commits.
Range narrows the candidates and alignment decides whether the action is allowed at all. Personality decides how likely it is, and world state confirms it still makes sense right now.
Only when all four agree does the squad move.

Range. AlifePlus looks within the squad's awareness.
A squad acts on what it can see, like a stash or empty ground.
Stalkers respond to what they hear over the PDA, like a massacre or a base attack. Mutants hunt what they smell, like corpses and wounded prey.
The distances come from GSC's design documents, checked against real smart terrain spacing across the Anomaly maps.

Alignment. Faction identity decides what is even possible, and the bars are structural, fixed by faction.
Military squads cannot flee and ecologists cannot conquer. Renegades cannot investigate, and outlaws never help the wounded.
Stalker factions follow GSC's principled, self-serving, unprincipled and outlaw axis.
Mutants carry two axes of their own.
A behavioral tier runs cowardly (flesh, zombie, rats), feral (dogs, boars, snork, gigant), predator (bloodsucker, chimera, lurker) and aberrant (controller, burer, poltergeist).
This tier doubles as the food chain, and a day and night axis sends bloodsuckers, psysuckers, lurkers, chimeras, zombies and fractures hunting in the dark.

Personality. Every faction and species carries a trait profile drawn from GSC's AI design documents.
The stalker traits are aggression, greed, survival, perception, territory, relation and discipline, with a shorter set for mutants.
Each consequence reads its relevant traits and turns them into a probability. A fixed floor and ceiling clamp it.
Even a reluctant faction acts sometimes, and an eager one sometimes holds back.
Some traits read inverted, so fleeing keys on low aggression and the timid faction is the one that runs.

World state. The last gate asks the live world, reading smart terrain capacity, ownership, who already controls the squad, time of day, online or offline.
Stale or contradictory state rejects the action. A squad another mod scripted is left alone, and a full smart terrain turns new arrivals away.

---

Features:

Causes and consequences aggregate into hundreds of combinations.

Reactions

  Every world event triggers a response.

  Massacre
    - Scavenge: Cowardly mutants scavenge corpses at the massacre site.
    - Investigate: The victims' faction sends nearby squads to investigate.
    - Loot: Outlaws (Bandit, Renegade, Greh) strip the corpses for weapons and gear.

  SquadKill
    - Revenge: Same-faction squads pursue the killer as it moves.

  BaseKill
    - Support: Nearby friendly squads rush to reinforce the base under attack.
    - Flee: Squads at the base evacuate to the nearest friendly position.

  Alpha
    - Promote: Mutants accumulate kills and level up. An alpha hits harder, resists more, never panics, and drops trophies, and promotion is the gate for AlphaKill hunters.

  AlphaKill
    - Targeted: Same-species mutants on the same level hunt the killer.

  Wounded
    - Hunt: Predator and aberrant mutants sense weakness and close in.
    - Help: Nearby same-faction squads rush to help the wounded.

  Harvest
    - Rob: Nearby outlaws pursue whoever picked up the artefact.
    - Haunt: Aberrant mutants converge on the artefact pickup site.

Opportunities

  A squad sees what is nearby and acts on it.
  A per-squad drive cooldown prevents repeated firing.

  Stash
    - Loot: A stalker squad spots the stash, walks there, and loots it.
    - Ambush: An outlaw squad spots the stash and camps it as bait.
    - Fill: A stalker squad spots the stash and hides supplies inside.

  Territory
    - Area Conquer: Stalker factions take over empty wild camps (Ecologists excluded, mutants use Area Swarm, bases and story camps are never taken).
      The conqueror owns the area alone. It respawns only the winner's squads, matched to the region's danger, and the claim decays over time (MCM configurable).
      Who conquers follows the level's population. Factions with little presence there conquer more, the dominant one less.
      Each faction holds a bounded number of areas per level, so newcomers and underdogs expand first.
    - Area Swarm: Pack and lair mutants take over empty areas the same way, the area spawning only their species while held. Solo bosses and vermin never do.
      Mutants count as one side, swarming more where they are few on a level and less where they already dominate. Decay, cap, and spawn count tune independently in MCM.
    - Area Infest: The same pack and lair species turn dens into nests, and only squads carrying an alpha can do it.
      A nest holds more squads than a swarm, replaces the original spawns entirely until it decays, and a per-level cap limits the spread.
    - Outposts: A conquered area grows into a mini base. On takeover it rolls a plan of service NPCs (up to the MCM count, different roles) and resident guard squads.
      The game's own respawn mans the base and replaces its dead, off screen, at the world's normal pacing, for as long as the area is held.
      A service is a trader, barman, mechanic, or medic of the owning faction. He lives at the area like a resident and carries the standard PDA role icon and a sidearm.
      He spawns rank-and-file and joins the faction market.
      Each sells only its own trade, one block per role in the outpost stock config, and holds a limited money reserve that refills at restock, so selling him loot for cash dries up until then.
      The trader stocks a configurable number of supply tiers below his faction's hub, so field shops never rival the hubs.
    - Decay: When a claim decays the area returns to its original spawns. Resident guards stay behind as ordinary squads.
      A service is undone with the outpost, removed quietly if nobody is around, or demoted to an ordinary stalker in place if you are watching.
    - A taken area stays taken until its claim decays. Nobody conquers, swarms, or nests over a live takeover, and wiping the holders does not flip it.

Needs

  Stalkers have human needs.
  Drives inspired by Maslow-Hull are scored by how long since each was last fulfilled.
  The stalker acts on whichever need has gone longest unmet.
  - Hunger: The stalker walks to a campfire to eat by the fire.
  - Sleep: The stalker walks to a campfire during dormant hours to sleep.
  - Rest: The stalker walks to a campfire to rest.
  - Heal: The stalker walks to a shelter when injured.
  - Shelter: The stalker walks to a safe location when exposed too long.
  - Money: The stalker searches anomaly fields for artefacts or hunts mutant lairs.
  - Supply: The stalker walks to a trader, medic, or mechanic (anyone the game wires as a trader) to sell surplus and restock per a rank-tiered policy.
    Veterans add premium ammo, grenades, and larger consumable bands. Rookies carry basic ammo and standard medkits.
  - Barter: The stalker walks to a same-faction squad and swaps items with a stalker there, no money.
    Each hands over the surplus the other is short on (ammo for equipped weapons, medical supplies, grenades) and a spare weapon, outfit, or helmet worth more than the one the other carries.
    An off-map version travels to a friendly squad on another map. It shares the Supply need, so a stalker restocks whichever is reachable.
  - Job: The stalker guards outposts and checkpoints, explores the Zone, or researches anomalies.
  - Social: The stalker walks to a campfire or base for company.

  Three of these needs reach across the map border.
  Sociable factions like Ecologists, Clear Sky, Freedom and Loners visit another smart terrain for company.
  Greedy ones cross over to restock when no trader is reachable at home, and the curious Ecologists and Clear Sky scout neighboring maps.
  Army, Monolith and Zombified squads never leave their own.
  Their reach grows as you clear the Zone, one map further once X-16 shuts down, another after the Brain Scorcher falls, one more for veteran commanders, all tunable under World > Off-map.
  On modded exes from 2026.10.11 the routes follow the installed maps, Meadow and map packs included.
  A squad that travels settles where it lands and does not come home, and anything stuck out there is cleaned up after a week.

  Reaching the smart terrain is what satisfies the need. Nothing in the squad's inventory is consumed, and combat use of medkits and stims in a firefight is the engine's own, untouched.

Economy

The Zone runs one connected economy, and the faction market connects the last part of it.
Four systems share a single set of category rules, so a stalker's looting, keeping, selling, and stashing all answer to the same limits.
Part of what a faction sells reaches you through its own traders.

  Loot claim. A kill belongs to whoever made it, held while the owner stays near the body.
  The same rule runs three ways, identical for every side: your kills against NPC looters, an NPC squad's kills against you, and rival squads against each other.

  Loot policy. An NPC keeps ammo that fits its own weapons and the highest-value items in each class, then destroys the rest.
  Stalkers carry a working loadout and the bodies you reach are leaner. Long saves stay clear of the loot buildup that drags them down.

  Trade. At a trader a stalker sells his surplus and restocks ammo and supplies by rank, under a profit cap. The same category limits decide what he offloads and what he buys.
  A veteran buys the cheapest scope, silencer or launcher that fits his pistol or rifle, and keeps one for each gun.
  Market. A faction's hub traders briefly stock a bounded sample of what that faction's stalkers recently sold, gated to your rank and priced at a premium.
  The surplus a faction sells reaches you through its own traders, and the ammo and medical supplies it keeps buying run short at them.

Loot Claim

  A kill is reserved for whoever made it, against every other looter, while the owner is near and the claim is fresh.
  An NPC kill belongs to the killer's whole squad, so dropping one stalker does not free the body while his squadmates stand over it.

  The same rule runs in all three directions.
  NPC looters skip a body you killed while you are near it, and once you walk away it becomes fair game.
  A body a stalker squad killed will not open for you while a living member is in range, only a PDA tip naming the owner.
  When the squad is dead or gone, or the claim runs out its hour, it opens like any other.
  A passing stalker will not strip a kill another squad made while that squad is near, so the loot a squad earns stays with it until they leave or fall.

  Companions, zombified killers, and story corpses never hold a claim against you.
  Each direction has its own toggle, range, and duration, 150 m and 1 game hour by default, up to 300 m, under Economy > Loot claim. Turn all three off for plain vanilla looting.

Loot Policy

  An NPC that loots a body keeps only what is useful to it and destroys the rest, so the bodies you reach later are leaner.
  Only the fresh pickup is bounded, the looter's standing gear is left alone.

  He keeps ammo that fits his own pistol or rifle and a capped share of each supply class, a few medkits and bandages, some food and drink, one spare weapon, one outfit and so on.
  Ammo for weapons he does not carry is dropped, and when a class runs over its cap the cheap surplus goes while the highest-value items stay.

  Quest items, story gear, gifts you gave a companion, and equipped weapons and armour are never touched.
  Companions, traders, and named characters are never trimmed at all. The caps live in an editable policy file, the toggle under Economy > Loot policy.

Trade

  AlifePlus runs a category-based buy and sell cycle at every vanilla trader smart terrain, from Sidorovich at Cordon to the Monolith trader in Pripyat.
  It is built on Alundaio's buy/sell core, maintained by Tronex for years, and modernized so modpack items participate automatically.
  A Boomsticks round classifies through its existing engine fields, with no item file edits.

  The policy is a pair of rank blocks, rookie and veteran, each listing categories with a min and max band, and the entry order sets what gets bought first.
  Ammo follows the NPC's real equipped weapons, split into basic and premium grades, so a veteran with an SVD buys 7.62x54R while a rookie with a PM gets plain 9x18.
  The cheapest usable round comes first, and the jammed or damaged rounds a weapon can also chamber are skipped.

  On arrival the stalker first sells everything above his caps at half price, never touching equipped gear, quest items or player gifts.
  Then he buys back up to his minimums with the cash he made.
  Rookies stock basics, veterans add premium rounds and grenades, and their shots hit you with the real armor piercing of those rounds.
  Veterans also buy the scope, silencer or launcher that fits their own gun.
  A profit cap, 5000 RU by default, limits what an NPC can net per visit, and anything above it returns to the trader.
  He buys at most 5 items per visit by default, ammo first. An empty stalker restocks over several trips.

  This closes the in-Zone economy loop. NPCs harvest anomaly fields and hunt mutants. They loot and fill stashes.
  The surplus turns into cash at the next trader visit, and the cash funds the ammo the next firefight burns through.
  It is the same loop the player walks, running for everyone.

Market

  In vanilla a trader's stock is fixed, set by his own config and refilled to that same list every restock. Nothing his faction's stalkers do at his counter ever changes what you can buy.
  The faction market connects the two for the first time. What a faction's stalkers sell and buy at their own traders now shapes what you find on his shelf, both directions, within bounds.

  When a hub trader restocks, the items his faction's stalkers recently sold turn up in stock, rank-gated and premium-priced, gone after a short window.
  Every staple those stalkers keep buying runs short in his fresh stock, from ammo and medical to grenades, food, drink, and repair parts.

  Nothing is transferred. The stock is wiped and respawned each restock, so what appears is a fresh copy, capped at what the faction really trades.
  The market reads two bounded lists per faction, recent sales and recent buys, and moves no goods of its own.

  The sell-out thins the drained staples, each type rolling its own share each restock, so the shelf comes up short by a different amount every time.
  A low floor leaves the last few of a type on the shelf, a high ceiling can strip it bare, and a faction that barely trades keeps full stock.
  Rookies see common goods, veterans the artefacts and devices a faction is bleeding.
  Each item shows once, at one trader, at several times value, five by default, and different traders carry different stock.
  A nearby stalker may call it out on the PDA when a trader takes in something rich or runs dry.
  Premium, condition, the min and max sell-out, and the item lists sit under Economy then Faction market. Off restores vanilla stock.

Instincts

  Mutants have instincts.
  Drives are scored by deprivation, the same way as stalker needs.
  Scatter is binary and triggered by predator proximity.
  The mutant acts on its strongest unmet instinct.
  - Scatter: Prey and lower-tier mutants scatter when they see a higher-tier predator within eye range.
    The food chain runs cowardly -> feral -> predator -> aberrant, with each tier fleeing all higher tiers.
    Squads relocate to the nearest smart terrain with no higher-tier threats.
  - Feed: Mutants move to open territory during active hours, where predators and prey meet on shared hunting grounds.
  - Slumber: Mutants return to rest locations during dormant hours: cowardly in fields, feral and predator in lairs, predator and aberrant in buildings.
  - Roam: Mutants wander to a different territory or lair during active hours.
  - Pack: Pack animals move toward smart terrains where same-faction squads are present.

Flavor

Dynamic Jobs

  A calm stalker near you takes a short job where he stands, then goes back to his routine.
  Vanilla hands out jobs only through smart terrain slots, a fixed pose at a fixed spot. A Duty soldier does push-ups only where a level designer scripted it.
  Dynamic jobs free the same states from the slot. Any stalker qualifies, in camp, on patrol, or walking a route, and his situation picks the job.
  The universal jobs are a smoke, a drink, the PDA, binoculars, folded arms, and a guard stance.
  Within 30 m of an artefact anomaly he sweeps a detector or searches the ground. With a mutant within 60 m he turns wary.
  A squad leader gives orders and a squad laughs and spars. Army, Duty, Mercenaries, and Monolith drill. Bandits and renegades sway drunk.
  A walker stops for the job and walks on after. The system skips a stalker who is running, crouching, wounded, talking, or alert.
  An enemy or danger ends the job at once. Every job is a state from GSC's own state library, played through the state manager the vanilla schemes use.
  One bounded scan of the stalkers near you runs at most once every 20 seconds, measured under 0.03 ms per second.

News: PDA radio gossip from the simulation

  Squad activity turns into radio chatter on your PDA.
  Every dispatched consequence, like a squad sent to investigate a massacre or claim ground, is written to a session log with the commander, faction, species, and location frozen at that moment.
  On a randomized interval a composer picks one recent entry and broadcasts it through Anomaly's news channel. No story is ever told twice.

  Every consequence ships with a pool of voices, hearsay, eyewitness, survivor, tracker, and a named report crediting the commander, so the same event reads differently each time it is told.

  Only events from your current level pass, old ones are dropped, and a scope setting picks whose stories you hear, your faction, allies, or the whole Zone.
  The speaker's faction is the radio channel, so Monolith, Army, Greh, and ISG chatter stays member-only.
  The vanilla rules still hold, so emissions and psi-storms silence the radio and the PDA message cap applies.

  You also overhear nearby stalkers between runs, first person on the local feed: one resupplying or offloading a haul at a trader, passing a gun to a squadmate, stripping a body.
  These lines are immediate and local, apart from the delayed radio gossip above.

  Sample radio lines:
    Story going round a Free stalkers crew bedded down at Rookie Village a few hours ago after a long march.
    Watched the last Bandit guns walk out of Trailer Camp before Military came in through the wire.

Day/Night Cycle sets the world clock.

  The day and night cycle gates which causes fire. Stalker needs and mutant instincts only run during the species' active phase. Sleep and shelter run only in dormant hours.
  Nocturnal species are bloodsuckers, lurkers, chimeras, zombies, and fractures. Everything else is diurnal.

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
If another mod already patches the same engine scripts, disable this mod's chase and anomaly-fix patches before installing.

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
- siski, ZHOPA, and any renamed clone - unauthorized copies of AlifePlus and xlibs code, so the same systems load twice and corrupt state (DMCA'd off ModDB and GitHub).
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
Everything else coexists, as long as it extends X-Ray and Anomaly and never overrides them.

---

Requirements:
- Anomaly 1.5.3
- Modded exes: themrdemonized 20250908 or newer, or AOEngine v0.5.2 or newer. The full feature set needs the latest demonized build. A feature needing a newer one is inactive or reduced on older exes.
- xlibs (https://www.moddb.com/mods/stalker-anomaly/addons/xlibs-1001)
- MCM

Update check:
On the first save load of each game launch, the mod asks GitHub during the loading screen whether a newer release is out. It needs xlibs 1.10.1 or newer.
A newer version shows at the foot of its MCM page, and in a PDA message once a day. Check for update in the Development tab asks right away, whenever you want.
GitHub sees your IP address and the names of the mods it checks. Each request carries only the mod's name and the word xlibs, with no save data, settings or player name.

---

Configuration:

Each cause and consequence is a module you can turn on or off through MCM.
Gameplay actions (trade, stash looting, supply trader visits) each have their own toggles and tunable values: chances, cooldowns, thresholds, quantities, rate limits, and budgets.
Log level runs silent, warning, or full tracing, with pathing, performance timing, and PDA map markers.

The Development page holds the reset controls.
Reset ALL to Defaults restores every setting to factory state and takes effect on the first click.
Reset ALL to Stateless Defaults restores factory state, then disables trade, item consumption, stash fill, stash loot, smart ownership, and alpha creature modifications.
AlifePlus dispatch and travel still run. Use the stateless preset on installs where another mod owns those systems.

Suggested values, set by hand, with every cause budget set to the same value:
  Calm Zone: A-Life Rate 4, cause budgets 5, Consequence budget 1, Global consequence rate limit 2
  Defaults: A-Life Rate 5, cause budgets 20, Consequence budget 2, Global consequence rate limit 5
  Chaotic: A-Life Rate 20, cause budgets 30, Consequence budget 5, Global consequence rate limit 15

---

FAQ:

Does it work with other A-Life mods?
  AlifePlus has no known incompatibilities with warfare or AI addons.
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
