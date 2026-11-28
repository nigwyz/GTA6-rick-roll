# Grand Theft GTA — Browser Launch Clone

A pixel-faithful Next.js clone of <https://grandtheftgta.com/>, the cinematic
"reverse-engineered browser port" launch experience for **Grand Theft GTA**.

The original is a static HTML/CSS/JavaScript app. This project preserves its
markup, stylesheets, artwork, fonts, video renditions, audio cues, and browser
behavior, while wrapping the document shell in Next.js App Router components.

> This is an unaffiliated fan-port recreation. Grand Theft Auto names, logos,
> artwork, and footage belong to Rockstar Games, Take-Two Interactive, or their
> licensors. Do not use it for impersonation or commercial redistribution.

## Run it

```bash
npm install
npm run dev        # http://localhost:3000
```

Production:

```bash
npm run build
npm start          # http://localhost:3000
```

Canonical and Open Graph URLs use your own origin. It defaults to
`http://localhost:3000`; set `NEXT_PUBLIC_SITE_URL` before building when
deploying:

```bash
NEXT_PUBLIC_SITE_URL=https://your-domain.example npm run build
```

Checks:

```bash
npm run check      # lint + typecheck + production build
```

> `next.config.ts` keeps `output: "standalone"` for the bundled Dockerfile.
> `next start` prints a harmless warning about that mode; the server still runs.

## The experience

The clone reproduces the full source sequence:

1. **Loading screen** — key art, logo, simulated download progress, asset
   readout, and the early **Start** prompt at 36%.
2. **Cover** — GTA VI-style key-art collage, title motion video, and
   **PLAY GTGTA**.
3. **Studio intro** — the 15-second studio sting.
4. **Initial setup** — navigation experience, UI text size, subtitles,
   brightness calibration, and finish confirmation.
5. **Advanced settings** — control scheme, controller diagram, gameplay,
   display, UI, camera, and audio tabs; custom key bindings; previews.
6. **Legal notices** — copyright, a five-second photosensitivity warning, and
   terms/privacy acceptance.
7. **Opening cinematic** — the 250-second opening cut, including the
   "presents" music-video section and live visitor footer.
8. **Wasted ending** — the end card with share/follow prompts.

Keyboard, gamepad, and on-screen touch controls are wired up. Portrait phones
show the "Rotate to landscape" dialog.

## Project map

| Source | Clone |
| --- | --- |
| `/` static document | `src/app/page.tsx` + `src/components/sites/gtgta/LaunchExperience.tsx` |
| `launch.css`, `touch-controls.css`, `scenery.css`, `settings.css`, `settings-previews.css`, `controller.css` | `src/app/site.css` (concatenated in source order) |
| `launch.js`, `settings.js`, `settings-data.js`, `settings-previews.js`, `controller.js`, `controller-input.js`, `keyboard-bindings.js`, `menu-audio.js`, `scenery.js`, `scroll-fade.js`, `touch-controls.js`, `visit-counter.js` | `public/*.js`, loaded in order by `GameRuntime.tsx` after hydration |
| `assets/*` | `public/assets/*` |
| `media-worker.js` | `public/media-worker.js` |
| `/api/visitors`, `/api/visitors/live` | `src/app/api/visitors/**` (in-memory SSE implementation) |

### Components

- `BrandDefs.tsx` — PlayStation symbol `<symbol>` definitions.
- `LoadingScreen.tsx` — `#loading` artwork and `#loading-hud` progress.
- `Cover.tsx` — key art, title video, and play prompt.
- `CinemaFooter.tsx` — share/follow links and visitor counter.
- `TouchPad.tsx` — on-screen Xbox-style controls.
- `Overlays.tsx` — fullscreen tools, key-binding dialog, rotate dialog, font error.
- `LaunchExperience.tsx` — composes the document body.
- `GameRuntime.tsx` — mounts the source runtime after React hydration.

### Why the original scripts?

The source is a game-like cinematic state machine rather than a content site.
Its 12 classic scripts share one global lexical scope and drive the DOM by ID.
The React layer reproduces that DOM exactly and loads the scripts in their
original order once hydration is complete. This keeps every observed behavior
(focus management, ARIA announcements, video rendition fallback, gamepad input,
service-worker media caching) identical to the source while leaving the page
shell editable in React.

## Assets

- Video renditions downloaded: **1280 (`-720`)** and **1920** for `studio`,
  `downloading`, `opening`, `wasted`, and `title` (~612 MB total).
- The MP4s are gitignored. After a fresh checkout, restore them with
  `bash scripts/download-assets.sh`.
- The source also offers 2560 (`-1440`) and 3840 (`-2160`) renditions. Those
  are not bundled; `launch.js` automatically lowers the rendition when a file
  is missing, so larger displays fall back to 1920.
- Images, fonts, app icons, OG art, calibration SVG, and seven UI `.wav` cues
  are included under `public/assets/`.

## Visitor counter

The source's footer counts page loads. The clone implements a small in-memory
SSE endpoint:

- `POST /api/visitors` registers a random visit ID.
- `GET /api/visitors/live` returns `data: <count>` for a plain fetch and an
  SSE stream of `{ count, online }` snapshots for `EventSource`.

The count starts at zero and resets when the server restarts. Swap
`src/lib/visitor-store.ts` for a database or hosted counter for persistence.

## Verified

- `npm run typecheck` — pass.
- `npm run lint` — pass (0 errors).
- `npm run build` — pass; `/` prerendered, API routes dynamic.
- Production server on port 3001 — pass.
- Playwright desktop 1920×1080: loading → cover → studio → setup → settings →
  legal → terms → prologue → wasted ending.
- Playwright mobile 390×844 portrait (rotate dialog) and 844×390 landscape.
- Service worker takes control and media Range requests return `206`.
- Visitor SSE shows the total and online count in the cinematic footer.

See [`docs/research/gtgta/README.md`](docs/research/gtgta/README.md) for the
page brief, state map, and comparison notes.
# GTA6-rick-roll
