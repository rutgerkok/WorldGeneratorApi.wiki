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

    @Override
    public ImmutableSet<Biome> getStructureBiomes() {
        return ImmutableSet.of(Biome.DESERT);
    }

}
```

The `getStructureBiomes` method defines in what biomes structures (like strongholds, villages and desert temples) can generate.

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

Method 2 is to register your biome generator as a custom world generator. In this way, server admins have to edit the `bukkit.yml` file to set your plugin as the world generator (or use a multiworld plugin). You can only have one such world generator activated per world. When using this method, you are required to supply a `BaseTerrainGenerator`, see [this tutorial|Your first world generator]. To use method 2, use the following code:

```java
public class YourMainClass extends JavaPlugin {
    @Override
    public ChunkGenerator getDefaultWorldGenerator(String worldName, String id) {
        return WorldGeneratorApi.getInstance(this, 0, 6).createCustomGenerator(world, generator -> {
            // Do other modifications to the world generator here
            // If you don't want to change the terrain here, use method 1 (see previous code snippet)
            generator.setBaseTerrainGenerator(...); // or setBaseNoiseGenerator

            // The following line injects the biome generator to the world
            generator.setBiomeGenerator(new YourBiomeGenerator())

            this.getLogger().info("Enabled your biome generator for world \"" + worldName + "\"");
        });
    }
}
```

## Bulding a "real" biome generator
This biome generator is of course a bit boring, so we would like to return different results depending on the coordinate. One caveat here is that the given x, y and z coordinates are **scaled down by a factor of 4**. So when Minecraft wants to know the biome at x=112, it will ask the biome generator for a biome at x=112/4=28.

To ensure terrain generation is deterministic, the function must always, given the same coordinates, return the same biome. So if the biome at (x, y, z) = (145, 18, 245) was once `Biome.DESERT`, it must always remain `Biome.DESERT`.

Now there are two possible paths that you can continue. Either you create a biome generator from scratch, or you modify the existing vanilla biome generator. First, we will find out how to modify the vanilla biome generator and then we'll create our custom biome generator from scratch.

## Modifying the vanilla biome generator
Besides the `WorldGenerator.setBiomeGenerator` method, there's also a `WorldGenerator.getBiomeGenerator` method. Before any plugin called `setBiomeGenerator`, this returns the default vanilla biome generator for that world. We can use this to our advantage: we can store this biome generator and build on top of it. In this example, we replace the desert hills by forest hills, so that we end up with small forests in the deserts:

```java
        BiomeGenerator vanillaBiomeGenerator = worldGenerator.getBiomeGenerator();
        worldGenerator.setBiomeGenerator(new BiomeGenerator() {

            @Override
            public Biome getZoomedOutBiome(int x, int y, int z) {
                // The actual biome replacement method
                Biome biome = vanillaBiomeGenerator.getZoomedOutBiome(x, y, z);
                if (biome == Biome.DESERT_HILLS) {
                    return Biome.FOREST_HILLS;
                }
                return biome;
            }

            @Override
            public ImmutableSet<Biome> getStructureBiomes() {
                // Need to add this, otherwise structures will not be allowed anywhere
                return vanillaBiomeGenerator.getStructureBiomes();
            }
        });
```

Smarter modifications are possible. To give some examples, you can replace all biomes with snowy variants near the `(x = 0, z = 0)` coordinates, or you can make wider rivers by returning `Biome.RIVER` if vanilla would generate a river at `x + 1`, `x - 1`, `z + 1` or `z - 1`.

## Creating a biome generator from scratch

If you want total freedom over the biome generator, then you'll need to write your own!

Minecraft generates biomes using fractals. It starts at a very large scale and defines the continents. Then it starts zooming in, and defines the climate zones. After more zooming in, individual biomes are defined. Rivers are placed at the border of the biomes. An example fractal biome generator can be found [over here](https://github.com/valoeghese/FractalBiomeGeneration); you could try to adapt this and make it work with WorldGeneratorApi.

A simpler approach is to use three 2D noise generators: one for humidity, one height and one for temperature. You can then decide on the biome based on the outcome of this noise generator. For example, low height and low temperature results in a frozen ocean, but high temperature and high height in desert hills. This is roughly how [Minecraft Beta worked](https://minecraft.gamepedia.com/File:BiomesGraph.png). Interestingly, in Minecraft 1.16 (the update where biomes were added to the Nether) Mojang decided to revive this biome generator for the Nether biomes.

This is the approach we're going to use.  If you're not familiar with noise generators, you should have a quick look at the [[Creating hilly terrain]]-tutorial: it covers how to use them and how to scale them on the x, y and z axis.

Since we also want to make it configurable, we have to write quite a lot of code. We will need a class for the biome generator, one for the configuration and one main class. Let's start with the biome generator class:

```java
import org.bukkit.block.Biome;
import org.bukkit.util.noise.SimplexNoiseGenerator;

import nl.rutgerkok.worldgeneratorapi.BiomeGenerator;
import nl.rutgerkok.worldgeneratorapi.WorldRef;

public class YourBiomeGenerator implements BiomeGenerator {

    private final YourConfig config;
    private final WorldRef world;
    private final SimplexNoiseGenerator temperatureNoise;
    private final SimplexNoiseGenerator humidityNoise;
    private final SimplexNoiseGenerator heightNoise;

    public YourBiomeGenerator(WorldRef world, YourConfig config) {
        // Initialize biome generator - store the world and config object
        this.world = world;
        this.config = config;

        // Build noise generators based on various config settings
        this.temperatureNoise = new SimplexNoiseGenerator(config.seed.get(world));
        this.humidityNoise = new SimplexNoiseGenerator(config.seed.get(world) + 1);
        this.heightNoise = new SimplexNoiseGenerator(config.seed.get(world) + 2);
    }

    @Override
    public Biome getZoomedOutBiome(int x, int y, int z) {
        // Read out current config values (note that you can temporarily update them using /worldgeneratorapi set <worldname> <propertyname> <value>)
        float temperatureNoiseScale = config.temperatureNoiseScale.get(world);
        float humidityNoiseScale = config.humidityNoiseScale.get(world);
        float heightNoiseScale = config.heightNoiseScale.get(world);

        // Determine the temperature, humidity and height based on these settings and the noise generators
        double temperature = this.temperatureNoise.noise(x / temperatureNoiseScale, z / temperatureNoiseScale);
        double humidity = this.humidityNoise.noise(x / humidityNoiseScale, z / humidityNoiseScale);
        double height = this.heightNoise.noise(x / heightNoiseScale, z / heightNoiseScale);

        // Determine the biome based on the temperature, humidity and height
        return getBiome(temperature, humidity, height);
    }

    private Biome getBiome(double temperature, double humidity, double height) {
        // WARNING - giant function to determine the biome based on temperature, humidity and height

        if (temperature < -0.5) {
            // Frozen
            if (humidity < 0) {
                // Frozen and dry
                if (height < -0.5) {
                    return Biome.FROZEN_OCEAN;
                } else if (height < 0.3) {
                    return Biome.SNOWY_TUNDRA;
                } else {
                    return Biome.SNOWY_MOUNTAINS;
                }
            } else {
                // Frozen and wet
                if (height < -0.5) {
                    return Biome.FROZEN_OCEAN;
                } else if (height < 0.3) {
                    return Biome.SNOWY_TAIGA;
                } else {
                    return Biome.SNOWY_TAIGA_MOUNTAINS;
                }
            }
        } else if (temperature < 0) {
            // Cold
            if (humidity < 0) {
                // Cold and dry
                if (height < -0.5) {
                    return Biome.COLD_OCEAN;
                } else if (height < 0.3) {
                    return Biome.MOUNTAIN_EDGE;
                } else {
                    return Biome.MOUNTAINS;
                }
            } else {
                // Cold and wet
                if (height < -0.5) {
                    return Biome.COLD_OCEAN;
                } else if (height < 0.8) {
                    return Biome.TAIGA;
                } else {
                    return Biome.TAIGA_MOUNTAINS;
                }
            }
        } else if (temperature < 0.5) {
            // Normal
            if (humidity < 0) {
                // Normal and dry
                if (height < -0.5) {
                    return Biome.OCEAN;
                } else if (height < 0.3) {
                    return Biome.PLAINS;
                } else {
                    return Biome.WOODED_HILLS;
                }
            } else {
                // Normal and wet
                if (height < -0.5) {
                    return Biome.OCEAN;
                } else if (height < 0.3) {
                    return Biome.BIRCH_FOREST;
                } else {
                    return Biome.TALL_BIRCH_HILLS;
                }
            }
        } else {
            // Hot
            if (humidity < 0) {
                // Hot and dry
                if (height < -0.5) {
                    return Biome.DESERT_LAKES;
                } else if (height < 0.3) {
                    return Biome.DESERT;
                } else {
                    return Biome.DESERT_HILLS;
                }
            } else {
                // Hot and wet
                if (height < -0.5) {
                    return Biome.OCEAN;
                } else if (height < 0.3) {
                    return Biome.JUNGLE;
                } else {
                    return Biome.JUNGLE_HILLS;
                }
            }
        }

       @Override
        public ImmutableSet<Biome> getStructureBiomes() {
            // Allows structures (villages, strongholds) in all vanilla overworld biomes
            return ImmutableSet.copyOf(VANILLA_OVERWORLD_STRUCTURE_BIOMES);
        }
    }

}
```

The configuration class `YourConfig` would look like this:

```java
import org.bukkit.NamespacedKey;
import org.bukkit.configuration.file.FileConfiguration;
import org.bukkit.plugin.Plugin;

import nl.rutgerkok.worldgeneratorapi.WorldRef;
import nl.rutgerkok.worldgeneratorapi.property.FloatProperty;
import nl.rutgerkok.worldgeneratorapi.property.Property;
import nl.rutgerkok.worldgeneratorapi.property.PropertyRegistry;

public class YourConfig {
    // Constants for the names of the settings
    private static final String ENABLED = "enabled";
    private static final String TEMPERATURE_NOISE_SCALE = "temperature_noise_scale";
    private static final String HUMIDITY_NOISE_SCALE = "humidity_noise_scale";
    private static final String HEIGHT_NOISE_SCALE = "height_noise_scale";

    // The actual settings
    public final Property<Boolean> isEnabled;
    public final Property<Long> seed;
    public final FloatProperty temperatureNoiseScale;
    public final FloatProperty humidityNoiseScale;
    public final FloatProperty heightNoiseScale;

    public YourConfig(Plugin plugin, PropertyRegistry registry) {
        // The constructor initializes the default settings
        seed = registry.getProperty(PropertyRegistry.WORLD_SEED, 0L);
        isEnabled = registry.getProperty(new NamespacedKey(plugin, ENABLED), true);
        temperatureNoiseScale = registry.getFloat(new NamespacedKey(plugin, TEMPERATURE_NOISE_SCALE), 100);
        humidityNoiseScale = registry.getFloat(new NamespacedKey(plugin, HUMIDITY_NOISE_SCALE), 100);
        heightNoiseScale = registry.getFloat(new NamespacedKey(plugin, HEIGHT_NOISE_SCALE), 60);
    }

    public void readConfig(WorldRef world, FileConfiguration fileConfiguration) {
        // This method reads all the settings for a world
        isEnabled.setWorldDefault(world, fileConfiguration.getBoolean(ENABLED, isEnabled.get(world)));
        temperatureNoiseScale.setWorldDefault(world,
                (float) fileConfiguration.getDouble(TEMPERATURE_NOISE_SCALE, temperatureNoiseScale.get(world)));
        humidityNoiseScale.setWorldDefault(world,
                (float) fileConfiguration.getDouble(HUMIDITY_NOISE_SCALE, humidityNoiseScale.get(world)));
        heightNoiseScale.setWorldDefault(world,
                (float) fileConfiguration.getDouble(HEIGHT_NOISE_SCALE, heightNoiseScale.get(world)));
    }

    public void writeConfig(WorldRef world, FileConfiguration fileConfiguration) {
        // This method writes all the settings for a world
        fileConfiguration.set(ENABLED, isEnabled.get(world));
        fileConfiguration.set(TEMPERATURE_NOISE_SCALE, temperatureNoiseScale.get(world));
        fileConfiguration.set(HUMIDITY_NOISE_SCALE, humidityNoiseScale.get(world));
        fileConfiguration.set(HEIGHT_NOISE_SCALE, heightNoiseScale.get(world));
    }
}
```

Next, we create a main plugin class that puts these two classes into action:

```
import java.io.File;
import java.io.IOException;
import java.util.logging.Level;

import org.bukkit.configuration.file.YamlConfiguration;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;

import nl.rutgerkok.worldgeneratorapi.WorldGenerator;
import nl.rutgerkok.worldgeneratorapi.WorldGeneratorApi;
import nl.rutgerkok.worldgeneratorapi.WorldRef;
import nl.rutgerkok.worldgeneratorapi.event.WorldGeneratorInitEvent;

public class YourMainClass extends JavaPlugin implements Listener {

    private YourConfig yourConfig;

    @Override
    public void onEnable() {
        yourConfig = new YourConfig(this, WorldGeneratorApi.getInstance(this, 0, 6).getPropertyRegistry());

        // Listen to events - don't forget this :)
        getServer().getPluginManager().registerEvents(this, this);
    }

    @EventHandler
    public void onWorldGeneratorInit(WorldGeneratorInitEvent event) {
        WorldRef world = WorldRef.of(event.getWorld());

        // Read the config file for this world
        File configFile = new File(getDataFolder(), world.getName() + ".yml");
        YamlConfiguration configYaml = YamlConfiguration.loadConfiguration(configFile);
        yourConfig.readConfig(world, configYaml);

        // Modify the world generator
        if (yourConfig.isEnabled.get(world)) {
            WorldGenerator generator = event.getWorldGenerator();
            generator.setBiomeGenerator(new YourBiomeGenerator(world, yourConfig));
            getLogger().info("Replaced the biome generator for world \"" + world.getName() + "\"");
        }

        // Save the configuration file
        yourConfig.writeConfig(world, configYaml);
        try {
            configYaml.save(configFile);
        } catch (IOException e) {
            getLogger().log(Level.SEVERE, "Failed to save configuration file for world \"" + world.getName() + "\"", e);
        }
    }

}
```

Pfew, that should be everything! Note that the biome generator is only injected if the world has been enabled in the settings. You now have a biome generator that generates quite a few biomes:

![Image showing a biome transition from snow to jungle](images/Biome-transition.jpg)

The transition shown in this image is a bit sudden, so you might want to increase the `temperature_noise_scale` setting (in the file `plugins/YourPluginName/your_world_name.yml`)...

To improve this biome generator, you could add more biomes (swamp, mesa, etc.), change the thresholds of existing biomes, or even try to come up with a completely new biome placement method.