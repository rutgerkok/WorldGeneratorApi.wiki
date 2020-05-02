# *under construction*

Currently, you cannot add new biomes using WorldGeneratorApi. However, it is possible to change he location where biomes appear in the world. This is done by writing a `BiomeGenerator`, and this will be covered in this tutorial. The actual look of the biomes depends on its colors, the shape of the terrain and the type of the decorations (trees, grass, structures, etc.) The code responsible for those features should check what biome it is in, and act accordingly.

* [[Creating hilly terrain]] - see how to change the shape of the terrain.
* [[Decorations]] - see how to decorate the terrain.

## Creating your first biome generator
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

There are two ways to activate this biome generator. Method 1 is using an event listener. This is useful if you want people to be able to combine your biome generator with another custom terrain generator, for example one that makes the terrain more hilly:

```java
public class YourMainClass extends JavaPlugin implements Listener {

    @Override
    public void onEnable() {
        getServer().getPluginManager().registerEvents(this, this);
    }

    @EventHandler
    public void onWorldGeneratorInit(WorldGeneratorInitEvent event) {
        event.getWorldGenerator().setBiomeGenerator(new YourBiomeGenerator());
    }

}
```

This event works like any normal Bukkit event, so make sure to register your event handler using `PluginManager.registerEvents(...)`. Note that this event is called for every world on the server, so that means that your biome generator is now active for all worlds. It is good practise to add some configuration setting to enable/disable the biome generator for specific worlds.

Method 2 is to register your biome generator as a custom world generator. In this way, server admins have to edit the `bukkit.yml` file to set your plugin as the world generator (or use a multiworld plugin). You can only have one such world generator activated per world. If your plugin also provides a custom shape for the terrain, then this is justified, but if you're just changing the locations of the biomes then it makes more sense to allow your biome generator to be combined with other terrain generators. To use method 2, use the following code:

```java
public class YourMainClass extends JavaPlugin {
    @Override
    public ChunkGenerator getDefaultWorldGenerator(String worldName, String id) {
        return WorldGeneratorApi.getInstance(this, 0, 5).createCustomGenerator(world, generator -> {
            // Do other modifications to the world generator here...

            // The following line injects the biome generator to the world
            generator.setBiomeGenerator(new YourBiomeGenerator())

            this.getLogger().info("Enabled your biome generator for world \"" + worldName + "\"");
        });
    }
}
```

## Improving your biome generator
This biome generator is of course a bit boring, so we would like to return different results depending on the coordinate. One caveat here is that the given x, y and z coordinates are **scaled down by a factor of 4**. So when Minecraft wants to know the biome at x=112, it will ask the biome generator for a biome at x=112/4=28.

To ensure terrain generation is deterministic, the function must always, given the same coordinates, return the same biome. So if the biome at (x, y, z) = (145, 18, 245) was once `Biome.DESERT`, it must always remain `Biome.DESERT`.

Minecraft generates biomes using fractals. It starts at a very large scale and defines the continents. Then it starts zooming in, and divines the climate zones. After more zooming in, individual biomes are defined. Rivers are placed at the border of the biomes. An example fractal biome generator can be found [over here](https://github.com/valoeghese/FractalBiomeGeneration); you could try to adapt this and make it work with WorldGeneratorApi.

A simpler approach is to use two 2D noise generators: one for wetness and one for temperature. You can then decide on the biome based on the outcome of this noise generator. This is how [Minecraft Beta worked](https://minecraft.gamepedia.com/File:BiomesGraph.png).




