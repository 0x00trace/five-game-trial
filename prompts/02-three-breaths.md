# ONE-SHOT META-PROMPT — GAME 02: `THREE BREATHS`

> **Target Directory:** `games/02-three-breaths`
> **Genre:** 1v1 Precision Stance Sword-Parry Boss Rush *(Cinematic Lock-On Duel Camera)*
> **Art Direction:** Living Japanese *Sumi-e* Ink-Wash Scroll on Handmade Washi Paper, Dry-Brush Motion Bleed & Persistent Woodblock Crimson/Gold Clash Splatters
> **Kinematic Thesis:** Blended Martial `AnimationClip` Guard Stances + Real-Time Two-Handed **3D Blade-Bind Parry Intersection IK** + Mikiri Blade-Pin Foot IK + Dynamic Lunge/Skid Ground Foot IK

---

## 1. Mission & Non-Negotiable Isolation Rules

Build **THREE BREATHS**, a razor-sharp, artistically unforgettable 3–6 minute 3D martial sword-duel boss rush in **Three.js + TypeScript + Vite**.

### Strict Workspace & Isolation Rules
1. **Work exclusively inside** `games/02-three-breaths/`.
2. **Zero external/sibling code sharing:** Do NOT read, import, or copy code from any sibling directory under `games/`. Every shader, sculpted garment/armor mesh, skeleton, IK solver, WebAudio modal/flute synthesizer, and calligraphic HUD must be written from scratch specifically for `THREE BREATHS`.
3. **Zero external network dependencies at runtime:** Do NOT fetch remote `.glb` models, textures, fonts, or audio files. All geometry, rigs, procedural brush textures, GLSL shaders, and synthesized instruments must be 100% self-contained in code.
4. **Vite config contract:** Set `base: './'` and `build.outDir: 'dist'` in `vite.config.ts`. If `window.location.search.includes('gallery=1')`, render a subtle cinnabar hanko-stamp corner link (`← ARCHIVE` / `Shift+Esc`) returning to `../../index.html`.

---

## 2. Visual Identity & Custom GLSL Pipeline (*Living Sumi-e Scroll & Crimson Splatter*)

Every frame of `THREE BREATHS` must look like a hand-brushed Japanese ink scroll in motion—stark, poetic, fluid, and dramatic.

### Color Palette
- **Aged Kozo Washi Paper & Snow:** `#EFE8D8` (bright snow/paper field), `#DFD4BE` (warm fiber midtone), `#B9AE9A` (mist horizon wash)
- **Pine-Soot Sumi Ink:** `#121114` (dense wet core ink), `#3E3C3B` (diluted charcoal wash), `#7D7870` (dry-brush feathering)
- **Cinnabar Crimson & Kintsugi Gold (The Only Chromatic Accents!):** `#C81D25` (blood/cinnabar hanko seal & Iaijutsu slash ink), `#E0A93B` (perfect-parry spark bursts & perilous thrust glint)

### Required Custom Shaders & Visual Systems (`src/shaders/`)
1. **Sumi-e Wet/Dry Ink-Wash Surface Shader:**
   - Shade characters, garments, weapons, shrine timber, and bamboo with soft wet-on-wet sumi tonal washes modulated by 3D FBM brushstroke noise rather than shiny plastic Phong/PBR highlights.
   - Add **dry-brush grazing rim breakup**: along high Fresnel angles and trailing motion vectors, breakup silhouette edges with high-frequency anisotropic bristle noise so garments feel painted in living ink.
2. **Full-Screen Washi Grain, Calligraphic Contour & Stark Execution Flash Post-Pass:**
   - Render scene + normal/depth buffers (`Math.min(window.devicePixelRatio, 2)`).
   - Compute **expressive brush-pressure ink outlines**: modulate outline thickness by curvature + low-frequency stroke wave so contours swell and taper like real sable-hair calligraphy rather than uniform mechanical lines.
   - Composite authentic handmade paper fiber grain, subtle scroll-border ink wash vignette, and drifting sumi-snow particles.
   - **Iaijutsu Stark Contrast Mode:** During Posture-Break Lethal Executions, smoothly snap a shader uniform `uExecutionFlash` that collapses the entire frame into high-contrast black woodblock silhouettes against pure white/crimson wash!
3. **Persistent Snow-Ink Ground Canvas + Severable Bamboo Courtyard:**
   - Maintain a persistent dynamic 1024×1024 snow-courtyard splat texture: every foot skid, blade drag, golden parry spark, and crimson lethal slash paints permanent sumi & cinnabar calligraphy strokes onto the courtyard snow across the 3 duels!
   - Surround the stone-lantern duel bridge/courtyard with swaying procedural bamboo stalks. Heavy wide slashes that intersect nearby bamboo stalks physically sever the upper segment along an angled cut plane so it slides slowly off the stump and falls into the snow!

---

## 3. Zero-Placeholder Procedural Sculpting Blueprint (`src/assets/`)

> **STRICT ANTI-PLACEHOLDER BAN:** You are FORBIDDEN from building the Ronin or any of the 3 Guardians out of raw un-deformed `BoxGeometry`, `SphereGeometry`, `CylinderGeometry`, or `ConeGeometry` primitives. Sculpt expressive layered martial garments, woven hats, masks, armor plates, and curved blades using lofted variable-profile splines, lathed fluted shells, pleated cloth extrusions, and vertex AO.

### Sculpted Assets & Distinct Full-Body `SkinnedMesh` Rigs
1. **The Player — *The Bamboo Ronin*:**
   - Sculpted wide fluted woven-reed *kasa* sedge hat (cast shadow across upper face), layered *haori* jacket with draped wide sleeves, pleated billowing *hakama* trousers tapering into wrapped *kyahan* shin bindings and *waraji* sandals, fluttering waist obi tails, sheathed *saya* scabbard at left hip, and curved single-edged **Katana** (sculpted fuller groove, brass tsuba guard, diamond-wrapped *tsuka* grip).
   - Full articulated humanoid + garment `THREE.Skeleton`: `Root -> Pelvis -> Spine1 -> Spine2 -> Chest -> Neck -> Head`, `ClavicleL/R -> UpperArm -> Forearm -> Hand`, `ThighL/R -> Shin -> Foot -> Toe`, plus 2-bone damped spring chains for left/right kimono sleeve drapes and waist sash ribbons—smoothly multi-bone vertex-skinned (`skinIndex` / `skinWeight`).
2. **Breath I (Boss 1) — *Kurokiri, The Mantis Monk* (Agility & Alternating Flurries):**
   - Hunched, wiry mountain ascetic wearing an oversized wooden prayer-bead rosary necklace, frayed layered straw *mino* rain-cape, carved wooden insectoid visor mask, and wielding **Twin Crescent Kama Sickles** on braided cord wraps. Distinct low predatory silhouette and twitchy mantis-like skeletal posture.
3. **Breath II (Boss 2) — *Tetsuzan, The Iron-Bell Warden* (Crushing Weight & Ground Sweeps):**
   - Towering, barrel-chested temple colossus wearing sculpted lamellar<em>ō-yoroi</em> shoulder plates, a cracked bronze temple-bell pauldron, horned demon *menpō* half-mask, and wielding a 7-foot curved **Great Odachi**. Heavy, deliberate windups, deceptive delayed overhead cleaves, and wide 360° snow-carving **Perilous Low Sweeps**.
4. **Breath III (Boss 3 Climax) — *Shiranui, The Nine-Ribbon Automaton* (Grace, Feints & Lethal Thrusts):**
   - Tall, eerie porcelain-masked Kitsune shrine guardian sculpted with tapered fox-ear headdress, lacquered shrine-maiden bodice, **five floating sumi-calligraphy ribbon tails** (each a 5-bone undulating spring-wave `SkinnedMesh`!), and a long curved **Naginata Polearm**. Blends sweeping aerial High/Left/Right arcs with razor-fast golden-glint **Perilous Lunging Thrusts**.

---

## 4. Rigging, `AnimationMixer` & Blade-Bind Parry IK Specification (`src/ik/`)

Every warrior MUST combine authored `THREE.AnimationClip` martial motion (`THREE.AnimationMixer` pose & action blending) with precise mathematical IK run in `lateUpdate(dt)` *after* `mixer.update(dt)`.

### Required Martial `AnimationClip`s
- **Ronin Clips:** `GuardHigh_Jodan` (katana raised diagonally above brow), `GuardLeft_Hasso` (weight coiled left, blade poised left), `GuardRight_Chudan` (right-angled ward), `SlashHigh`, `SlashLeft`, `SlashRight`, `RiposteCounter`, `SweepVaultFlip` (tucked acrobatic hop + downward kick), `MikiriStepStomp`, `StaggerRecoil`, `IaijutsuSheatheAndFlash`.
- **Boss Clips (Unique per Boss!):** Distinct telegraphed `Windup -> ActiveSwing -> ClashRecoil / Recovery` animations clearly broadcasting **High**, **Left**, or **Right** attack vectors via whole-body shoulder/hip coil + brush-ribbon weapon trail, plus dedicated **Perilous Low Sweep** (`Kurokiri`/`Tetsuzan`) and **Perilous Lunging Thrust** (`Tetsuzan`/`Shiranui`) clips.

### Required Mathematical IK Solvers (NaN-Safe, Pole-Vector-Stabilized)
1. **Real-Time Two-Handed 3D Blade-Bind Parry IK (Signature Showcase):**
   - During every enemy strike windup and active swing, track the 3D world line segment of the incoming enemy blade (`enemyHiltWorld` → `enemyTipWorld`).
   - The instant a **Block** or **Perfect Parry** triggers:
     1. Compute the exact 3D world clash point `P_clash` where the enemy weapon intersects the Ronin's defensive arc plane (~0.85m–1.1m ahead of chest).
     2. Compute the required katana orientation quaternion `Q_blade` so the Ronin's blade crosses **perpendicular (`~75°–90°`)** against the incoming enemy swing plane at `P_clash` (so blades visibly lock edge-to-edge in 3D space—never clipping blindly through air!).
     3. Derive exact world grip target `T_rightHand` and pommel target `T_leftHand` along the katana hilt from `(P_clash, Q_blade)`.
     4. Apply **Spine/Chest Twist IK** toward `P_clash`, then solve **Pole-Vector-Stabilized Two-Bone Analytical Arm IK** (`UpperArm -> Forearm -> Hand`) for BOTH the Right Arm and Left Arm simultaneously, locking both hands cleanly onto the katana grip while the enemy's own arm IK absorbs recoil against `P_clash`!
2. **Mikiri Thrust-Pin Foot IK & Lunge/Skid Ground Foot IK:**
   - Standard locomotion & wide martial stances run **2-Bone Analytical Leg + Ankle Ground IK** keeping both sandals planted flat on courtyard stones/steps even while the pelvis drops, twists, or skids backward from heavy Odachi blows.
   - When executing a **Mikiri Counter** against a Perilous Lunging Thrust, solve the Ronin's lead leg IK directly onto the boss's lowered spear/blade tip pinned flush against the snow (`P_pin`), physically stomping the weapon into the ground with an ink shockwave!
3. **Head Look-At & Garment Spring-Chain Dynamics:**
   - Subtle neck/head/kasa-hat look-at constraint tracking the opponent's chest/weapon threat vector.
   - Second-order damped spring physics (`src/ik/springChain.ts`) driving kimono sleeves, waist sash, Kurokiri's straw cape, and Shiranui's 5 calligraphy ribbon tails.

---

## 5. Core Combat Loop, Controls & 3-Breath Pacing Arc

### Controls (Dual-Ergonomic, Crisp & Empowering)
- **Select Guard Vector (`High` / `Left` / `Right`):**
  - **Mouse Directional Flick** (up / left / right with smooth deadzone) **OR** **`W` (High) / `A` (Left) / `D` (Right)** (also mirror on `ArrowUp / ArrowLeft / ArrowRight` and `1 / 2 / 3`).
  - Switching vector immediately re-poses the Ronin's full skeletal guard stance smoothly (80ms blend) and highlights the matching calligraphy stroke of a subtle, diegetic **3-Stroke Ink Stance Arc** painted onto the snow around the Ronin's feet.
- **Deflect / Parry (`Right-Click` or `Shift` / `K` — PLUS Active Stance-Flick Parry!):**
  - **Generous 220ms Perfect-Parry Window:** Either pressing `Right-Click` while matching the attack's vector (High/Left/Right) **OR** flicking into the matching guard vector just before impact triggers a **Perfect Blade-Bind Parry** (65ms hitstop, golden spark shower, ringing steel resonance, zero Ronin posture damage, massive Boss Posture shatter, opens brief counter-riposte window!).
  - Holding guard in the matching stance early performs a **Solid Block** (dull clack, skids boots back through snow, absorbs damage at moderate own-posture cost). Wrong stance on impact takes a hit (3-petal crimson life plum-blossoms; recoverable on each Breath victory!).
- **Directional Counter-Slash (`Left-Click` or `J`):** Fast crisp katana cut along current stance vector; landing a **Riposte** immediately after a Perfect Parry deals bonus Posture damage with crimson-black ink flare.
- **Perilous Sweep Vault (`Space`):** When a crimson brush-kanji **`危` (Sweep — low horizontal ink ring)** flashes, jump-vault cleanly over the low sweep and auto-kick/slash downward off the boss's shoulder for huge Posture damage!
- **Perilous Thrust Mikiri Pin (`S` or `E` — Step-Pin):** When a golden tip-glint + **`危` (Thrust — forward spear line)** flashes, step boldly *into* the thrust to slam your sandal onto the incoming blade via Leg IK!
- **Lethal Iaijutsu Finish (`Left-Click` when Boss Posture Brush-Gauge fractures!):** Triggers slow-motion black-white-crimson execution cut across the courtyard, slicing background bamboo in half!
- **`M`:** Toggle synthesized audio mute.

### Complete 3-Breath Escalation Arc (4–5 Minutes Total)
1. **Live 3D Title Scroll:**
   - The Ronin kneels in quiet meditation beneath falling snow on a stone shrine bridge; bamboo sways gently in wind as live *Sumi-e* shaders ripple. Brush-calligraphy title **`THREE BREATHS` (`三息`)** and `[ DRAW THE BLADE ]` smoothly rises the Ronin into combat stance as **Breath I** steps out of the mist (zero page reload).
2. **Breath I — *Kurokiri, The Mantis Monk* (15s Diegetic Onboarding + Flurry Duel):**
   - Kurokiri opens with clear, deliberate Left → Right → High strikes accompanied by minimalist in-world brush-stroke directional cues so any player masters directional parry in 10 seconds, then escalates into crisp 3-hit alternating kama combos. One Lethal Iaijutsu Stroke defeats him.
3. **Breath II — *Tetsuzan, The Iron-Bell Warden* (Heavy Rhythm + Sweep Vaults):**
   - Snowfall thickens. Tetsuzan crashes onto the courtyard. Introduces heavy knockback skids across the snow and clearly telegraphed **Perilous Low Sweeps** (`Space` vault-kick). Shatter his posture to cleave his bronze bell armor in an iconic Iaijutsu flash.
4. **Breath III — *Shiranui, The Nine-Ribbon Automaton* (Mastery Climax):**
   - Dusk ink-storm; shrine lanterns glow warm gold. Shiranui weaves elegant multi-directional naginata combos with **Perilous Golden Thrusts** (`E`/`S` Mikiri blade-pin!) across two intense posture phases (Phase 2 unleashes swirling ink-ribbons and rapid 4-beat cadence). Final double-stroke Iaijutsu parts the storm clouds and stamps a red hanko seal **`完` (COMPLETE)** onto the scroll!
5. **Victory & Defeat Scrolls:**
   - Defeat dissolves to a contemplative ink-wash scroll (`"THE BREATH FALTHERED"`) with instant **`[ RISE AGAIN — CURRENT BREATH ]`** or **`[ FULL GAUNTLET ]`** replay. Victory displays Parries Landed, Perfect Deflect %, Flawless Breaths, and one-click replay.

---

## 6. 100% Synthesized WebAudio Engine (`src/audio/`)

Build an expressive procedural Japanese acoustic + martial Foley synthesizer via Web Audio API:
- **Shakuhachi Bamboo Flute & Koto Plucks:** Breath-noise-driven waveguide/bandpass resonator playing haunting pentatonic (*In-sen* scale: D, Eb, G, A, C) phrases during quiet standoff moments, fading smoothly as drum tension rises.
- **Dynamic Taiko Posture Drums:** Deep pitch-envelope membrane synthesis (`110Hz -> 42Hz` sub-boom + rim clicks) whose rhythmic subdivision accelerates organically as either duelist's Posture Gauge nears fracture!
- **Modal Steel-on-Steel Parry Synthesis:** Perfect Parries excite a bank of 6 high-Q inharmonic metallic bandpass/sine partials (`1480Hz, 2310Hz, 3690Hz, 5120Hz...`) producing an unmistakable, spine-tingling katana ring; Solid Blocks produce a shorter damped iron clack; Perilous warnings sound a piercing ceremonial *kagura-suzu* chime + low sub drop.
- **Iaijutsu Silence & Sheathe Click:** Drop all ambient music to dead silence on execution flash—only crisp silk swish, crimson slash transient, bamboo sliding apart, and the heavy wooden *koiguchi* scabbard *clack* right as the boss falls!

---

## 7. Project Architecture & Mandatory Self-Verification Loop

### Recommended Clean Source Layout
```text
games/02-three-breaths/
├── package.json
├── tsconfig.json
├── vite.config.ts          # MUST include base: './'
├── index.html
└── src/
    ├── main.ts             # Bootstrap, duel loop, hitstop timer, input, gallery back-link
    ├── world/              # Shrine courtyard, persistent snow-ink canvas RT, sliceable bamboo
    ├── assets/             # Sculpted Ronin & 3 Boss SkinnedMesh builders + sumi brush textures
    ├── ik/                 # 2-bone analytical arm/leg IK, 3D blade-bind clash solver, spring ribbons
    ├── combat/             # Stance machine, attack telegraph timelines, parry/vault/mikiri evaluator
    ├── shaders/            # Sumi-e surface shader, washi grain + calligraphic edge + flash post-pass
    ├── audio/              # Shakuhachi, dynamic taiko, modal steel clash & Iaijutsu Foley synth
    └── ui/                 # 3D title scroll, diegetic snow stance-arc, calligraphy posture brush-bars
```

### Mandatory Pre-Completion Verification (DO NOT SKIP)
Before finishing your session, execute every check below and fix any issue found:
1. **Clean Production Build:** Run `npm run build` inside `games/02-three-breaths` (`tsc && vite build`) with **zero** errors, outputting `games/02-three-breaths/dist/index.html`.
2. **Live Headless Browser WebGL + Console Verification:**
   - Serve `games/02-three-breaths/dist` and inspect via a headless Chromium/Playwright script with WebGL enabled.
   - Assert **zero** `pageerror`, **zero** `console.error`, and **zero** GLSL shader compile/link warnings.
   - Programmatically capture and visually inspect (read the PNGs!) **at least 4 screenshots**:
     1. **Title Meditation Scroll:** Verify warm washi paper texture, expressive *Sumi-e* brush outlines, sculpted sedge-hat Ronin silhouette, bamboo courtyard framing, and calligraphy typography.
     2. **Active Duel Stance & Telegraph:** Verify high-contrast readability between Ronin and Boss, diegetic snow stance arc, and fluid multi-bone garment skinning (zero box/cylinder placeholder limbs).
     3. **Blade-Bind Parry Clash:** Verify exact 3D blade-to-blade intersection IK, two-handed grip alignment, golden spark burst, and persistent ink marks on the snow.
     4. **Iaijutsu Stark Crimson Execution / Boss Transition:** Verify dramatic black-white-crimson woodblock contrast flash and clean UI presentation.
   - Iterate on lighting, brush-edge thresholds, camera framing, or pose curves if anything looks stiff, dark, or ambiguous before completing!
