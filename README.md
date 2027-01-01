# 99 Nights Bunker & Outpost

Documentation and project management repository for the Roblox survival-raiding tycoon game **99 Nights Bunker & Outpost**.

All three developers on the team clone this repository as the shared reference for game design specs, economy numbers, asset budgets, architecture, and AI agent rules. Day-to-day task tracking, asset production, and bug triage run through GitHub Issues and the [Kanban Project board](https://github.com/users/Tugeru/projects/5).

This repository covers project-specific specs for **99 Nights Bunker & Outpost**. General Roblox engineering skills, Luau conventions, security checklists, Blender workflows, and quality rubrics come from the shared **LihFolk Vault** workspace alongside this repository.

## Documentation index

Read these files in order before writing Luau scripts, building 3D models, or laying out UI screens:

- [AGENTS.md](AGENTS.md) defines AI coding, 3D, UI, and cross-platform MCP rules.
- [docs/PRD.md](docs/PRD.md) defines product scope, gameplay loops, feature matrices, and MVP User Stories.
- [docs/MECHANICS_ECONOMY.md](docs/MECHANICS_ECONOMY.md) defines currencies, Ore multipliers, Stage tables, defense stats, raid math, and Night 1 to 20 milestones.
- [docs/ART_UI_SPEC.md](docs/ART_UI_SPEC.md) defines lighting palettes, Blender MCP 3D asset budgets, and Figma MCP UI screens.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) defines the Roblox folder hierarchy, off-map bunker teleport flow, Power Grid, RemoteEvents, and DataStore schema.
- [docs/ROADMAP.md](docs/ROADMAP.md) defines the four-phase execution plan and the GitHub Project workflow.

## Project management links

- **Kanban board:** [99 Nights Bunker & Outpost (GitHub Project)](https://github.com/users/Tugeru/projects/5) (`Backlog`, `Ready`, `In progress`, `In review`, `Done`, with `Kanban`, `Asset Pipeline`, `Open Bugs`, and `My items` views)
- **Live Map Lock:** [Pinned Issue #1](https://github.com/Tugeru/99-nights-bunker-docs/issues/1) (claim before editing `.rbxl` terrain or `Workspace` geometry)
- **Design workspace:** [Figma Workspace](https://www.figma.com/design/PVOwdCMAICSdlQrnNM8C5d/99-Nights-Bunker---Outpost?t=u5rCXMFGzpXczzaK-1)

## Shared engineering knowledge (LihFolk Vault)

Keep `LihFolk Vault V2` cloned alongside this repository. Query it before implementing Roblox systems, remotes, DataStores, UI, or Blender models:

```bash
python "../LihFolk Vault V2/_tools/vault.py" "<task or bug in plain words>"
```

On Windows without `python` on `PATH`, run `py` instead. Score finished systems and assets against `LihFolk Vault V2/skills/quality-score/rubrics/<type>.md` (minimum score 8.5/10 with all hard gates passing).

## Quickstart

Clone this repository and confirm your GitHub CLI access before starting a session:

```bash
git clone https://github.com/Tugeru/99-nights-bunker-docs.git
cd 99-nights-bunker-docs
gh auth status
```

### Linux (Omarchy with Tuxblox MCP)

1. Check [Issue #1 (Live Map Lock)](https://github.com/Tugeru/99-nights-bunker-docs/issues/1) before modifying `.rbxl` terrain or `Workspace` geometry:
   ```bash
   gh issue view 1 --comments
   ```
2. Claim a task or inspect open work for Linux Tuxblox:
   ```bash
   gh issue list --label "platform:shared" --state open
   gh issue list --label "platform:linux-tuxblox" --state open
   ```
3. Keep gameplay scripts modular under `ReplicatedStorage`, `ServerScriptService`, and `StarterPlayerScripts` so Tuxblox MCP edits sync cleanly with Windows Studio.
4. Export Blender MCP models as `.glb` into `assets/models/` (`1m = 1 stud`, bottom-center pivot `Z = 0`, facing `-Z`) and Figma MCP UI PNGs into `assets/ui/`.

### Windows (Roblox Studio MCP)

1. Pull the latest docs and check [Issue #1 (Live Map Lock)](https://github.com/Tugeru/99-nights-bunker-docs/issues/1) before opening the live place file:
   ```powershell
   git pull origin main
   gh issue view 1 --comments
   ```
2. Comment `LOCKED by <name> at <YYYY-MM-DD HH:MM UTC>` on Issue #1 before editing terrain or `Workspace` geometry, then comment `UNLOCKED` once you save and publish.
3. Inspect open Windows Studio or shared tasks:
   ```powershell
   gh issue list --label "platform:windows-studio" --state open
   gh issue list --label "platform:shared" --state open
   ```
4. Test single-player flows first, then run a 2-player local server in Roblox Studio for any Raid, Fuse Box, Alarm, Shield Dome, or Supply Crate change.
