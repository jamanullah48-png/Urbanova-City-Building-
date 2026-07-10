# Urbanova — City Simulation Starter Kit

Original working title: **Urbanova**. All names, code, and mechanics below are original —
no Cities: Skylines assets, code, or branding are used or copied.

## What this actually is

A full "AAA Cities: Skylines competitor" (Unity build + live backend + mobile/console
certification + traffic AI + citizen simulation at scale) is a multi-person, multi-month
studio effort. This kit is **not** that finished product. It is a real, working
**foundation** you open in Unity and a real backend you can run locally, covering the
core loop end-to-end at small scale:

- Grid-based building placement
- Node-based road network (straight segments, no curves/highways yet)
- A tick-based economy (tax, budget, income/expense)
- Lightweight citizen agents with needs (job, home, happiness)
- Day/night cycle + a basic weather state machine
- JSON save/load (local; cloud-save endpoint stubbed in backend)
- Node.js/Express/PostgreSQL backend with JWT auth, city save sync, and a leaderboard

## What's NOT included (and why)

- **No .prefab/.unity scene binary files** — these are Unity-editor-serialized formats;
  they can't be meaningfully hand-written outside the Unity Editor. Instructions are in
  `docs/UNITY_SETUP.md` for wiring the scripts into scenes/prefabs yourself.
- **No traffic pathfinding AI, disasters, multiplayer, mod support, curved roads/highways/
  metro/airports** — these are real systems worth weeks each; `docs/ROADMAP.md` lays out
  how to extend this codebase to reach them incrementally.
- **No compiled Android/iOS/Steam builds** — I don't have a Unity Editor/build toolchain
  in this environment. The project is structured to build cleanly once opened in Unity 6
  with URP (see `docs/UNITY_SETUP.md`).
- **No art assets** — placeholder geometry (cubes/planes) is expected; `docs/ASSET_LIST.md`
  lists what to commission or source.

## Structure

```
CityBuilder/
  UnityProject/Assets/Scripts/   # C# gameplay systems (see below)
  Backend/                       # Node.js + Express + PostgreSQL API
  docs/                          # Architecture, roadmap, setup, asset/sound lists
```

## Quick start — Unity

1. Create a new Unity 6 project, URP template.
2. Copy `UnityProject/Assets/Scripts` into your project's `Assets/`.
3. Follow `docs/UNITY_SETUP.md` to wire up an empty scene: a ground plane, an empty
   `GameManager` GameObject with the manager scripts attached, and an orbit camera rig.

## Quick start — Backend

```
cd Backend
cp .env.example .env      # fill in DB creds + JWT secret
docker-compose up -d      # starts Postgres + Redis
npm install
psql -f schema.sql        # or: npm run migrate
npm run dev
```

See `docs/ARCHITECTURE.md` and `docs/ROADMAP.md` for the full picture and next steps.
