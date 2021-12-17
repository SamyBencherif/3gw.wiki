These observations come from walking around the demo scene.

### Bugs

[Checklist](https://github.com/SamyBencherif/GameWorldsWorkshop-HackNC2021/issues/4)

* There was a mime-type error collecting three.min.js via a directly hosted version of repo
* There is no distinction between air-influence and ground
* Player cannot jump

### Enhancements

[Checklist](https://github.com/SamyBencherif/GameWorldsWorkshop-HackNC2021/issues/5)

* Build up the demo scene to include indoor and outdoor parts
* Include textured objects & custom geometry

***

These observations come from reading through the codebase

### Coding

[Checklist](https://github.com/SamyBencherif/GameWorldsWorkshop-HackNC2021/issues/6)

The program starts by listing it's responsibilities. Here I will list the ones that would remain in my ideal conception of 3Gw.

* Importing a GLTF Scene
* Creating a THREE.js Scene
* Player controller management
* Communication between THREE and CANNON
* Capturing Input and Window Events

The following actions should be removed or reduced.

* Custom game logic
* Custom overlay rendering

Instead we may want to provide some facilitation to overlay rendering, for example by having a canvas and canvas context ready, but we will not perform overlay rendering ourselves.

I am not expecting to facilitate game logic at this time.

***

The program continues by statically defining space for physics objects. Currently there is a limit of 40 objects, increasing this limit would impact small games as well. This can be improved by allocating based on a startup-time determined number of physics objects, based on the imported GLTF scene.

There are arrays for meshes and detectors, but it is unclear. We should be able to understand from the code that we have a unified collection of game objects in a scene, and there are different types including Player, Non-Player Entity (Dynamic), Static, and Detector.

The way we link up detectors to their actions is very rudimentary. I have the index of the object as it appears in the GLTF hard-coded into the program.

The program still uses a technique of sending a url to the cannon.js file back and forth across threads. While this seemed unnecessary, I included it, because I did not want to disagree with a working demo. Now that there's no deadline to keep, it's time to experiment with removing it.

Various unused types of controls are still imported.

testerD (ie Tester Dynamic) should be renamed to better indicate that this object is used as a special case to enable player physics.

function initPhysics is the location where a CANNON physics representation is made from the live THREE scene. It may look like the size in being augmented dynamically, but it is not. The hard limit from above still applies.

function init is where a GLTF object's name can determine its purpose. The program parses the name and sets properties and program states accordingly. processObj is unnecessarily defined within init. The callback to loader.load in this same area might be better off pulled out and kept near processObj.

Animated transforms are driven by function animate. Objects are linked to animations by name. It's still primitive, but it is much better than referencing by id. There should be a table linking UID to animations somewhere--or something like that.

onPointerMove contains a hint about clickable objects which will be helpful later.

