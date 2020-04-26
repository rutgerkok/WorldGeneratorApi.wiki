## Permissions
Currently, there is only one permission code: `worldgeneratorapi.command`, which grants access to all commands listed on this page.

## Commands
`/worldgeneratorapi reload` - reloads the world generator for all worlds. Assuming the plugins that hook into WorldGeneratorApi have been coded correctly (i.e. executing all initialization logic in the `WorldGeneratorApi.createCustomGenerator(...)` method or during the `WorldGeneratorInitEvent`), this will reload the configuration files of all plugins hooking into `WorldGeneratorApi`.

`/worldgeneratorapi get [world] [biome] <property>` - gets the current value of some world generation property. For example, `/worldgeneratorapi get minecraft:taiga minecraft:temperature` gets the temperature of the Taiga biome.

`/worldgeneratorapi set [world] [biome] <property>` - updates some world generation property. This value is temporary, and will be reset upon `/worldgeneratorapi reload` or on server restart. There are quite a few caveats here:

* Not every property can be changed. Many of the native properties of Minecraft cannot be changed. You will get an error if you are attempting to do this.
* Biome-specific values override world-specific values, which override the global default value. So if you change some value for a specific world, then that value could be ignored because there is some biome-specific value active that overrides this setting.
* However, not every setting is biome-specific. In that case, setting a biome-specific value does nothing.
* If a plugin saves its configuration file on server shutdown, then any values changed using this command *will* actually persist. Saving configuration files on server shutdown is something that plugins should never do anyways: doing this means that any changes made to the configuration files while the server is running, are lost upon server restart.