# The editor

## Home page

RAWEditor opens on the home page when no project is open. Choose **File > Home** to return to it at any time.

The rail on the left has the **Home**, **Projects**, **Templates** and **Learn** pages, and a link to **Editor settings**. Use **Projects** to search and sort your recent projects. Use **Templates** to create a new project.

Each row in the recent projects table has a menu with **Open**, **Show in Explorer**, **Pin** and **Remove from list**. Pinned projects stay at the top. Click **Open...** to open a `.rawproject` file that is not in the list.

**Continue without a project** opens the editor on the engine's own assets.

## Projects and saving

Opening a project restarts the editor on that project. The project's `Content` folder becomes the asset folder, and its start level opens.

Press Ctrl+S or choose **File > Save all** to save the level, its terrain and the project. The **File** menu also has **New level**, **Open level...**, **Save level as...** and **Show project folder**.

Before you close the editor, open another project or change level, the editor asks whether to save your changes. You can choose **Save**, **Don't save** or **Cancel**.

While a level has unsaved changes, the editor saves a copy to `Saved/Autosave` every few minutes (see **General** in [Editor Settings](#editor-settings)). If the editor closes unexpectedly, it offers to restore that copy the next time you open the project. Choose **Restore** to use the autosave, or **Discard** to keep the level as it was last saved.

## Window layout

The menu bar is at the top, with the toolbar below it. Panels are docked around the viewport, and the status bar is at the bottom. Drag a panel's tab to dock it somewhere else.

The left of the toolbar has undo, snapping, the ruler, Terrain, Foliage, camera speed, fly mode and scene audio. The Play controls are in the middle. The right has the debug view, quality preset, lighting tier, layout and theme.

Choose a layout from the **Layout** menu or the toolbar: **Scene** (Ctrl+1), **Lighting** (Ctrl+2), **Performance** (Ctrl+3) or **Minimal** (Ctrl+4). **Layout > Reset this layout** restores the current layout.

Press F2 or Tab to hide the whole editor. Press it again to bring it back.

## Panels

Open and close panels from the **View** menu.

| Panel | Use it to |
|---|---|
| Outliner | See every entity in the level. Drag one onto another to make it a child. |
| Inspector | Edit the selected entity. Right-click a component's title to remove it. |
| Environment | Set the time and sun, sky, weather, clouds, fog, grass, water, local lights and sound. |
| Render | Set quality, geometry, upscaling, shadows, GI and reflections, ambient occlusion, post effects and debug views. |
| Assets | Browse models, materials, textures and levels. Drag a model into the viewport to place it. |
| Console | Read the log. Filter it by level, search it, copy it or clear it. |
| Profiler | See frame times, memory, CPU zones, GPU passes and what was drawn and culled. |
| Terrain | Generate, import and sculpt terrain. |
| Foliage | Paint trees, plants and rocks on the terrain. |

Right-click an item in Assets for more options, such as **Place in front of the camera** and **Load as a level**.

## Moving the camera

Hold the right mouse button in the viewport to look around and fly. The movement keys only move the camera while you hold it.

| Input | Action |
|---|---|
| Right mouse | Look around |
| W A S D | Move |
| Q / E | Move down / up |
| Shift | Move five times as fast |
| Mouse wheel while looking | Change the fly speed |
| F | Frame the selection |

Click the camera speed button in the toolbar to set the speed, field of view and position exactly.

## Selecting and transforming

Click an entity in the viewport or the Outliner to select it. Double-click it in the Outliner to frame it.

Press 1, 2 or 3 to move, rotate or scale the selection with the gizmo. Press X to turn snapping on or off. Set the snap step in the field beside the snapping button. Hold Ctrl while dragging to snap the other way.

The **...** button in the Inspector has **Rest on the ground**, **Centre on the origin** and **Reset the transform**.

Press G to show the metre grid, a ruler and a 1.80 m person for scale. In the ruler options, Ctrl+click sets measuring points and Shift+click places the person.

Press Ctrl+Z to undo an edit and Ctrl+Y to redo it.

## Adding things

Use the **Add** menu, or the **+** button in the Outliner. You can add:

- an empty entity, or an empty child of the selection
- a box, sphere, capsule or plane
- a point light, spot light or rectangle light
- a decal or local fog
- a camera
- a spawn point or a player start

To add a model, drag it from the Assets panel into the viewport.

## Lighting and environment

Every level has a **Lighting** entity in the Outliner. Select it to set the clock, date, location, sun, exposure and wind. Its children hold the clouds, atmosphere and post effects. The Environment panel shows the same values.

To change the look in one area, add a **Post volume** component to an entity. Then add effect components beside it, such as Color grading or Vignette. The effects apply while the camera is inside the volume.

## Terrain

Click **Terrain** in the toolbar to open the Terrain panel. It has three tabs.

**Create** makes a new terrain. **Generate** builds one from a seed with plains, hills, mountains, canyons, dunes and islands. **Import** reads a 16-bit height map, with an optional colour map. **Clear** flattens the terrain to one height and one layer.

**Region** works on a box of terrain. Drag over the ground to select it. You can then copy, paste, move, resize, turn, fill to a height, paint with a layer or delete.

**Edit** sculpts with brushes: Add, Subtract, Grow, Erode, Smooth, Flatten, Paint and Replace. Set the brush shape, size, strength, falloff and pivot. Turn on **Auto material** to paint the cliff layer on steep slopes.

Each stroke is one undo step. Save the terrain from the panel, or with **File > Save all**.

## Foliage

Click the trees button beside Terrain to open the Foliage panel. Foliage needs a terrain in the level.

1. Click **Kit** to add the standard trees, plants and rocks to the palette. You can also drop a model from Assets onto the palette.
2. Tick the types you want to paint.
3. Choose a tool and paint in the viewport.

| Tool | Use it to |
|---|---|
| Paint | Paint the ticked types up to their density. Hold Shift to erase. |
| Erase | Remove the ticked types, or every type, under the brush. |
| Place | Place one at the pointer. Shift+click ignores the placement rules. |
| Fill | Fill a box, or the whole terrain. |
| Forest | Grow a whole forest with canopy, understorey, floor and rocks. |
| Select | Click one to select it. Drag to move it, press R to turn it, Del to delete it. |

Placed foliage follows the terrain when you sculpt it.

## Play and Simulate

The editor starts in editing mode. Nothing moves until you play.

| Key | Action |
|---|---|
| F5 | Play the level from where it is now. While paused, continue. |
| Ctrl+F5 | Play from here. The player starts below the editor's camera. |
| Alt+S | Simulate. Physics and systems run with the editor's camera, without game code or a player. |
| Shift+F5 | Stop |
| F6 | Pause and continue |
| F7 | Advance one step while paused |
| F8 | Eject to the editor's camera while the game runs. Press F8 again to return. |
| Esc, Shift+F1 | Free the mouse while the game keeps running. Click the viewport to give the game input again. |

While you play, a coloured frame surrounds the viewport. Red means the game has the input. Amber means you have ejected or are simulating. Grey means the game is paused or has no input.

When you stop, every change the game made is undone. To keep the changes to one entity, select it and choose **Play > Keep changes of** during play.

The built-in player walks with WASD, looks with the mouse, runs with Shift, crouches with Ctrl or C, and jumps with Space. Press V to switch between first and third person. To choose where the player starts, add a **Player start** from the Add menu.

If the game code fails during play, play stops and the error appears in the Console.

## Code editor

Choose **Code > Code editor** to open the Code window. The left side lists the files in the project's `Source` folder. Each open file has a tab on the right.

To add a component, system or screen from a template, choose **Code > New script**.

Press Ctrl+B to build the game module. The editor saves your files first, builds in the background, and reloads the module without stopping the level. If the build fails, the **Build errors** window lists each error. Click an error to go to its line.

See [Writing game code](game-code.md) for the API.

## Packaging

Choose **Build > Package game...** and fill in the fields:

| Field | Value |
|---|---|
| Name | The game's name. Use letters, digits, spaces, hyphens or underscores. |
| Icon | An optional `.ico` file |
| Start level | The level the game opens on |
| Folder | Where the packaged game goes. The default is `Saved/Packages/<project name>`. |

The folder cannot be inside the project's `Content`, `Levels` or `Source` folders.

Click **Package**. A window shows progress and the log. When packaging finishes, click **Open folder** or **Run game**. **Build > Show packaged game** opens the folder later.

## Editor Settings

Choose **Edit > Editor Settings...** or press Ctrl+, to open Editor Settings. Use the search box to find a setting on any page. **Reset to defaults** restores every setting on the current page.

| Page | Use it to |
|---|---|
| Appearance | Choose the theme and density. Font size changes text only. Interface size scales everything. |
| General | Turn autosave on or off and set how often it runs. Choose whether the editor asks before closing with unsaved changes. |
| Scene View | Set mouse sensitivity, Invert Y, gizmo size, camera speed, and the grid and selection colours. Show or hide the grid, status bar and camera readout. |
| Code Editor | Set the font size and tab width of the code editor. |
| Audio | Set the volume or mute the editor. Turn on Scene audio while editing to hear the world while you edit. |

The **Keyboard Shortcuts** page lists every shortcut. The **About** page shows the version and where the settings file is.

## Keyboard shortcuts

Press F1 in the editor to see this list.

| Shortcut | Action |
|---|---|
| Ctrl+Z, Ctrl+Y | Undo, redo |
| Ctrl+D | Duplicate |
| Del | Delete |
| Ctrl+S | Save all |
| Ctrl+Shift+S | Save level as |
| Ctrl+N, Ctrl+O | New level, open a level |
| Ctrl+Shift+O | Open a project |
| 1, 2, 3 | Move, rotate, scale |
| X | Snapping on or off |
| F | Frame the selection |
| G | Metre grid, ruler and person |
| Esc | Deselect |
| F1 | Keyboard shortcuts |
| Ctrl+, | Editor Settings |
| F2 or Tab | Hide or show the editor |
| F3 | Camera position and speed over the viewport |
| F4 | Switch between the lit view and the last debug view |
| Ctrl+1 to Ctrl+4 | Layouts |
| Ctrl+F | Search all settings |
| Ctrl+R | Reload shaders |
| Ctrl+F8 | Switch between the raytraced and raster lighting tiers |
| Alt+Enter, F11 | Fullscreen |

The Play shortcuts are listed in [Play and Simulate](#play-and-simulate).

### Terrain panel

| Shortcut | Action |
|---|---|
| Left drag | Paint with the brush, or select a region |
| Shift+1 to Shift+8 | Add, Subtract, Grow, Erode, Smooth, Flatten, Paint, Replace |
| [ and ] | Smaller or larger brush |
| Shift+[ and Shift+] | Weaker or stronger brush |
| Ctrl while painting | Swap Add and Subtract |
| Alt+click | Pick the flatten plane or the layer under the pointer |
| Ctrl+C, Ctrl+V | Copy and paste the region |
| Shift+R | Turn the copy a quarter |
| Del | Lower the region to the base level |
| Esc | Deselect, then put the brush down |

### Foliage panel

| Shortcut | Action |
|---|---|
| Shift+1 to Shift+6 | Paint, Erase, Place, Fill, Forest, Select |
| Shift while painting | Erase |
| [ and ] | Smaller or larger brush |
| R, Shift+R | Turn the selected placement |
| Del | Delete the selected placement |
| Esc | Deselect, then put the tool down |

### Code editor

| Shortcut | Action |
|---|---|
| Ctrl+B | Build and reload |
| Ctrl+S, Ctrl+Shift+S | Save, save all |
| Ctrl+F, Ctrl+H | Find, replace |
| Ctrl+Shift+F | Find in files |
| Ctrl+G | Go to line |
| Ctrl+D, Alt+click | Select the next occurrence, add a cursor |
| Ctrl+/ | Comment lines |
| Alt+Up, Alt+Down | Move lines |
| Ctrl+Shift+K | Delete lines |
| Ctrl+W | Close the file |
