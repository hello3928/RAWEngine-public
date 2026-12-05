<picture>
  <source media="(prefers-color-scheme: dark)"  srcset="images/rawengine-horizontal-dark-bg.png">
  <source media="(prefers-color-scheme: light)" srcset="images/rawengine-horizontal-light-bg.png">
  <img alt="RAWEngine" src="images/rawengine-horizontal-light-bg.png" width="460">
</picture>

RAWEngine is a game engine for realistic outdoor worlds, built on Direct3D 12. RAWEditor is its editor.

Version 0.6.0, in development.

**[Download RAWInstaller.exe](https://github.com/hello3928/RAWEngine-public/releases/latest/download/RAWInstaller.exe)** (1.4 GB, Windows 10 or 11, 64-bit). See [Getting started](docs/getting-started.md) for the install steps.

| | |
|---|---|
| ![Valley](images/valley.jpg) | ![Lake](images/lake.jpg) |
| ![Forest](images/forest.jpg) | ![Late afternoon](images/evening.jpg) |

## Features

**Sky and atmosphere**
- Sun, moon and stars placed from the real date, time and location, with moon phases.
- Physically based atmosphere, from midday to deep twilight.
- Volumetric clouds at several heights, with cloud shadows and sun shafts.
- Volumetric fog, height fog and aerial perspective.
- Auto exposure and white balance in real light units.

**Lighting**
- Raytraced shadows, reflections and global illumination on GPUs that support raytracing.
- Shadow maps and ambient occlusion on GPUs that do not.
- Point, spot and area lights, decals and local fog.
- DLSS, FSR and built-in temporal upscaling.

**World**
- Streamed terrain, with sculpting, painting and generation in the editor.
- Oceans, lakes and rivers with waves, reflections and buoyancy.
- Trees and grass that move in the wind, and procedural cliffs and rocks.
- Rigid body physics and a walking player in every level.

**Editor**
- Docked panels, undo, snapping, and a dark and light theme.
- Play the level in the viewport. Stopping returns it to how it was.
- Write game code in C++ and reload it without restarting the level.
- Package a level as a standalone game.

## System requirements

| Requirement | Minimum |
|---|---|
| Operating system | Windows 10 or Windows 11, 64-bit |
| Graphics | A Direct3D 12 GPU with Shader Model 6.6 |
| Raytracing | Optional |
| DLSS | Optional. It needs an NVIDIA RTX card. |

## Documentation

- [Getting started](docs/getting-started.md)
- [The editor](docs/editor.md)
- [Writing game code](docs/game-code.md)
- [Release notes](docs/release-notes.md)

## Licence

RAWEngine is closed source. Copyright © 2026 hello3928. All rights reserved.
