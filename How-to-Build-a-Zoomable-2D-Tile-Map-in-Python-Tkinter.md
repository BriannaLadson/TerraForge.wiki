# How to Build a Zoomable 2D Tile Map in Python Tkinter
![1__34-3paqOFMuobyF1kTSBw](https://github.com/user-attachments/assets/f26367ee-7d9c-4f55-9999-9c0eb88e0368)

***
## Introduction
![1_wqJzqGS68bry5bynPA-kKA](https://github.com/user-attachments/assets/d98a0f72-9dcb-4c5f-a246-a678cf20e0fa)

In this guide, you’ll create a 2D tile map in Python Tkinter that you can zoom in and out of.

In order to do this, you’ll:
* Create the 2D tile map.
* Add the ability to zoom in and out.
* Add the player to the map.
* And finally, allow the player to move on the map.

***
## Starter Code
This is the starter code for the project. It creates a fullscreen Tkinter window as well as imports the random module, which we’ll be using later.

```
from tkinter import *
import random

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

![1_BBKLQLNv3qm0rjyxbtNqhw](https://github.com/user-attachments/assets/be2c128b-51fe-472a-8270-b6d84b8ca633)

***
## Creating the 2D Tile Map
The first step is to create the 2D tile map.

### Creating the Canvas
We’ll need a Canvas widget so we can draw the map onto it.

We’ll initialize the canvas inside of the Root class. We’ll also use highlight background and highlight thickness to give the canvas a black border.

```
self.canvas = Canvas(self, highlightbackground="black", highlightthickness=2)

```

Then we’ll display it while making sure it completely fills the root window and expands with it.

```
self.canvas.pack(fill=BOTH, expand=1)
```

If you run the code, you should see the canvas with a black border around it.

![1_7YKaOrqiIIYCsY9Rb0DQ9Q](https://github.com/user-attachments/assets/f0655abb-6a67-4d68-972d-285662b72de4)

### How to Zoom In and Out
Zooming a 2D tile map means changing how much of the world is visible on the screen.

A tile map is made up of rectangular tiles that represent sections of the world. To create a zoom effect, we change the size of each tile.

* When tiles get smaller, more tiles fit on the screen, which creates the effect of zooming out.
* When tiles get larger, fewer tiles fit on the screen, which creates the effect of zooming in.

What we need to do for this project is define the minimum and maximum number of tiles allowed on screen.

Inside of the Root class, we’ll do:

```
self.min_tiles = 11
self.max_tiles = 51
```

Then we’ll set the starting map size to a number between min_tiles and max_tiles. It needs to be an odd number to keep the player positioned in the exact center tile later on.

```
self.map_size = 11
```

### Drawing the Tiles
The next step is to draw the map tiles onto the canvas.

If you’re interested in the math behind drawing 2D tile maps, you can look at the article [“How to Draw a 2D Tile Map in Python Tkinter”](https://github.com/BriannaLadson/TerraForge/wiki/How-to-Draw-a-2D-Tile-Map-in-Python-Tkinter) and then come back.

The next thing we’ll do is add a method called draw_tiles to the Root class.

```
def draw_tiles(self):
  pass
```

Then, we’ll get the canvas’ width and height.

```
def draw_tiles(self):
  canvas_width = self.canvas.winfo_width()
  canvas_height = self.canvas.winfo_height()
```

Now, we’ll calculate the tile size by dividing the canvas width and height by the number of tiles on the map.

```
tile_width = canvas_width / self.map_size
tile_height = canvas_height / self.map_size
```

We need to store the rectangles that represent the tiles in a list so that we can modify them later. Let’s create a list called tiles inside of the Root class.

```
self.tiles = []
```

Back inside of the draw_tiles method, we want to draw the rectangles only if the tiles list is empty.

```
if not self.tiles:
```

Next, we’re going to delete any item on the canvas that has the tag “tile”. We’ll tag every tile rectangle as “tile” so we can delete and rebuild them when zooming.

```
if not self.tiles:
  self.canvas.delete("tile")
```

Now we want to iterate through each y or row in the map and create an empty list to store the rectangles for that row.

```
if not self.tiles:
  self.canvas.delete("tile") 
  
  for sy in range(self.map_size):
    row = []
```

Then we want to iterate through each x inside of the row.

```
if not self.tiles:
  self.canvas.delete("tile") 

  for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
```

Next, we have to calculate the x, y position for the top left corner of the rectangle.

```
if not self.tiles:
  self.canvas.delete("tile") 

  for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
```

Then we draw the rectangle on the canvas using the x,y position while calculating the x,y position of the bottom right corner. We’ll also give it a tag called tile so that we could delete the rectangle later.

```
if not self.tiles:
  self.canvas.delete("tile")   

  for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
     
     rect = self.canvas.create_rectangle(
      tx, ty,
      tx + tile_width , ty + tile_height,
      tags="tile",
     )
```

Now, we’ll store the rectangle inside of the row list and then store the row list inside of the tiles list.

```
if not self.tiles:
 self.canvas.delete("tile")  

  for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
     
     rect = self.canvas.create_rectangle(
      tx, ty,
      tx + tile_width , ty + tile_height,
      tags="tile",
     )
     
     row.append(rect)
     
    self.tiles.append(row)
```

To get the tiles to show up on the canvas we now need to create a method called update_map. This method will run every time we need to update the tile map.

```
def update_map(self, event=None):
  pass
```

The first thing we want to do in this method is update the canvas widget.

```
def update_map(self, event=None):
  self.canvas.update_idletasks()
```

Then we want to call draw_tiles.

```
def update_map(self, event=None):
  self.canvas.update_idletasks()
  
  self.draw_tiles()
```

Finally, we want to bind the update_map method to a configure event so that every time the canvas changes, update_map is automatically called. We’ll do this inside of the Root class.

```
self.bind("<Configure>", self.update_map)
```

### Complete Code
This is the complete code for this section.

```
from tkinter import *
import random

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.min_tiles = 11
  self.max_tiles = 51
  
  self.map_size = 11
  
  self.tiles = []
  
  self.canvas = Canvas(self, highlightbackground="black", highlightthickness=2)
  self.canvas.pack(fill=BOTH, expand=1)
  
  self.bind("<Configure>", self.update_map)
  
 def update_map(self, event=None):
  self.canvas.update_idletasks()
  
  self.draw_tiles()
  
 def draw_tiles(self):
  canvas_width = self.canvas.winfo_width()
  canvas_height = self.canvas.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  if not self.tiles:
   self.canvas.delete("tile")

   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
     
     rect = self.canvas.create_rectangle(
      tx, ty,
      tx + tile_width , ty + tile_height,
      tags="tile",
     )
     
     row.append(rect)
     
    self.tiles.append(row)
  
if __name__ == "__main__":
 root = Root()
 root.mainloop()
```

### Result
If you run the code, you should see a simple tile map drawn onto the canvas.

![1_z5wjUEJw1Ff88Kci99vW7g](https://github.com/user-attachments/assets/aea56fe1-f20f-4ea5-bbb2-756e7de1bbfb)

***
## Generating the Terrain Map
Now we’re going to generate a simple terrain map and map it onto the tiles. This will make it easier to tell when the map is being zoomed in and out and when the player is moving.

The terrain is going to be a grassland with patches of water.

![1_XzaQ0UkKEAdqx3WoBwSGEg](https://github.com/user-attachments/assets/fb1f79eb-c142-492e-b6d4-0fb860ec04ea)

The first step is to create an empty list called map inside of the Root class.

```
self.map = []
```

The next step is to create a new method called generate_map.

```
def generate_map(self):
  pass
```

Inside the method, we’ll set how many patches of water we want.

```
def generate_map(self):
  water_patches_num = 15
```

Then we’ll create a list that stores the x,y coordinates for the water patch rectangles.

```
def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
```

We’ll iterate through the number of patches that we want.

```
def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   pass
```

Then we’ll randomly select a width and height for each water patch.

```
def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   w = random.randint(3, 7)
   h = random.randint(3, 7)
```

Now, we’ll randomly select a position on the tile map for the water patch.

```
def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   w = random.randint(3, 7)
   h = random.randint(3, 7)
   
   x = random.randint(0, self.max_tiles - w)
   y = random.randint(0, self.max_tiles - h)
```

Next, we’ll store the x,y coordinates for the top left corner of the water patch and the bottom right corner of the water patch inside of blue_patches.

```
def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   w = random.randint(3, 7)
   h = random.randint(3, 7)
   
   x = random.randint(0, self.max_tiles - w)
   y = random.randint(0, self.max_tiles - h)
   
   blue_patches.append((x, x + w, y, y + h))
```

Now we need to create the full world and decide whether each tile is green grass or blue water.

First, we’ll loop through every tile position in the world.

```
def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   w = random.randint(3, 7)
   h = random.randint(3, 7)
   
   x = random.randint(0, self.max_tiles - w)
   y = random.randint(0, self.max_tiles - h)
   
   blue_patches.append((x, x + w, y, y + h))
   
  for y in range(self.max_tiles):
   for x in range(self.max_tiles):
    pass
```

We’ll start by assuming each tile is grass.

```
def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   w = random.randint(3, 7)
   h = random.randint(3, 7)
   
   x = random.randint(0, self.max_tiles - w)
   y = random.randint(0, self.max_tiles - h)
   
   blue_patches.append((x, x + w, y, y + h))
   
  for y in range(self.max_tiles):
   for x in range(self.max_tiles):
    tile_color = "green"
```

Now we check whether the tile is inside any water patch.

If the tile is inside a patch, we set it to blue and break out of the loop so we don’t keep checking the other patches.

```
def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   w = random.randint(3, 7)
   h = random.randint(3, 7)
   
   x = random.randint(0, self.max_tiles - w)
   y = random.randint(0, self.max_tiles - h)
   
   blue_patches.append((x, x + w, y, y + h))
   
  for y in range(self.max_tiles):
   for x in range(self.max_tiles):
    tile_color = "green"
    
    for x0, x1, y0, y1 in blue_patches:
     if x0 <= x < x1 and y0 <= y < y1:
      tile_color = "blue"
      break
```

Next, we store the color inside of self.map.

```
def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   w = random.randint(3, 7)
   h = random.randint(3, 7)
   
   x = random.randint(0, self.max_tiles - w)
   y = random.randint(0, self.max_tiles - h)
   
   blue_patches.append((x, x + w, y, y + h))
   
  for y in range(self.max_tiles):
   for x in range(self.max_tiles):
    tile_color = "green"
    
    for x0, x1, y0, y1 in blue_patches:
     if x0 <= x < x1 and y0 <= y < y1:
      tile_color = "blue"
      break
      
    self.map.append(tile_color)
```

Finally, we call generate_map inside of the Root class.

```
self.generate_map()
```

Now that we know which tiles are grass and which are water, we have to go back inside of the draw_tiles method and visually update the tiles with the correct color.

First, we need to get half of map size.

```
half = self.map_size // 2
```

Next we need to loop through every tile currently visible on screen.

```
half = self.map_size // 2
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    pass
```

Then, we convert the screen tile position into the world position that it should display.

```
half = self.map_size // 2

for sy in range(self.map_size):
  for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
```

Before we grab a color, we should make sure the world coordinates are valid. If the player is near the edge of the world, some visible tiles will be outside the map bounds.

```
half = self.map_size // 2
  
for sy in range(self.map_size):
  for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
  
    if 0 <= wx < self.max_tiles and 0 <= wy < self.max_tiles:
     pass
```

If the tile is in bounds, we’ll convert the world coordinates into an index and then use that index to get the correct color.

```
half = self.map_size // 2
  
for sy in range(self.map_size):
  for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
  
    if 0 <= wx < self.max_tiles and 0 <= wy < self.max_tiles:
     idx = wy * self.max_tiles + wx
     color = self.map[idx]
```

If the tile is out of bounds, we’ll just color it black.

```
half = self.map_size // 2
  
for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
  
    if 0 <= wx < self.max_tiles and 0 <= wy < self.max_tiles:
     idx = wy * self.max_tiles + wx
     color = self.map[idx]
     
    else:
     color = "black"
```

Now that we have the correct color, we need to update the correct rectangle on the canvas.

First, we calculate where the rectangle should be drawn.

```
half = self.map_size // 2
  
for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
  
    if 0 <= wx < self.max_tiles and 0 <= wy < self.max_tiles:
     idx = wy * self.max_tiles + wx
     color = self.map[idx]
     
    else:
     color = "black"
     
    tx = sx * tile_width
    ty = sy * tile_height
```

Then we grab the correct rectangle from the self.tiles list.

```
rect = self.tiles[sy][sx]
```

Now, we update its position and color.

```
half = self.map_size // 2
  
for sy in range(self.map_size):
  for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
  
    if 0 <= wx < self.max_tiles and 0 <= wy < self.max_tiles:
     idx = wy * self.max_tiles + wx
     color = self.map[idx]
     
    else:
     color = "black"
     
    tx = sx * tile_width
    ty = sy * tile_height
    
    rect = self.tiles[sy][sx]
    
    self.canvas.coords(
     rect,
     tx, ty,
     tx + tile_width, ty + tile_height
    )
    
    self.canvas.itemconfig(rect, fill=color)
```

The last thing we have to do is set the default player x,y coordinate inside of the Root class.

We’ll place the player in the middle of the map.

```
self.player_x = self.max_tiles // 2
self.player_y = self.max_tiles // 2
```

### Full Code
Here’s the full code for this section.

```
from tkinter import *
import random

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.min_tiles = 11
  self.max_tiles = 51
  
  self.map_size = 11
  
  self.player_x = self.max_tiles // 2
  self.player_y = self.max_tiles // 2
  
  self.tiles = []
  
  self.map = []
  
  self.canvas = Canvas(self, highlightbackground="black", highlightthickness=2)
  self.canvas.pack(fill=BOTH, expand=1)
  
  self.bind("<Configure>", self.update_map)
  
  self.generate_map()
  
 def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   w = random.randint(3, 7)
   h = random.randint(3, 7)
   
   x = random.randint(0, self.max_tiles - w)
   y = random.randint(0, self.max_tiles - h)
   
   blue_patches.append((x, x + w, y, y + h))
   
  for y in range(self.max_tiles):
   for x in range(self.max_tiles):
    tile_color = "green"
    
    for x0, x1, y0, y1 in blue_patches:
     if x0 <= x < x1 and y0 <= y < y1:
      tile_color = "blue"
      break
      
    self.map.append(tile_color)
  
 def update_map(self, event=None):
  self.canvas.update_idletasks()
  
  self.draw_tiles()
  
 def draw_tiles(self):
  canvas_width = self.canvas.winfo_width()
  canvas_height = self.canvas.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  if not self.tiles:
   self.canvas.delete("tile")

   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
     
     rect = self.canvas.create_rectangle(
      tx, ty,
      tx + tile_width , ty + tile_height,
      tags="tile",
     )
     
     row.append(rect)
     
    self.tiles.append(row)
    
  half = self.map_size // 2
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
  
    if 0 <= wx < self.max_tiles and 0 <= wy < self.max_tiles:
     idx = wy * self.max_tiles + wx
     color = self.map[idx]
     
    else:
     color = "black"
     
    tx = sx * tile_width
    ty = sy * tile_height
    
    rect = self.tiles[sy][sx]
    
    self.canvas.coords(
     rect,
     tx, ty,
     tx + tile_width, ty + tile_height
    )
    
    self.canvas.itemconfig(rect, fill=color)
  
if __name__ == "__main__":
 root = Root()
 root.mainloop()
```

### Result
Each time you run the code, a different terrain map should be generated.

![1_R5TJfxiZKENLCc1HCGLkHw](https://github.com/user-attachments/assets/803b37c1-2f76-4712-9409-92329d14d93a)

![1_UGlOwaA9TyiPaBwhDuwXhQ](https://github.com/user-attachments/assets/29c7fc78-2195-412b-a0ec-ceda4ed914a2)

***
## Adding Zoom
The next step is to add the ability to zoom the map in and out.

Inside of the Root class we’ll bind the zoom functions to the plus (+) and minus (—) buttons.

```
self.bind('<+>', self.zoom_in)
self.bind('<minus>', self.zoom_out)
```

Now, we need to create the zoom_in and zoom_out methods.

Let’s start with zoom_in.

```
def zoom_in(self, event=None):
  pass
```

First, we’ll subtract the current map size by 2.

```
def zoom_in(self, event=None):
  self.map_size -= 2
```

Then, we’ll make sure that the map size isn’t less than the min_tiles.

```
def zoom_in(self, event=None):
  self.map_size -= 2
  
  if self.map_size < self.min_tiles:
   self.map_size = self.min_tiles
```

Finally, we’ll clear out the tiles list and then call update_map.

```
def zoom_in(self, event=None):
  self.map_size -= 2
  
  if self.map_size < self.min_tiles:
   self.map_size = self.min_tiles
   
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
def zoom_out(self, event=None):
  self.map_size += 2
  
  if self.map_size > self.max_tiles:
   self.map_size = self.max_tiles
```

Finally, we’ll clear the tiles list and call update_map.

```
def zoom_out(self, event=None):
  self.map_size += 2
  
  if self.map_size > self.max_tiles:
   self.map_size = self.max_tiles
   
  self.tiles = []
  
  self.update_map()
```

### Full Code
Here’s the full code for this section.

```
from tkinter import *
import random

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.min_tiles = 11
  self.max_tiles = 51
  
  self.map_size = 11
  
  self.player_x = self.max_tiles // 2
  self.player_y = self.max_tiles // 2
  
  self.tiles = []
  
  self.map = []
  
  self.canvas = Canvas(self, highlightbackground="black", highlightthickness=2)
  self.canvas.pack(fill=BOTH, expand=1)
  
  self.bind("<Configure>", self.update_map)
  
  self.bind('<+>', self.zoom_in)
  self.bind('<minus>', self.zoom_out)
  
  self.generate_map()
  
 def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   w = random.randint(3, 7)
   h = random.randint(3, 7)
   
   x = random.randint(0, self.max_tiles - w)
   y = random.randint(0, self.max_tiles - h)
   
   blue_patches.append((x, x + w, y, y + h))
   
  for y in range(self.max_tiles):
   for x in range(self.max_tiles):
    tile_color = "green"
    
    for x0, x1, y0, y1 in blue_patches:
     if x0 <= x < x1 and y0 <= y < y1:
      tile_color = "blue"
      break
      
    self.map.append(tile_color)
  
 def update_map(self, event=None):
  self.canvas.update_idletasks()
  
  self.draw_tiles()
  
 def draw_tiles(self):
  canvas_width = self.canvas.winfo_width()
  canvas_height = self.canvas.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  if not self.tiles:
   self.canvas.delete("tile")

   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
     
     rect = self.canvas.create_rectangle(
      tx, ty,
      tx + tile_width , ty + tile_height,
      tags="tile",
     )
     
     row.append(rect)
     
    self.tiles.append(row)
    
  half = self.map_size // 2
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
  
    if 0 <= wx < self.max_tiles and 0 <= wy < self.max_tiles:
     idx = wy * self.max_tiles + wx
     color = self.map[idx]
     
    else:
     color = "black"
     
    tx = sx * tile_width
    ty = sy * tile_height
    
    rect = self.tiles[sy][sx]
    
    self.canvas.coords(
     rect,
     tx, ty,
     tx + tile_width, ty + tile_height
    )
    
    self.canvas.itemconfig(rect, fill=color)
    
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
When you run the code, you should be able to zoom the map in and out by using the plus (+) and minus (-) buttons.

Here’s an example of zooming out.

![1_hs7HYWdXKiXuGW8Wo8Jvnw](https://github.com/user-attachments/assets/ff5812fd-4f6d-4524-9828-642029146c9a)

And zooming in.

![1_IVCaoPUt5qFUHxHFQ78Afg](https://github.com/user-attachments/assets/1d8b50a8-a61c-4a4e-9211-cc3ddba715ff)

***
## Drawing the Player
The next step is to draw the player on the map as a circle.

First, we’ll create a new method called draw_player.

```
def draw_player(self):
  pass
```

The player circle is going to be drawn in the middle of the center tile so we need to calculate the tile’s width and height.

```
def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
```

We’re going to make the player circle half the size of the tile.

```
def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
```

Normally, if the tiles aren’t perfect squares, it causes the player circle to become an oval. We’ll prevent this by either selecting the tile width or tile height, whichever is the smallest. Then we’ll multiply the smallest value by the player scale to get the circle size.

```
def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
```

Then we’ll divide the size by 2 to get the circle’s radius.

```
def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
  r = size / 2
```

Next, we need to get the center tile of the map.

```
def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
  r = size / 2
  
  center = self.map_size // 2
```

Now, we need to calculate the middle of the center tile.

```
def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
  r = size / 2
  
  center = self.map_size // 2
  
  cx = (center + .5) * tile_width
  cy = (center + .5) * tile_height
```

Before drawing the player circle, we want to make sure one hasn’t already been created.

```
def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
  r = size / 2
  
  center = self.map_size // 2
  
  cx = (center + .5) * tile_width
  cy = (center + .5) * tile_height
  
  if not hasattr(self, "player_item"):
    pass
```

If a player circle has been drawn yet, then we want to draw one. We’ll use the center x and center y to calculate the coordinates for the circle and then make it red.

```
def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
  r = size / 2
  
  center = self.map_size // 2
  
  cx = (center + .5) * tile_width
  cy = (center + .5) * tile_height
  
  if not hasattr(self, "player_item"):
    self.player_item = self.canvas.create_oval(
    cx - r, cy - r,
    cx + r, cy + r,
    fill="red"
   )
```

If a player circle has been created, we’ll just update its coordinates.

```
def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
  r = size / 2
  
  center = self.map_size // 2
  
  cx = (center + .5) * tile_width
  cy = (center + .5) * tile_height
  
  if not hasattr(self, "player_item"):
   self.player_item = self.canvas.create_oval(
    cx - r, cy - r,
    cx + r, cy + r,
    fill="red"
   )
   
  else:
   self.canvas.coords(
    self.player_item, 
    cx - r, cy - r,
    cx + r, cy + r)
```

Then, we need to raise the player circle to the top layer of the canvas or it will disappear behind the tiles whenever the map is updated.

```
def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
  r = size / 2
  
  center = self.map_size // 2
  
  cx = (center + .5) * tile_width
  cy = (center + .5) * tile_height
  
  if not hasattr(self, "player_item"):
   self.player_item = self.canvas.create_oval(
    cx - r, cy - r,
    cx + r, cy + r,
    fill="red"
   )
   
  else:
   self.canvas.coords(
    self.player_item, 
    cx - r, cy - r,
    cx + r, cy + r)
    
  self.canvas.tag_raise(self.player_item)
```

Finally, we’ll call draw_player inside of the update_map method.

```
self.draw_player()
```

### Full Code
Here is the complete code for this section.

```
from tkinter import *
import random

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.min_tiles = 11
  self.max_tiles = 51
  
  self.map_size = 11
  
  self.player_x = self.max_tiles // 2
  self.player_y = self.max_tiles // 2
  
  self.tiles = []
  
  self.map = []
  
  self.canvas = Canvas(self, highlightbackground="black", highlightthickness=2)
  self.canvas.pack(fill=BOTH, expand=1)
  
  self.bind("<Configure>", self.update_map)
  
  self.bind('<+>', self.zoom_in)
  self.bind('<minus>', self.zoom_out)
  
  self.generate_map()
  
 def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   w = random.randint(3, 7)
   h = random.randint(3, 7)
   
   x = random.randint(0, self.max_tiles - w)
   y = random.randint(0, self.max_tiles - h)
   
   blue_patches.append((x, x + w, y, y + h))
   
  for y in range(self.max_tiles):
   for x in range(self.max_tiles):
    tile_color = "green"
    
    for x0, x1, y0, y1 in blue_patches:
     if x0 <= x < x1 and y0 <= y < y1:
      tile_color = "blue"
      break
      
    self.map.append(tile_color)
  
 def update_map(self, event=None):
  self.canvas.update_idletasks()
  
  self.draw_tiles()
  
  self.draw_player()
  
 def draw_tiles(self):
  canvas_width = self.canvas.winfo_width()
  canvas_height = self.canvas.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  if not self.tiles:
   self.canvas.delete("tile")
  
   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
     
     rect = self.canvas.create_rectangle(
      tx, ty,
      tx + tile_width , ty + tile_height,
      tags="tile",
     )
     
     row.append(rect)
     
    self.tiles.append(row)
    
  half = self.map_size // 2
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
  
    if 0 <= wx < self.max_tiles and 0 <= wy < self.max_tiles:
     idx = wy * self.max_tiles + wx
     color = self.map[idx]
     
    else:
     color = "black"
     
    tx = sx * tile_width
    ty = sy * tile_height
    
    rect = self.tiles[sy][sx]
    
    self.canvas.coords(
     rect,
     tx, ty,
     tx + tile_width, ty + tile_height
    )
    
    self.canvas.itemconfig(rect, fill=color)
    
 def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
  r = size / 2
  
  center = self.map_size // 2
  
  cx = (center + .5) * tile_width
  cy = (center + .5) * tile_height
  
  if not hasattr(self, "player_item"):
   self.player_item = self.canvas.create_oval(
    cx - r, cy - r,
    cx + r, cy + r,
    fill="red"
   )
   
  else:
   self.canvas.coords(
    self.player_item, 
    cx - r, cy - r,
    cx + r, cy + r)
    
  self.canvas.tag_raise(self.player_item)
  
    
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
![1_m5dppT0ZMFX7pCqlaSumrw](https://github.com/user-attachments/assets/565d49f3-0a41-4776-aece-ee29e42afc42)

***
## Adding Player Movement
The last thing left to do is add player movement.

We’ll start with binding each of the arrow keys inside of the Root class.

```
self.bind("<Left>", self.move_left)
self.bind("<Right>", self.move_right)
self.bind("<Up>", self.move_up)
self.bind("<Down>", self.move_down)
```

Now, we’ll go through and create each of the movement methods, starting with move_left.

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
def move_right(self, event=None):
  if self.player_x < self.max_tiles - 1:
   self.player_x += 1
   
   self.update_map()
```

Before moving the player up, we’ll make sure the player_y isn’t up against the top edge and then subtract 1.

```
def move_up(self, event=None):
  if self.player_y > 0:
   self.player_y -= 1
   
   self.update_map()
```

Finally, we’ll make sure the player_y isn’t up against the bottom edge and then add 1 to move the player down.

```
def move_down(self, event=None):
  if self.player_y < self.max_tiles - 1:
   self.player_y += 1
   
   self.update_map()
```

### Complete Code
Here’s the complete code for the entire project.

```
from tkinter import *
import random

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.min_tiles = 11
  self.max_tiles = 51
  
  self.map_size = 11
  
  self.player_x = self.max_tiles // 2
  self.player_y = self.max_tiles // 2
  
  self.tiles = []
  
  self.map = []
  
  self.canvas = Canvas(self, highlightbackground="black", highlightthickness=2)
  self.canvas.pack(fill=BOTH, expand=1)
  
  self.bind("<Configure>", self.update_map)
  
  self.bind('<+>', self.zoom_in)
  self.bind('<minus>', self.zoom_out)
  
  self.bind("<Left>", self.move_left)
  self.bind("<Right>", self.move_right)
  self.bind("<Up>", self.move_up)
  self.bind("<Down>", self.move_down)
  
  self.generate_map()
  
 def generate_map(self):
  water_patches_num = 15
  
  blue_patches = []
  
  for _ in range(water_patches_num):
   w = random.randint(3, 7)
   h = random.randint(3, 7)
   
   x = random.randint(0, self.max_tiles - w)
   y = random.randint(0, self.max_tiles - h)
   
   blue_patches.append((x, x + w, y, y + h))
   
  for y in range(self.max_tiles):
   for x in range(self.max_tiles):
    tile_color = "green"
    
    for x0, x1, y0, y1 in blue_patches:
     if x0 <= x < x1 and y0 <= y < y1:
      tile_color = "blue"
      break
      
    self.map.append(tile_color)
  
 def update_map(self, event=None):
  self.canvas.update_idletasks()
  
  self.draw_tiles()
  
  self.draw_player()
  
 def draw_tiles(self):
  canvas_width = self.canvas.winfo_width()
  canvas_height = self.canvas.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  if not self.tiles:
   self.canvas.delete("tile")
   
   for sy in range(self.map_size):
    row = []
    
    for sx in range(self.map_size):
     tx = sx * tile_width
     ty = sy * tile_height
     
     rect = self.canvas.create_rectangle(
      tx, ty,
      tx + tile_width , ty + tile_height,
      tags="tile",
     )
     
     row.append(rect)
     
    self.tiles.append(row)
    
  half = self.map_size // 2
  for sy in range(self.map_size):
   for sx in range(self.map_size):
    wx = self.player_x - half + sx
    wy = self.player_y - half + sy
  
    if 0 <= wx < self.max_tiles and 0 <= wy < self.max_tiles:
     idx = wy * self.max_tiles + wx
     color = self.map[idx]
     
    else:
     color = "black"
     
    tx = sx * tile_width
    ty = sy * tile_height
    
    rect = self.tiles[sy][sx]
    
    self.canvas.coords(
     rect,
     tx, ty,
     tx + tile_width, ty + tile_height
    )
    
    self.canvas.itemconfig(rect, fill=color)
    
 def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  size = min(tile_width, tile_height) * player_scale
  r = size / 2
  
  center = self.map_size // 2
  
  cx = (center + .5) * tile_width
  cy = (center + .5) * tile_height
  
  if not hasattr(self, "player_item"):
   self.player_item = self.canvas.create_oval(
    cx - r, cy - r,
    cx + r, cy + r,
    fill="red"
   )
   
  else:
   self.canvas.coords(
    self.player_item, 
    cx - r, cy - r,
    cx + r, cy + r)
    
  self.canvas.tag_raise(self.player_item)
  
    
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
  if self.player_x < self.max_tiles - 1:
   self.player_x += 1
   
   self.update_map()
   
 def move_up(self, event=None):
  if self.player_y > 0:
   self.player_y -= 1
   
   self.update_map()
   
 def move_down(self, event=None):
  if self.player_y < self.max_tiles - 1:
   self.player_y += 1
   
   self.update_map()
  
if __name__ == "__main__":
 root = Root()
 root.mainloop()
```

### Result
If you run the code, you should be able to move the player in all 4 directions while staying within the map boundaries.

![1_wqJzqGS68bry5bynPA-kKA](https://github.com/user-attachments/assets/836a521e-94b5-4620-8541-8c8bc2d3c56b)

***
## Conclusion
You can now zoom, render terrain, and move around the world — a solid foundation for bigger Tkinter projects.