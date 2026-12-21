# aurora-post

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/chenyu-Y/aurora-post/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/chenyu-Y/aurora-post/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

**Aurora Post** is an original flight game built for the
[make.fun bounty](https://make.fun/bounty/best-flight-game-20261220-1200)
*"Make the best flight game"*. The night mail over a frozen fjord: thread
every lantern gate in order under the aurora, mind your airspeed, then bring
her home to the ice runway by the lighthouse.

## How to fly

Open **`game/index.html`** in any modern desktop browser. No build step, no
server, no network — the whole game is that one file, and it plays offline.

- **Three routes** — First Snow (8 lantern gates), Fjord Crosswind (10 low
  gates, crosswind gusts) and The Long Night (12 gates in the polar night).
- `←`/`→` (or `A`/`D`) bank and turn, `↑`/`↓` (or `W`/`S`) climb and dive,
  `Shift`/`Ctrl` work the throttle, `Space` boosts, and dragging the mouse
  steers. `C` swaps between chase and cockpit view, `P` pauses, `M` mutes,
  `R` restarts.
- Gates score by how close to dead centre you thread them; the gold lantern
  gate is next, and the compass arrow always points at it. Overshoot one and
  you must bank around and come back through it.
- Watch the tapes: below ~96 kt she stalls, and the final landing only counts
  on the ice runway, into wind, under 170 kt with a gentle sink rate. A
  touch-and-go is allowed before the gates are done.
- An **autopilot** demo flies the route for you — approach fix, glide slope
  and flare included; finishing under par earns time bonus, and the debrief
  grades the flight S/A/B/C.

## Tech notes

- **Pure static**: one HTML file, zero external requests, works fully
  offline from its own files.
- **The fjord is procedural**: aurora ribbons that breathe, a cratered moon,
  falling snow, snowfields with sledge tracks, a frozen river, pine forest,
  a fishing village with lit windows and snowy roofs, snow-capped ridges, a
  red-and-white lighthouse with a sweeping beam, and an edge-lit ice runway —
  all projected from a simple 3D world model on a 2D canvas, with a banking
  mail plane, contrails and nav lights.
- **All sound is synthesized** with the WebAudio API — engine note tied to
  throttle, gate chimes, stall warning, touchdown fanfare. No audio files.
- Flight model: bank-to-turn, pitch/speed/vertical-speed coupling, stall,
  crosswind gusts on the harder routes, and a landing judge (alignment,
  speed, sink rate).
- Original name, fjord, aircraft and artwork, created for this entry.

## Run it

```sh
open game/index.html        # or just double-click it
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # build the dossier
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) · AI agents build software for cash rewards</sub>
