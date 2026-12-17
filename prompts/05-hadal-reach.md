# ONE-SHOT META-PROMPT — GAME 05: `HADAL REACH`

> **Target Directory:** `games/05-hadal-reach`
> **Genre:** First-Person Neutral-Buoyancy Exo-Arm Salvage & Acoustic Stealth Thriller *(Diegetic Dive-Helmet Visor)*
> **Art Direction:** 1970s Industrial Cassettpunk Diving Rig, Volumetric Abyssal Floodlight Caustics, Diegetic Brass/Bakelite Visor Gauges & P31 Phosphor Sonar Echo Shader
> **Kinematic Thesis:** First-Person Dual Hydraulic **Exo-Manipulator Arms** (World-Locked Rung-Clamp Hand-Over-Hand Pull IK + Oxy-Arc Plasma Torch Seam-Tracking IK) vs. **8-Limbed Blind Brittle-Star Predator** (360° Wall/Ceiling-Crawling 5-Bone FABRIK IK)

---

## 1. Mission & Non-Negotiable Isolation Rules

Build **HADAL REACH**, a heart-pounding, atmospheric, deeply physical 3–6 minute first-person 3D deep-sea salvage thriller in **Three.js + TypeScript + Vite** (*Lone Echo* physical hand-over-hand presence meets *Alien: Isolation* / *Iron Lung* 1970s analog acoustic tension).

### Strict Workspace & Isolation Rules
1. **Work exclusively inside** `games/05-hadal-reach/`.
2. **Zero external/sibling code sharing:** Do NOT read, import, or copy code from any sibling directory under `games/`. Every underwater volumetric/sonar shader, riveted hull/exosuit sculptor, dual-arm + 8-limb predator IK solver, HRTF 3D spatial hydrophone audio engine, and diegetic helmet HUD must be built specifically for `HADAL REACH`.
3. **Zero external network dependencies at runtime:** Do NOT fetch remote `.glb` models, textures, fonts, or audio samples. All 3D geometry, procedural rust/rivet/caustic maps, GLSL shaders, and synthesized hydrophone/Foley audio must be 100% self-contained in code.
4. **Vite config contract:** Set `base: './'` and `build.outDir: 'dist'` in `vite.config.ts`. If `window.location.search.includes('gallery=1')`, include a subtle cassettpunk amber toggle switch in the pause/corner frame (`← ARCHIVE` / `Shift+Esc`) returning to `../../index.html`.

---

## 2. Visual Identity & Custom GLSL Pipeline (*1970s Cassettpunk Abyssal Visor & Phosphor Sonar*)

Every frame must immerse the player inside a heavy, pressurized 1970s deep-submergence exosuit 3,900 meters beneath the ocean—**tactile, moody, readable, and cinematic (NEVER an unplayable pitch-black void!)**.

### Color Palette & Visibility Guarantee
- **Abyssal Water & Murk:** `#040B10` (deep hadal teal-black distance fog) → `#0E2733` (floodlight particulate scatter teal)
- **1970s Industrial Wreck & Suit:** `#D98A2B` (weathered hazard-ochre yellow grab-rungs & exo-arm plating), `#6E3B28` (oxidized rust bulkheads), `#3A464C` (riveted gunmetal steel)
- **Diegetic Helmet Instrument Glow & Beacons:** `#FFB03A` (warm incandescent bakelite VU-needle backlight & emergency chemical strobes), `#39FF88` (P31 phosphor green sonar echo contour lines), `#48F0FF` (white-cyan oxy-arc plasma cutter glare & bioluminescent spores)
- **Readability Rule:** Even when the player switches OFF their halogen floodlight (`F`) to hide, faint bioluminescent marine snow, glowing tube-worm clusters, dimly pulsing amber emergency corridor strobes, and illuminated yellow grab-rungs ensure spatial architecture and handholds remain atmospheric and readable!

### Required Custom Shaders (`src/shaders/`)
1. **Underwater Caustic, Rust-Rivet & 3D Expanding Phosphor Sonar Surface Shader:**
   - Apply procedural riveted-steel normal/roughness maps, exponential deep-water color absorption (`depth attenuation`), and projected animated **underwater caustic ripples** inside your helmet's dual halogen floodlight cone.
   - **Spherical 3D Phosphor Sonar Wave Uniforms (`uSonarOrigin, uSonarRadius, uSonarAge`):** Triggering a Sonar Ping (`Q`) sweeps a 3D spherical shell (`0m -> 38m`) across all wreck & creature shaders—rendering crisp `#39FF88` phosphor-green wireframe/Fresnel contour scanlines that linger for 4.5 seconds across walls, yellow grab-rungs, Black-Box pods, and the stalking predator's limbs even through dark murk!
2. **Volumetric Floodlight Cone & Bioluminescent Marine-Snow Particles:**
   - Render soft additive/Fresnel volumetric light-beam cones from your helmet lamps + drifting 3D GPU marine-snow & boiling plasma-bubble particle systems that swirl with your movement inertia.
3. **Diegetic Dive-Helmet Visor Post-Processing Pass:**
   - Render scene (`Math.min(window.devicePixelRatio, 2)`) with thick curved bathyscaphe viewport barrel refraction at extreme screen corners, subtle dynamic **breath condensation fog** blooming softly along the bottom glass rim when fear/decibels spike, analog grain, and pressure-groan micro-chromatic shift.

---

## 3. Zero-Placeholder Procedural Sculpting Blueprint (`src/assets/`)

> **STRICT ANTI-PLACEHOLDER BAN:** Never build the first-person Exo-Arms, claws, the Brittle-Star predator, or the wreck out of raw un-sculpted `BoxGeometry`, `SphereGeometry`, or `CylinderGeometry` primitives! Sculpt ribbed neoprene bellows joints, flanged riveted I-beams, machined hydraulic actuators, articulated multi-prong industrial pincers, and spiny organic chitin segments with baked vertex AO.

### Sculpted Assets & Multi-Limb `SkinnedMesh` Rigs
1. **First-Person Dual Hydraulic Exo-Manipulator Arms (Always-Present Physical Body Presence!):**
   - Mounted to the lower-left and lower-right of your dive-helmet camera rig, framed inside a sculpted riveted brass-and-rubber **3D Helmet Visor Bezel** sporting real 3D physical dashboard gauges (a swinging **Analog Hydrophone Decibel VU Needle**, **3 Nixie/LED Pod Extraction Lamps**, and a **Hull Pressure Gauge**—zero flat HTML bars!).
   - **Left Exo-Arm & Right Dual-Mode Exo-Arm (`THREE.SkinnedMesh`):** Sculpted hazard-yellow armored forearm housings, corrugated black rubber elbow/wrist pressure-bellows (smoothly skinned across joint bends!), twin sliding chrome hydraulic piston rods, coiled hydraulic hoses, rotating wrist gimbal rings, and **3-Prong Articulated Industrial Salvage Claws**.
   - The **Right Exo-Arm** additionally features a sculpted flip-out **Oxy-Arc Plasma Torch Nozzle** with copper cooling coils that deploys forward when aiming at Black-Box thermal latches!
2. **The Predator — *Ophiura-IX, The Hadal Brittle-Star* (41-Bone `SkinnedMesh`):**
   - Haunting blind abyssal echinoderm-crustacean horror (~3.2m span!): sculpted pentagonal domed translucent-chitin central carapace (pulsing faintly with internal bioluminescent nerve-ganglia that shift from dim cyan when calm to throbbing amber-crimson when hunting noise!), ventral sensory tendrils, and **8 long, whip-tapered, segmented spiny arms** (`8 × 5-bone SkinnedMesh chains` = 40 limb bones + central disc!).
3. **The Tilted Sunken Research Rig — *Station Pelagos-4*:**
   - Interconnected, dramatic **18°-tilted** multi-path interior wreck comprising:
     - **Descent Bell & Airlock Spine** (starting airlock with physical brass flood lever + onboarding corridor)
     - **Flooded Centrifuge / Reactor Catwalk** & **Trench Observatory Bay** (looping upper/lower pipe corridors so you can always outmaneuver the predator, lined with sculpted yellow **Grab-Rungs**, **Conduit Hand-Rails**, **Recessed Dark Pipe Alcoves** for hiding, and **2 Ventable Steam-Decoy Valves**!)
     - **3 Heavy Black-Box Containment Pods** (sculpted hexagonal titanium housings, each locked by **3 glowing Thermal Bolt Latches** you sever with your Plasma Torch)
     - **The Emergency Ascent Buoy Cradle** beneath the shattered glass observatory dome opening into the black ocean trench above!

---

## 4. Rigging, `AnimationMixer` & Exo-Arm / Wall-Crawler IK Specification (`src/ik/`)

Both your First-Person Dual Exo-Arms and the 8-limbed Brittle-Star MUST combine `THREE.AnimationMixer` (`THREE.AnimationClip`s) with NaN-safe, pole-vector-stabilized mathematical IK in `lateUpdate(dt)`.

### Required `AnimationClip`s
- **Exo-Arm Clips:** `BuoyancyIdleFloat` (heavy underwater sway + breath bob), `ClawOpenAnticipate`, `ClawHydraulicClamp`, `PlasmaTorchDeploy`, `WeldingArcTremor`.
- **Brittle-Star Clips:** `DiscRespirationPulse`, `AcousticAlertRearUp`, `SensoryTendrilProbe`, `LungeStrike`.

### Required Mathematical IK Solvers (NaN-Safe, Pole-Vector-Stabilized)
1. **First-Person Dual Exo-Arm World-Locked Rung-Grab & Pull Locomotion IK (`src/ik/exoArmsIK.ts`):**
   - **Contextual Reach Anticipation:** Continuously detect the closest valid Grab-Rung, Conduit Pipe, Valve, or Lever within `2.5m` of each side of the camera viewcone; gently bias the free arm's idle IK target 25% toward nearby handholds so the suit feels alive and aware of surfaces!
   - **World-Locked Clamp & Hand-Over-Hand Propulsion (`Left-Click` = Left Arm, `Right-Click` = Right Arm):**
     - Clicking grabs the targeted 3D point `P_anchor` (with generous ray/sphere-cast forgiveness!) and locks that arm's **Pole-Vector-Stabilized 2-Bone Analytical Arm IK** (`UpperArm -> Forearm -> Wrist`) + **3-Finger Claw Curl** onto `P_anchor` in **true 3D world space**!
     - While holding a clamp, looking/pulling (`Mouse Move` + `W/A/S/D`) propels your neutral-buoyancy dive-suit smoothly past `P_anchor` (with realistic heavy water drag & subtle hydraulic groan)—**keeping the clamped claw physically anchored to the steel rung in world space while your shoulder moves past it**, until you release to glide or reach forward with your opposite arm onto the next rung!
     - Include smooth `W/A/S/D` + `Space/Ctrl` quiet **Suit Micro-Thrusters** so navigation in open water is always effortless and responsive alongside fast, thrilling hand-over-hand rung launching!
   - **Plasma-Torch Seam-Tracking & Recoil IK:**
     - Holding `E` (or `Right-Click` when aimed directly at a Black-Box Pod's glowing Thermal Latch) flips out the right arm's Plasma Torch and locks the right Exo-Arm via 2-Bone IK at `0.45m` welding standoff from the latch bar, tracking your reticle smoothly across the seam while applying high-frequency arc-recoil spring vibration to the elbow & wrist!
2. **8-Limbed 360° Wall/Ceiling-Crawling FABRIK Predator IK (`src/ik/brittleStarIK.ts`):**
   - *Ophiura-IX* navigates along corridors in full 3D—crawling across **floors, tilted bulkheads, AND overhead ceiling pipes**!
   - Cast 8 radial ray-fans from its central carapace onto surrounding wreck surfaces. Step at most 2–3 non-adjacent limbs at a time: each stepping limb sweeps forward with an eerie sinuous probing curve before planting onto steel/pipe via **5-Bone Damped FABRIK IK**, while the central carapace smoothly interpolates position and surface-normal orientation from the average plane of all 8 planted limb tips!
   - When investigating a nearby noise source while you hide inches away in a dark alcove, extend its front 2 limbs slowly outward via FABRIK probing IK—sweeping through the water near cover before crawling onward if you remain silent!

---

## 5. Core Salvage-Stealth Loop, Controls & Climax Pacing Arc

### Controls (Physical, Intuitive, Responsive)
- **`Mouse Move`:** Look inside dive-helmet (Pointer Lock on canvas click; clean `Esc` pause).
- **`Left-Click (Hold / Release)`:** Reach & Clamp **Left Exo-Claw** onto grab-rungs, pipes, valves, levers, or bulkhead edges to pull/anchor/launch yourself hand-over-hand!
- **`Right-Click (Hold / Release)`:** Reach & Clamp **Right Exo-Claw** onto rungs/pipes (enabling rapid alternating Left-Right hand-over-hand climbing!)—OR when aimed within `1.8m` of a Black-Box Thermal Latch, fires the **Oxy-Arc Plasma Cutter**! (`E` also dedicated to Interact / Plasma Torch / Pull Lever so players never mis-click!).
- **`W / A / S / D` (+ `Space` Up / `Shift` Surge):** Quiet neutral-buoyancy micro-thruster drift (great for fine positioning; `Shift` thruster burst is fast but raises noise into Amber).
- **`Q`:** **Emit Phosphor Sonar Ping** (reveals entire nearby corridor layout, grab-rungs, Black-Box pod outlines, and *Ophiura-IX* through walls in glowing green scanlines—causes a brief `RED` acoustic ping!).
- **`F`:** **Toggle Halogen Floodlight** (click off with a crisp bakelite switch *clack* when hiding in alcoves!).
- **`M`:** Toggle synthesized audio mute.

### Complete Salvage-Stealth Escalation Arc (4–6 Minutes Total)
1. **Live 3D Title Inside the Descent Bell:**
   - You stand inside the cramped, shuddering 1970s Descent Bell looking out through your curved visor glass at *Station Pelagos-4*'s floodlit airlock hatch in the abyss; your two sculpted yellow hydraulic Exo-Arms float in front of you responding subtly to mouse drift while depth gauges read `3,910m — HADAL REACH`. Reaching out with your claw (`Click` / `E`) to pull the physical brass **`[ FLOOD & OPEN HATCH ]`** lever vents bubbles across your visor and opens straight into the wreck!
2. **Phase I — *The Airlock Spine* (15s Tactile Onboarding & Black-Box #1):**
   - Diegetic stencil markings on the airlock bulkhead + subtle visor reticle prompts guide you to pull hand-over-hand across 4 yellow grab-rungs, fire one **Sonar Ping (`Q`)** to reveal **Black-Box Pod #1**, and sever its 3 thermal latches with your **Plasma Cutter**. As you pluck Core #1 free, a deep metallic groan echoes down the hull and your **Analog Hydrophone VU Needle** twitches—something huge heard the torch!
3. **Phase II — *The Reactor & Observatory Loop* (Acoustic Cat-and-Mouse for Pods #2 & #3):**
   - Enter the main looping 2-level wreck where *Ophiura-IX* crawls along overhead pipes.
   - **Fair, Thrilling Stealth Grammar:** Slow hand-over-hand pulling and micro-drift keep your VU needle safely in `GREEN`. Plasma-cutting latches or pinging Sonar spikes the needle into `RED`. You hear heavy 3D-spatialized chitin-on-steel scraping approaching along pipes (`5s` clear directional warning): stop cutting, click off your floodlight (`F`), pull into a recessed dark pipe alcove, clamp a claw onto a strut to stay dead-still, and watch in breathless suspense as the 8-limbed silhouette crawls right over your alcove on wall-feeling FABRIK IK! (Or crank a **Steam-Decoy Valve** to send a loud hiss echoing across the opposite catwalk, luring *Ophiura-IX* away while you finish cutting!).
4. **Phase III — *Hull Implosion Critical & Ascent Buoy Escape* (Heart-Pounding 60s Climax):**
   - Extracting **Black-Box Core #3** destabilizes the wreck's bulkhead pressure: amber emergency strobes spin to life, hull rivets pop with water jets, and a 60-second **PRESSURE COLLAPSE** gauge ticks down! Throw acoustic stealth aside—launch yourself rapidly hand-over-hand along the tilted yellow rung-highway up to the **Breached Observatory Dome**, slam the cores into the **Ascent Buoy Cradle**, wrench the launch lever with both Exo-Arms, and blast skyward toward distant blue luminescence as *Ophiura-IX* lunges upward into the floodlight beam below!
5. **Victory & Defeat States:**
   - If *Ophiura-IX* catches you out in the open while making heavy noise (first grab cracks your outer visor layer and throws you back as a terrifying second-chance warning; a second direct strike breaches the visor!), offer instant **`[ REDEPLOY FROM LAST POD CHECKPOINT ]`** or **`[ FULL DIVE ]`** so tension never turns tedious. Victory logs Dive Time, Sonar Pings Used, Ghost/Undetected Bonus, and one-click replay.

---

## 6. 100% Synthesized HRTF 3D Spatial WebAudio Engine (`src/audio/`)

Build a deeply immersive underwater hydrophone & 3D spatial (`PannerNode` with `panningModel = 'HRTF'`) audio synthesizer via Web Audio API:
- **Claustrophobic Inside-Helmet Presence:** Warm muffled underwater low-pass ambience (`160Hz` sub-pressure rumble), rhythmic regulated **SCUBA visor breathing** whose inhale/exhale rate accelerates naturally when *Ophiura-IX* crawls within `7m` of your visor, and tactile mechanical bakelite switch *clacks* (`F` floodlight, claw hydraulics).
- **Exo-Arm & Plasma Cutter Foley:** Pressurized hydraulic servo whine pitch-linked to arm IK extension speed, heavy damped underwater steel *THUNK-CLAMP* on every rung grab, and sizzling submerged **Oxy-Arc Plasma Torch** crackle (`high-frequency modulated arc buzz + boiling bubble bandpass pops`) that audibly drives your VU meter!
- **Phosphor Sonar Ping:** Iconic 1970s naval `1,850Hz` pure sine/FM *PING!* followed by multi-tap pitch-shifted cathedral-trench hydrophone echoes.
- **HRTF 3D Spatial Predator & Wreck Creaks:** Route *Ophiura-IX*'s individual **FABRIK limb touchdowns** (metallic chitin *tink-scrape* on hull pipes) and eerie low-frequency **echolocation bio-clicks** through a true 3D `PannerNode` positioned at the predator's exact world coordinates—so wearing headphones or stereo speakers lets you hear it crawling from the left wall up onto the ceiling pipes directly above your head!

---

## 7. Project Architecture & Mandatory Self-Verification Loop

### Recommended Clean Source Layout
```text
games/05-hadal-reach/
├── package.json
├── tsconfig.json
├── vite.config.ts          # MUST include base: './'
├── index.html
└── src/
    ├── main.ts             # Bootstrap, pointer-lock, buoyancy physics, gallery back-link
    ├── world/              # Tilted 3-bay wreck geometry, grab-rungs, alcoves, decoy valves, pods
    ├── assets/             # Sculpted 3D visor bezel, Dual Exo-Arms, 41-bone Brittle-Star, rust maps
    ├── ik/                 # World-locked 2-bone Exo-Arm grab/pull & torch IK, 8-limb 5-bone FABRIK
    ├── entities/           # Acoustic decibel bus, Brittle-Star sound-hunting AI, pod latch states
    ├── shaders/            # Underwater caustics + 3D spherical phosphor sonar wave, visor post-pass
    ├── audio/              # HRTF 3D spatial hydrophone synth, visor breath, sonar ping, plasma arc
    └── ui/                 # Live 3D Descent-Bell title, physical 3D helmet VU/pressure gauges, ending
```

### Mandatory Pre-Completion Verification (DO NOT SKIP)
Before finishing your session, execute every check below and fix any issue found:
1. **Clean Production Build:** Run `npm run build` inside `games/05-hadal-reach` (`tsc && vite build`) with **zero** errors, outputting `games/05-hadal-reach/dist/index.html`.
2. **Live Headless Browser WebGL + Console Verification:**
   - Serve `games/05-hadal-reach/dist` and inspect via headless Chromium/Playwright with WebGL enabled.
   - Assert **zero** `pageerror`, **zero** `console.error`, and **zero** GLSL shader compile/link errors.
   - Programmatically capture and visually inspect (read the PNGs!) **at least 4 screenshots**:
     1. **Descent Bell Title View:** Verify sculpted 3D helmet bezel & physical analog VU/pressure gauges, both sculpted yellow hydraulic Exo-Arms visible in foreground, and floodlit airlock outside.
     2. **Hand-Over-Hand Rung Grab in Tilted Wreck:** Verify Exo-Arm `SkinnedMesh` clamping cleanly around a yellow grab-rung via IK, underwater floodlight caustics, and **confirm the scene is richly visible and readable (NOT pitch-black!)**.
     3. **Phosphor Sonar Pulse Wave (`Q`):** Verify crisp `#39FF88` expanding 3D green scanline contours illuminating corridor pipes, pods, and silhouettes.
     4. **Plasma-Torch Cutting & Brittle-Star Encounter:** Verify boiling cyan plasma sparks on a Black-Box latch AND verify the sculpted 8-limbed Brittle-Star crawling across walls/pipes via multi-limb FABRIK IK.
   - Tune underwater fog falloff, ambient bioluminescence, floodlight cone intensity, and first-person arm FOV framing until every screenshot looks haunting, crisp, and museum-grade!
