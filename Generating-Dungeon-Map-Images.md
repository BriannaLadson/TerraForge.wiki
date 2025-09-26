# Generating Dungeon Map Images
If you need a .png image of each level of the dungeon map or specific levels, you can create them by using DungeonForge's **.export_dungeon_map_images()** method.

```
generator = DungeonForge()

dungeon_map = generator.generate()

generator.export_dungeon_map_images()
```

![dungeon_level_0](https://github.com/user-attachments/assets/91f576ed-2f62-4489-ab3a-4bfd07619608)
![dungeon_level_1](https://github.com/user-attachments/assets/9bed3bb6-4b3b-450f-92cc-711c97e403cf)
![dungeon_level_2](https://github.com/user-attachments/assets/070b2b3b-3b47-47ee-aec5-5eabb048aa14)

***
## Setting the Output Directory
By default, the generated dungeon map images are saved in the same directory as the **dungeonforge.py**. You can change this by passing the **output_dir** parameter into the **.export_dungeon_map_images()** method.

```
generator.export_dungeon_map_images(
     output_dir="maps",
)
```
***
## Setting What Dungeon Levels to Generate Images For
Images for the dungeon map are created on a per level basis but you can control what levels to generate images for by using the **levels** parameter. Setting it to **None** or **"all"** causes images to be generated for all dungeon levels. You can specify what levels to generate images for by passing in the level indices as a list.
```
generator.export_dungeon_map_images(
     levels=[0, 2], # Generates images for the Level 1 and Level 3.
)
```
***
## Setting the Tile Colors
Floors (0), walls (1), upstairs (2), and downstairs (3) are represented in code with integers. They are drawn on dungeon map images as tiles with a specific color, which is stored in a dictionary.

```
default_tile_colors = {
     self.FLOOR: (255, 255, 255), # White
     self.WALL: (0, 0, 0), # Black
     self.UP: (0, 255, 0), # Green
     self.DOWN: (255, 0, 0), # Red
}
```

You can change these colors by passing in your dictionary using the **tile_colors** parameter.

```
new_colors = {
     0: "#F6C0D0", # Floor
     1: "#485665", # Wall
     2: "#D0A5C0", # Up
     3: "#8E7C93", # Down
}

generator.export_dungeon_map_images(
     tile_colors=new_colors
)
```

The map on the left uses the default colors while the map on the right uses the new colors.

![dungeon_level_0](https://github.com/user-attachments/assets/c97c1faa-57bc-4f9f-a434-c6119afc4a1d)
![dungeon_level_1](https://github.com/user-attachments/assets/753e60cf-7917-4efa-a037-4248d58414b0)
