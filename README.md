# Halion — Augmented Human Mind

Scroll-driven cinematic site rebuilt from a reference screen recording.
React + TypeScript · Vite · Three.js / React Three Fiber · GSAP ScrollTrigger · Lenis · Tailwind CSS.

## Run
```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check + production build to dist/
npm run preview    # serve dist/ locally
```

## How it works
- `src/animations/masterTimeline.ts` — one pinned, scrubbed 10-unit GSAP timeline. It tweens the shared state `S` (`utils/state.ts`) for 3D (turn, zoom, lift, stage, explode, glow) and animates the DOM text in the same timeline, so everything reverses with scroll.
- `src/scenes/ProductScene` — the rig: reads `S` each frame and places the camera and chip (forehead → lift-off → stage).
- `src/scenes/HumanScene` (head), `ChipScene` (glass slab with Fresnel edge, circuit ring, matte washer), `ExplodedScene` (part spacing + label anchor projection).
- `src/components/*` — Navigation (header, dock, menu), Hero, CinematicSections, TechnicalLabels, Footer, Preloader. `Stage` is lazy-loaded and pauses off-screen.
- Nav jump targets: `ANCHORS` in `utils/state.ts` (timeline seconds).

## Configuration
- Copy and layout values are in the components; timing is in `masterTimeline.ts`.
- Quality tiers (`utils/device.ts`): mobile/low-core devices get a lower pixel ratio and cheaper glass. `prefers-reduced-motion` disables Lenis and uses unsmoothed scrub. No WebGL → the text sequence still plays over a black stage.

## Deploy
`npm run build`, then upload `dist/` to any static host (Netlify, Vercel, Cloudflare Pages, S3). No server or env vars needed.

## Assets
Generated, not photographic. `python3 tools/make_assets.py` (needs numpy) rebuilds:
- `public/models/head.glb` — sculpted head, neck and shoulders (~0.7 MB), loaded in `HumanScene`.
- `public/env/studio.hdr` — softbox reflection map (~2 MB), loaded in `ProductScene/Stage`.

To use your own, replace those two files (keep the names), or edit `HEAD_URL` and the `Environment files` path. A custom head must face +Z with the forehead near local (0, 0.52, 0.9), or adjust the chip anchor in `ProductScene.tsx`.
