# SMALL GAME — Pixel-First Dino Runner + RL (Python-only)

Focused, execution-level plan: build a **small deterministic Dino Runner in Python**, make it fun
to play in a pygame window, then train an RL agent that sees **only the rendered screen and three
controls** (no speed, velocity, or obstacle `dx` fed to the model).

- Exact reference rules and constants: [PARITY.md](PARITY.md)
- Roadmap, architecture, RL design, risks: [PLAN.md](PLAN.md)
- This file is the step-by-step build plan for the small game and the pixel-only agent.

**Stack:** Python 3.11+, `pygame-ce` (playable window), NumPy (sprites + headless frames + obs),
PyTorch (PPO CNN), pytest. No TypeScript, no Node, no browser, no IPC bridge — sim, renderer, env,
and training are all Python, in one process.

---

## 1. What we are building

**The small game**

- Normal desktop mode: 600×150 logical canvas, fixed 60 Hz, pygame window (optionally integer-scaled
  ×2/×3 for a comfy window; all logic stays 600×150).
- T-Rex: variable-height jump, fast-drop, duck, collision boxes.
- Obstacles: small cactus, large cactus, pterodactyl (3 heights), groups, speed gates, gaps,
  duplicate limit, retry-on-reject spawner.
- Speed ramp, distance/score, game over, restart, high score, first-run intro.
- Day/night: score-triggered inversion window, moon phases, stars.
- Seeded RNG + deterministic sim from tick 0; own pixel art defined in code (no external assets).

**The RL setup (pixels in, controls out)**

- Observation: a stack of low-res grayscale frames rendered headlessly from the sim snapshot.
- Actions: `0 = noop`, `1 = jump (hold)`, `2 = duck (hold)`.
- Reward, time limit, seeds, logging: owned by the Python env; the sim stays reward-free.
- Learner: small CNN + PPO (PyTorch), trained on in-process vectorised envs.

**Not required for v1 (optional later)**

- Feeding speed/velocity/`dx` or any hand-crafted observation vector to the learner.
- Vector-observation PPO / pixel-vs-vector sample-efficiency comparison.
- Full statistical parity harness, mobile/touch, slow/a11y mode, audio, alt/arcade modes.
- Browser deployment (optional stretch: `pygbag` pygame→WASM export, or just a GIF/video demo).

---

## 2. How the agent sees the game

"Give it the image and the controls." A single frame shows *where* things are but not *how fast*
they are moving, so we give it the last few frames — the same way a player sees the T-Rex rising,
a bird approaching, or the ground scrolling. The CNN infers motion from the frame stack.

| Item | Default | Notes |
|---|---|---|
| Frame source | 600×150 logical canvas rendered from the snapshot by the pure-NumPy rasterizer | deterministic, no SDL/pygame in the training loop; same scene ops + sprites as the pygame window |
| Downscale | grayscale **160×40** (4:1, preserves aspect) | 128×32 alternate; T-Rex ≈ 12×12 px, bird heights y = 100/75/50 stay distinct; verify by eyeballing one downscaled frame |
| Frame stack | **4 × 40 × 160** `uint8` (`0..255`), PPO scales to `[0, 1]` | motion/velocity cue + jump/fall state without state inputs |
| Action repeat | `K = 4` ticks per decision (tune 3–4) | 15 decisions/s; smaller K optional if short-hop control matters |
| Actions | `0 = noop`, `1 = jump held`, `2 = duck held` | held-input edge model (PARITY §9.2); duck in air triggers fast-drop |
| Reward (default) | `+1` per surviving decision after pre-roll, `-1` on crash | alternatives `+Δscore`, obstacle-clear bonus — configurable and hashed |
| Termination | `crashed === true` | |
| Truncation | `TimeLimit`: **60–120 s** sim time or max decisions | 30 s is too short: no pterodactyls before 41.7 s, no night before ≈60 s |
| Eval | fixed held-out seeds (e.g. 32), never used for training | mean + median + spread; deterministic policy reported separately |

No game-state numbers go into the policy. Day/night inversion simply flips the rendered palette,
so the vision track also doubles as a domain-shift test later.

---

## 3. Environment rules (not model inputs — but learning needs them)

- **Reset pre-roll:** `reset(seed, options)` deterministically auto-plays the first jump + 24-tick
  intro (plus optional idle/start state) without paying reward, and starts the episode in `running`.
  This removes dead time and prevents the `waiting`-state free-reward exploit. The faithful
  `waiting → intro → running` path stays in the sim for the playable game and golden tests.
- **Step:** hold the chosen action for `K` ticks, render the next observation, return raw `events`
  and `info` (`score`, `distance`, `obstaclesCleared`, `crashed`, obstacle type mix, `night`).
  Reward composition lives in the env wrapper, not the sim.
- **Start-state options (env-only):** optional pre-roll to a starting speed / running ticks /
  distance band, and starting inside a night window (with phase). Invariants (empty obstacle
  history, consistent score/distance/speed, deterministic RNG state) are unit-tested. Default is a
  clean start; eval grids use explicit options.
- **Horizon and feature coverage:** from a clean start, large-cactus groups appear at ≈16.7 s,
  pterodactyls at ≥41.7 s, the first night window at ≈60 s. Training/eval defaults or a
  start-speed curriculum must cover birds, duck/fast-drop, and night; log per-episode feature
  coverage so "the agent never saw birds" is visible. PPO bootstraps values on truncation.
- **Baselines:**
  - Random policy — floor.
  - Scripted heuristic — reads sim state directly (allowed: it is not the learner): jump when
    `dx`/time-to-contact crosses a speed-derived threshold, duck for high birds. Run on episodes
    that include birds and night so it validates the env is solvable and the duck/fast-drop path
    works.
- **Determinism:** same seed + same action trace + same pre-roll options ⇒ identical sim snapshots
  **and** identical rendered frame hashes. Sim imports only Python stdlib (`math`, `typing`, …; no
  `pygame`, `numpy`, `random`, `time`, I/O); rounding uses `js_round(x) = floor(x + 0.5)` to match
  JS `Math.round` (PARITY §10); cosmetic state is deterministic; canonical JSON snapshot hashing.

---

## 4. Architecture and layout

`docs/` holds the markdown docs; `src/` is the Python source root (`pip install -e .` or
`PYTHONPATH=src`); `tests/` holds pytest tests.

```
docs/                      README.md PLAN.md PARITY.md SMALL_GAME.md
src/dino_runner/
  sim/                     pure stdlib Python — no pygame/numpy/random/time/I/O
    config.py              all constants from PARITY
    rng.py                 mulberry32 + inclusive randint, snapshotable state
    trex.py                jump / endJump / updateJump / speedDrop / duck / boxes
    obstacles.py           construction rules + draw order + gaps + movement
    world.py               state machine, §9.1 tick order, spawner, collision, score, night, restart
    snapshot.py            deep snapshot + canonical hash
  render/
    art.py                 original pixel-art sprites (palette-indexed arrays) + pixel font digits
    scene.py               snapshot (+ deterministic cosmetics) → draw ops (shared)
    canvas.py              pygame adapter: draw ops → 600×150 window/offscreen surface
    software.py            NumPy rasterizer: draw ops → grayscale frames (RL obs)
  app/
    loop.py                60 Hz fixed-step loop, pygame window/scaling, HUD, high score file
    input.py               keyboard/pointer → InputState
    __main__.py            `python -m dino_runner`
  rl/
    env.py                 DinoEnv: pixel obs, Discrete(3), actionRepeat, reward, TimeLimit, pre-roll
    baselines.py           random + scripted heuristic
    ppo.py                 PyTorch PPO + small CNN, vectorised in-process envs, logging, eval
tests/                     pytest: constants, mechanics, determinism, golden traces/frames, env
pyproject.toml             deps: pygame-ce, numpy, torch, pytest (+ gymnasium for the env API)
```

Key boundaries:

- **Sim** (`dino_runner.sim`) imports only Python stdlib (`math`, `dataclasses`, `typing`, …).
  It advances only via `world.step(input)` at `dt = 1000/60`, following the per-tick order in
  PARITY §9.1; all state is plain data (dataclasses / dicts / lists / ints / floats / bools) that
  `snapshot.py` can deep-copy and hash canonically.
- **One scene, two renderers:** `scene.py` turns a snapshot (+ deterministic cosmetic state) into
  sprite-rect draw ops. `canvas.py` blits the same sprites with pygame for the playable window;
  `software.py` blits them into a 600×150 logical palette-indexed buffer with NumPy, applies
  day/night inversion, and downsamples to 160×40 grayscale. No duplicated visual logic; training
  frames never depend on SDL/pygame; pixel-art integer blits only (no anti-aliased text — score
  digits are sprites in `art.py`).
- **Input model:** held `{jumpHeld, duckHeld}` with per-tick edges, releases before presses,
  level-triggered ground duck (PARITY §9.2); snapshot includes `prevInput`.
- **Restart:** `world.restart(via: 'enter' | 'jump')` valid in `crashed`; clears `obstacleHistory`,
  continues the world RNG stream, skips intro (PARITY §9.3). App shell maps Enter / post-72-tick
  jump keyup / click to it.
- **Env**: `DinoEnv` wraps a `World` + software renderer **in the same process** — no bridge, no
  sockets. Vectorised training = N independent `DinoEnv` instances stepped in a loop (optionally
  across processes with `multiprocessing` if throughput demands); each env is seeded independently.

---

## 5. Build order

### Step 0 — Docs, repo, project skeleton

- Docs in `docs/`: `README.md`, `PLAN.md`, `PARITY.md`, `SMALL_GAME.md` (this file), all
  Python-only and consistent.
- `git init` (exists), `.gitignore` (`.venv`, `__pycache__`, `.pytest_cache`, `runs/`,
  `checkpoints/`, `*.gif`? keep demo gif), `pyproject.toml` (Python 3.11+, deps), venv, pytest
  config (`pythonpath = ["src"]`), `src/dino_runner/` + `tests/` packages, CI workflow skeleton.
- **Exit:** docs consistent and committed; `pytest` runs (empty/placeholder); imports resolve.

### Step 1 — Sim core (`src/dino_runner/sim/`)

- `config.py` — every constant from PARITY tables.
- `rng.py` — `mulberry32` seeded state, inclusive `randint`, snapshotable state.
- `trex.py` — jump, `endJump`, `updateJump`, `speedDrop`, duck, collision boxes, intro slide rule
  (clone keeps `x = 50`), `js_round`.
- `obstacles.py` — construction rules and draw order, group stretching, gaps, speed gates, bird
  height/offset, movement.
- `world.py` — state machine (`waiting | intro | running | crashed`), §9.1 tick order, spawner,
  collision, distance/speed/score, night state, restart, snapshot + canonical hash.
- Tests (pytest): constants table; `js_round` negative halves; jump trajectory at speed 6 (full
  hold 35 ticks apex y=2; release before tick 4 ignored; earliest cut tick 5 → 28 ticks apex y=31;
  `speedDrop`); duck + held-duck input rules; spawner invariants + draw counts (3 values cactus /
  5 bird / +1 per reject) + order (move/remove before spawn, new obstacle static on spawn tick);
  strict AABB edge cases; score/speed anchors; lifecycle (first jump freeze, 24-tick intro, first
  spawn check on 181st running tick, first-running-tick state 6.058 / ≈145.09 / score 4); night
  trigger frames + 721-tick window; restart semantics; two-run determinism test.
- Mechanical boundary check: import-lint test (AST/import scan) that `dino_runner.sim` only imports
  stdlib `math`/`dataclasses`/`typing`-style modules and never `pygame`, `numpy`, `random`, `time`,
  `datetime`, `os`; sim tests run without initializing SDL.
- **Exit:** all unit + determinism tests pass in CI; zero forbidden imports.

### Step 2 — Playable game (pygame-ce)

- `art.py`: original pixel art sprites — T-Rex run/duck/jump/crash frames, small/large cactus,
  pterodactyl flap (2 frames), horizon line, clouds, moon phases, stars, digits/pixel font.
- `scene.py` + `canvas.py`; `app/loop.py` fixed-step 60 Hz accumulator; keyboard (↑/Space jump,
  ↓ duck, Enter restart) + pointer click jump; HUD (score, high score in a local JSON save file,
  restart hint); intro; day/night inverted palette + night art; pause on window focus loss/blur;
  window 600×150 (integer-scaled e.g. ×2/×3 with nearest neighbour; logical coords stay 600×150).
- **Exit:** playable at 60 Hz; manual side-by-side checklist (PARITY §12.5) passed with documented
  deviations only; no `pygame`/`numpy`/I/O imports in `sim`; golden frame traces from `scene.py`.
- Run with `python -m dino_runner` (editable install or `PYTHONPATH=src`).

### Step 3 — Pixel env (headless frames + in-process Gym env + baselines)

- `software.py`: NumPy rasterizer drawing `scene.py` ops into a palette-indexed 600×150 buffer,
  day/night inversion, downscale to 160×40 (or 128×32) grayscale, frame stacking (deque of last 4
  frames); deterministic cosmetic state (clouds/moon/stars from tick/seed); frame hashing. No SDL
  needed for training.
- `rl/env.py`: Gymnasium-style `DinoEnv` wrapping `World` + software renderer — observation
  `Box(uint8, (4, 40, 160))`, action space `Discrete(3)`, `actionRepeat`, default reward
  (`+1` survivor / `-1` crash), `TimeLimit` (60–120 s), info dict of raw facts + feature coverage,
  `reset(seed, options)`, deterministic zero-reward pre-roll, start-state options + invariant tests.
- `rl/baselines.py`: random + scripted heuristic. Benchmark decisions/sec and renders/sec
  (pure-Python sim + NumPy frames); add parallel/batched env stepping via `multiprocessing` if
  needed.
- **Exit:** scripted baseline clears obstacles reliably (including high-bird duck/fast-drop episodes
  and night-start episodes); env reset/step/done verified; frame determinism; throughput recorded.

### Step 4 — Train PPO on pixels

- `rl/ppo.py`: small CNN (3 conv layers + FC ~256), PPO with vectorised in-process envs, config/git
  hash + seed logged, checkpoints to gitignored dir, eval on fixed held-out seeds with raw metrics.
- Train ≥ 3 seeds per chosen config; record learning curves and eval table. Tune resolution, frame
  stack, `actionRepeat`, horizon/curriculum, reward only if needed (log config hash for each run).
- **Exit:** beats random decisively and matches/beats the scripted baseline on held-out seeds at the
  chosen horizon (60–120 s); learning curves + eval table committed; reproducible command documented.

### Step 5 — Polish and portfolio wrap

- Demo: playable `python -m dino_runner`, recorded GIF/video of the trained agent playing; optional
  stretch: `pygbag` web export of the pygame game.
- Day/night robustness table (train with vs without night randomisation; eval day/night grid).
- Optional stretch only after v1: vector-observation PPO comparison, statistical parity harness.
- README numbers, PARITY results, transfer notes (e.g. Steel Money Derby).
- **Exit:** reproducible training script + configs + plots committed, demo playable, docs updated.

---

## 6. Definition of done (v1)

- [ ] Playable 600×150, 60 Hz Dino Runner (pygame window) with own art, day/night, procedural
      obstacles, restart, high score.
- [ ] Pure-stdlib deterministic sim + pytest suite pass in CI; sim boundary enforced by import test.
- [ ] Headless pixel env: 4-frame grayscale stack, 3 actions, action repeat, pre-roll reset,
      reward + TimeLimit in Python env, random + scripted baselines, deterministic frame hashes.
- [ ] PPO CNN trained from pixels only, beats random decisively and matches/beats scripted on
      held-out seeds at 60–120 s horizons; ≥ 3 training seeds; logs + plots + reproducible command.
- [ ] README/PLAN/PARITY/SMALL_GAME docs consistent; demo + write-up.

---

## 7. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Pixel RL needs many samples / slow to learn | small frames (160×40), action repeat K=4, frame stack, vectorised in-process envs (multiprocessing if needed); validate env with scripted baseline first so failures are algorithm/env bugs, not mystery; GPU if available |
| Python sim/frame rendering too slow | measure decisions/sec in Step 3; render only final frame per decision; NumPy integer blits + cached sprites; step N envs in-process; split across processes if needed; game is tiny so this is unlikely to bottleneck vs PPO |
| Short horizon hides birds/night/groups | defaults 60–120 s or start-speed curriculum; log feature coverage per episode; eval at horizons covering features |
| Free reward / waiting/noop exploit | reset starts in `running`; pre-roll and `waiting` steps pay zero; TimeLimit in env |
| Renderer drift or non-deterministic frames | shared `scene.py` draw ops + sprites; NumPy rasterizer is the training renderer; integer blits only, no anti-aliased text; deterministic cosmetic state; golden frame hashes |
| Python `round()` vs JS `Math.round()` mismatch | single `js_round(x) = floor(x + 0.5)` helper used everywhere sim rounds; unit tests on negative halves |
| Scope creep (vector obs, parity harness, mobile, audio, browser port) | out-of-scope list; optional stretch items only after Step 5 exit criteria |
| Parity drift | PARITY.md single source; constants + mechanic tests; documented deviations (PARITY §11) |

---

## 8. Open questions (settle in Step 3/4, defaults in code)

- Frame size 160×40 vs 128×32; frame stack 4 vs 3.
- `actionRepeat` default K = 4 vs 3 (min jump height is reached at tick 4; K ≥ 3 makes short-hop
  timing coarse — check scripted baseline sensitivity).
- Default reward (+1/step −1 crash vs `+Δscore`), training horizon (60 s vs 120 s vs curriculum),
  and how much start-state randomisation to use.
- Number of parallel envs (in-process vs multiprocessing) given measured throughput.
- CNN width/depth and PPO hyperparameters.
