# Unity Setup (manual — prefabs/scenes can't be generated outside the Editor)

1. **New project**: Unity Hub → New Project → "3D (URP)" template, Unity 6.
2. Copy `UnityProject/Assets/Scripts` into your project's `Assets/` folder.
3. **Scene skeleton**:
   - Add a large plane or Terrain object for the ground.
   - Create an empty GameObject `~Managers` with children (each holding the
     matching script): `GameManager`, `GridSystem`, `EconomyManager`, `RoadNetwork`.
   - Create a directional light, attach `DayNightCycle`, assign a color gradient
     and intensity curve in the Inspector.
   - Create an empty `CameraRig` with `CityCameraController`, and a child
     `Main Camera` offset back (e.g. local position 0,0,-20) — the script drives
     its local position/rotation for zoom/tilt.
4. **Building data**: right-click in Project window → Create → Urbanova →
   Building Data, one asset per building type. Assign a placeholder prefab
   (a scaled cube works fine for prototyping) and set costs/capacities.
5. **UI**: build a Canvas with a bottom toolbar (buttons that call
   `BuildingPlacementSystem.Instance.BeginPlacement(data)`), and a top HUD bar
   with Text/TMP elements wired into `HUDController`.
6. **Weather**: add a URP Volume with a Fog + Color Adjustments override,
   two particle systems (rain, snow) as children of `~Managers`, wire into
   `WeatherController`.
7. Press Play — WASD/edge-scroll to move, scroll to zoom, middle-mouse drag to
   rotate/tilt, toolbar button then click-to-place a building.

## Common pitfalls
- If buildings won't place: check `requiresRoadAccess` — you need at least one
  road cell adjacent, build a road first.
- If `EconomyManager.OnTick` never fires: confirm `GameManager` exists in the
  scene before any subscriber's `Start()` runs (script execution order, or just
  keep `GameManager` on the first-loaded object in `~Managers`).
