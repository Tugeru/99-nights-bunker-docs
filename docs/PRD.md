# Product requirements document: 99 Nights Bunker & Outpost (v2.0)

| Field | Value |
| --- | --- |
| Status | Draft v2.0 (Raiding, Ore Pipeline, and Off-Map Bunker revision) |
| Platform | Roblox (Mobile and PC parity, 6 to 8 players per server) |
| Genre | Persistent survival tycoon and base-raiding PvPvE sandbox |
| PM hub | GitHub Issues and [99 Nights Bunker & Outpost Project](https://github.com/users/Tugeru/projects/5) |

## 1. Product vision and core pillars

**Elevator pitch.** *99 Nights Bunker & Outpost* is a persistent Roblox survival-raiding tycoon. Players fortify a dark-forest military outpost, build a multi-floor underground ore-refining bunker, defend a movable Gold Vault from rival raiders, and opt into server-wide zombie hordes and contested Supply Crates.

### The four core pillars

1. **Ore-to-Gold tycoon line.** Players scale a visible factory inside a multi-floor bunker (`Miner Dropper -> Flatter Machine -> Furnace -> Polisher / Gem Infuser -> Seller`) using **Stages** (upgrade tiers) to generate Gold. A **Resting Spot** grants 1.5x Ore production for AFK momentum.
2. **Tactical base defense and raiding.** Exterior **Walls** house a vulnerable **Generator Fuse Box**. Rival players can sabotage power to disable turrets, laser grids, and blast doors, breach the bunker, locate the **Movable Vault**, crack it through a timed minigame for a capped percentage of Gold, and carry a slowed Loot Bag home.
3. **Anti-grief guardrails.** **Alarms** expose fuse tampering immediately, **Repair Stations** heal structures over time, and **Shield Domes** activate automatically after raids and for new players so nobody gets chain-farmed.
4. **Optional world events.** A 5-minute server clock alternates **Optional Co-op Center Zombie Waves** with **Contested Supply Crates** between waves. This draws players out of their bases without forcing builders into combat.

## 2. World architecture and off-map bunker flow

### Three-ring surface map

1. **Outer ring (6 to 8 private Outposts).** Each player owns a clearing with perimeter **Walls**, **Turrets** (Minigun, Missile, Cannon), **Traps** (Landmines and Spike Traps), a **Shield Dome**, a **Bunker Entrance Door**, and an **Exterior Generator Fuse Box**.
2. **Mid ring (The Dark Woods).** Contains ambient trees, scrap, sightlines between outposts, and Blue (standard) Supply Drop zones.
3. **Center (The Crater).** A ruined military hub that hosts **Optional Center Zombie Waves** and Red (high-tier) Supply Drops.

### Off-map bunker entry and transition

To avoid heavy terrain sculpting and allow clean 3-floor vertical expansion, all Bunker interiors sit in an isolated off-map coordinate grid that is invisible from the surface map.

- **Entry flow.** The player approaches the Bunker Door, the door-open animation plays, a 0.4s bunker-hatch fade masks the transfer, and the character teleports inside their assigned off-map Bunker Floor 1.
- **Exit flow.** The player interacts with the interior Exit Door, sees the transition, and teleports outside their Outpost entrance.
- **Raid breach flow.** When a rival destroys the exterior Fuse Box, the Bunker Door sparks open. Raiders use the same door transition to enter the owner's Bunker and must exit back through that door while carrying the Loot Bag to escape.

## 3. Core gameplay loops

### Loop A: the first 90 seconds (zero-text onboarding)

1. **0:00 to 0:25.** The player spawns inside a starter-shielded Outpost clearing. Glowing arrows guide the player through the Bunker Door into Floor 1.
2. **0:25 to 0:55.** The player steps on free starter pads to place **Generator (Stage 1)**, **Miner Dropper (Stage 1)**, **Conveyor Belt (Stage 1)**, and **Seller**. Raw Ores drop, move along the belt, and turn into Gold that flows into the **Vault**.
3. **0:55 to 1:30.** The player exits to the surface, pulls the **Night 1 Threat Lever** (or places Stage 1 Wall and Minigun Turret), kills 4 slow zombies for **Night Shards**, and unlocks the **Flatter Machine** to raise Ore value.

### Loop B: the 5-minute server clock (optional waves and crates)

| Phase | Duration | Mode | Gameplay beat |
| --- | --- | --- | --- |
| 1. Center Horde (Optional) | 2:00 | PvE co-op | A siren sounds at Center Crater. Players opt in to fight scaled zombies for **Night Shards** and MVP Weapon Blueprints. Base builders stay home safely. |
| 2. Supply Drop Window | 1:30 | PvP contested | Fifteen seconds after the wave, a plane drops 1 or 2 **Supply Crates** (Blue in Mid Ring, Red in Center). Players contest the 5-second crack timer and carry the Relic Pack to their Outpost for **Overclock Chips** and Gold bursts. |
| 3. Bunker and Raid Window | 1:30 | Sandbox | No world event runs. Players spend earnings on Bunker **Stages**, relocate their **Movable Vault**, pull personal **99 Nights** levers, or raid unshielded rivals. |

### Loop C: personal 99 Nights progression (Threat Lever)

- Players pull their Outpost **Night Lever** whenever they want to push personal milestones from Night 1 through Night 99 (MVP ships Nights 1 to 20).
- Every 5th Night is a **Checkpoint and Blood Moon** granting 2x Night Shards. Every 10th Night is a **Boss Night** that drops a **Floor Keycard** to unlock Bunker Floor 2 and Floor 3.
- Failing a Night wave resets the player to their last 5-Night Checkpoint with zero loss of Bunker machines, Vault Gold, or weapons.

## 4. Feature matrix: upgradables (Stages) and defenses

### Outside defenses (surface Outpost)

| Structure | Upgrade type | Function |
| --- | --- | --- |
| Wall + Fuse Box | Stages 1 to 5 | Perimeter barrier enclosing the Outpost. Holds the exterior **Generator Fuse Box** that raiders must sabotage to breach the entrance. |
| Minigun Turret | Stages 1 to 5 | High fire-rate suppression against fast zombies and sprinting raiders. Powered by the Bunker Generator. |
| Missile Turret | Stages 1 to 5 | Splash-damage rockets effective against grouped zombies and armored enemies or raiders. Powered by the Generator. |
| Cannon | Stages 1 to 5 | Heavy single-target knockback shots that stagger Bosses and slow Loot Bag carriers. Powered by the Generator. |
| Landmines / Spike Traps | Placeable / Stages | Cheap, hidden, single-use traps until rearmed manually or by the Repair Station. |
| Alarm | Single / Upgraded | Detects intruders in the perimeter, triggers an immediate loud siren and HUD alert to the owner on Fuse Box tampering, and highlights the intruder. |
| Shield Dome | Automatic / Timed | Temporary energy barrier blocking all raids and fuse tampering after a raid ends, during new-player onboarding, or during grace windows. |

### Inside upgradables (off-map 3-floor Bunker)

| Machine or feature | Floor | Upgrade type | Function |
| --- | --- | --- | --- |
| Generator | Floor 1 | Stages 1 to 5 | Power source for turrets, conveyors, Laser Grid, and Blast Door. Higher Stages increase Fuse Box HP and reduce outage duration. |
| Vault (Movable) | Floor 1, 2, or 3 | Stages 1 to 5 | Stores the player's Gold. The owner can relocate it to any Vault Socket on any unlocked floor. Higher Stages raise cracking difficulty and lower stolen percentage. |
| Miner Dropper | Floors 1 to 3 | Stages 1 to 5 | Spawns **Raw Ores** (primary Gold source) onto belts. |
| Conveyor Belt | Floors 1 to 3 | Stages 1 to 5 | Moves Ores through the factory. Higher Stages increase belt speed. |
| Flatter Machine | Floors 1 to 3 | Stages 1 to 5 | Compresses Raw Ore into **Squared Ore** for a value multiplier. |
| Furnace | Floors 1 to 3 | Stages 1 to 5 | Melts Squared Ore into **Refined Bars** for a larger value multiplier (`Dropper -> Flatter -> Furnace -> Seller`). |
| Seller | Floors 1 to 3 | Base / Auto | Converts Ores and Bars into **Gold** and deposits it directly into the Vault. |
| Armory Locker | Floor 1 | Unlocks | Stores and equips unlocked guns, melee tools, armor, and raid gear (C4 and Crowbar). |
| Resting Spot (AFK Room) | Floor 1 | Single / Decor | Sitting or entering activates AFK mode, granting a **1.5x Ore production multiplier** across all droppers. |
| Laser Grid and Blast Door | Vault Room | Stages 1 to 3 | Seals and protects the active Vault room. Switches off automatically if exterior Fuse Box sabotage downs the Generator. |
| Repair Station | Floor 1 | Stages 1 to 3 | Passively repairs damaged exterior Walls and Turrets and auto-rearms triggered Landmines and Spike Traps over time. |
| Floor 2 Expansion | Floor 2 | Unlock (Gold / Keycard) | Adds production bays for additional Miner lines and a second Vault Socket location. |
| Floor 3 Expansion | Floor 3 | Unlock (Gold / Keycard) | Late-game high-security floor with a Vault Socket and space for the Polisher / Gem Infuser. |
| Polisher / Gem Infuser | Floor 3 | Stages 1 to 5 | Late-game processor after the Furnace that rolls a chance to turn Bars into rare **Gem-Infused Bars** with high value and glowing VFX. |

## 5. Base raiding mechanics and guardrails

1. **Power sabotage.** A raider approaches a target Outpost's exterior **Generator Fuse Box** and damages or tampers with it. If the owner built an **Alarm**, an immediate siren and HUD banner alert the owner anywhere on the map and mark the intruder through walls for 15 seconds. Destroying the Fuse Box triggers a **Power Outage** lasting 50s to 30s depending on Generator Stage (45s to 30s from Stage 2 upward). All exterior Turrets shut off, the Bunker Entry Door breaches open, conveyors pause, and the interior **Laser Grid and Blast Door** disable.
2. **Infiltration and Vault hunt.** The raider enters the Bunker through the breached door transition and searches Floors 1 to 3 to locate where the owner placed the **Movable Vault**.
3. **Vault cracking minigame.** The raider interacts with the Vault to start a timed skill-check minigame (8 to 10 seconds, 3 to 5 timing zones). Success steals a capped percentage of Vault Gold (12% to 20%, capped per raid) and straps a heavy **Loot Bag** onto the raider's back (`-20%` walk speed and a live glowing beacon).
4. **Extraction and recovery.** The raider must exit the Bunker door to the surface and sprint to their own Outpost to bank the bag. If the owner or a third-party player kills the raider before extraction, the bag drops. The owner recovers **100%** of the stolen Gold immediately by touching the dropped bag.
5. **Post-raid Shield Dome.** When the raid ends (bag extracted, raider killed, or outage timer expired), the victim's **Shield Dome** activates for **10 minutes**, blocking all raids while the defender recovers and upgrades.

## 6. User stories (MVP acceptance criteria)

- **US-01 (Seamless Bunker entry).** As a player, I can open my Bunker Door, see a clean animation and transition, and teleport into my off-map Bunker interior with zero camera glitches.
- **US-02 (Ore factory feedback).** As a builder, I can watch Raw Ores transform through my `Dropper -> Flatter -> Furnace -> Seller` pipeline (and Floor 3 `Polisher / Gem Infuser`) and see Gold stack in my Vault.
- **US-03 (AFK incentive).** As a player taking a short break, I can enter my Bunker's **Resting Spot** to boost Ore production by **1.5x** while my Repair Station and defenses maintain my Outpost.
- **US-04 (Movable Vault strategy).** As a defender, I can relocate my Vault between Floor 1, Floor 2, and Floor 3 sockets so raiders cannot predict its exact room.
- **US-05 (Power sabotage and raid).** As a raider, I can sabotage an unshielded rival's exterior Fuse Box to disable their turrets and Laser Grid, breach their bunker, complete the Vault Cracking minigame, and haul a slowed Loot Bag home for a percentage of their Gold.
- **US-06 (Fair defense and anti-farming).** As a raided player, my Alarm warns me when my Fuse Box is touched, I can kill the slowed raider to recover 100% of my Gold, and my Shield Dome protects me for 10 minutes afterward.
- **US-07 (Optional waves and crates).** As a player, I can join optional Center Zombie Waves for Night Shards, contest Supply Crates that drop between waves, or skip both to focus on my Bunker and personal 99 Nights lever.

## 7. MVP scope (v0.1, Nights 1 to 20)

### In scope (v0.1)

- **Off-map Bunker system.** 6 to 8 isolated Bunker slots supporting Floors 1 to 3 with animated door entry and exit transitions.
- **Full Ore production line.** Miner Dropper, Conveyor Belt, Flatter Machine, Furnace, Seller (Floors 1 and 2), and Polisher / Gem Infuser (Floor 3).
- **Core inside upgradables.** Generator (Stages 1 to 3), Movable Vault (3 floor sockets), Armory Locker (3 weapons), Resting Spot (1.5x AFK), Laser Grid and Blast Door, and Repair Station.
- **Core outside defenses.** Wall and Exterior Fuse Box (Stages 1 to 3), Minigun Turret, Missile Turret, Cannon, Landmines and Spike Traps, Alarm, and Shield Dome.
- **Raiding loop.** Fuse sabotage, Power Outage state, Vault Cracking minigame, slowed Loot Bag extraction and recovery, and 10-minute post-raid Shield Dome.
- **World and survival loop.** 5-minute Server Clock (`Optional Center Wave -> In-Between Supply Crate -> Sandbox`), Personal Night Lever (Nights 1 to 20, 3 Zombie types, and Night 10 and Night 20 Bosses).
- **Persistence and launch monetization.** DataStore saves (all Stages, Vault location, Gold and Night Shards, Night checkpoint) plus Auto-Collect, 2x Gold, and Mega Drop monetization hooks.

### Out of scope (post-MVP, v0.2+)

- Nights 21 to 99 and additional Bosses or Biomes
- Prestige resets and Trading Plaza
- Drivable vehicles and co-op shared plots
- Cosmetic Bunker Theme packs
