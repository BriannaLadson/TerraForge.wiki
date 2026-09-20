# How to Build a Procedural RPG World in Python Tkinter

![Image](https://cdn-images-1.medium.com/max/800/1*VpaSVp_J6E7o9nPmcZBHrA.png)

---

## Introduction

In this guide, you’ll use the TerraForge library to generate a procedural RPG world using Python and Tkinter.

The world includes an overworld map.

<img width="1920" height="1080" alt="1_9Ny3zJrO7SSh0-4xnnPHlQ" src="https://github.com/user-attachments/assets/000be389-50ba-4467-b555-99040bf8c1ab" />

You can enter an overworld tile into a local map.

![Image](https://cdn-images-1.medium.com/max/800/1*Is5R2I3zoC8zf1eZS1J65Q.gif)

Some local maps contain towns.

![Image](https://cdn-images-1.medium.com/max/800/1*jqwYSgXo4v468_FCdSZYmg.gif)

Others contain multi-level dungeons.

![Image](https://cdn-images-1.medium.com/max/800/1*POF86usKmdJ116U6z6Zn1Q.gif)

---

## Installing Dependencies

In order to complete this project, you will need to install [**TerraForge**](https://pypi.org/project/terraforge-core/), along with its dependencies.

Enter the following into your command prompt:

```
pip install noise numpy pillow terraforge-core --upgrade
```

---

## Complete Code

This is a relatively long tutorial so here’s the complete code. As long as you’ve installed the dependencies, everything should run fine.

Its also available at the bottom of the article.

**main.py**

```
from tkinter import *

import screens
import entities

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.title("Procedural Game World")
  self.state("zoomed")
  
  self.game = entities.Game()
  
  self.bindings = {
     "<Up>": "north",
     "<Down>": "south",
     "<Left>": "west",
     "<Right>": "east",
     "8": "north",
     "7": "northwest",
     "9": "northeast",
     "4": "west",
     "6": "east",
     "1": "southwest",
     "2": "south",
     "3": "southeast",
     "5": "in",
    }
  
if __name__ == "__main__":
 root = Root()
 
 root.play_screen = screens.PlayScreen(root)
 root.play_screen.display()
 
 root.mainloop()
```

**screens.py**

```
from tkinter import *
from tkinter import ttk

import widgets

class Screen(ttk.Frame):
 def __init__(self, root):
  super().__init__(root)
  self.root = root
  
 def display(self):
  self.pack(fill=BOTH, expand=1)
  
 def hide(self):
  self.pack_forget()
  
class PlayScreen(Screen):
 def __init__(self, root):
  super().__init__(root)
  
  self.game = game = root.game
  self.player = game.player
  
  self.location_var = StringVar(value=f"Location: {game.get_player_location()}")
  
  location_lbl = ttk.Label(self, textvariable=self.location_var, anchor="center")
  location_lbl.pack(fill=X)
  
  self.tile_map = tile_map = widgets.TileMap(self, game)
  self.tile_map.pack(fill=BOTH, expand=1)
  
  root.bind("<+>", tile_map.zoom_in)
  root.bind("<minus>", tile_map.zoom_out)
  
  for key, direction in root.bindings.items():
   root.bind(
    key,
    lambda event, direction=direction: self.move(direction)
   )
   
 def move(self, direction):
  self.game.move_player(direction)
  
  self.update_screen()
  
 def update_screen(self):
  self.location_var.set(f"Location: {self.game.get_player_location()}")
  
  self.tile_map.update_map()
```

**widgets.py**

```
from tkinter import *
from terraforge import *

import entities

class TileMap(Canvas):
 def __init__(self, parent, game):
  super().__init__(
   parent,
   highlightbackground="black",
   highlightthickness=2,
  )
  
  self.game = game
  self.player = game.player
  
  self.generator = game.current_map_generator
  
  self.min_tiles = 11
  self.max_tiles = 51
  
  self.map_size = 11
  
  self.tiles = []
  
  self.location_items = []
  
  self.building_items = []
  
  self.bind("<Configure>", self.update_map)
  
 def update_map(self, event=None):
  self.update_idletasks()
  
  self.generator = self.game.current_map_generator
  
  self.draw_tiles()
  
  self.draw_buildings()
  
  self.draw_locations()
  
  self.draw_player()
  
 def draw_tiles(self):
  width = self.winfo_width()
  height = self.winfo_height()
  
  tile_width = width / self.map_size
  tile_height = height / self.map_size
  
  if not self.tiles:
   self.delete("tile")
   
   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tile = self.create_rectangle(
      0, 0,
      0, 0,
      tags="tile",
      outline="black",
      width=2,
     )
     
     row.append(tile)
     
    self.tiles.append(row)
    
  half = self.map_size // 2
  
  px, py = self.game.get_player_coordinates()
  
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = px - half + sx
    wy = py - half + sy
    
    if isinstance(self.generator, TerraForge):    
     wx %= self.generator.map_size
     wy %= self.generator.map_size
     
     color = self.generator.tile_color(wx, wy)
     
    else:
     if (0 <= wx < self.generator.map_size and 0 <= wy < self.generator.map_size):
      color = self.generator.tile_color(wx, wy)
     else:
      color = "black"
    
    x0 = sx * tile_width
    y0 = sy * tile_height
    
    rect = self.tiles[sy][sx]
    
    self.coords(
     rect,
     x0, y0,
     x0 + tile_width, y0 + tile_height,
    )
    
    self.itemconfigure(rect, fill=color)
    
 def draw_player(self):
  tile_width = self.winfo_width() / self.map_size
  tile_height = self.winfo_height() / self.map_size
    
  center = self.map_size // 2

  cx = (center + 0.5) * tile_width
  cy = (center + 0.5) * tile_height
  
  font = (
   "TkDefaultFont",
   int(min(tile_width, tile_height) * 0.5),
   "bold",
  )
  
  if not hasattr(self, "player_item"):
   self.player_item = self.create_text(
    cx, cy,
    text="@",
    font=font,
   )
   
  else:
   self.coords(self.player_item, cx, cy)
   
   self.itemconfig(self.player_item, font=font)
   
  self.tag_raise(self.player_item)
    
 def draw_locations(self):
  for item in self.location_items:
   self.delete(item)
   
  self.location_items = []
  
  if not isinstance(self.generator, TerraForge):
   return
   
  tile_width = self.winfo_width() / self.map_size
  tile_height = self.winfo_height() / self.map_size
  
  half = self.map_size // 2
  
  px, py = self.game.get_player_coordinates()
  
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = (px - half + sx) % self.generator.map_size
    wy = (py - half + sy) % self.generator.map_size
    
    location = self.game.location_map[wy][wx]
    
    if location is None:
     continue
     
    item = self.create_text(
     (sx + 0.5) * tile_width,
     (sy + 0.5) * tile_height,
     text = location.char,
     fill= location.char_color,
     font = ("TkDefaultFont", int(min(tile_width, tile_height) * 0.5), "bold")
    )
    
    self.location_items.append(item)
    
    self.tag_raise(item)
    
 def draw_buildings(self):
  for item in self.building_items:
   self.delete(item)
   
  self.building_items = []
  
  if not hasattr(self.generator, "buildings"):
   return
   
  tile_width = self.winfo_width() / self.map_size
  tile_height = self.winfo_height() / self.map_size
  
  half = self.map_size // 2
  
  px, py = self.game.get_player_coordinates()
  
  for building in self.generator.buildings:
   screen_x = building["x"] - px + half
   screen_y = building["y"] - py + half
   
   width = building["width"]
   height = building["height"]
   
   right_edge = screen_x + width
   bottom_edge = screen_y + height
   
   if (right_edge <= 0
    or bottom_edge <=0
    or screen_x >= self.map_size
    or screen_y >= self.map_size
   ):
    continue
    
   building_item = self.create_rectangle(
    screen_x * tile_width,
    screen_y * tile_height,
    (screen_x + width) * tile_width,
    (screen_y + height) * tile_height,
    fill=building["color"],
    outline="black",
    width=2,
   )
   
   self.building_items.append(building_item)
   
   door_x, door_y = building["door"]
   
   door_screen_x = door_x - px + half
   door_screen_y = door_y - py + half
   
   if (
    0 <= door_screen_x < self.map_size
    and 0 <= door_screen_y < self.map_size
   ):
    door_item = self.create_rectangle(
     door_screen_x * tile_width,
     door_screen_y * tile_height,
     (door_screen_x + 1) * tile_width,
     (door_screen_y + 1) * tile_height,
     fill=self.generator.door_color,
     outline="black",
     width=1,
    )
    
    self.building_items.append(door_item)
    
 def zoom_in(self, event=None):
  self.map_size = max(self.min_tiles, self.map_size - 2)
  
  self.tiles = []
  
  self.update_map()
  
 def zoom_out(self, event=None):
  self.map_size = min(self.max_tiles, self.map_size + 2)
  
  self.tiles = []
  
  self.update_map()
```

**entities.py**

```
from terraforge import *
import random
import numpy as np

class Game:
 directions = {
  "north": (0, -1),
  "northwest": (-1, -1),
  "northeast": (1, -1),
  "south": (0, 1),
  "southwest": (-1, 1),
  "southeast": (1, 1),
  "west": (-1, 0),
  "east": (1, 0),
 }
 
 def __init__(self):
  self.overworld_generator = TerraForge()
  self.overworld_generator.generate_noise()
  
  self.overworld_map_size = self.overworld_generator.map_size
  
  self.current_map_generator = self.overworld_generator
  
  self.location_map = np.full(
   (self.overworld_map_size, self.overworld_map_size),
   None,
   dtype=object,
  )
  
  self.town_quantity = 50
  self.dungeon_quantity = 50
  
  self.generate_locations(Town, self.town_quantity)
  self.generate_locations(Dungeon, self.dungeon_quantity)
  
  self.player = Player()
  self.randomize_overworld_coordinates()
  
 def randomize_overworld_coordinates(self):
  self.player.gx = random.randint(0, self.overworld_map_size - 1)
  self.player.gy = random.randint(0, self.overworld_map_size - 1)
  
 def get_player_location(self):
  player = self.player
  
  location = self.location_map[player.gy][player.gx]
  
  name = location.name if location else "Wilderness"
  
  if player.lx == None:
   return f"{name} ({player.gx}, {player.gy})"
   
  else:
   return f"{name} ({player.lx}, {player.ly}, {player.lz})"
   
 def get_player_coordinates(self):
  if isinstance(self.current_map_generator, TerraForge):
   return self.player.gx, self.player.gy
   
  return self.player.lx, self.player.ly
  
 def move_player(self, direction):
  if direction == "in":
   if self.player.lx is None:
    self.enter_local_map()
    
   elif isinstance(self.local_generator, DungeonMapGenerator):
    self.use_dungeon_stairs()
    
   else:
    self.exit_local_map()
    
  elif self.player.lx is None:
   self.move_player_overworld(direction)
   
  else:
   self.move_player_local(direction)
  
 def move_player_overworld(self, direction):
  player = self.player
  
  dx, dy = self.directions[direction]
  
  player.gx += dx
  player.gy += dy
  
  player.gx %= self.overworld_map_size
  player.gy %= self.overworld_map_size
  
  player.last_overworld_direction = direction

 def enter_local_map(self):
  player = self.player
  
  seed = player.gy * self.overworld_map_size + player.gx + 1
  
  biome_color = self.overworld_generator.tile_color(
   player.gx,
   player.gy,
  )
  
  location = self.location_map[player.gy][player.gx]
  if isinstance(location, Town):
   self.local_generator = TownMapGenerator(biome_color, seed)
   
  elif isinstance(location, Dungeon):
   self.local_generator = DungeonMapGenerator(seed)
  
  else:
   self.local_generator = LocalMapGenerator(biome_color, seed)
   
  if isinstance(self.local_generator, DungeonMapGenerator):
   player.lx, player.ly = self.local_generator.entrance
   player.lz = 0
   
  else:
   size = self.local_generator.map_size
   
   mid = size // 2
   
   entrances = {
    "north": (mid, size - 1),
    "northwest": (size - 1, size - 1),
    "northeast": (0, size - 1),
    "south": (mid, 0),
    "southwest": (size - 1, 0),
    "southeast": (0, 0),
    "west": (size - 1, mid),
    "east": (0, mid),
   }
   
   player.lx, player.ly = entrances.get(player.last_overworld_direction, (mid, mid))
   
   player.lx, player.ly = self.local_generator.get_nearest_walkable_tile(player.lx, player.ly)
   
   player.lz = 0
  
  self.current_map_generator = self.local_generator

 def move_player_local(self, direction):
  dx, dy = self.directions[direction]
  
  player = self.player
  
  x = player.lx + dx
  y = player.ly + dy
  
  if not self.local_generator.validate_coordinates(x, y):
   self.exit_local_map()
  
  elif self.local_generator.is_walkable(x, y):
   player.lx = x
   player.ly = y
   
 def exit_local_map(self):
  self.current_map_generator = self.overworld_generator
  
  self.player.lx = self.player.ly = self.player.lz = None
  
 def generate_locations(self, location_class, quantity):
  for number in range(1, quantity + 1):
   gx = random.randint(0, self.overworld_map_size - 1)
   gy = random.randint(0, self.overworld_map_size - 1)
   
   if self.location_map[gy][gx] is None:
    self.location_map[gy][gx] = location_class(gx, gy, number)
   
 def use_dungeon_stairs(self):
  player = self.player
  dungeon = self.local_generator
  
  tile = dungeon.tile_at(player.lx, player.ly)
  
  if tile == DungeonForge.UP:
   if player.lz == 0:
    self.exit_local_map()
   
   else:
    player.lz -= 1
    
    dungeon.set_level(player.lz)
    
  elif tile == DungeonForge.DOWN and player.lz < len(dungeon.map_array) - 1:
   player.lz += 1
   
   dungeon.set_level(player.lz)

class MapGenerator:
 def __init__(self, seed, map_size=100):
  self.seed = seed
  
  self.map_size = map_size
  
 def validate_coordinates(self, x, y):
  if not (0 <= x < self.map_size and 0 <= y < self.map_size):
   return False
   
  return True
  
 def get_nearest_walkable_tile(self, x, y):
  if self.is_walkable(x, y):
   return x, y
   
  for radius in range(1, self.map_size):
   for dy in range(-radius, radius + 1):
    for dx in range(-radius, radius + 1):
     tx = x + dx
     ty = y + dy
     
     if self.validate_coordinates(tx, ty):
      if self.is_walkable(tx, ty):
       return tx, ty
       
  return x, y
  
class LocalMapGenerator(MapGenerator):
 def __init__(self, biome_color, seed, map_size=100):
  super().__init__(seed, map_size)
  
  self.main_color = biome_color
  
  self.wraparound = False
  
  self.map_array = np.full(
   (map_size, map_size),
   biome_color,
   dtype=object,
  )
  
 def tile_color(self, x, y):
  return self.map_array[y][x]
  
 def is_walkable(self, x, y):
  return True
 
class TownMapGenerator(MapGenerator, TownForge):
 def __init__(self, ground_color, seed, map_size=100):
  MapGenerator.__init__(self, seed, map_size)
  
  TownForge.__init__(self, seed=seed, map_size=map_size)
  
  self.ground_color = ground_color
  
  self.map_array = self.generate()
  
 def tile_color(self, x, y):
  tile = self.map_array[y][x]
  
  if tile == TownForge.GROUND:
   return self.ground_color
   
  if tile == TownForge.DOOR:
   return self.door_color
   
  building = self.get_building_at(x, y)
  
  return building["color"] if building else "black"
  
 def is_walkable(self, x, y):
  tile = self.map_array[y][x]
  
  return tile in (
   TownForge.GROUND,
   TownForge.DOOR,
  )
 
class DungeonMapGenerator(MapGenerator, DungeonForge):
 def __init__(self, seed, map_size=100):
  MapGenerator.__init__(self, seed, map_size)
  DungeonForge.__init__(self, seed=seed, level_size=map_size)
  
  self.map_array = self.generate()
  
  self.map_size = self.level_size
  
  self.current_level = 0
  
 def tile_at(self, x, y):
  return self.map_array[self.current_level][y][x]
  
 def tile_color(self, x, y):
  tile = self.tile_at(x, y)
  
  return {
   DungeonForge.FLOOR: "white",
   DungeonForge.WALL: "black",
   DungeonForge.UP: "green",
   DungeonForge.DOWN: "red",
  }[tile]
  
 def is_walkable(self, x, y):
  return self.tile_at(x, y) != DungeonForge.WALL
  
 def set_level(self, level):
  if not 0 <= level < len(self.map_array):
   raise ValueError(f"Dungeon level {level} is out of range.")
   
  self.current_level = level
 
class Location:
 def __init__(self, gx, gy, name, char, char_color):
  self.gx = gx
  self.gy = gy
  
  self.name = name
  
  self.char = char
  self.char_color = char_color
  
class Town(Location):
 def __init__(self, gx, gy, number):
  super().__init__(gx, gy, f"Town {number}", "T", "black")
 
class Dungeon(Location):
 def __init__(self, gx, gy, number):
  super().__init__(gx, gy, f"Dungeon {number}", "D", "black")
 
class Player:
 def __init__(self):
  self.gx = 0
  self.gy = 0
  
  self.lx = None
  self.ly = None
  self.lz = None
  
  self.last_overworld_direction = None
```

---

## Customize Your World

This tutorial uses TerraForge’s default settings, but you can visit the [**TerraForge GitHub repository**](https://github.com/BriannaLadson/TerraForge) to learn how to customize the overworld, towns, and dungeons.

---

## Starter Code

Create a **main.py** file and place the following starter code inside of it.

```
from tkinter import *

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.title("Procedural Game World")
  self.state("zoomed")
  
if __name__ == "__main__":
 root = Root()
 
 root.mainloop()
```

It creates a maximized Tkinter window for the project.

![Image](https://cdn-images-1.medium.com/max/800/1*gocTueLx_mg-AsvRu50F-w.png)

---

## Play Screen

The first thing we’re going to do is create a play screen where everything is going to be displayed.

In a **screens.py** file we’re going to import **tkinter** and **ttk**.

```
from tkinter import *
from tkinter import ttk
```

Then we’re going to create a Screen class that inherits from the ttk.Frame class.

We’ll pass in the Root window as the parent and store it in the root attribute.

```
class Screen(ttk.Frame):
 def __init__(self, root):
  super().__init__(root)
  self.root = root
```

Next, we’ll add methods to display and hide the screen.

```
def display(self):
  self.pack(fill=BOTH, expand=1)
  
 def hide(self):
  self.pack_forget()
```

Now we’ll create the PlayScreen and have it inherit from the Screen class.

```
class PlayScreen(Screen):
 def __init__(self, root):
  super().__init__(root)
```

Inside of **main.py**, we’ll import the **screens** module.

```
import screens
```

Finally, we’ll initialize and display the PlayScreen inside of **main.py** right after we initialize the Root window.

```
root.play_screen = screens.PlayScreen(root)
root.play_screen.display()
```

There won’t be much of a visual difference when you run the code but as long as you don’t see any errors, you can move on to the next section.

---

## Overworld Placement

![Image](https://cdn-images-1.medium.com/max/800/1*Dku9VwyM0_W8_zCmJ9kXtA.png)

Next, we’ll generate the overworld and place the Player on it.

In an **entities.py** file import **TerraForge**, **random**, and **numpy**.

```
from terraforge import *
import random
import numpy as np
```

Then we’ll create a Game class to store the information about the game world. We’ll also go ahead and create the overworld generator and generate the world.

```
class Game:
 def __init__(self):
  self.overworld_generator = TerraForge()
  self.overworld_generator.generate_noise()
```

Next, we’ll store the size of the overworld map as an attribute for later use.

```
  self.overworld_map_size = self.overworld_generator.map_size
```

Each map type is going to have its own generator, and we’ll switch between them as needed. Because of this, we need to keep track of the current map generator. For now, that’s just the overworld generator.

```
self.current_map_generator = self.overworld_generator
```

Then we’ll create a Player class, which will store the Player’s current location. Global x (gx) and global y (gy) represent the Player’s position on the overworld, while local x (lx), local y (ly) and local z (lz) represents local map tiles.

```
class Player:
 def __init__(self):
  self.gx = 0
  self.gy = 0
  
  self.lx = None
  self.ly = None
  self.lz = None
```

Keeping track of the last overworld direction the player moved in will help us determine where to place the player whenever they enter a local map. For example, if the player moved north into a local map, they should be placed on the southern border.

```
  self.last_overworld_direction = None
```

Next, we’ll initialize the Player inside of the Game’s \_\_init\_\_.

```
self.player = Player()
```

We want to randomize the player’s global coordinates so that they can start in a different place each time the code is run. So we’ll create a method that does that.

```
def randomize_overworld_coordinates(self):
  self.player.gx = random.randint(0, self.overworld_map_size - 1)
  self.player.gy = random.randint(0, self.overworld_map_size - 1)
```

Then we’ll call the method right after initializing the Player.

```
  self.randomize_overworld_coordinates()
```

Later, we’ll generate towns and dungeons and store their locations separately from the terrain itself. We’ll create a location_map with the same dimensions as the overworld and initialize every position to None .

```
self.location_map = np.full(
   (self.overworld_map_size, self.overworld_map_size),
   None,
   dtype=object,
  )
```

Now we need to create a method that will give us the name of the overworld tile the Player is currently on. We’ll check if they’re on or inside of a town or dungeon, and get the name. Otherwise the Player is in the wilderness.

```
def get_player_location(self):
  player = self.player
  
  location = self.location_map[player.gy][player.gx]
  
  name = location.name if location else "Wilderness"
  
  if player.lx == None:
   return f"{name} ({player.gx}, {player.gy})"
   
  else:
   return f"{name} ({player.lx}, {player.ly}, {player.lz})"
```

Inside of **main.py**, we’ll import entities.py at the top of the file and initialize the Game inside of the Root’s \_\_init\_\_.

```
import entities  

self.game = entities.Game()
```

Now inside of **screens.py**, we’ll make both the Game and Player an attribute of the PlayScreen.

```
self.game = game = root.game
self.player = game.player
```

Technically, the Player is on the overworld but we don’t know where they are exactly so we’ll add a label to the PlayScreen that will show us.

First, we need a StringVar, which we’ll use to update the label with the Player’s current location.

```
self.location_var = StringVar(value=f"Location: {game.get_player_location()}")
```

Then we need a label to actually display the string variable’s value.

```
location_lbl = ttk.Label(self, textvariable=self.location_var, anchor="center")
location_lbl.pack(fill=X)
```

If you run the code you should see the following:

![Image](https://cdn-images-1.medium.com/max/800/1*lwqEMmmwng42lwu73TJpjQ.png)

---

## Overworld Map

![Image](https://cdn-images-1.medium.com/max/800/1*fPzTDuaahO9CN8Jm5ihAXA.png)

Now we’ll actually display the overworld on a tile map.

Inside of a **widgets.py** file we’ll import tkinter, TerraForge, and the entities.py module.

```
from tkinter import *
from terraforge import *

import entities
```

Then we’ll create a TileMap class that inherits from the Canvas class. It’ll take a parent widget and the game object as parameters.

```
class TileMap(Canvas):
 def __init__(self, parent, game):
```

Since it inherits from Canvas we have to call super.\_\_init\_\_ and pass in the parent widget. We’ll also set the TileMap’s border color and thickness.

```
super().__init__(
   parent,
   highlightbackground="black",
   highlightthickness=2,
  )
```

Now we’ll store the Game, Player, and current map generator as attributes of the TileMap.

```
self.game = game
self.player = game.player
  
self.generator = game.current_map_generator
```

Later on we’ll be able to zoom the map in and out by changing the number of visible tiles on the map. In order to do that we need to set the minimum and maximum number of tiles that can appear on screen.

```
self.min_tiles = 11
self.max_tiles = 51
```

We also need to keep track of the current number of visible tiles. We’ll set it to 11 by default.

```
  self.map_size = 11
```

The TileMap will reuse the same Canvas rectangles whenever the map updates. We’ll create an empty list to store those rectangles.

```
self.tiles = []
```

Finally, we’ll bind the TileMap’s \<Configure> event to an update_map() method, which we’ll create next.

The \<Configure> event runs whenever the size of the Canvas changes. This allows the map and its tiles to automatically resize with the window.

```
  self.bind("<Configure>", self.update_map)
```

### Updating the Map

Now we’ll create the update_map() method.

Since this method will be used with an event binding, it needs an event parameter. We won’t use the event information, so we’ll set it to None by default.

```
 def update_map(self, event=None):
```

Inside the method, we’ll update the Canvas before drawing the tiles.

```
def update_map(self, event=None):
  self.update_idletasks()
```

The Game’s current map generator will eventually change whenever the Player enters or exits a local map. Because of this, we’ll update the TileMap’s generator every time the map is redrawn.

```
def update_map(self, event=None):
  self.update_idletasks()
  
  self.generator = self.game.current_map_generator
```

Then we’ll call a draw_tiles method, which we’ll create next.

```
def update_map(self, event=None):
  self.update_idletasks()
  
  self.generator = self.game.current_map_generator
  
  self.draw_tiles()
```

### Drawing the Tiles

Now we’ll create the draw_tiles() method.

```
def draw_tiles(self):
```

Inside the method, we’ll get the current width and height of the Canvas.

```
def draw_tiles(self):
  width = self.winfo_width()
  height = self.winfo_height()
```

Then we’ll divide the Canvas width and height by the number of visible tiles to calculate the width and height of each tile.

```
def draw_tiles(self):
  width = self.winfo_width()
  height = self.winfo_height()

  tile_width = width / self.map_size
  tile_height = height / self.map_size
```

We only need to create new rectangle objects if the tiles list is empty.

```
if not self.tiles:
```

First, we’ll delete any existing Canvas items with the “tile” tag. This will become important when we change the number of visible tiles while zooming.

```
if not self.tiles:
   self.delete("tile")
```

Next, we’ll loop through every visible screen row and column.

We’ll use `sy` and `sx` for the screen coordinates to distinguish them from the coordinates in the generated world.

```
if not self.tiles:
   self.delete("tile")
   
   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
```

Then we’ll create a rectangle for each visible position.

We can initialize all four coordinates to zero because we’ll calculate and update the correct positions afterward.

```
if not self.tiles:
   self.delete("tile")
   
   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tile = self.create_rectangle(
      0, 0,
      0, 0,
      tags="tile",
      outline="black",
      width=2,
     )
```

We’ll add each rectangle to its row and then add the completed row to the tiles list.

```
if not self.tiles:
   self.delete("tile")
   
   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tile = self.create_rectangle(
      0, 0,
      0, 0,
      tags="tile",
      outline="black",
      width=2,
     )
     
     row.append(tile)
     
    self.tiles.append(row)
```

Now that the rectangles exist, we can position and color them.

The Player will always appear in the center of the TileMap. To determine which world tiles should appear around the Player, we need half the number of visible tiles.

```
half = self.map_size // 2
```

Next, we’ll get the Player’s current coordinates.

The get_player_coordinates() method will eventually return either the Player’s global coordinates or local coordinates depending on the map they’re currently on.

We’ll add it to the Game class inside of **entities.py**.

```
def get_player_coordinates(self):
  if isinstance(self.current_map_generator, TerraForge):
   return self.player.gx, self.player.gy
   
  return self.player.lx, self.player.ly
```

For now, the current generator is always TerraForge, so the method will return gx and gy.

Back inside of the TileMap’s draw_tiles() method, we’ll call the new method.

```
px, py = self.game.get_player_coordinates()
```

Then we’ll loop through every visible screen tile.

```
for sy in range(self.map_size):
   for sx in range(self.map_size):
```

For each screen position, we need to calculate which overworld tile it represents.

We’ll subtract half from the Player’s coordinates to find the top-left visible world coordinate. Then we’ll add the current screen coordinate.

```
for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = px - half + sx
    wy = py - half + sy
```

The overworld wraps around its edges. If a visible coordinate goes beyond one side of the map, the modulo operator will move it to the opposite side.

```
wx %= self.generator.map_size
wy %= self.generator.map_size
```

Now we can pass the world coordinates into TerraForge’s tile_color() method to get the tile’s biome color.

```
color = self.generator.tile_color(wx, wy)
```

Next, we’ll calculate the rectangle’s pixel position on the Canvas.

```
x0 = sx * tile_width
y0 = sy * tile_height
```

We’ll get the corresponding rectangle from the `tiles` list.

```
rect = self.tiles[sy][sx]
```

Then we’ll update the rectangle’s coordinates so that it fills the correct screen tile.

```
self.coords(
     rect,
     x0,
     y0,
     x0 + tile_width,
     y0 + tile_height,
    )
```

Finally, we’ll update the rectangle’s fill color.

```
self.itemconfigure(rect, fill=color)
```

The completed portion of draw_tiles() should look like this:

```
half = self.map_size // 2
  
px, py = self.game.get_player_coordinates()
  
for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = px - half + sx
    wy = py - half + sy
    
    wx %= self.generator.map_size
    wy %= self.generator.map_size
    
    color = self.generator.tile_color(wx, wy)
    
    x0 = sx * tile_width
    y0 = sy * tile_height
    
    rect = self.tiles[sy][sx]
    
    self.coords(
     rect,
     x0,
     y0,
     x0 + tile_width,
     y0 + tile_height,
    )
    
    self.itemconfigure(rect, fill=color)
```

### Displaying the TileMap

Now we need to add the TileMap to the PlayScreen.

Inside of **screens.py**, import the widgets module underneath the Tkinter imports.

```
import widgets
```

Then, inside of the PlayScreen’s \_\_init\_\_(), initialize the TileMap after displaying the location label.

We’ll pass in the PlayScreen as the parent and the Game object as the second argument.

```
self.tile_map = tile_map = widgets.TileMap(self, game)
```

Then we’ll display it and allow it to fill the remaining space inside the PlayScreen.

```
self.tile_map.pack(fill=BOTH, expand=1)
```

If you run the project, you should now see a small section of the generated overworld.

![Image](https://cdn-images-1.medium.com/max/800/1*1n-2C9IAO2_yvNjeQoBkAA.png)

---

## Zoom

![Image](https://cdn-images-1.medium.com/max/600/1*_hy5rSJmmg2S0OOInRBA9g.gif)

![Image](https://cdn-images-1.medium.com/max/600/1*-xHdgp7pySaj1gyHelj8Dw.gif)

The next step is to add the ability to zoom the TileMap in and out.

Zooming changes the number of tiles that are currently visible.

When fewer tiles are visible, each tile becomes larger and the map appears closer. When more tiles are visible, each tile becomes smaller and more of the world appears on screen.

![Image](https://cdn-images-1.medium.com/max/600/1*FWYdHRrtWuJgaPsDfiLwMg.png)

![Image](https://cdn-images-1.medium.com/max/600/1*JkdHdbC3D5ECR5Y8CL1L9Q.png)

Inside of the TileMap class, we’ll create a zoom_in() method.

Since this method will be used with an event binding, it needs an event parameter. We won’t use the event information, so we’ll set it to None by default.

```
def zoom_in(self, event=None):
```

To zoom in, we’ll subtract 2 from the current map_size.

We’ll use max() to make sure map_size doesn’t become smaller than min_tiles.

```
def zoom_in(self, event=None):
  self.map_size = max(self.min_tiles, self.map_size - 2)
```

We change the map size by 2 so that it always remains an odd number. This ensures that the TileMap always has one exact center tile where the Player can be displayed.

![Image](https://cdn-images-1.medium.com/max/800/1*hK6uXAUfUdXZBi934odvag.png)

Since the number of visible tiles has changed, we need to empty the tiles list. This will cause draw_tiles() to create the correct number of rectangles the next time the map is updated.

```
self.tiles = []
```

Finally, we’ll update the TileMap.

```
self.update_map()
```

The complete zoom_in() method should look like this:

```
def zoom_in(self, event=None):
  self.map_size = max(self.min_tiles, self.map_size - 2)
  
  self.tiles = []
  
  self.update_map()
```

Next, we’ll create the zoom_out() method.

```
def zoom_out(self, event=None):
```

This time, we’ll add 2 to the current map_size.

We’ll use min() to make sure map_size doesn’t become larger than max_tiles.

```
def zoom_out(self, event=None):
  self.map_size = min(self.max_tiles, self.map_size + 2)
```

Then we’ll empty the tiles list and update the TileMap.

```
self.tiles = []
  
self.update_map()
```

The complete zoom_out() method should look like this:

```
def zoom_out(self, event=None):
  self.map_size = min(self.max_tiles, self.map_size + 2)
  
  self.tiles = []
  
  self.update_map()
```

Now we need to bind both methods to keys.

Inside of the PlayScreen’s \_\_init\_\_() in **screens.py**, add the following underneath the TileMap.

```
root.bind("<+>", tile_map.zoom_in)
root.bind("<minus>", tile_map.zoom_out)
```

The plus key will call zoom_in(), while the minus key will call zoom_out().

If you run the project, you should now be able to use the plus and minus keys to zoom the overworld map in and out.

![Image](https://cdn-images-1.medium.com/max/600/1*_hy5rSJmmg2S0OOInRBA9g.gif)

![Image](https://cdn-images-1.medium.com/max/600/1*-xHdgp7pySaj1gyHelj8Dw.gif)

---

## Player Movement

![Image](https://cdn-images-1.medium.com/max/800/1*mMHU3-aUj1qKE-zDBGExYw.gif)

Now that the TileMap always has an exact center tile, we can display the Player on it and allow them to move across the overworld.

### Drawing the Player

Inside of the TileMap class in **widgets.py**, we’ll create a draw_player() method.

```
def draw_player(self):
```

First, we need to calculate the width and height of each visible tile.

```
def draw_player(self):
  tile_width = self.winfo_width() / self.map_size
  tile_height = self.winfo_height() / self.map_size
```

Next, we’ll get the center tile of the TileMap.

```
center = self.map_size // 2
```

Then we’ll calculate the pixel coordinates for the center of that tile.

Adding .5 places the Player in the middle of the tile instead of its top-left corner.

```
cx = (center + 0.5) * tile_width
cy = (center + 0.5) * tile_height
```

We also need to calculate a font size that changes with the size of the tiles.

We’ll use whichever measurement is smaller between tile_width and tile_height, then multiply it by .5.

```
font = (
   "TkDefaultFont",
   int(min(tile_width, tile_height) * 0.5),
   "bold",
  )
```

Before drawing the Player, we’ll check if a player_item has already been added to the Canvas.

```
if not hasattr(self, "player_item"):
```

If it hasn’t been created, we’ll display the Player as an @ symbol in the center of the TileMap.

```
if not hasattr(self, "player_item"):
   self.player_item = self.create_text(
    cx,
    cy,
    text="@",
    font=font,
   )
```

If the Player has already been created, we’ll update its position and font instead of creating another Canvas item.

```
else:
   self.coords(self.player_item, cx, cy)
   
   self.itemconfig(self.player_item, font=font)
```

Finally, we’ll raise the Player above the map tiles so that the @ symbol remains visible whenever the map is updated.

```
self.tag_raise(self.player_item)
```

The complete draw_player() method should look like this:

```
def draw_player(self):
  tile_width = self.winfo_width() / self.map_size
  tile_height = self.winfo_height() / self.map_size
  
  center = self.map_size // 2
  
  cx = (center + 0.5) * tile_width
  cy = (center + 0.5) * tile_height
  
  font = (
   "TkDefaultFont",
   int(min(tile_width, tile_height) * 0.5),
   "bold",
  )
  
  if not hasattr(self, "player_item"):
   self.player_item = self.create_text(
    cx,
    cy,
    text="@",
    font=font,
   )
   
  else:
   self.coords(self.player_item, cx, cy)
   
   self.itemconfig(self.player_item, font=font)
   
  self.tag_raise(self.player_item)
```

Now we need to call draw_player() inside of update_map() after drawing the tiles.

```
def update_map(self, event=None):
  self.update_idletasks()
  
  self.generator = self.game.current_map_generator
  
  self.draw_tiles()
  
  self.draw_player()
```

If you run the project, you should now see the Player represented by an @ symbol in the center of the TileMap.

![Image](https://cdn-images-1.medium.com/max/800/1*ZGVW2f82iUp2kjykhqTsDg.png)

### Movement Directions

Next, we need to define the directions the Player can move.

Movement on a 2D map works by adding or subtracting from the Player’s x and y coordinates.

The y coordinate controls vertical movement. Subtracting 1 moves the Player north, while adding 1 moves them south.

![Image](https://cdn-images-1.medium.com/max/600/1*99OXzSRynz4RQDq_9yRsUQ.gif)

![Image](https://cdn-images-1.medium.com/max/600/1*bmvnnhNtnOf1MU7qRE-4cg.gif)

The x coordinate controls horizontal movement. Subtracting 1 moves the Player west, while adding 1 moves them east.

![Image](https://cdn-images-1.medium.com/max/600/1*ZhVUn8-XRhpaMewlCC80FQ.gif)

![Image](https://cdn-images-1.medium.com/max/600/1*MNGQNJfPqNm-MC5FIX-edw.gif)

Diagonal movement changes both coordinates at the same time.

For example, moving northwest subtracts 1 from both x and y.

![Image](https://cdn-images-1.medium.com/max/800/1*b4pdNSfFYGrWk7Cuae1hZw.gif)

Moving southeast adds 1 to both coordinates.

![Image](https://cdn-images-1.medium.com/max/800/1*TV-MgVNuf4KDmxYAugGLKA.gif)

You don’t need to memorize each direction separately. Just remember these two rules:

1. Decreasing y moves the Player north, while increasing y moves them south.
2. Decreasing x moves the Player west, while increasing x moves them east.

Inside of the Game class in **entities.py**, we’ll create a directions dictionary before the \_\_init\_\_() method.

```
class Game:
 directions = {
  "north": (0, -1),
  "northwest": (-1, -1),
  "northeast": (1, -1),
  "south": (0, 1),
  "southwest": (-1, 1),
  "southeast": (1, 1),
  "west": (-1, 0),
  "east": (1, 0),
 }
 
 def __init__(self):
```

Each direction stores the amount that should be added to the Player’s current x and y coordinates.

The first number changes x, while the second number changes y.

For example, east stores (1, 0) because moving east adds 1 to x without changing y.

```
"east": (1, 0)
```

North stores (0, -1) because moving north subtracts 1 from y without changing x.

```
"north": (0, -1)
```

Northwest stores (-1, -1) because moving northwest subtracts 1 from both coordinates.

```
"northwest": (-1, -1)
```

With these coordinate changes stored inside of the dictionary, we’ll be able to use the name of a direction to move the Player.

### Moving Across the Overworld

Now we’ll create a move_player() method inside of the Game class in **entities.py**.

It’ll take the name of the direction the Player is moving in.

```
def move_player(self, direction):
```

For now, we’ll pass the direction into another method that specifically handles movement on the overworld.

```
def move_player(self, direction):
  self.move_player_overworld(direction)
```

Later, we’ll update move_player() so that it can determine whether the Player is moving on the overworld or inside of a local map.

Next, we’ll create the move_player_overworld() method.

```
def move_player_overworld(self, direction):
```

Inside of the method, we’ll store the Player in a local variable.

```
def move_player_overworld(self, direction):
  player = self.player
```

Then we’ll use the direction to get the x and y changes from the directions dictionary.

We’ll store them inside of dx and dy.

```
dx, dy = self.directions[direction]
```

Next, we’ll add dx and dy to the Player’s global coordinates.

```
player.gx += dx
player.gy += dy
```

The Player should wrap around the edges of the overworld. To do that, we’ll use the modulo operator with the overworld map size.

```
player.gx %= self.overworld_map_size
player.gy %= self.overworld_map_size
```

For example, if the Player moves west beyond the left edge of the overworld, they’ll appear on the right edge.

Finally, we’ll store the last direction the Player moved.

We’ll use this later to determine which side of a local map the Player should enter from.

```
player.last_overworld_direction = direction
```

The complete move_player_overworld() method should look like this:

```
def move_player_overworld(self, direction):
  player = self.player
  
  dx, dy = self.directions[direction]
  
  player.gx += dx
  player.gy += dy
  
  player.gx %= self.overworld_map_size
  player.gy %= self.overworld_map_size
  
  player.last_overworld_direction = direction
```

### Movement Controls

Now we need to decide which keys will move the Player in each direction.

Inside of the Root’s \_\_init\_\_() in **main.py**, we’ll create a bindings dictionary underneath the Game.

```
self.game = entities.Game()

self.bindings = {
   "<Up>": "north",
   "<Down>": "south",
   "<Left>": "west",
   "<Right>": "east",
   "8": "north",
   "7": "northwest",
   "9": "northeast",
   "4": "west",
   "6": "east",
   "1": "southwest",
   "2": "south",
   "3": "southeast",
  }
```

The arrow keys allow the Player to move north, south, east, and west.

The number keys provide all eight movement directions.

Next, we need to bind the keys to the PlayScreen.

Inside of the PlayScreen’s \_\_init\_\_() in **screens.py**, loop through the bindings dictionary underneath the zoom bindings.

```
for key, direction in root.bindings.items():
   root.bind(
    key,
    lambda event, direction=direction: self.move(direction),
   )
```

The lambda passes the assigned direction into the move() method whenever its key is pressed. Using direction=direction preserves the direction assigned to each key as the loop creates the bindings.

Now we need to add the move() method to the PlayScreen.

```
def move(self, direction):
```

Inside the method, we’ll pass the direction into the Game’s move_player() method.

```
def move(self, direction):
  self.game.move_player(direction)
```

Then we’ll call an update_screen() method, which we’ll create next.

```
def move(self, direction):
  self.game.move_player(direction)
  
  self.update_screen()
```

### Updating the PlayScreen

Now we’ll create the update_screen() method.

```
def update_screen(self):
```

First, we’ll update the location StringVar with the Player’s new coordinates.

```
def update_screen(self):
  self.location_var.set(
   f"Location: {self.game.get_player_location()}"
  )
```

Then we’ll update the TileMap so that it displays the part of the overworld surrounding the Player’s new location.

```
self.tile_map.update_map()
```

The complete update_screen() method should look like this:

```
def update_screen(self):
  self.location_var.set(
   f"Location: {self.game.get_player_location()}"
  )
  
  self.tile_map.update_map()
```

If you run the project, you should now be able to move the Player across the overworld.

The Player’s @ symbol will remain in the center of the TileMap while the visible section of the world changes around them. The location label will also update to display their current global coordinates.

![Image](https://cdn-images-1.medium.com/max/800/1*mMHU3-aUj1qKE-zDBGExYw.gif)

---

## Local Maps

![Image](https://cdn-images-1.medium.com/max/800/1*YSHNbntJLSxmT-ln4CqmUA.gif)

Now that the Player can currently move across the overworld, we’ll now allow the Player to enter an overworld tile and move around inside of its local map.

The Player’s global coordinates will remain the same while they’re inside of a local map. Their local coordinates will be used to keep track of their position inside of that tile.

### Map Generator

The overworld uses TerraForge as its map generator. Local maps will use different generators, but they’ll need to share some of the same basic functionality.

Inside of **entities.py**, we’ll create a MapGenerator class underneath the Game class.

```
class MapGenerator:
```

The MapGenerator will take a seed and map size as parameters.

We’ll set the default map size to 100.

```
class MapGenerator:
 def __init__(self, seed, map_size=100):
```

Then we’ll store both values as attributes.

```
class MapGenerator:
 def __init__(self, seed, map_size=100):
  self.seed = seed
  
  self.map_size = map_size
```

Next, we’ll add a validate_coordinates() method.

It’ll take an x and y coordinate and determine whether they’re inside of the local map.

```
def validate_coordinates(self, x, y):
```

A coordinate is valid if both x and y are greater than or equal to 0 and less than the map size.

```
def validate_coordinates(self, x, y):
  if not (0 <= x < self.map_size and 0 <= y < self.map_size):
   return False
```

If the coordinates are outside of that range, we’ll return False. Otherwise, we’ll return True.

```
def validate_coordinates(self, x, y):
  if not (0 <= x < self.map_size and 0 <= y < self.map_size):
   return False
  
  else:
   return True
```

Local maps will eventually contain tiles the Player can’t walk on. Because of this, we also need a way to find the nearest walkable tile.

We’ll create a get_nearest_walkable_tile() method that takes an x and y coordinate.

```
def get_nearest_walkable_tile(self, x, y):
```

First, we’ll check whether the original tile is already walkable. If it is, we can immediately return its coordinates.

```
def get_nearest_walkable_tile(self, x, y):
  if self.is_walkable(x, y):
   return x, y
```

If it isn’t walkable, we’ll search the tiles surrounding it.

The radius will start at 1 and continue increasing until the method has searched the map for a walkable tile.

```
for radius in range(1, self.map_size):
```

For each radius, we’ll loop through the surrounding x and y positions.

```
for radius in range(1, self.map_size):
   for dy in range(-radius, radius + 1):
    for dx in range(-radius, radius + 1):
```

Then we’ll add dx and dy to the original coordinates.

```
tx = x + dx
ty = y + dy
```

Before checking the tile, we’ll make sure its coordinates are inside of the map.

```
if self.validate_coordinates(tx, ty):
```

If the coordinates are valid and the tile is walkable, we’ll return its coordinates.

```
if self.validate_coordinates(tx, ty):
     if self.is_walkable(tx, ty):
      return tx, ty
```

If a walkable tile isn’t found, we’ll return the original coordinates.

```
return x, y
```

The complete get_nearest_walkable_tile() method should look like this:

```
def get_nearest_walkable_tile(self, x, y):
  if self.is_walkable(x, y):
   return x, y
   
  for radius in range(1, self.map_size):
   for dy in range(-radius, radius + 1):
    for dx in range(-radius, radius + 1):
     tx = x + dx
     ty = y + dy
     
     if self.validate_coordinates(tx, ty):
      if self.is_walkable(tx, ty):
       return tx, ty
       
  return x, y
```

### Local Map Generator

Now we’ll create a LocalMapGenerator class underneath the MapGenerator.

It’ll inherit from the MapGenerator class.

```
class LocalMapGenerator(MapGenerator):
```

The LocalMapGenerator will take the overworld tile’s biome color, a seed, and a map size.

```
class LocalMapGenerator(MapGenerator):
 def __init__(self, biome_color, seed, map_size=100):
```

First, we’ll call the MapGenerator’s \_\_init\_\_() method and pass in the seed and map size.

```
super().__init__(seed, map_size)
```

Then we’ll store the biome color as the local map’s main color.

```
self.main_color = biome_color
```

Unlike the overworld, local maps won’t wrap around their edges.

```
self.wraparound = False
```

Next, we’ll create the local map as a NumPy array.

It’ll use the local map size for its dimensions and fill every position with the biome color from the overworld.

```
self.map_array = np.full(
   (map_size, map_size),
   biome_color,
   dtype=object,
  )
```

For now, this will create a simple local wilderness map. Towns and dungeons will have their own generators later.

The complete \_\_init\_\_() method should look like this:

```
def __init__(self, biome_color, seed, map_size=100):
  super().__init__(seed, map_size)
  
  self.main_color = biome_color
  
  self.wraparound = False
  
  self.map_array = np.full(
   (map_size, map_size),
   biome_color,
   dtype=object,
  )
```

Next, we need a tile_color() method that returns the color at a specific local coordinate.

```
def tile_color(self, x, y):
  return self.map_array[y][x]
```

We also need an is_walkable() method that determines whether the Player can walk on a tile.

Every tile in the wilderness map is currently walkable, so we’ll return True.

```
def is_walkable(self, x, y):
  return True
```

The complete LocalMapGenerator should look like this:

```
class LocalMapGenerator(MapGenerator):
 def __init__(self, biome_color, seed, map_size=100):
  super().__init__(seed, map_size)
  
  self.main_color = biome_color
  
  self.wraparound = False
  
  self.map_array = np.full(
   (map_size, map_size),
   biome_color,
   dtype=object,
  )
  
 def tile_color(self, x, y):
  return self.map_array[y][x]
  
 def is_walkable(self, x, y):
  return True
```

### Entering a Local Map

Now we’ll allow the Player to enter the local map for their current overworld tile.

Inside of the Game class, create an enter_local_map() method.

```
def enter_local_map(self):
```

Inside of the method, we’ll store the Player in a local variable.

```
def enter_local_map(self):
  player = self.player
```

Each overworld tile needs to consistently generate the same local map.

We’ll use the Player’s global coordinates and the overworld map size to create a seed for the current tile.

```
seed = player.gy * self.overworld_map_size + player.gx + 1
```

This calculation gives each overworld coordinate its own number. Entering the same tile again will produce the same seed.

Next, we’ll use TerraForge’s tile_color() method to get the biome color at the Player’s global coordinates.

```
biome_color = self.overworld_generator.tile_color(
   player.gx,
   player.gy,
  )
```

Then we’ll create the local wilderness map using the biome color and seed.

```
self.local_generator = LocalMapGenerator(biome_color, seed)
```

Now we need to determine where the Player should appear inside of the local map.

We’ll store the local map size and use it to find the middle position.

```
size = self.local_generator.map_size

mid = size // 2
```

The Player should enter the local map from the opposite side of the direction they were moving on the overworld.

For example, if they moved north into the current overworld tile, they entered from the south. Because of this, they should appear on the southern border of its local map.

We’ll create an entrances dictionary that connects each overworld movement direction to the correct local coordinates.

```
entrances = {
   "north": (mid, size - 1),
   "northwest": (size - 1, size - 1),
   "northeast": (0, size - 1),
   "south": (mid, 0),
   "southwest": (size - 1, 0),
   "southeast": (0, 0),
   "west": (size - 1, mid),
   "east": (0, mid),
  }
```

Then we’ll use the Player’s last overworld direction to get their entrance coordinates.

![Image](https://cdn-images-1.medium.com/max/800/1*yVM6ceZdnTfw8HkDJIn-dw.gif)

If the Player hasn’t moved yet, we’ll place them in the middle of the local map.

```
player.lx, player.ly = entrances.get(
   player.last_overworld_direction,
   (mid, mid),
  )
```

Later, towns may have buildings or other unwalkable tiles near the map’s border.

We’ll use get_nearest_walkable_tile() to make sure the Player appears on a tile they can walk on.

```
player.lx, player.ly = self.local_generator.get_nearest_walkable_tile(
   player.lx,
   player.ly,
  )
```

We’ll also set the Player’s local z coordinate to 0.

```
player.lz = 0
```

Finally, we’ll make the local generator the Game’s current map generator.

```
self.current_map_generator = self.local_generator
```

The complete enter_local_map() method should look like this:

```
def enter_local_map(self):
  player = self.player
  
  seed = player.gy * self.overworld_map_size + player.gx + 1
  
  biome_color = self.overworld_generator.tile_color(
   player.gx,
   player.gy,
  )
  
  self.local_generator = LocalMapGenerator(biome_color, seed)
  
  size = self.local_generator.map_size
  
  mid = size // 2
  
  entrances = {
   "north": (mid, size - 1),
   "northwest": (size - 1, size - 1),
   "northeast": (0, size - 1),
   "south": (mid, 0),
   "southwest": (size - 1, 0),
   "southeast": (0, 0),
   "west": (size - 1, mid),
   "east": (0, mid),
  }
  
  player.lx, player.ly = entrances.get(
   player.last_overworld_direction,
   (mid, mid),
  )
  
  player.lx, player.ly = self.local_generator.get_nearest_walkable_tile(
   player.lx,
   player.ly,
  )
  
  player.lz = 0
  
  self.current_map_generator = self.local_generator
```

### Displaying Local Maps

The TileMap currently assumes that every map wraps around its edges like the overworld.

We need to update draw_tiles() so that it handles local maps differently.

Inside of the nested loop in draw_tiles(), find the following:

```
wx %= self.generator.map_size
wy %= self.generator.map_size

color = self.generator.tile_color(wx, wy)
```

Place it within an if statement that checks whether the current generator is TerraForge.

```
if isinstance(self.generator, TerraForge):
```

If it is, we’re on the overworld. We’ll continue wrapping the coordinates and getting the tile color like before.

```
if isinstance(self.generator, TerraForge):
     wx %= self.generator.map_size
     wy %= self.generator.map_size
     
     color = self.generator.tile_color(wx, wy)
```

If the current generator isn’t TerraForge, we’re inside of a local map.

First, we’ll check whether the visible coordinates are inside of the local map.

```
else:
     if (
      0 <= wx < self.generator.map_size
      and 0 <= wy < self.generator.map_size
     ):
```

If they’re valid, we’ll get the local tile’s color.

```
color = self.generator.tile_color(wx, wy)
```

If they’re outside of the local map, we’ll display the tile as black.

```
else:
      color = "black"
```

The updated portion of draw_tiles() should look like this:

```
for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = px - half + sx
    wy = py - half + sy
    
    if isinstance(self.generator, TerraForge):
     wx %= self.generator.map_size
     wy %= self.generator.map_size
     
     color = self.generator.tile_color(wx, wy)
     
    else:
     if (
      0 <= wx < self.generator.map_size
      and 0 <= wy < self.generator.map_size
     ):
      color = self.generator.tile_color(wx, wy)
      
     else:
      color = "black"
```

The rest of the loop that positions and colors the rectangles will remain the same.

### Moving Inside of a Local Map

Now we need to allow the Player to move using their local coordinates.

Inside of the Game class, create a move_player_local() method.

```
def move_player_local(self, direction):
```

We’ll use the directions dictionary to get dx and dy.

```
def move_player_local(self, direction):
  dx, dy = self.directions[direction]
```

Then we’ll store the Player in a local variable.

```
player = self.player
```

Next, we’ll calculate the local coordinates the Player is attempting to move to.

```
x = player.lx + dx
y = player.ly + dy
```

If the coordinates are outside of the local map, we’ll return the Player to the overworld.

```
if not self.local_generator.validate_coordinates(x, y):
   self.exit_local_map()
```

If the coordinates are valid, we’ll check whether the tile is walkable.

```
elif self.local_generator.is_walkable(x, y):
```

If it is, we’ll update the Player’s local coordinates.

```
player.lx = x
player.ly = y
```

The complete move_player_local() method should look like this:

```
def move_player_local(self, direction):
  dx, dy = self.directions[direction]
  
  player = self.player
  
  x = player.lx + dx
  y = player.ly + dy
  
  if not self.local_generator.validate_coordinates(x, y):
   self.exit_local_map()
   
  elif self.local_generator.is_walkable(x, y):
   player.lx = x
   player.ly = y
```

### Exiting a Local Map

Now we need to create the exit_local_map() method.

```
def exit_local_map(self):
```

To return to the overworld, we’ll make the overworld generator the current map generator again.

```
def exit_local_map(self):
  self.current_map_generator = self.overworld_generator
```

Then we’ll reset all three local coordinates to None.

```
self.player.lx = self.player.ly = self.player.lz = None
```

The complete method should look like this:

```
def exit_local_map(self):
  self.current_map_generator = self.overworld_generator
  
  self.player.lx = self.player.ly = self.player.lz = None
```

### Switching Between Maps

The move_player() method currently sends every direction into move_player_overworld().

We’ll update it so that it can enter local maps, exit them, and determine which movement method to use.

Replace the current move_player() method with the following:

```
def move_player(self, direction):
```

First, we’ll check whether the direction is “in”.

This direction will be used to enter or exit a local map.

```
def move_player(self, direction):
  if direction == "in":
```

If the Player’s local x coordinate is None, they’re currently on the overworld. We’ll enter a local map.

```
if self.player.lx is None:
    self.enter_local_map()
```

Otherwise, they’re already inside of a local map, so we’ll exit it.

```
else:
    self.exit_local_map()
```

If the direction isn’t “in”, we’ll check whether the Player is on the overworld.

```
elif self.player.lx is None:
```

If they are, we’ll use move_player_overworld().

```
self.move_player_overworld(direction)
```

Otherwise, we’ll use move_player_local().

```
else:
   self.move_player_local(direction)
```

The updated move_player() method should look like this:

```
def move_player(self, direction):
  if direction == "in":
   if self.player.lx is None:
    self.enter_local_map()
    
   else:
    self.exit_local_map()
    
  elif self.player.lx is None:
   self.move_player_overworld(direction)
   
  else:
   self.move_player_local(direction)
```

### Local Map Control

Finally, we need a key that allows the Player to enter and exit local maps.

Inside of the bindings dictionary in **main.py**, add the number 5 and connect it to the “in” direction.

```
"5": "in",
```

The complete number-key portion of the bindings dictionary should now look like this:

```
"8": "north",
"7": "northwest",
"9": "northeast",
"4": "west",
"5": "in",
"6": "east",
"1": "southwest",
"2": "south",
"3": "southeast",
```

If you run the project, pressing 5 while on the overworld will take the Player into the current tile’s local map.

![Image](https://cdn-images-1.medium.com/max/800/1*YSHNbntJLSxmT-ln4CqmUA.gif)

The local map will use the same color as the overworld biome the Player entered from.

The Player’s location label will also switch from global coordinates to local x, y, and z coordinates.

![Image](https://cdn-images-1.medium.com/max/800/1*MoCQFcpfPgjs85jiQUqlNg.gif)

You can move around the local map using the same movement controls. Moving beyond one of its edges will return the Player to the same overworld tile.

![Image](https://cdn-images-1.medium.com/max/800/1*4yMtoUZZUtP5DMoRscKbqw.gif)

You can also press 5 again to return to the overworld without walking to an edge.

---

## Generating and Placing Locations

![Image](https://cdn-images-1.medium.com/max/800/1*YxtJyieLN4JxJCxJwBzKxQ.png)

Before generating town maps, we need to add towns to the overworld.

### Location Class

Inside of **entities.py**, we’ll create a Location class to store information about each location.

```
class Location:
 def __init__(self, gx, gy, name, char, char_color):
```

Global x and global y represent the location’s coordinates on the overworld.

```
self.gx = gx
self.gy = gy
```

We’ll also store the location’s name.

```
self.name = name
```

Finally, we’ll store the character and color that will represent the location on the map.

```
self.char = char
self.char_color = char_color
```

The complete Location class should look like this:

```
class Location:
 def __init__(self, gx, gy, name, char, char_color):
  self.gx = gx
  self.gy = gy
  
  self.name = name
  
  self.char = char
  self.char_color = char_color
```

### Town Class

Next, we’ll create a Town class that inherits from the Location class.

```
class Town(Location):
 def __init__(self, gx, gy, number):
```

We’ll pass its coordinates into the Location’s \_\_init\_\_() method.

Each town will be assigned a numbered name and represented by a black T on the overworld.

```
super().__init__(
   gx,
   gy,
   f"Town {number}",
   "T",
   "black",
  )
```

The complete Town class should look like this:

```
class Town(Location):
 def __init__(self, gx, gy, number):
  super().__init__(
   gx,
   gy,
   f"Town {number}",
   "T",
   "black",
  )
```

### Generating the Towns

Now we need to generate and store the towns in the location_map we created earlier.

Inside of the Game’s \_\_init\_\_(), set the number of towns we want the game to try to place.

```
self.town_quantity = 50
```

Next, add a generate_locations() method to the Game class.

It will take the type of location and the number of placement attempts as parameters.

```
def generate_locations(self, location_class, quantity):
```

Inside of the method, we’ll loop through the requested quantity.

```
for number in range(1, quantity + 1):
```

The number will be passed into the location class so that each town can receive a numbered name.

Next, we’ll generate random global x and global y coordinates.

```
gx = random.randint(0, self.overworld_map_size - 1)
gy = random.randint(0, self.overworld_map_size - 1)
```

Each overworld tile can only contain one location.

We’ll check whether the selected position in the location_map is empty.

```
if self.location_map[gy][gx] is None:
```

If it is, we’ll create the location and store it at those coordinates.

```
self.location_map[gy][gx] = location_class(
     gx,
     gy,
     number,
    )
```

The complete generate_locations() method should look like this:

```
def generate_locations(self, location_class, quantity):
  for number in range(1, quantity + 1):
   gx = random.randint(0, self.overworld_map_size - 1)
   gy = random.randint(0, self.overworld_map_size - 1)
   
   if self.location_map[gy][gx] is None:
    self.location_map[gy][gx] = location_class(
     gx,
     gy,
     number,
    )
```

The quantity determines how many times the game will try to place a location.

If two attempts select the same tile, the second location won’t be placed because that position is already occupied. Because of this, the final number of towns may be slightly lower than the town quantity.

Now we’ll call the method inside of the Game’s \_\_init\_\_() after creating the location_map.

```
self.location_map = np.full(
   (self.overworld_map_size, self.overworld_map_size),
   None,
   dtype=object,
  )

self.town_quantity = 50
self.generate_locations(Town, self.town_quantity)
```

For now, towns can be placed on any overworld tile regardless of its biome.

![Image](https://cdn-images-1.medium.com/max/800/1*PHvZHac5nWpNPkFv3FGRuA.png)

### Displaying the Towns

The towns have been generated on the backend, but we still need to display them on the TileMap.

Inside of the TileMap’s \_\_init\_\_(), create a list to keep track of the location items drawn on the Canvas.

```
self.location_items = []
```

Next, add a draw_locations() method to the TileMap class.

```
def draw_locations(self):
```

Each time the map updates, we’ll delete the previously drawn location items before drawing them again.

```
for item in self.location_items:
   self.delete(item)
   
self.location_items = []
```

Locations should only appear on the overworld.

If the current generator isn’t TerraForge, we’ll return without drawing them.

```
if not isinstance(self.generator, TerraForge):
   return
```

Next, we’ll calculate the width and height of each visible tile.

```
tile_width = self.winfo_width() / self.map_size
tile_height = self.winfo_height() / self.map_size
```

We’ll also get the middle of the visible map and the Player’s current coordinates.

```
half = self.map_size // 2

px, py = self.game.get_player_coordinates()
```

Now we’ll loop through each visible tile.

```
for sy in range(self.map_size):
   for sx in range(self.map_size):
```

Just like in draw_tiles(), we’ll convert the visible screen coordinates into overworld coordinates.

```
wx = (px - half + sx) % self.generator.map_size
wy = (py - half + sy) % self.generator.map_size
```

Then we’ll use those coordinates to check the location_map.

```
location = self.game.location_map[wy][wx]
```

If there isn’t a location on the tile, we’ll continue to the next one.

```
if location is None:
     continue
```

Otherwise, we’ll draw the location’s character in the center of the tile.

```
item = self.create_text(
     (sx + 0.5) * tile_width,
     (sy + 0.5) * tile_height,
     text=location.char,
     fill=location.char_color,
     font=(
      "TkDefaultFont",
      int(min(tile_width, tile_height) * 0.5),
      "bold",
     ),
    )
```

We’ll add the text item to the location_items list so that it can be deleted during the next update.

```
self.location_items.append(item)
```

Then we’ll raise it above the map tiles.

```
self.tag_raise(item)
```

The complete draw_locations() method should look like this:

```
def draw_locations(self):
  for item in self.location_items:
   self.delete(item)
   
  self.location_items = []
  
  if not isinstance(self.generator, TerraForge):
   return
  
  tile_width = self.winfo_width() / self.map_size
  tile_height = self.winfo_height() / self.map_size
  
  half = self.map_size // 2
  
  px, py = self.game.get_player_coordinates()
  
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = (px - half + sx) % self.generator.map_size
    wy = (py - half + sy) % self.generator.map_size
    
    location = self.game.location_map[wy][wx]
    
    if location is None:
     continue
    
    item = self.create_text(
     (sx + 0.5) * tile_width,
     (sy + 0.5) * tile_height,
     text=location.char,
     fill=location.char_color,
     font=(
      "TkDefaultFont",
      int(min(tile_width, tile_height) * 0.5),
      "bold",
     ),
    )
    
    self.location_items.append(item)
    
    self.tag_raise(item)
```

Finally, call draw_locations() inside of update_map() after drawing the tiles.

```
self.draw_tiles()

self.draw_locations()

self.draw_player()
```

We draw the Player last so that the Player remains visible when standing on a town tile.

If you run the project, the generated towns will appear as the letter T on the overworld.

![Image](https://cdn-images-1.medium.com/max/800/1*ZASeKuk0W7Gzl6UWKKKgTA.png)

You may need to move around or zoom out before one appears on the screen.

When the Player stands on a town tile, the location label will display the town’s name instead of Wilderness.

![Image](https://cdn-images-1.medium.com/max/800/1*ACcHk50Hym54bD0-Aiq_Tw.png)

The towns are now generated and displayed on the overworld. In the next section, we’ll create the maps that appear when the Player enters them.

---

## Town Maps

Now that towns have been placed on the overworld, we can generate the maps that appear when the Player enters them.

### Town Map Generator

Inside of **entities.py**, create a TownMapGenerator class.

It will inherit from both MapGenerator and TerraForge’s TownForge class.

```
class TownMapGenerator(MapGenerator, TownForge):
 def __init__(self, ground_color, seed, map_size=100):
```

MapGenerator provides the shared local-map methods, while TownForge generates the town and its buildings.

Inside of \_\_init\_\_(), initialize both parent classes.

```
MapGenerator.__init__(self, seed, map_size)

TownForge.__init__(
   self,
   seed=seed,
   map_size=map_size,
  )
```

Next, store the ground color.

```
self.ground_color = ground_color
```

The ground will use the color of the overworld biome containing the town.

Finally, generate the town and store its map array.

```
self.map_array = self.generate()
```

The \_\_init\_\_() method should look like this:

```
def __init__(self, ground_color, seed, map_size=100):
  MapGenerator.__init__(self, seed, map_size)
  
  TownForge.__init__(
   self,
   seed=seed,
   map_size=map_size,
  )
  
  self.ground_color = ground_color
  
  self.map_array = self.generate()
```

### Town Tile Colors

Next, add a tile_color() method.

We’ll start by getting the tile at the given coordinates.

```
def tile_color(self, x, y):
  tile = self.map_array[y][x]
```

TownForge represents different types of tiles with different values.

If the tile is ground, we’ll return the ground color.

```
if tile == TownForge.GROUND:
   return self.ground_color
```

If it is a door, we’ll return TownForge’s door color.

```
if tile == TownForge.DOOR:
   return self.door_color
```

Otherwise, we’ll check whether the tile belongs to a building.

```
building = self.get_building_at(x, y)
```

If a building is found, we’ll return its generated color. Otherwise, we’ll return black.

```
return building["color"] if building else "black"
```

The complete tile_color() method should look like this:

```
def tile_color(self, x, y):
  tile = self.map_array[y][x]
  
  if tile == TownForge.GROUND:
   return self.ground_color
   
  if tile == TownForge.DOOR:
   return self.door_color
   
  building = self.get_building_at(x, y)
  
  return building["color"] if building else "black"
```

### Walkable Town Tiles

We also need to determine which town tiles the Player can walk on.

Add an is_walkable() method and get the tile at the given coordinates.

```
def is_walkable(self, x, y):
  tile = self.map_array[y][x]
```

The Player should be able to walk on the ground and through doors.

```
return tile in (
   TownForge.GROUND,
   TownForge.DOOR,
  )
```

Building tiles aren’t included, so the Player won’t be able to walk through buildings.

The complete method should look like this:

```
def is_walkable(self, x, y):
  tile = self.map_array[y][x]
  
  return tile in (
   TownForge.GROUND,
   TownForge.DOOR,
  )
```

The complete TownMapGenerator should now look like this:

```
class TownMapGenerator(MapGenerator, TownForge):
 def __init__(self, ground_color, seed, map_size=100):
  MapGenerator.__init__(self, seed, map_size)
  
  TownForge.__init__(
   self,
   seed=seed,
   map_size=map_size,
  )
  
  self.ground_color = ground_color
  
  self.map_array = self.generate()
  
 def tile_color(self, x, y):
  tile = self.map_array[y][x]
  
  if tile == TownForge.GROUND:
   return self.ground_color
   
  if tile == TownForge.DOOR:
   return self.door_color
   
  building = self.get_building_at(x, y)
  
  return building["color"] if building else "black"
  
 def is_walkable(self, x, y):
  tile = self.map_array[y][x]
  
  return tile in (
   TownForge.GROUND,
   TownForge.DOOR,
  )
```

### Entering a Town

The enter_local_map() method currently creates a LocalMapGenerator for every overworld tile.

We need to check whether the Player is standing on a town before choosing the generator.

Inside of enter_local_map(), get the location stored at the Player’s global coordinates.

Place this after getting the biome color.

```
location = self.location_map[player.gy][player.gx]
```

Then replace the line that creates the LocalMapGenerator with the following:

```
if isinstance(location, Town):
   self.local_generator = TownMapGenerator(
    biome_color,
    seed,
   )
   
  else:
   self.local_generator = LocalMapGenerator(
    biome_color,
    seed,
   )
```

This portion of enter_local_map() should now look like this:

```
biome_color = self.overworld_generator.tile_color(
   player.gx,
   player.gy,
  )

location = self.location_map[player.gy][player.gx]

if isinstance(location, Town):
   self.local_generator = TownMapGenerator(
    biome_color,
    seed,
   )
   
else:
   self.local_generator = LocalMapGenerator(
    biome_color,
    seed,
   )
```

If the current overworld tile contains a Town, the Game will generate a town map. Otherwise, it will continue generating a wilderness map.

The rest of enter_local_map() can remain the same.

The town uses the same entrance system as the wilderness. The get_nearest_walkable_tile() method will also prevent the Player from being placed inside of a building.

### Drawing the Buildings

TownForge stores the position, size, and color of each generated building. We’ll use that information to draw each building as a single rectangle.

Inside of the TileMap’s \_\_init\_\_(), create a list to keep track of the building items.

```
self.building_items = []
```

Next, add a draw_buildings() method to the TileMap class.

```
def draw_buildings(self):
```

First, delete the buildings from the previous update and empty the list.

```
for item in self.building_items:
   self.delete(item)
   
  self.building_items = []
```

Only town generators have a buildings attribute.

If the current generator doesn’t have one, we’ll return without drawing anything.

```
if not hasattr(self.generator, "buildings"):
   return
```

Next, calculate the visible tile dimensions and the center of the TileMap.

```
tile_width = self.winfo_width() / self.map_size
tile_height = self.winfo_height() / self.map_size

half = self.map_size // 2
```

Then get the Player’s current coordinates.

```
px, py = self.game.get_player_coordinates()
```

Now we’ll iterate through the generated buildings.

```
for building in self.generator.buildings:
```

Each building uses local map coordinates.

We’ll convert its starting position into screen coordinates relative to the Player.

```
screen_x = building["x"] - px + half
screen_y = building["y"] - py + half
```

Then we’ll get the building’s width and height.

```
width = building["width"]
height = building["height"]
```

If the entire building is outside of the visible area, we’ll skip it.

```
right_edge = screen_x + width
bottom_edge = screen_y + height

if (right_edge <= 0 
  or bottom_edge <= 0 
  or screen_x >= self.map_size 
  or screen_y >=self.map_size):
  continue
```

Otherwise, we’ll draw the building as a rectangle.

```
building_item = self.create_rectangle(
    screen_x * tile_width,
    screen_y * tile_height,
    (screen_x + width) * tile_width,
    (screen_y + height) * tile_height,
    fill=building["color"],
    outline="black",
    width=2,
   )
```

Then we’ll add it to the building_items list.

```
self.building_items.append(building_item)
```

### Drawing the Doors

Each building stores the local coordinates of its door.

We’ll get those coordinates and convert them into screen coordinates.

```
door_x, door_y = building["door"]

door_screen_x = door_x - px + half
door_screen_y = door_y - py + half
```

If the door is currently visible, we’ll draw it over the building.

```
if (
    0 <= door_screen_x < self.map_size
    and 0 <= door_screen_y < self.map_size
   ):
```

The door occupies one tile.

```
door_item = self.create_rectangle(
     door_screen_x * tile_width,
     door_screen_y * tile_height,
     (door_screen_x + 1) * tile_width,
     (door_screen_y + 1) * tile_height,
     fill=self.generator.door_color,
     outline="black",
     width=1,
    )
```

Finally, add the door to the building_items list.

```
self.building_items.append(door_item)
```

The complete draw_buildings() method should look like this:

```
def draw_buildings(self):
  for item in self.building_items:
   self.delete(item)
   
  self.building_items = []
  
  if not hasattr(self.generator, "buildings"):
   return
  
  tile_width = self.winfo_width() / self.map_size
  tile_height = self.winfo_height() / self.map_size
  
  half = self.map_size // 2
  
  px, py = self.game.get_player_coordinates()
  
  for building in self.generator.buildings:
   screen_x = building["x"] - px + half
   screen_y = building["y"] - py + half
   
   width = building["width"]
   height = building["height"]
   
   if (
    screen_x + width <= 0
    or screen_y + height <= 0
    or screen_x >= self.map_size
    or screen_y >= self.map_size
   ):
    continue
   
   building_item = self.create_rectangle(
    screen_x * tile_width,
    screen_y * tile_height,
    (screen_x + width) * tile_width,
    (screen_y + height) * tile_height,
    fill=building["color"],
    outline="black",
    width=2,
   )
   
   self.building_items.append(building_item)
   
   door_x, door_y = building["door"]
   
   door_screen_x = door_x - px + half
   door_screen_y = door_y - py + half
   
   if (
    0 <= door_screen_x < self.map_size
    and 0 <= door_screen_y < self.map_size
   ):
    door_item = self.create_rectangle(
     door_screen_x * tile_width,
     door_screen_y * tile_height,
     (door_screen_x + 1) * tile_width,
     (door_screen_y + 1) * tile_height,
     fill=self.generator.door_color,
     outline="black",
     width=1,
    )
    
    self.building_items.append(door_item)
```

### Updating the TileMap

Now call draw_buildings() inside of update_map() after drawing the tiles.

```
self.draw_tiles()

self.draw_buildings()

self.draw_locations()

self.draw_player()
```

The map tiles are drawn first, followed by the buildings and location markers.

The Player is drawn last so that they remain visible while moving around the town.

### Exploring the Town

Run the project and move the Player onto a town marked with the letter T.

Press 5 to enter it.

![Image](https://cdn-images-1.medium.com/max/800/1*fVnRx7XQhMNp9zU9IP-1QA.gif)

The town’s ground will use the color of the overworld biome it was generated on.

Each building will have its own color and a visible door. The Player can walk through doors but cannot move through the rest of a building.

![Image](https://cdn-images-1.medium.com/max/800/1*IOdPX3kkrPjNVOFSJL-sbw.gif)

The Player’s location label will continue displaying the town’s name while showing their local coordinates.

Press 5 again or move beyond the edge of the town to return to the overworld.

![Image](https://cdn-images-1.medium.com/max/800/1*8GbL69oLtq81xe49-HisNw.gif)

---

## Dungeon Maps

The final map type we’ll add is a multi-level dungeon.

![Image](https://cdn-images-1.medium.com/max/800/1*POF86usKmdJ116U6z6Zn1Q.gif)

### Dungeon Locations

Inside of **entities.py**, create a Dungeon class that inherits from Location.

```
class Dungeon(Location):
 def __init__(self, gx, gy, number):
```

Each dungeon will receive a numbered name and appear as a black D on the overworld.

```
super().__init__(
   gx,
   gy,
   f"Dungeon {number}",
   "D",
   "black",
  )
```

The complete Dungeon class should look like this:

```
class Dungeon(Location):
 def __init__(self, gx, gy, number):
  super().__init__(
   gx,
   gy,
   f"Dungeon {number}",
   "D",
   "black",
  )
```

Now return to the Game’s \_\_init\_\_() and set the number of dungeon placement attempts.

```
self.dungeon_quantity = 50
```

Then pass the Dungeon class and quantity into generate_locations().

```
self.generate_locations(
   Dungeon,
   self.dungeon_quantity,
  )
```

The location generation portion of \_\_init\_\_() should now look like this:

```
self.town_quantity = 50
self.dungeon_quantity = 50

self.generate_locations(
   Town,
   self.town_quantity,
  )
self.generate_locations(
   Dungeon,
   self.dungeon_quantity,
  )
```

The generate_locations() method will prevent a dungeon from being placed on a tile that already contains a town.

The draw_locations() method will automatically display each dungeon using the letter D.

![Image](https://cdn-images-1.medium.com/max/800/1*htwSt76sL6Uc50NdbB6RMw.png)

### Dungeon Map Generator

Now we’ll create the generator for the dungeon maps.

Inside of **entities.py**, create a DungeonMapGenerator class that inherits from MapGenerator and DungeonForge.

```
class DungeonMapGenerator(MapGenerator, DungeonForge):
 def __init__(self, seed, map_size=100):
```

Inside of \_\_init\_\_(), initialize both parent classes.

```
MapGenerator.__init__(self, seed, map_size)

DungeonForge.__init__(
   self,
   seed=seed,
   level_size=map_size,
  )
```

DungeonForge uses level_size to determine the width and height of each dungeon level.

Next, generate the dungeon and store its levels inside of the map array.

```
self.map_array = self.generate()
```

Each position in the map array represents a complete dungeon level.

We’ll set the generator’s map size to DungeonForge’s level size.

```
self.map_size = self.level_size
```

Then we’ll keep track of which level is currently being displayed.

The Player will begin on level 0.

```
self.current_level = 0
```

The \_\_init\_\_() method should look like this:

```
def __init__(self, seed, map_size=100):
  MapGenerator.__init__(self, seed, map_size)
  
  DungeonForge.__init__(
   self,
   seed=seed,
   level_size=map_size,
  )
  
  self.map_array = self.generate()
  
  self.map_size = self.level_size
  
  self.current_level = 0
```

### Getting Dungeon Tiles

Since the dungeon contains multiple levels, we need a method that gets a tile from the current level.

Add a tile_at() method.

```
def tile_at(self, x, y):
```

We’ll use current_level to select the level before getting the tile at the supplied coordinates.

```
return self.map_array[self.current_level][y][x]
```

The complete method should look like this:

```
def tile_at(self, x, y):
  return self.map_array[self.current_level][y][x]
```

### Dungeon Tile Colors

Next, add a tile_color() method and get the tile at the supplied coordinates.

```
def tile_color(self, x, y):
  tile = self.tile_at(x, y)
```

![Image](https://cdn-images-1.medium.com/max/800/1*VYOxywRr2lavfy-w7kdBCg.png)

DungeonForge uses four types of dungeon tiles:

- Floor
- Wall
- Stairs leading up
- Stairs leading down

We’ll connect each tile type to a color.

```
return {
   DungeonForge.FLOOR: "white",
   DungeonForge.WALL: "black",
   DungeonForge.UP: "green",
   DungeonForge.DOWN: "red",
  }[tile]
```

Floors will appear white, while walls will appear black.

Green tiles represent stairs leading up, and red tiles represent stairs leading down.

The complete method should look like this:

```
def tile_color(self, x, y):
  tile = self.tile_at(x, y)
  
  return {
   DungeonForge.FLOOR: "white",
   DungeonForge.WALL: "black",
   DungeonForge.UP: "green",
   DungeonForge.DOWN: "red",
  }[tile]
```

### Walkable Dungeon Tiles

Now add an is_walkable() method.

```
def is_walkable(self, x, y):
```

The Player can walk on floors and stairs but not walls.

Because walls are the only unwalkable dungeon tiles, we only need to check that the selected tile isn’t a wall.

```
return self.tile_at(x, y) != DungeonForge.WALL
```

The complete method should look like this:

```
def is_walkable(self, x, y):
  return self.tile_at(x, y) != DungeonForge.WALL
```

### Changing Dungeon Levels

![Image](https://cdn-images-1.medium.com/max/800/1*u7Nc66LB0aZiqwtVea18vg.gif)

We also need a method that changes the level being displayed.

Add a set_level() method that takes the new level as a parameter.

```
def set_level(self, level):
```

First, we’ll make sure the requested level exists.

```
if not 0 <= level < len(self.map_array):
   raise ValueError(
    f"Dungeon level {level} is out of range."
   )
```

If the level is valid, we’ll update current_level.

```
self.current_level = level
```

The complete method should look like this:

```
def set_level(self, level):
  if not 0 <= level < len(self.map_array):
   raise ValueError(
    f"Dungeon level {level} is out of range."
   )
   
  self.current_level = level
```

The complete DungeonMapGenerator should now look like this:

```
class DungeonMapGenerator(MapGenerator, DungeonForge):
 def __init__(self, seed, map_size=100):
  MapGenerator.__init__(self, seed, map_size)
  
  DungeonForge.__init__(
   self,
   seed=seed,
   level_size=map_size,
  )
  
  self.map_array = self.generate()
  
  self.map_size = self.level_size
  
  self.current_level = 0
  
 def tile_at(self, x, y):
  return self.map_array[self.current_level][y][x]
  
 def tile_color(self, x, y):
  tile = self.tile_at(x, y)
  
  return {
   DungeonForge.FLOOR: "white",
   DungeonForge.WALL: "black",
   DungeonForge.UP: "green",
   DungeonForge.DOWN: "red",
  }[tile]
  
 def is_walkable(self, x, y):
  return self.tile_at(x, y) != DungeonForge.WALL
  
 def set_level(self, level):
  if not 0 <= level < len(self.map_array):
   raise ValueError(
    f"Dungeon level {level} is out of range."
   )
   
  self.current_level = level
```

### Entering a Dungeon

![Image](https://cdn-images-1.medium.com/max/800/1*XI6ZGFOD8b1Q2D35FvglJg.gif)

Now we need to update enter_local_map() so that it creates a DungeonMapGenerator when the Player enters a dungeon.

Inside of the method, find the condition that selects the local generator.

Add another condition between the Town and wilderness conditions.

```
if isinstance(location, Town):
   self.local_generator = TownMapGenerator(
    biome_color,
    seed,
   )
   
  elif isinstance(location, Dungeon):
   self.local_generator = DungeonMapGenerator(seed)
   
  else:
   self.local_generator = LocalMapGenerator(
    biome_color,
    seed,
   )
```

Dungeons don’t use the overworld biome color, so we only need to pass in the seed.

Unlike wilderness and town maps, the Player won’t enter a dungeon from one of its borders.

DungeonForge stores the coordinates of the stairs leading out of the dungeon in the entrance attribute. We’ll place the Player there.

Before the existing local entrance code, add the following condition:

```
if isinstance(
   self.local_generator,
   DungeonMapGenerator,
  ):
   player.lx, player.ly = self.local_generator.entrance
   player.lz = 0
```

Then place the existing entrance code inside of an else statement.

```
else:
   size = self.local_generator.map_size
   
   mid = size // 2
   
   entrances = {
    "north": (mid, size - 1),
    "northwest": (size - 1, size - 1),
    "northeast": (0, size - 1),
    "south": (mid, 0),
    "southwest": (size - 1, 0),
    "southeast": (0, 0),
    "west": (size - 1, mid),
    "east": (0, mid),
   }
   
   player.lx, player.ly = entrances.get(
    player.last_overworld_direction,
    (mid, mid),
   )
   
   player.lx, player.ly = (
    self.local_generator.get_nearest_walkable_tile(
     player.lx,
     player.ly,
    )
   )
   
   player.lz = 0
```

The final line that changes the current map generator should remain outside of the condition.

```
self.current_map_generator = self.local_generator
```

When entering a dungeon, the Player will now appear on its green upward staircase on level 0.

### Using Dungeon Stairs

Now we’ll allow the Player to move between dungeon levels.

Inside of the Game class, create a use_dungeon_stairs() method.

```
def use_dungeon_stairs(self):
```

Inside of the method, store the Player and the current dungeon generator in local variables.

```
player = self.player

dungeon = self.local_generator
```

Then get the dungeon tile underneath the Player.

```
tile = dungeon.tile_at(
   player.lx,
   player.ly,
  )
```

First, we’ll check whether the Player is standing on a green upward staircase.

```
if tile == DungeonForge.UP:
```

If the Player is on level 0, the staircase leads out of the dungeon.

```
if player.lz == 0:
    self.exit_local_map()
```

Otherwise, we’ll subtract one from the Player’s local z coordinate.

```
else:
    player.lz -= 1
```

Then we’ll update the dungeon’s current level.

```
dungeon.set_level(player.lz)
```

Next, we’ll check whether the Player is standing on a red downward staircase.

We’ll also make sure there is another dungeon level below the current one.

```
elif (
   tile == DungeonForge.DOWN
   and player.lz < len(dungeon.map_array) - 1
  ):
```

If both conditions are true, we’ll increase the Player’s local z coordinate and update the dungeon level.

```
player.lz += 1
```

```
dungeon.set_level(player.lz)
```

The complete use_dungeon_stairs() method should look like this:

```
def use_dungeon_stairs(self):
  player = self.player
  
  dungeon = self.local_generator
  
  tile = dungeon.tile_at(
   player.lx,
   player.ly,
  )
  
  if tile == DungeonForge.UP:
   if player.lz == 0:
    self.exit_local_map()
    
   else:
    player.lz -= 1
    
    dungeon.set_level(player.lz)
    
  elif (
   tile == DungeonForge.DOWN
   and player.lz < len(dungeon.map_array) - 1
  ):
   player.lz += 1
   
   dungeon.set_level(player.lz)
```

### Updating the Map Control

The number 5 currently exits every local map.

We need to make it use the stairs whenever the Player is inside of a dungeon.

Inside of move_player(), find the condition that handles the “in” direction.

```
if direction == "in":
```

The first condition will remain the same. If the Player is on the overworld, they’ll enter the current local map.

```
if self.player.lx is None:
    self.enter_local_map()
```

Next, check whether the current local generator is a DungeonMapGenerator.

```
elif isinstance(
    self.local_generator,
    DungeonMapGenerator,
   ):
    self.use_dungeon_stairs()
```

If the Player is inside of another type of local map, pressing 5 will continue returning them to the overworld.

```
else:
    self.exit_local_map()
```

The updated beginning of move_player() should look like this:

```
def move_player(self, direction):
  if direction == "in":
   if self.player.lx is None:
    self.enter_local_map()
    
   elif isinstance(
    self.local_generator,
    DungeonMapGenerator,
   ):
    self.use_dungeon_stairs()
    
   else:
    self.exit_local_map()
```

The rest of move_player() can remain the same.

### Exploring the Dungeon

Run the project and move the Player onto a dungeon marked with the letter D.

Press 5 to enter it.

![Image](https://cdn-images-1.medium.com/max/800/1*XI6ZGFOD8b1Q2D35FvglJg.gif)

The Player will appear on the green staircase on level 0.

White tiles are walkable floors, while black tiles are walls. The Player can move across the floor but cannot move through the walls.

Move onto a red staircase and press 5 to travel down to the next level.

![Image](https://cdn-images-1.medium.com/max/800/1*u7Nc66LB0aZiqwtVea18vg.gif)

The Player’s local z coordinate will increase when they move down and decrease when they move back up.

To leave the dungeon, return to the green staircase on level 0 and press 5.

The Player will return to the same dungeon tile on the overworld.

![Image](https://cdn-images-1.medium.com/max/800/1*nLIXMC8YBTDYXW69HD5BlA.gif)

The overworld, wilderness, towns, and multi-level dungeons are now connected into one procedural game world.

