# Customizing Noise Types
Noise types contain the settings that determine how the map will look when its generated.

## Customizing the Elevation Noise Type
By default, TerraForge comes with a single noise type called elevation. If you want to get a different looking map, you're going to need to either change the settings within the elevation noise type or pass in a custom noise type. We'll focus on changing the elevation noise type for now.

### Creating the Noise Type Dictionary

First, create an empty dictionary.

`elevation = {}`

### Adding the Seed Option
Then, we'll add the seed option. The seed is the main setting that differentiates the generated maps from one another. The seed can be set to any integer.

`elevation = {"seed": 1}`

Below are images of maps where the seeds are different but the rest of the settings are the same.

![biome_map](https://github.com/user-attachments/assets/a956b59e-9a16-4804-bf84-687a5b4d5a54)
![biome_map](https://github.com/user-attachments/assets/edd6c191-5083-47ee-837f-933ab31e828d)


### Adding the Octaves Option
The octaves setting determines how many layers of noise are combined to create the final map. More octaves means more map detail but it can also increase computation time. Octaves can be set to any positive integer.

'elevation = {"seed": 1, "octaves": 5}'

Below are images of maps where the octaves are different but the rest of the settings are the same. Can you tell which one has the higher octaves setting?

![biome_map](https://github.com/user-attachments/assets/295b62eb-1c78-4bf9-bdc8-4ecd4133c4be)
![biome_map](https://github.com/user-attachments/assets/34bb3be6-4311-4930-8137-468687898488)

### Adding Persistence
Persistence controls how much each octave affects the map generation. Lower values cause the map to be smoother while higher values cause the map to be rougher. Persistence can be set to any float that is greater than 0 and less than or equal to 1.

`elevation = {"seed": 1, "octaves: 5", persistence: .5}`

Below are images of maps where the persistence is different but the rest of the settings are the same. Can you tell which one has the lower persistence setting?

![biome_map](https://github.com/user-attachments/assets/a6872cf5-97e4-4a61-b103-5a90a98a4144)
![biome_map](https://github.com/user-attachments/assets/f60bd556-c56e-4700-adc0-de56ed0553c3)

