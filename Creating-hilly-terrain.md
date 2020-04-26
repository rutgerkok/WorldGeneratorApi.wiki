# *under construction*

```java
package your.package.here;

import org.bukkit.util.noise.SimplexNoiseGenerator;

import nl.rutgerkok.worldgeneratorapi.BaseNoiseGenerator;
import nl.rutgerkok.worldgeneratorapi.BiomeGenerator;
import nl.rutgerkok.worldgeneratorapi.WorldRef;

public class YourNoiseGenerator implements BaseNoiseGenerator {

    private final SimplexNoiseGenerator mainNoiseGenerator;

    public YourNoiseGenerator(YourConfig config, WorldRef world) {
        this.mainNoiseGenerator = new SimplexNoiseGenerator(config.seed.get(world));
    }

    @Override
    public void getNoise(BiomeGenerator biomeGenerator, double[] buffer, int x, int z) {
        for (int y = 0; y < buffer.length; y++) {
            double noise = this.mainNoiseGenerator.noise(x, y, z);
            int heightOffset = -y + 8;
            buffer[y] = noise + heightOffset;
        }
    }

}
```
