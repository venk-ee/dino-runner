# Dino Runner

A from-scratch reimplementation of the Chromium offline runner (the "Chrome Dino" game) as a
**deterministic Python game** and a **pixel-only RL testbed** — the agent sees rendered frames and
three controls, learns from the screen, and is never fed speed, velocity, or obstacle features.

Two things we loved about the original and want to keep:
1. **Procedural obstacle generation** — types, group sizes, heights, speeds, and gaps come from
   explicit rules that scale with game speed.
2. **The day/night cycle** — triggered by score milestones, with a timed inversion window, moon
   phases, and stars.

We turn both into engineering features: seeded reproducible episodes for RL, and day/night as a
vision domain-shift test.

> **Status:** M0 — documentation only. No sim, renderer, or RL code yet. See
> [SMALL_GAME.md](SMALL_GAME.md) for the build plan and [PLAN.md](PLAN.md) for the roadmap.

## Why this project

- Small enough to finish, deep enough to matter: fixed-timestep physics, AABB collisions, a spawn
  system, a timed visual state machine, and a real game state machine.
- A clean RL lab: **pixels in, controls out** — stack four small grayscale frames, pick one of
  three actions every few ticks, train a small CNN with PPO. No hand-engineered observations.
- One language end to end: pure-Python sim, pygame window, NumPy headless frames, PyTorch PPO,
  all in one process.
- A strong portfolio story: *build the small game, prove behavioural parity with an open-source
  reference, then train an agent from the screen.*
- Transfer target: the same patterns (pure sim / env boundary / determinism / eval protocol) feed
  directly back into `steel-money-derby`.

## Legal & attribution

- **Reference:** Chromium `components/neterror/resources/dino_game/` (BSD-style license), read on
  2026-12-17 at `chromium/src` `main` revision `64c26b8b5bf163a6aa23afab985dd47a88ec3dee`.
- This repo is an **independent reimplementation**, not a fork: we copy no source files and no
  sprite/sound assets. We reproduce the mechanics from the reference and write our own code and art.
- We do not use Google/Chrome branding, logos, or names, and we do not imply affiliation.
- If any reference material is ever quoted at length, its BSD notice must be retained.

## Stack

| Layer | Choice | Why |
|---|---|---|
| Sim | pure-stdlib Python (`src/dino_runner/sim/`) | deterministic, no SDL/NumPy/random/time imports, fast to test |
| Playable game | `pygame-ce` window, 600×150 logical, 60 Hz | small, direct, original pixel art defined in code |
| Headless frames | NumPy software rasterizer sharing `scene.py` ops + sprites | deterministic frames for RL without SDL; same visuals as the window |
| RL env | in-process Gymnasium-style `DinoEnv` | no IPC/bridge; obs, actions, reward, TimeLimit all in Python |
| Training | PyTorch PPO + small CNN | vectorised in-process envs, evaluation, plotting |
| Tests | pytest | constants, mechanics, golden traces/frames, determinism, env invariants |

## Planned layout

```
dino-runner/
├─ docs/
│  ├─ README.md          you are here
│  ├─ PLAN.md            roadmap, architecture, RL design, milestones
│  ├─ PARITY.md          exact reference behaviour + parity test plan
│  └─ SMALL_GAME.md      step-by-step build plan: small game + pixel-only RL
├─ src/
│  └─ dino_runner/
│     ├─ sim/            pure deterministic world (config, rng, trex, obstacles, world, snapshot)
│     ├─ render/         art.py (sprites), scene.py (draw ops), canvas.py (pygame), software.py (NumPy frames)
│     ├─ app/            fixed-step 60 Hz loop, keyboard/pointer input, `python -m dino_runner`
│     └─ rl/             DinoEnv (pixel obs, 3 actions, reward, TimeLimit), baselines, PPO CNN
├─ tests/                pytest: constants, mechanics, golden traces/frames, determinism, env
└─ pyproject.toml        deps: pygame-ce, numpy, torch, pytest (+ gymnasium)
```

## Milestones at a glance

| # | Milestone | Outcome |
|---|---|---|
| M0 | Docs + skeleton | docs (this), `pyproject.toml`, `.gitignore`, repo committed, pytest runs |
| M1 | Sim core | deterministic pure-Python headless world + unit tests + CI |
| M2 | Playable game | pygame window, own art, day/night, HUD, restart, high score |
| M3 | Pixel env | headless NumPy frame renderer, `DinoEnv`, random + scripted baselines |
| M4 | PPO (pixels) | PyTorch CNN PPO beats baselines on held-out seeds |
| M5 | Portfolio wrap | day/night robustness table, demo + agent GIF/video, write-up, transfer notes |

## Read next

- [SMALL_GAME.md](SMALL_GAME.md) — the execution plan: what to build, in what order, and how it exits.
- [PLAN.md](PLAN.md) — architecture, sim contract, RL env design, milestones, risks.
- [PARITY.md](PARITY.md) — the reference rules, every constant, and how we prove parity.
