Your world generator probably has several switches that a server admin can use to customize the terrain. WorldGeneratorApi provides a system for storing these properties.

# Setting everything up
For this tutorial, we won't start from scratch. Instead, we use a simple plugin called `Pancake` that generates flat lands. We created this plugin during the [[previous tutorial|Your first world generator]]. If you want, you can continue working from there. However, you can also just download a ZIP file I created for you. In any case, follow one of the two sections below.

> ## Starting from a premade ZIP file
> [Download the starting point (ZIP)](https://github.com/rutgerkok/PancakeWorldGenerator/archive/tutorial-start.zip)
>
> Extract the ZIP somewhere. This is a Maven project, instructions on building it and importing it in Eclispe/IntelliJ can be found [here](https://github.com/rutgerkok/PancakeWorldGenerator/blob/tutorial-start/README.md). After you have imported the plugin,
>
> There are two classes included. `PancakeGenerator` generates the actual terrain, while PancakeMain starts the plugin and registers `PancakeGenerator`. If you don't understand what's going on, please refer back to [[the previous tutorial|Your first world generator]].

> ## Continuing from the previous tutorial
> We're going to make one change. Open up the `PancakeGenerator` class and replace the class with the following:
> ```java
> public class PancakeGenerator implements BaseChunkGenerator {
>
>    private static final int CHUNK_SIZE = 16;
>
>    @Override
>    public void setBlocksInChunk(GeneratingChunk chunk) {
>        chunk.getBlocksForChunk().setRegion(0, 0, 0, CHUNK_SIZE, 1, CHUNK_SIZE, Material.BEDROCK);
>        chunk.getBlocksForChunk().setRegion(0, 1, 0, CHUNK_SIZE, 4, CHUNK_SIZE, Material.DIRT);
>        chunk.getBlocksForChunk().setRegion(0, 4, 0, CHUNK_SIZE, 5, CHUNK_SIZE, Material.GRASS);
>    }
>
>}
> ```

If you start a world with Pancake set as the terrain generator, then you'll end up with a flat world. The ground consists of one layer of bedrock, three layers of dirt and one layer of grass.

# Making the terrain height configurable
We want the server admin to be able to specify how many layers of dirt should be generated. We could just use an ordinary variable for that. However, WorldGeneratorApi provides a nice property system for inter-plugin comminucation. Although it is currently not possible, the idea is that the server admin can use WorldGeneratorApi to change properties while the server is running, and immediately see the effect. If you'd design your own configuration system, that will not be possible. So it's best to use the properties system.

We first start by updating the `PancakeGenerator` class. Copy-paste following code, replacing the existing class:

```java
public class PancakeGenerator implements BaseChunkGenerator {

    private static final int CHUNK_SIZE = 16;

    private final WorldRef world;
    private final PancakeConfig config;

    PancakeGenerator(WorldRef world, PancakeConfig config) {
        this.world = world;
        this.config = config;
    }

    @Override
    public void setBlocksInChunk(GeneratingChunk chunk) {
        int dirtHeight = (int) config.dirtHeight.get(world); // (1)

        chunk.getBlocksForChunk().setRegion(0, 0, 0, CHUNK_SIZE, 1, CHUNK_SIZE, Material.BEDROCK);
        chunk.getBlocksForChunk().setRegion(0, 1, 0, CHUNK_SIZE, dirtHeight + 1, CHUNK_SIZE, Material.DIRT);
        chunk.getBlocksForChunk().setRegion(0, dirtHeight + 1, 0, CHUNK_SIZE, dirtHeight + 2, CHUNK_SIZE, Material.GRASS);
    }

}
```

The main change is on the line marked with `// (1)`. Here the value of the dirt height is read from a configuration object (we still need to create this object, so currently the code won't compile). We ask the configuration system for the current value of the dirt height for our world.

Note how we store the value as a `float` instead of a more appropriate type. Currently, WorldGeneratorApi supports two types of properties: floats and objects. Floats seem to be the most appropriate of the two. However, this means that a conversion to an int is necessary.

In the lines that follow, the value is used. Dirt is now generated from `y = 1` to `y = dirtHeight + 1`, to ensure that `dirtHeight` layers generate. Then, a layer of grass is placed on top of that.

The last change is that there is now a constructor written down. This constructor stores the current world and the configuration object. Let's write this configuration object. Create a new class called `PancakeConfig` and paste the following code in it.

```java
package nl.rutgerkok.pancakeworldgenerator;

import org.bukkit.NamespacedKey;
import org.bukkit.configuration.file.FileConfiguration;
import org.bukkit.plugin.Plugin;

import nl.rutgerkok.worldgeneratorapi.WorldRef;
import nl.rutgerkok.worldgeneratorapi.property.FloatProperty;
import nl.rutgerkok.worldgeneratorapi.property.PropertyRegistry;

public class PancakeConfig {
    private static final String DIRT_HEIGHT = "dirt_height";

    public final FloatProperty dirtHeight;

    public PancakeConfig(Plugin plugin, PropertyRegistry registry) {
        dirtHeight = registry.getFloat(new NamespacedKey(plugin, DIRT_HEIGHT), 3);
    }

    public void readConfig(WorldRef world, FileConfiguration fileConfiguration) {
        dirtHeight.setWorldDefault(world, (float) fileConfiguration.getDouble(DIRT_HEIGHT, dirtHeight.get(world)));
    }
}
```

Change the package declaration if necessary. The constructor initializes the settings, the `readConfig` method is used to actually read the configuration values from a YAML file. For now, this class just contains one setting, but hopefully it is clear how to extend it to read other settings.

The `NamespacedKey` class is used to give your setting a unique name, based on the name of your plugin and on `DIRT_HEIGHT`. In my case, the name of the setting became `pancake:dirt_height`.

Before the plugin actually works, we need to update the main class to read the configuration.

```
public class PancakeMain extends JavaPlugin {

    private WorldGeneratorApi api;
    private PancakeConfig pancakeConfig;

    @Override
    public ChunkGenerator getDefaultWorldGenerator(String worldName, String id) {
        this.getLogger().info("Enabled the Pancake world generator for world \"" + worldName + "\"");
        WorldRef worldRef = WorldRef.ofName(worldName);
        return api
                .buildTerrainGenerator(worldRef, world -> {

                    pancakeConfig.readConfig(worldRef, getConfig());
                    return new PancakeGenerator(worldRef, pancakeConfig);

                })
                .create();
    }

    @Override
    public void onEnable() {
        api = WorldGeneratorApi.getInstance(this, 0, 1);
        pancakeConfig = new PancakeConfig(this, api.getPropertyRegistry());
    }

}
```

We have now added an `onEnable` method, which connects to WorldGeneratorApi and initializes the configuration file. in theory, we could still do this in `getDefaultWorldGenerator`, but this is slightly more efficient.

At this point, you can manually create a `plugins/Pancake/config.yml` file with the following contents:

```yaml
dirt_height: 8
```

(If the name in the `plugin.yml` is not `Pancake` but something else, then the `config.yml` should of course not be placed in the `Pancake` folder, but somehwere else.) Then, restart the server and notice how new terrain now has more layers of dirt.

# Actually writing the configuration file
This is not very user-friendly: it is better to pre-create the configuration file, so that the server admin knows that something can be edited.

Let's add the following method to the `PancakeConfig` class:

```java
    public void writeConfig(WorldRef world, FileConfiguration fileConfiguration) {
        fileConfiguration.set(DIRT_HEIGHT, dirtHeight.get(world));
    }
```

This sets the value in the configuration file to the actual value that was read. If the user placed `dirt_height: not_a_number` in the configuration file, then that will get corrected to `dirt_height: 3.0`.

Now, we only need to actually call this method and save the configuration file. That can be done by changing the `getDefaultWorldGenerator` method in the `PancakeMain` class.

```java
    @Override
    public ChunkGenerator getDefaultWorldGenerator(String worldName, String id) {
        /*
         * This method is like onEnable, except for world generators. It is called once
         * for each world that has been assigned to this plugin. Assignments happen
         * through either the bukkit.yml file, or through a third-party world management
         * plugin.
         */

        this.getLogger().info("Enabled the Pancake world generator for world \"" + worldName + "\"");
        WorldRef worldRef = WorldRef.ofName(worldName);

        return api
                .buildTerrainGenerator(worldRef, world -> {

                    pancakeConfig.readConfig(worldRef, getConfig());

                    // The following two lines are new
                    pancakeConfig.writeConfig(worldRef, getConfig());
                    saveConfig();

                    return new PancakeGenerator(worldRef, pancakeConfig);

                })
                .create();
    }
```

`saveConfig()` is a method of Bukkit.

Phew, we're done!

# More information
Besides `FloatProperty`, there is also the more general `Property<T>`, where `T` can be any object. The API is the same, except that you need to use `PropertyRegistry.getProperty(...)` instead of `PropertyRegistry.getFloat(...)`. You can use this class to store more complex configuration properties.

Here, we have used world-specific properties. It is also possible to use biome-specific properties. Look at the other methods in the `FloatProperty` class for instructions. It is even possible to provide properties that are just valid for a single biome in a single world.

In this tutorial, we used a custom-created property, with the key `new NamespacedKey(plugin, DIRT_HEIGHT)` (this evaluates to "pancake:dirt_height". If you are generating water, you can also use the key `PropertyRegistry.SEA_LEVEL`, which evaluates to `minecraft:sea_level`. If you change the value (a float) of this property, you'll note that `org.bukkit.World.getSeaLevel()` will now return this new value. Great for inter-plugin communication!
