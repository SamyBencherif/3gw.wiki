# 3GW

3GW stands for 3D Game Worlds. It is the home for my game projects, and it follows from what I believe to be a common sense style of game development. 3GW is designed to be programmer-centric. It functions like a game-engine, but it does not come with an editor or scripting language.

## What's included

* 3D rendering via [Raylib](https://github.com/raysan5/Raylib)
* 3D physics via [ODE](https://www.ode.org/)
* physics interactions
* first person controller
* pause menu
* world creation tools
* entity management

## Creating a game

3GW is still being built, so this section on game creation will be a mixture of imagination and what's currently implemented.

The game will be defined via a C program known as the userprogram. That program is included with the rest of the engine to create a runtime. An empty userprogram corresponds to an empty game with a start up menu with a blank background and the text "Untitled Game". The menu may consist of some universal graphics settings. There will also be an option "New Game", which would be disabled in the case of an empty userprogram.

The userprogram can consist of a number of scene definitions. Creating scene definitions populates the "New Game" and "Load Game" options in the start up menu.

A scene may contain a title, an optional spawn point (defaults to <0,0,0>), and some world geometry. Geometry is specified via Entities. Entities optionally have physics behaviors through ODE objects. Entities can be static, like walls; dynamic, like interactive boxes; or triggers, like zones that detect the player. Entities may be rendered a solid color, with a texture, or invisible. Entities may implement a series of event functions including `init`, `update`, `collide`, and `leave`.

In code, a userprogram might look something like this.

```c
void chapter1_init()
{
    // start player in the air
    player.position.z = 10;

    // add a platform for them to land on
    entity platform = entity_cube(10,10,.1);
    platform.texture = gentex_solid(RED, 10, 10);
    world_add(platform);
}

void chapter1_update()
{
    // reset player position if they fall off plane
    if (player.position.z < -10)
    {
        player.position.x = 0;
        player.position.y = 0;
        player.position.z = 10;
    }
}

scenes[0].title = "Chapter 1"
scenes[0].ico = "resources/thumbnails/chap_01.png"
scenes[0].init = &chapter1_init;
scenes[0].update = &chapter1_update;
scene_count++;
```