# Sketch-to-Island 🏝️

Draw an island. Watch it come alive.

Sketch-to-Island turns a quick sketch — a coastline, some mountains — into a living 3D island in your browser. No install, no login, no build step: it's one self-contained `index.html` (Three.js inlined).

## Try it

**Live: https://sketch-to-island.vercel.app**

Or open `index.html` in any modern browser, or serve the folder:

```bash
npx serve .
```

## What you can do

- **Draw** land and mountains, erase, smooth, mirror-brush, undo/redo — or start from a preset (Volcano, Twin Peaks, Lagoon, Archipelago, Crescent, Surprise me)
- **Bring it to life** — your sketch rises from the sea as a 3D island with beaches, forests, palms, a village, a lighthouse, a waterfall, birds, and a sailboat
- **Change the mood** — dawn → noon → sunset → night slider (stars, moon, milky way, fireflies, aurora), plus an animated day cycle
- **Switch biomes** — Tropical, Alpine, Desert, Arctic, Fantasy
- **Weather** — clear → rain → storm (lightning, whitecaps), clearing into a rainbow
- **Play** — click to plant trees (click water for a splash), cinematic flythrough, ambient generated sound, island name generator + playful stats
- **Share** — your sketch, biome, and time of day are encoded in the URL hash; save a framed postcard PNG

## How it works

Your drawing becomes a heightmap. Terrain is colored by height and slope (sand, grass, forest, rock, snow), trees/village/lighthouse are placed procedurally with a deterministic seed (so switching biomes keeps the same forest and village), water uses a depth-aware shader with shoreline foam, and everything renders with instancing + adaptive quality so it stays smooth on phones.

## Tech

- Three.js (WebGL), inlined — single file, ~950 KB
- Vanilla JS + Canvas for the sketch pad
- WebAudio for generated ambient sound (off by default)
- Google Fonts with system-font fallback (the only external request)

## Status

Built iteratively in phases. Deployed on Vercel from `main` — every push redeploys automatically.
