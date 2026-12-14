This page details how to setup up Wynnpelago. Make sure to follow all steps for a complete setup.

## 1. Client Setup

Wynnpelago is a mod for the Fabric mod loader. The recommended way to install is to use either [Modrinth App](https://modrinth.com/app) or [Prism Launcher](https://prismlauncher.org/) and download the [Wynnpelago Modpack](https://modrinth.com/modpack/wynnpelago-modpack).

### Modrinth App

1. Click on "New instance"
2. Search for "Wynnpelago Modpack"
3. Click on "Wynnpelago Modpack" in the search results
4. Launch the instance
5. Click on the "W" button on the title screen to join Wynncraft

### Prism Launcher

1. Click on "Add Instance"
2. On the left, click on "Modrinth"
3. Search for "Wynnpelago Modpack"
4. Select it, then click "OK" in the bottom right
4. Launch the instance
5. Click on the "W" button on the title screen to join Wynncraft

### Manual Install

If you do not want to use either of the launchers mentioned above, or you do not want to use the modpack, you can manually install the mod. The rest of this section assumes you already know what you're doing in this case.

Wynnpelago is for Minecraft 1.21.11 and Fabric loader v0.19.1+. You will need to install both Fabric API, and Wynntils as dependencies.

## 2. Wynncraft Guild

Wynnpelago relies on being in a Wynncraft guild to function properly. **Any Wynncraft guild works, you do not need to be in a specific one.** Guild membership is tied to your Minecraft account, so if you are already in a guild, you can safely skip this section. Otherwise, follow one of the two methods below:

### Join the Wynnpelago Guild

Wynnpelago provides a guild on Wynncraft that is open for anyone to join. To recieve an invite, leave a message in the [Wynnpelago discord thread](https://discord.com/channels/731205301247803413/1492950679638118481) with your Minecraft username. Once someone has invited you, join the guild in-game with `/guild join APgg`.

### Create a Guild

Wynncraft guilds are very easy to create, having very low requirements. A completely new player to Wynncraft should be able to make on in under an hour of playing.

Creating a Wynncraft guild requires combat level 5 and 4 emerald blocks (= 256 emeralds). If you've played Wynncraft before, there is a very high chance that you already have everything needed. Otherwise, create a new character and (optionally) follow the tutorial. Simply play the game for a bit until you reach level 5 and have 256 emeralds.

The NPC to create a guild can be found to the right of the main street in Ragni (x: -835, z: -1531).

## 3. Archipelago Setup

The contents of this step depend on what kind of player you are:

* [You are new to Archipelago and playing **solo**](#solo-setup)
* [You are new to Archipelago and **someone else** is hosting](#player-setup)
* [You already know what you're doing with Archipelago](#experienced-setup)

In any case, a more detailed setup guide for Archipelago itself can be found on the [Archipelago setup guide](https://archipelago.gg/tutorial/Archipelago/setup_en).

Hosting a game is outside of the scope of this guide. More info can be found in the general Archipelago setup guide linked above.

### Solo Setup

Running a solo Archipelago consists of two main steps: generating a .yaml, and then uploading it to archipelago.gg.

1. Install the [Archipelago software](https://archipelago.gg/tutorial/Archipelago/setup_en#installing-the-archipelago-software) if it is not already
2. Import the [Wynncraft APWorld](https://github.com/EpicPuppy613/Wynncraft-APWorld/releases/latest)
    1. Download `wynncraft.apworld` from the link above
    2. Open Archipelago Launcher
    3. Install APWorld using the .apworld file you downloaded earlier
3. Create a .yaml using the options creator
    1. Open Archipelago Launcher
    2. Open Options Creator from the launcher
    3. Choose Wynncraft from the list of games on the left
    4. Fill out desired options and generate the .yaml
    5. Additional info about each option can be seen by hovering over them
4. Generate the multiworld
    1. Ensure that the Archipelago `Players` directory is empty except for your single .yaml
    2. In the Archipelago Launcher, launch Generate
5. Upload the multiworld
    1. Go to https://archipelago.gg/uploads
    2. Upload the .zip
    3. Click on Create New Room
    4. Save the room link, as rooms automatically shut down after 2 hours of inactivity (your progress will be saved)

### Player Setup

The host of the multiworld you are playing in will mostly likely ask for a .yaml file. To generate a .yaml file, follow these steps:

1. Install the [Archipelago software](https://archipelago.gg/tutorial/Archipelago/setup_en#installing-the-archipelago-software) if it is not already
2. Import the [Wynncraft APWorld](https://github.com/EpicPuppy613/Wynncraft-APWorld/releases/latest)
    1. Download `wynncraft.apworld` from the link above
    2. Open Archipelago Launcher
    3. Import APWorld using the .apworld file you downloaded earlier
3. Create a .yaml using the options creator
    1. Open Archipelago Launcher
    2. Open Options Creator from the launcher
    3. Choose Wynncraft from the list of games on the left
    4. Fill out desired options and generate the .yaml
    5. Additional info about each option can be seen by hovering over them

Once the Archipelago starts, the host will probably send you a link to the Archipelago room, which then has the address to connect to on it.

### Experienced Setup

The APWorld can be found at https://github.com/EpicPuppy613/Wynncraft-APWorld/releases/latest. This assumes you know how to handle the rest.

## 4. Connecting to Archipelago

1. Log in to Wynncraft
2. Create a new character to play on
    1. This is not technically required, but very highly recommended. If you are starting an Archipelago on an existing character, use `/wynnpelago resync` after connecting.
    2. The recommended way to play is with an ironman character, however this is not required.
3. Connect to the multiworld using `/archipelago connect`
    1. For example, if the IP of the Archipelago server is `archipelago.gg:45678` and your slot name is called `epicpuppy`, run the command `/archipelago connect archipelago.gg 45678 epicpuppy`
    2. If the server has no password (most likely the case), leave password blank
4. The main tracker menu can be opened with "J" by default, more information is in the linked page below

## 5. Further Reading

An important overview of some additional Wynnpelago features can be found [here](https://github.com/EpicPuppy613/Wynnpelago/wiki/Additional-Features).
