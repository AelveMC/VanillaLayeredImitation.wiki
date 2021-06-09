My attempt at imitating the default overworld with the 1.16+ custom generation tools.

Can be used in both **1.16** and **1.17**

Despite my best efforts this will not be a perfect recreation. The vanilla_layered system is simply too complicated compared to the multi_noise system.
Aspects such as rarity, distribution, and consistency of biomes may not be ideal.
With this in mind, I hope this is convincing enough for the purposes of adding custom biomes onto the vanilla biome set.

When adding new biomes some things to keep in mind for noise values:
- NOTE 1: The following names are completely arbitrary and have no meaning inside the game.
- NOTE 2: When adding new biomes make sure your values aren't conflicting with the current ones - this is just how multi_noise works

> "temperature" and "humidity" are the main way of controlling where in relation to the other biomes the new one will generate. Almost all land biomes fall on this 2D grid. An exception is jungles, which use altitude.

> "altitude" mostly controls oceans. It is also used for some islands and the jungle.

> "weirdness" controls coastlines and rivers. Each biome on the grid alternates in an on/off pattern of 0.9,0.11 weirdness to mitigate straight lines on biome borders. When adding a biome check to see what biome it is next to and use the other value. All rivers lie on a weirdness value of 0.1 to allow them to connect..

>"offset" has no common features. Use this to make biomes smaller and rarer.


## Installation
To add it to a new world, simply drop it under the "Data Packs" option.
To add it to an existing world, put it in your datapacks folder, then restart your world. The "/reload" command does not work.

You can get to this dimension with the "/execute in custom:overworld_multi run tp ~ ~ ~" command
