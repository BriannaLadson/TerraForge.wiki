# Customizing Biomes
Biomes determine how each part of the map is colored and classified, allowing you to shape the look and feel of your world. Each biome is assigned based on one or more noise values, which are defined by the noise type settings.

***

## Before Customizing Biomes
Before creating new biomes, you should have your noise types setup. You're going to be using the keys inside of the noise type dictionary that you're passing into TerraForge.

For this example, I'll be using the following noise type.
```
elevation = {
     "seed": 0,
     "octaves": 10,
     "persistence": .5,
     "lacunarity": 2,
     "min_color": "#000000",
     "max_color": "#b3e0ff",
     "falloff": {
          "type": "radial",
          "strength": 0,
     }
     "zoom": 1,
     "redistribution": 2,
}
		
noise_types = {
     "elevation": elevation,
}
```
***
### Creating the Biome Dictionary
The first thing you want to do is create a dictionary that's going to store the biome settings.

```
frozen_ocean = {}
snowy_plains = {}
glacial_peaks = {}
```

***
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
***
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
          "elevation": (0.0, 0.3),
     },
}
snowy_plains = {
     "color": "#6e7f88",
     "rules": {
          "elevation": (0.3, 0.6),
     },
}
glacial_peaks = {
     "color": "#8fa3b4",
     "rules": {
          "elevation": (0.6, 1.0),
     },
}
```
This is what a biome dictionary would look like if you were using multiple noise types.
```
glacial_peaks = {
     "color": "#8fa3b4",
     "rules": {
          "elevation": (0.6, 1.0),
          "moisture": (0, .3),
          "temperature": (0, .1),
     },
```

***
### How Biome Matching Works
When TerraForge assigns biomes, it evaluates the biome list in order.

For each tile:
1. TerraForge checks each biome’s rules
2. If all rules match, that biome is assigned
3. The algorithm stops at the first match

That means biome order matters. If two biomes overlap, whichever appears first in your biomes list wins.

If a tile doesn’t match any biome rule, TerraForge assigns a fallback color:
* The fallback is the first biome’s color (if biomes exist)
* Otherwise, it falls back to #000000

Tip: If you want a predictable fallback, put a “default” biome first with very broad rules.

***
### Optional IDs and Names
Biomes can include optional metadata fields:
* **id** _(string, optional)_: a unique identifier you can use in your own systems (saving/loading, gameplay logic, etc.)
* **name** _(string, optional)_: a display name for UI or debugging

```
frozen_ocean = {
     "id": "frozen_ocean",
     "name": "Frozen Ocean",
     "color": "#3b5b6d",
     "rules": {
          "elevation": (0.0, 0.3),
     },
}
```
If **id** is provided, it must be unique across all biomes (TerraForge validates this when importing presets).

***
### Adding the Biomes to TerraForge
The final step is to add the biomes to TerraForge.

Create a list that's going to store the biomes.

`biomes = []`

Add the biomes to the list.
```
biomes = [
     frozen_ocean,
     snowy_plains,
     glacial_peaks,
]
```
Pass the biomes into an instance of TerraForge, along with the noise_types dictionary, if you created one.

`generator = TerraForge(noise_types=noise_types, biomes=biomes)`

Now whenever you call the instance's .generate method, it'll use your customized biomes to to build the map.

With these settings, you've created a basic snowy biome setup — and you can expand this even further using multiple noise types!

***
### Getting a Tile's Biome Color
After generating a map, you can query the biome color at a tile position using:

```
color = generator.tile_color(x, y)
```

Notes:
* **tile_color()** only works after biomes have been assigned (i.e., after **generate()** or **generate_noise()** runs).
* Coordinates wrap automatically using modulo, so negative or out-of-range positions still work.

```
generator = TerraForge(noise_types=noise_types, biomes=biomes)
generator.generate()

print(generator.tile_color(10, 15))     # "#6e7f88" for example
print(generator.tile_color(-1, 0))      # wraps around
```