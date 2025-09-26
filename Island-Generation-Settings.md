# Island Generation Settings
Falloff, a setting that helps shape the map into island-like terrain, was covered on the [Customizing Noise Types](https://github.com/BriannaLadson/TerraForge/wiki/Customizing-Noise-Types) page. TerraForge has some more settings that work in tandem with the falloff setting that you can tweak to get the desired island maps.

## Number of Islands
You can set the number of islands you want to generate by using the **num_islands** setting. Value has to be a positive integer. The default value is 1.

```
generator = TerraForge(
     num_islands = 3,
)
```

Below are two maps. One has a **num_islands** of 3 and the other has a **num_islands** of 6 (Technically, there's 7 islands. Its not always exact due to all of TerraForge's different settings).

![biome_map](https://github.com/user-attachments/assets/1bd86673-7373-4516-9bce-ea9adb3e261c)
![biome_map](https://github.com/user-attachments/assets/f04e26d7-3ccb-4898-9db8-344d7a3d7e71)

***
## Island Spread
Island spread determines how much each island can spread across the map. Lower values create smaller, more isolated islands. Larger values created larger islands that are more likely to overlap. The value has to be a float that is greater than or equal to 0. Default value is 0.3. 

```
generator = TerraForge(
     island_spread = 0.1,
)
```

The map on the left has an **island_spread** of 0.1 and the map on the right has an **island_spread** of 0.5.

![biome_map](https://github.com/user-attachments/assets/7e867bc2-fb0a-4c19-bc07-d37c0211b7c2)
![biome_map](https://github.com/user-attachments/assets/4813d046-891b-497c-915b-c0fda19c791c)

***
## Minimum Island Spacing
Minimum island spacing forces islands to be have a minimum amount of pixels between them. Valid values include None, or an integer that's equal to or greater than 0. Default value is None (it'll use 15% of the map size for the spacing).

```
generator = TerraForge(
     min_island_spacing = 100,
)
```
The map on the left has a **min_island_spacing** of 100 and the map on the right as a **min_island_spacing** of 190.

![biome_map](https://github.com/user-attachments/assets/b00c5636-682a-4d10-89bb-26089d51ac77)
![biome_map](https://github.com/user-attachments/assets/3187da75-11a8-491a-ba89-141402bf4a55)
