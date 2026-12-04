# Writing game code

Game code is C++20. Each project has one game module, built from the files in its `Source` folder. In the editor the module is a DLL that you can rebuild and reload while the level keeps running. In a packaged game the same code is part of the game's executable.

Units are SI, and 1 unit is 1 metre. The world is left-handed with +Y up and +Z forward. All engine types are in the `raw` namespace. Call the API from the main thread.

## The game module

A new project's `Source` folder holds `CMakeLists.txt` and one `.cpp` file with the module class. Derive a class from `GameModule` and export it with `RAW_GAME_MODULE`:

```cpp
#include "engine/game_api.h"
#include "app/engine.h"

class MyGame final : public raw::GameModule {
public:
    const char* name() const override { return "My game"; }
    void register_types(raw::Engine&, raw::World& world) override {
        // Register components and systems here.
    }
    bool init(raw::Engine& engine) override { return true; }
    void update(raw::Engine& engine, raw::f32 dt) override {}
};

RAW_GAME_MODULE(MyGame)
```

The engine calls these functions:

| Function | When it runs |
|---|---|
| `register_types(Engine&, World&)` | Before any level loads, and again after each reload. Register components and systems here. |
| `init(Engine&)` | Once at startup. Return `false` to stop the engine. |
| `update(Engine&, f32 dt)` | Once per frame while the game runs. |
| `shutdown(Engine&)` | Once when the engine stops. |
| `on_load(Engine&, ModuleLoad)` | After loading with `ModuleLoad::First`, after a reload with `ModuleLoad::Reload`, and when Play starts with `ModuleLoad::Play`. |
| `on_unload(Engine&, ModuleUnload)` | Before shutdown, before a reload, and at Stop with `ModuleUnload::Stop`. |

The **First person** template's game is in `Source/example/module.cpp`.

## Building and hot reload

Build a new project's module once from a command prompt. Open a command prompt in the RAWEngine install folder and run:

```
sdk\RAWBuildModule.cmd C:\path\to\MyGame\MyGame.rawproject
```

The module goes to the project's `Saved\Builds\Editor` folder. Open, or reopen, the project in RAWEditor to load it. The **Build** menu shows whether a game module is loaded.

After the first build, build from inside the editor:

1. Open **Code > Code editor** and edit your files.
2. Press Ctrl+B.
3. The editor saves every edited file, builds the module in the background, and reloads it.

If the build fails, nothing changes in the running level. The **Build errors** window lists each error, and the editor underlines it in the code.

A reload keeps the level running. These things survive a reload:

- every entity, with its name, transform, parent and handle
- every engine component
- every field of your reflected components, matched by component and field name

These things start over:

- your `GameModule` object and its member variables
- global and static variables in your code
- systems and event subscriptions, which the new `register_types` creates again
- UI screens your module pushed or registered

Keep game state in components. In `on_load` with `ModuleLoad::Reload`, find cached values again and create your UI screens again. A new field gets its default value. A renamed component loses its saved data.

After you install a new version of RAWEngine, rebuild your module. The editor refuses a module built for another version and writes the reason to the Console.

## Scripts

Choose **Code > New script** to add a file from a template. Choose **Component**, **System** or **Screen**, then enter a name. The editor writes the file to `Source`, adds it to the build, and registers it with `RAW_SCRIPT`:

```cpp
#include "engine/game_scripts.h"

RAW_SCRIPT(Door) { world.register_component<raw::DoorComponent>(); }
```

The body of `RAW_SCRIPT` can use `engine` and `world`. The module's `register_types` calls `raw::scripts::register_all(engine, world)`, which runs every script. The editor adds that call for you the first time you create a script.

## Components

A component is a plain struct. `RAW_REFLECT` makes it saveable in levels, editable in the Inspector and undoable. Put the reflection in the `raw` namespace.

```cpp
#include "engine/type_info.h"
#include "engine/world.h"

namespace raw {
struct DoorComponent {
    f32    open_angle = 1.4f;
    f32    speed      = 2.0f;
    bool   open       = false;
    Entity key;
    f32    angle      = 0.0f;
};
RAW_REFLECT(DoorComponent, "Door",
    RAW_FIELD(open_angle).unit("rad").range(0.0f, 3.14f).tooltip("Hinge angle when open"),
    RAW_FIELD(speed).unit("rad/s").range(0.1f, 20.0f),
    RAW_FIELD(open),
    RAW_FIELD(key),
    RAW_FIELD(angle).unit("rad").transient().readonly())
}
```

Register it in `register_types` with `world.register_component<DoorComponent>()`.

The display name, `"Door"` here, is the component's key in level files. Do not rename it after levels use it.

Fields can be `bool`, `i32`, `u32`, `f32`, `float2`, `float3`, `float4`, `quat`, `std::string`, `Entity` and enums. Field options:

| Option | Effect |
|---|---|
| `.unit("m")` | Shows a unit in the Inspector. |
| `.range(lo, hi)` | Limits the value in the Inspector. |
| `.tooltip("...")` | Shows help on hover. |
| `.names(...)` | Names the values of an enum. |
| `.color()` | Edits a `float3` or `float4` as a colour. |
| `.transient()` | Keeps the field out of level files. |
| `.readonly()` | Shows the field but blocks editing. |

Work with components through the World:

```cpp
world.add<ModelComponent>(e, { .source = "@box" });
DoorComponent* door = world.get<DoorComponent>(e);   // nullptr if it has none
bool has = world.has<DoorComponent>(e);
world.remove<DoorComponent>(e);
world.each<DoorComponent>([&](Entity e, DoorComponent& door) { /* ... */ });
```

A pointer to a component stays valid until the next add or remove of that component type.

### Built-in components

Include `engine/components.h`.

| Component | Struct | Use |
|---|---|---|
| Model | `ModelComponent` | Draws a model. `source` is a path in `Content`, or `@box`, `@sphere`, `@capsule` or `@plane`. |
| Light | `LightComponent` | Emits light. `type` selects point, spot, directional, rectangle, disc or tube. |
| Decal | `DecalComponent` | Projects a material onto surfaces. |
| Local fog | `LocalFogComponent` | Fills a box, sphere or cone with fog. |
| Rigid body | `RigidBodyComponent` | Makes the entity a static, kinematic or dynamic physics body. |
| Collider | `ColliderComponent` | Sets the body's shape, friction and surface. Set `trigger` to make a trigger volume. |
| Character | `CharacterComponent` | Moves a walking capsule. Write `move`, `want_jump` and `want_crouch` each fixed step. |
| Camera | `CameraComponent` | Renders the view. The active camera with the highest `priority` wins. |
| Spawn point | `SpawnPointComponent` | Marks a place to spawn things. `tag` tells spawn points apart. |
| Not saved | `NotSavedComponent` | Keeps an entity and its children out of level files. |

## Entities

An `Entity` is a handle. It is safe to keep. Once the entity is destroyed, the handle resolves to nothing.

```cpp
Entity build_lamp(World& world, const float3& position) {
    Transform at;
    at.position = position;
    const Entity post = world.create("lamp", at);
    world.add<ModelComponent>(post, { .source = "@capsule" });

    Transform top;
    top.position = { 0.0f, 1.2f, 0.0f };          // relative to the parent
    const Entity bulb = world.create("bulb", top, post);
    world.add<LightComponent>(bulb, { .color = { 1.0f, 0.8f, 0.6f }, .intensity = 1200.0f });
    return post;
}
```

| Function | Use |
|---|---|
| `create(name, local, parent)` | Creates an entity. The transform and parent are optional. |
| `destroy(e)` | Destroys an entity and its children. Inside a system update, it takes effect when the update returns. |
| `alive(e)`, `find(name)` | Check that an entity exists, or find the first one with a name. |
| `parent(e)`, `children(e)`, `set_parent(child, parent)` | Read or change the hierarchy. |
| `local(e)`, `set_local(e, t)`, `set_position(e, p)`, `set_rotation(e, q)` | Read or set the transform relative to the parent. |
| `world_position(e)`, `world_transform(e)`, `set_world(e, t)` | Read or set the transform in world space. |
| `teleport(e, t)` | Moves an entity without interpolation or motion blur. |

## Systems

A system runs code over components in a phase of the frame:

```cpp
#include "engine/system.h"

class DoorSystem final : public System {
public:
    const char* name() const override { return "doors"; }
    bool wants(Phase phase) const override { return phase == Phase::FixedPre; }
    void update(World& world, Phase, f32 dt) override {
        world.each<DoorComponent>([&](Entity e, DoorComponent& door) {
            door.angle = move_towards(door.angle, door.open ? door.open_angle : 0.0f, door.speed * dt);
            world.set_rotation(e, quat_from_axis_angle({ 0.0f, 1.0f, 0.0f }, door.angle));
        });
    }
};
```

Add it in `register_types` with `world.add_system<DoorSystem>()`. Get it later with `world.system<DoorSystem>()`.

| Phase | When it runs |
|---|---|
| `FixedPre` | Every fixed step of 1/60 s, before physics. Use it for input, AI and game rules. |
| `FixedPhysics` | Every fixed step, for the physics step |
| `FixedPost` | Every fixed step, after physics. Use it for reactions to physics. |
| `Frame` | Once per frame, also while paused. Check `world.paused()`. |
| `FrameLate` | Once per frame, after everything has moved. Use it for cameras. |

Systems in the same phase run in the order you added them.

## Events

An event is any struct. `emit` delivers it at once to every subscriber.

```cpp
struct DoorUsedEvent { Entity door, by; };

world.subscribe<DoorUsedEvent>([](const DoorUsedEvent& e) { /* ... */ });
world.emit(DoorUsedEvent{ door, player });
```

The engine sends `CollisionEvent`, `TriggerEvent`, `FootstepEvent`, `LevelLoadedEvent` and `OriginShiftedEvent`.

## Input

Input is organised as named actions and axes inside contexts. Create them in `init`:

```cpp
bool init(Engine& engine) override {
    InputActions& actions = engine.actions();
    const auto gameplay = actions.context("gameplay");
    m_use = actions.add_action(gameplay, "use", { InputBinding::key(Key::F), InputBinding::pad(PadButton::X) });
    actions.push(gameplay);
    return true;
}

void update(Engine& engine, f32) override {
    if (engine.actions().pressed(m_use)) { /* ... */ }
}
```

Use `pressed`, `down` and `released` for actions, and `axis` for axes created with `add_axis`. The context on top of the stack sees input first. After a reload, find actions again by name, such as `actions.find("gameplay.use")`.

## The player

Every level has a built-in player while the game runs. It walks with WASD or the left stick, looks with the mouse or right stick, runs with Shift, crouches with Ctrl or C, jumps with Space, and switches view with V.

The player drives the first entity with a `PlayerComponent`. If there is none, it spawns a player at the spawn point tagged `player`. Without a spawn point, the player starts on the ground below the camera. Change speeds, jump height, eye height, field of view and the third-person body on `PlayerComponent`. Include `engine/player.h`.

If your game has its own player, turn off the spawning in `register_types`:

```cpp
#include "runtime/player_system.h"

world.system<PlayerSystem>()->set_auto_spawn(false);
```

## Play in the editor

In the editor, `init` runs when the project opens, but `update` and your UI wait until you press Play. Play calls `on_load` with `ModuleLoad::Play`. Stop calls `on_unload` with `ModuleUnload::Stop`, and then restores the level.

Member variables of your `GameModule` are not restored at Stop. Reset them in `on_load` with `ModuleLoad::Play`. `engine.play().from_here()` tells you whether the user chose Play from here. A packaged game never calls either function.

## Levels

```cpp
world.subscribe<LevelLoadedEvent>([this, &world](const LevelLoadedEvent&) { m_door = world.find("front door"); });
engine.load_level("/Levels/House.rawlevel");
```

The level loads between frames and then sends `LevelLoadedEvent`. Handles to entities of the previous level are stale after a load. Look them up again in the event.

## Cameras

The view comes from the active `CameraComponent` with the highest priority. It looks along its entity's +Z. To use the free camera instead, call `engine.set_fly_mode(true)` and place it with `engine.fly_camera().look_at(eye, target)`. `engine.view()` returns the camera that renders now.

## Lighting, sky and post effects

Include `engine/lighting.h`. The sky, weather and camera look are components on the Lighting entity. Change them through `engine.lighting()`:

```cpp
void golden_hour(Engine& engine) {
    World& world = engine.world();
    LightingService& lighting = engine.lighting();
    lighting.get<ColorGrading>(world)->saturation = 0.9f;
    LightingComponent sky = *lighting.get<LightingComponent>(world);
    sky.time = 19.5f;
    lighting.tween(world, sky, { .duration = 8.0f, .style = EasingStyle::Sine, .direction = EasingDirection::InOut });
    lighting.tween_look(world, LookPreset::WesternFilm, { .duration = 8.0f });
}
```

The looks are `LookPreset::Neutral`, `WesternFilm`, `Overcast` and `Night`. Use `set_look` to change the look at once.

To change the look inside an area, add a `PostVolumeComponent` to an entity and add effect components, such as `ColorGrading`, beside it.

## Tweens

A tween moves a numeric, vector or colour field of any reflected component over time. Include `engine/tween.h`.

```cpp
engine.tweens().field<LightComponent>(engine.world(), lamp, "intensity", 0.0f, { .duration = 2.0f, .style = EasingStyle::Exponential });
```

`to(world, entity, target, info)` moves every numeric field toward the values in `target`. `TweenInfo` also has `repeat`, `reverses` and `delay`. Tweens run on real time and end when their entity is destroyed.

## Game UI

HUDs and menus are screens. Include `ui/runtime/ui.h`. Build the widgets once in `build`. Bind labels and bars to functions that return their current value.

```cpp
struct Hud final : ui::Screen {
    void build(ui::UiRoot&) override {
        auto& health = add<ui::ProgressBar>();
        health.size = { 240.0f, 0.0f };
        health.align_y = ui::Align::End;
        health.bind([this] { return hp / 100.0f; });
    }
    f32 hp = 100.0f;
};

struct Pause final : ui::Screen {
    Pause() { modal = pauses_game = backdrop = true; }
    void build(ui::UiRoot&) override {
        auto& rows = add<ui::Stack>(ui::Axis::Vertical);
        rows.size = { 460.0f, 0.0f };
        rows.align_y = ui::Align::Center;
        rows.add<ui::Button>("Resume", [this] { close(); });
        rows.add<ui::Slider>("Volume", 0.8f, 0.0f, 1.0f, 0.05f, [](f32) {});
    }
};

void show_ui(Engine& engine) {
    engine.ui().push<Hud>();
    engine.ui().register_screen<Pause>("pause");   // open it with engine.ui().open("pause")
}
```

Layout units are virtual pixels on a canvas 1080 pixels high, so a layout looks the same at any resolution. Containers are `Stack`, `Grid` and `Overlay`. Widgets are `Label`, `Image`, `Button`, `Toggle`, `Slider`, `ProgressBar`, `ListView`, `KeyHint`, `Notifications`, `Divider` and `Spacer`. Keyboard, gamepad and mouse all move the focus.

A `modal` screen takes all input while it is open. Call `engine.set_escape_quits(false)` when Escape opens a menu.

Screens your module pushed are removed before a reload. Create them again in `on_load` with `ModuleLoad::Reload`.

## Sound

The engine plays the world's sounds by itself, including wind, water, rain, birds and footsteps. Set `ColliderComponent::surface` to choose the footstep sound on your objects.

## Large worlds

Positions are 32-bit floats relative to an origin that follows the camera. When the origin moves, every position in the World shifts by the same amount and the engine sends `OriginShiftedEvent`. If you keep positions of your own across frames, subtract the event's `delta`. To get a position that does not depend on the origin, use `world.absolute(world.world_position(e))`.

## Logging

Include `core/log.h`. `RAW_INFO`, `RAW_WARN` and `RAW_ERROR` take a `printf`-style format, such as `RAW_INFO("%d boxes", count)`, and write to the Console.
