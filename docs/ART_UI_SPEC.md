# Art direction, 3D asset, and UI specification (v2.0)

This specification guides parallel asset production across Blender MCP (3D models), Image Gen (2D concepts and icons), and Figma MCP (UI layouts in the [Figma workspace](https://www.figma.com/design/PVOwdCMAICSdlQrnNM8C5d/99-Nights-Bunker---Outpost?t=u5rCXMFGzpXczzaK-1)).

## 1. Visual identity and lighting contrast

Use a three-palette contrast rule so players read threats, loot, and factory state at a glance:

- **Surface forest (moody and tactical).** Use deep pine greens (`#1B2E24`), slate greys (`#2D333B`), and a misty dark-blue night atmosphere. Floodlights and warm campfire or beacon lights define safe perimeters.
- **Underground bunker (clean industrial).** Use brushed concrete (`#4A5058`), hazard yellow stripes (`#F4C430`), warm overhead LED strip lights (`#FFF3D6`), glowing orange Furnace cores, and bright gold Ores and Bars so the factory line stands out.
- **High-attention alerts and loot.** Use crimson red (`#FF3B3B`) for Fuse Box alarms, Laser Grids, and Red Supply Crates. Use electric cyan (`#00E5FF`) for Shield Domes and Floor 3 Gem-Infused Bars.

**Style target.** Build clean stylized low-poly geometry with flat or beveled edges and readable silhouettes at 100 studs. Pair native Roblox `SmoothPlastic`, `Metal`, and `Neon` materials with vertex colors or lightweight textures to keep mobile frame rates high.

## 2. Blender MCP 3D asset manifest (MVP v0.1)

Apply these export rules to every 3D model:

- Set scale to `1m = 1 stud` and apply scale and rotation before export.
- Place the pivot at bottom-center (`Z = 0`) with the front facing `-Z`.
- Export clean `.glb` files into `assets/models/`.

### Surface outpost and defenses

| Asset ID | Description | Target size (studs) | Poly budget | Notes |
| --- | --- | --- | --- | --- |
| `Mesh_Bunker_Entrance` | Armored angled steel bunker hatch and door frame | 10W x 8H x 10D | 1,200 tris | Separate animated door leaf mesh |
| `Mesh_Wall_Seg_S1..S3` | Wood barricade, sheet metal, and reinforced concrete tiers | 12W x 9H x 2D | 400 to 800 tris | Modular snap pieces |
| `Mesh_FuseBox_Ext` | Metal junction box with glowing green and red status bulb | 2W x 3H x 1.5D | 350 tris | Sparks emitter attachment point |
| `Mesh_Turret_Minigun_S1..S3` | Tripod with rotating multi-barrel head | 4W x 5H x 4D | 1,400 tris | Split `Base` and `Head` for aiming |
| `Mesh_Turret_Missile_S1..S3` | Heavy quad-pod launcher rack | 5W x 6H x 5D | 1,400 tris | Split `Base` and `Launcher` |
| `Mesh_Turret_Cannon_S1..S3` | Chunky bunker artillery barrel | 5W x 5H x 6D | 1,200 tris | Recoil barrel mesh |
| `Mesh_Trap_Mine` / `Spike` | Flat pressure disc and collapsible spike pad | 3W x 0.5H x 3D | 250 tris | Low profile for stealth |
| `Mesh_Alarm_Beacon` | Tall pole with rotating red strobe siren | 2W x 10H x 2D | 400 tris | Neon strobe top |
| `Mesh_Shield_Emitter` | Central dome pylon (dome uses a Roblox ForceField or Neon sphere) | 3W x 4H x 3D | 500 tris | Pulse glow |

### Inside bunker machines and rooms

| Asset ID | Description | Target size (studs) | Poly budget | Notes |
| --- | --- | --- | --- | --- |
| `Mesh_Ore_Raw` / `Square` / `Bar` / `GemBar` | Four distinct Ore silhouettes along the belt | 1.2 to 1.6 studs | 120 to 250 tris | Distinct shapes for instant visual feedback |
| `Mesh_Machine_Dropper_S1..S3` | Industrial chute and drill hopper | 4W x 6H x 4D | 900 tris | Chute mouth aligned to conveyor height (2.5 studs) |
| `Mesh_Machine_Flatter` | Hydraulic press arch over conveyor | 5W x 6H x 4D | 1,000 tris | Separate animated piston head |
| `Mesh_Machine_Furnace` | Smelter tunnel with glowing magma window | 6W x 6H x 5D | 1,100 tris | Neon interior emissive face |
| `Mesh_Machine_Polisher` | Floor 3 sci-fi crystal infuser arch | 6W x 7H x 5D | 1,300 tris | Cyan and purple rotating ring |
| `Mesh_Machine_Seller` | Conveyor deposit bin with holographic Gold counter | 5W x 5H x 4D | 700 tris | Deposit trigger zone inside |
| `Mesh_Generator_S1..S3` | Industrial diesel and fusion core power unit | 6W x 7H x 6D | 1,400 tris | Status light turns red during outage |
| `Mesh_Vault_S1..S3` | Heavy bank and bunker safe with wheel dial | 6W x 7H x 5D | 1,200 tris | Snaps cleanly to Floor 1, 2, and 3 Vault Sockets |
| `Mesh_Security_BlastDoor` | Thick sliding steel door, frame, and 3 laser emitters | 8W x 9H x 2D | 900 tris | Lasers toggle off on Power Outage |
| `Mesh_Armory_Locker` | Openable tactical gun rack cabinet | 6W x 8H x 3D | 900 tris | Displays unlocked guns |
| `Mesh_Resting_Pod` | Cozy bunk or tactical recliner chair with coffee table | 6W x 5H x 6D | 800 tris | Seat part triggers 1.5x AFK buff |
| `Mesh_Repair_Station` | Robotic workbench with tiny repair drone dock | 5W x 6H x 4D | 900 tris | Green repair pulse VFX |

### World, crates, and combat

| Asset ID | Description | Target size (studs) | Poly budget | Notes |
| --- | --- | --- | --- | --- |
| `Mesh_Crate_Blue` / `Red` | Parachute military supply drops | 4W x 4H x 4D | 700 tris | Hinged lid |
| `Mesh_LootBag` | Chunky overflowing gold duffel backpack | 2.5W x 3H x 2D | 450 tris | Welded to raider's `UpperTorso` |
| `Mesh_Weapon_Pistol` / `Shotgun` / `Rifle` | Chunky low-poly firearms | 1.5 to 3.5 studs | 800 to 1,200 tris | Handle aligned to RightHand grip |

## 3. UI and Figma MCP screen manifest

Design all screens in Figma at `1920x1080` reference resolution with safe-zone overlays for iPhone and Android thumbsticks (bottom-left) and jump or fire buttons (bottom-right).

| Screen or HUD element | Placement | Key contents |
| --- | --- | --- |
| `UI_TopBar_Clock` | Top-center | Current 5-minute server phase (`CENTER HORDE`, `SUPPLY DROP`, `SANDBOX`), countdown timer, and personal Night badge (`NIGHT 7`). |
| `UI_Currency_Bar` | Top-left | Gold (with Vault icon), Night Shards, Overclock Chips, plus active Shield Dome timer pill or AFK 1.5x badge. |
| `UI_RaidAlarm_Banner` | Top-center (alert) | Flashing crimson warning (`"FUSE BOX SABOTAGED! POWER OUT (42s)"`) with a quick button and arrow toward the Outpost or Bunker. |
| `UI_Transition_Hatch` | Fullscreen | Clean 0.4s bunker-door shutter and fade wipe masking off-map Bunker teleportation. |
| `UI_Vault_Minigame` | Center modal | Circular or horizontal timing bar with 3 to 5 sweet-spot zones, progress pips, and stolen Gold preview during Vault Cracking. |
| `UI_Vault_Relocate` | Center modal | Three-button Floor selector (`Floor 1`, `Floor 2 [Locked]`, `Floor 3 [Locked]`) to move the Vault between unlocked sockets. |
| `UI_Armory_Locker` | Center modal | Grid of weapons and raid tools showing Night Shard cost, DPS, and Equip button. |
| `UI_Carry_Progress` | Bottom-center | Shown while carrying a Supply Crate Relic Pack or Stolen Loot Bag (`RETURN TO OUTPOST TO BANK (SPEED -20%)`). |
| `UI_Crater_MVP` | Top-right (contextual) | Appears only inside Center Crater during an active Horde, showing the Top 3 damage dealers. |
