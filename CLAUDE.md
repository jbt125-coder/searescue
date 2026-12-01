# Sea Rescue

A marine-biologist career game built on the Blockstar engine. The whole game is one file: `index.html`.

## Where things are

- The engine (blocks, player, worlds, Survival, the other Blockstar worlds, Demo Mode) is Blockstar's, unchanged except for the hooks below.
- Everything Sea Rescue lives in one section near the end, between `// ================= SEA RESCUE: THE MARINE RESEARCH STATION` and `// ================= END OF SEA RESCUE`:
  - `generateStation` builds the world: station, dock, beach, reef, lagoon, sandbar and channel, mangroves, barrier island. Layout constants are in `SR`.
  - `buildStationLife` / `srTick` handle the people, sea life, boat, clock, day/night and tides.
  - CAREER covers the story steps (`srCareer().step`), dialog (`srSay`), the HUD, notebook, certifications, Mission Control, the tide planner and the manatee mission.
  - LABS has the four training simulators (`SR_LABDEF`) and the practical exam (`srExamStart`).
- Hooks into the engine are searchable for `srK`, `srAction`, `srBoatUpdate`, `srCam`, `srAirRate`, `buildStationLife` and `clearStationLife`.
- The career saves separately from the world, in `localStorage['searescue_career']`. Every save key starts with `searescue_` so it never collides with Blockstar's saves.

## Tides

The top water layer (`y = SR.SEA`) is removed at low tide and refilled at high tide (`srTideSet`). Tide height comes from the station clock and the Moon's age (`srTideAt`). The boat needs `SR_NEED` metres of tide to cross the channel.

## Adding a world or block

Same rules as Blockstar: add new blocks after the last `addBlock` line, and add new places to the end of `DESTS`.

## Testing

Three.js loads from cdnjs. Test in Playwright and check `window.__sr`, the test handle.

## Survival World

Coral Reef Restoration unlocks Survival for good (no vacation needed). If the player is defeated there, `C.survLock` records how many missions were done and Survival stays locked until one more is finished (`srSurvLocked`). Survival has its own kit (`searescue_kit_survival`): its coins and weapons never leave it, and Flint's weapons (`SR_SURV_W`) are stripped from the station-side kit. Crossing between the two sides goes through `kitFor(dest)`.
