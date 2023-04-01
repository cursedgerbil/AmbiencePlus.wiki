Porting music packs from the original Ambience mod is simple but requires a few changes.

# Replacing event.Nether and event.End

If your old music pack contains event.Nether and event.End, you should replace them with primarytag.is_hot/nether and primarytag.is_cold/end respectively.

# Redefining biome names

Biome and primarytag names are different in newer versions of Minecraft, so make sure to update them to their new names. Links to lists of primarytags are available [here](https://github.com/cursedgerbil/AmbiencePlus/wiki/Adding-Biome-Tag-Music), while a list of biome names is available [here](https://minecraft.fandom.com/wiki/Biome#Biome_IDs). Make sure to add the minecraft / forge / other modid prefixs too!

e.g `biome.RoofedForest -> biome.minecraft.dark_forest`

# Overrides

Add overrides if you wish, as that feature is not present in the original mod. More info [here](https://github.com/cursedgerbil/AmbiencePlus/wiki/Adding-Biome-Music#Overrides)