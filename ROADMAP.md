# Roadmap — from this starter to the full feature list

Rough effort estimates assume one experienced engineer; parallelize with a team.

## Phase 1 — Core loop polish (1-3 weeks)
- Curved roads: extend `RoadNode` with Bezier control points, replace
  `RasterizeStraightLine` with spline sampling + mesh generation (procedural road mesh).
- Bulldoze tool, undo/redo stack.
- Zoning (paint residential/commercial/industrial zones; buildings spawn
  procedurally in zoned, road-adjacent cells rather than being hand-placed).

## Phase 2 — Traffic & pathfinding (3-6 weeks)
- A* over `RoadNetwork` nodes (Unity Jobs + Burst for parallel pathfinding).
- Vehicle pooling (object pooling — never `Instantiate`/`Destroy` per car).
- Traffic light state machine at intersection nodes; flow-rate based congestion.
- Public transit: bus/train routes as ordered node lists; citizens choose
  car vs transit based on a simple utility function (time + cost + comfort).

## Phase 3 — Citizen simulation at scale (4-8 weeks)
- Don't simulate every citizen as a full GameObject. Use a data-oriented
  approach (structs-of-arrays or ECS/DOTS) for population-level state, and only
  spawn visible `CitizenAgent`-style avatars for citizens near the camera.
- Needs model: education → job quality, health → productivity, crime → property
  value. Feed aggregated stats back into `EconomyManager.AverageHappiness`.

## Phase 4 — Utilities & services (3-5 weeks)
- Electricity/water as flow networks over the grid (union-find or BFS from
  plants/pumps); brownouts when demand > supply.
- Service coverage radii (police/fire/hospital) affecting crime/health/fire-risk.
- Garbage collection trucks as a routing problem over `RoadNetwork`.

## Phase 5 — Disasters & environment (2-4 weeks)
- Fire spread simulation (cellular automaton over the grid), fire station response.
- Pollution accumulation/dispersion (industrial buildings raise a pollution
  field that decays with distance and parks/trees).
- Earthquake/flood/tornado as scripted events that damage buildings in a radius.

## Phase 6 — Multiplayer & backend depth (4-8 weeks)
- Authoritative rooms if you want live shared cities (out of scope for the
  current backend, which is save/leaderboard only); otherwise "city sharing"
  as read-only snapshots is much cheaper — expose a public `GET /cities/:id/snapshot`.
- Redis for leaderboard caching and WebSocket presence.
- Admin dashboard (separate small React app) hitting `reports`/`users` tables
  for moderation.

## Phase 7 — Platform readiness (2-4 weeks)
- Addressables for building/vehicle prefabs so cosmetic DLC can ship as
  asset bundles without app updates.
- Android/iOS: input abstraction already supports touch in
  `CityCameraController`; add platform-specific graphics quality tiers.
- Steam: Steamworks.NET integration for achievements/cloud save (separate from
  the custom backend, or bridge the two).

## Testing & performance (ongoing)
- Play-mode tests for `GridSystem` occupancy edge cases and `EconomyManager`
  tick math (both are pure enough to unit test without a running scene).
- Profile with the Unity Profiler once vehicle/citizen counts are non-trivial;
  that's when object pooling and Burst-compiled jobs start to matter.
