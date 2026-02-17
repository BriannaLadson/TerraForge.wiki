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
