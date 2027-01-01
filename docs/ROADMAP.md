# Execution roadmap and GitHub Project management blueprint

> [!IMPORTANT]
> Build and playtest the entire gameplay loop in **Greybox** (colored Roblox Parts) during Phases 1 and 2 before importing final Blender meshes or polished Figma UI. Verify core mechanics before visuals.

## Phase 1: Greybox core loop and off-map bunker (Week 1)

Goal: ship a playable greybox where players enter their off-map bunker, generate Gold through Ores, and complete a full raid cycle.

- [ ] Set up Studio place hierarchy (`Map`, `Outposts`, `BunkersOffMap` at `Y = -500`) and `Config/` modules.
- [ ] Build `PlotAssignmentService` and `BunkerTeleportService` (door animation, 0.4s fade, and `RequestStreamAroundAsync`).
- [ ] Build `OreFactoryService`: `Miner Dropper -> Conveyor -> Flatter -> Furnace -> Seller` depositing Gold into `Vault`, plus `Resting Spot` (1.5x AFK boost).
- [ ] Build `PowerGridService` and exterior `FuseBox`: destroying the Fuse Box disables conveyors, turrets, and Laser Grid / Blast Door, and opens the Bunker Door for raiders.
- [ ] Build `RaidService` MVP: timed Vault Cracking minigame, capped percentage theft, slowed Loot Bag carry and extraction, kill-to-recover, and 10-minute post-raid `Shield Dome`.

## Phase 2: Defenses, multi-floor progression, and world events (Week 2)

Goal: complete the Night 1 to 20 progression, 5-minute server clock, and 3-floor bunker loop.

- [ ] Implement all outside defenses: `Wall` (Stages), `Minigun`, `Missile`, `Cannon`, hidden single-use `Landmines` and `Spike Traps`, `Alarm` (HUD ping and `Highlight`), and interior `Repair Station`.
- [ ] Implement `VaultService` (`Movable Vault` swapping across Floor 1, Floor 2, and Floor 3 sockets) and Floor 3 `Polisher / Gem Infuser` rare proc logic.
- [ ] Implement `Armory Locker` (Pistol, Shotgun, Rifle) and `CombatService` (PC and Mobile controls).
- [ ] Build `ServerClockService`: 5-minute rhythm (`Optional Center Horde -> In-Between Supply Crates -> Sandbox`).
- [ ] Build `PersonalNightService`: Threat Lever Nights 1 to 20, 5-Night Checkpoints, and Night 10 and Night 20 Bosses dropping Floor Keycards.
- [ ] Wire `DataService` persistence and the 4-hour Offline Yield summary popup.

## Phase 3: Blender MCP 3D pass, Figma UI, and feedback polish (Week 3)

Goal: replace all greybox placeholders with stylized assets and clear audio and visual feedback.

- [ ] Model and import all Surface Defenses and Bunker Machines through Blender MCP following [docs/ART_UI_SPEC.md](ART_UI_SPEC.md) budgets and bottom-center pivots.
- [ ] Generate 2D icons with Image Gen, assemble HUD, Minigame, Armory, and Alarm layouts in Figma MCP, and implement responsive Roblox UI.
- [ ] Add audio and visual feedback: Flatter smash animation and crunch SFX, Furnace glow and sizzle, Gem Infuser sparkle burst, Alarm siren, Fuse Box sparks, Shield Dome hum, and hitmarkers.

## Phase 4: Multiplayer stress test, balancing, and soft launch (Week 4)

Goal: validate retention, close raid exploits, and ship v0.1.

- [ ] Run a 6 to 8 player closed playtest verifying simultaneous raids, Center Hordes, Supply Crates, and off-map teleport stability on low-end mobile devices.
- [ ] Tune Stage costs, Ore multipliers, Turret DPS, and Fuse Box HP in `Config/` using playtest telemetry.
- [ ] Integrate the launch monetization trio (`Auto-Collect`, `2x Gold`, `Trigger Mega Drop`).
- [ ] Publish the v0.1 soft launch and track Onboarding Completion (80% target) and Average Session Length (12+ min target).

## GitHub Issues and GitHub Projects (v2) workflow

This repository and its linked [GitHub Project board](https://github.com/users/Tugeru/projects/5) keep Linux (Tuxblox MCP) and Windows (Roblox Studio MCP) teammates synchronized without merge conflicts.

### Repository structure and single source of truth

- **Specs (`AGENTS.md`, `docs/*.md`).** Commit every design, balance, or architecture decision here so AI agents and teammates read the exact same source of truth.
- **Pinned Live Map Lock ([Issue #1](https://github.com/Tugeru/99-nights-bunker-docs/issues/1)).** Only one person edits live `.rbxl` terrain or `Workspace` geometry at a time. Comment `LOCKED by <name> at <timestamp>` before editing and `UNLOCKED` when done.
- **Issue forms (`.github/ISSUE_TEMPLATE/`).** Use `task.yml` for engineering, balance, and setup tasks, `bug.yml` for playtest bugs, and `asset.yml` for 3D and UI items matching [docs/ART_UI_SPEC.md](ART_UI_SPEC.md).

### Project board fields and views

| Field | Values | Purpose |
| --- | --- | --- |
| Status | Todo, In Progress, Done | Tracks day-to-day execution on the Sprint Board |
| Track | Engineering, Asset Pipeline | Separates code and setup tasks from 3D and UI asset production |
| Priority | P0 - Blocker, P1 - High, P2 - Medium, P3 - Low | Orders execution inside each milestone |
| Phase | Phase 1: Greybox, Phase 2: Systems, Phase 3: Art & UI, Phase 4: Launch | Matches the four repository milestones |
| Area | Scripting, Map / Studio, 3D (Blender), UI (Figma), QA | Routes issues to the right discipline and MCP pipeline |
| Platform | Shared, Linux (Tuxblox), Windows (Studio), Mobile | Flags OS-specific or mobile-specific work and bugs |

Save three views in the GitHub Project UI:

1. **Sprint Board.** Board layout grouped by `Status` for daily engineering and studio work.
2. **Asset Pipeline.** Table or board filtered by `Track: Asset Pipeline` to track all 33 Blender and Figma items.
3. **Open Bugs.** Table filtered by `label:type:bug` and `is:open` for playtest triage.

### Session sync ritual

1. **Before starting a session.** Assign yourself an open GitHub issue, move its Status to In Progress on the [Project board](https://github.com/users/Tugeru/projects/5), and check [Issue #1 (Live Map Lock)](https://github.com/Tugeru/99-nights-bunker-docs/issues/1) before opening Roblox Studio or Tuxblox.
2. **During asset production.** Comment progress on the matching `[Asset] <Asset ID>` issue as Blender MCP or Figma MCP outputs move from Greybox to Modeled, Exported, and Imported in Studio.
3. **End of milestone.** Commit any economy or mechanic updates to [docs/MECHANICS_ECONOMY.md](MECHANICS_ECONOMY.md) and [docs/PRD.md](PRD.md) before closing milestone issues so AI coding agents always read the latest ground truth.
