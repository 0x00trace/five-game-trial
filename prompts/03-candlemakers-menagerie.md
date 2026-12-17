# ONE-SHOT META-PROMPT — GAME 03: `THE CANDLEMAKER'S MENAGERIE`

> **Target Directory:** `games/03-candlemakers-menagerie`
> **Genre:** Tactile Stop-Motion Clockwork Diorama Puzzle-Box & Living-Wick Companion Guide *(Tilt-Shift Macro Orbit)*
> **Art Direction:** Hand-Sculpted Thumbprint Claymation, Stitched Felt, Carved Walnut & Subsurface-Scattered Beeswax Candlelight
> **Kinematic Thesis:** Dual-Scale Runtime IK — Giant 19-Bone **5-Fingered Puppeteer Hand** (Forearm/Wrist + 5-Finger Pinch/Wind/Bend/Cup/Scoop IK) Interacting with Tiny Wax Sprite **"Pip"** (Bipedal Foot IK + Curious Head/Ear Look-At IK + Two-Arm Plead/Reach IK)

---

## 1. Mission & Non-Negotiable Isolation Rules

Build **THE CANDLEMAKER'S MENAGERIE**, an enchanting, deeply tactile, zero-combat 3–6 minute 3D miniature puzzle-box adventure in **Three.js + TypeScript + Vite** overflowing with handcrafted warmth, emotional character animation, and physical delight.

### Strict Workspace & Isolation Rules
1. **Work exclusively inside** `games/03-candlemakers-menagerie/`.
2. **Zero external/sibling code sharing:** Do NOT read, import, or copy code from any sibling directory under `games/`. Every shader, clay/clockwork geometry sculptor, 5-finger hand rig, companion AI/IK system, music-box synthesizer, and embossed workshop UI must be built specifically for `THE CANDLEMAKER'S MENAGERIE`.
3. **Zero external network dependencies at runtime:** Do NOT download external `.glb` models, textures, fonts, or audio samples. Every asset, procedural thumbprint/felt texture, GLSL shader, and WebAudio tine/Foley synthesizer must be 100% self-contained in code.
4. **Vite config contract:** Set `base: './'` and `build.outDir: 'dist'` in `vite.config.ts`. If `window.location.search.includes('gallery=1')`, display a subtle embossed brass workshop plaque (`← ARCHIVE` / `Shift+Esc`) returning to `../../index.html`.

---

## 2. Visual Identity & Custom GLSL Pipeline (*Claymation, Beeswax SSS & Tilt-Shift Macro*)

Every frame must look like a real physical miniature filmed on a macro lens inside a cozy candlelit attic workshop (*Laika / Aardman / Captain Toad / LittleBigPlanet* tactile materiality).

### Color Palette
- **Translucent Honey Beeswax & Flame:** `#FFF4C2` (flame core), `#F6C667` (warm beeswax), `#E37A2B` (deep subsurface amber glow)
- **Sculpted Clay & Stitched Felt:** `#4D8B86` (sage-teal clay), `#D46A5E` (rose-terracotta felt), `#8E6C88` (plum velvet)
- **Walnut Wood & Clockwork Brass:** `#3B2319` (carved walnut turntable), `#D8AE5E` (burnished involute brass gears), `#C97A53` (malleable copper wire)
- **Attic Bokeh Backdrop:** `#18131D` velvet twilight dotted with soft out-of-focus warm amber workshop candle bokeh orbs

### Required Custom Shaders (`src/shaders/`)
1. **Subsurface-Scattered (SSS) Beeswax Material:**
   - Custom GLSL shader for Pip's wax body, miniature candles, and wax refill basins driven dynamically by the live 3D world positions of Pip's head-flame and lit diorama lanterns.
   - Implement wrap-diffuse illumination + view-dependent translucent back-scattering (`pow(clamp(dot(viewDir, -lightDir + normal * 0.45), 0.0, 1.0), 3.0) * thicknessMask`) so Pip's translucent ears, cheeks, and torso glow warm molten amber from within!
2. **Thumbprint Clay, Stitched Felt & 12-FPS Stop-Motion Micro-Boil Shader:**
   - Generate procedural high-res normal & roughness textures for **sculptor's thumbprint clay whorls**, **fuzzy woolen felt**, **brushed brass**, and **wood grain**.
   - On clay & felt surfaces, add a subtle **12-Hz quantized stop-motion surface micro-boil** (stepping a tiny noise-seed offset 12 times per second on surface normals/micro-displacement) so characters look hand-sculpted frame-by-frame while camera orbit and 60 FPS gameplay remain silky smooth!
3. **Tilt-Shift Macro Depth-of-Field & Warm Candle Bloom Post-Pass:**
   - Render scene + depth target (`Math.min(window.devicePixelRatio, 2)`).
   - Apply a miniature **tilt-shift macro DoF blur** across far attic background and extreme near foreground edges while keeping the diorama focal volume tack-sharp, paired with soft warm bloom around live candle flames and gentle warm vignette.

---

## 3. Zero-Placeholder Procedural Sculpting Blueprint (`src/assets/`)

> **STRICT ANTI-PLACEHOLDER BAN:** Never build hands, fingers, Pip, gears, or diorama props out of un-sculpted raw `BoxGeometry`, `SphereGeometry`, or `CylinderGeometry` primitives! Use lofted organic variable-cross-section splines, subdivided/displaced metaball-like clay hulls, true involute-toothed extruded brass gears, braided wick splines, and baked vertex AO.

### Sculpted Assets & Dual-Scale `SkinnedMesh` Rigs
1. **The Candlemaker's Hand (Giant 19-Bone Articulated `SkinnedMesh`):**
   - Enters gracefully from the upper-right workshop space so the forearm never obscures the camera's sightline.
   - Sculpted stitched wool/leather cuff, carved pearwood-and-bisque-porcelain palm with smooth anatomical thumb-pad (*thenar*) mound, gentle knuckle folds, tapered finger pads, and subtle fingernails.
   - **Full 19-Bone Hierarchy (`THREE.Skeleton` + smooth multi-bone `SkinnedMesh`):**
     `ShoulderAnchor -> UpperArm -> Forearm -> Wrist -> Palm`, plus:
     - `ThumbCMC -> ThumbMCP -> ThumbIP`
     - `IndexMCP -> IndexPIP -> IndexDIP`
     - `MiddleMCP -> MiddlePIP -> MiddleDIP`
     - `RingMCP -> RingPIP -> RingDIP`
     - `PinkyMCP -> PinkyPIP -> PinkyDIP`
2. **Pip — *The Living-Wick Sprite* (Miniature Expressive `SkinnedMesh`):**
   - Sculpted plump teardrop beeswax body (~1/4 the size of your sculpted palm!), oversized floppy leaf-like wax ears, glossy dark button eyes with stitched thread cross-detail, tiny felt cross-body satchel, soft stubby clay arms & feet, braided cotton head-wick, and a multi-layered flickering teardrop flame + warm point light.
   - **Melting & Refilling Body Morph/Scale:** As Pip's wick slowly burns down in cold dark zones, Pip's torso bone gently squashes shorter and chubbier with cute wax-drip bulges; stepping into a warm **Beeswax Refill Basin** plumps Pip right back up!
   - **Full Skeleton:** `Root -> Pelvis -> BellySquash -> Chest -> Head -> WickTip`, `EarL1->EarL2`, `EarR1->EarR2`, `ShoulderL->ElbowL->PawL`, `ShoulderR->ElbowR->PawR`, `HipL->KneeL->FootL`, `HipR->KneeR->FootR`.
3. **4 Tactile Clockwork Music-Box Dioramas (Mounted on a Carved Walnut Turntable):**
   - Real toothed **Involute Brass Gears & Winding Keys**, **Malleable Skinned Copper-Wire Ribbon Bridges** (8-bone deformable copper splines you physically pinch and bend into ramps/arches!), **Puffing Leather Bellows** (animated squeeze-accordion meshes emitting visible icy-blue wind particle streams), **Counterweight Drawbridges**, **Warm Beeswax Basins**, **Harmonic Brass Chime-Lanterns**, and each stage's crowning **Starlight Spire Lantern**.

---

## 4. Rigging, `AnimationMixer` & Dual-Scale IK Specification (`src/ik/`)

Both the Giant Hand and Tiny Pip MUST combine `THREE.AnimationMixer` (`THREE.AnimationClip`s) with mathematical IK in `lateUpdate(dt)` *after* `mixer.update(dt)`.

### Required `AnimationClip`s
- **Maker's Hand Clips:** `RelaxedHoverDrift` (natural cascaded finger curl + subtle breathing), `GentleBeckonWiggle`, `CuppedWindShieldPose`, `OpenPalmCradlePose`.
- **Pip Clips:** `BouncyWaddleWalk`, `JoyfulHop`, `ColdDraftShiver` (hugging self, ears drooping), `StartledDuck` (if giant hand swoops too fast!), `ReachUpPlead` (bouncing on tiptoes waving both arms up at your hand!), `LanternCelebrationTwirl`.

### Required Mathematical IK Solvers (NaN-Safe, Pole-Vector-Stabilized)
1. **Giant Hand Arm/Wrist + 5-Finger Contextual Contact IK (`src/ik/handIK.ts`):**
   - **Arm & Wrist Placement:** Project mouse cursor smoothly onto a 3D tactile envelope over the diorama. Solve **Pole-Vector-Stabilized 2-Bone Analytical Arm IK** (`UpperArm -> Forearm -> Wrist`) + smooth wrist quaternion alignment so movement feels poised, organic, and weighted (second-order spring smoothing prevents jittery teleporting!).
   - **5-Finger Multi-Chain Contact IK:**
     - *Pinch & Wind Mode (Hovering/Grabbing Brass Keys, Gears, Sliders):* Solve 3-bone analytical/FABRIK finger chains for **Thumb** and **Index + Middle** fingertips directly onto opposing contact points on the rotating brass key/crank lug! As the player drags in a circle or pulls, the fingers stay locked onto the moving brass metal while the wrist orbits naturally.
     - *Copper-Bridge Sculpting Mode:* Pinching a malleable copper ribbon locks Thumb + Index/Middle onto the closest copper spline control joint, deforming the 8-bone copper `SkinnedMesh` smoothly along your drag curve and baking its new collision ramp path for Pip!
     - *Wind-Shield Cup Mode (`Right-Click` or `Space`, or auto-context near draft):* Smoothly rotates wrist edge-on to the diorama surface and curls all 5 fingers flush against the wooden floor via floor-contact clamping IK—physically blocking cold bellows wind raycasts/particles from hitting Pip's flame!
     - *Gentle Palm Scoop Mode:* Clicking near Pip when Pip wants a lift lowers the open palm flush to Pip's ledge; Pip hops onto the `Palm` bone socket while all 5 fingers curl softly 35% inward as a protective cradle until you lower your palm onto a destination ledge!
2. **Pip's Emotional Look-At, Foot-Plant & Two-Arm Reach IK (`src/ik/pipIK.ts`):**
   - **2-Bone Bipedal Ground & Copper-Ramp Foot IK:** Keeps Pip's little clay feet planted cleanly on sloped wood, gear teeth, and custom-bent copper wire arches, paired with squash-and-stretch belly bone bounce.
   - **Expressive Head + Floppy-Ear Look-At IK:** Pip's `Head` bone smoothly aims (clamped within cute anatomical pitch/yaw limits) toward your giant `IndexDIP` fingertip whenever your hand comes within close proximity, or toward the nearest warm lantern/hazard! Ear chains trail via second-order spring physics.
   - **Reactive Velocity Trust System + Two-Arm Reach-Up IK:** Track giant hand speed `v_hand`. Moving abruptly fast right over Pip triggers brief `StartledDuck`; hovering gently near Pip at a ledge gap causes Pip to look up into your palm and solve **2-Bone Analytical Arm IK on BOTH tiny paws** reaching directly toward your giant thumb and index finger!

---

## 5. Core Puzzle Loop, Controls & 4-Diorama Pacing Arc

### Controls (Effortless, Intuitive, Tactile)
- **`Mouse Move`:** Guide the Candlemaker's Hand across the diorama focal plane.
- **`Left-Click (Hold & Drag)`:** Context-smart tactile interaction—**Pinch & Wind** brass keys/gears, **Bend & Shape** malleable copper wire bridges, **Slide** matchbox counterweights, or **Gently Scoop / Set Down** Pip onto ledges.
- **`Space` or `Middle-Click` (Hold) — *Cup Hand Windbreak*:** Places your curved palm & fingers down onto the board as a physical wall shielding Pip's flame from icy bellows gusts (also show subtle diegetic visual hint on first bellows!).
- **`Right-Click Drag` or `A / D` (and `Q / E`):** Smoothly rotate the walnut music-box turntable to inspect and manipulate all 4 sides of each miniature diorama (`Scroll Wheel` or `W / S` adjusts macro zoom / hand hover height).
- **`R`:** Reset current diorama softly; **`M`:** Toggle synthesized audio mute.

### Complete 4-Diorama Escalation Arc (4–6 Minutes Total)
- **Pip's Guiding Rule (Clear & Readable):** Pip naturally walks along safe connected paths toward the brightest **Lit Brass Lantern** in sight! Meanwhile, Pip's **Living Head-Wick** slowly shortens over ~45 seconds (faster if hit by cold blue bellows drafts; fully restored + joyous chime whenever Pip touches a warm **Beeswax Basin** or lights a **Checkpoint Lantern**!).
1. **Live 3D Title Diorama:**
   - Close-up macro shot: tiny unlit Pip snoozes beside a brass match-holder on the gently ticking walnut music-box while your giant sculpted 5-fingered hand tracks your mouse through golden dust motes. Pinching the glowing matchstick or clicking **`[ LIGHT THE WICK ]`** touches flame to Pip's crown—Pip lights up with warm subsurface amber glow, hops cheerfully, and **Diorama I** unfolds seamlessly!
2. **Diorama I — *The Winding Stair* (15-Second Seamless Onboarding):**
   - Subtle embossed brass rotational arrows appear right beside a brass winding key when your fingers near it: pinch & wind the key to raise spiral wooden steps, then pinch & arch a malleable copper ribbon across a gap so Pip waddles up and ignites the first **Starlight Spire**!
3. **Diorama II — *The Whispering Bellows*:**
   - Rotating the turntable reveals rhythmic puffing leather bellows blowing cold blue streams across a felt Causeway. Cup your giant hand (`Space`) to shield Pip's flickering flame as Pip crosses, refill Pip's wax in a molten honey-wax basin, and wind a drawbridge gear to reach Spire II.
4. **Diorama III — *The Bell-Maker's Balcony*:**
   - Vertical multi-sided clockwork tower! Pip reaches a dead-end balcony, looks up at your hand, and waves both little paws (`ReachUpPlead` IK)—gently scoop Pip into your palm, rotate the turntable to the upper gear gallery, set Pip down beside a chime lantern, and hold a spring-loaded brass counterweight down with your index finger while Pip crosses to Spire III.
5. **Diorama IV — *The Grand Conservatory Carousel* (Magical Finale):**
   - A dazzling 3-tier miniature carousel combining winding a central music-box mainspring, sculpting two copper sky-bridges between tiers, shielding twin alternating bellows gusts, and helping Pip light **3 Harmonic Chime-Lanterns**—setting the entire brass menagerie spinning in warm golden bloom as the full polyphonic music-box theme blossoms!

---

## 6. 100% Synthesized WebAudio Engine (`src/audio/`)

Build a cozy, enchanting acoustic toybox & ASMR Foley synthesizer via Web Audio API:
- **Tempo-Reactive Polyphonic Music-Box Tines:** Synthesize metallic plucked music-box comb tines & celesta harmonics (FM sine pairs with crisp high metallic transient click + warm wooden soundboard body resonance in F Lydian / Major pentatonic). **Magical Touch:** Winding brass gears subtly speeds up / brightens the music-box arpeggio; letting Pip's flame grow very dim gently slows and mellows the high harmonics!
- **Tactile ASMR Material Foley:**
  - Soft muted clay *pitter-pat-squish* footsteps synced to Pip's bipedal foot IK touchdowns!
  - Precision brass ratchet *tick-tick-tick* clicks synced per-degree to winding keys & gears.
  - Warm tonal metallic *twang-bend* when shaping malleable copper wire bridges.
  - Breath-like leather bellows *whoosh* (filtered pink noise) that audibly muffles (`lowpass` filter shift!) the moment your giant cupped hand blocks the airstream!
  - Tiny expressive pitched melodic bell-squeaks (`cooing chime glide`) from Pip when waving up at your hand, hopping into your palm, or lighting a Spire!

---

## 7. Project Architecture & Mandatory Self-Verification Loop

### Recommended Clean Source Layout
```text
games/03-candlemakers-menagerie/
├── package.json
├── tsconfig.json
├── vite.config.ts          # MUST include base: './'
├── index.html
└── src/
    ├── main.ts             # Bootstrap, turntable orbit, tactile raycasting, gallery back-link
    ├── dioramas/           # 4 multi-sided clockwork stages, navigation graph, puzzles, bellows
    ├── assets/             # Sculpted 19-bone Hand, Pip SSS mesh, involute gears, procedural clay maps
    ├── ik/                 # Forearm/wrist + 5-finger contact IK, deformable copper chain, Pip IK
    ├── entities/           # Pip autonomous emotional AI & wick state, Hand interaction controller
    ├── shaders/            # Beeswax SSS shader, thumbprint clay 12fps boil, tilt-shift DoF post-pass
    ├── audio/              # Polyphonic music-box tine synth & tactile clay/brass/bellows Foley
    └── ui/                 # Live 3D match-light title, embossed brass turntable cues, cozy finale overlay
```

### Mandatory Pre-Completion Verification (DO NOT SKIP)
Before finishing your session, execute every check below and fix any issue found:
1. **Clean Production Build:** Run `npm run build` inside `games/03-candlemakers-menagerie` (`tsc && vite build`) with **zero** errors, outputting `games/03-candlemakers-menagerie/dist/index.html`.
2. **Live Headless Browser WebGL + Console Verification:**
   - Serve `games/03-candlemakers-menagerie/dist` and inspect via headless Chromium/Playwright with WebGL enabled.
   - Assert **zero** `pageerror`, **zero** `console.error`, and **zero** GLSL shader compile/link errors.
   - Programmatically capture and visually inspect (read the PNGs!) **at least 4 screenshots**:
     1. **Title Toybox Scene:** Verify warm tilt-shift bokeh, walnut & brass music-box craftsmanship, Pip's sculpted silhouette, and the sculpted 5-fingered Maker's Hand.
     2. **Active Diorama & Subsurface Candle Glow:** Verify Pip's warm amber SSS beeswax glow lighting nearby clay/felt surfaces, crisp involute gears, and readable cozy stage layout (ensure scene is warmly lit—never murky!).
     3. **5-Finger Pinch / Copper-Bend / Cup Interaction:** Verify all 5 fingers deform cleanly as a sculpted `SkinnedMesh` without detached sausage cylinders or broken wrist angles, and verify Pip's head look-at IK tracking the hand.
     4. **Turntable Rotation / Spire Ignition Celebration:** Verify golden lantern bloom and clean embossed workshop presentation.
   - Tune lighting warmth, camera framing, hand screen-space obstruction, and DoF focal plane until every screenshot looks like an award-winning stop-motion miniature!
