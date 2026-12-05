# Shatterlands

A destruction sandbox and physics engine written in Python. Blast, break and collapse structures built from cubes.

The project started on pygame + OpenGL. The engine now runs on **DirectX 11**, with its physics in GPU compute shaders (HLSL).

## Why everything is in zip files

The project is uploaded as zip files instead of individual files. This saves space and avoids confusion about which loose file belongs to which version. Download the zip you need and extract it.

| File | What it is |
|---|---|
| `ShatterEngine3.0-debug.zip` | **Latest.** ShatterEngine 3.0 on DirectX 11, with compute shaders ported to native HLSL and a separate debug window. |
| `ShatterEngine2.5_DX11.zip` | ShatterEngine 2.5, the first DirectX 11 version. |
| `newui.zip` | Work on the new interface. |
| `Shatterlands_game.zip` | The original full game (pygame + OpenGL). |
| `ShatterEngine_update.zip` | The engine by itself, extracted from the original game, so its progress can be followed separately. |

## Getting started: ShatterEngine 3.0 (DirectX 11)

1. Download `ShatterEngine3.0-debug.zip` and extract it.
2. Install Python 3 and the required packages:

   ```
   pip install numpy scipy
   ```

   Optional: `numba` (faster load checks and labelling).

3. Run the engine:

   ```
   python ShatterEngine3.0_dx11.py
   ```

Needs Windows and a GPU that supports DirectX 11 compute shaders (shader model 5.0).

**First run:** shaders are compiled and stored in a `shader_cache` folder next to the script, so the first start is slower. If you change compiler flags or the d3dcompiler version, delete `shader_cache` so the shaders are rebuilt.

### Debug window

The debug window runs as its own process next to the viewport. It shows:

- the engine's checks (load, joined, floating, toppling), with pause, resume and force check
- CPU and GPU timing graphs
- a hitch detector that records long frames and what the engine was doing during them
- an export button that saves a report of the session

The viewport shows only the scene. Weapons, menus, the console and the cube panel are all in the debug window.

## Getting started: original game (OpenGL)

1. Download `Shatterlands_game.zip` and extract it.
2. Install Python 3 and the required packages:

   ```
   pip install pygame numpy PyOpenGL scipy
   ```

   Optional: `opencv-python` (video recording) and `numba` (speed).

3. Run the game:

   ```
   python ShatterEngine2_reactive.py
   ```

Needs a GPU with OpenGL compute shader support.

## Performance

Max settings will ask your PC some very personal questions. If you see hitches, open the debug window: the hitch detector and the timing graphs show where the time went.

## License

MIT. See the license file in the repository.

Screenshots
https://tinyurl.com/2wmxnjbk
