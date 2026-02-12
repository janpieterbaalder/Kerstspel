# CLAUDE.md

## Project Overview

**Kerstspel** ("Christmas Game") is a browser-based dodge game called "Ontwijk de Kerstballen" (Dodge the Christmas Balls). The player controls a character using arrow keys to avoid falling Christmas-themed objects (balls, gifts, trees). The game tracks high scores via localStorage.

- **Language:** Dutch (all UI text and comments)
- **Tech stack:** Vanilla HTML5/CSS/JavaScript (zero dependencies)
- **Rendering:** HTML5 Canvas API (600x800 pixels)
- **No build system, no package manager, no frameworks**

## Repository Structure

```
Kerstspel/
├── index.html          # Entry point - loads canvas, CSS, and JS
├── script.js           # All game logic (501 lines)
├── styles.css          # Minimal styling (14 lines)
├── README.md           # Brief project description
├── CLAUDE.md           # This file
└── assets/
    ├── achtergrond.png # Background image
    ├── kerstbal.png    # Christmas ball obstacle
    ├── kerstboom.png   # Christmas tree obstacle
    ├── kerstcadeau.png # Christmas gift obstacle
    └── man.png         # Player character sprite
```

## Architecture

### Game States (script.js)

The game uses a simple state machine with three states:

| State | Constant | Description |
|---|---|---|
| Start screen | `STATE_START` | Name input + start button |
| Playing | `STATE_PLAYING` | Active gameplay with falling objects |
| Game over | `STATE_GAMEOVER` | Score display + top 3 high scores + replay button |

### Core Game Loop

```
gameLoop() → update() → draw() → requestAnimationFrame(gameLoop)
```

- `update()`: Moves player, spawns/moves falling objects, checks collisions
- `draw()`: Renders current state (start screen, gameplay, or game over)

### Key Systems

**Player** (`script.js:29-36`): Position at bottom of canvas, moves left/right via arrow keys. Has 4 hitboxes (2 circles for head/torso, 2 rectangles for feet). Sprite flips horizontally based on direction.

**Falling Objects** (`script.js:272-317`): Three types with different spawn rates:
- Balls (60%): 50x50px, circle hitbox
- Gifts (30%): 80x80px, polygon hitbox
- Trees (10%): 250x250px, polygon hitbox

Objects have configurable spacing (`normalSpacing: 400`, `treeSpacing: 500`). Difficulty increases every 10 points (`objectSpeed++`).

**Collision Detection** (`script.js:319-501`): Advanced multi-algorithm system:
- Circle-to-circle (ball vs player head/torso)
- Circle-to-rectangle (ball vs player feet)
- Circle-to-polygon (player circles vs gift/tree)
- Polygon-to-polygon with point-in-polygon and line segment intersection

**High Scores** (`script.js:433-443`): Stored in `localStorage` under key `'highScores'` as JSON array of `{name, score}` objects. Keeps top 3 scores.

### Input Handling

- **Arrow keys** (left/right): Player movement during gameplay
- **Keyboard typing**: Name input on start screen (max 10 characters)
- **Mouse click**: Button interactions (Start, Replay)
- **Mouse move**: Button hover effects

## Development Workflow

### Running Locally

Open `index.html` directly in a browser, or serve with any static HTTP server:

```bash
python3 -m http.server 8000
# Then visit http://localhost:8000
```

### No Build/Test Infrastructure

- No `package.json`, no npm scripts
- No test framework or test files
- No linter or formatter configured
- Testing is done manually by playing the game

### Deployment

Static file hosting only. All files must maintain their relative paths (especially `assets/` directory relative to `index.html`).

## Code Conventions

### Naming

- Constants: `SCREAMING_SNAKE_CASE` (e.g., `STATE_START`, `STATE_PLAYING`)
- Variables and functions: `camelCase` (e.g., `playerName`, `objectSpeed`, `onKeyDown`)
- Functions named by purpose: `draw*`, `get*`, `check*`, `on*` (event handlers)

### Style

- No semicolons are inconsistently used (some lines have them, some don't) - match surrounding code
- Compact formatting with minimal whitespace in collision math functions
- Comments are in Dutch
- Global variables and objects used throughout (no module system)
- Single file for all JavaScript logic

### Assets

- All image assets are in `assets/` directory
- Asset names are in Dutch (achtergrond = background, kerstbal = Christmas ball, kerstboom = Christmas tree, kerstcadeau = Christmas gift, man = player)
- Images are preloaded at script start as `new Image()` objects

## Important Notes for AI Assistants

1. **Dutch language**: All user-facing text, comments, and asset filenames are in Dutch. Maintain this convention.
2. **No dependencies**: Do not introduce npm packages, build tools, or frameworks unless explicitly requested.
3. **Canvas rendering**: All visuals are drawn programmatically on a `<canvas>` element. There is no DOM-based UI.
4. **Hitbox precision**: The collision system uses carefully tuned pixel coordinates for hitboxes. Changes to asset sizes or positions require updating corresponding hitbox definitions.
5. **Browser APIs only**: The game uses `canvas`, `localStorage`, `requestAnimationFrame`, and standard DOM events. No polyfills needed for modern browsers.
6. **Single-file architecture**: All game logic lives in `script.js`. Keep it that way unless the file grows substantially.
