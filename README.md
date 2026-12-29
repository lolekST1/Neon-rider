# slider — neon rider

A single-file HTML5 / JavaScript arcade game inspired by **Slider**. Ride a glowing,
procedurally generated neon line, launch off crests, flip through the air, grab diamonds,
and land on your wheels — one wrong landing and it's game over.

## Play

**[Play it here →](https://lolekst1.github.io/Neon-rider/)**

Or open `index.html` in any modern browser. No build step, no dependencies.

### Install it

The game is a PWA: on desktop use the install icon in the address bar (or the **INSTALL**
button in the menu), on iOS use *Share → Add to Home Screen*. Once installed it runs
fullscreen and **works completely offline**.

## Controls (one button)

- **Hold** `Space` / **click** / **tap** &nbsp;→&nbsp; accelerate on the ground; **flip** while
  airborne. The bike moves **only** while you hold — release and it coasts to a stop. It never
  drives on its own.
- Land on your wheels, roughly matching the slope, to keep going and earn style points.
  Land upside-down or at a bad angle and the bike explodes.

## Features

- Procedural terrain from layered smooth value-noise (endless, difficulty ramps with distance).
- Rigid-body physics: two wheels colliding with the track independently, suspension-softened
  impacts, ballistic launches off crests, backflip torque in the air, and landings that pivot
  from the rear wheel onto the front — no snapping. A crash only happens when the chassis or
  the rider touches the line; wheels-first is always safe.
- Synthwave scenery: striped sun, parallax hills and skyline, a scrolling grid, and a different
  sky detail per level (meteors, rain, aurora, embers, shapes, snow).
- WebGL2 post-processing (bloom, shockwave, colour split) with a plain Canvas 2D fallback.
- Fixed-step physics and automatic quality scaling.
- Track, vehicle and title colours cycle per level.
- Collectible diamonds, distance score, floating praise (`smooth!`, `great!`, `aced!`, `WOW!`).
- A `last score` marker hangs on the track where you crashed last run.
- Explosion particle effects and screen shake.
- Web Audio API sound effects (jump, gem, land, crash) and a looping synth-wave backing track.
- Chasms, retracting spikes, aerial hoops, power-ups, a combo multiplier and storm / night zones.
- Best-run ghost, daily missions and a garage with bike skins bought for diamonds.
- Persistent best distance, wallet, skins and missions via `localStorage`.
- Installable PWA with offline play, app icons and a fullscreen display mode.

The game itself lives entirely in `index.html` — Canvas 2D + WebGL2, no external libraries.
`manifest.webmanifest`, `sw.js` and `icons/` only add the installable/offline layer.
