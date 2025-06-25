# Customizing Noise Types
Noise types contain the settings that determine how the map will look when its generated.

## Customizing the Elevation Noise Type
By default, TerraForge comes with a single noise type called elevation. If you want to get a different looking map, you're going to need to either change the settings within the elevation noise type or pass in a custom noise type. We'll focus on changing the elevation noise type for now.

### Creating the Noise Type Dictionary

First, create an empty dictionary.

`elevation = {}`

### Adding the Seed
Then, we'll add the seed option. The seed is the main setting that differentiates the generated maps from one another. The seed can be set to any integer.

`elevation = {"seed": 1}`

Below are images of maps where the seeds are different but the rest of the settings are the same.

![biome_map](https://github.com/user-attachments/assets/a956b59e-9a16-4804-bf84-687a5b4d5a54)
![biome_map](https://github.com/user-attachments/assets/edd6c191-5083-47ee-837f-933ab31e828d)


### Adding Octaves 
The octaves setting determines how many layers of noise are combined to create the final map. More octaves means more map detail but it can also increase computation time. Octaves can be set to any positive integer.

`elevation = {"seed": 1, "octaves": 5}`

Below are images of maps where the octaves are different but the rest of the settings are the same. Can you tell which one has the higher octaves setting?

![biome_map](https://github.com/user-attachments/assets/295b62eb-1c78-4bf9-bdc8-4ecd4133c4be)
![biome_map](https://github.com/user-attachments/assets/34bb3be6-4311-4930-8137-468687898488)

### Adding Persistence
Persistence controls how much each octave affects the map generation. Lower values cause the map to be smoother while higher values cause the map to be rougher. Persistence can be set to any float that is greater than 0 and less than or equal to 1.

`elevation = {"seed": 1, "octaves": 5, "persistence": .5}`

Below are images of maps where the persistence is different but the rest of the settings are the same. Can you tell which one has the lower persistence setting?

![biome_map](https://github.com/user-attachments/assets/a6872cf5-97e4-4a61-b103-5a90a98a4144)
![biome_map](https://github.com/user-attachments/assets/f60bd556-c56e-4700-adc0-de56ed0553c3)

### Adding Lacunarity
Lacunarity controls how quickly detail increases as you add more octaves. Lower values cause the map to have smoother, more natural patterns. High values cause the map to have chaotic, scattered patterns. Lacunarity can be any float that is greater than 0 but you may find that floats that are equal to or greater than 1 are better.

`elevation = {"seed": 1, "octaves": 5, "persistence": .5, "lacunarity": 2}`

Below are images of maps where the lacunarity is different but the rest of the settings are the same. Can you tell which one has the higher lacunarity setting?

![biome_map](https://github.com/user-attachments/assets/f6debab5-4770-458b-b58f-2375de18fdda)
![biome_map](https://github.com/user-attachments/assets/0e5e42e8-1b07-47f2-8eb6-4ca9cfbbc267)

### Adding the Min/Max Colors
Along with the biome map, a noise type map is generated for each noise type. By default, the elevation noise type uses black (#000000) for when the elevation is 0 on the map and white (#FFFFFF) for when its 1. Everything in between is varying shades of gray.

When creating a noise type, you'll need to pass in a min_color for when its 0 and a max_color for when its 1.

`elevation = {"seed": 1, "octaves": 5, "persistence": .5, "lacunarity": 2, "min_color": "#1a1a2e", "max_color": "#e94560"}`

Below are images of elevation maps where the min/max colors are different but the rest of the settings are the same.

![elevation_map](https://github.com/user-attachments/assets/64d262eb-7251-47d5-815b-5b95d0988040)
![elevation_map](https://github.com/user-attachments/assets/a5ecd6b3-a03b-43d9-a14f-b4009f735cb4)

### Adding Falloff
After the noise map is generated, a falloff can be applied to reduce noise values toward the edges of the map while keeping the center values higher. This effect is useful for creating island-like terrain where elevation drops off near the borders.

To set the falloff option, start with adding an empty dictionary.

```
falloff = {}
```

Next, set the type of falloff to use. The only option available right now is the radial.


```
falloff = {
     "type": "radial",
}
```

Finally, set how strong you want the falloff to be. It has to be a float between 0 and 1. Setting it to 0 disables the falloff.

```
falloff = {
     "type": "radial",
     "strength": .5,
}
```

Here it is added to the elevation noise type.

```
elevation = {
     "seed": 1, 
     "octaves": 5, 
     "persistence": .5, 
     "lacunarity": 2, 
     "min_color": "#1a1a2e", 
     "max_color": "#e94560",
     "falloff": {
          "type": "radial",
          "strength": .5,
     }
}
```
Below are images where the falloff is different but the rest of the settings are the same.

![biome_map](https://github.com/user-attachments/assets/a5e44df1-ba87-4db9-b25a-7c6f6abab768)
![biome_map](https://github.com/user-attachments/assets/1b67813d-41f4-40a3-a725-40dc20b9dc23)
![biome_map](https://github.com/user-attachments/assets/0c809fd1-86d3-41f8-9a45-20733b0ff73b)
***

### Adding Zoom
Zoom determines how zoomed in/out the map is. Counterintuitively, higher numbers decrease zoom and lower numbers increase it. Zoom can be set to any positive float.

```
elevation = {
     "seed": 1, 
     "octaves": 5, 
     "persistence": .5, 
     "lacunarity": 2, 
     "min_color": "#1a1a2e", 
     "max_color": "#e94560",
     "falloff": {
          "type": "radial",
          "strength": .5,
     },
     "zoom": 1,
}
```

Below are images of maps where the zoom is different but the rest of the settings are the same. Can you tell which one has the lower zoom value?

![biome_map](https://github.com/user-attachments/assets/078f13e8-7b8a-47f7-8d59-ef40e662538c)
![biome_map](https://github.com/user-attachments/assets/00b6cc17-b95e-4b45-9f38-ae233d645c07)
***

### Adding the Elevation Noise Type to TerraForge
The final step is to add the elevation noise type to TerraForge.

Create a dictionary that's going to store the noise type.

`noise_types = {}`

Add the elevation noise type to the dictionary.

`noise_types = {"elevation": elevation}`

Pass the noise_types into an instance of TerraForge.

`generator = TerraForge(noise_types=noise_types)`

Now whenever you call the instance's .generate method, it'll use the noise types you passed in to generate the map.

***

## Adding Custom Noise Types
Adding custom noise types is the same exact process as changing the elevation noise type.
1. Create a dictionary that will store the settings
2. Configure the seed, octaves, persistence, lacunarity, and falloff parameters
3. Set a min_color and max_color
4. Create a noise types dictionary and store the settings dictionary
5. Pass the noise types dictionary into the TerraForge instance

You can add as many noise types as you want. Elevation, rainfall/moisture, and temperature are commonly used to generate biome maps. 