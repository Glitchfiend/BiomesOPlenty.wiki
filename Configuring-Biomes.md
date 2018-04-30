# PLEASE READ

**To disable biomes, you can change their IDs in biome_ids.json to -1.  Specific features like poison ivy, quicksand, thorns, and so on, can also be disabled in the world creation customization menu when you go to create a new world.  Simply click Customize below the world type button, and go to the 3rd page.**

## Example config files
[Disable gems in BoP biomes](https://raw.githubusercontent.com/Glitchfiend/BiomesOPlenty/master/config%20examples/Remove%20Gems.zip)

## Getting Started
Please note that configuring biomes intended for advanced users who are experienced with Forge, understand the JSON syntax and are able to recognise the context surrounding certain options (i.e. when certain options can and cannot be used). This may seem like a given, but there will be some who wish to simply change a certain setting without recognising the logic behind what they need to do, and consequently complain when their setup doesn't work. 

Default files with preset configurations can be found in `/config/biomesoplenty/biomes/defaults/`.  These will list all generator options for those biomes, and give you a starting point on how biome configurations are formatted.  **HOWEVER, you are not intended to edit the default files.**

Instead, what you want to do is copy the default file into `/config/biomesoplenty/biomes/`, and **remove ALL values that you do not intend to change**.  If you leave any default values in the config file, you will be given an error when trying to load the game.

Additional errors will be displayed within the log on startup should the mod have any difficulties loading a given config file. This is mentioned to provide reassurance that you won't have to pray that any of your changes work if you've made a minor mistake. Instead, GSON (the tool which is responsible for reading the config files) will usually provide information on what it believes the error is. 

## Basic Data Structure
All biomes have a generic set of properties which can be configured. Specific property names must be used in order to modify these properties. Below is a list of these names, their data types, and a brief description of what they do. 

| Type | Property Name | Description | 
|  --- |      ---      |     ---     |
| Block State | `topBlock` | The block state for the blocks which cover the ground in a biome. E.g. Grass |
| Block State | `fillerBlock` | The block state for the blocks underneath the top layer. E.g. Dirt |
| Block State | `seaFloorBlock` | The block state for blocks underneath large bodies of water. E.g. Mud |
| Float | `averageHeight` | The average y coordinate for a biome to generate at. |
| Float | `variationBelow` | The variation in blocks below the average height. |
| Float | `variationAbove` | The variation in blocks above the average height. |
| Float | `temperature` | The temperature of a biome generally between -0.5 and 2.0 |
| Float | `rainfall` | The humidity of a biome from 0.0 to 1.0 |
| Integer | `color` | The colour of this biome seen in mapping tools, expressed in the decimal colour representation |
| Integer | `waterColorMultiplier` | The colour of the water in this biome, expressed in the decimal colour representation |
| Boolean | `enableRain` | A toggle for allowing rain in this biome |
| Boolean | `enableSnow` | A toggle for allowing snow in this biome |
| Integer | `skyColor` | The colour of the sky in this biome, expressed in the decimal colour representation |
| Boolean | `hasBiomeEssence` | A toggle for whether biome essence used by the Biome Radar can be dropped for this biome  |
| Boolean | `canSpawnInBiome` | A toggle for allowing the player to spawn in this biome  |
| Boolean | `canGenerateVillages` | A toggle for allowing the generation of villages in this biome |
| Boolean | `canGenerateRivers` | A toggle for allowing the generation of rivers in this biome |
| String | `beachBiomeLocation` | The string biome id of beaches adjacent to this biome. Allows for `null` to disable beach generation.  |
| Weight |  `weights` | Contains properties to configure the weight of this biome in each of the available climates |
| Object | `generators` | Contains various nested objects determining the properties of generation features in a biome. E.g. flowers, trees, grasses etc. |
| Array | `entities` | Contains entries for all of the entities which can spawn in this biome. This includes their weights along with min and max group counts. |

## Block State Format
Block states can be expressed using the following data structure:

    {
        "block": "<domain>:<block_id>", 
        "properties":   
         {   
            "property1": "value1",   
            "property2": "value2"   
         }   
    }    

## Weights Format
The following is an example of a weights configuration. Properties do not need to be included for every possible climate, however this example shows this to provide a list of their names.

    {
        "ice_cap": 5,
        "tundra": 2,
        "boreal": 7,
        "cold_swamp": 3,
        "wet_temperate": 5,
        "dry_temperate": 10,
        "cool_temperate": 9,
        "warm_temperate": 4,
        "hot_swamp": 4,
        "tropical": 8,
        "mediteranean": 6,
        "savanna": 6,
        "hot_desert": 7,
        "wasteland": 1
    }

## Entity Spawn Format
The following is an example of the entity spawn format. Entity names are case insensitive and contain no spaces or underscores. A dot is used as a mod delimiter (e.g. `biomesoplenty.wasp`). Additional entries can be made to tweak/add spawns for different entities. Suitable values for `creatureType` depending on the entity to be spawned are `MONSTER`, `CREATURE`, `AMBIENT` and `WATER_CREATURE`.

    [
        {
            "name": "biomesoplenty.wasp",
            "creatureType": "MONSTER",
            "weight": 5,
            "minGroupCount": 50,
            "maxGroupCount": 100
        },
        {
            "name": "sheep",
            "creatureType": "CREATURE",
            "weight": 5,
            "minGroupCount": 2,
            "maxGroupCount": 5
        },
        {
            "name": "squid",
            "creatureType": "WATER_CREATURE",
            "weight": 5,
            "minGroupCount": 8,
            "maxGroupCount": 10
        }
    ]