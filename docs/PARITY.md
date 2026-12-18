# PARITY — Reference Behaviour & Test Plan

Behavioural reference for the clone. Everything here was read from Chromium
`components/neterror/resources/dino_game/` (BSD-style license) on **2026-12-17**, at
`chromium/src` `main` revision `64c26b8b5bf163a6aa23afab985dd47a88ec3dee`.

We reimplement these rules in our own code with original art. "Parity" means:

- **Mechanics parity (target: exact):** constants, state machine, jump physics, collisions, spawner,
  speed/score, night timing.
- **Distribution parity (target: exact rules, seeded stream):** obstacle types/sizes/gaps/heights,
  night trigger. Exact random *sequences* cannot match Chrome (it uses unseeded `Math.random`), and
  do not need to.
- **Visual parity (target: recognisable, documented differences):** own sprites; same layout,
  palette logic, inversion effect, moon/stars.

---

## 1. Canvas, clock, coordinates

| Item | Reference value |
|---|---|
| Logical canvas | 600 × 150 (`DEFAULT_DIMENSIONS`) |
| Frame rate constant | `FPS = 60`, `msPerFrame = 1000/60 ≈ 16.667 ms` |
| Units | pixels, origin top-left, **y increases downward** |
| Ground line | horizon line drawn at y = 127 (12 px tall); T-Rex ground contact at y = 93 |
| Clone timestep | fixed `dt = 1000/60 ms` per tick, 60 ticks = 1 s (no variable `rAF` deltas) |

Reference `deltaTime` is real `rAF` time; all timings below are written per-frame at 60 Hz. The
clone's fixed tick reproduces the 60 fps behaviour exactly.

## 2. Configuration constants (normal desktop mode)

Source: `offline.ts` (`defaultBaseConfig`, `normalModeConfig`), `offline_sprite_definitions.ts`,
`trex.ts`, `obstacle.ts`, `night_mode.ts`, `cloud.ts`, `distance_meter.ts`.

| Constant | Value | Notes |
|---|---|---|
| `speed` (start) | 6 | px per 60 Hz frame |
| `acceleration` | 0.001 | added per frame while alive; until `maxSpeed` |
| `maxSpeed` | 13 | 7000 frames (≈116.7 s) to reach from 6 |
| `clearTime` | 3000 ms | no obstacles until `runningTime > clearTime` |
| `bottomPad` | 10 | T-Rex ground Y = 150 − 47 − 10 = 93 |
| `maxObstacleLength` | 3 | max group size |
| `maxObstacleDuplication` | 2 | max consecutive same type in history |
| `gapCoefficient` | 0.6 | |
| `maxGapCoefficient` | 1.5 | |
| `invertDistance` | 700 | night trigger every 700 score |
| `invertFadeDuration` | 12000 ms | inverted window duration |
| `cloudFrequency` | 0.5 | visual only |
| `maxClouds` | 6 | visual only |
| `bgCloudSpeed` | 0.2 | visual only |
| `gameoverClearTime` | 1200 ms | jump key restarts after this delay (Enter restarts immediately) |

**Slow/a11y mode (out of scope, listed for reference):** `speed 4.2`, `acceleration 0.0005`,
`maxSpeed 9`, `gapCoefficient 0.3`, `invertDistance 350`; when `hasSlowdown`, gap coefficient is
doubled. Audio cues also double every obstacle gap (`gap *= 2`). Mobile widths `< 600` scale speed by
`width/600 * 1.2` capped at normal speed.

## 3. T-Rex

### 3.1 Geometry & config

| Field | Value |
|---|---|
| `startXPos` | 50 | Target of the intro slide; reference stops short of it (see §3.3, §11.3). Clone keeps T-Rex fixed at x = 50. |
| `width` × `height` (running) | 44 × 47 |
| `widthDuck` × `heightDuck` | 59 × 25 |
| `groundYPos` | 93 (`150 − 47 − 10`) |
| `gravity` | 0.6 px/frame² |
| `initialJumpVelocity` | −10 px/frame (normal mode; base config 12 is overridden) |
| jump start velocity | `initialJumpVelocity − speed / 10` (e.g. −10.6 at speed 6) |
| `minJumpHeight` | 30 → threshold `groundYPos − 30 = 63` |
| `maxJumpHeight` | 30 (compared against raw `yPos < 30` in `updateJump`) |
| `dropVelocity` | −5 (clamp applied by `endJump`) |
| `speedDropCoefficient` | 3 |
| `introDuration` | 1500 ms (slide-in step; CSS container animation is 0.4 s) |
| `flashOn` / `flashOff` | 100 / 175 ms |
| blink interval | random 1..7000 ms while waiting |

### 3.2 Collision boxes (local coords, x right, y down)

Running (`collisionBoxes.running`):

```
(22, 0, 17, 16)
(1, 18, 30, 9)
(10, 35, 14, 8)
(1, 24, 29, 5)
(5, 30, 21, 4)
(9, 34, 15, 4)
```

Ducking (`collisionBoxes.ducking`): `(1, 18, 55, 25)`.

### 3.3 Jump / duck / drop mechanics (per frame, `framesElapsed = deltaTime / (1000/60)` = 1 in clone)

```
startJump(speed):                    # on jump keydown; caller checks !jumping && !ducking
    jumpVelocity = -10 - speed / 10
    jumping = true; reachedMinHeight = false; speedDrop = false

endJump():                           # on jump keyup (and called from updateJump)
    if reachedMinHeight and jumpVelocity < -5:
        jumpVelocity = -5

updateJump():                        # each frame while jumping
    if speedDrop:
        y += round(jumpVelocity * 3 * framesElapsed)
    else:
        y += round(jumpVelocity * framesElapsed)
    jumpVelocity += 0.6 * framesElapsed
    if y < 63 or speedDrop:
        reachedMinHeight = true
    if y < 30 or speedDrop:          # literal reference check (raw y, not ground-relative)
        endJump()
    if y > 93:
        reset()                      # y = 93, jumping = false, jumpCount++

setSpeedDrop():                      # duck keydown while airborne
    speedDrop = true; jumpVelocity = 1
```

- Jump is **variable height**: releasing the key calls `endJump()`, which only clamps downward once
  the minimum height (30 px) has been reached; holding keeps rising up to the `y < 30` check.
  At speed 6, `y < 63` first becomes true at the end of tick 4 of a jump (y: 82, 72, 63, 54, …), so a
  release that lands before tick 4 completes is ignored and the full jump continues. A full-hold
  jump lasts 35 ticks and peaks at y = 2 (91 px above ground); the earliest useful cut (released at
  the start of tick 5, i.e. after 4 held ticks) still peaks at y = 31 (62 px above ground) because
  the clamp to −5 leaves upward velocity. Action-repeat granularity therefore matters (PLAN §4).
- Duck on ground toggles `ducking` (hitbox becomes the ducking box). Duck in air triggers
  `setSpeedDrop()`. `setDuck(true)` only acts when not already ducking; `setDuck(false)` clears
  ducking. Duck input is ignored before the first jump starts play (`!playing`).
- **Held duck through landing (reference quirk):** `Trex.update` contains
  `if (speedDrop && yPos === groundYPos) { speedDrop = false; setDuck(true); }`, but a normal landing
  in `updateJump` calls `reset()` first, which clears both `speedDrop` and `ducking`. The check
  therefore only fires when the fall lands exactly on y = 93, and the next frame's `reset()` clears
  that duck again. In Chrome, a duck held through a landing works because OS key-repeat sends fresh
  duck keydown events after touchdown. The clone models held input directly (see §9.2): while
  grounded, `duckHeld` true ⇒ ducking (enabled on landing if still held, cleared on release).
- **First jump and intro:** `jumpCount` increments on landing. On the frame where `jumpCount`
  becomes 1, `playIntro()` runs (condition `jumpCount === 1 && !playingIntro`): `activated = true`,
  `playingIntro = true`, a CSS container width animation `intro .4s` starts, the horizon updates
  with `deltaTime = 0` (frozen), and on animation end `startGame()` sets `runningTime = 0` and clears
  `playingIntro`. Before `activated` is true (the whole first jump), the reference forces
  `deltaTime = 0` for horizon/distance updates, so distance and obstacles are frozen during the first
  jump — but `speed` still increments by `acceleration` per frame (it is not gated by `deltaTime`)
  and `runningTime` accumulates. During the intro branch itself distance, speed, and score advance
  normally while obstacles/horizon stay frozen; score is already non-zero when running begins
  (≈4 at 60 Hz for a full first jump; pin the exact value in a golden trace).
- **T-Rex x position (reference vs clone):** `xPos` starts at 0, so the first jump happens at x = 0.
  During the 0.4 s intro, `Trex.update` slides right by `round((50 / 1500) * deltaTime)` using real
  frame time — ≈1 px/frame at 60 Hz — so it stops at x ≈ 24–25 when `startGame()` clears
  `playingIntro` (the slide is frame-rate dependent). Nothing snaps it to `startXPos = 50`; the
  reached position is saved as `xInitialPos`, reused by `reset()` after every jump and on restart,
  and used for collisions. The clone does **not** copy this quirk: it keeps `trex.x = 50` in every
  state (documented deviation, §11.3). That gives the 60 Hz reference about 26 px (≈4 ticks at
  speed 6) more reaction room than the clone; `dx`-based logic must use the clone's own x = 50.
- **Clone intro timing:** the 0.4 s intro is exactly **24 ticks** of frozen horizon; the landing tick
  of the first jump is intro tick 1. At the end of intro tick 24 `runningTime` resets to 0 and the
  mode becomes `running`; the next tick runs normally (§9.2).

## 4. Speed, distance, score

Per frame (only while `!crashed` and collision-free):

```
distanceRan += currentSpeed * deltaTime / msPerFrame     # = currentSpeed at 60 Hz
if currentSpeed < 13: currentSpeed += 0.001
score = round(ceil(distanceRan) * 0.025)                 # getActualDistance(ceil(distanceRan))
```

- Score is displayed from `Math.round(Math.ceil(distanceRan) * 0.025)` — the same value as
  `distanceMeter.getActualDistance(Math.ceil(distanceRan))`, which also drives the night trigger
  (§7). Every 100 score (`ACHIEVEMENT_DISTANCE`) triggers the score-flash animation (visual only).
- High score: reference saves through Chrome's `errorPageController`; clone keeps the same number
  in a small local save file owned by the shell (outside the sim).
- Distance/speed accumulate during the 0.4 s intro (see §3.3); speed also creeps during the first
  jump while distance stays frozen. On the crash frame neither distance, speed, nor score advances.
- **Timing anchors (60 Hz, clean start from distance 0 / speed 6):** speed reaches 7 after 1000
  running ticks (≈16.7 s; large-cactus groups allowed from the following tick), 8.5 after 2500 ticks
  (≈41.7 s; first tick a pterodactyl may spawn), and 13 after 7000 ticks (≈116.7 s). After 1800 ticks
  (30 s) speed is 7.8 and score ≈310. Score first reaches 700 (first night trigger) after 3590
  running ticks (≈59.8 s) and 1400 after 6165 ticks (≈102.8 s).

## 5. Obstacles

### 5.1 Types (active pool = first three; `collectable` is alt-mode only)

| Field | `cactusSmall` | `cactusLarge` | `pterodactyl` |
|---|---|---|---|
| `width` × `height` | 17 × 35 | 25 × 50 | 46 × 40 |
| `yPos` (desktop) | 105 | 90 | `[100, 75, 50]` random |
| `yPosMobile` | — | — | `[100, 50]` (out of scope) |
| `multipleSpeed` | 4 | 7 | 999 (never groups) |
| `minSpeed` | 0 | 0 | 8.5 |
| `minGap` | 120 | 120 | 150 |
| `speedOffset` | — | — | ±0.8, random sign (50/50) |
| Animation | — | — | 2 frames, `frameRate = 1000/6 ms` |

Collision boxes:

| Type | Boxes `(x, y, w, h)` |
|---|---|
| `cactusSmall` | `(0,7,5,27)`, `(4,0,6,34)`, `(10,4,7,14)` |
| `cactusLarge` | `(0,12,7,38)`, `(8,0,7,49)`, `(13,10,10,38)` |
| `pterodactyl` | `(15,15,16,5)`, `(18,21,24,6)`, `(2,14,4,3)`, `(6,10,4,7)`, `(10,8,6,9)` |

### 5.2 Construction rules (order matters for RNG)

```
size = randInt(1, 3)                                    # always drawn, even for birds
x = canvasWidth + type.width                            # spawn just off-screen right (xOffset = width)
if size > 1 and speed < type.multipleSpeed: size = 1    # cactus groups only when fast enough
width = type.width * size
if type.yPos is array: y = type.yPos[randInt(0, len-1)] # bird height
if speedOffset config: offset = +0.8 or -0.8 (random sign)
if size > 1:                                            # stretch 3 collision boxes across group
    box[1].width = width - box[0].width - box[2].width
    box[2].x     = width - box[2].width
minGap = round(width * speed + type.minGap * gapCoefficient)
maxGap = round(minGap * maxGapCoefficient)              # 1.5
gap    = randInt(minGap, maxGap)
```

- Grouping gates: small cactus groups at speed ≥ 4; large cactus at ≥ 7; pterodactyl never groups.
- Pterodactyls only appear at speed ≥ 8.5.
- With `gapCoefficient = 0.6`, `minGap = round(width * speed + minGapBase * 0.6)`.
- `gap` stored on an obstacle is the **spawn-trigger gap for the next obstacle**, not the on-screen
  separation. Because the next obstacle is created off-screen at `x = 600 + newWidth`, its left-edge
  separation from the previous obstacle at spawn is `gap + ε + newWidth` (0 ≤ ε < speed from discrete
  movement) and then evolves with any `speedOffset` difference. Scripted-baseline heuristics and
  curriculum/gap logging should use actual on-screen separation, not the stored `gap` (PLAN §4).

### 5.3 Spawner (`Horizon.addNewObstacle` / `updateObstacles`)

- Active type pool: indices 0..2 = `cactusSmall`, `cactusLarge`, `pterodactyl`.
- Pick `index = randInt(0, 2)`. **Reject and re-roll recursively** (drawing again) if:
  - `duplicateObstacleCheck(type)` is true — history holds the last 2 spawned types
    (newest first); reject when the type would be the 3rd consecutive of the same type
    (max duplication = 2), or
  - `speed < type.minSpeed`.
- On accept: construct obstacle (draws per §5.2), then `history.unshift(type); history.length = 2`.
- Obstacle updates run each frame only while `runningTime > clearTime` (strict; first possible check
  is the 181st running tick after intro end) **and** not during the intro. Within one frame's
  `horizon.update`: existing obstacles move and off-screen ones are removed **first**, then the spawn
  rule runs:
  - No obstacles → spawn one.
  - Otherwise let `last` be the newest obstacle: spawn when
    `!last.followingObstacleCreated && last.isVisible() && last.xPos + last.width + last.gap < 600`,
    then mark `last.followingObstacleCreated = true`.
  - A newly spawned obstacle does not move (or get collision-checked) until the next tick.
- Movement per frame: `x -= floor((speed + speedOffset) * 60 / 1000 * deltaTime)` → at 60 Hz
  `x -= floor(speed + speedOffset)`.
- Remove when `x + width <= 0` (`isVisible()` false).
- Obstacles are frozen while `runningTime <= clearTime` (and during intro). Reference
  `obstacleHistory` (last 2 spawned types) persists across restart (the clone clears it; §9.3, §11.9).

## 6. Collision detection

Only the **first (oldest) obstacle** is tested each frame (`horizon.obstacles[0]`), and only when
`hasObstacles` is true.

```
tRexBox     = (x+1, y+1, 44-2, 47-2)                      # 1 px inset; always running w/h
obstacleBox = (x+1, y+1, type.width*size-2, type.height-2)
if AABB(tRexBox, obstacleBox):                            # broad phase
    for each trBox in (ducking ? duckBoxes : runningBoxes):
        adjT = (tRexBox.x + trBox.x, tRexBox.y + trBox.y, trBox.w, trBox.h)
        for each obBox in obstacle.collisionBoxes:
            adjO = (obstacleBox.x + obBox.x, obstacleBox.y + obBox.y, obBox.w, obBox.h)
            if AABB(adjT, adjO): collision
```

- AABB overlap uses **strict** inequalities (`t.x < o.x + o.w && t.x + t.w > o.x`, and likewise for
  y; `boxCompare` in `offline.ts`). Boxes that merely touch on an edge do **not** collide — edge-case
  tests must expect no collision at exact touching coordinates.
- Timing: the check runs once per tick, after obstacles have moved (§9.1), using post-move obstacle
  positions and the T-Rex's post-`updateJump` position. On the collision tick the game crashes and
  distance/speed/score do not advance.
- Quirk to mirror: the broad-phase box always uses the running size (44×47) even when ducking,
  while the detailed duck box is 55×25.

## 7. Day/night cycle

State: `inverted: boolean`, `invertTimer: number`, `invertTrigger: boolean`.

Per frame, after the distance/score update (inside the playing branch; not skipped on the crash
frame, which still runs this block before the loop stops):

```
if invertTimer > 12000:                       # strict >
    invertTimer = 0; invertTrigger = false; inverted = false
else if invertTimer > 0:
    invertTimer += deltaTime                  # invertTrigger keeps its value
else:
    actualDistance = getActualDistance(ceil(distanceRan))
    if actualDistance > 0:
        invertTrigger = (actualDistance % invertDistance) == 0   # assigned every frame
        if invertTrigger and invertTimer == 0:
            invertTimer += deltaTime
            inverted = true                   # reference: invert(false) adds CSS class via invertTrigger
```

- Trigger score: every multiple of 700 (score computed as in §4:
  `getActualDistance(n) = round(n * 0.025)`). `invertTrigger` is **recomputed every frame while
  `invertTimer === 0`**, so it is false on frames whose score is not a multiple of 700; once the
  window starts it is untouched until window end, i.e. it stays true for the whole inverted window
  and is cleared with `invertTimer = 0`, `inverted = false`.
- Window length: **721 ticks** starting from `invertTimer = 0`. On trigger tick T the timer is set to
  `dt`; later ticks add `dt`; the strict `> 12000` test at the top of the block first fires at tick
  T + 721 (after tick T + 720 the timer is `721 * dt = 12016.7`, so tick T + 720 still increments
  and stays inverted; tick T + 721 clears before the rest of the tick). Snapshots after ticks
  T … T + 720 inclusive have `inverted = true` (12.0167 s); `inverted` is false after tick T + 721.
- The block is not guarded by collision or intro state; it runs whenever the game frame is playing.
- Screen inversion in reference is a CSS invert of the page; the **night sky art** (moon, stars) is
  drawn when `showNightMode = isDarkMode !== inverted` (XOR). With OS dark mode off, night art shows
  during the inverted window (and horizon night updates are passed `false` while `playingIntro`).
- Restart calls `invert(true)`: removes the CSS class and clears `invertTimer = 0`,
  `inverted = false` — it does **not** touch `invertTrigger`, which is overwritten with `false` on
  the first frame after restart because `invertTimer === 0` and `actualDistance <= 0`.
  `horizon.reset()` also resets night art phase/opacity via `nightMode.reset()`.

### Night visuals (reference values; visual parity, may be approximated)

| Item | Value |
|---|---|
| Moon phases | sprite offsets `[140, 120, 100, 60, 40, 20, 0]`, phase advances when activated & opacity 0 |
| Fade | `opacity += 0.035` per frame active (up to ≥1), `−0.035` when inactive; clamp at 0 |
| Moon | width 20 (phase 3: 2× wide), height 40, speed 0.25 px/frame, y = 30 |
| Stars | 2 stars, `STAR_SPEED = 0.3`, star size 9, y random 0..70, x random in two width segments |

## 8. Clouds & horizon (visual only)

- Horizon line: two copies of a 600 px strip scrolling left by `floor(speed * 60/1000 * dt)`.
- Clouds: `maxClouds 6`, spawn check when `600 − last.x > last.gap` and `Math.random() < 0.5`;
  cloud `gap = randInt(100, 400)`, `y = randInt(30, 71)` (note: reference calls it
  `MAX_SKY_LEVEL=30, MIN_SKY_LEVEL=71`), size 46×14, moves by
  `ceil((0.2 / 1000) * dt * speed)`; removed off-screen left. Horizon starts with one cloud.
- These must not affect sim state; clone uses a cosmetic RNG stream for them (see §10).

## 9. Game state machine, input, restart

States: `waiting → playing (first jump; world static until intro) → intro (24 ticks) → running →
crashed → (restart) running`.

| Event | Reference behaviour |
|---|---|
| Keys | jump: ArrowUp (38) / Space (32); duck: ArrowDown (40); restart: Enter (13); pointer/touch = jump |
| First input (jump keydown) | starts play loop and calls `startJump` if `!jumping && !ducking`; the first jump happens at x = 0 with world frozen; the 0.4 s intro begins on landing (§3.3). Duck input before play starts is ignored. |
| Jump keyup | `endJump()` (cuts jump after minimum height); while paused, resets and resumes |
| Duck keydown | while playing: on ground and not ducking → `setDuck(true)`; airborne → `setSpeedDrop()`. Browser key-repeat re-fires keydown while held (see §9.2 for the clone's held-input rule). |
| Duck keyup | `speedDrop = false; setDuck(false)` |
| Collision | `gameOver()`: stop loop, `crashed = true`, crash sprite, update high score, reset `time` |
| Restart (handled in keyup / click handlers) | Enter or left click restarts immediately; pointer/touch or jump key restarts once `getTimeStamp() - time >= gameoverClearTime` (1200 ms = 72 ticks since crash). Resets `runningTime = 0`, `crashed = false`, `paused = false`, `distanceRan = 0`, speed = 6, distance meter, `horizon.reset()` (obstacles + night art; **does not** clear `obstacleHistory` or clouds), `tRex.reset()` (`xPos = xInitialPos`, `jumpCount = 0`), `invert(true)`; `activated` stays true so **no intro freeze** on restart (the first post-restart landing calls `playIntro()`, which no-ops because `activated` is true). |
| Pause | `visibilitychange` / window blur pauses; focus/jump resumes (`setPlayStatus`, `paused`) — clone shell handles this outside sim |

### 9.1 Reference per-frame order (60 Hz; clone tick contract)

Input events (`keydown`/`keyup`) are delivered by the browser between frames and mutate state
immediately. The rAF frame then runs in this order:

1. `if tRex.jumping`: `tRex.updateJump(deltaTime)` — may land (`reset()`, `jumpCount++`).
2. `runningTime += deltaTime`; `hasObstacles = runningTime > clearTime` (strict).
3. If `jumpCount === 1 && !playingIntro`: `playIntro()` (`activated = true`, `playingIntro = true`;
   the CSS animation ends asynchronously between frames and calls `startGame()`, which sets
   `runningTime = 0` and clears `playingIntro`).
4. Horizon:
   - if `playingIntro`: `horizon.update(0, speed, hasObstacles, showNightMode = false)` — world
     frozen, night art off;
   - else if not crashed: `deltaTime = !activated ? 0 : deltaTime`, then
     `horizon.update(deltaTime, speed, hasObstacles, showNightMode)`.
   Inside `horizon.update`: cosmetic layers update; then if `hasObstacles`, existing obstacles move,
   off-screen ones are removed, **then** the spawn rule (§5.3) runs. A newly spawned obstacle does
   not move on its spawn tick.
5. Collision check against `obstacles[0]`, using post-move obstacle positions and the T-Rex's
   post-`updateJump` position.
6. If no collision: `distanceRan += speed * dt / msPerFrame` and speed increases by `acceleration`
   (capped at `maxSpeed`). If collision: `gameOver()` → `stop()` (playing = false, rAF cancelled),
   `crashed = true`, high score update, clock reset. Neither distance, speed, nor score advances on
   the crash tick.
7. `distanceMeter.update(dt, ceil(distanceRan))` — score display / achievement flash.
8. Night state block (§7) — still executes on the crash frame.
9. `tRex.update(dt)` — animation timer/frame and the `speedDrop → setDuck` landing check (§3.3); next
   frame is scheduled if still playing (or waiting blink).

The clone must preserve this ordering: obstacles move and are removed before the spawn rule;
collision uses post-move positions; the crash tick advances neither distance nor speed nor score;
the night block runs before the T-Rex landing check.

### 9.2 Clone input model and tick contract

The clone replaces DOM key events with a held-input state `{jumpHeld: boolean, duckHeld: boolean}`
passed to `world.step(input)`. Snapshots include the previous tick's input (`prevInput`) so edge
detection survives snapshot/restore. Edges are derived per tick against `prevInput`:

- `jumpPressed = jumpHeld && !prev.jumpHeld`, `jumpReleased = !jumpHeld && prev.jumpHeld`, and
  likewise for duck. **Releases are processed before presses** when both change at the same tick
  boundary (matches `keyup` then `keydown` delivered between two browser frames).
- `jumpPressed`: if `!jumping && !ducking` → `startJump(speed)`; otherwise ignored (a jump press
  while ducking does nothing). Release-before-press means a same-tick duck release + jump press
  starts a jump.
- `jumpReleased`: `endJump()` (only has an effect while jumping and after `reachedMinHeight`).
- `duckPressed`: if jumping → `setSpeedDrop()`; else if `!jumping && !ducking` (on ground) →
  `setDuck(true)`. While `mode === 'waiting'`, duck input is ignored.
- `duckReleased`: `speedDrop = false; setDuck(false)`.
- **Held duck on the ground is level-triggered in the clone:** while grounded, `duckHeld === true`
  keeps/sets `ducking` (a duck held through a landing becomes a duck on touchdown) and releasing
  clears it. This emulates Chrome's key-repeat behaviour; it is a deliberate input-model abstraction,
  not a literal port of the reference's quasi-unreachable `speedDrop` check (§3.3, §11.10).
- Waiting: the first tick with `jumpPressed` triggers the first jump and starts play. Each later
  tick follows the §9.1 order, with input edges applied at tick start before step 1.
- Clone intro: the landing tick of the first jump is intro tick 1; ticks 1–24 run with the horizon
  frozen (`update(0, …)`), while distance/speed/score advance normally per §9.1 step 6. At the end of
  intro tick 24, `runningTime` resets to 0 and `mode` becomes `running`; the next tick runs normally.
  The clone keeps `trex.x = 50` throughout (§3.3, §11.3).

### 9.3 Clone restart

Restart is a sim call `world.restart(via: 'enter' | 'jump')`, valid only in `crashed`. The shell
maps keyup/pointer events to it; `via: 'enter'` is allowed immediately, `via: 'jump'` only when
`tick - crashTick >= 72` (`gameoverClearTime`). The RL environment never calls restart (it uses
`reset`). Clone semantics:

- Re-enters `running` directly with no intro (`activated` stays true). Resets `runningTime`,
  distance/speed/score, obstacles, T-Rex state, night state, and `events`.
- Clears `obstacleHistory` to empty for a clean start (deviation from reference, §11.9).
- Continues the world RNG stream from its current state; it never reseeds. A seed is applied only by
  `world.reset(seed)` / env `reset`. Same seed + same input trace including restarts still yields
  identical snapshots.
- Restores `trex.x = 50` (clone invariant) and leaves cosmetic state to the renderer's separate
  stream.

## 10. Determinism & RNG policy for the clone

Reference uses `Math.random()` everywhere, so runs are not reproducible. Clone policy:

- One seeded PRNG (`mulberry32`) per world; its state is part of the snapshot.
- **Sim stream draws (in this order per spawn):** obstacle type index (drawn again for every rejected
  retry; inclusive `randInt(0, 2)`) → obstacle `size` (`randInt(1, 3)`, always drawn even for birds
  and even when the speed clamp reduces it to 1) → bird `y` (`randInt(0, 2)` into `[100, 75, 50]`,
  only for pterodactyl) → bird `speedOffset` sign (only for pterodactyl; reference uses
  `Math.random() > 0.5 ? +0.8 : -0.8`) → `gap` (`randInt(minGap, maxGap)`, inclusive). One accepted
  spawn therefore draws 3 values for cacti and 5 for a pterodactyl, plus one extra type draw per
  rejection; test the draw count.
- **Cosmetic stream (separate):** cloud gap/y, cloud spawn chance, star placement, blink delay.
  Visual draw ordering can never shift the sim sequence.
- Fixed 60 Hz ticks; all `deltaTime` expressions use `dt = 1000/60`. Tick equivalences: intro is 24
  ticks (landing tick is tick 1, §9.2); `gameoverClearTime` is 72 ticks; `clearTime` is 180 ticks
  with strict `>` (first spawn check on the 181st running tick); night window is **721 ticks**
  (§7); full-hold first jump is 35 ticks at speed 6 (§3.3).
- No wall-clock timers or `Math.random` in sim; no `Date.now`/`performance.now`. Snapshots include
  `prevInput` and the RNG state so restore is exact. Snapshot hashes use canonical serialization
  (stable key order + fixed number formatting) so hashes are stable across runs and refactors.
- Restart continues the world RNG stream (no reseed) and clears `obstacleHistory` (§9.3).
- Everything is deterministic float64 arithmetic (`+ − × ÷`, floor/ceil/round only; no
  transcendental functions). The reference is JS, so rounding must match JS semantics: `Math.round`
  rounds halves toward +∞ — implement it as `floor(x + 0.5)` (e.g. `js_round`), **not** Python's
  built-in `round()` (banker's rounding); `Math.ceil`/`Math.floor` map to `math.ceil`/`math.floor`.
  Test `js_round` on negative half-values (jump velocity rounding uses negatives).
- Sim modules import only Python stdlib (`math`, `dataclasses`, `typing`, …): no `pygame`, `numpy`,
  `random`, `time`, `datetime`, `os.urandom`, or I/O. The number of random draws, order of
  operations, and all comparisons follow the rules above.

## 11. Known deviations (documented, intentional)

1. Seeded PRNG + separate cosmetic stream (reference: unseeded `Math.random`, interleaved draws).
2. Fixed 60 Hz timestep (reference: variable `rAF` delta; frame-based constants make 60 Hz exact).
3. Intro and T-Rex x: fixed 24-tick frozen horizon (the first jump's landing tick is intro tick 1)
   with T-Rex held at x = 50 in every state. Reference starts at x = 0 (first jump at x = 0),
   slides ≈1 px/frame during the 0.4 s intro using real frame time (ends at x ≈ 24–25 at 60 Hz,
   frame-rate dependent, never reaching `startXPos = 50`), and saves that position as `xInitialPos`
   for resets and collisions. The clone's x = 50 is a deliberate deterministic simplification; it
   shifts collision/`dx` timing by ≈26 px (≈4 ticks at speed 6) relative to the 60 Hz reference and
   must be noted in the side-by-side comparison.
4. Own pixel art; no Chromium sprites/sounds. Palette/layout only approximated.
5. No mobile scaling, slow/a11y mode, audio cues (`gap *= 2`), arcade/alt mode, collectables.
6. High score in a local save file instead of Chrome error-page profile hooks.
7. `isDarkMode` (OS dark preference) defaults to off; optional clone flag, not part of sim unless set.
8. Moon/stars/clouds are visual approximations; their timing is cosmetic relative to sim.
9. Restart clears `obstacleHistory` and continues the seeded world RNG stream (reference retains the
   last two spawned types across restart and has no seeded stream; clouds are cosmetic and may be
   reset or kept by the renderer).
10. Input model: held-key state with per-tick edges, releases processed before presses, and
    level-triggered ground duck (keeps ducking while held / through a landing). Reference handles
    discrete keydown/keyup events and relies on OS key-repeat for duck-through-landing (§3.3, §9.2).

## 12. Parity verification plan

### 12.1 Table-driven constants test
Assert every constant in `src/dino_runner/sim/config.py` matches the tables above. Changing a
constant requires changing PARITY.md.

### 12.2 Rule unit tests (seeded / injected RNG)
- Jump (speed 6): full-hold trajectory vs formula — 35 ticks, apex y = 2; release before
  `reachedMinHeight` (e.g. at the start of tick 4, y = 63 is not `< 63`) is ignored → full jump;
  earliest useful cut is release at the start of tick 5 → 28 ticks, apex y = 31; later releases
  in between; `y < 30` clamp; `speedDrop` cancels jump and lands fast; landing increments
  `jumpCount` and resets `jumping`/`ducking`/`speedDrop` rules.
- Duck: hitbox switches; air duck → `setSpeedDrop()`; clone held-input rule: duck held through a
  landing → ducking on touchdown, release clears it; duck ignored while `waiting`; jump press while
  ducking is ignored; same-tick duck release + jump press starts a jump (releases before presses).
- Spawner invariants over many seeds/speeds:
  - no type below `minSpeed` (pterodactyl absent < 8.5);
  - no type 3× consecutively (max duplication 2);
  - group `size` ∈ 1..3; `size > 1` impossible when speed < `multipleSpeed`;
  - bird `y ∈ {100, 75, 50}`, `speedOffset ∈ {−0.8, +0.8}`;
  - `gap ∈ [minGap, maxGap]` with the exact formula; `width = type.width * size`;
  - spawn x = 600 + type.width; trigger condition (`!followingObstacleCreated && isVisible() &&
    x + width + gap < 600`);
  - order within a tick: existing obstacles move/remove before the spawn rule; a newly spawned
    obstacle does not move (or get collision-checked) on its spawn tick;
  - stored `gap` is the spawn-trigger gap, not the on-screen separation (§5.2);
  - sim-stream draw count per accepted spawn: 3 values for cacti, 5 for a pterodactyl, +1 per
    rejected type draw.
- Collision: box-level AABB cases — standing hit by small cactus, duck under bird at y=100, hit by
  bird at y=50, speedDrop hitbox, group-size stretched boxes, 1 px inset edges, and **strict**
  AABB edges (boxes touching exactly on an edge do not collide); collision uses post-move obstacle
  positions and post-`updateJump` T-Rex position.
- Score/speed: `score = round(ceil(distanceRan) * 0.025)`; speed ramp 6 → 13 after 7000 running
  ticks; distance advance per tick; achievement at multiples of 100; anchors §4 (1800 ticks →
  speed 7.8, score ≈310); crash tick advances neither distance, speed, nor score.
- Lifecycle: `waiting` ignores duck; first jump freezes distance/horizon but speed still creeps by
  `acceleration` per tick; intro is 24 frozen-horizon ticks (landing tick = intro tick 1) with
  distance/speed/score advancing and `runningTime` reset at the end; no obstacle spawn check until
  the 181st running tick (`runningTime > clearTime` strict); for a full first jump at speed 6 the
  first normal running tick has speed 6.058, distanceRan ≈145.09, score 4 (pin in golden); restart
  resets fields, clears `obstacleHistory`, continues the RNG stream, and skips the intro.
- Night: trigger exactly on the first frames where score equals 700 and 1400; `invertTrigger`
  recomputed every frame while `invertTimer === 0` (false on non-multiple frames, stays true through
  the window); `inverted` true for 721 ticks (trigger tick T through T + 720 inclusive), false from
  T + 721; night block still runs on the crash frame; restart clears timer/inverted and night art
  phase/opacity.

### 12.3 Golden traces
Fixed seed + scripted input sequences (e.g. jump at ticks `[10, 400, …]`, duck windows, an explicit
`restart({via})` call) produce a snapshot hash (canonical serialization, §10) every tick or every N
ticks. Store hashes in `tests/goldens/`. Any physics/spawner change fails CI until intentionally
re-goldened. Determinism test: run twice, compare every tick.

### 12.4 Statistical parity
Over e.g. 10,000 seeded spawns at fixed speeds: type frequencies within chi-square tolerance of
uniform over the pool allowed at that speed (two types below 8.5, three at ≥ 8.5) respecting the
max-duplication rejection; `size` uniform over 1..3 when speed ≥ `multipleSpeed` and always 1 below
it (raw size draw stays uniform 1..3 before the clamp); `gap` uniform on integers in
[minGap, maxGap] conditional on type/size/speed; bird heights uniform over the 3 values and
`speedOffset` signs ~50/50; sim-stream draw counts per spawn/rejection match §10. Night trigger
timing is deterministic given survival (score has no RNG input), so assert the exact trigger/clear
ticks directly (§12.2) rather than a distribution across seeds. These catch bias bugs (modulo bias,
wrong range bounds, off-by-one).

### 12.5 Manual side-by-side checklist (M3)
Play Chromium's offline page and our game side by side at 600×150: jump height/feel, short hop,
fast drop, duck under high birds, group spacing at low/high speed, pterodactyl heights, first-run
intro timing, T-Rex resting/slide position (reference ≈24–25 px vs clone 50 px, §11.3), duck held
through a landing, first obstacle delay, score counter, night trigger + ~12 s window (721 ticks in
the clone), restart behaviour (including first obstacle type history). Record any mismatch in §11
before calling M3 done.
