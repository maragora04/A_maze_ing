*This project has been created as part of the 42 curriculum by mamendes, andmigue.*

## Description
**A-Maze-ing** is a Python application designed to generate, analyze, solve, and visually render 2D mazes in the terminal. The project supports two primary generation modes:
1. **Perfect Maze (`PERFECT=True`)**: Generates a standard labyrinth with a unique path between any two points (spanning tree, zero loops).
2. **Pac-Man Style Board (`PERFECT=False`, the default)**: A fully connected, playable board featuring multiple independent loops (`edges - vertices + 1 >= 2`) and braided corridors that eliminate dead-ends.

The generator embeds a solid `"42"` pattern formed by fully enclosed cells in the center of the grid whenever the maze dimensions allow it (at least `9x7`) and neither `ENTRY` nor `EXIT` overlaps the pattern.

---

## Project Structure
```text
.
├── .gitignore
├── Makefile
├── pyproject.toml
├── README.md
├── LICENSE.md
├── config.txt
├── a_maze_ing.py
├── mazegen-1.0.0-py3-none-any.whl
├── mazegen-1.0.0.tar.gz
├── mazegen/
│   ├── __init__.py
│   └── generator.py
├── parsing/
│   ├── __init__.py
│   └── parser.py
└── maze_render/
    ├── __init__.py
    └── renderer.py
```

---

## Instructions

### Dependencies & Setup
The project requires **Python 3.10+** and standard build/linting tools (`flake8`, `mypy`, `build`).

```bash
# Install development and build dependencies
make install
```

### Running the Program
Execute the main script with a configuration file:
```bash
make run
# or directly:
python3 a_maze_ing.py config.txt
```

### Interactive Controls
Once launched, the terminal renders the maze and provides an interactive menu:
- `1`: Re-generate a new maze with the current settings.
- `2`: Toggle show/hide for the shortest solution path (with step-by-step animation).
- `3`: Rotate wall colors (ANSI 256-color palette).
- `4`: Rotate path colors (ANSI 256-color palette).
- `5`: Quit the application.

> The generation and path animations need a terminal at least `2 * HEIGHT + 2` lines tall (34 lines for the default `HEIGHT=20`). In a smaller window, or when the output is not a terminal, the animations are skipped and the maze is simply printed.

### Verification, Linting & Cleanup
```bash
make lint         # Runs flake8 and mandatory mypy checks
make lint-strict  # Runs flake8 and mypy --strict
make clean        # Removes build artifacts, dist/, and Python caches
```

### Building the Reusable Package
```bash
make build        # Builds wheel/sdist and copies mazegen-*.whl / .tar.gz to project root
```

---

## Configuration File Format
The configuration file accepts one `KEY=VALUE` pair per line. Empty lines and lines starting with `#` are ignored as comments.

| Key | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `WIDTH` | Integer | Maze width in cells (must be `> 0`) | `WIDTH=15` |
| `HEIGHT` | Integer | Maze height in cells (must be `> 0`) | `HEIGHT=20` |
| `ENTRY` | Coordinates (`x,y`) | Starting cell inside maze bounds | `ENTRY=0,0` |
| `EXIT` | Coordinates (`x,y`) | Target cell inside maze bounds (`ENTRY != EXIT`) | `EXIT=14,19` |
| `OUTPUT_FILE` | String | Destination filename for hexadecimal maze export | `OUTPUT_FILE=maze.txt` |
| `PERFECT` | Boolean (optional) | `True` for a unique path; `False` for a braided Pac-Man board. **Default: `False`**, used when the value is empty or the key is omitted | `PERFECT=False` |
| `SEED` | String (optional) | Reproducibility seed for the random generator, any text; a random one is generated if empty | `SEED=my_seed` |

### Seed and reproducibility
The seed is a string that initialises a single `random.Random` instance; every random decision of the generator (DFS choices, braiding) is drawn from it. The same seed with the same `WIDTH`, `HEIGHT`, `ENTRY`, `EXIT` and `PERFECT` always produces the same maze and the same output file. Regenerating from the menu (`1`) continues the same random stream, so each new maze differs, while the whole session stays reproducible from its starting seed.

---

## Generation Algorithm & Technical Choices

### Choice of Algorithm: Iterative Recursive Backtracker (DFS)
We chose an iterative Depth-First Search (DFS) using an explicit stack for the base maze generation:
- **Why this algorithm?** DFS carves long, winding corridors with low branching factor, creating engaging labyrinths. Using an explicit stack instead of recursion avoids Python's recursion depth limits on larger grids.
- **Braid Post-Processing (`PERFECT=False`)**: After building the initial spanning tree, `_braid()` shuffles all cells and opens valid walls on dead-ends (cells with 3 closed walls), prioritizing twin dead-end connections, and ensures at least two independent loops (`_loops() >= 2`).
- **3x3 Open Area Safeguard**: Before opening any candidate wall during braiding, `_can_open()` temporarily carves the passage and checks all surrounding `3x3` blocks via `_would_make_3x3()` to guarantee no open area wider than 2 cells is ever created.

### Solver: Breadth-First Search (BFS)
The `MazeGenerator.solve()` method runs a BFS traversal from `entry` to `exit`. Because all steps have equal cost, BFS guarantees finding a shortest valid path encoded as `'N'`, `'E'`, `'S'`, `'W'` moves.

---

## Code Reusability: `mazegen` Module
The core maze generation logic is isolated in the standalone `mazegen` package (`mazegen/generator.py`), built via `pyproject.toml` and distributed as `mazegen-1.0.0-py3-none-any.whl` and `mazegen-1.0.0.tar.gz` at the repository root.

### Installation
```bash
pip install mazegen-1.0.0-py3-none-any.whl
```

### Usage Example
```python
from mazegen import MazeGenerator

# 1. Instantiate generator (width, height, entry, exit_, perfect, seed)
gen = MazeGenerator(
    width=20,
    height=15,
    entry=(0, 0),
    exit_=(19, 14),
    perfect=False,
    seed="my_custom_seed",
)

# 2. Generate the maze (optional on_step callback supported)
gen.generate()

# 3. Access generated structure
# gen.grid is a 2D list of bitmasked integers (North=1, East=2, South=4, West=8)
print("Grid dimensions:", len(gen.grid[0]), "x", len(gen.grid))
print("Top-left cell wall bitmask:", hex(gen.grid[0][0]))
print("42 pattern cells:", gen.pattern)

# 4. Access shortest solution
path_letters = gen.solve()  # e.g., "EESSEEN..."
print("Solution path:", path_letters)
```

---

## Bonuses Implemented
1. **Real-Time Maze Generation Animation**: Using the `on_step` callback hook in `MazeGenerator.generate()` together with the `GenerationAnimation` context manager in `maze_render/renderer.py`, the terminal renders the DFS carving and braiding process live (automatically skipping animation if stdout is not a TTY or the terminal height is too small).
2. **Animated Shortest Path & Custom Color Palettes**: Toggling the solution path animates the route step-by-step (`animate_path`), and interactive menu options allow cycling independently through 256-color ANSI palettes for both walls and solution paths.
3. **Braided Pac-Man Board (`--max-dead-ends 0`)**: In `PERFECT=False` mode, `_braid()` removes dead-ends across the grid while preserving the `3x3` open-area constraint and maintaining multiple independent loops, verifiable with `python3 maze_analyzer.py <output_file> --max-dead-ends 0`.

---

## Team & Project Management

### Roles & Responsibilities
- **mamendes**: Maze generation algorithm and the reusable `mazegen` module (`mazegen/generator.py`): iterative DFS, `"42"` pattern placement, `3x3` open-space safeguard, dead-end braiding for `PERFECT=False`, BFS solver; terminal rendering and animations (`maze_render/renderer.py`); co-developed the configuration parser.
- **andmigue**: Co-developed and updated the configuration parser and validation (`parsing/parser.py`); CLI entry point and output export (`a_maze_ing.py`), packaging setup (`pyproject.toml`, wheel/sdist build) and `Makefile`.

### Anticipated Planning vs. Evolution
- **Phase 1**: Configuration parser, parameter validation, and hexadecimal bitmask representation.
- **Phase 2**: Iterative DFS maze generation, BFS shortest-path solver, and `"42"` center pattern embedding.
- **Phase 3**: Pac-Man mode braiding (`PERFECT=False`) with cycle verification and `3x3` open-room prevention.
- **Phase 4**: ANSI terminal renderer, real-time generation/path animations, color rotation, and standalone `mazegen` packaging.
- **Evolution**:
  - A first evaluation failed because the Pac-Man board was not treated as the default mode. `PERFECT` now defaults to `False` everywhere (generator, shipped `config.txt`, and parser: an empty or omitted value means `False`), as the subject describes the non-perfect board as the default.
  - The seed became a free-text string instead of an integer, so any text can reproduce a maze.
  - Braiding is guarded by `_would_make_3x3()`, which checks every `3x3` block around a candidate wall before it is opened.
  - Step-hook callbacks (`on_step`) decouple the animation from the reusable `mazegen` package, which never prints anything.

### Retrospective & Tools
- **What worked well**: Separating `parsing`, `mazegen`, and `maze_render` allowed clean packaging of `mazegen` without terminal-rendering dependencies and straightforward verification using `maze_analyzer.py`.
- **What could be improved**: Adding an automated `pytest` test suite covering edge-case grid sizes, seed reproducibility, and malformed configuration files; and reading the subject's default values more carefully from the start.
- **Tools used**: `Git`, `Python 3.10+`, `flake8`, `mypy`, `build`, the provided `maze_analyzer.py`, and an AI assistant (see below).

---

## Resources & AI Usage
- **References**:
  - *Jamis Buck — "Mazes for Programmers"* (DFS recursive backtracker, braid mazes, and cycle properties).
  - Python Documentation: `random`, `collections.deque`, `typing`, `pyproject.toml` / `setuptools` packaging guides.
  - PEP 257 (Docstring Conventions) and PEP 484 (Type Hints).
- **AI Usage** (Claude, used as a tutor, bug checker and pair-programming assistant):
  - *Learning and explanations*: how the recursive backtracker, BFS and the bitmask wall encoding work; the cycle formula `edges - cells + 1`.
  - *First drafts, which then were adapted and tested: the braiding strategy and the `3x3` check, placement of the `"42"` pattern, the terminal renderer and colors (a `(2H+1) x (2W+1)` tile canvas with ANSI colours), the `on_step` hook and the generation/path animations, configuration parsing helpers, `Makefile` and `LICENSE.md`.
  - *Debugging*: import and package-structure errors, configuration edge cases.
  - All AI-generated content was reviewed, tested and is understood by the team.