# 🌀 Fibonacci Spiral

Interactive visualizer of the **golden spiral**, built in **C** with the [raylib](https://www.raylib.com/) library.

The program draws the spiral step by step, square by square, and shows how the ratio between consecutive terms of the Fibonacci sequence approaches the **golden ratio (φ ≈ 1.618)**.

![Program screenshot](docs/screenshot.png)

## Features

- Animated spiral construction with an auto-zooming camera
- From 2 to 18 terms, adjustable in real time
- Side panel showing the sequence and the **F(n) / F(n-1)** × **φ** comparison
- Buttons to pause, restart the animation, and hide the squares
- Dark interface with distinct colors for each term

## Controls

| Action | Keyboard | Mouse |
|---|---|---|
| More / fewer terms | `→` / `←` | `+` / `-` buttons |
| Pause / resume | `Space` | **Pause** button |
| Restart animation | `R` | **Restart animation** button |

## How to Build (Windows)

**Requirements:** a `gcc` compiler (MinGW-w64) and raylib.

1. Download raylib from [github.com/raysan5/raylib/releases](https://github.com/raysan5/raylib/releases) (`win64_mingw-w64` version) and extract it to `C:\raylib`.
2. In the project folder, compile:

```bash
gcc fibonacci_spiral.c -o fibonacci_spiral.exe -I C:\raylib\include -L C:\raylib\lib -lraylib -lopengl32 -lgdi32 -lwinmm
```

3. Run:

```bash
.\fibonacci_spiral.exe
```

> If you modify the code, compile it again before running.

## How It Works

- **Sequence:** `F(1) = 1`, `F(2) = 1`, and `F(n) = F(n-1) + F(n-2)`.
- **Squares:** each term becomes a square of side `F(n)`, placed adjacent to the next side of the rectangle formed so far (right, top, left, bottom, and so on).
- **Spiral:** inside each square, a 90° arc with radius `F(n)` is drawn. Each arc starts where the previous one ended, creating a continuous curve.
- **Golden ratio:** `F(n) / F(n-1)` tends toward `φ = (1 + √5) / 2`. With 18 terms, the difference is already around `10⁻⁷`.

## Project Structure

```text
.
├── fibonacci_spiral.c   # complete source code
├── docs/
│   └── screenshot.png   # screenshot used in this README
└── README.md
```

## Technologies

- **C** language
- [raylib](https://www.raylib.com/) for windowing, drawing, and input
