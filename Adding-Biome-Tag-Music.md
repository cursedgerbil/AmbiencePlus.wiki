You can add music to specific biome tags using the following example:

`primarytag.forge.is_water=Classic`

This will play the Classic song in any biome with the "is_water" tag.

You can find all vanilla Minecraft biome tags [here](https://minecraft.fandom.com/wiki/Tag#Biomes), and all Forge biome tags [here](https://github.com/MinecraftForge/MinecraftForge/tree/1.19.x/src/generated/resources/data/forge/tags/worldgen/biome).

Here's another example that plays the Moody song in any biome with the "is_hot/nether" tag (a.k.a all vanilla Nether biomes).

`primarytag.forge.is_hot/nether=Moody`

Biome tag music is prioritised from top to bottom. If a biome matches multiple tags in your file, the topmost tag will be the one that music is played for.

