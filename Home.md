# Welcome to Game Worlds Workshop

[[ Warning. This page requires editing. Currently language is unclear and stilted. ]]

Welcome to the Game Worlds Workshop (HackNC2021) wiki!

## What

This project started as a template for a workshop during [HackNC 2021](https://web.archive.org/web/20210730113822/https://www.hacknc.com/). The purpose of the workshop was to dive into game development in the context of web technology, and explore game design topics. As of now (2021-12-14) the template can be used to make a pretty rudimentary walking simulator, with some minor interactive features and visual effects. I am creating this wiki to chart out my continued development of this project. That will include deciding which features to implement, discussing how to implement them, and other decision making tasks. This wiki will be used for the same purpose for the [Tandem game](https://github.com/SamyBencherif/GameWorldsWorkshop-HackNC2021/blob/main/README.md#tandem-game).

## Why

### Life as a Programmer

If you are interested in making games you have many options. TIC-80, Love2D, Raylib, Unity3D, Processing.JS are some of my favorites. If you are hoping for realism and detailed 3d worlds, like many console titles, then your options become more limited. Now your options seem to be confined to two opposite sides of a spectrum. On one hand there are high-level gui first game dev environments like Unity and Unreal. There's often no way to fully divorce oneself from the gui editors and they are usually prone to bugs and crashing, and they are resource hogs. Moreover the high-level of abstraction can tear you away from your game. In Unity, for example, it's not trivial to design using your own draw calls (for example "draw circle" or "draw image"), so to design something like a minimap you might have to resort to cobbling together pieces of Unity's UI system to approximate what you want. As powerful as tools like Unity, Godot, and Unreal are, you are guaranteed to spend a lot of your time fighting with these engines. On the positive side, interestingly, the tools that have the most problematic editors are the ones that have the most advanced technology built-in and offer the most significant shortcuts.

It does depend on your situation. Unity or Unreal could be valid alternatives, but lets distinguish between the types of limitations I discussed above. I know most about Unity, so it will be the subject of most of my examples.

1. Intentional Design Constraint

One explanation why we have so many game engines, and so many programming languages, is that the design of these tools influences the things people create with them. Take TIC-80 into consideration. It is modern software that has intentional limits built in to be similar to an old console (but particularly programmer/beginner friendly). That is because we have found time and again, that limitations create beauty and creativity. Interestingly, when it comes to Game Engine design, these kinds of limitations are also somewhat essential to prevent things from becoming impossibly complicated.

Example: Unity imposes a component-object based structure, because it helps you make good design decisions in your own game

2. Incidental Design Constraint

These are the worst ! Not really, but they bother me the most. In some cases this is an example of a grand sacrifice in exchange for something grander, in other circumstances it was just the result of carelessness. My first example below is the example of the sacrifice; but it is frustrating because perhaps I only want to build to one platform and I only want basic rendering tools--why do I still have to make this sacrifice?? ((Enter Game Worlds Workshop, where the only platform is WebGL, and the programmer has access to both low-level and high-level rendering.)) The second example is carelessness, and this happens a lot with general population game engines. They (the three major free engines) created an editor, that editor has a windowing system, that windowing system does not behave with the rest of the OS, the main editor cannot be resized much smaller than 80% of the whole screen. That is the definition of _over-engineered_; the complex window system they are using makes things worse. Take a page from Blender's book !

Example: Unity obscures access to low-level drawing operations, because it relies on a multi-platform abstract rendering pipeline
Example: It can be difficult or impossible to have your code on one half of your monitor and the game/editor on the other half (Unity/Godot/Unreal)

3. Unintentional Design Impedance

I can't really blame anyone for these; they are big programs that don't run well on anything but cutting-edge hardware. (Actually Unity and Godot aren't terrible about this, but still they are much worse then say Vim paired with a clean install of Chromium.) Part of the problem is that developers of Unreal simply do not care about people running hardware more than 2 years old. This kind of design flaw will always exist, but it helps to avoid the software-suite mentality, and break out tools for development into separate programs so they do not have to always be running at the same time.

Example: Unreal Engine's Editor (2019) with an empty project could barely run on my 2015 laptop (2.2 GHz i7)
Example: Source Engine (2015) had a hard limit for the number of polygons in an active scene (and it was low enough that 16 year old me found it without trying to)

4. Total Design Failure

These are problems that make the tool almost completely unusable. They occur more often then you might think, but are just rare enough that tool is kind of usable on the most mainstream platforms. A huge part of this issue, is for close source tools (Unity/Unreal) you are essentially trapped on the desert without water unless someone else has already solved the problem.

Example: Unity Engine is known to randomly crash or brick on various platforms. Unity programmers become accustomed to "restart editor" as a debugging step

A very significant part of the answer to _"why?"_ are these design limitations that effect the game developer. I am hoping to ameliorate those problems with this template. 

### The Life of the Player

The other half is on the player side of things. Most game engines are quite bad at the task of exporting the game to WebGL. This means game publishers will either have to export exclusively binary files that the player has to download (who wants to do that!); or they will have to publish extra-large and clunky cross-compiled web versions of their game. So another driving force of this project is to make the indie developer's game more accessible to her players.

### The Scope of this Project

As I've hinted along the way, this template is for indie developers who want to frequently make small First-Person 3D games. It does not make sense to make a huge game that you wish to sell on here, this is for the game you want to quickly share with your friends and everyone by having it play without questions in the web-browser. Another reason this is optimal for small games, is that the reason this template can have a performance advantage over, say, a Unity WebGL export, is that we don't have to load an entire full of unused features into the build. But if you're going to recreate or install so many features into your Game Worlds Workshop project, then you might as well use a game engine.

Also this project is highly motivated by my own desire to create many small sketch-like 3d games--so that's the kind of project this will end up being optimized for. I will be using my first 3D Game Worlds (3GW?) project as guide for my development of this project. I called it the Tandem game earlier in and in other documents. It's possible that once I finish the first Tandem game, I'll make a different one with a slightly different genre/focus.

## How

Ok great ! You made it so far. I've written so much, and you've read so much. Good on you. Now for the topic of _How_ click on [Tandem Plan](Tandem-Plan) in the sidebar to see how I am going to start my development plan of the Tandem Game and use that to motivate my changes to the existing template.