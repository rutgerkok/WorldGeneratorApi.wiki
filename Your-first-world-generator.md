This tutorial assumes you have some basic knowledge in creating a Bukkit plugin. You should be able to create a Bukkit plugin that adds a command named `/hi`, that simply prints "Hello!" when executed. If not, please head over to the [Plugin Tutorial](https://bukkit.gamepedia.com/Plugin_Tutorial) page at the Bukkit wiki.

> * This tutorial can be edited by anyone, you just need a (free) Github account. So if you want to improve it, please do!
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
depend: [WorldGeneratorApi]
```

This `plugin.yml` file creates a plugin named `Pancake`, with the main class `PancakeMain` placed in the package `your.package.here`. Feel free to change the names. The plugin is set to load at `startup`, so before the worlds are active. That is necessary: if your plugin would be loaded after the initial terrain had generated, it would be useless! The plugin is also set to depend on `WorldGeneratorApi`. This is necessary, as otherwise you risk the chance that your plugin is loaded before `WorldGeneratorApi` is active (which would make your plugin crash). It also gives the server admin a nice error message if they forgot to install `WorldGeneratorApi`.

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

## Creating a bedrock generator
Ok, let's add some code. First, we create a new class called `PancakeGenerator`:

```java
// PancakeGenerator.java
package your.package.here;

import org.bukkit.Material;

import nl.rutgerkok.worldgeneratorapi.BaseChunkGenerator;

public class PancakeGenerator implements BaseChunkGenerator {

    @Override
    public void setBlocksInChunk(GeneratingChunk chunk) {
        chunk.getBlocksForChunk().setRegion(0, 0, 0, 16, 1, 16, Material.BEDROCK);
    }

}
```

You'll probably see an error about the interface `BaseChunkGenerator` missing. Add `WorldGeneratorApi` in the same way as you added the Bukkit API, and everything should be fine. If you're using Maven or Gradle, see this page: [[Dependency and repository information]].

The method `setBlocksInChunk` will be called once for every chunk that is generated. The chunk starts out completely empty. We fill the complete bottom layer (`y = 0`) of the chunk with bedrock.

We're not done yet. To actually use this bedrock terrain generator, we first need to tell the server it exists. That is done by updating the `PancakeMain` class. Update the file so that it now looks like this:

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
        this.getLogger().info("Enabled the Pancake world generator for world \"" + worldName + "\"");
        return WorldGeneratorApi // (1)
                .getInstance(this, 0, 1) // (2)
                .buildTerrainGenerator(WorldRef.ofName(worldName), world -> new PancakeGenerator()) // (3)
                .create(); // (4)
    }
    // End of addition to class

}
```

We see a new method called `getDefaultWorldGenerator`. It is very similar to `onEnable`, except it is called once for every world, instead of just once for the whole server. You can still add an `onEnable` method if your plugin needs to do other things besides terrain generation (like listening for events), but for now we won't need an `onEnable` method.

The method starts by logging a message. This should be nothing new for you. (Except maybe that some plugin tutorials still use the ancient `Logger.getLogger("Minecraft")` instead of `this.getLogger()`. The nice thing about the logger returned by `this.getLogger()` instead of `Logger.getLogger("Minecraft")` is that your messages automatically get prefixed with the name of your plugin.)

Then, at the line marked with `(1)`, we access the `WorldGeneratorApi` class. At `(2)`, we ask for API version 0.1 or newer. If WorldGeneratorApi ever becomes incompatible with this version, it will print a warning. At `(3)`, we start building our own terrain generator. We do that by providing our `PancakeGenerator` class. The `world ->` part of the class may seem strange to you: it is a so-called lambda construct. Its also not really important, just leave the line as-is and you won't run into problems. At `(4)`, we finish creating the terrain generator and return it.

## Running the plugin
You can now compile your plugin, and place both the JAR files of your plugin and WorldGeneratorApi in the `plugins` folder of your server. Once you start or restart the server (not reload!), your plugins will be active.

If you have installed Multiverse, you can type the following command to enter your world:

`/mv create world_name_here normal -g Pancake`

Here, `Pancake` must be the name of your plugin, as supplied in the `plugin.yml` file. So if you changed the name there, also change it here. You can now teleport to this world (use `/mv tp world_name_here`) and see your world genreator.

If you have not installed Multiverse, *and/or* if you want to modify one of the defautl worlds, you'll need to edit the `bukkit.yml` file. Add the following at the end of the file:

```yml
worlds:
  world:
    generator: Pancake
```

If your default world isn't simply called `world` (so if you have changed the name in the `server.properties` file), you need to change `world` in this file as well.

If you restart your server, any new chunks in the default world should consist of just a layer of bedrock.

## Exercises
* If you add the following line of code to the `setBlocksInChunk` method in the `PancakeGenerator` class:

      chunk.getBlocksForChunk().setRegion(0, 1, 0, 16, 3, 16, Material.DIRT);

  then two layers of dirt will be placed above the bedrock: from y = 1 (inclusive) to y = 3 (exclusive). Can you cange this to generate five layers of dirt instead? And can you add another layer of grass on top of it?
* If you add the following line of code at the start of the `setBlocksInChunk` method in the `PancakeGenerator` class, then you know what biome is placed in the center of the chunk.

      Biome biome = chunk.getBiomesForChunk().getBiome(7, 7);

  Can you use this to generate sand instead of grass and dirt in the desert biome?
* Check out the other methods in the `GeneratingChunk` class. Find out how to generate some special terrain at `chunk x == 0` and `chunk z == 0`.
