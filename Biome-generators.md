# *under construction*

Currently, you cannot add new biomes using WorldGeneratorApi. However, it is possible to change he location where biomes appear in the world. This is done by writing a `BiomeGenerator`, and this will be covered in this tutorial. The actual look of the biomes depends on its colors, the shape of the terrain and the type of the decorations (trees, grass, structures, etc.) The code responsible for those features should check what biome it is in, and act accordingly.

* [[Creating hilly terrain]] - see how to change the shape of the terrain.
* [[Decorations]] - see how to decorate the terrain.

The biome generator is just a function that, given an x, y and z coordinate, returns what biome should be located over there. So you tell the biome generator at what x, y and z you are, and the biome generator will tell you what biome should be located there. A biome generator that just generators deserts everywhere would look like this:

```java
import org.bukkit.block.Biome;

import nl.rutgerkok.worldgeneratorapi.BiomeGenerator;

public class YourBiomeGenerator implements BiomeGenerator {

    @Override
    public Biome getZoomedOutBiome(int x, int y, int z) {
        return Biome.DESERT;
    }

}
```

This is of course a bit boring, so we would like to return different results depending on the coordinate. One caveat here is that the given x, y and z coordinates are **scaled down by a factor of 4**. So when Minecraft wants to know the biome at x=112, it will ask the biome generator for a biome at x=112/4=28.

To ensure terrain generation is deterministic, the function must always, given the same coordinates, return the same biome. So if the biome at (x, y, z) = (145, 18, 245) was once `Biome.DESERT`, it must always remain `Biome.DESERT`.