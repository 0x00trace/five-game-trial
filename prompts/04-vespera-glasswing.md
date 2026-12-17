# ONE-SHOT META-PROMPT — GAME 04: `VESPERA: GLASSWING`

> **Target Directory:** `games/04-vespera-glasswing`
> **Genre:** High-Speed Aerial Rhythm-Flow & Colossal Sky-Titan Arcade *(Dynamic High-FOV Chase Camera)*
> **Art Direction:** Art-Nouveau Iridescent Leaded Stained-Glass, Burnished Gold Filigree, Thin-Film Spectral Refraction & Volumetric Cloud-Cathedral God-Rays
> **Kinematic Thesis:** 24-Bone Arc-Length Serpentine Spine Flight-Trail Kinematics + 4-Wing 3-Bone Aerodynamic Fold/Flare/Bank IK + Titan Multi-Bone Tracking Ribbon FABRIK IK

---

## 1. Mission & Non-Negotiable Isolation Rules

Build **VESPERA: GLASSWING**, an exhilarating, transcendent 3–6 minute high-speed 3D aerial flow and synesthetic rhythm-action game in **Three.js + TypeScript + Vite** (*Panzer Dragoon* + *Rez* + *Journey* distilled into luminous living stained glass).

### Strict Workspace & Isolation Rules
1. **Work exclusively inside** `games/04-vespera-glasswing/`.
2. **Zero external/sibling code sharing:** Do NOT read, import, or copy code from any sibling directory under `games/`. Every thin-film GLSL shader, Art-Nouveau mesh builder, 24-bone spine/wing rig, beat-quantized synth-choir audio engine, and filigree UI must be authored from scratch for `VESPERA: GLASSWING`.
3. **Zero external network dependencies at runtime:** Do NOT fetch remote `.glb` models, skyboxes, fonts, or audio files. All sculpted stained-glass geometry, procedural Voronoi/Art-Nouveau filigree textures, GLSL shaders, and WebAudio instruments must be 100% self-contained in code.
4. **Vite config contract:** Set `base: './'` and `build.outDir: 'dist'` in `vite.config.ts`. If `window.location.search.includes('gallery=1')`, display a delicate Art-Nouveau gold filigree corner emblem (`← ARCHIVE` / `Shift+Esc`) returning to `../../index.html`.

---

## 2. Visual Identity & Custom GLSL Pipeline (*Iridescent Stained-Glass & Cloud Cathedrals*)

Every frame must look like soaring at 200 mph through a sunlit Art-Nouveau cathedral suspended above a sea of twilight clouds—radiant jewel-toned translucency, gleaming gold leading, and hypnotic motion flow.

### Color Palette
- **Jewel Stained-Glass Panes:** `#1D63FF` (cobalt sapphire), `#14D9C4` (emerald-turquoise), `#9D34E8` (amethyst), `#FF4F79` (ruby rose), `#FFB84D` (sunlit amber)
- **Burnished Gold Leading & Filigree:** `#F7CF6B` (specular gold seams), `#FFF7D6` (harmonic resonance core glow)
- **Corrupted Discord Glass (Enemies/Hazards):** `#130D1E` (fractured obsidian), `#F01E5A` (dissonant crimson-magenta veins—purifies to gold & turquoise when shattered!)
- **Cloud-Cathedral Sky:** `#171233` (deep indigo zenith) → `#5E366E` (violet mid-sky) → `#F4A27E` / `#FFE29A` (blazing rose-gold sun horizon over billowing cloud sea)

### Required Custom Shaders (`src/shaders/`)
1. **Thin-Film Iridescent Leaded Stained-Glass Material:**
   - Generate procedural high-resolution **Art-Nouveau curved-cell Voronoi + gold-filigree leading masks** (512×512 / 1024×1024) separating raised metallic gold ribs from translucent faceted jewel glass panes.
   - Implement **Thin-Film Spectral Interference & Backlit Sun Transmission** in GLSL: as Vespera banks and wings flex against the sun vector, compute view-angle optical path difference (`cos(theta)`) shifting glass transmission smoothly across jewel harmonics (`sapphire <-> emerald <-> rose-gold`), with crisp golden specular glints along the raised filigree seams!
   - Drive a traveling wave uniform `uResonancePulse` down Vespera's UV spine coordinate so every beat and ring-chime ripples living light from head to swallowtail!
2. **Billowing Cloud-Sea & Cathedral Stone-Glass Shader:**
   - Render an endless animated rolling cloud-sea floor beneath the cathedral arches using multi-octave vertex/fragment FBM lit with warm rose-gold rim scattering from the low horizon sun.
3. **Selective Radiant Bloom, Crepuscular God-Rays & Supersonic Slipstream Post-Pass:**
   - Render scene (`Math.min(window.devicePixelRatio, 2)`) with **selective high-threshold bloom** so gold leading glints, Chord-Rings, prism trails, and purified Rose Windows glow luminously without washing out midtones.
   - Add sun-aligned **radial volumetric light shafts (crepuscular god-rays)** streaming through giant spinning stained-glass Rose Windows and flying buttresses, plus speed-reactive radial edge slipstream streaks during Overdrive!

---

## 3. Zero-Placeholder Procedural Sculpting Blueprint (`src/assets/`)

> **STRICT ANTI-PLACEHOLDER BAN:** Never build Vespera, wings, Choir Leviathans, or cathedral arches out of raw `BoxGeometry`, `SphereGeometry`, `CylinderGeometry`, or flat un-framed `PlaneGeometry` primitives! Sculpt faceted jewel-like aerodynamic hulls, curved gothic rib-vaults, filigree-framed multi-pane wings, and intricate rotating Rose Windows.

### Sculpted Assets & Multi-Chain `SkinnedMesh` Rigs
1. **Vespera — *The Glasswing Sky-Serpent* (Player Hero Rig):**
   - **Head & 24-Bone Faceted Body:** Sculpted sweeping Art-Nouveau falcon-dragonet crest with twin curved gold filigree horns; continuous lofted **24-bone diamond/hex-faceted stained-glass serpentine body** (`Head -> Spine01 .. Spine24`) tapering from a broad keeled thorax through sinuous waist segments into a wide split **Swallowtail Prism-Fin**!
   - **4 Articulated Dragonfly-Raptor Stained-Glass Wings:** Fore-Left, Fore-Right, Hind-Left, Hind-Right (forewings larger and swept; hindwings agile and trailing). Each wing is a multi-pane sculpted filigree frame + translucent jewel glass membrane bound smoothly across a **3-bone chain (`WingShoulder -> WingElbow -> WingPinionTip`)** so wings curve, camber, fold sleekly flush against the body, and flare wide!
   - Dual trailing luminous **Glass-Silk Ribbon Streamers** streaming from wing-elbows.
2. **The 3 Colossal Corrupted Choir Leviathans (Zone Climax Bosses):**
   - **Zone I Titan — *The Canticle Manta*:** Giant 14-bone undulating gothic sky-ray with wide stained-glass pectoral wings and **3 Corrupted Obsidian-Magenta Crystal Anchors** embedded along its dorsal spine.
   - **Zone II Titan — *The Ouroboros Belfry*:** Massive 26-bone coiling bell-serpent weaving through giant floating stone rings, sweeping telegraphed prism-laser curtains while **4 Crystal Anchors** pulse along its flanks.
   - **Zone III Climax Titan — *Seraphim of the Eclipse*:** Awe-inspiring cathedral-scale multi-ringed astrolabe leviathan sporting **6 articulated stained-glass pinion wings**, **4 tracking Ribbon-Tentacle Wardens** (8-bone FABRIK chains), and **5 Crystal Anchors** locking shut its blazing central **Rose-Window Core**!
3. **Gothic Cloud-Cathedral Course Architecture:**
   - Sculpted pointed gothic **Flying-Buttress Arches**, giant counter-rotating **Stained-Glass Rose Windows** (with open decorative tracery portals wide enough to fly right through!), glowing musical **Harmonic Chord-Rings**, curving golden **Thermal Slipstream Ribbons**, and fractured obsidian **Discord Monoliths** (rewarding razor-close wing-fold grazing!).

---

## 4. Rigging, `AnimationMixer` & Aerodynamic Spine/Wing IK Specification (`src/ik/`)

Vespera and all 3 Choir Leviathans MUST combine `THREE.Skeleton` + `THREE.SkinnedMesh` + `THREE.AnimationMixer` (`THREE.AnimationClip`s) + Runtime Mathematical Kinematics/IK in `lateUpdate(dt)`.

### Required `AnimationClip`s
- **Vespera Clips:** `PowerWingbeatCycle` (graceful figure-8 fore/hind phase-offset wing strokes), `SoaringThermalGlide`, `ResonanceFlarePose`, `DamageDischordFlinch`.
- **Titan Clips:** `MantaUndulateGlide`, `OuroborosCoilPulse`, `SeraphimPinionSweep`, `AnchorShatterConvulse`, `PurifiedAscensionBloom`.

### Required Mathematical Kinematics & IK Solvers (NaN-Safe, Pole-Vector-Stabilized)
1. **24-Bone Arc-Length Serpentine Spine Flight-Trail Solver (`src/ik/spineKinematics.ts`):**
   - Maintain a spatial history buffer of Vespera's `Head` world positions and banked `up` vectors parameterized by exact traveled arc-length `S_total`.
   - For each bone `Spine[i]` (`i = 1..24`), sample the historical flight curve at `s_i = S_total - i * segmentLength` with parallel-transported roll orientation, then layer a speed-and-turn-reactive lateral/vertical **aerodynamic swimming wave** (`sin(time * freq - i * phaseStep) * tailEnvelope(i)`).
   - **Result:** When Vespera dives through a tight arch or spirals around a Leviathan, **all 24 sculpted body segments physically thread through the exact 3D spatial curve the head carved—fluid as liquid glass!**
2. **4-Wing 3-Bone Aerodynamic Bank, Fold & Near-Miss Tuck IK (`src/ik/wingIK.ts`):**
   - Run **Pole-Vector-Stabilized 3-Bone Analytical/FABRIK Wing IK** (`WingShoulder -> WingElbow -> WingPinionTip`) on all 4 wings after `AnimationMixer` wingbeats:
     - **Turn-Bank Differential Camber:** Banking left stretches outer right wingtips wide to catch air while drawing inner left wingtips slightly inward/upward.
     - **Automatic Proximity & Barrel-Roll Wing-Fold IK:** When performing a **Prism Barrel-Roll (`Left-Click` / `Space`)** OR passing closely past gothic arches/monoliths (**Near-Miss Sensor**), smoothly pull all 4 wingtip IK targets backward and flush along `Spine04..Spine10`—physically tucking all 4 wings into a sleek supersonic dart silhouette, then snapping wide open with a burst of golden feathers/sparks on exit!
3. **Leviathan Ribbon-Tentacle FABRIK IK:**
   - Drive Zone III Seraphim's 4 guardian ribbon-tentacles via multi-bone damped **FABRIK IK** reaching toward telegraphed intercept points along the player's flight corridor (always giving a clear 1.4s magenta laser telegraph before sweeping so dodging feels fair and rhythmic!).

---

## 5. Core Flight-Flow Loop, Controls & 3-Zone Escalation Arc

### Controls (Effortless Flow — Dual Mouse & Keyboard Steering)
- **Flight Steering (`Mouse Cursor Offset` AND/OR `W / A / S / D` / `Arrow Keys`):**
  - Smooth, responsive arcade-aerodynamic pitch & bank steering with gentle horizon roll-stabilization and generous forward visibility (camera leads turn direction slightly so you always see upcoming rings & arches clearly!).
- **`Left-Click` or `Space` — *Wing-Fold Prism Barrel-Roll & Shatter Dash*:**
  - Sleekly folds all 4 wings via IK into a high-speed spinning prism dart (0.45s invulnerability against laser beams, widens Chord-Ring capture radius, triggers **Near-Miss Graze** sparks next to pillars, and **shatters Corrupted Crystal Anchors** when dashing into or grazing them!).
- **`Right-Click` or `Shift` (Hold) — *Harmonic Overdrive*:**
  - Once Resonance Gauge >= 25%, unleash blazing golden-cyan supersonic flight (`FOV` widens smoothly to `86°`, music choir swells to full majesty, score multiplier doubles!).
- **`M`:** Toggle synthesized audio mute.

### Complete 3-Zone Synesthetic Arc (4–5 Minutes Total)
1. **Live 3D Title Skyscape:**
   - Vespera glides serenely in a wide circle above the sunlit rose-gold cloud sea in front of a colossal rotating Stained-Glass Rose Window; every wingstroke shimmers with thin-film iridescence while a warm glass-marimba drone hums. Art-Nouveau gold filigree typography **`VESPERA : GLASSWING`** and **`[ TAKE FLIGHT ]`** launches Vespera straight *through* the shattering light-portal of the Rose Window into Zone I (zero loading screen!).
2. **Zone I — *The Dawn Nave* (15s Seamless Flow Onboarding + *Canticle Manta*):**
   - Gentle sweeping line of glowing **Harmonic Chord-Rings** and a golden **Thermal Slipstream Ribbon** immediately guide flight. Threading rings layers in the 120-BPM glass marimba & bass pulse; one narrow gothic arch teaches **`SPACE / CLICK — WING-FOLD ROLL`** with a sparkling **NEAR-MISS +250** chime. At nave's end, **The Canticle Manta** rises from the clouds—weave behind its sweeping wings, Prism-Dash through its **3 dorsal Crystal Anchors** on beat, and soar straight through its purified turquoise **Harmonic Halo**!
3. **Zone II — *The Storm Triforium* (*The Ouroboros Belfry*):**
   - Sky deepens to electric amethyst twilight pierced by golden lightning god-rays. Faster twisting slipstreams, spinning Rose-Window portals, and fractured Discord Monoliths to graze for huge Resonance fills. Spiral along the 26-bone coiling **Ouroboros Belfry**, barrel-rolling over rotating magenta prism beams to shatter **4 Crystal Anchors** and pierce its bell-core!
4. **Zone III — *The Eclipse Sanctum* (*Seraphim of the Eclipse* Climax):**
   - Soar toward the blazing eclipsed sun where the monumental **Seraphim of the Eclipse** spans the sky. Weave past its 4 FABRIK ribbon-tentacles and 6 sweeping stained-glass wings, ignite **Harmonic Overdrive**, shatter all **5 Crystal Anchors**, and dive straight through its colossal central **Rose-Window Core**—detonating a kaleidoscope wave that transforms the entire sky cathedral into radiant gold and jewel light!
5. **Graceful Forgiveness & Replayability:**
   - Clipping a pillar or laser beam drops combo multiplier by one tier and cracks 1 of 4 regenerating **Stained-Glass Wing Panes** (regenerates automatically as you thread 5 Chord-Rings!)—keeping flow high without sudden cheap instant-deaths. If all 4 panes shatter, offer instant `[ REFORGE IN CURRENT ZONE ]` or `[ NEW FLIGHT ]`. Victory displays Total Score, Max Harmonic Chain, Near-Miss Grazes, Rank (`S / A / B`), and one-input replay.

---

## 6. 100% Synthesized Beat-Quantized WebAudio Engine (`src/audio/`)

Build a lush, 120-BPM beat-synchronized procedural music & synesthetic SFX engine via Web Audio API:
- **Master 120-BPM Musical Clock & Quantizer (`16th-note = 125ms`):**
  - Maintain a rock-solid `AudioContext.currentTime` lookahead scheduler in **Eb Lydian** (`Eb, F, G, A, Bb, C, D` — pure soaring wonder!).
  - **4 Progressive Dynamic Layers** unlocked by your live Flow/Multiplier tier:
    1. *Tier 1:* Warm sub-bass pulse + airy pink-noise wind rush modulated by flight speed & banking G-force.
    2. *Tier 2:* Crystalline FM **Glass-Marimba / Vibraphone** 8th-note arpeggios.
    3. *Tier 3:* Shimmering stereo-detuned saw/triangle **Cathedral Pipe-Organ / Synth Pad** chord progressions.
    4. *Tier 4 & Overdrive:* Soaring multi-formant **Celestial Synth-Choir (`Ahh / Ohh` vowel bandpass formants)** + stereo delay!
- **Beat-Quantized Gameplay Synesthesia:**
  - Passing through a **Chord-Ring**, landing a **Near-Miss Wing-Fold Graze**, or **Shattering a Crystal Anchor** fires an immediate airy glass transient *plus* schedules a quantized crystalline bell/chord arpeggio bloom locked to the very next 16th-note grid tick—so playing well literally composes dazzling melodic solos over the choir!

---

## 7. Project Architecture & Mandatory Self-Verification Loop

### Recommended Clean Source Layout
```text
games/04-vespera-glasswing/
├── package.json
├── tsconfig.json
├── vite.config.ts          # MUST include base: './'
├── index.html
└── src/
    ├── main.ts             # Bootstrap, chase camera, flight loop, gallery back-link
    ├── world/              # 3 sky-cathedral spline courses, cloud sea, rose windows, chord-rings
    ├── assets/             # Sculpted 24-bone Vespera + 4 wings, 3 Choir Leviathans, filigree textures
    ├── ik/                 # Arc-length 24-bone spine trail solver, 3-bone wing fold/bank IK, FABRIK
    ├── entities/           # Flight physics/controls, near-miss sensor, Leviathan boss behaviors
    ├── shaders/            # Thin-film stained-glass shader, cloud sea, selective bloom & god-rays
    ├── audio/              # 120-BPM Eb-Lydian synth-choir & beat-quantized glass-marimba engine
    └── ui/                 # Live 3D Rose-Window title, minimal Art-Nouveau filigree wing/resonance HUD
```

### Mandatory Pre-Completion Verification (DO NOT SKIP)
Before finishing your session, execute every check below and fix any issue found:
1. **Clean Production Build:** Run `npm run build` inside `games/04-vespera-glasswing` (`tsc && vite build`) with **zero** errors, outputting `games/04-vespera-glasswing/dist/index.html`.
2. **Live Headless Browser WebGL + Console Verification:**
   - Serve `games/04-vespera-glasswing/dist` and inspect via headless Chromium/Playwright with WebGL enabled.
   - Assert **zero** `pageerror`, **zero** `console.error`, and **zero** GLSL shader compile/link errors.
   - Programmatically capture and visually inspect (read the PNGs!) **at least 4 screenshots**:
     1. **Title Rose-Window Skyscape:** Verify iridescent stained-glass wings, gold filigree leading, cloud-sea horizon warmth, god-rays, and readable Art-Nouveau title typography.
     2. **Banking Flight & Serpentine Spine Curve:** Verify Vespera's 24-bone body curves smoothly along its 3D turn arc with cambered multi-pane wings (zero stiff boxy segments!) and clear upcoming Chord-Rings.
     3. **Wing-Fold Barrel-Roll / Arch Threading:** Verify 3-bone wing-fold IK tucking wings sleekly inward and luminous bloom trail.
     4. **Choir Leviathan Boss Encounter:** Verify colossal scale contrast, glowing crystal anchors, and clean filigree HUD readability.
   - Adjust bloom thresholds, sun transmission intensity, or chase-camera framing if anything obscures upcoming rings or washes out detail before concluding!
