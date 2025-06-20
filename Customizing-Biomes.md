# Customizing Biomes
Biomes determine how each part of the map is colored and classified, allowing you to shape the look and feel of your world. Each biome is assigned based on one or more noise values, which are defined by the noise type settings.

## Before Customizing Biomes
Before creating new biomes, you should have your noise types setup. You're going to be using the keys inside of noise type dictionary that you're passing into TerraForge.

For this example, I'll be using the following noise type.
```
elevation = {
     "seed": 0,
     "octaves": 10,
     "persistence": .5,
     "lacunarity": 2,
     "min_color": "#000000",
     "max_color": "#b3e0ff",
}
		
noise_types = {
     "elevation": elevation,
}
```
### Creating the Biome Dictionary
The first thing you want to do is create a dictionary that's going to store the biome settings.

```
frozen_ocean = {}
snowy_plains = {}
glacial_peaks = {}
```
### Adding Color
The color option determines what color the biome will be on the biome map image that's generated.

```
frozen_ocean = {
     "color": "#3b5b6d",
}
snowy_plains = {
     "color": "#6e7f88",
}
glacial_peaks = {
     "color": "#8fa3b4",
}
```
Below are biome map images using the biome colors.

![biome_map](https://github.com/user-attachments/assets/1a3c8354-8b90-4beb-853d-815f94ef83c8)
![biome_map](https://github.com/user-attachments/assets/893c8cd2-707b-46cc-943a-9c24ce3c4a07)

### Adding the Noise Type Rules
The rules option is a dictionary where each key corresponds to a noise type defined in the noise_types dictionary passed into TerraForge. Each value is a tuple containing the minimum and maximum values (between 0 and 1) that the noise must fall within for the biome to be applied to a specific map position.

If all the noise values at a map position fall within the specified ranges, that biome is assigned to that position.

```
noise_types = {
     "elevation": elevation,
}

frozen_ocean = {
     "color": "#3b5b6d",
     "rules": {
          "elevation": (0, .3),
     },
}
snowy_plains = {
     "color": "#6e7f88",
     "rules": {
          "elevation": (.3, .6),
     },
}
glacial_peaks = {
     "color": "#8fa3b4",
     "rules": {
          "elevation": (.6, 1),
     },
}
```