<div align="center">

# cub3D

**A first-person 3D maze built with raycasting in C, using the MLX42 graphics library.**

[![Language](https://img.shields.io/badge/Language-C-555555?style=flat-square)](#)
[![Graphics](https://img.shields.io/badge/Graphics-MLX42-555555?style=flat-square)](#)
[![School](https://img.shields.io/badge/School-1337_·_42_Network-000000?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Completed-555555?style=flat-square)](#)

</div>

---

<div align="center">

**Mandatory: textured walls, floor and ceiling colors, WASD movement**

[Screencast From 2026-11-29 02-42-09.webm](https://github.com/user-attachments/assets/5ff1e539-5f17-4a2d-bc33-af0be1023bf1)

**Bonus: minimap, doors, animated sprite, mouse look and wall collisions**

[Screencast From 2026-11-29 02-39-25.webm](https://github.com/user-attachments/assets/2bef6d76-f592-4e5c-b0f6-b118072bd709)


</div>

---

## 01 / Overview

`cub3D` is a team project from the 1337 Common Core. It is a small 3D game engine in the style of early first-person games: a flat 2D map is turned into a 3D view in real time using **raycasting**.

The program reads a `.cub` scene file that describes the map, the wall textures and the floor and ceiling colors. It then opens a window where you can walk through the maze.

**Mandatory features**

- Textured walls, with a different texture for north, south, east and west
- Custom floor and ceiling colors
- Move with `W` `A` `S` `D`, look around with the arrow keys
- Clean exit with `ESC` or the window's close button
- Strict `.cub` file parsing with clear error messages

**Bonus features**

- Wall collisions
- A minimap, with an expanded full-map view
- Doors that open and close
- An animated sprite
- Look around with the mouse

## 02 / Objectives

- Understand raycasting and the math behind it
- Use trigonometry to turn 2D rays into a 3D image
- Draw pixels, images and textures with a graphics library
- Handle keyboard and mouse events in a real-time loop
- Parse and validate a configuration file

## 03 / Technical Stack

| Technology | Purpose |
|:-----------|:--------|
| C | Core implementation |
| MLX42 | Window, images, textures and input |
| GLFW | Window backend used by MLX42 |
| libft | Our own C library |
| Make + CMake | Builds the project and MLX42 |

## 04 / Project Structure

```text
cube3D/
├── mandatory/
│   ├── include/        # cub3D.h
│   └── src/
│       ├── parse/        # .cub file and map checks
│       ├── ray_casting/  # Rays, intersections, wall drawing
│       ├── hooks/        # Keyboard and movement
│       └── utils/        # Errors and cleanup
├── bonus/
│   └── src/
│       ├── doors/        # Door logic and rendering
│       ├── mini_map/     # Minimap drawing
│       └── ...           # Bonus versions of the modules above
├── lib/
│   ├── libft/
│   └── MLX42/
├── maps/               # Example .cub files
├── textures/           # Wall, door and sprite images
└── Makefile
```

## 05 / How It Works

```text
.cub file ─▶ parse ─▶ cast one ray per column ─▶ find the wall ─▶ draw a textured slice
```

- **Parse:** reads the textures, the colors and the map, then checks that the map is closed by walls and has exactly one player.
- **Cast rays:** for each of the 1920 screen columns, a ray goes out from the player inside a 60° field of view.
- **Find the wall:** the ray is checked against the grid lines, both horizontal and vertical, and the closest wall hit is kept.
- **Fix the fisheye:** the distance is multiplied by `cos(ray angle − player angle)` so walls don't look curved.
- **Draw:** closer walls are drawn taller. Each column shows the ceiling color, a slice of the right wall texture, then the floor color.

All of this runs again every frame, inside MLX42's loop hook.

## 06 / Installation

**Requirements:** `cc`, `make`, `cmake`, GLFW

The Makefile looks for GLFW in `~/.brew/opt/glfw/lib`, the Homebrew path used on the 1337 Macs.

```bash
git clone git@github.com:AyoubLafdili/cube3D.git
cd cube3D
make            # builds cub3D
make bonus      # builds cub3D_bonus
```

`make` also builds libft and MLX42 the first time.

## 07 / Usage

```bash
./cub3D maps/map.cub
./cub3D_bonus maps/map_bonus.cub
```

**Controls**

| Key | Action |
|:----|:-------|
| `W` `A` `S` `D` | Move |
| `←` `→` | Look left and right |
| `ESC` | Quit |
| Mouse | Look around (bonus) |
| `SPACE` | Open or close a nearby door (bonus) |
| `M` | Switch the minimap view (bonus) |
| `E` | Play the sprite animation (bonus) |

**Scene file (`.cub`)**

```text
NO textures/wallno.png
SO textures/wallso.png
WE textures/wallwe.png
EA textures/wallea.png

F 222,184,135
C 143,194,244

111111
100101
101001
1100N1
111111
```

- `NO` `SO` `WE` `EA`: wall textures
- `F` `C`: floor and ceiling colors (R,G,B)
- Map: `1` wall, `0` floor, `N` `S` `E` `W` player start and facing direction
- Bonus: `D` places a door, and `DO` sets the door texture

## 08 / Testing

There are no automated tests. Try the example maps in `maps/`, then broken `.cub` files: a map that isn't closed, a missing texture, a bad color or several players. Every error prints `Error` followed by a message.

## 09 / Challenges

- **Fisheye effect:** raw ray distances make walls look curved. Correcting each distance by the angle to the view direction fixed it.
- **Finding the wall fast:** instead of moving the ray step by step, it jumps from one grid line to the next and only checks those points.
- **Picking the texture:** whether the ray hit a vertical or horizontal grid line, plus its direction, tells which side of the wall was hit.

## 10 / Resources

- [MLX42 documentation](https://github.com/codam-coding-college/MLX42/tree/master/docs): my main reference for the drawing functions
- [42 Docs: cub3D](https://harm-smits.github.io/42docs/projects/cub3d)

## 11 / Contributors

| Contributor | Contributions | GitHub |
|:------------|:--------------|:-------|
| <img src="https://images.weserv.nl/?url=github.com/AyoubLafdili.png&w=96&h=96&fit=cover&mask=circle" width="32" align="center" alt=""> &nbsp;Ayoub Lafdili | Raycasting, rendering, movement, doors, minimap, mouse | [@AyoubLafdili](https://github.com/AyoubLafdili) |
| <img src="https://images.weserv.nl/?url=github.com/aaitelka.png&w=96&h=96&fit=cover&mask=circle" width="32" align="center" alt=""> &nbsp;Halem | Parsing, map checks, sprite loading, cleanup | [@aaitelka](https://github.com/aaitelka) |

## 12 / Author

<img src="https://images.weserv.nl/?url=github.com/AyoubLafdili.png&w=96&h=96&fit=cover&mask=circle" width="32" align="center" alt=""> &nbsp;**Ayoub Lafdili** · 1337 Coding School · 42 Network

[@AyoubLafdili](https://github.com/AyoubLafdili)

---

<div align="center">

<sub>cub3D · 1337 Coding School · 42 Network</sub>

</div>
