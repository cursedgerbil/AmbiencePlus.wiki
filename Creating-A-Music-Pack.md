This guide will take you through the process of creating a music pack for Ambience. Since it details the entire music pack process, you can also use this guide for troubleshooting a faulty pack.

If you struggle to understand specific parts of the guide, I recommend you to download one of the mod's sample music packs [here](https://github.com/cursedgerbil/AmbiencePlus/wiki) and use it's ambience.properties as a guideline.

A guide is available [here](https://github.com/cursedgerbil/AmbiencePlus/wiki/Porting-A-Music-Pack) for updating packs for the original mod to this port.

# A Brief Explanation On How Music Packs Work

When the game starts, the mod loads a music pack from the "ambience_music" folder. Music packs are comprised of two parts - first, an ambience.properties file, which defines what songs the pack should play at what times, and second, a songs folder containing all the songs in the pack in mp3 format.

# Step 1: File Structure Setup

Create a folder for your music pack anywhere you like. Inside this folder, create another folder called "ambience_music". Inside *that* folder, you'll need two things - another folder called "songs", and a file called "ambience.properties".

If that's confusing, your folder structure should look like this:

- My Music Pack
    - ambience_music
        - songs
            - ExampleSong.mp3 file
        - ambience.properties file

# Step 2: Songs

You can place all the songs you wish to use in your music pack inside your 'songs' folder. These songs should be in .mp3 format (use an online converter to convert them to mp3 if they aren't). The song files can be named whatever you like - but remember their names, as you'll need them in the ambience.properties file.

# Step 3: The ambience.properties file

Open your ambience.properties file in any text editor you like (I recommend [Notepad++](https://notepad-plus-plus.org/downloads/)).

## enabled flag

First, you'll need to add this to the top of the file:

`enabled=true`

This tells the mod that this music pack is currently enabled. If you wanted the game to ignore your music pack for whatever reason, you would set this to `enabled=false`.

## Mapping Songs to Events

Now you can finally begin adding songs to different events!

To add songs to a specific game event, add the following to your file:

`(event type).(event).(any extra info)=Song1Name,Song2Name,Song3Name`

For example, if I want the song "Melody" to play while fishing, I would add:

`event.fishing=Melody`

(Don't include the '.mp3' when adding songs)

You **MUST** include a song attached to "event.generic" for the mod to fall back on if no other songs are available, or you risk a crash. More information [here](https://github.com/cursedgerbil/AmbiencePlus/wiki/Game-Events#eventGeneric).
Context on what to put for each of these is found below.

## Events and Event Types

Ambience has four different event types you can take advantage of.

- event - This eventtype contains specific game events that activate under certain conditions, such as "event.night" or "event.boss". A list of game events is available [here](https://github.com/cursedgerbil/AmbiencePlus/wiki/Game-Events)
- biome - This eventtype allows you to add songs to specific biomes. Follow [this](https://github.com/cursedgerbil/AmbiencePlus/wiki/Adding-Biome-Music) guide for more information.
- primarytag - This eventtype allows you to add songs to certain *types* of biomes, such as hot biomes or mountain biomes, using biome tags. Go [here](https://github.com/cursedgerbil/AmbiencePlus/wiki/Adding-Biome-Tag-Music) for more information.
- secondarytag - This is exactly the same as primarytag, but primarytag takes priority (see below).

These are listed by priority. For example, game events always take precedence over everything else, so if you're fishing in a forest biome, the game will play fishing music, not forest music (the biome music guide has a way around this if you wish). Similarly, primarytag songs will take priority over secondarytag songs.

## Adding Multiple Songs to One Event

When you add songs to a certain event, you can add as many songs as you like, separating each by a comma. The game will randomly shuffle through these songs when the event is active.

For example, if I wanted the game to shuffle between the songs "Crescendo", "Waltz", and "Tune" during the night, I would add:

`event.night=Crescendo,Waltz,Tune`


Finished! Now you can load up the game and your music pack should work.