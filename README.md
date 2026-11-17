<p align="center"><img src="assets/icon.svg" width="72" height="72" alt=""></p>

<h1 align="center">Dusk Circuit</h1>

<p align="center">
  A pixel-art slot car race on a 1:32 raceway in a wood-panelled hobby room at sundown.<br>
  <b><a href="https://nearbycoder.github.io/dusk-circuit/play/">Play it in your browser</a></b> · <a href="https://nearbycoder.github.io/dusk-circuit/">Website</a>
</p>

![Two slot cars side by side through the esses, the sunset glowing through the hobby room windows](assets/shots/chase.webp)

You hold the power; the slot does the steering. Carry speed through the bends, lift before the tail steps out, and beat the teal rival over five laps.

The game is a single self-contained file, [`play/index.html`](play/index.html): raw WebGL2 for the world, Canvas 2D for the instruments, Web Audio for the sound and the Gamepad API for controllers. There are no libraries, no build step and no image assets. Google Fonts is its only network request.

## Controls

| Action | Mouse and keys | Controller | Touch |
| --- | --- | --- | --- |
| Throttle (ramps in smoothly) | Hold left mouse · W · ↑ | RT / R2 (analog) · A | Throttle pad |
| Brake (wins if both are held) | Hold right mouse · S · ↓ | LT / L2 (analog) · B | Brake pad |
| Camera: overhead · chase · bonnet | Space | Y / △ | CAM |
| Restart | R | View / Share | R |
| Pause and control guide | Esc | Menu / Options | II |
| Sound (off by default) | M | X / □ | Sound button |

Any standard gamepad works once you press a button on it. Controllers with rumble buzz as you approach the grip limit and jolt when you deslot.

Hold the throttle on the title screen to start. Your best clean lap, meaning one without a deslot, is saved in the browser when storage is available.

## How it works

- **Track.** The figure-eight is a list of straights and arcs. Their curvature is smoothed, integrated into a path, and two straights are solved so the loop closes exactly. Because the circuit turns as far left as it does right, the two slots come out within 0.17 cm of each other over a 17.7 m lap. The bridge clears the lower track by 11 cm.
- **Physics.** A fixed 240 Hz step models a DC motor torque curve, drag, slope and a grip budget boosted by the car's magnet. Brief excess becomes a tail slide that scrubs speed. Sustained excess pops the guide out, and a marshal puts the car back about two seconds later. You never gain lap distance while you're off.
- **Rival.** It runs on the same model, braking from a speed map of its lane. Now and then it overcooks a corner or hesitates.
- **Rendering.** The scene renders at about 340 px tall. Sunlight is traced per pixel through the window panes, with shadow maps for long shadows and a top-down height map for violet shade under the bridge. A post pass outlines the cars, then maps every colour onto a 67-colour palette through a 64³ OKLab lookup table with 4×4 Bayer dithering.

<p>
  <img src="assets/shots/overhead.webp" width="49%" alt="Overhead view of the whole figure-eight raceway with long sunset shadows">
  <img src="assets/shots/bonnet.webp" width="49%" alt="Bonnet camera heading into the sunset with the dashboard along the bottom">
</p>

## Run it locally

Open `play/index.html` in any browser with WebGL2.

The website (`index.html`) embeds the game in an iframe and needs to be served over HTTP, for example:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## What's where

| Path | Contents |
| --- | --- |
| `play/index.html` | The game, all in one file |
| `index.html` | The website, served by GitHub Pages from the `main` branch |
| `assets/` | Icon, screenshots and the social preview image used by the site and this README |

The game exposes a small `window.__dusk` hook (state, fast-forward, forced deslots and similar). The headless browser tests use it, and it's handy for poking at the simulation from the console.
