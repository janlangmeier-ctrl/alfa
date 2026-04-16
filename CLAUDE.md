# CLAUDE.md

## Project Overview

This repository contains a single-file browser Snake game — a classic arcade game implemented entirely in vanilla HTML, CSS, and JavaScript with no external dependencies or build tools.

**File**: `snake.html` (357 lines, self-contained)

---

## Running the Game

Open `snake.html` directly in any modern web browser. No build step, no server, no package installation required.

```
# macOS
open snake.html

# Linux
xdg-open snake.html

# Windows
start snake.html
```

---

## Repository Structure

```
alfa/
├── snake.html   # Entire game: HTML structure, CSS styles, JavaScript logic
└── CLAUDE.md    # This file
```

---

## Technology Stack

| Layer       | Technology                                |
|-------------|-------------------------------------------|
| Markup      | HTML5 (semantic elements, Canvas)         |
| Styling     | Vanilla CSS (Flexbox, transitions)        |
| Logic       | Vanilla JavaScript (ES6+)                 |
| Graphics    | Canvas 2D API                             |
| Persistence | `localStorage` (key: `snakeBest`)         |
| Language    | Czech UI strings (titles, labels, buttons)|

No frameworks, no libraries, no bundler, no transpiler.

---

## Code Architecture (`snake.html`)

The file is organized in three sections inside a single HTML document:

### 1. HTML (lines 109–129)
- `<h1>` — game title
- `#scoreboard` — live score (`#score`) and best score (`#best`) display
- `#canvas-wrapper` — positions the `<canvas>` and the `#overlay` on top of it
- `#overlay` — start/game-over screen with title, message, and action button
- `#controls` — static keyboard hint text below the canvas

### 2. CSS (lines 7–107)
- Dark theme: deep navy `#1a1a2e` background, neon teal `#4ecca3` accents, red `#e94560` for food/game-over
- `Courier New` monospace font throughout
- `#overlay` uses `position: absolute; inset: 0` to cover the canvas
- No media queries; `min-height: 100vh` with flexbox centers the game on all screen sizes

### 3. JavaScript (lines 130–355)

#### Constants
```js
COLS = 20, ROWS = 20   // 20×20 grid
CELL = canvas.width / COLS  // 20px per cell (canvas is 400×400)
DIR = { UP, DOWN, LEFT, RIGHT }  // direction vectors [dx, dy]
```

#### State variables
```js
snake    // array of {x, y} segments, head at index 0
dir      // current movement direction (committed each step)
nextDir  // queued direction (set on keypress, prevents 180° reversal)
food     // {x, y} of current food pellet
score    // current game score
best     // all-time best score (persisted in localStorage)
gameLoop // setInterval handle
paused   // boolean
running  // boolean (false when game over)
```

#### Key functions

| Function | Purpose |
|---|---|
| `initGame()` | Reset state, place snake at (10,10) facing right, spawn food |
| `spawnFood()` | Random position that doesn't overlap any snake segment |
| `step()` | One game tick: move snake, check collisions, eat food, call `draw()` |
| `draw()` | Full canvas redraw: background, grid, food (circle + shine), snake (gradient rounded rects), eyes on head |
| `getEyeOffsets(dir)` | Returns eye positions relative to head center based on direction |
| `gameOver()` | Stop loop, show overlay with final score |
| `getSpeed()` | Returns interval ms based on score: 150→120→100→80→65ms |
| `startGame()` | Reset, hide overlay, start `setInterval` with dynamic speed re-scheduling |

#### Controls
- **Keyboard**: Arrow keys or WASD for direction; `P` / `Space` to pause
- **Touch**: Swipe on canvas (20px threshold); `touchstart`/`touchend` with `preventDefault()` to block scroll

#### Speed progression
| Score range | Interval |
|---|---|
| 0–4 | 150 ms |
| 5–9 | 120 ms |
| 10–19 | 100 ms |
| 20–34 | 80 ms |
| 35+ | 65 ms |

Speed is re-evaluated after each tick by clearing and restarting the interval.

---

## Development Conventions

### No build tooling
There is nothing to install or compile. Edit `snake.html` and refresh the browser.

### No linting or formatting config
The code uses standard ES6+ patterns. Keep the existing style:
- 2-space indentation
- Single quotes for strings
- Arrow functions for callbacks
- Concise variable names consistent with the existing `snake`, `dir`, `food`, `score` vocabulary

### Language
UI strings are in **Czech**. When adding or changing visible text, use Czech:
- "Skóre" = Score
- "Nejlepší" = Best
- "Konec hry" = Game Over
- "Hrát" / "Hrát znovu" = Play / Play Again
- "Pauza" = Pause

### Modifying the game
- **Grid size**: Change `COLS` / `ROWS` (canvas `width`/`height` attributes stay at 400; `CELL` recalculates automatically)
- **Colors**: Primary accent `#4ecca3`, food/danger `#e94560`, background layers `#1a1a2e` / `#16213e`
- **Speed curve**: Modify `getSpeed()` — add more score thresholds or different intervals
- **Persistence**: Uses `localStorage.getItem('snakeBest')` / `setItem('snakeBest', best)`

---

## Git Conventions

### Branch naming
```
claude/<feature-description>-<session-id>
```
Examples:
- `claude/add-claude-documentation-EAOTw`
- `claude/snake-game-Uyp0G`

### Commit message format
```
<Short imperative title>

- Bullet point describing change 1
- Bullet point describing change 2

https://claude.ai/code/session_<id>
```

Commits are GPG-signed with SSH keys.

### Remote
```
http://local_proxy@127.0.0.1:22464/git/janlangmeier-ctrl/alfa
```

---

## No Tests, No CI

There is no test suite and no CI/CD pipeline. Correctness is verified by playing the game manually in a browser. Key scenarios to check after changes:

- Snake moves and grows on food pickup
- Wall collision triggers game over
- Self collision triggers game over
- Score updates in real-time; best score persists across page reloads
- Direction reversal (180°) is blocked
- Pause/resume works
- Mobile swipe controls work on touch devices
