These observations come from walking around the demo scene.

### Bugs
* There was a mime-type error collecting three.min.js via a directly hosted version of repo
* There is no distinction between air-influence and ground
* Player cannot jump

### Enhancements
* Build up the demo scene to include indoor and outdoor parts
* Include textured objects & custom geometry

***

These observations come from reading through the codebase

### Coding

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
