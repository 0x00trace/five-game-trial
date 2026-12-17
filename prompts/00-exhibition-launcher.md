# ONE-SHOT META-PROMPT — SESSION 00: `THE EXHIBITION LAUNCHER`

> **Target Directory:** Repository Root (`./` — `package.json`, `index.html`, `scripts/`)
> **Role:** Unified Museum Gallery Shell, Live Workspace Discovery Server & Zero-Dependency Static Exhibition Bundler
> **Art Direction:** Curatorial Dark-Museum Editorial Typography, Per-Exhibit Chromatic Accents, Bespoke Vector Heraldry & Ambient Kinematic Canvas
> **Kinematic Thesis:** Multi-Anchor 2D **FABRIK Inverse Kinematics** Cursor-Tracking Skeletal Backdrop (`<canvas>`) Echoing the Mathematical IK Core of All Five Exhibits

---

## 1. Mission & Non-Negotiable Isolation Rules

Build **THE EXHIBITION LAUNCHER**, the unified museum gallery shell, live discovery server, and static deployment bundler for **The Five-Game Trial**.

Whether run **before Session 01** (when `0 / 5` games exist) or **after any combination of Sessions 01–05**, the launcher dynamically detects which prototypes have been built, lets players launch installed exhibits seamlessly, lets developers inspect or copy one-shot prompts for pending sessions, and packages all completed games into a single static `dist/` folder deployable anywhere.

### Strict Workspace & Non-Destructive Isolation Rules
1. **Work exclusively on the root launcher files:**
   - `package.json`
   - `index.html`
   - `scripts/build-library.mjs`
   - `scripts/serve-library.mjs`
2. **Never touch game or prompt directories:** Do NOT create, modify, overwrite, or delete anything inside `games/`, `prompts/`, `README.md`, or `DESIGN_BIBLE.md`. Any existing `games/0X-*/` directories must remain completely untouched unless `npm run build` / `npm run build:all` is explicitly invoked to build and copy their `dist/` output.
3. **Zero root npm dependencies:** Do NOT add external `dependencies` or `devDependencies` to the root `package.json`. `scripts/serve-library.mjs` and `scripts/build-library.mjs` must use **100% built-in Node.js ESM standard library modules** (`node:http`, `node:fs`, `node:path`, `node:child_process`, `node:url`) so `npm start` boots instantaneously on a fresh clone with zero `npm install` step at the root.
4. **Zero external CDN dependencies in `index.html`:** Do NOT load external Google Fonts, CSS frameworks, icon libraries, or JS bundles from remote CDNs. All styling, SVG emblems, and FABRIK canvas math must be 100% self-contained.

---

## 2. Game Discovery & URL Routing Contract

Every game built in Sessions `01` through `05` adheres to a strict integration contract that the launcher MUST honor:

1. **Canonical Slug Registry (`GAME_SLUGS`):**
   - `01-ironbark`
   - `02-three-breaths`
   - `03-candlemakers-menagerie`
   - `04-vespera-glasswing`
   - `05-hadal-reach`
2. **Installation Detection:**
   - In **Live Workspace Mode** (`npm start` / `npm run dev`), an exhibit is **Installed** iff `games/<slug>/dist/index.html` exists on disk.
   - In **Static Bundle Mode** (`npm run preview` / deployed `dist/`), an exhibit is **Installed** iff `dist/play/<slug>/index.html` exists (recorded in `dist/library-status.json`).
3. **Two-Level Play URL & Escape-Hatch Alignment (`./play/<slug>/index.html?gallery=1`):**
   - Every game is built with Vite `base: './'` and checks `window.location.search.includes('gallery=1')`. When `?gallery=1` is present, pressing `Shift+Escape` or clicking the in-game `← ARCHIVE` badge navigates to `../../index.html`.
   - Therefore, the launcher MUST mount and serve every game at `./play/<slug>/index.html?gallery=1` (exactly two directory levels below `/` so `../../index.html` resolves cleanly back to the root gallery `index.html` in both Live Workspace Mode and Static Bundle Mode!).
4. **Live Status JSON Endpoint (`./library-status.json`):**
   - Frontend fetches `./library-status.json` (`cache: 'no-store'`), expecting:
     ```json
     {
       "generatedAt": "2026-12-17T00:00:00.000Z",
       "games": {
         "01-ironbark": {
           "installed": true,
           "playUrl": "./play/01-ironbark/index.html?gallery=1"
         },
         "02-three-breaths": {
           "installed": false,
           "playUrl": null
         }
       }
     }
     ```
   - Re-poll status automatically whenever the browser tab regains focus (`visibilitychange` / `focus`) so if a developer finishes building a game in another terminal and switches back to the browser tab, the exhibit card flips from **Awaiting Session** to **Installed • Ready** automatically without even pressing refresh.

---

## 3. Visual Identity, Kinematic Canvas & Curatorial UI (`index.html`)

`index.html` must feel like walking into a quiet, architectural modern-art exhibition catalog—refined, atmospheric, high-contrast, and immediately legible—never a generic developer dashboard or SaaS template.

### Palette & Typography
- **Gallery Surfaces:** `#0B0B0F` (deep obsidian hall background), `#13141B` → `#191B25` (elevated museum plinth cards with subtle 165° gradient and 3px top chromatic accent bar), `rgba(236, 224, 200, 0.13)` hairline borders brightening on hover.
- **Archival Ink & Metals:** `#F3ECE0` (warm parchment primary ink), `#9F9A90` (curatorial note muted ink), `#D9AE5F` (burnished brass eyebrow & counter highlights), `#35D99C` (crisp emerald `INSTALLED • READY` live badge).
- **Editorial Font Pairing:** Classical literary old-style serif stack (`"Iowan Old Style", "Palatino Linotype", "Book Antiqua", Georgia, serif`) for display titles and curatorial pitches, paired with tracked uppercase system monospace (`ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace`) for slot indices, technical pillar labels, badges, and actions.

### Ambient 2D FABRIK Kinematic Backdrop (`<canvas id="ik-backdrop">`)
- Render a full-viewport fixed background `<canvas>` (`pointer-events: none`, subtle ~0.35 opacity) running at 60 FPS (`devicePixelRatio`-aware resize handling).
- Anchor **3 multi-segment articulated bone chains** (5–7 segments each) around the viewport perimeter.
- Each frame, smoothly ease a shared cursor attractor toward `pointermove` coordinates overlaid with gentle per-chain harmonic orbital phase drift (`cos/sin`), and solve every joint chain via **true Forward-And-Backward Reaching Inverse Kinematics (FABRIK)**:
  1. *Backward pass:* Set end-effector to chain goal, pull each parent joint along its segment vector to exact segment length `segLen`.
  2. *Forward pass:* Re-pin root joint to its viewport anchor, pull each child joint outward to exact `segLen`.
- Draw delicate burnished-brass bone links (`rgba(217, 174, 95, 0.22)`) and warm parchment joint nodes (`rgba(243, 236, 224, 0.35)`), subtle enough never to compete with text readability while giving the gallery unmistakable living kinematic soul.

### Gallery Header, 5 Exhibit Plinth Cards & Prompt Inspector Modal
1. **Exhibition Header:**
   - Eyebrow: `Three.js // Procedural Sculpting // Skeletal IK // WebAudio Synthesis`
   - Title: `THE FIVE-GAME TRIAL`
   - Curatorial thesis subtitle & bordered live status pill: `EXHIBITS INSTALLED: X / 5` (plus a subtle `DESIGN BIBLE` viewer button if `./DESIGN_BIBLE.md` is served).
2. **The 5 Canonical Exhibit Cards:**
   Render responsive grid cards (`repeat(auto-fit, minmax(350px, 1fr))`) for all 5 sessions with their exact per-exhibit accent color, custom inline geometric SVG emblem banner, genre, pitch, and 3 technical spec rows (**Shader**, **Rig & IK**, **Audio**):
   - **Session 01 (`01-ironbark`) — `IRONBARK: STRIDER OF THE ASH`**
     - *Accent:* `#2EC4B6` / warm terracotta glow `rgba(200, 75, 49, 0.34)`
     - *Genre:* Tactical Walker Traversal & Harpoon-Physics Action
     - *Specs:* Moebius *ligne-claire* Sobel ink outlines, cross-hatch shadows & desert watercolor | Quadruped 3-joint FABRIK terrain gait, spring suspension & brace-talon IK | Karplus-Strong desert strings, bowed brass & IK-synced hydraulic footfalls
     - *SVG Emblem:* Stylized 4-legged strider carapace silhouette with articulated leg polylines & dorsal harpoon vector.
   - **Session 02 (`02-three-breaths`) — `THREE BREATHS`**
     - *Accent:* `#E0434B` / cinnabar wash `rgba(200, 29, 37, 0.32)`
     - *Genre:* 1v1 Precision Stance Sword-Parry Boss Rush
     - *Specs:* Living *Sumi-e* ink-wash on washi paper, dry-brush bleed & persistent snow ink splatters | Two-handed 3D blade-bind weapon intersection parry IK & Mikiri spear-pin foot IK | Breath shakuhachi flute, posture-reactive taiko drums & modal ringing steel
     - *SVG Emblem:* Broken *ensō* brush circle intersected by crossed ivory & gold katana strokes.
   - **Session 03 (`03-candlemakers-menagerie`) — `THE CANDLEMAKER'S MENAGERIE`**
     - *Accent:* `#F6C667` / beeswax amber glow `rgba(246, 198, 103, 0.28)`
     - *Genre:* Tactile Stop-Motion Clockwork Diorama Puzzle-Box
     - *Specs:* Subsurface-scattered beeswax candlelight, 12fps thumbprint clay boil & tilt-shift DoF | 19-bone 5-finger pinch/bend/cup puppeteer Hand IK + Pip look-at & two-arm reach IK | Tempo-reactive winding music-box celesta tines, clay ASMR & melodic squeaks
     - *SVG Emblem:* Warm glowing candle-flame tear above a wax orb flanked by twin brass clockwork gears.
   - **Session 04 (`04-vespera-glasswing`) — `VESPERA: GLASSWING`**
     - *Accent:* `#38D9F5` / stained-glass violet `rgba(141, 47, 201, 0.34)`
     - *Genre:* High-Speed Aerial Rhythm-Flow & Sky-Titan Arcade
     - *Specs:* Art-Nouveau thin-film iridescent leaded stained glass, gold filigree & cloud god-rays | 24-bone arc-length serpentine flight-trail spine + 4-wing 3-bone aerodynamic fold IK | 120-BPM beat-quantized Eb-Lydian glass marimba & multi-formant celestial choir
     - *SVG Emblem:* Faceted geometric stained-glass wings bisected by a burnished gold vertical spine seam.
   - **Session 05 (`05-hadal-reach`) — `HADAL REACH`**
     - *Accent:* `#39FF88` / abyssal phosphor `rgba(14, 72, 62, 0.42)`
     - *Genre:* 1st-Person Neutral-Buoyancy Salvage & Acoustic Stealth Thriller
     - *Specs:* 1970s cassettpunk 3D dive-visor gauges, floodlight caustics & 3D phosphor sonar scanlines | World-locked 1st-person dual Exo-Arm rung-pull/torch IK + 8-limb ceiling-crawler FABRIK | HRTF 3D spatial hydrophone pipe scrapes, fear-reactive visor breath & sonar echoes
     - *SVG Emblem:* Concentric P31 phosphor sonar range rings, center ping pip, and sweep vector line.
3. **Interactive Card Actions & Spec Modal:**
   - **Installed Exhibit:** Primary accent button **`Launch Prototype →`** (`href="./play/<slug>/index.html?gallery=1"`) + **`View Spec`** button.
   - **Pending Exhibit:** **`Copy Session Prompt`** button copying `Read and execute prompts/<promptFile> end-to-end.` via `navigator.clipboard.writeText` with temporary `Copied Command ✓` confirmation state (and `prompt()` fallback) + **`View Spec`** button.
   - **Spec Inspector Modal:** Clicking **`View Spec`** opens a blurred-backdrop modal fetching `./prompts/<promptFile>` (or `./DESIGN_BIBLE.md` for the Design Bible button) into a clean scrollable monospace viewer, dismissible via `CLOSE` button, clicking the backdrop, or pressing `Escape`.
4. **Exhibition Footer:**
   - Displays `ISOLATION CONTRACT: ZERO SHARED RUNTIME CODE ACROSS GAMES/01..05` and `IN-GAME SHORTCUT: SHIFT + ESC RETURNS TO EXHIBITION`.

---

## 4. Node.js ESM Server & Static Bundler Specification

### `package.json`
Configure root `package.json` with `"type": "module"`, `"private": true`, zero dependencies, and five clean scripts:
- `"start": "node scripts/serve-library.mjs"`
- `"dev": "node scripts/serve-library.mjs"`
- `"build": "node scripts/build-library.mjs"`
- `"build:all": "node scripts/build-library.mjs --rebuild"`
- `"preview": "node scripts/serve-library.mjs --static"`

### `scripts/build-library.mjs`
1. Export `GAME_SLUGS` (`['01-ironbark', '02-three-breaths', '03-candlemakers-menagerie', '04-vespera-glasswing', '05-hadal-reach']`) so `serve-library.mjs` imports the exact same list.
2. When executed directly:
   - Parse `--rebuild` flag. Remove any previous root `dist/` and create `dist/play/` and `dist/prompts/`.
   - Loop through `GAME_SLUGS`:
     - If `games/<slug>/package.json` exists AND (`--rebuild` is passed OR `games/<slug>/dist/index.html` is missing), run `npm install` (if `games/<slug>/node_modules` is absent) followed by `npm run build` inside `games/<slug>` with `stdio: 'inherit'`.
     - Check whether `games/<slug>/dist/index.html` now exists. Record `{ installed, playUrl: installed ? './play/' + slug + '/index.html?gallery=1' : null }` in the status map.
     - If installed, recursively copy `games/<slug>/dist/` into `dist/play/<slug>/`.
   - Copy root `index.html` → `dist/index.html`, copy `DESIGN_BIBLE.md` → `dist/DESIGN_BIBLE.md` (if present), and copy `prompts/*.md` → `dist/prompts/*.md` so the **View Spec** modal works identically on static hosts!
   - Write `dist/library-status.json` (`{ generatedAt, games }`) and log a clear summary (`X/5 games installed`).

### `scripts/serve-library.mjs`
1. Support two modes on `PORT = Number(process.env.PORT || 4170)`:
   - **Default (Live Workspace Mode):** Serves directly from the live workspace without requiring `npm run build` at root!
     - `GET /` or `/index.html` → root `index.html`
     - `GET /library-status.json` or `/api/status` → dynamically scans `games/<slug>/dist/index.html` on every request (`Cache-Control: no-store`)
     - `GET /play/<slug>` or `/play/<slug>/*` → validates `<slug>` against `GAME_SLUGS` (redirecting `/play/<slug>` to `/play/<slug>/` if trailing slash is omitted so relative `./assets/*` URLs resolve properly!) and serves safely from `games/<slug>/dist/*`
     - `GET /prompts/<name>.md` → serves safely from `prompts/<name>.md`
     - `GET /DESIGN_BIBLE.md` → serves root `DESIGN_BIBLE.md`
   - **`--static` Mode (`npm run preview`):**
     - Serves `/library-status.json` reflecting `dist/play/<slug>/index.html` (or the static `dist/library-status.json`) and serves all static paths safely from `dist/`.
2. **Security & MIME Correctness:**
   - Implement a strict `safeJoin(baseDir, requestSubPath)` helper using `path.resolve` and verifying `resolved.startsWith(baseDir + path.sep)` to block any directory traversal (`..`).
   - Support complete MIME types for `.html`, `.js`, `.mjs`, `.css`, `.json`, `.md`, `.svg`, `.png`, `.jpg`, `.jpeg`, `.webp`, `.wasm`, `.glb`, `.gltf`, `.woff2`, `.ico`.

---

## 5. Project Architecture & Mandatory Self-Verification Loop

### Root Launcher Layout
```text
five-game-trial/
├── package.json                  # Zero-dependency ESM scripts (start, dev, build, build:all, preview)
├── index.html                    # Curatorial gallery UI, 2D FABRIK canvas backdrop & spec viewer modal
└── scripts/
    ├── build-library.mjs         # Builds/packages available games/*/dist + prompts into static dist/
    └── serve-library.mjs         # Zero-dependency live workspace & static bundle HTTP server (:4170)
```

### Mandatory Pre-Completion Verification (DO NOT SKIP)
Before finishing your session, execute every check below and fix any issue discovered:
1. **Syntax & Zero-Dependency Check:**
   - Run `node --check scripts/build-library.mjs` and `node --check scripts/serve-library.mjs` and verify zero syntax errors and zero `node_modules` required at the repository root.
2. **Static Exhibition Build Verification:**
   - Run `npm run build` at the repository root and confirm it exits `0`, produces `dist/index.html`, `dist/library-status.json`, and `dist/prompts/*.md` (plus `dist/play/<slug>/index.html` for any games currently built in `games/`).
3. **Live Headless Browser & HTTP Verification:**
   - Start `npm start` (listening on `4170` or an available `PORT`), verify `GET /library-status.json` returns valid JSON containing all 5 canonical slugs, and open the gallery in headless Chromium/Playwright.
   - Assert **zero** `pageerror` and **zero** `console.error`.
   - Programmatically capture and visually inspect (read the PNG files!) **at least 2 screenshots**:
     1. **Main Exhibition Gallery:** Verify dark-museum editorial typography, animated brass FABRIK kinematic chains visible on the background canvas, accurate `EXHIBITS INSTALLED: X / 5` counter pill, and all 5 chromatic exhibit cards with crisp vector SVG emblems.
     2. **Open Meta-Prompt Spec Modal:** Click a card's **`View Spec`** button, verify the markdown specification loads cleanly inside the modal without layout overflow, and verify pressing `Escape` dismisses it cleanly.
   - Stop the background verification server cleanly before concluding!
