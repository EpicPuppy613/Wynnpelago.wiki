

## Logical Level

The "in logic level" is a mechanism to encourage the Archipelago generator to prevent you from having to grind large amounts of levels in sub-optimal locations. The logical level prevents locations that are above the in logic level from being considered in logic until certain conditions are met. These conditions are mostly configurable with the options chosen during .yaml generation.

## Additional Tools & Features

The majority of Wynnpelago features can be configured through the Wynntils config menu. To access the config menu, either use `/wynntils menu` or open the content book and click on "Wynntils Menu", and then click on "Settings" in the bottom left. All Wynnpelago settings are under the "Wynnpelago Integration" feature in the "Uncategorized" category.

### Resync

Should, at any point, a check not be detected as completed even though you did it, Wynnpelago can attempt to scan for completion again. Simply run the command `/wynnpelago resync` and Wynnpelago will scan your content book for completed content. This will only work for content that is only completable once:
* Caves
* Quests
* Mini-Quests
* Secret Discoveries
* Combat Levels

Any repeatable content simply needs to be completed again. If there are any detection issues, please submit an issue or leave a message in the [Wynncraft thread](https://discord.com/channels/731205301247803413/1492950679638118481) on discord.

### Map Tracker

Wynnpelago natively provides a map tracker to keep track of which checks are able to be completed or not. To access it, press 'J' or 'L' (defaults) or click on the "Territory Map" button in the pause menu.

Hovering over a region shows more information about it. Colors are all configurable in the settings. Explanations are below:

Default Color | Description
--- | ---
Dark Gray | Region is not included in the randomizer (level too high)
Gray | Region is not yet unlocked
Red | Region is unlocked, however there is no way to get to it
Magenta | Region is unlocked, and you are able to get to it, however there is nothing that you can complete in the region
Yellow | Region is unlocked, and you are able to get to it, and there is something you can do in the region, however you are at too low of a level
Green | Region is unlocked, and you are able to get to it, and there is something you can currently do in the region
Cyan | Region is unlocked, but you've completed everything there is to do in it
Gold | Region contains the end goal for the randomizer
White | Region is not accessible, and unlocking it could potentially increase your logical level