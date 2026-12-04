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

## Spanish (Español)

⚙️ Settings has an English / Español switch. It is saved in `localStorage['searescue_lang']`, and switching reloads the page.
- Every piece of station text goes through `srT('English text')`, which looks it up in the `SR_ES` dictionary near the top of the script. A string with no entry shows in English, so nothing breaks.
- **When you add or change text at the station**, wrap the literal in `srT(...)` and add the same English string with its Spanish translation to `SR_ES`. Strings are translated piece by piece, so keep each literal a whole phrase where you can, and never build plurals by adding `'s'`.
- Don't compare or parse displayed text in code (`includes`, `startsWith`, regexes): compare keys or numbers instead, because the text may be Spanish.
- Buttons written straight into the page are translated in `srLangDom()`. The vacation worlds stay in English.

## Mission photo log and certificate

Every mission in `SR_LOG` needs a "before" photo at the scene (it takes over the mission's action until it's taken) and an "after" photo when it's done (Mission Control won't start another mission until then). Vacations need one photo before the trip home. Photos live in `C.album`; Coral Reef Restoration reuses its own reef-site photos. 📓 → 📷 Photos shows the log, and `srCertPdf` makes the PDF (jsPDF from cdnjs): a certificate page, then the photo pages. **When you add a mission, add it to `SR_LOG`.**
