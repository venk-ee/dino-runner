# PLAN — Dino Runner

Roadmap and design for a deterministic reimplementation of the Chromium offline runner, built as a
**small playable Python game first**, then used as a **pixel-only RL environment** — the agent sees
rendered frames and controls, with no hand-engineered game state — followed by a portfolio
write-up.

- Reference behaviour and constants: [PARITY.md](PARITY.md)
- Execution-level build steps for the small game + pixel agent: [SMALL_GAME.md](SMALL_GAME.md)

**Stack:** Python 3.11+, `pygame-ce` (playable window), NumPy (sprites, headless frames, obs),
PyTorch (PPO CNN), pytest. Sim, renderer, env, and training are all Python and run in the same
process — no TypeScript/Node/browser layer, no IPC bridge.

---

## 1. Goals

1. **Playable game**: feels and plays like the original at 600×150 (normal desktop mode), with the
   procedural obstacle generator and the day/night cycle intact.
2. **Mechanics parity**: rules and constants match the reference; verified by tests, not by eye.
3. **Determinism**: same seed + same input sequence ⇒ identical state and identical frames.
4. **Pixel-first RL environment**: pure sim runs headless; a deterministic renderer turns snapshots
   into small grayscale frames; the agent gets **pixels + 3 controls only**. Python owns the RL
   framework, reward composition, training, and evaluation.
5. **Portfolio**: a clear story about behavioural parity, env engineering, and learning from the
   screen — small enough to finish, deep enough to matter.

## 2. Scope

**In scope (v1)**

- Normal desktop mode: 600×150 logical window, fixed 60 Hz.
- T-Rex: jump (variable height), fast-drop, duck, collision boxes.
- Obstacles: small cactus, large cactus, pterodactyl (all three heights), grouping, speed rules,
  gap rule, duplicate limit, retry-on-reject spawner.
- Speed ramp, distance/score, game over, restart, high score.
- Day/night: score-triggered inversion window, palette inversion, moon phases, stars.
- Seeded RNG, sim snapshots, headless stepping.
- **Pixel-only RL**: deterministic headless frame renderer, pixel frame-stack env, random +
  scripted baselines, PPO CNN agent trained from pixels, evaluation on held-out seeds.

**Out of scope (v1, optional stretch later)**

- Mobile/touch responsive layout and `mobileSpeedCoefficient` speed scaling.
- Slow-speed / audio-cue accessibility mode (constants listed in PARITY for reference).
- Audio and generated sound cues.
- Arcade/alt game modes, collectables, CSS intro animation exactness.
- Chromium error-page integration, profile high-score sync.
- Original Chromium sprite sheets, sounds, fonts, or branding (we use original art).
- Vector-observation PPO / pixel-vs-vector sample-efficiency comparison (optional stretch after v1).
- Full statistical parity harness beyond constants/mechanics/golden/frame tests (optional stretch).
- Browser deployment (optional stretch: `pygbag` export, or a GIF/video demo instead).

## 3. Architecture

```
┌────────────────────────────── All Python, one process ─────────────────────────────┐
│  src/dino_runner/sim/      pure stdlib Python — no pygame/numpy/random/time/I/O     │
│      config.py  rng.py  trex.py  obstacles.py  world.py  snapshot.py                 │
│  src/dino_runner/render/                                                             │
│      art.py        original pixel-art sprites as palette-indexed arrays              │
│      scene.py      snapshot → draw ops (shared by both renderers)                    │
│      canvas.py     pygame adapter: draw ops → 600×150 window/offscreen surface       │
│      software.py   NumPy rasterizer: draw ops → 160×40 grayscale frames (RL obs)     │
│  src/dino_runner/app/      fixed-step 60 Hz loop, keyboard/pointer input, HUD        │
│      loop.py  input.py  __main__.py   (`python -m dino_runner`)                      │
│  src/dino_runner/rl/       DinoEnv wrapping World + software renderer (in-process)   │
│      env.py        pixel obs, 3 actions, actionRepeat, reward, TimeLimit, pre-roll   │
│      baselines.py  random + scripted heuristic                                       │
│      ppo.py        PyTorch PPO + small CNN, vectorised envs, logging, eval           │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

`docs/` holds the markdown docs; `src/` is the Python source root (`pip install -e .` or
`PYTHONPATH=src`); `tests/` holds pytest tests.

### Boundary rules (non-negotiable)

| Rule | Reason |
|---|---|
| `dino_runner.sim` imports only Python stdlib (`math`, `dataclasses`, `typing`, …): no `pygame`, `numpy`, `random`, `time`, `datetime`, `os`, no I/O | determinism + headless training + fast tests |
| Sim advances only via `world.step(input)` at fixed `dt = 1000/60` ms, in the PARITY §9.1 tick order | no frame-rate dependence; exact mechanics parity |
| Sim owns all gameplay state, including `inverted`, `invertTimer`, `score`, `rng`, `prevInput` | snapshot is the whole truth |
| Renderer reads state; cosmetic randomness (clouds, stars, blink) uses a separate RNG stream | visuals must not perturb sim RNG sequence |
| One `scene.py` draw-op description + `art.py` sprites feed both the pygame canvas and the headless NumPy rasterizer; training frames come from the pure-NumPy renderer | window and training frames share visual logic; deterministic frame hashes independent of SDL |
| The learner gets pixels only; no speed/velocity/`dx` features enter the policy. (Scripted baselines may read sim state directly — they are not learners.) | "learns from the screen" stays honest |
| The game app is "just the game"; reward, curriculum, time limits, logging live in the RL env/training code | sim is the simulator, env/PPO is the RL framework |
| Sim emits raw facts/events (`score`, `distance`, `obstaclesCleared`, `crashed`, obstacle mix, `night`), not shaped reward | reward experiments need zero sim edits |

### World model

- Coordinates: pixels, origin top-left, y down, logical canvas 600×150 (window may be integer-scaled
  ×2/×3 for visibility; gameplay stays 600×150).
- State (one plain data object, JSON-serialisable):
  - `tick`, `mode: 'waiting' | 'intro' | 'running' | 'crashed'`
  - `trex`: `x, y, vy, jumping, ducking, speedDrop, reachedMinHeight, jumpCount`
  - `obstacles`: array of `{type, size, x, y, width, height, speedOffset, gap, followingObstacleCreated}`
  - `speed`, `distanceRan`, `runningTime`, `score`
  - `night`: `inverted, invertTimer, invertTrigger`
  - `prevInput`, `rng` state, `events` (this tick: `jumped`, `ducked`, `cleared`, `crashed`, …)
- Input (low-level held state): `{ jumpHeld: boolean, duckHeld: boolean }`; edges derived per tick
  against `prevInput`, **releases processed before presses** (PARITY §9.2).
  - `jumpHeld` rising edge → `startJump` (if not jumping/ducking); falling edge → `endJump` (jump cut).
  - `duckHeld`: on ground → ducking (level-triggered: stays ducking through a landing while held);
    rising edge airborne → `setSpeedDrop()`; falling edge → clears speedDrop and duck.
  - Ignored while `waiting`; snapshots include `prevInput` so edge detection survives restore.
- Restart: `world.restart(via: 'enter' | 'jump')` valid in `crashed`, clears `obstacleHistory`,
  continues the world RNG stream, skips intro (PARITY §9.3).
- Snapshot = deep copy of state; canonical `hash(snapshot)` used in golden tests.

### Determinism contract

1. Same `seed` + same per-tick input sequence ⇒ identical snapshots at every tick, and identical
   rendered frame hashes once pixels exist.
2. No wall-clock reads in sim. Fixed 60 Hz ticks; the 0.4 s intro is 24 ticks (landing tick of the
   first jump is intro tick 1); `gameoverClearTime` is 72 ticks; `clearTime` is 180 ticks (strict
   `>`, first spawn check on the 181st running tick); night window is 721 ticks.
3. `mulberry32` seeded per world; sim stream and cosmetic stream are independent. Snapshot hashes
   use canonical serialization (stable key order + fixed number formatting). Rounding uses
   `js_round(x) = floor(x + 0.5)` to match JS `Math.round` (not Python's banker's `round()`).
4. Two-run test: step two worlds with the same seed and inputs for N ticks, assert equal snapshot
   hashes each tick, and equal frame hashes once the renderer exists. CI runs it.
5. Sim boundary is enforced mechanically: an import-lint test asserting `dino_runner.sim` only
   imports allowed stdlib modules, and sim tests run without initializing SDL.

## 4. RL environment design (pixel-first)

### Env interface (in-process)

- `DinoEnv` (Gymnasium-style) wraps one `World` + the software renderer directly in Python — no
  bridge, no sockets/IPC. Spaces, reset/step, reward, TimeLimit and start-state options are all in
  `src/dino_runner/rl/env.py`.
- `reset(seed, options)` → obs; `step(action)` → `{obs, events, done, info}` computed by the env
  wrapper from raw sim facts (`score`, `distance`, `obstaclesCleared`, `crashed`, obstacle mix,
  `night`); the sim itself never computes reward. Seeds are uint32; invalid actions raise; stepping
  after `done` raises; one `actionRepeat` per env instance.
- Vectorised training uses N independent `DinoEnv` instances stepped in-process (optionally split
  across worker processes with `multiprocessing` if throughput demands); each env is seeded
  independently.

### Observation (pixels only)

- **Frame:** headless grayscale render of the sim snapshot, downscaled to **160×40** (4:1 aspect,
  matching 600×150; ~T-Rex 12×12 px, bird heights y = 100/75/50 still distinct). 128×32 is the
  alternate; decided in M3. No square squash.
- **Stack:** last **4 frames** → `uint8 [4, 40, 160]` (`0..255`; PPO scales to `[0, 1]`). Stacking
  supplies motion cues (jump/fall velocity, approaching obstacles, bird height), so the CNN does not
  need speed/velocity inputs. No game-state features are given to the learner.
- **Renderer:** pure-NumPy rasterizer drawing the same `scene.py` ops/sprites as the pygame canvas;
  palette-indexed 600×150 logical buffer, day/night inversion, nearest/area downscale; cosmetic
  visuals (clouds, moon, stars) are deterministic functions of snapshot/tick so frame hashes are
  stable. No SDL/pygame in the training loop; integer pixel-art blits only (no anti-aliased text —
  digits are sprites).

### Actions

- **Discrete (3):** `0 = noop`, `1 = jump (hold)`, `2 = duck (hold)`.
- The wrapper maps each decision to a held `InputState` for `actionRepeat` sim ticks; transitions
  follow PARITY §9.2 edge rules (releases before presses). Holding `jump` across decisions gives
  variable jump height; `duck` in the air triggers the faithful fast-drop.
- Default `K = 4`, tune 3–4 in M3/M4. Note `reachedMinHeight` is not reached until tick 4 of a
  jump, so releases before tick 4 are ignored (full jump) and K ≥ 3 makes short-hop timing coarse —
  check the scripted baseline sensitivity before locking K.

### Episode semantics

| Signal | Definition |
|---|---|
| `reset(seed, options)` | env reset starts in `running` after a deterministic, **zero-reward pre-roll** (auto first jump + 24-tick intro + optional idle/start state); no `waiting` dead time and no free-reward loop. The faithful `waiting → intro → running` path stays in the sim for the playable game and golden tests. |
| `step(action)` | apply held input for `actionRepeat` ticks, return obs + events + info |
| termination | `crashed === true` |
| truncation | `TimeLimit` (60–120 s sim time or max decisions). 30 s is too short: speed 7.8 / score ≈310 — no pterodactyls before 41.7 s, no night before ≈60 s. PPO bootstraps values on truncation. |
| reward (training, Python env) | start: `+1` per surviving decision step **after pre-roll**, `-1` on crash; pre-roll/`waiting` steps never pay reward. Alternatives: `+Δscore`, obstacle-clear bonus. Always configurable, config hash logged |
| metrics (eval) | raw sim facts only: game `score`, `distance`, survival ticks, obstacles cleared, crash obstacle type, feature coverage (obstacle mix, night ticks, fast-drops) — **never shaped reward** |

### Start states, curriculum, and procedural generation

- **Start-state options (env-only, not sim rules):** `reset` options may pre-roll to / construct a
  documented start state — starting speed or running ticks, starting distance/score band, and
  whether the episode starts inside an inverted night window (with phase). Invariants (empty
  obstacle history, consistent score/distance/speed, deterministic RNG state) are unit-tested; the
  default eval is the clean start unless a test cell says otherwise.
- **Curriculum:** from a clean start the feature timescales span minutes (large-cactus groups
  ≈16.7 s, pterodactyls ≥41.7 s, first night ≈60 s). Train with a curriculum over start speed /
  horizon, or start-state randomisation, so birds, duck/fast-drop, and night are actually visited;
  log feature coverage per episode so "never saw birds/night" is visible.
- **Procedural generation as a feature:** the spawner is the environment's difficulty curve. Log
  obstacle-type mix and minimum on-screen separations per seed so "agent got lucky with easy
  spawns" is visible. (Stored obstacle `gap` is a spawn-trigger threshold, not on-screen spacing;
  use actual separation for analysis/baselines.)

### Day/night as a vision domain-shift test

- Inversion flips the palette globally — a natural domain-shift check. Train with day/night
  start-state randomisation vs without, evaluate on a fixed grid of seeds × day/night start states
  at horizons (or start states) that actually include night. Since night starts ≈60 s into a clean
  run, use the start-state option for night evaluation rather than only long clean-start episodes.

### Baselines and evaluation protocol

1. **Random policy** — floor.
2. **Scripted heuristic** — reads sim state directly (not a learner): jump when lead-obstacle `dx`
   or time-to-contact crosses a threshold derived from speed; duck for high birds. Evaluate on
   episodes/start states that include birds and night so the duck/fast-drop path is exercised.
   Validates the env is solvable and gives a non-learning reference.
3. **PPO (pixels, CNN)** — must clearly beat random and approach/beat the scripted policy on
   held-out eval seeds at the chosen horizon. Train **≥ 3 seeds (ideally 5)** per configuration and
   report mean + spread across runs; single-run PPO comparisons are not evidence.
4. Fixed eval seed set (e.g. 32 seeds), never used for training. Report mean + median + spread;
   evaluate deterministic (argmax) and stochastic policies separately.
5. Evaluation horizons long enough to cover the feature set (e.g. 60 s and 120 s, plus survival
   tick / crash-type distributions), with truncation handled by value bootstrap in PPO.
6. Log: reward, score, distance, survival ticks, episode length, obstacles cleared, feature
   coverage, entropy, KL, clip fraction, value loss; save config + sim version + git hash with every
   run.
7. Checkpoints and raw runs live in gitignored dirs; only configs and summary plots committed.
8. **Optional stretch (not v1):** vector-observation PPO / pixel-vs-vector comparison at matched
   env-step and wall-clock budgets.

## 5. Milestones

| # | Deliverable | Exit criteria |
|---|---|---|
| **M0** | Docs + Python skeleton: `docs/README.md`, `docs/PLAN.md`, `docs/PARITY.md`, `docs/SMALL_GAME.md`, `pyproject.toml`, `.gitignore`, packages | git repo initialised; docs committed; deps/venv install; `pytest` runs (placeholder); constants cross-checked against reference |
| **M1** | `src/dino_runner/sim/` core (config, rng, trex, obstacles, world, snapshot) + `tests/` | CI runs determinism two-run test; unit tests pass (`js_round` negative halves, jump tick-4 min height, strict AABB edges, spawner invariants/draw counts, tick order, score/speed anchors, 24-tick intro, 181st-tick spawn, 721-tick night, restart RNG/history); sim import-lint passes |
| **M2** | Playable pygame game: `render/art.py`, `scene.py`, `canvas.py`, `app/loop.py`, `input.py`, own pixel art, HUD, high score file, restart, day/night | plays at 60 Hz; manual side-by-side checklist (PARITY §12.5) passes with documented deviations only; no `pygame`/`numpy`/I/O imports in sim; golden frame traces |
| **M3** | Pixel env: NumPy software rasterizer frame stack + `rl/env.py` `DinoEnv` + random/scripted baselines | scripted baseline clears obstacles reliably incl. high-bird/fast-drop and night-start episodes; env reset/step/done verified; pre-roll deterministic & zero-reward; start-state options invariant-tested; frame determinism; throughput measured |
| **M4** | `rl/ppo.py`: PyTorch PPO + small CNN, vectorised in-process envs | beats random decisively and matches/beats scripted on held-out seeds at 60–120 s horizons (≥ 3 training seeds, matched budgets); learning curves + eval table; config + git hash logged |
| **M5** | Portfolio wrap | day/night robustness table, playable demo + agent GIF/video, README numbers, PARITY results, transfer notes; reproducible training command. Optional stretch only after: `pygbag` web export, vector-obs comparison, statistical parity harness |

## 6. Risks, decisions, open questions

**Decided**

- **Python-only stack**: Python 3.11+, `pygame-ce` for the playable window, NumPy for sprites /
  headless frames / obs, PyTorch for PPO, pytest for tests. No TypeScript/Node/browser layer and no
  IPC bridge — sim, env, and training share one process.
- **Pixel-first single track**: the learner gets rendered frame stacks + 3 controls only; no
  hand-crafted vector observation required (optional stretch later).
- `src/` is the Python source root with package `dino_runner` (`sim/`, `render/`, `app/`, `rl/`);
  docs live in `docs/`; tests in `tests/`.
- Fixed 60 Hz sim; seeded RNG; separate sim/cosmetic streams; canonical snapshot hashes; rounding
  via `js_round(x) = floor(x + 0.5)` to match JS `Math.round`.
- **T-Rex fixed at x = 50** in the clone; reference's frame-rate-dependent intro slide quirk and
  other differences are documented in PARITY §11.
- **Input contract**: held-input state with per-tick edges, releases before presses, level-triggered
  ground duck (PARITY §9.2).
- **Restart**: sim call in `crashed`; clears `obstacleHistory`; continues world RNG stream; skips
  intro (PARITY §9.3).
- **Env reset pre-roll**: starts in `running` with zero reward; start-state/curriculum options stay
  env-only and are invariant-tested.
- **Pixel renderer**: pure-NumPy rasterizer sharing `scene.py` draw ops + `art.py` sprites with the
  pygame canvas; deterministic cosmetic state; 4-frame grayscale stack (160×40 default, 128×32
  alternate); pixel-art integer blits, no anti-aliased text in frames.
- Reward composition in the env wrapper; sim emits raw facts/events; evaluation reports raw metrics.
- Desktop demo via `python -m dino_runner` + recorded GIF/video; browser/pygbag export is an
  optional stretch, not a v1 requirement.

**Open (decide at the milestone)**

- Pixel constants in M3: 160×40 vs 128×32, frame stack 4 vs 3.
- Action repeat `K` (default 4; sweep 3–4, check jump-cut timing vs scripted baseline) and default
  reward (+1/step −1 crash vs `+Δscore`) in M4.
- Default `TimeLimit` (60 s vs 120 s vs curriculum/start-speed randomisation) and amount of
  start-state randomisation for training.
- Parallel env strategy (in-process vector loop vs `multiprocessing` workers) given measured
  throughput; CNN width/depth and PPO hyperparameters.
- Whether to attempt `pygbag` web export for the demo in M5.

**Risks**

- *Pixel RL sample cost* → small frames, action repeat, frame stack, vectorised in-process envs;
  validate the env with the scripted baseline first so failures are clearly env vs algorithm
  issues; GPU if available.
- *Python sim/frame rendering throughput* → measure decisions/sec & renders/sec in M3; render only
  the final frame per decision; NumPy integer blits + cached sprites; step N envs in-process and
  split across processes if needed; the game is tiny so this should not bottleneck vs PPO.
- *Time-horizon blind spot* → defaults/curriculum cover pterodactyls, large groups, and night;
  log feature coverage per episode so gaps are visible.
- *Free reward / waiting exploit* → env starts in `running`; pre-roll and `waiting` steps pay zero.
- *Renderer drift or non-deterministic frames* → shared `scene.py` + sprites, pure-NumPy training
  renderer, integer blits only, deterministic cosmetic state, golden frame hashes.
- *Python rounding mismatch* → single `js_round` helper with negative-half unit tests.
- *Drift from reference* → PARITY.md is the single source for constants; config test asserts them.
- *Sim boundary erosion* → import-lint test + sim tests without SDL + deterministic two-run test in CI.
- *Reward/score mismatch* → evaluation reports raw game metrics, never shaping.
- *Scope creep toward Chromium features or extra RL tracks* → anything in "Out of scope" stays out
  until M5 exits.
