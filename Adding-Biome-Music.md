This guide demonstrates how to add music to certain biomes.

# Adding Music

To add music to a biome, use the event "biome.(modid).(biomeid)"

For example, to add the "Banjo" song to a vanilla forest biome:

`biome.minecraft.forest=Banjo`

This should be compatible with modded biomes too, but results may vary between mods - get in touch if you have issues.

# Overrides

In some cases, you might want a biome's music to override game events. For example, by default, music added to the Deep Dark or other underground biomes will never play because it gets overridden by the "underground" and "deepUnderground" game events. If you want music to play in these biomes, use the override system below.

By adding ".override(event)" to the end of a biome in ambience.properties, it's music will take priority over that game event.

For example, the following will play the "Chillout" song in a deep ocean, *even if the player is underwater*.

`biome.minecraft.deep_ocean.overrideUnderwater=Chillout`

You can add as many overrides as you like, one after the other. With the below changes to the example, the Chillout song would continue to play while fishing or during the night.

`biome.minecraft.deep_ocean.overrideUnderwater.overrideNight.overrideFishing=Chillout`