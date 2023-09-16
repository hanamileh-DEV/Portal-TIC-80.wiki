**This page contains a list of the main game mechanics.**
* [3D engine](https://github.com/hanamileh-DEV/Portal-TIC-80/wiki/Game-mechanics#3d-engine)
* [Portals](https://github.com/hanamileh-DEV/Portal-TIC-80/wiki/Game-mechanics#portals)
* [Portal gun](https://github.com/hanamileh-DEV/Portal-TIC-80/wiki/Game-mechanics#portal-gun)
* [Light bridges](https://github.com/hanamileh-DEV/Portal-TIC-80/wiki/Game-mechanics#light-bridges)
* [Cubes](https://github.com/hanamileh-DEV/Portal-TIC-80/wiki/Game-mechanics#cubes)
* [Turrets](https://github.com/hanamileh-DEV/Portal-TIC-80/wiki/Game-mechanics#turrets)

# 3D engine
UniTIC was used as a 3D engine in this game. It made it quite easy to process the geometry of objects, and together with minor modifications, it could also work with portals. The version of the engine used in the game is very different from the original one, since many things in it have been removed or changed in order to work correctly with non-Euclidean geometry, as well as optimization. Thanks to various geometric formulas, first we rotate and move the entire geometry of the map (that is, we move the camera), then we translate the 3d point projection into 2d, and draw polygons between the vertices using ttri(), if necessary, cutting them off if they are near the camera (otherwise the formulas break and the polygons are not correctly displayed). If you are interested in a more detailed description of how this engine works, I recommend looking at its github page, where everything is described in detail in the code in the comments. One of the interesting optimizations of this engine is the compilation of some code fragments. Instead of using loops and tables, we turn all calculations into a long code, where all variables and constants are written without using tables, and calculations occur without loops, and together this saves a little rendering time. You can learn more about other optimization methods in the code!

# Portals
[coming soon]

# Portal gun
[coming soon]

# Light bridges
[coming soon]

# Cubes
[coming soon]

# Turrets
[coming soon]