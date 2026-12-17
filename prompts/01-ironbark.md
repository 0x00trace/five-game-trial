# ONE-SHOT META-PROMPT — GAME 01: `IRONBARK: STRIDER OF THE ASH`

> **Target Directory:** `games/01-ironbark`
> **Genre:** Tactical Multi-Legged Mech-Walker Traversal & Physics-Tether Harpoon Action *(3rd-Person Orbit)*
> **Art Direction:** Moebius (*Jean Giraud*) Franco-Belgian *Ligne-Claire* Comic Ink, Cross-Hatch Shadowing & Sun-Bleached Desert Watercolor
> **Kinematic Thesis:** Quadruped 3-Joint FABRIK Terrain-Stepping Gait + Second-Order Spring Chassis Suspension + Brace-Stance Talon-Planting IK + Dorsal Harpoon-Ballista Aim/Recoil IK

---

## 1. Mission & Non-Negotiable Isolation Rules

Build **IRONBARK: STRIDER OF THE ASH**, a complete, visually jaw-dropping, deeply tactile 3–6 minute 3D game-jam vertical slice in **Three.js + TypeScript + Vite**.

### Strict Workspace & Isolation Rules
1. **Work exclusively inside** `games/01-ironbark/`.
2. **Zero external/sibling code sharing:** Do NOT read, import, or copy code from any sibling directory under `games/`. Every shader, procedural mesh builder, skeleton, IK solver, sound synthesizer, and UI element must be authored specifically for `IRONBARK`.
3. **Zero external network dependencies at runtime:** Do NOT fetch remote `.glb` models, textures, fonts, or `.mp3`/`.wav` files from CDNs. Every 3D mesh, skeleton, texture, GLSL shader, and WebAudio instrument must be 100% self-contained and deterministically generated in code.
4. **Vite config contract:** Configure `vite.config.ts` with `base: './'` and `build.outDir: 'dist'` so the game runs both standalone (`npm run dev`) and inside the root Exhibition Launcher (`games/01-ironbark/dist/index.html`). If `window.location.search.includes('gallery=1')`, render a subtle, unobtrusive *ligne-claire* stamp button (`← ARCHIVE` / `Shift+Esc`) returning to `../../index.html`.

---

## 2. Visual Identity & Custom GLSL Pipeline (*Moebius Ligne-Claire & Watercolor*)

Anyone looking at a screenshot of `IRONBARK` must immediately see an illustrated Franco-Belgian desert graphic novel brought to life at 60 FPS—**never** generic default `MeshStandardMaterial` plastic lighting.

### Color Palette
- **Travertine Sand & Sandstone:** `#EED7B5` (lit dunes), `#D49B6A` (mid-slope terracotta), `#8C533E` (canyon shadow wash)
- **Strider Ceramic & Brass:** `#C84B31` (weathered vermilion enamel carapace), `#D8A84E` (burnished brass joints/pistons), `#2D4059` (charred iron undercarriage)
- **Sacred Patina & Beacon Energy:** `#2EC4B6` (oxidized turquoise glow / beacon fire), `#BFFCF9` (white-hot harpoon spark core)
- **Sky & Ink:** `#5C88C4` → `#F4DEC2` (cobalt zenith fading into dusty warm horizon), `#1B1926` (deep warm sepia-indigo *ligne-claire* ink outlines—never pure `#000000`)

### Required Custom Shaders (`src/shaders/`)
1. **Surface Toon-Watercolor & Procedural Grain Material:**
   - Replace raw PBR shading with quantized 3-band cel-watercolor shading softened by procedural 2D/3D simplex paper-pigment granulation noise at band transitions, warm bounced desert ground-light in downward-facing normals, and crisp Fresnel rim highlights on dust-lit silhouettes.
   - Generate high-resolution procedural `CanvasTexture` / `DataTexture` maps (512×512 or 1024×1024) for cracked vermilion ceramic glaze, brushed brass micro-scratches, and stratified sandstone sediment bands, plus baked per-vertex Ambient Occlusion (`color` / `aAo` attribute) in mechanical crevices.
2. **Full-Screen Post-Processing Pass (*Ligne-Claire* Ink + Cross-Hatching + Paper Tooth):**
   - Render scene color + view-space normals/depth into render targets (`Math.min(window.devicePixelRatio, 2)`).
   - Compute a **Sobel depth + normal-discontinuity edge detector** producing crisp variable-weight ink lines (`#1B1926`): thicker silhouette contours on large depth discontinuities, delicate hairlines on interior mechanical creases, distance-attenuated so far horizons remain airy rather than muddy.
   - In mid-dark and deep shadow regions, overlay screen-space / tri-planar **procedural diagonal ink cross-hatching** (single hatch in mid-shadow, criss-cross hatch in deep shadow).
   - Apply subtle warm cream paper-tooth texture overlay and distant sandstorm atmospheric depth wash.
3. **VFX Craft:**
   - Ribbon-mesh desert wind trails, footstep sand-plume bursts colored to match dune shadow tones, taut vibrating iron harpoon chain with white-turquoise impact sparks, and a towering, churning **Sandstorm Wall** advancing across the western horizon with volumetric layered billowed dust meshes and lightning flickers.

---

## 3. Zero-Placeholder Procedural Sculpting Blueprint (`src/assets/`)

> **STRICT ANTI-PLACEHOLDER BAN:** You are FORBIDDEN from assembling characters, legs, turrets, enemies, or beacons out of raw un-deformed `BoxGeometry`, `SphereGeometry`, `CylinderGeometry`, or `ConeGeometry` primitives. Every visible entity must be built via dedicated procedural sculpting helpers (lofted Catmull-Rom variable-profile tubes, lathed beveled shells, extruded flanged armor plates, subdivided/displaced organic carapaces) with smooth normals and vertex AO.

### Sculpted Assets to Build
1. **The Ironbark Strider (Player Hero Rig):**
   - **Main Carapace Hull:** Asymmetric Beetle-Shrine hull sculpted from lathed & lofted cross-sections—swept ceramic prow visor, layered carapace dorsal plates, twin fluted brass smokestacks puffing heat-shimmer particles, hanging articulated brass prayer-bells and tattered cloth pennants on spring-physics bone chains.
   - **4 Articulated Mechanical-Insectoid Legs:** Each leg comprises sculpted layered segments (swiveling brass coxa housing, flared ceramic femur fairing with exposed inner hydraulic piston rod, curved tapered tibia shin guard, and bifurcated 2-claw tarsus talon footpad)—bound to a smooth multi-bone `THREE.SkinnedMesh` (with flexible bellows/joint-boot skinning across joints plus armored fairing bones so joints flex cleanly without gaps or primitive spheres!).
   - **Dorsal Harpoon-Ballista Turret:** Rotating brass gimbal ring, twin flexed torsion-bow limbs (skinned so limbs bend back under tension when loaded and snap forward on fire!), twin hydraulic loader arms, and barbed turquoise-inlaid harpoon bolt.
2. **Enemy Archetype A — *Dune-Razor Skimmers*:**
   - Fast predatory desert sand-rays / scorpion-skimmers sculpted via lofted anatomical cross-sections: wide crescent cephalic head-shield, 10-bone undulating segmented chitin spine/tail `SkinnedMesh` ending in a glowing stinger barb, and twin articulated mandibles + lateral hydrofoil fins. Carves sinuous wakes across dunes and leaps at the Strider.
3. **Enemy Archetype B — *Slag-Bombardier Carapaces*:**
   - Heavy 6-legged armored canyon beetles with sculpted bulbous obsidian-and-brass mortar abdomen (glowing turquoise-amber slag vents) and 6 multi-jointed legs walking via real procedural hexapod gait IK. Fires telegraphed arcing slag shells until impaled by your harpoon and slammed into rock or crushed beneath a toppled ruin pillar.
4. **Enemy Archetype C (Sector 3 Climax) — *The Ash-Caldera Wyrm*:**
   - Colossal 18-bone armored segmented sand-leviathan circling Beacon III, featuring destructible brass-plated dorsal anchor-rings you must harpoon while Braced to wrench it into collapsing monoliths.
5. **World & Destructible Architecture:**
   - Continuous analytical + noise-sculpted desert canyon heightfield `getTerrainHeightAndNormal(x, z)` progressing across 3 linked sectors (Sun-Bleached Approach → Shattered Aqueduct Canyon → The Ash Caldera), ensuring 100% exact math agreement between rendered terrain vertices and foot/physics queries.
   - Sculpted wind-eroded sandstone arches, ancient aqueduct ribs, **Cracked Stone Obelisks** (inlaid with glowing turquoise fracture seams signaling they can be harpooned & pulled down onto enemies in multi-piece rigid/kinematic collapse!), and **3 Monumental Astrolabe Signal Beacons** with counter-rotating brass rings that spin up when ignited.

---

## 4. Rigging, `AnimationMixer` & Runtime IK Specification (`src/ik/`)

Every creature and the Strider MUST combine `THREE.Skeleton` + `THREE.SkinnedMesh` + `THREE.AnimationMixer` (`THREE.AnimationClip`s) + Runtime Mathematical IK executed in `lateUpdate(dt)` *after* `mixer.update(dt)`.

### Required AnimationClips (`THREE.AnimationMixer`)
- **Strider Clips:** `IdleBoilerHum` (subtle rhythmic boiler expansion, smokestack quiver, pennant flutter), `HarpoonReloadCycle` (torsion limbs drawing back, breech lock), `HitStagger` (hull jolt), `BeaconRoar` (triumphant chassis rear-up & exhaust flare).
- **Skimmer / Bombardier / Wyrm Clips:** `SandSwimUndulate`, `LungeTelegraphWindup`, `HarpoonedThrash` (frantic tail/mandible struggle while impaled on the line!), `MortarChargeSquat`, `DeathCurl`.

### Required Mathematical IK Solvers (NaN-Safe, Pole-Vector-Stabilized)
1. **4-Legged Terrain Gait & 3-Joint Leg IK Solver:**
   - Maintain world-space foot targets for Front-Left (`FL`), Front-Right (`FR`), Rear-Left (`RL`), Rear-Right (`RR`).
   - **Diagonal Gait Scheduler:** Pair `(FL, RR)` in phase `0` and `(FR, RL)` in phase `0.5`. Trigger a step whenever a planted foot drifts beyond `strideThreshold` from its ideal velocity-projected rest offset (`restPos + velocity * leadTime`), provided its opposite diagonal pair is grounded (preventing awkward floating!).
   - **Step Trajectory:** Interpolate stepping foot `p(t)` (`t in [0, 1]`) horizontally via smoothstep and vertically via `sin(pi * t) * stepLiftHeight`, landing accurately on `getTerrainHeightAndNormal(targetX, targetZ)` and emitting a footstep dust puff + synchronized WebAudio hydraulic/sand thud on touchdown (`t === 1`).
   - **NaN-Safe 3-Joint / Analytical + FABRIK Leg Solver:**
     - Hip yaw aligns leg plane toward foot target; upper/lower/ankle chain solved with explicit outward-upward **Pole Vector** so knees NEVER invert, clamping reach distance to `min(dist, totalLen * 0.998)` and guarding all `Math.acos(THREE.MathUtils.clamp(x, -1, 1))`. Align tarsus claw bone to terrain surface normal.
2. **Second-Order Spring-Damper Chassis Suspension & Brace Stance IK:**
   - Drive chassis vertical offset, pitch, and roll via a critically/under-damped second-order spring (`f = 2.4Hz, zeta = 0.65`) tracking the plane of the 4 planted feet PLUS external impulse forces:
     - Firing harpoon kicks hull backward/opposite aim vector.
     - Active harpoon tether pulls chassis toward tethered target (`tensionForce`), visibly leaning the Strider against the pull!
   - **Brace Stance (`Right-Click` or `Space`):** Drops chassis ride height by 35%, widens foot target stance radius by 30%, locks all 4 talons firmly into bedrock with scraping sparks/dust, increases pulling mass 4×, and prevents gale-gust knockback.
3. **Dorsal Turret Aim, Loader-Arm IK & Dynamic Catenary Chain:**
   - Smoothly slew turret yaw/pitch bones toward camera aim ray target; drive twin brass hydraulic loader arms via 2-bone analytical IK onto the moving breech block.
   - Render the deployed harpoon tether as a multi-bone/dynamic catenary spline (`slack` droops naturally via parabola when slack, snaps laser-taut with high-frequency string vibration when winching!).
4. **Spring-Bone Secondary Dynamics:**
   - Hanging brass bells, cloth pennants, and Skimmer tail-fins/antennae use damped spring-verlet rotational lag so every turn, gust, and slam ripples through secondary details.

---

## 5. Core Gameplay Loop, Controls & 3–6 Minute Pacing Arc

### Controls (Responsive, Forgiving, Immediate)
- **`W / A / S / D`:** Strider movement relative to camera heading (smooth acceleration, authentic legged weight without sluggish delay).
- **`Mouse Move`:** Orbit 3rd-person camera & aim dorsal harpoon reticle (Requests Pointer Lock on canvas click during active play; clean `Esc` pause/release).
- **`Left-Click`:**
  - *Untethered:* Fire barbed harpoon bolt (fast projectile with generous hit-cylinder forgiveness on enemies & cracked obelisks).
  - *Tethered (Hold Left-Click):* **High-Torque Winch!** Reels enemy in rapidly OR pulls you/topples cracked stone structures. While winching an impaled Skimmer, strafing **`A / D`** or whipping mouse sweeps the thrashing creature in an arc—**slamming it into canyon walls, boulders, or other enemies for explosive shatter damage!**
- **`Right-Click` or `Space` (Hold):** **Brace Stance!** Plants all 4 talons via IK—supercharges winch torque (required to topple heavy Stone Obelisks, tear armor plates off Bombardiers/Ash-Wyrm, and hold ground when a Sandstorm Gale Gust hits!).
- **`Shift`:** **Boiler Stride-Surge** (short burst of rapid-cadence galloping gait + steam vent burst on 3s cooldown; dashing into a stunned enemy crushes it).
- **`E` or `Q`:** Snap-release harpoon cable instantly.
- **`M`:** Toggle synthesized audio mute.

### Complete 3-Sector Escalation Arc (4–5 Minutes Total)
1. **Interactive 3D Title Diorama:**
   - Game boots directly into a live 60 FPS *ligne-claire* panorama: the Ironbark Strider stands breathing on a wind-swept cliff overlooking the 3 distant unlit Signal Beacons while the dark Sandstorm Wall churns on the horizon. Hand-lettered comic-album title typography (*IRONBARK — STRIDER OF THE ASH*) and a bold inked `[ IGNITE THE MARCH ]` prompt seamlessly sweep the camera into play view with zero loading screen.
2. **Sector I — Sun-Bleached Approach (15-Second Diegetic Onboarding):**
   - Minimalist inked callout glyphs beside targeted world elements teach by doing: harpoon a cracked Sandstone Arch blocking the trail (`BRACE + WINCH` topples it cleanly), impale and whip-slam 3 ambushing Dune-Razor Skimmers, then harpoon-crank the astrolabe wheel of **Beacon I** to send a turquoise beam into the sky (restoring hull integrity & pushing back the encroaching storm wall!).
3. **Sector II — Shattered Aqueduct Canyon:**
   - Elevated canyon slopes showcase the 4-leg terrain gait IK brilliantly. Periodic **Sandstorm Gale Warnings** (rising wind whistle + fluttering pennants 2.5s before impact) reward dropping into **Brace Stance** as sand rips past. Face mixed packs of leaping Dune-Razors and mortar-lobbing Slag-Bombardiers positioned near topple-able aqueduct pillars. Ignite **Beacon II**.
4. **Sector III — The Ash Caldera (Climax Boss Encounter):**
   - The colossal Sandstorm Wall towers right behind the caldera rim. **The Ash-Caldera Wyrm** coils around **Beacon III**. Harpoon its glowing dorsal brass anchor-rings, plant into **Brace Stance** as it tries to drag your Strider across the ash, and winch-wrench it into 3 surrounding Cracked Monoliths—shattering its armor and igniting **Beacon III** to trigger a sweeping harmonic sky-wave that parts the storm!
5. **Victory & Defeat States:**
   - If the Strider's ceramic hull shatters (generous 5-segment diegetic hull carapace gauge + beacon repair) or the Sandstorm Wall swallows an unlit sector, show an atmospheric inked comic-panel defeat screen with instant `[ MARCH AGAIN ]` reset (`R` or click). Victory presents run time, enemies slammed, pillars toppled, and instant replay.

### Game Feel ("Juice") Checklist
- **45ms Hitstop** + white-turquoise ink-flash frame when a harpooned enemy slams at high speed into stone or a monolith crushes a target.
- Directional camera trauma spring + FOV punch on harpoon fire, Boiler Surge, and Beacon ignition.
- Diegetic HUD: NO generic HTML rectangles or system Arial boxes—render hull plates, harpoon tension arc, storm proximity compass, and beacon glyphs in crisp *ligne-claire* inked vector/canvas graphics matching Moebius comic lettering.

---

## 6. 100% Synthesized WebAudio Engine (`src/audio/`)

Build a zero-dependency Web Audio API engine (`AudioContext` unlocked cleanly on first click/key):
- **Score — Frontier Brass & Desert Strings:** Procedural Karplus-Strong plucked acoustic guitar harmonics in D Dorian / Phrygian Dominant over warm bowed-brass low saw/triangle formant swells that intensify dynamically as the Sandstorm Wall nears or combat engages.
- **IK-Synced Mechanical Foley:** Every single IK foot touchdown triggers a terrain-pitched sandstone crunch + low sub-thud + brief pneumatic piston hiss (`white noise -> resonant bandpass sweep`). Brace Stance triggers a heavy metallic 4-talon *CHUNK-GRIND*.
- **Harpoon & Winch Audio:** Torsion-bow twang + whistling bolt flight, metallic modal clang on chitin/stone impact, speed-modulated ratchet clicks rising in pitch with cable tension, and thunderous sandstone collapse rumble on obelisk topple.
- **Beacon Ignition:** Shimmering harmonic bronze temple-bell chord + ascending turquoise resonance sweep.

---

## 7. Project Architecture & Mandatory Self-Verification Loop

### Recommended Clean Source Layout
```text
games/01-ironbark/
├── package.json
├── tsconfig.json
├── vite.config.ts          # MUST include base: './'
├── index.html
└── src/
    ├── main.ts             # Bootstrap, loop, resize, pointer-lock, gallery back-link
    ├── world/              # Analytical heightfield, sectors, destructible obelisks, beacons, storm wall
    ├── assets/             # Sculpted BufferGeometry & SkinnedMesh builders + procedural textures
    ├── ik/                 # 3-joint leg solver, diagonal gait planner, spring suspension, catenary tether
    ├── entities/           # Strider controller, Dune-Razor, Bombardier, Ash-Caldera Wyrm
    ├── shaders/            # Watercolor-cel material, Sobel ligne-claire + crosshatch post-pass
    ├── audio/              # WebAudio desert synth & IK-synced mechanical Foley
    └── ui/                 # Live 3D title overlay, inked diegetic HUD, victory/defeat comic panels
```

### Mandatory Pre-Completion Verification (DO NOT SKIP)
Before finishing your session, you MUST execute every check below and fix any issue discovered:
1. **Clean Production Build:** Run `npm run build` inside `games/01-ironbark` and verify `tsc` and `vite build` succeed with **zero** errors and output `games/01-ironbark/dist/index.html`.
2. **Live Headless Browser WebGL + Console Verification:**
   - Start a local server serving `games/01-ironbark/dist` (or `npm run preview`) and run a headless browser check (Playwright / Puppeteer with WebGL enabled, e.g., `--use-gl=angle --use-angle=swiftshader`).
   - Assert **zero** `pageerror`, **zero** `console.error`, and **zero** WebGL shader compile/link errors.
   - Programmatically capture and visually inspect (read the PNG files!) **at least 4 screenshots**:
     1. **Title Diorama:** Verify Moebius *ligne-claire* ink outlines, desert watercolor palette, sculpted Strider silhouette, and readable comic typography.
     2. **Active Walking on Sloped Dunes:** Verify all 4 sculpted `SkinnedMesh` legs connect cleanly to the hull and plant onto the sloped terrain via IK without floating, detached primitives, or inverted knees.
     3. **Harpoon Winch & Brace Action:** Verify taut catenary chain, braced leg splay, enemy model, and inked HUD clarity.
     4. **Beacon Ignition / Combat Impact:** Verify turquoise beacon sky-beam, cross-hatch shadow contrast, and stable 60 FPS frame pacing.
   - If any screenshot looks dark, washed out, cluttered, clipped, or remotely "placeholder," iterate on the geometry, camera framing, lighting, or shader thresholds and re-verify before concluding!
