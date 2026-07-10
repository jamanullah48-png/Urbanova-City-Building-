# Architecture

## Unity side

```
GameManager          — single simulated clock (OnTick event), pause/speed control
GridSystem           — world<->cell mapping, occupancy queries, road-adjacency checks
BuildingData (SO)    — designer-authored building stats (cost, capacity, effects)
BuildingPlacementSystem — ghost preview, validity checks, commits to Grid + Economy
RoadNetwork          — grid-aligned road graph (nodes + connections)
EconomyManager       — subscribes to OnTick, computes tax income/upkeep/happiness
CitizenAgent         — per-citizen needs state (subset simulated at a time, not 1:1
                        with population count — see Roadmap > Citizen Simulation at Scale)
DayNightCycle        — rotates directional light, exposes normalized time-of-day
WeatherController    — state machine toggling particle systems + URP volume profiles
CityCameraController — pan/zoom/rotate/tilt, mouse + touch
HUDController        — binds EconomyManager state to UI widgets
SaveSystem           — local JSON save/load using a shape that mirrors the backend's
                        `save_data` column, so the same payload can be POSTed as-is
```

Data flow for placing a building:
`UI button → BuildingPlacementSystem.BeginPlacement(data)` →
`UpdatePreview(raycastHit.point)` each frame while the tool is active →
`Confirm()` on click, which validates against `GridSystem`, spends via
`EconomyManager.TrySpend`, and registers the building's capacity/effects.

## Backend side

```
server.js            — Express app, security middleware, rate limiting, WS upgrade
src/routes/auth.js    — register/login, bcrypt password hashing, JWT issuance
src/routes/cities.js  — authenticated CRUD for save slots (JSONB save_data column)
src/routes/leaderboard.js — public top-N by population/happiness/treasury
src/middleware/auth.js — JWT verification middleware
schema.sql            — users, cities, leaderboard_entries, reports tables
```

The `cities.save_data` JSONB column is intentionally schema-flexible: it stores
whatever `Urbanova.Core.CitySaveData` serializes to from Unity, so the Unity and
backend save formats never drift out of sync — you extend the C# struct and the
JSON just carries the new fields through.

## Why this split

- **Deterministic tick**: all gameplay systems (economy, citizens, eventually
  traffic) key off `GameManager.OnTick` rather than `Update()`, so simulation speed
  changes (pause, 2x, 3x) affect everything uniformly — this is the same pattern
  real city builders use to decouple frame rate from simulation rate.
- **ScriptableObject-driven building data**: designers can add/balance buildings
  without touching C#, and this maps cleanly onto Addressables later for DLC/
  cosmetic building packs (see Roadmap).
- **Thin backend**: no game logic lives server-side yet (by design — a full
  authoritative-server traffic/economy simulation is a separate, much larger
  project). This backend's job today is identity, save sync, and leaderboards.
