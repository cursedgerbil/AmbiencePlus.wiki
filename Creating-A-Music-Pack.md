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

# Step 2: The ambience.properties file

Open your ambience.properties file in any text editor you like (I recommend [Notepad++](https://notepad-plus-plus.org/downloads/)).

First, you'll need to add this to the top of the file:

`enabled=true`