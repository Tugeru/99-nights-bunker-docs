# Mechanics and economy specification (v2.0)

All values in this document are the authoritative baseline for `ReplicatedStorage/Shared/Config/`.

## 1. Currency architecture

The game uses three currencies with distinct sources, sinks, and raid rules.

| Currency | Source | Primary sink | Stealable in raids? |
| --- | --- | --- | --- |
| Gold | Ore pipeline (`Seller`), Loot Bags, Supply Crates | All machine Stages, outside defenses, Floors 2 and 3, traps, Repair Station | Yes (capped percentage from Vault only) |
| Night Shards | Personal 99 Nights Lever waves, optional Center Hordes, Bosses | Armory Locker weapons and armor, high-tier turret unlocks, Floor Keycards | No (100% safe) |
| Overclock Chips | Contested Supply Crates between waves, Boss drops | Slotted into Generator, Droppers, or Furnaces for +25% speed or raid utility | No (100% safe) |

## 2. Ore processing pipeline math

Production line order: `Miner Dropper -> Conveyor Belt -> Flatter Machine -> Furnace -> (Floor 3: Polisher / Gem Infuser) -> Seller`.

### Transformation multipliers

Each machine along the conveyor transforms the ore mesh and multiplies its Gold value.

| Stage in line | Visual transformation | Value multiplier | Cumulative value (base 10 Gold Ore) |
| --- | --- | --- | --- |
| Raw Ore (Dropper) | Rough rocky nugget | `1.0x` | 10 Gold |
| Squared Ore (Flatter) | Compressed metallic cube | `1.5x` | 15 Gold |
| Refined Bar (Furnace) | Glowing smelted gold ingot | `2.5x` | 37.5 Gold |
| Gem-Infused Bar (Floor 3 Polisher) | Crystalline sparkling rare ingot on proc | `4.0x` (normal Polisher `1.5x`) | 56.25 Gold (normal), 150 Gold (rare proc) |

### Resting Spot (AFK room) formula

When the owner sits in or enters the Resting Spot zone, the server applies the AFK production boost:

- `EffectiveDropInterval = BaseDropInterval / 1.5`, which equals 1.5x Ore production across all active Miner Droppers.
- Entering AFK mode displays the HUD indicator `AFK BOOST ACTIVE: 1.5x ORE`.
- The boost pauses automatically if the Generator loses power.

### Core inside machine Stage scaling (Stages 1 to 5)

MVP v0.1 enables Stages 1 to 3. Stages 4 and 5 unlock through config flags for v0.2.

| Machine | Stage 1 | Stage 2 | Stage 3 | Stage 4 | Stage 5 |
| --- | --- | --- | --- | --- | --- |
| Miner Dropper (Base Ore Value / Interval) | 10G / 3.0s | 25G / 2.6s | 60G / 2.2s | 140G / 1.8s | 320G / 1.4s |
| Conveyor Belt (Speed in studs/sec) | 8 | 12 | 16 | 22 | 30 |
| Flatter Machine (Bonus Mult) | 1.5x | 1.75x | 2.0x | 2.3x | 2.6x |
| Furnace (Bonus Mult) | 2.5x | 2.8x | 3.2x | 3.6x | 4.2x |
| Polisher / Gem Infuser (Floor 3 Rare Proc %) | 12% | 18% | 25% | 32% | 40% |
| Generator (Fuse Box HP / Outage Duration) | 250 HP / 50s | 450 HP / 45s | 750 HP / 40s | 1200 HP / 35s | 1800 HP / 30s |
| Vault (Stolen % / Crack Sweet-Spots) | 20% / 3 | 18% / 3 | 16% / 4 | 14% / 4 | 12% / 5 |

## 3. Outside defense specifications

### Turrets and walls (Stages 1 to 3 MVP)

| Defense | Role | Stage 1 stats | Stage 2 stats | Stage 3 stats | Power dependent? |
| --- | --- | --- | --- | --- | --- |
| Wall + Gate | Perimeter HP | 600 HP | 1,400 HP | 3,000 HP | Gate lock uses Power |
| Minigun Turret | Fast single-target | 8 dmg @ 6/sec | 14 dmg @ 7/sec | 24 dmg @ 8/sec | Yes |
| Missile Turret | AoE splash (12 stud) | 45 dmg / 3.5s | 85 dmg / 3.0s | 150 dmg / 2.5s | Yes |
| Cannon | Heavy knockback | 70 dmg / 2.5s | 130 dmg / 2.2s | 220 dmg / 1.8s | Yes |

### Utility and passive defenses

- **Landmines and Spike Traps.** Both use a translucent low-profile mesh for enemies and remain clearly marked for the owner. A Landmine deals 60 AoE damage with a brief stagger and is single-use until rearmed. A Spike Trap deals 35 damage with a 3-second 40% slow and is single-use until rearmed. Players rearm spent traps manually for a small Gold fee or let the Repair Station auto-rearm them for free every 30s, 20s, or 10s at Repair Station Stages 1, 2, and 3.
- **Alarm.** The Alarm triggers when a rival damages or tampers with the Fuse Box, or when a hostile player enters the Wall perimeter. It plays a loud siren at both the Outpost and the Bunker, sends a flashing HUD notification to the owner anywhere on the map, and applies a red `Highlight` outline to the intruder through walls for 15 seconds.
- **Repair Station (Floor 1).** The Repair Station heals damaged surface Walls and Turrets by `2%`, `4%`, or `7%` of max HP per second at Stages 1, 2, and 3. Healing pauses during an active Power Outage. Outside active combat, the Repair Station also auto-rearms spent Landmines and Spike Traps.

## 4. Base raiding state machine and rules

### Power sabotage (Exterior Fuse Box)

The Exterior Fuse Box sits on the exterior wall next to the Outpost gate.

- **Blocked conditions.** Sabotage is blocked while the owner has an active Shield Dome or an active personal 99 Nights wave. This prevents simultaneous zombie and player attacks.
- **Sabotage action.** A raider shoots or hits the Fuse Box, or holds `E` for 5 seconds to sabotage it with a crowbar.
- **Power outage state (`POWER_OUTAGE`).** When Fuse Box HP reaches `0`, the server runs these steps:
  1. Power shuts off for `OutageDuration` (50s at Generator Stage 1, decreasing to 30s at Stage 5).
  2. Minigun, Missile, and Cannon Turrets, the interior Laser Grid, the interior Blast Door, Conveyors, Droppers, and the Repair Station shut off.
  3. The Bunker Entry Door unlocks with sparking VFX so raiders can trigger the bunker entry transition.
  4. Power returns automatically when the outage timer ends, or earlier if the owner holds `E` on the Generator for 3 seconds to reboot it. When power returns, the Blast Door and Laser Grid re-engage, and any raiders still inside must fight out through the exit.

### Vault cracking and Loot Bag extraction

1. **Movable Vault rules.** While the bunker is not under a Power Outage, the owner can click **Relocate Vault** in Bunker Edit Mode to snap the Vault into any unlocked Vault Socket (one on Floor 1, one on Floor 2, and one on Floor 3). The Laser Grid and Blast Door relocate automatically to protect the active Vault Room.
2. **Cracking minigame.** A raider interacts with the exposed Vault to start an 8 to 10 second circular or horizontal timing minigame with 3 to 5 green hit zones, scaled by Vault Stage. Hitting a zone adds 25% to 35% progress. Missing plays an audio clank, pings the owner's HUD, and adds 1.5 seconds. Taking damage from a player interrupts the minigame.
3. **Steal cap formula.** The server calculates stolen Gold with `StolenGold = min(OwnerVaultGold * VaultStealPercent, RaidMaxCapByOwnerFloor)`. A successful raid takes 12% to 20% of Vault Gold up to the floor cap, creating real risk without wiping a player's progress.
4. **Carry and recovery.** Cracking the Vault spawns a glowing Loot Bag on the raider's back. While carrying the bag, the raider receives `-20%` WalkSpeed, `-15%` JumpPower, a live overhead beacon visible to the owner, and disabled recall or fast-travel. The raider must exit through the Bunker door to the surface and touch their own Outpost pad or Bunker door to bank `StolenGold`. If the raider dies before banking, the Loot Bag drops on the ground for 45 seconds. If the original owner touches the dropped bag, 100% of the stolen Gold returns to their Vault immediately. If another rival touches it, that rival picks up the bag and inherits the debuffs.

### Shield Dome protection rules

| Trigger | Shield duration | Notes |
| --- | --- | --- |
| New player onboarding | 15 minutes | Gives new players time to build Floor 1 and Stage 1 defenses. |
| Post-raid activation | 10 minutes | Triggers automatically the instant a raid ends, whether the defender wins or loses. |
| Voluntary raid cancel | Immediate removal | If a shielded player attacks another player's Fuse Box, their own Shield Dome drops immediately after a confirmation prompt. |

## 5. Server clock: optional waves and contested crates

The server runs a continuous 5:00 loop across three phases:

1. **`CENTER_WAVE` (2:00, optional PvE co-op).** Zombie count and HP scale only by the number of players inside the Center Crater (`ParticipantCount`). Zombies drop instanced Night Shards, and the top 3 damage dealers earn an MVP bonus chest containing Gold and Weapon Blueprints. Players who remain in their Bunker or Outpost take no penalty.
2. **`CRATE_WINDOW` (1:30, contested PvP).** Fifteen seconds after `CENTER_WAVE` ends, a cargo plane drops 1 Blue Crate (1 to 3 players) or 1 Red Crate and 1 Blue Crate (4 to 8 players). PvP activates inside the red flare ring. A 5-second interact claims the Relic Pack (`-15%` WalkSpeed and an overhead beacon), which the carrier extracts to their Outpost for Overclock Chips and a Gold burst. The flare also attracts 4 fast stray zombies to disrupt dominant players.
3. **`SANDBOX_DOWNTIME` (1:30, build, raid, and personal nights).** No world event runs during this window. Players spend Gold on upgrades, relocate their Vault, pull personal Night Levers, or raid unshielded rivals.

## 6. Night 1 to 20 progression and floor unlock milestones

| Milestone | Unlock and reward | Expected playtime |
| --- | --- | --- |
| Minute 1 to 3 | Floor 1 starter line (`Dropper -> Conveyor -> Seller`), Night 1 clear | 0 to 3 min |
| Minute 5 to 10 | Flatter Machine, Furnace, Wall Stage 1, Minigun Turret, Alarm, Resting Spot | 5 to 10 min |
| Night 5 (Blood Moon) | Checkpoint 1, Shotgun unlock in Armory, Landmines and Spike Traps | 12 to 18 min |
| Night 10 Boss (Timber Golem) | Drops Floor 2 Keycard, unlocks Missile Turret and Laser Grid / Blast Door | 20 to 30 min |
| Night 15 (Blood Moon) | Checkpoint 3, Assault Rifle unlock, Cannon, and Repair Station | 35 to 45 min |
| Night 20 Boss (Armored Juggernaut) | Drops Floor 3 Keycard, unlocks Polisher / Gem Infuser | 50 to 65 min |
