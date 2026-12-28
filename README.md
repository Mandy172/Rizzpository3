# Motorcycle Anatomy

A 3D scroll tour of a motorcycle. Scroll through ten systems, from engine to brakes, while the camera moves to each part and the engine sound follows your speed.

![The finale view: a red and black motorcycle in a dark studio above the words 10 systems, one machine](docs/images/overview.png)

> Unofficial fan project about the Aprilia RS 457. Not affiliated with Aprilia Racing S.r.l. or Piaggio & C. S.p.A. The bike on screen is a generic model, not an RS 457.

## Why it is interesting

- **The camera is driven by scroll.** Keyframes ease the view from part to part, and each part's 3D position is projected back to the screen so labels stay attached.
- **The sound reacts.** Scroll velocity changes the pitch, filter and volume of a crossfaded engine loop.
- **You can inspect it.** There is an X-ray mode, a 360 degree view, colour liveries and keyboard shortcuts.

## Run it

Needs Node.js.

```bash
npm install
npm run dev          # http://localhost:5173
npm run build        # production bundle
```

The repository holds large 3D files, so the first clone takes a while.

## How it is built

| Path | What is there | Owner |
|---|---|---|
| `src/three/` | Canvas, model loading, camera, studio and effects | Sujay |
| `src/sections/`, `src/styles/` | Page sections, type and layout | Manas |
| `src/hud/`, `src/data/`, `public/` | HUD, parts data and static files | Kritagya |
| `src/audio/` | Scroll-reactive engine sound | Manas |
| `src/store/` | Shared state between the 3D scene and the page | Shared |

React 18, Vite, Three.js with React Three Fiber, GSAP, Lenis, Zustand and Tailwind CSS.

## Status and limits

- Prototype with no automated tests.
- The title on the opening screen does not appear, because its reveal animation does not finish.
- The scene lighting loads from a third-party server. If that fails, a fallback replaces the 3D view.
- `/drive` is unfinished. It needs a motorcycle model that is not included, at `public/models/aprilia-rs660.glb`.

## Credits and licenses

- **3D model:** CGC Motorcycle (Scythe) by KuhnIndustries, [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). Non-commercial use only. See [the asset notes](assets/blender/README-CGC-Motorcycle.md).
- **Engine sound:** see [the audio sources](public/audio/SOURCES.md).
- **Specifications:** RS 457 figures in `src/data/` cite [Aprilia's RS 457 page](https://www.aprilia.com/en_EN/models/rs-457/).
- The code has no license yet. Aprilia names and trademarks belong to their owners.
