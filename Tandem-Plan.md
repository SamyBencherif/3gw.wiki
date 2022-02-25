I am in a room. I can look around and walk around; the controls are familiar. There's a box. I can nudge it around by walking into it. I can also pick it up with an interact button. The box is textured and appears shiny. I can kind of throw the box by flicking the camera and releasing it. Physics feels good.

For the sake of simplicity Lighting is handled by emissive objects. A glowing pink cube radiates pink light filling the room. The game designer can be creative with different shapes and colors for emissive objects.

World geometry can be modified using the Three.js editor. The world can be built using primitives, or kit-bashed with the designer's own assets. Rooms and doorways remains non-trivial. It would be interesting to bring in some of the ideas I used in RoomKit for Unity (unpublished project, i think) to this template, but for now I will hold off because it is a high effort task, and it is possible to create decent room geometry by eye-balling with primitives.

(AP: using blender it is easier to create world geometry using primitive. It's possible to quickly duplicate groups of objects and move/rotate them together)

I walk up to a button and press my interact button 'E' while pointing at something and a message comes up.

(AP: Notably an interact and pick up system is needed)

***

Above we had a mixture of role-playing from inside the game and making some engine-level design decisions. From the first paragraph the following features are implied:

* Dynamic non-player entities
* Raycast target NPE
* holding NPE mode
* NPE holding mode preserve momentum
* Support for basic textures and materials (present)

The next paragraph is spoken directly as a design decision, in summary:

* Marriage of emission and point light (AP: skip!)

The following paragraph suggests a future feature that we will now omit. There is a mention of using a kit-bashing strategy to enhance the "build-from-primitives" lifestyle.

* Supplement primitives collection (For example a doorway primitive would be super useful)
(AP: this will have to be stored in the GLTF via blender. It needs be constructed using cubes so that physics is correct)

Finally, the last paragraph is delivered in role-play form again. Summarized as:

* Generalize interact actions

***

In the most succinct form, these are the edge features:

* NPE-Dynamic
* NPE-Raycast
* NPE-Held
* NPE-Momentum
* Mesh-Materials
* Light-Marriage
* Primitive-Supplement
* Interact-Generalize

***

Now that we have a basic idea which direction we want to go, there are some other tasks to complete. I will use 2 github meta-issues (large github issues used to manage others) to track development, one for the [Tandem Game](https://github.com/SamyBencherif/GameWorldsWorkshop-HackNC2021/issues/7) and one for the [Engine](https://github.com/SamyBencherif/GameWorldsWorkshop-HackNC2021/issues/3). 

Additionally, before I can start implementing edge features, I must revisit the existing demo and make a collection of bug and enhancements that need to be taken care of first. I also need to visit the code from an architectural perspective (i.e. how can I reorganize this so it's easier to expand ?). I will report on these topics in a page called [Revival](Revival).

(AP: mostly it looks like we just need to add in the missing jump..)

***

Finally, a map design for Tandem Game. This is a top view of what a 3d map could look like.

![A 2D map of 5 rooms connected via hallways](https://raw.githubusercontent.com/wiki/SamyBencherif/GameWorldsWorkshop-HackNC2021/images/map-concept.png)

(AP: I like the idea of plotting out a map in Aseprite or Gimp, then loading it into blender to build from primitives)