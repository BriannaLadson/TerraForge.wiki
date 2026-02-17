# How to Generate an Overworld Map in Python Tkinter with TerraForge
![1_9z0wO49PraT4_uQASkx-vQ](https://github.com/user-attachments/assets/24ce9fa3-424a-4923-b193-128dc162de97)

***
## Introduction
![Map Zoom (2)](https://github.com/user-attachments/assets/1b09bdb4-2a61-4b5a-9233-840b20a4db9e)

In this guide, you’ll use the TerraForge library to generate an overworld and then display it as a 2D tile map in Python Tkinter.

In order to do this, you’ll:
* Create the 2D tile map.
* Generate the overworld terrain using TerraForge.
* Add the ability to zoom in and out.
* Add the player to the map.
* Allow the player to move on the map.

This project lays the foundation for building exploration-based RPGs, simulation games, or sandbox systems in Python.

***
## Installing and Upgrading TerraForge
In order to complete this project, you will need to install or upgrade to [TerraForge v1.3.1](https://pypi.org/project/terraforge-core/) or later, along with its dependencies.

To install the dependencies, open up the command prompt and enter:

```
pip install noise numpy pillow
```

To install TerraForge, enter:

```
pip install terraforge-core
```

To upgrade TerraForge, enter:

```
pip install terraforge-core --upgrade
```

***
## Starter Code
This is the starter code for the project. It creates a full screen Tkinter window as well as imports the TerraForge library for later use.

```
from tkinter import *
from terraforge import *

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
if __name__ == "__main__":
 root = Root()
 
 root.mainloop()
```

### Result
This is what you should see when you run the code.

![1_9e_7ORJL0yJypGRQxdBHJA](https://github.com/user-attachments/assets/ec14df58-3536-486b-aa7d-448bbb6a1500)

***
## Creating the 2D Tile Map
### Creating the Canvas
We’ll start by creating the 2D tile map as a class that inherits from Tkinter’s Canvas class.

```
class TileMap(Canvas):
```

The canvas needs a parent so we’ll make that a parameter in the __init__ function.

```
class TileMap(Canvas):
  def __init__(self, parent):
```

The tile map is going to have a thin black border around it so we’ll pass in the **highlightbackground** and **highlightthickness** options into the **super().__init__**, along with the parent widget.

```
class TileMap(Canvas):
 def __init__(self, parent):
  super().__init__(parent, highlightbackground="black", highlightthickness=2)
```

We’ll go ahead and get the tile map up on the screen by initializing it inside of the Root class and then displaying it using the pack method.

```
self.tile_map = TileMap(self)
self.tile_map.pack(fill=BOTH, expand=1)
```

This is what you should see if you run the code.

![1_QJ_I1xpF52FgDq-EddqbUg](https://github.com/user-attachments/assets/a8779762-98ac-481e-8c21-b42d0e06b9d1)

### Drawing the Tiles
The next goal is to get some tiles up on the canvas so we’ll start by defining the minimum and maximum number of tiles we’ll allow inside of the TileMap class.

```
self.min_tiles = 11
self.max_tiles = 51
```

Next, we’ll set the starting number of tiles.

```
self.map_size = 11
```

Then we’ll create an empty list that’s going to store all of the tile rectangles.

```
self.tiles = []
```

Now, we’ll add a method to TileMap that’s responsible for drawing the tiles.

```
def draw_tiles(self):
```

Inside of the method we’ll get the canvas width and height.

```
canvas_width = self.winfo_width()
canvas_height = self.winfo_height()
```

After that we’ll calculate the width and height of each tile.

```
tile_width = canvas_width / self.map_size
tile_height = canvas_height / self.map_size
```

Now, we’ll begin drawing the tiles, but only if **self.tiles** is empty.

```
if not self.tiles:
```

Next, we’ll delete any item on the canvas that has the tag “tile”.

```
if not self.tiles:
   self.delete("tile")
```

Then we want to iterate through each y or row in the map and create an empty list to store the rectangles for that row.

```
for sy in range(self.map_size):
    row = []
```

We’ll iterate through each x inside of the row.

```
for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
```

Next, we’ll calculate the x,y position for the top left corner of the rectangle.

```
for sy in range(self.map_size):
   row = []
    
   for sx in range(self.map_size):
      tx = sx * tile_width
      ty = sy * tile_height
```

Then we draw the rectangle on the canvas using the x,y position while calculating the x,y position of the bottom right corner.

```
for sy in range(self.map_size):
  row = []
    
  for sx in range(self.map_size):
    tx = sx * tile_width
    ty = sy * tile_height
     
    rect = self.create_rectangle(
      tx, ty,
      tx + tile_width, ty + tile_height,
    )
```

We’ll also tag the rectangle with the string “tile” and set the rectangle line width to 2.

```
rect = self.create_rectangle(
  tx, ty,
  tx + tile_width, ty + tile_height,
  tags="tile",
  width=2,
)
```

Now, we’ll store the rectangle inside of the row list and then store the row list inside of the tiles list.

```
for sy in range(self.map_size):
  row = []
    
  for sx in range(self.map_size):
    tx = sx * tile_width
    ty = sy * tile_height
     
    rect = self.create_rectangle(
      tx, ty,
      tx + tile_width, ty + tile_height,
      tags="tile",
      width=2,
    )
     
    row.append(rect)
     
  self.tiles.append(row)
```

We’ll add a new method to **TileMap** called **update_map**, which will run every time the tile map needs to be updated.

```
def update_map(self, event=None):
```

Inside we’ll update the canvas widget.

```
self.update_idletasks()
```

Then we’ll call **draw_tiles**.

```
self.draw_tiles()
```

Finally, we want to bind the **update_map** method to a configure event so that every time the canvas changes, **update_map** is automatically called. We’ll do this inside of **TileMap**.

```
self.bind("<Configure>", self.update_map)
```

### Section Code
This is the code for this section.

```
from tkinter import *
from terraforge import *

class Root(Tk):
  def __init__(self):
    super().__init__()
    self.state("zoomed")
  
    self.tile_map = TileMap(self)
    self.tile_map.pack(fill=BOTH, expand=1)
  
class TileMap(Canvas):
  def __init__(self, parent):
    super().__init__(parent, highlightbackground="black", highlightthickness=2)
  
    self.min_tiles = 11
    self.max_tiles = 51
  
    self.map_size = 11
  
    self.tiles = []
  
    self.bind("<Configure>", self.update_map)
  
  def update_map(self, event=None):
    self.update_idletasks()
  
    self.draw_tiles()
  
  def draw_tiles(self):
    canvas_width = self.winfo_width()
    canvas_height = self.winfo_height()
  
    tile_width = canvas_width / self.map_size
    tile_height = canvas_height / self.map_size
  
    if not self.tiles:
     self.delete("tile")
   
    for sy in range(self.map_size):
      row = []
    
      for sx in range(self.map_size):
       tx = sx * tile_width
       ty = sy * tile_height
     
       rect = self.create_rectangle(
        tx, ty,
        tx + tile_width, ty + tile_height,
        tags="tile",
        width=2,
       )
     
       row.append(rect)
     
      self.tiles.append(row)
  
if __name__ == "__main__":
 root = Root()
 
 root.mainloop()
```

### Result
If you run the code, you should see a simple tile map drawn onto the canvas.

![1_OW3P2u_lUgcZL5JoOjNm8w](https://github.com/user-attachments/assets/3de04ea0-7583-4265-ba3a-71488e43e2b8)

***
## Generating the Overworld
Now, we’re going to generate an overworld biome map using TerraForge and display it on the tile map.

The first step is to initialize the TerraForge generator inside of the Root class.

```
self.overworld_generator = TerraForge()
```

TerraForge has a lot of different parameters that you can tweak to generate a map that’s to your liking. But, to keep things simple in this tutorial we’ll just use the default settings. If you’re interested in those parameters you can read about them on the library’s [wiki](https://github.com/BriannaLadson/TerraForge/wiki).

![1_yQA6B3ebsjLXb2tGKeH6rw](https://github.com/user-attachments/assets/e67f884d-62ff-45a1-a38a-8538188a036e)

For reference, this is what the default map looks like.

![1_W4pEGK6TsoBsO4pKWrs4Ag](https://github.com/user-attachments/assets/9afc2f87-b518-4043-be48-7eb4106a87d1)

Since we’re using the default parameters that means we don’t have to pass anything into the TerraForge instance.

The next step is to generate the map.

```
self.overworld_generator.generate_noise()
```

Next, we’ll go inside of the **TileMap** class and make the generator an attribute so we can easily call it inside of the **TileMap** methods. Since the generator is attached to the **Root** or parent class, we can just borrow it from there.

```
self.overworld_generator = parent.overworld_generator
```

We already have the code that draws the tile rectangles inside of draw_tiles. Now, we just need to update the rectangle color to whatever the color is on the generated overworld map.

After the if statement inside of **draw_tiles**, we’ll get half of the current map size.

```
half = self.map_size // 2
```

Next we need to loop through every tile currently visible on screen.

```
for sy in range(self.map_size):
   for sx in range(self.map_size):
    pass
```

Then, we convert the screen tile position into the world position that it should display.

```
wx = self.player_x - half + sx
wy = self.player_y - half + sy
```

Before we grab a color, we should make sure the world coordinates are valid. If the player is near the edge of the world, some visible tiles will be outside the map bounds.

```
if 0 <= wx < self.overworld_generator.map_size and 0 <= wy < self.overworld_generator.map_size:
     pass
```

If the tile is in bounds, we can pass the world coordinates into TerraForge’s **tile_color** method to get the correct color for that tile.

```
if 0 <= wx < self.overworld_generator.map_size and 0 <= wy < self.overworld_generator.map_size:
     color = self.overworld_generator.tile_color(wx, wy)
```

If the tile is out of bounds, we’ll just color it black.

```
else:
  color = "black"
```

Now that we have the correct color, we need to update the correct rectangle on the canvas.

First, we calculate where the rectangle should be drawn.

```
tx = sx * tile_width
ty = sy * tile_height
```

Then we grab the correct rectangle from the self.tiles list.

```
rect = self.tiles[sy][sx]
```

Now, we update its position and color.

```
self.coords(
     rect,
     tx, ty,
     tx + tile_width, ty + tile_height,
    )
    
    self.itemconfig(rect, fill=color)
```

The last thing we have to do is set the default player x,y coordinate inside of the TileMap class.

We’ll place the player in the middle of the map.

```
self.player_x = self.max_tiles // 2
self.player_y = self.max_tiles // 2
```

### Section Code
Here is the full code for this section.

```
from tkinter import *
from terraforge import *

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.overworld_generator = TerraForge()
  self.overworld_generator.generate_noise()
  
  self.tile_map = TileMap(self)
  self.tile_map.pack(fill=BOTH, expand=1)
  
class TileMap(Canvas):
 def __init__(self, parent):
  super().__init__(parent, highlightbackground="black", highlightthickness=2)
  
  self.overworld_generator = parent.overworld_generator
  
  self.min_tiles = 11
  self.max_tiles = 51
  
  self.map_size = 11
  
  self.tiles = []
  
  self.player_x = self.max_tiles // 2
  self.player_y = self.max_tiles // 2
  
  self.bind("<Configure>", self.update_map)
  
 def update_map(self, event=None):
  self.update_idletasks()
  
  self.draw_tiles()
  
 def draw_tiles(self):
  canvas_width = self.winfo_width()
  canvas_height = self.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  if not self.tiles:
   self.delete("tile")
   
   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
     
     rect = self.create_rectangle(
      tx, ty,
      tx + tile_width, ty + tile_height,
      tags="tile",
      width=2,
     )
     
     row.append(rect)
     
    self.tiles.append(row)
    
  half = self.map_size // 2
  
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
    
    if 0 <= wx < self.overworld_generator.map_size and 0 <= wy < self.overworld_generator.map_size:
     color = self.overworld_generator.tile_color(wx, wy)
     
    else:
     color = "black"
     
    tx = sx * tile_width
    ty = sy * tile_height
    
    rect = self.tiles[sy][sx]
    
    self.coords(
     rect,
     tx, ty,
     tx + tile_width, ty + tile_height,
    )
    
    self.itemconfig(rect, fill=color)
  
if __name__ == "__main__":
 root = Root()
 
 root.mainloop()
```

### Result
When you run the code, you should be able to see a small section of the overworld map.

![1_tq6Z_msmj10ZZ5iDUjIALw](https://github.com/user-attachments/assets/7a179762-e43a-497a-aac1-6e3b1793225f)

***
## Adding Zoom
One way to see more of the overworld map is by adding zoom.

Inside of the Root class we’ll bind the zoom functions to the plus (+) and minus (-) buttons.

```
self.bind('<+>', self.tile_map.zoom_in)
self.bind('<minus>', self.tile_map.zoom_out)
```

Now, we need to create the zoom_in and zoom_out methods for the TileMap class.

Let’s start with zoom_in.

```
def zoom_in(self, event=None):
```

First, we’ll subtract the current map size by 2.

```
self.map_size -= 2
```

Then, we’ll make sure that the map size isn’t less than the min_tiles.

```
if self.map_size < self.min_tiles:
   self.map_size = self.min_tiles
```

Finally, we’ll clear out the tiles list and then call update_map.

```
self.tiles = []
  
self.update_map()
```

Zoom_out is similar but instead we’ll add 2 to the map size.

```
def zoom_out(self, event=None):
  self.map_size += 2
```

Then we’ll make sure that map size isn’t greater than max tiles.

```
if self.map_size > self.max_tiles:
   self.map_size = self.max_tiles
```

Finally, we’ll clear the tiles list and call update_map.

```
self.tiles = []
  
self.update_map()
```

### Section Code
Here’s the full code for this section.

```
from tkinter import *
from terraforge import *

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.overworld_generator = TerraForge()
  self.overworld_generator.generate_noise()
  
  self.tile_map = TileMap(self)
  self.tile_map.pack(fill=BOTH, expand=1)
  
  self.bind('<+>', self.tile_map.zoom_in)
  self.bind('<minus>', self.tile_map.zoom_out)
  
class TileMap(Canvas):
 def __init__(self, parent):
  super().__init__(parent, highlightbackground="black", highlightthickness=2)
  
  self.overworld_generator = parent.overworld_generator
  
  self.min_tiles = 11
  self.max_tiles = 51
  
  self.map_size = 11
  
  self.tiles = []
  
  self.player_x = self.max_tiles // 2
  self.player_y = self.max_tiles // 2
  
  self.bind("<Configure>", self.update_map)
  
 def update_map(self, event=None):
  self.update_idletasks()
  
  self.draw_tiles()
  
 def draw_tiles(self):
  canvas_width = self.winfo_width()
  canvas_height = self.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  if not self.tiles:
   self.delete("tile")
   
   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
     
     rect = self.create_rectangle(
      tx, ty,
      tx + tile_width, ty + tile_height,
      tags="tile",
      width=2,
     )
     
     row.append(rect)
     
    self.tiles.append(row)
    
  half = self.map_size // 2
  
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
    
    if 0 <= wx < self.overworld_generator.map_size and 0 <= wy < self.overworld_generator.map_size:
     color = self.overworld_generator.tile_color(wx, wy)
     
    else:
     color = "black"
     
    tx = sx * tile_width
    ty = sy * tile_height
    
    rect = self.tiles[sy][sx]
    
    self.coords(
     rect,
     tx, ty,
     tx + tile_width, ty + tile_height,
    )
    
    self.itemconfig(rect, fill=color)
    
 def zoom_in(self, event=None):
  self.map_size -= 2
  
  if self.map_size < self.min_tiles:
   self.map_size = self.min_tiles
   
  self.tiles = []
  
  self.update_map()
  
 def zoom_out(self, event=None):
  self.map_size += 2
  
  if self.map_size > self.max_tiles:
   self.map_size = self.max_tiles
   
  self.tiles = []
  
  self.update_map()
  
if __name__ == "__main__":
 root = Root()
 
 root.mainloop()
```

### Result
When you run the code, you should be able to zoom the map in and out by using the plus (+) and (-) minus buttons.

![1_CPgV7Z_dwRGpZWF0urj_Qg](https://github.com/user-attachments/assets/b9a026e8-f24c-420f-bdfa-e76c3769b2e0)

***
## Drawing the Player
The next step is to draw the player on the map as a circle.

First, we’ll add a new method to the TileMap class called draw_player.

```
def draw_player(self):
```

The player circle is going to be drawn in the middle of the center tile so we need to calculate the tile’s width and height.

```
tile_width = self.winfo_width() / self.map_size
tile_height = self.winfo_height() / self.map_size
```

We’re going to make the player circle half the size of the tile.

```
player_scale = .5
```

Normally, if the tiles aren’t perfect squares, it causes the player circle to become an oval. We’ll prevent this by either selecting the tile width or tile height, whichever is the smallest. Then we’ll multiply the smallest value by the player scale to get the circle size.

```
size = min(tile_width, tile_height) * player_scale
```

Then we’ll divide the size by 2 to get the circle’s radius.

```
r = size / 2
```

Next, we need to get the center tile of the map.

```
center = self.map_size // 2
```

Now, we need to calculate the middle of the center tile.

```
cx = (center + .5) * tile_width
cy = (center + .5) * tile_height
```

Before drawing the player circle, we want to make sure one hasn’t already been created.

```
if not hasattr(self, "player_item"):
```

If the player circle hasn’t been drawn yet, then we want to draw one. We’ll use the center x and center y to calculate the coordinates for the circle and make it red.

```
if not hasattr(self, "player_item"):
   self.player_item = self.create_oval(
    cx - r, cy - r,
    cx + r, cy + r,
    fill="red"
   )
```

If a player circle has been created, we’ll just update its coordinates.

```
else:
   self.coords(
    self.player_item,
    cx - r, cy - r,
    cx + r, cy + r,
   )
```

Then, we need to raise the player circle to the top layer of the canvas or it will disappear behind the tiles whenever the map is updated.

```
self.tag_raise(self.player_item)
```

Finally, we’ll call draw_player inside of the update_map method.

```
self.draw_player()
```

### Section Code
Here is the code this section.

```
from tkinter import *
from terraforge import *

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.overworld_generator = TerraForge()
  self.overworld_generator.generate_noise()
  
  self.tile_map = TileMap(self)
  self.tile_map.pack(fill=BOTH, expand=1)
  
  self.bind('<+>', self.tile_map.zoom_in)
  self.bind('<minus>', self.tile_map.zoom_out)
  
class TileMap(Canvas):
 def __init__(self, parent):
  super().__init__(parent, highlightbackground="black", highlightthickness=2)
  
  self.overworld_generator = parent.overworld_generator
  
  self.min_tiles = 11
  self.max_tiles = 51
  
  self.map_size = 11
  
  self.tiles = []
  
  self.player_x = self.max_tiles // 2
  self.player_y = self.max_tiles // 2
  
  self.bind("<Configure>", self.update_map)
  
 def update_map(self, event=None):
  self.update_idletasks()
  
  self.draw_tiles()
  
  self.draw_player()
  
 def draw_tiles(self):
  canvas_width = self.winfo_width()
  canvas_height = self.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  if not self.tiles:
   self.delete("tile")
   
   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
     
     rect = self.create_rectangle(
      tx, ty,
      tx + tile_width, ty + tile_height,
      tags="tile",
      width=2,
     )
     
     row.append(rect)
     
    self.tiles.append(row)
    
  half = self.map_size // 2
  
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
    
    if 0 <= wx < self.overworld_generator.map_size and 0 <= wy < self.overworld_generator.map_size:
     color = self.overworld_generator.tile_color(wx, wy)
     
    else:
     color = "black"
     
    tx = sx * tile_width
    ty = sy * tile_height
    
    rect = self.tiles[sy][sx]
    
    self.coords(
     rect,
     tx, ty,
     tx + tile_width, ty + tile_height,
    )
    
    self.itemconfig(rect, fill=color)
    
 def draw_player(self):
  tile_width = self.winfo_width() / self.map_size
  tile_height = self.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
  r = size / 2
  
  center = self.map_size // 2
  
  cx = (center + .5) * tile_width
  cy = (center + .5) * tile_height
  
  if not hasattr(self, "player_item"):
   self.player_item = self.create_oval(
    cx - r, cy - r,
    cx + r, cy + r,
    fill="red"
   )
   
  else:
   self.coords(
    self.player_item,
    cx - r, cy - r,
    cx + r, cy + r,
   )
   
  self.tag_raise(self.player_item)
    
 def zoom_in(self, event=None):
  self.map_size -= 2
  
  if self.map_size < self.min_tiles:
   self.map_size = self.min_tiles
   
  self.tiles = []
  
  self.update_map()
  
 def zoom_out(self, event=None):
  self.map_size += 2
  
  if self.map_size > self.max_tiles:
   self.map_size = self.max_tiles
   
  self.tiles = []
  
  self.update_map()
  
if __name__ == "__main__":
 root = Root()
 
 root.mainloop()
```

### Result
If you run the code, you should see a red circle directly in the middle of the map.

![1_n01Q6cZ9FY_7eYpv_YmNzg](https://github.com/user-attachments/assets/f0eb925c-bfd5-49f7-abdc-caf2ca9c81eb)

***
## Adding Player Movement
The last thing left to do is add player movement.

We’ll start with binding each of the arrow keys inside of the Root class.

```
self.bind("<Left>", self.tile_map.move_left)
self.bind("<Right>", self.tile_map.move_right)
self.bind("<Up>", self.tile_map.move_up)
self.bind("<Down>", self.tile_map.move_down)
```

Now, we’ll go through and add each of the movement methods to the TileMap class, starting with move_left.

```
def move_left(self, event=None):
  pass
```

If player_x is greater than 0 or not on the left edge of the map, we’ll decrease player_x by 1 and move the player left. Then we’ll update the map.

```
def move_left(self, event=None):
  if self.player_x > 0:
   self.player_x -= 1
   
   self.update_map()
```

We’ll do the same with move_right by making sure the player_x isn’t right up against the right edge of the map, then we’ll add 1 to move the player right.

```
def move_up(self, event=None):
  if self.player_y > 0:
   self.player_y -= 1
   
   self.update_map()
```

Finally, we’ll make sure the player_y isn’t up against the bottom edge and then add 1 to move the player down.

```
def move_down(self, event=None):
  if self.player_y < self.overworld_generator.map_size - 1:
   self.player_y += 1
   
   self.update_map()
```

### Complete Code
Here’s the full code for the entire project.

```
from tkinter import *
from terraforge import *

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.overworld_generator = TerraForge()
  self.overworld_generator.generate_noise()
  
  self.tile_map = TileMap(self)
  self.tile_map.pack(fill=BOTH, expand=1)
  
  self.bind('<+>', self.tile_map.zoom_in)
  self.bind('<minus>', self.tile_map.zoom_out)
  
  self.bind("<Left>", self.tile_map.move_left)
  self.bind("<Right>", self.tile_map.move_right)
  self.bind("<Up>", self.tile_map.move_up)
  self.bind("<Down>", self.tile_map.move_down)
  
class TileMap(Canvas):
 def __init__(self, parent):
  super().__init__(parent, highlightbackground="black", highlightthickness=2)
  
  self.overworld_generator = parent.overworld_generator
  
  self.min_tiles = 11
  self.max_tiles = 51
  
  self.map_size = 11
  
  self.tiles = []
  
  self.player_x = self.max_tiles // 2
  self.player_y = self.max_tiles // 2
  
  self.bind("<Configure>", self.update_map)
  
 def update_map(self, event=None):
  self.update_idletasks()
  
  self.draw_tiles()
  
  self.draw_player()
  
 def draw_tiles(self):
  canvas_width = self.winfo_width()
  canvas_height = self.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  if not self.tiles:
   self.delete("tile")
   
   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
     
     rect = self.create_rectangle(
      tx, ty,
      tx + tile_width, ty + tile_height,
      tags="tile",
      width=2,
     )
     
     row.append(rect)
     
    self.tiles.append(row)
    
  half = self.map_size // 2
  
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
    
    if 0 <= wx < self.overworld_generator.map_size and 0 <= wy < self.overworld_generator.map_size:
     color = self.overworld_generator.tile_color(wx, wy)
     
    else:
     color = "black"
     
    tx = sx * tile_width
    ty = sy * tile_height
    
    rect = self.tiles[sy][sx]
    
    self.coords(
     rect,
     tx, ty,
     tx + tile_width, ty + tile_height,
    )
    
    self.itemconfig(rect, fill=color)
    
 def draw_player(self):
  tile_width = self.winfo_width() / self.map_size
  tile_height = self.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
  r = size / 2
  
  center = self.map_size // 2
  
  cx = (center + .5) * tile_width
  cy = (center + .5) * tile_height
  
  if not hasattr(self, "player_item"):
   self.player_item = self.create_oval(
    cx - r, cy - r,
    cx + r, cy + r,
    fill="red"
   )
   
  else:
   self.coords(
    self.player_item,
    cx - r, cy - r,
    cx + r, cy + r,
   )
   
  self.tag_raise(self.player_item)
    
 def zoom_in(self, event=None):
  self.map_size -= 2
  
  if self.map_size < self.min_tiles:
   self.map_size = self.min_tiles
   
  self.tiles = []
  
  self.update_map()
  
 def zoom_out(self, event=None):
  self.map_size += 2
  
  if self.map_size > self.max_tiles:
   self.map_size = self.max_tiles
   
  self.tiles = []
  
  self.update_map()
  
 def move_left(self, event=None):
  if self.player_x > 0:
   self.player_x -= 1
   
   self.update_map()
   
 def move_right(self, event=None):
  if self.player_x < self.overworld_generator.map_size - 1:
   self.player_x += 1
   
   self.update_map()
   
 def move_up(self, event=None):
  if self.player_y > 0:
   self.player_y -= 1
   
   self.update_map()
   
 def move_down(self, event=None):
  if self.player_y < self.overworld_generator.map_size - 1:
   self.player_y += 1
   
   self.update_map()
  
if __name__ == "__main__":
 root = Root()
 
 root.mainloop()
```

### Result
If you run the code, you should be able to move the player in all 4 directions while staying within the map boundaries.

![Map Zoom (2)](https://github.com/user-attachments/assets/d3c0af4d-3db3-480e-8e2e-c96cbd40d64f)

***
## Conclusion
You now have a procedural overworld map with zoom and player movement. This foundation can be expanded into RPGs, simulations, or sandbox-style games.