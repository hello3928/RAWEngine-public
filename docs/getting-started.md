# Getting started

RAWEngine is a game engine for realistic outdoor worlds. It renders a physically based sky with a real sun, moon and stars, volumetric clouds and fog, terrain, water and vegetation. RAWEditor is its editor. You build levels in RAWEditor, write game code in C++, and package the result as a standalone game.

## System requirements

| Requirement | Minimum |
|---|---|
| Operating system | Windows 10 or Windows 11, 64-bit |
| Graphics | A Direct3D 12 GPU with Shader Model 6.6 |
| Raytracing | Optional. RAWEngine uses it when the GPU supports it. |
| DLSS | Optional. It needs an NVIDIA RTX card. |

To build game code you also need the Visual Studio 2022 C++ Build Tools, the Windows SDK, CMake and Ninja. RAWInstaller installs them for you.

## Install RAWEngine

1. Run `RAWInstaller.exe`.
2. On the Licence page, read the terms and tick **I accept the licence terms**.
3. On the Components page, keep the required parts ticked. The installer checks for each tool first and installs only what is missing.
4. On the Location page, choose **Just for me** or **For everyone on this PC**, and pick the install folder. Installing for everyone needs administrator rights.
5. Choose the shortcuts you want and whether `.rawproject` files open with RAWEditor.
6. Click **Install**. When it finishes, click **Start RAWEditor**.

Without the C++ tools, RAWEditor still runs, but projects cannot build their game code. To repair, update the tools or uninstall later, run `RAWInstaller.exe` again.

## Create your first project

RAWEditor opens on its home page.

1. Click **Templates** in the left rail, or **New project** on the home page.
2. Choose a template:
   - **Empty** gives you flat ground, the sky, a camera and an empty game module.
   - **First person** gives you a walking player, physics props, a HUD and a pause menu, with their source code.
   - **Open world** gives you a large valley with streamed terrain, foliage and weather.
3. Enter a name. A name uses 1 to 64 letters, digits or underscores.
4. Check the location. New projects go to `Documents\RAWEngine Projects` unless you choose another folder.
5. Click **Create project**. The project opens in the editor.

A dimmed template card is not available in your installation. Hover over it to see why.

Each project has these folders:

| Folder | Contents |
|---|---|
| `Content` | Models, textures, materials, sounds and other assets |
| `Levels` | Level files (`.rawlevel`) |
| `Source` | The game module's C++ source code |
| `Saved` | Autosaves, game module builds and packaged games |

## Open and save

- To open a project, use **File > Open project...** (Ctrl+Shift+O), **File > Recent projects**, or the project list on the home page.
- To save, press Ctrl+S or choose **File > Save all**. This saves the level, its terrain and the project.
- The title bar shows an asterisk while there are unsaved changes.

## Play the level

Press F5 to play the level inside the editor. Every level has a built-in player you can walk with, even without game code. Press Shift+F5 or Esc to stop. When you stop, the level returns exactly to how it was before you pressed Play.

See [Play and Simulate](editor.md#play-and-simulate) for details.

## Package a game

1. Choose **Build > Package game...**.
2. Enter the game's name, and optionally pick an icon (`.ico`).
3. Choose the start level and the output folder.
4. Click **Package**.
5. When packaging finishes, click **Open folder** or **Run game**.

The packaged game runs from any folder you copy it to. See [Packaging](editor.md#packaging) for details.

## Next steps

- [The editor](editor.md) explains the panels, tools and shortcuts.
- [Writing game code](game-code.md) explains game modules and the C++ API.
- [Release notes](release-notes.md) lists what changed in each version.
