This tutorial assumes you have some basic knowledge in creating a Bukkit plugin. You should be able to create a Bukkit plugin that adds a command named `/hi`, that simply prints "Hello!" when executed. If not, please head over to the [Plugin Tutorial](https://bukkit.gamepedia.com/Plugin_Tutorial) page at the Bukkit wiki.

> * This tutorial can be edited by anyone, you just need a (free) GitHub account. So if you want to improve it, please do!
> * If you have any questions or comments, or get stuck somewhere, please contact me!  
>   [:octocat: rutgerkok](/rutgerkok)

## Setting up your plugin
We will create a very basic plugin, called `Pancake`. It is used to create a flat landscape.

Let's use the following code for the `plugin.yml`:

```yml
name: Pancake
version: 1.0
main: your.package.here.PancakeMain
load: startup
api-version: 1.15
depend: [WorldGeneratorApi]
```

This `plugin.yml` file creates a plugin named `Pancake`, with the main class `PancakeMain` placed in the package `your.package.here`. Feel free to change the names. The plugin is set to load at `startup`, so before the worlds are active. That is necessary: if your plugin would be loaded after the initial terrain had generated, it would be useless! The plugin is also set to depend on `WorldGeneratorApi`. This is also necessary, as otherwise you risk the chance that your plugin is loaded before `WorldGeneratorApi` is active (which would make your plugin crash). It also gives the server admin a nice error message if they forgot to install `WorldGeneratorApi`.

Our main class starts out empty:

```java
// This is the PancakeMain.java file
package your.package.here;

import org.bukkit.plugin.java.JavaPlugin;

public class PancakeMain extends JavaPlugin {
    // Pretty empty, isn't it?
}
```

If you see an error about `JavaPlugin` missing, then you forgot to add the Bukkit API.

## Creating a flat world generator
Ok, let's add some code. First, we create a new class called `PancakeGenerator`:

```java
// PancakeGenerator.java
package your.package.here;

import org.bukkit.Material;

import nl.rutgerkok.worldgeneratorapi.BaseChunkGenerator;

public class PancakeGenerator implements BaseTerrainGenerator {

    @Override
    public int getHeight(int x, int z, HeightType type) {
        return 63;
    }

    @Override
    public void setBlocksInChunk(GeneratingChunk chunk) {
        chunk.getBlocksForChunk().setRegion(0, 0, 0, CHUNK_SIZE, 63, CHUNK_SIZE, Material.STONE);
    }

}
```

You'll probably see an error about the interface `BaseTerrainGenerator` missing. This is because you need to reference the `WorldGeneratorApi.jar` file. If you're using Maven or Gradle, see this page: [[Dependency and repository information]]. Otherwise, just download the JAR file [from the releases page](https://github.com/rutgerkok/WorldGeneratorApi/releases) and add it like you did for the Bukkit API.

The method `setBlocksInChunk` will be called once for every chunk that is generated. The chunk starts out completely empty. We fill a number of layers (`y = 0` to `63`) of the chunk with stone. This results in a flat terrain, which is our base terrain. WorldGeneratorApi will then automatically add "decorations" like caves, ores, trees, villages and strongholds in exactly the same way as regular Minecraft would. This can be disabled, but that is beyond the scope of this tutorial.

We're not done yet. To actually use this flat terrain generator, we first need to tell the server it exists. That is done by updating the `PancakeMain` class. Update the file so that it now looks like this:

```java
// PancakeMain.java
package your.package.here;

import org.bukkit.generator.ChunkGenerator;
import org.bukkit.plugin.java.JavaPlugin;

import nl.rutgerkok.worldgeneratorapi.WorldGeneratorApi;
import nl.rutgerkok.worldgeneratorapi.WorldRef;

public class PancakeMain extends JavaPlugin {

    // The class is no longer empty, we now add this method
    // It is like onEnable, but for world generators
    @Override
    public ChunkGenerator getDefaultWorldGenerator(String worldName, String id) {
        return WorldGeneratorApi // (1)
                .getInstance(this, 0, 5) // (2)
                .createCustomGenerator(WorldRef.ofName(worldName), generator -> { // (3)

                    generator.setBaseTerrainGenerator(new PancakeGenerator()); // (5)
                    this.getLogger().info("Enabled the Pancake world generator for world \"" + worldName + "\""); // (6)

                });
    }
    // End of addition to class

}
```

We see a new method called `getDefaultWorldGenerator`. This method is part of the Bukkit API. It is very similar to `onEnable`, except it is called once for every world, instead of just once for the whole server. You can still add an `onEnable` method if your plugin needs to do other things besides terrain generation (like listening for events), but for now we won't need an `onEnable` method.

At the line marked with `(1)`, we access the `WorldGeneratorApi` class. At `(2)`, we ask for API version 0.5 or newer. If WorldGeneratorApi ever becomes incompatible with this version, it will print a warning. At `(3)`, we build our own terrain generator. We do that by providing a little block of code, starting after the `{` character, and ending a few lines down at the `}` character.

In that code block, two statements are placed, marked with `(5)` and `(6)`. Statement `(5)` registers our base chunk generator, so that it will be used. Statement `(6)` simply logs a message using the Bukkit API, so that the server admin knows that Pancake is in use.

## Running the plugin
You can now compile your plugin, and place both the JAR files of your plugin and WorldGeneratorApi in the `plugins` folder of your server. Once you start or restart the server (not reload!), your plugins will be active.

If you have installed Multiverse, you can type the following command to enter your world:

`/mv create world_name_here normal -g Pancake`

Here, `Pancake` must be the name of your plugin, as supplied in the `plugin.yml` file. So if you changed the name there, also change it here. You can now teleport to this world (use `/mv tp world_name_here`) and see your world generator.

If you have not installed Multiverse, *and/or* if you want to modify one of the default worlds, you'll need to edit the `bukkit.yml` file. Add the following at the end of the file:

```yml
worlds:
  world:
    generator: Pancake
```

If your default world isn't simply called `world` (so if you have changed the name in the `server.properties` file), you need to change `world` in this file as well.

If you restart your server, any new chunks in the default world should consist of flat terrain.

![Example terrain](images/Your-first-world-generator.jpg)  
*Example terrain. Note that the ground is completely flat. You may of course spawn in a different biome, so the terrain may look different on your server.*
