# cub3d

A 42 school project implementing a basic 3D raycasting engine inspired by Wolfenstein 3D, built in C using the MiniLibX graphics library.

## Features

- 3D perspective rendering via raycasting
- Textured walls (different textures per cardinal direction)
- Configurable maps via `.cub` scene files
- Player movement and rotation (WASD + arrow keys)
- Minimap display

## Usage

```bash
make
./cub3d maps/<map_file>.cub
```

## Map Format

Scene files (`.cub`) define wall textures, floor/ceiling colors, and the map grid using:
- `NO`, `SO`, `WE`, `EA` for directional wall textures
- `F` / `C` for floor and ceiling RGB colors
- `1` for walls, `0` for walkable space, `N/S/E/W` for player start

## Controls

| Key | Action |
|-----|--------|
| W/A/S/D | Move |
| ← / → | Rotate |
| ESC | Quit |

## Requirements

- MiniLibX
- libft (included)
