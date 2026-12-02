# Pong

A Classic Pong implementation written in C++ using ++[T1tanEngine](https://github.com/mctella/T1tanEngine)** (SDL2).
Built as an early integration test for core engine subsystem.

![Pong Gameplay](https://github.com/user-attachments/assets/d9eca50a-1b53-4f0c-b21e-5ea6836e9b6f)

## Features
- **Framerate Separation:** Engine Physics are calculated at a fixed 120 fps, non dependent on actual rendering framerate
- **8 section bounce:** The Ball acquires a different angle based on where it hits the paddle. This is to imitate the original 1972 Pong

## Controls
| W - Up | Move Up |
| S - Down | Move Down |
| P | Pause |
| Esc | Quit |

### Prerequisites 
- C++17 compiler
- SDL2 & SDL2_ttf
- `T1tanEngine` static library (`libT1tanEngine.a`)

### Build
```bash
cmake -S. -B build
cmake --build build
