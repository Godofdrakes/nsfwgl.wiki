Goals / Result:
* Windows executable binary / 32bit Build
* Full source and project files / Visual Studio Solution
* Deferred rendering / Geometry, Lighting, Particles, and Shadows
* Asset management / OpenGL asset handler
* Particle emitter / GPU Based particles
* Game state / Rendering, Camera Movement, Debug Rendering Options, Discrete Objects
* Post-Mortem Analysis / This document
* Version control / GitHub Repo

Major challenges:
* Due to OpenGL being a large state machine some processes are difficult to implement and test on their own.
* I'm not yet confident I really understand the math behind things like lighting to implement then completely on my own.
* Death of my home computer in the middle of the project.

Triumphs:
* GPU based particles. Got that done in a day with minimal use of the tutorial or outside help.
* Default texture assets. Particularly normal mapping. The default normal (0, 0, 1, 0) stored as a texture is (126, 126, 255, 126) not (0, 0, 255, 0).
* Transform class. While the exact implementation could probably be improved taking the time to create a class with all the essential vector and matrix math placed in virtual functions REALLY made things easier.
* Camera class. Makes my camera, lights, and shadow rendering all much easier for me to work with.

Failures:
* LOTS of little problems. A lot of the issues I struggled with wound up being some tiny issue that I completely overlooked in debugging. Need to work on that.

Tools: 
* Visual Studio 2015
* Nvidia Nsight
* SourceTree
* GitHub / Git

Future options:
* Component system for geometry, textures, ect.
* File manager of some sort? If loading an asset fails then log the error and use a fallback asset that is clearly an error.
* Make it easier to enable/disable specific rendering processes on specific objects. Disable shadows, lighting, textures, ect.
* Post-Processing
