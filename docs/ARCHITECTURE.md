# Technical architecture blueprint (v2.0)

This blueprint defines the Roblox service hierarchy, server-authoritative gameplay systems, RemoteEvent contracts, and player DataStore schema.

## 1. Roblox service and folder hierarchy

```text
Workspace/
├── Map/
│   ├── Terrain_Forest/          # Mid-Ring woods, paths, ambient props
│   ├── CenterCrater/            # Wave spawn points, MVP BillboardGui, Red Drop zones
│   └── CrateDropNodes/          # Pre-placed safe landing points (Blue & Red)
├── Outposts/                    # 6 to 8 Surface Plot templates (Outpost_1 .. Outpost_8)
│   └── Outpost_N/
│       ├── BunkerDoor/          # Animated exterior door + ProximityPrompt
│       ├── ExteriorFuseBox/     # Damageable/tamperable Fuse Box (Tag: FuseBox)
│       ├── NightLever/          # Personal 99 Nights trigger
│       ├── ShieldDomePart/      # Toggleable forcefield sphere
│       ├── BuildPads/           # Surface turret/wall/trap/alarm pad slots
│       └── SpawnAnchor/         # Exit teleport destination CFrame
├── BunkersOffMap/               # Isolated flat interior grid at Y = -500 (spaced 300 studs apart)
│   └── BunkerSlot_N/
│       ├── Floor1/              # Generator, Armory, RestingSpot, RepairStation, Line1, VaultSocket_1
│       ├── Floor2/              # Locked until Floor 2 Keycard; Line2, VaultSocket_2
│       ├── Floor3/              # Locked until Floor 3 Keycard; Line3 + Polisher, VaultSocket_3
│       ├── ExitDoor/            # Interior return trigger
│       └── EntryAnchor/         # Entry teleport destination CFrame
└── ActiveEntities/              # Runtime spawned Ores, Zombies, SupplyCrates, DroppedBags

ReplicatedStorage/
├── Shared/
│   ├── Config/                  # StagesConfig, OreConfig, DefenseConfig, RaidConfig, WaveConfig
│   ├── Types.luau               # Shared Luau type definitions
│   └── Assets/                  # Cloned Meshes, VFX, SFX templates
└── Remotes/                     # Strictly typed RemoteEvents & RemoteFunctions

ServerScriptService/
├── Core/
│   ├── DataService.luau         # ProfileStore/DataStore wrapper + offline/autosave
│   ├── PlotAssignmentService.luau # Pairs Player -> Outpost_N + BunkerSlot_N
│   └── BunkerTeleportService.luau # Validates access, plays door anim, fires fade, teleports
├── Systems/
│   ├── OreFactoryService.luau   # Dropper spawners, Flatter/Furnace/Polisher/Seller hooks, 1.5x AFK
│   ├── PowerGridService.luau    # Tracks Generator power state; toggles Turrets/Lasers/BlastDoor/Belts
│   ├── RaidService.luau         # Fuse Box damage, Alarm alerts, Vault Minigame, Loot Bag & Shield Dome
│   ├── VaultService.luau        # Movable Vault socket swapping & Vault Room laser binding
│   ├── DefenseService.luau      # Turret targeting (Zombies + Raiders), Traps, Repair Station tick
│   ├── ServerClockService.luau  # 5-min loop: CENTER_WAVE -> CRATE_WINDOW -> SANDBOX_DOWNTIME
│   ├── PersonalNightService.luau # Threat Lever Nights 1 to 20 + Checkpoints + Bosses
│   └── CombatService.luau       # Server-validated weapon fire, PvP zone rules, bag drop on death

StarterPlayer/StarterPlayerScripts/
└── Controllers/
    ├── TransitionController.luau # Plays 0.4s hatch fade & door audio on Bunker teleport
    ├── HudController.luau        # TopBar, Currency, Alarm banner, AFK badge, Shield timer
    ├── MinigameController.luau   # Vault Cracking timing UI + input submission
    ├── WeaponController.luau     # PC + Mobile aim/fire input
    └── LocalVfxController.luau   # Client-side smooth Ore movement, sparks, turret tracers
```

## 2. Critical technical systems

### Off-map bunker teleport architecture

- **Spatial separation.** Place `BunkerSlot_1` through `BunkerSlot_8` at `Y = -500` with `X = slotIndex * 300` and `Z = 0`. Enclose each slot in a sealed concrete shell so players cannot see neighboring bunkers or the skybox.
- **Teleport sequence (`BunkerTeleportService`).**
  1. A player interacts with `Outpost_N/BunkerDoor` or `BunkerSlot_N/ExitDoor`.
  2. The server validates access. Access succeeds when `player == Owner`, when `Outpost_N` is in `POWER_OUTAGE` (breached), or when `player` is exiting an interior bunker.
  3. The server plays a 0.35s door-open tween and fires `RE_BunkerTransition(true)` to that client.
  4. The client fades the screen to black or a hatch graphic for 0.2s. The server sets `HumanoidRootPart.CFrame = TargetAnchor.CFrame`. The client fades back in over 0.2s.
  5. **StreamingEnabled compatibility.** Call `player:RequestStreamAroundAsync(TargetAnchor.Position)` immediately before setting the CFrame so mobile clients do not fall through unloaded bunker floors.

### Power grid dependency graph (`PowerGridService`)

Each Outpost and Bunker pair maintains two authoritative state values: `IsPowered` and `OutageEndTime`.

When `ExteriorFuseBox` HP hits `0`:

- The server sets `IsPowered = false` and broadcasts the change with `Outpost_N:SetAttribute("IsPowered", false)`.
- `DefenseService` halts Minigun, Missile, and Cannon targeting and pauses Repair Station ticks.
- `OreFactoryService` pauses Droppers and Conveyor velocity.
- `VaultService` disables `LaserGrid` kill and block parts and opens `BlastDoor`.
- `BunkerTeleportService` unlocks the exterior `BunkerDoor` for non-owners.
- `RaidService` fires `RE_RaidAlarm` to the owner if the Alarm is built.

### Movable Vault architecture (`VaultService`)

- Each Bunker contains three pre-wired Vault Rooms (`VaultSocket_1`, `VaultSocket_2`, `VaultSocket_3`). Each room has its own `BlastDoor` and `LaserGrid` frame.
- Only the room matching `playerData.ActiveVaultFloor` activates its Vault model, Blast Door lock, and Laser Grid emitters.
- Moving the Vault requires `IsPowered == true`, zero active raiders inside `BunkerSlot_N`, and an unlocked target floor.

### Ore performance optimization (mobile 60 FPS)

- Cap active physical Ore parts per bunker at `MAX_ORES_PER_BUNKER = 40`.
- When high-stage droppers would exceed the cap, merge excess Ores into a single higher-value Compressed Ore part with a floating value tag instead of spawning hundreds of physics parts.
- Move Ores with anchored CFrame or `LinearVelocity` updates on the server using lightweight hitboxes, or use `CollectionService` conveyor zones with collision groups where `Ore` collides only with `Conveyor` and `MachineTrigger`, never with `Players`.

## 3. Core RemoteEvent and RemoteFunction contracts

| Remote | Direction | Purpose and server validation |
| --- | --- | --- |
| `RE_RequestBunkerDoor` | Client to Server | Triggers door animation and off-map teleport. Server checks Owner or `POWER_OUTAGE`. |
| `RE_BunkerTransition` | Server to Client | Plays the 0.4s shutter and fade UI during teleport. |
| `RE_RequestUpgradeStage` | Client to Server | Upgrades a machine or defense Stage. Server checks Gold, Night Shards, and prerequisites. |
| `RE_MoveVault` | Client to Server | Relocates Vault to Floor 1, 2, or 3. Server blocks during raids or outages. |
| `RE_VaultMinigameEvent` | Bi-directional | Server sends seed and zone targets. Client submits hit timestamps. Server validates timing window and spawns the Loot Bag. |
| `RE_RaidAlarm` | Server to Client | Triggers red banner, siren SFX, and intruder `Highlight` on the owner's client. |
| `RE_ToggleRestingSpot` | Client to Server | Verifies the player is seated in the Resting Spot and toggles the `1.5x` Ore production state. |
| `RE_TriggerNightLever` | Client to Server | Starts the owner's next personal Night wave. Blocked during an active raid or active wave. |
| `RE_WeaponFire` | Client to Server | Runs server raycast verification and routes damage to PvP zones, Fuse Boxes, or Zombies. |

## 4. DataStore schema (player profile)

```json
{
	"Version": 2,
	"Currencies": {
		"Gold": 250,
		"NightShards": 0,
		"OverclockChips": 0
	},
	"Progression": {
		"HighestNightCheckpoint": 0,
		"UnlockedFloors": [1],
		"ActiveVaultFloor": 1,
		"StarterShieldRemaining": 900
	},
	"OutsideDefenses": {
		"WallStage": 0,
		"MinigunStages": [0, 0],
		"MissileStages": [0],
		"CannonStages": [0],
		"HasAlarm": false,
		"TrapCount": { "Landmine": 0, "Spike": 0 }
	},
	"InsideBunker": {
		"GeneratorStage": 1,
		"VaultStage": 1,
		"RepairStationStage": 0,
		"LaserBlastStage": 0,
		"HasRestingSpot": false,
		"HasArmory": false,
		"Lines": {
			"Floor1": { "Dropper": 1, "Conveyor": 1, "Flatter": 0, "Furnace": 0 },
			"Floor2": { "Dropper": 0, "Conveyor": 0, "Flatter": 0, "Furnace": 0 },
			"Floor3": { "Dropper": 0, "Conveyor": 0, "Flatter": 0, "Furnace": 0, "Polisher": 0 }
		}
	},
	"Armory": {
		"OwnedWeapons": ["Pistol"],
		"EquippedWeapon": "Pistol"
	},
	"Meta": {
		"LastLogoutUnix": 0
	}
}
```
