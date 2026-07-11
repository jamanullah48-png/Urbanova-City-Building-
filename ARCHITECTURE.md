# Metroplan — Unity Project Architecture

This is the starting scaffold for an original city-building sim (Cities: Skylines
genre, none of its assets/code/branding). It's scoped as a **real, buildable
Phase 1** — not the full AAA feature list — because that list is genuinely a
12–36 month, multi-person effort. Treat this as the foundation you build outward
from.

## Tech Stack
- **Engine:** Unity 6 (LTS), Universal Render Pipeline (URP)
- **Language:** C#, namespace root `Metroplan`
- **Input:** legacy `Input` class for MVP (swap to the new Input System in Phase 2
  once you need rebindable controls / controller support)
- **Save format:** JSON via `JsonUtility`, sparse tile snapshots on disk at
  `Application.persistentDataPath`
- **UI:** uGUI (Canvas + Text + Slider + Button) for Phase 1; consider UI Toolkit
  if the HUD grows complex

## Folder Structure
```
Assets/_Project/
  Scripts/
    Core/         GameManager (simulation clock, calendar, wiring)
    Grid/         GridManager, Tile, TileType/ZoneType enums
    Buildings/    BuildableData (ScriptableObject definitions)
    Placement/    BuildSystem, BuildTool enum (mouse -> grid mutation)
    Roads/        RoadNetwork (connectivity + BFS pathfinding stub)
    Simulation/   EconomyManager, DemandSimulator, PowerGrid
    Camera/       RTSCameraController
    SaveLoad/     SaveSystem, SaveData
    UI/           HUDController, ToolbarController
  ScriptableObjects/   (empty — create BuildableData assets here)
  Prefabs/             (empty — create in Editor, see Setup below)
  Scenes/              (empty — create MainScene here)
  Materials/, Art/     (empty — placeholder for original assets)
```

## System Responsibilities & Data Flow

```
Input (mouse/keyboard)
      │
      ▼
BuildSystem ──spends──▶ EconomyManager
      │
      ▼
GridManager (single source of truth: Tile[,])
      ▲                              ▲
      │                              │
PowerGrid.Recompute()        RoadNetwork (adjacency queries)
      │                              │
      ▼                              │
DemandSimulator.Tick() ◀─────────────┘
      │
      ▼
GameManager.SimTick() ──▶ EconomyManager.ApplyTickEconomy()
      │
      ▼
  OnTick event ──▶ HUDController (refresh UI)
```

Everything reads/writes grid state through `GridManager` — no system holds its
own copy of tile data. This keeps save/load, undo, and multiplayer-sync (later)
tractable, since there's exactly one place tile state lives.

## Why these design choices
- **Plain-data `Tile` class, not per-tile GameObjects.** A 128×128 grid is
  16,384 cells — instantiating a GameObject per cell would tank performance.
  Visuals should be handled by a separate tile-visual pooling system that only
  renders what's in camera view (not included yet — Phase 1.5 task).
- **BFS instead of A\* for roads.** Genuinely simpler and fast enough at MVP
  scale (unweighted grid, no lane costs yet). Swap to A\* with weighted edges
  once congestion/speed limits matter (Phase 2, vehicle AI).
- **Radius-flood power instead of graph propagation.** Real power grids in
  Cities: Skylines propagate along connected networks; radius-flood is a
  reasonable approximation for MVP and is O(plants × radius²) instead of
  requiring a full graph solver.
- **JsonUtility over a database.** No backend needed for single-player saves.
  The master prompt's Node.js/PostgreSQL backend only matters once you add
  cloud saves / leaderboards / multiplayer — that's a distinct Phase 4 project,
  not something to build before the core loop is fun.

## Setup Instructions (do this inside the Unity Editor)
1. Create a new **Unity 6** project with the **3D (URP)** template.
2. Copy the entire `Assets/_Project` folder from this scaffold into your
   project's `Assets/` folder.
3. Create `MainScene` in `Assets/_Project/Scenes/`.
4. In the scene, create empty GameObjects and attach scripts:
   - `GameManager` → `Core/GameManager.cs`
   - `GridManager` → `Grid/GridManager.cs`
   - `EconomyManager` → `Simulation/EconomyManager.cs`
   - `DemandSimulator` → `Simulation/DemandSimulator.cs`
   - `PowerGrid` → `Simulation/PowerGrid.cs`
   - `RoadNetwork` → `Roads/RoadNetwork.cs`
   - `BuildSystem` → `Placement/BuildSystem.cs` (assign Main Camera + a ground
     layer mask)
   - Drag references into `GameManager`'s inspector fields (gridManager,
     economyManager, demandSimulator, powerGrid).
5. Create a ground plane (Plane or large Quad) on its own layer (e.g. `Ground`)
   sized to match your grid (`Width × CellSize`), and set `BuildSystem`'s
   `groundLayerMask` to that layer.
6. Camera rig: empty GameObject `CameraRig` with `RTSCameraController.cs`,
   child `Main Camera` angled downward (~45–60°), assign as `cameraChild`.
7. Build a basic Canvas UI (HUD bar + toolbar) and wire buttons/text fields to
   `HUDController` and `ToolbarController`.
8. Create a few `BuildableData` assets: right-click in Project window →
   `Create > Metroplan > Buildable Data` for Road, Residential Zone,
   Commercial Zone, Industrial Zone, Power Plant, Park.
9. Press Play. Select a tool from the toolbar, click-drag on the ground to
   place roads/zones, watch population/jobs/funds tick up in the HUD.

## Roadmap (matches the original master-prompt scope, phased realistically)

**Phase 1 — this scaffold (single dev, weeks not months)**
Grid, zoning, roads (visual only, no vehicles), power, RCI demand loop,
budget/tax, save/load, basic camera + HUD.

**Phase 2 — traffic & citizens**
Vehicle spawning along `RoadNetwork` paths, A\* with weighted costs, individual
citizen agents with home/job/schedule, traffic jam detection, public transit
(bus/metro/train) as a variant of the same pathfinding.

**Phase 3 — depth systems**
Utilities (water/sewage/garbage as their own coverage grids like PowerGrid),
pollution/crime overlays, disasters (fire/earthquake/flood) with emergency
response AI, day/night + weather visuals, achievements/tutorial.

**Phase 4 — backend & platform**
Node.js/Express + PostgreSQL for cloud saves and leaderboards, JWT auth,
Steam/Google Play/App Store builds, localization, analytics — only worth doing
once Phases 1–3 prove the core loop is fun.

Each phase is itself a multi-week project; build and playtest Phase 1 before
committing to Phase 2's scope.
