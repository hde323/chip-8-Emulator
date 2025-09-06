# Chip-8 Emulator

A simple **Chip-8 emulator** written in C using **SDL2** for graphics.  
This project is currently tested on **WSL (Windows Subsystem for Linux)**.  

> ⚠️ Audio support has not been implemented yet.

---

## Features

- Executes Chip-8 programs (ROMs)
- Simple graphics output using SDL2
- Tested with sample games:
  - **Pong**
  - **Tetris**
  - **Brix**

---

## Screenshots / GIFs

### Tetris
![Tetris](tetris.gif)

---

## Requirements

- **C compiler** (GCC or Clang)
- **CMake** ≥ 3.10
- **SDL2** development libraries installed
- WSL or Linux environment (Windows support requires adjustments)

---

## Build Instructions

1. Clone the repository:

```bash
git clone git@github.com:hde323/chip-8.git
cd chip-8
mkdir build
cd build
cmake ..
cmake --build .
./chip-8
