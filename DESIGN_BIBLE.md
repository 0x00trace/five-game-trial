# FIVE-GAME TRIAL — Master Design Bible & Execution Architecture

## Vision & North Star

A curated library of **5 standalone, visually arresting, deeply playable 3D game-jam prototypes** built in **Three.js + TypeScript + Vite**.

Every game in this collection is built in **its own dedicated one-shot session**, completely isolated from the others, adhering to five non-negotiable pillars:

1. **Zero Genre Overlap:** Five distinct genres, camera perspectives, control paradigms, emotional registers, and gameplay rhythms.
2. **Zero Programmer Placeholder Art:** Raw un-sculpted primitives (`BoxGeometry`, `SphereGeometry`, `CylinderGeometry` stick-figures) are strictly banned for characters, creatures, and hero props. Every game uses bespoke procedural sculpting (lofted Catmull-Rom cross-sections, lathed hulls, subdivided/SDF organic surfaces, procedural UV/normal/AO/roughness maps) and its own unmistakable custom GLSL shader + post-processing pipeline.
3. **True Skeletal Rigging, Animation & Runtime IK:** Every hero, vehicle, companion, hand, and enemy is a vertex-weighted `THREE.SkinnedMesh` bound to an explicit `THREE.Skeleton` bone tree, combining authored `THREE.AnimationClip` keyframe motion (`THREE.AnimationMixer`) with real-time mathematical **Inverse Kinematics (IK)** (FABRIK, Two-Bone Analytical IK with pole-vector stabilization, spline-chain kinematics, look-at/twist constraints) and second-order spring dynamics.
4. **100% Bespoke Synthesized Audio & Diegetic Presentation:** Every game synthesizes its own music, reactive dynamic stems, and spatial Foley purely via the Web Audio API—paired with world-integrated, art-directed UI/typography (zero generic floating Bootstrap/HTML HUD boxes).
5. **Complete 3–6 Minute Authored Jam Arc:** Live interactive 3D title diorama → 15-second seamless in-world onboarding (no walls of text) → 3 escalating phases/encounters → memorable climax → crisp Victory/Defeat state with instant one-input replay.

---

## The 5-Game Lineup at a Glance

| # | Slug | Title | Genre & Camera | Art Direction & GLSL Pipeline | Rigging, Animation & IK Showcase | Core Loop & WebAudio Soul |
|---|------|-------|----------------|-------------------------------|----------------------------------|---------------------------|
| **01** | `01-ironbark` | **IRONBARK: STRIDER OF THE ASH** | Tactical Walker Traversal & Harpoon-Physics Action *(3rd-Person Orbit)* | Moebius *ligne-claire* comic ink (Sobel depth/normal variable-weight outlines), procedural cross-hatch shadows, sun-bleached desert watercolor | 4-legged 3-joint FABRIK terrain gait, spring-damped chassis suspension, brace-stance talon planting IK, dorsal harpoon-turret aim/recoil IK + catenary chain | Fire physics chain-harpoon to impale agile sand-skimmers or stone ruins; plant all 4 legs via brace-IK to winch/slam predators, topple pillars, and anchor against storm gusts across 3 canyon beacons. Bowed desert brass & hydraulic pistons. |
| **02** | `02-three-breaths` | **THREE BREATHS** | 1v1 Precision Stance Sword-Parry Boss Rush *(Cinematic Lock-On Side/3Q Duel)* | Living Japanese *Sumi-e* ink-wash scroll on textured washi paper, dry-brush motion bleed, persistent crimson & gold ink clash splatters on snow | Blended martial `AnimationClip` guard poses + real-time 2-bone analytical arm/wrist + torso-twist **blade-bind parry IK** at exact 3D weapon intersection, plus lunge foot-plant IK | Shift smoothly between High, Left, and Right guard vectors + Sweep-Vault and Thrust-Counter across 3 distinct martial guardians; shatter Posture for a stark black-and-crimson Iaijutsu lethal stroke. Shakuhachi breath, taiko drums, modal ringing steel. |
| **03** | `03-candlemakers-menagerie` | **THE CANDLEMAKER'S MENAGERIE** | Tactile Stop-Motion Diorama Puzzle-Box *(Tilt-Shift Macro Orbit)* | Hand-sculpted thumbprint claymation, felt & subsurface-scattered beeswax candlelight, shallow tilt-shift bokeh, subtle 12/24fps clay micro-boil | Dual-scale IK: cursor drives a giant sculpted **forearm + wrist + 5-finger grab/pinch/cup IK hand**, while tiny wax sprite "Pip" uses bouncy bipedal foot IK, head/ear look-at IK, and two-arm reach-up IK | Tiny wax companion Pip scurries toward lantern warmth with a slowly melting head-wick; pinch/wind brass gears, bend malleable copper bridges, cup fingers to shield drafts, and gently scoop Pip into your palm across 4 rotating music-box dioramas. Winding celesta/kalimba tines & tactile clay ASMR. |
| **04** | `04-vespera-glasswing` | **VESPERA: GLASSWING** | High-Speed Aerial Rhythm-Flow & Titan Arcade *(Dynamic High-FOV Chase)* | Art-Nouveau iridescent leaded stained-glass (thin-film Fresnel refraction, gold filigree seams), volumetric cloud-cathedral god-rays, bloom slipstreams | 24-bone serpentine spine spline-trail kinematics (body physically carves through head's 3D flight curve) + 4-wing 3-bone aerodynamic fold/flare IK | Thread beat-synced chord-rings, ride cloud slipstreams, and barrel-roll with tight wing-fold IK past spires for near-miss boost—evolving a live synth-choir score and spiraling along 3 colossal Choir Leviathans to shatter crystal anchors and dive through their cores. Beat-quantized glass marimba & lush synth choir. |
| **05** | `05-hadal-reach` | **HADAL REACH** | 1st-Person Neutral-Buoyancy Salvage & Acoustic Stealth Thriller *(Diegetic Dive-Helmet Visor)* | 1970s industrial cassettpunk, volumetric abyssal floodlight murk, visor glass refraction/condensation, phosphor sonar pulse echo scanline shader | 1st-person dual hydraulic Exo-Manipulator arms (physical rung-clamp pull locomotion + plasma-torch recoil IK) + 8-limbed blind Brittle-Star predator wall-crawling FABRIK IK | Pull yourself hand-over-hand via left/right Exo-Claws through a tilted sunken wreck; balance noisy plasma-cutting of 3 black-box pods and sonar pings against an analog decibel needle while freezing in dark alcoves as the blind trench predator feels across pipes inches from your visor. HRTF 3D spatial hydrophone creaks, visor breathing, sonar echoes. |

---

## Repository Layout & Strict Isolation Contract

```text
five-game-trial/
├── README.md                             # Quickstart & Session 0–5 execution roadmap
├── DESIGN_BIBLE.md                       # Master vision, lineup & isolation contract
├── prompts/
│   ├── 00-exhibition-launcher.md         # Standalone One-Shot Meta-Prompt for Session 0 (Root Launcher)
│   ├── 01-ironbark.md                    # Standalone One-Shot Meta-Prompt for Session 1
│   ├── 02-three-breaths.md               # Standalone One-Shot Meta-Prompt for Session 2
│   ├── 03-candlemakers-menagerie.md      # Standalone One-Shot Meta-Prompt for Session 3
│   ├── 04-vespera-glasswing.md           # Standalone One-Shot Meta-Prompt for Session 4
│   └── 05-hadal-reach.md                 # Standalone One-Shot Meta-Prompt for Session 5
├── package.json                          # Built in Session 0 (Zero-dependency root launcher scripts)
├── index.html                            # Built in Session 0 (Unified 5-Game Exhibition Museum Gallery)
├── scripts/
│   ├── build-library.mjs                 # Built in Session 0 (Builds & bundles games + specs into dist/)
│   └── serve-library.mjs                 # Built in Session 0 (Live workspace & static museum server)
└── games/
    ├── 01-ironbark/                      # Built in Session 1 (100% isolated Vite + TS + Three.js app)
    ├── 02-three-breaths/                 # Built in Session 2 (100% isolated Vite + TS + Three.js app)
    ├── 03-candlemakers-menagerie/        # Built in Session 3 (100% isolated Vite + TS + Three.js app)
    ├── 04-vespera-glasswing/             # Built in Session 4 (100% isolated Vite + TS + Three.js app)
    └── 05-hadal-reach/                   # Built in Session 5 (100% isolated Vite + TS + Three.js app)
```

### Session 0 — The Exhibition Launcher Contract (`package.json`, `index.html`, `scripts/`)
- **Zero-Dependency Root Architecture:** Built in its own dedicated one-shot session via [`prompts/00-exhibition-launcher.md`](./prompts/00-exhibition-launcher.md) using 100% built-in Node.js ESM modules and self-contained HTML/CSS/Canvas/SVG (featuring a live multi-chain 2D **FABRIK Inverse Kinematics** cursor-tracking backdrop and in-app Meta-Prompt Spec Modal).
- **Dynamic Live & Static Discovery:** Automatically detects whichever `games/0X-<slug>/dist/index.html` bundles exist (`npm start` on port `4170`), mounts playable exhibits at `./play/<slug>/index.html?gallery=1` so relative `../../index.html` return links resolve cleanly, and packages completed exhibits into a single static `dist/` bundle via `npm run build`.

### Integration Rules for Every Game (`games/0X-<slug>/`)
1. **Complete Runtime & Dependency Isolation:** Each game directory owns its own `package.json`, `tsconfig.json`, `vite.config.ts`, `index.html`, and `src/`. Games MUST NOT import code, shaders, rigs, audio utilities, or CSS from any sibling game or from the root directory.
2. **Relative Base Path (`base: './'`):** Every game's `vite.config.ts` MUST set `base: './'` and output to `dist/` so that:
   - Running `npm run dev` inside `games/0X-<slug>/` runs the game standalone during development.
   - Running `npm run build` inside `games/0X-<slug>/` produces `games/0X-<slug>/dist/index.html`, which the root Exhibition Launcher (`npm start` or `npm run build` at repo root) immediately detects, marks as **INSTALLED**, and launches seamlessly!
3. **Return-to-Library Escape Hatch:** If launched with `?gallery=1` in the URL (appended automatically by the root Exhibition Launcher), pressing `Shift+Escape` or clicking a subtle unobtrusive corner back-link returns to `../../index.html`.

---

## How to Run Each Session (0 through 5)

Start a fresh AI session at the repository root for one target at a time and pass the corresponding prompt:

- **Session 0 (Exhibition Launcher):** *"Read and execute `prompts/00-exhibition-launcher.md` end-to-end."*
- **Session 1:** *"Read and execute `prompts/01-ironbark.md` end-to-end."*
- **Session 2:** *"Read and execute `prompts/02-three-breaths.md` end-to-end."*
- **Session 3:** *"Read and execute `prompts/03-candlemakers-menagerie.md` end-to-end."*
- **Session 4:** *"Read and execute `prompts/04-vespera-glasswing.md` end-to-end."*
- **Session 5:** *"Read and execute `prompts/05-hadal-reach.md` end-to-end."*

Once **Session 0** is complete (even after just 0, 1, or 2 game sessions are built), run `npm start` from the repository root to open the **Exhibition Launcher** (`http://localhost:4170`), inspect specs, copy session commands, and play every completed prototype in the collection.
