# FALLING ISLES: push or divert? every island is sinking - 144 routes, 12 rings, 16 achievements, 6 refits, graded landing, flight recorder, par-time medals, daily route, 298,353 procedural units

![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)
![rank](https://make.fun/badge/best-flight-game-20261219-1200/chen1530301/falling-isles/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261219-1200/chen1530301/falling-isles/reward.svg)

Built for the [make.fun bounty "Make the best flight game"](https://make.fun/bounty/best-flight-game-20261219-1200).

## The twist

There is no safe ground. Every island on your route starts sinking into the
sea as you approach it, and each of the 12 target rings is bolted to one of
those islands. Thread the gold ring before its island goes under - then land,
slow and aligned, on the last runway isle still standing.

## The world, counted

- **144 routes** = 12 regions x 6 weathers x 2 sink tiers, each a
  deterministic seeded course in the route atlas
- **298,353 procedural units** generated and audited in code
  (`auditCounts()`): 2,304 islands, 1,728 rings, 74,392 houses,
  118,930 trees, 56,290 lamps, 942 lighthouses, 855 peaks, 5,760 clouds,
  2,016 boats, 2,880 birds, 32,256 island ground details
- **6 weathers**: Dawn Patrol, High Noon, Ember Dusk, Lantern Night
  (lit windows, lighthouse beams), Storm Front (rain + gusting crosswind),
  Sea Fog

## How it plays

- **Chase view** over recognisable terrain - island towns, lighthouse, peak,
  boats, birds - with the aircraft in frame, instruments lit, and the next
  target ring ahead. Press **C** for the cockpit view.
- **HUD + gauges**: altitude, speed, heading, climb rate, a route chart, and
  a dedicated **"next isle sinks in"** countdown dial.
- **Controls**: arrow keys, mouse or touch drag to bank/climb/dive,
  **W/S** throttle, **Shift** boost, **X** divert, **P** pause, **M** mute.
- **Energy flight model**: climbing bleeds speed, diving buys it back -
  *dive to go fast, spend speed to climb* - while fuel drains and rings
  refund it.
- **Push or divert?** Later isles sink faster (+4% per ring, +44% by
  ring 12). Under 30 seconds you get the call: push for the ring, or press
  **X** to abandon it for -400 points and -6 fuel while your combo survives.
  Graze a ring for a **near miss +150** that saves the combo instead.
- **6 refits** before takeoff: Extra Tank (+18 fuel), Wide Rings (+15%),
  Slow Sink (isles sink 12% slower), Tailwind Trim (+12% cruise speed),
  Fuel Saver (burn 30% less), Graze Magnet (near miss pays +300).
- **Par-time medals**: par comes from each route's real distance. Gold for
  11+ rings inside par, silver for 8+ inside 1.25x par, bronze for landing.
- **Graded landing + flight recorder**: touchdown speed, alignment,
  centreline and sink rate are each graded S/A/B/C, and the WHAT HAPPENED
  report replays the recorder timeline, including why you crashed.
- **Sinking you can see**: foam rings expand, a wet band climbs the cliff,
  the next ring turns orange under 60 s and red under 30 s, and gold
  glidepath diamonds stream toward the target.
- **Systems**: 144-route atlas with landed marks and medals, 16
  achievements, a date-seeded daily route, best score in localStorage,
  WebAudio-synthesised sound with no audio files.

## Run it

Open `game/index.html` in a desktop browser. No server, no network, one
static file, keyboard + mouse + touch.

Self-test: open `game/index.html?test=1` - 34 assertions covering the
content audit, deterministic routes, ring threading, near-miss graze,
the divert decision, refits, landing grades, medals, runway landing,
sea crash, dry-tank glide, touch steering and camera smoothing.

## Repository layout

| Path | What |
| --- | --- |
| `game/index.html` | The game: one self-contained file |
| `main.ts` | Entry program: copies `game/` + `screenshots/` out, writes `dossier.json` |
| `vendor/makefun-game.ts` | make.fun kit library, copied unchanged |
| `screenshots/` | 4 real-render screenshots, 1280x800, each under 256 KiB |
| `shots.json` | The deterministic `?shot=` states behind the screenshots |
