The Bukkit API has some limited support for generating custom worlds. However, you quickly run into problems if you try to build a more advanced world generator. Say you want to add villages to your world. You either need to code villages from scratch, or access internal Minecraft code. You also cannot mix multiple world generators. Say you just want to change the positions of biomes, but nothing else: it's practically impossible using the Bukkit API.

## For server admins
* [Download at spigotmc.org 🡕](https://www.spigotmc.org/resources/worldgeneratorapi.77976/)
* [Dev builds at codemc.io 🡕](https://ci.codemc.io/job/rutgerkok/job/WorldGeneratorApi/)
* [[Commands and permissions]]

## For plugin developers: working with WorldGeneratorApi

* [[Your first world generator]] - start here if you're new.
* [[Using properties]] - how to make your world generator configurable.
* [[Decorations]] - see how to add or remove trees/caves/ores/villages/grass/sand/flowers/etc.
* [[Creating hilly terrain]] - see how to use noise generators to create terrain with mountains and hills.
* [[Biome generators]] - see how to code your own biome generator, which controls where each biome is.
* [[Dummy class error]] - how to fix this particular error if you run into it.

## Resources on the web on procedural terrain generation
* [Terrain from noise 🡕](https://www.redblobgames.com/maps/terrain-from-noise/) - how to use 2D noise functions to generate natural terrain.


