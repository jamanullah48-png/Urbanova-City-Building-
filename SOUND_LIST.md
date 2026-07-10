# Sound List

## Ambient / loopable
City traffic hum (light/medium/heavy), rain loop, wind loop, birds (daytime),
crickets (nighttime), factory/industrial hum, crowd murmur (commercial areas)

## One-shots
Building placed (success), placement rejected (error buzz), bulldoze,
road placed, cash register (tax collected tick), notification pop,
achievement unlocked, thunder crack, siren (fire truck/ambulance/police,
distinct per service), disaster alarm

## UI
Button hover, button click, panel open/close, toolbar select, tab switch,
slider drag tick, error shake

## Music
Main menu theme (calm, optimistic), gameplay ambient bed (loopable, low-key so
it doesn't fight traffic/ambient sound), disaster tension sting

## Voice alerts (optional, short recorded lines or TTS)
"Treasury running low", "Citizens are unhappy", "Fire reported", "Power outage
in [district]", "New citizens have moved in"

---

# Testing Plan

## Unit tests (no scene required)
- `GridSystem`: bounds checking, occupy/clear/IsFree correctness, road-adjacency
  detection with all 4 neighbor combinations.
- `EconomyManager`: tick math (income/upkeep/happiness) given a fixed set of
  registered buildings — assert exact numbers, not just "increases".

## Play-mode tests
- Place a building with no road access → rejected.
- Place a building adjacent to a road with sufficient funds → succeeds, treasury
  decreases by exact `buildCost`, grid cells marked occupied.
- Road drag across occupied building cells → those cells skipped, not overwritten.
- Save → load round-trip produces an identical `CitySaveData`.

## Backend tests
- `POST /auth/register` then `/auth/login` → token works on protected routes.
- Duplicate email/username → 409.
- `PUT /cities/:slot` then `GET /cities/:slot` → payload round-trips exactly.
- Rate limiter trips after configured threshold on `/auth/*`.

## Manual/exploratory
- 30-minute play session at 3x speed watching for treasury going negative
  without bankruptcy handling, citizens stuck in a state, or memory growth
  (Unity Profiler) from ungrouped particle systems/audio sources.
