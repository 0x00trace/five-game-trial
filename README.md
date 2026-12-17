# Five-Game Trial

A curated collection of **5 strictly isolated, artistically distinct 3D Three.js prototypes**—each built in its own dedicated one-shot session with bespoke procedural sculpting, custom GLSL shaders, vertex-skinned skeletal rigs with mathematical Inverse Kinematics (IK), and synthesized WebAudio music/Foley.

See **[DESIGN_BIBLE.md](./DESIGN_BIBLE.md)** for the full creative & technical architecture.

## Session Execution Roadmap

Run each game in its own dedicated session, one at a time:

1. **Session 1 — `IRONBARK: STRIDER OF THE ASH`** *(Tactical Walker Traversal & Harpoon Action)*
   - Meta-Prompt: [`prompts/01-ironbark.md`](./prompts/01-ironbark.md)
   - Prompt to run: `Read and execute prompts/01-ironbark.md end-to-end.`
2. **Session 2 — `THREE BREATHS`** *(1v1 Sumi-e Precision Stance Sword-Parry Boss Rush)*
   - Meta-Prompt: [`prompts/02-three-breaths.md`](./prompts/02-three-breaths.md)
   - Prompt to run: `Read and execute prompts/02-three-breaths.md end-to-end.`
3. **Session 3 — `THE CANDLEMAKER'S MENAGERIE`** *(Tactile Claymation & Beeswax Diorama Puzzle-Box)*
   - Meta-Prompt: [`prompts/03-candlemakers-menagerie.md`](./prompts/03-candlemakers-menagerie.md)
   - Prompt to run: `Read and execute prompts/03-candlemakers-menagerie.md end-to-end.`
4. **Session 4 — `VESPERA: GLASSWING`** *(Iridescent Stained-Glass Aerial Rhythm-Flow Arcade)*
   - Meta-Prompt: [`prompts/04-vespera-glasswing.md`](./prompts/04-vespera-glasswing.md)
   - Prompt to run: `Read and execute prompts/04-vespera-glasswing.md end-to-end.`
5. **Session 5 — `HADAL REACH`** *(1st-Person 1970s Cassettpunk Abyssal Salvage & Sonar Thriller)*
   - Meta-Prompt: [`prompts/05-hadal-reach.md`](./prompts/05-hadal-reach.md)
   - Prompt to run: `Read and execute prompts/05-hadal-reach.md end-to-end.`

## Running the Exhibition Launcher

At any point (even after just 1 game is built), launch the unified museum gallery from the repo root:

```bash
npm start
# Opens http://localhost:4170 and automatically detects every built games/0X-*/dist/
```

To package all completed games into a single deployable static `dist/` folder:

```bash
npm run build
npm run preview
```
