This page contains a list of all game events you can add music to. These are sorted by priority - so if multiple events are active at once, the event higher up the list will take priority.

If you don't add music to an event, that event will be completely ignored and won't take priority over anything.

(Just to be clear - the order in which game events are specified in your ambience.properties file does not matter in any way or affect priority).

# event.mainMenu

This event plays when not currently connected to a server / world.

# event.credits

This event plays during the end credits sequence after defeating the Ender Dragon.

# event.boss

This event plays when a boss bar is currently shown on screen.

You can add additional parameters after copies of this event to have specific music for specific boss events.
Instead of `event.boss=Warzone`, adding `event.boss.entity.minecraft.wither=Warzone` to your properties file will play the Warzone song for just the Wither and not all bosses.
Use 'entity.(modid).(entityid)' for entities, and 'event.minecraft.raid' for village raids.

These copies for specific bosses take priority over the generic boss event.

# event.dying

This event plays when your health is below 7 (3.5 hearts).

# event.horde

This event plays when there are at least 5 monsters within a 32x32 area centered on the player.

# event.fishing

This event plays when the player is fishing.

# event.pumpkinHead

This event plays whilst wearing a pumpkin on your head.

# event.minecart

This event plays while in a minecart.

# event.boat

This event plays while in a boat.

# event.horse

This event plays while riding a horse.

# event.pig

This event plays while riding a pig.

# event.underwater

This event plays whilst underwater.

# event.deepUnderground

This event plays when at Y level -15 or lower.

# event.underground

This event plays when at Y level 55 or lower.

# event.rain

This event plays when it is raining.

# event.highUp

This event plays when at Y level 128 or higher.

# event.night

This event plays at nighttime.

# event.villageNight

This event plays at nighttime in a village.

# event.village

This event plays whilst in a village.

# event.generic

This event is special - when no events or biomes with music attached to them are currently in effect, the mod will fall back onto the songs listed here. You **MUST** have a song attached to this event or you risk your music pack crashing the game.