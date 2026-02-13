# How to Draw a 2D Tile Map in Python Tkinter
![1_YPfvukmgctcJ-oylVvzMpA](https://github.com/user-attachments/assets/67d258f6-8030-47c3-b945-ab63b225a9aa)

***
## Introduction
![1_JUBc_rAppR4VtEcgNun5qw](https://github.com/user-attachments/assets/30302e9a-41b1-4fa2-8a08-a9cd0027051d)

In this guide, you’ll:

* Draw a 2D tile map using rectangles.
* Label the tiles with coordinates using text.
* Draw a player on the tile map using an oval.
* Finally, allow player movement on the map using the arrow keys.

All of this will be done using Python and Tkinter.

***
## Calculating Tile Width & Height
A 2D tile map is surprisingly simple once you understand the math that holds it together. In this section, you’ll learn the core idea behind tile-based rendering: how to divide a canvas into equal tiles using basic width and height calculations. Once you understand this, you can generate 2D tile maps in any framework, language, or game engine.

![1_jzLA9LWP3yfmpsMjM33M2A](https://github.com/user-attachments/assets/7b1b4a03-df23-4b03-a303-e9d127ab736b)

Most 2D tile maps are made of rectangles or squares arranged in a grid. The key is that every tile in the grid has the same width and height. Once you can calculate those two numbers, you can draw the entire map.

To calculate tile size, you need two things:

1. The total width and height of the canvas or screen
2. The number of rows and columns in your tile map

Let’s walk through an example.

### Example: 7x7 Tile Map on a 1920 x 1080 Screen
We’ll assume:

* Screen Width = 1920
* Screen Height = 1080
* Tile Map Size = 7 rows x 7 columns

### Step 1 — Divide Screen Height by Number of Rows

```
1080 / 7 = 154.285
```

So each tile is about 154 pixels tall.

This gives us 7 rows that perfectly fill the screen vertically.

![1_MJJrusngr77VDWVmhNiUWQ](https://github.com/user-attachments/assets/04d708d7-8a53-4fdf-8e34-436631621035)

### Step 2 — Divide Screen Width by the Number of Columns
```
1920 / 7 = 274.285
```

So each tile is roughly 274 pixels wide.

This gives us 7 columns that perfectly fill the screen horizontally along with our rows.

![1_bH1Pox2OcehtYbydwtzTXA](https://github.com/user-attachments/assets/1276d33b-3abe-42d1-bda5-bc242d3be40f)

***
## Creating the Root Window
Let’s start coding by creating the root window. This is the main Tkinter window that will hold our map.

```
# Imports Tkinter
from tkinter import *

# Window Class
class Root(Tk):
  def __init__(self):
    super().__init__()
    # Makes Window Fullscreen
    self.state("zoomed")

# Starts program if main.py is run directly  
if __name__ == "__main__":
 root = Root()
 
 root.mainloop()
```

### Result
If you run the code, a full screen window for the project should be displayed.

![1_BBKLQLNv3qm0rjyxbtNqhw](https://github.com/user-attachments/assets/796aeeab-f342-4a0b-a317-05e545fe7cc7)

***
## Creating the Canvas
Next, we’ll create a canvas to draw the map on. The canvas will fill the entire window and have a black border so we can clearly see its edges.

```
self.canvas = Canvas(
     self,
     highlightbackground="black",
     highlightthickness=5,
    )
    self.canvas.pack(fill="both", expand=1)
```

### Full Code
```
from tkinter import * 

class Root(Tk):
  def __init__(self):
    super().__init__()
    self.state("zoomed")
  
    self.canvas = Canvas(
     self,
     highlightbackground="black",
     highlightthickness=5,
    )
    self.canvas.pack(fill="both", expand=1)
  
if __name__ == "__main__":
  root = Root()
  root.mainloop()
```

### Result
When you run the program, you’ll see that the canvas has a black border and completely fills out the root window.

![1_ZqHysPifZX51Xdl-C0-8RA](https://github.com/user-attachments/assets/c87d936c-2b25-43bc-abf6-10f2c556b570)

You can also resize the window and the canvas size will change with it.

![1_VDhHzfrZdXAjMcNTWDSY4g](https://github.com/user-attachments/assets/0b92d67e-2f09-4f44-9c81-1c1867f66f5f)

***
## Drawing the Map Tiles
The next step is to draw the map tiles on the canvas using rectangles.

### Adding Event Binding
We want the map to adapt to the size of the canvas, so we’re going to use event binding.

Event binding is when you tell a Tkinter program to run a function when something happens — like a widget resizing, a key being pressed, or a mouse button being clicked.

Whenever the canvas changes size, we want to redraw the map. Since the canvas expands with the root window, this will happen whenever the window is resized.

So, at the end of the Root class, we’re going to use the <Configure> event to detect when the window changes size. When it does, we’ll update the map.

```
self.bind("<Configure>", self.update_map)
```

### Updating the Map
The binding refers to an update_map function which doesn’t exist yet, so let’s create that now.

We’ll create it as a method of the Root class.

```
def update_map(self, event=None):
  pass
```

Functions used in event bindings are expected to have an event parameter.

The event parameter is an event object that contains information about the event, such as which widget triggered it. In this case, the event is triggered when the root window changes size.

We don’t need to use the event object for anything, so we set it equal to None by default.

Each time the map is updated, we want to clear the canvas.

```
def update_map(self, event=None):
  self.canvas.delete("all")
```

In order to clear the canvas, you call its delete method and pass in the ID of the items that you want removed. If you want to delete everything, just pass in “all”.

Before we draw the tiles, we need to make sure the canvas has the correct width and height. Sometimes when you ask for them, the canvas will return outdated values. To avoid this, we’ll call the update_idletasks method.

```
def update_map(self, event=None):
  self.canvas.delete("all")

  self.canvas.update_idletasks()
```

### Drawing the Tiles
After clearing the canvas, we want to draw the tiles onto it. Let’s add another method to the Root class called draw_tiles.

```
def draw_tiles(self):
  pass
```

In order to draw the tiles at the right size and in the right location we’ll need the canvas width and height.

```
canvas_width = self.canvas.winfo_width()
canvas_height = self.canvas.winfo_height()
```

Before continuing we need to set our desired map size. Back inside of the Root class, near the top we’ll add an attribute.

```
self.map_size = 10
```

Now inside of draw_tiles we can calculate the width and height for each map tile.

```
tile_width = canvas_width / self.map_size
tile_height = canvas_height / self.map_size
```

Next, we have to iterate through each y in the map.

```
for y in range(self.map_size):
```

Then we iterate through each x in the y.

```
for x in range(self.map_size):
```

Now we can begin the process of drawing a rectangle for each tile.

First, we have to calculate where the top left corner of each rectangle should be and where the bottom right corner should be.

```
tx = x * tile_width
ty = y * tile_height
    
tx1 = tx + tile_width
ty1 = ty + tile_height
```

Now to actually draw the rectangles we have to call the canvas’ create_rectangle method and pass in the coordinates we just calculated.

```
self.canvas.create_rectangle(
  tx, ty,
  tx1, ty1,
)
```

Finally, to make the tiles look better we want the width to match the canvas border width.

```
self.canvas.create_rectangle(
  tx, ty,
  tx1, ty1,
  width = 5, # New Line!
)
```

### Full Code
```
from tkinter import * 

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.map_size = 10
  
  self.canvas = Canvas(
   self,
   highlightbackground="black",
   highlightthickness=5,
  )
  self.canvas.pack(fill="both", expand=1)
  
  self.bind("<Configure>", self.update_map)
  
 def update_map(self, event=None):
  self.canvas.delete("all")
  
  self.canvas.update_idletasks()
  
  self.draw_tiles()
  
 def draw_tiles(self):
  canvas_width = self.canvas.winfo_width()
  canvas_height = self.canvas.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  for y in range(self.map_size):
   for x in range(self.map_size):
    tx = x * tile_width
    ty = y * tile_height
    
    tx1 = tx + tile_width
    ty1 = ty + tile_height
    
    self.canvas.create_rectangle(
     tx, ty,
     tx1, ty1,
     width = 5,
    )
  
if __name__ == "__main__":
 root = Root()
 root.mainloop()
```

### Result
If you run the code, you should see your tiles on the canvas.

![1_9AXrrINirB-xiMaMvSXyWw](https://github.com/user-attachments/assets/818d578f-56a2-48f1-b7fd-d0d8d4db4ecb)

***
## Adding the Tile Coordinates
We’re now going to display the coordinates for each tile.

The coordinates are going to be displayed as text so we’ll be using the create_text method.

That method works similar to how the create_rectangle does except instead we just have to pass in one x,y coordinate instead of two. That coordinate is going to be in the middle of the tile.

At the end of the draw_tiles method, we’ll put the following:

```
self.canvas.create_text(
     tx + tile_width / 2,
     ty + tile_height / 2,
     text=f"({x}, {y})",
     font=("Arial", 15)
    )
```

The text parameter determines what text is displayed in each tile, which is just the tile’s x,y coordinates inside of parentheses. The font option sets what font and size the text should be.

### Full Code
```
from tkinter import * 

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.map_size = 10
  
  self.canvas = Canvas(
   self,
   highlightbackground="black",
   highlightthickness=5,
  )
  self.canvas.pack(fill="both", expand=1)
  
  self.bind("<Configure>", self.update_map)
  
 def update_map(self, event=None):
  self.canvas.delete("all")
  
  self.canvas.update_idletasks()
  
  self.draw_tiles()
  
 def draw_tiles(self):
  canvas_width = self.canvas.winfo_width()
  canvas_height = self.canvas.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  for y in range(self.map_size):
   for x in range(self.map_size):
    tx = x * tile_width
    ty = y * tile_height
    
    tx1 = tx + tile_width
    ty1 = ty + tile_height
    
    self.canvas.create_rectangle(
     tx, ty,
     tx1, ty1,
     width = 5,
    )
    
    self.canvas.create_text(
     tx + tile_width / 2,
     ty + tile_height / 2,
     text=f"({x}, {y})",
     font=("Arial", 15)
    )
  
if __name__ == "__main__":
 root = Root()
 root.mainloop()
```

### Result
If you run the code, you should see that each tile is labeled with coordinates.

![1_rBfgnELRt9HPopO-9viigw](https://github.com/user-attachments/assets/1878dc90-4b2d-4ff8-8f36-1f6f2e7c6d3b)

***
## Drawing the Player
Next, let’s draw the player on the map as a circle.

Inside of the Root class we’re going to define the player’s current x,y position on the map.

```
self.player_x = 0
self.player_y = 0
```

Next, we’ll add a draw_player method to the Root class.

```
def draw_player(self):
  pass
```

The player is going to be drawn inside of the tile so we’ll need to calculate the tile’s width and height.

```
def draw_player(self):
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
```

Then we’ll create a player_scale variable that controls the player’s size.

```
player_scale = .5
```

Now we’ll use either the tile width or the tile height, whichever is smaller, and multiply it by the player scale to calculate the player size.

```
player_size = min(tile_width, tile_height) * player_scale
```

Then we’ll calculate the radius, this will be used later when we calculate the x,y coordinates for the bounding box.

```
radius = player_size / 2
```

Next, we get the center of whatever tile the player is in.

```
cx = self.player_x * tile_width + tile_width / 2
cy = self.player_y * tile_height + tile_height / 2
```

Now, we can calculate the bounding box for the player and display it.

```
x = cx - radius
y = cy - radius

x1 = cx + radius
y1 = cy + radius

self.canvas.create_oval(
   x, y,
   x1, y1,
  )
```

We’ll also make the circle blue by using the fill option and giving it a tag so that we can delete it.

```
self.canvas.create_oval(
   x, y,
   x1, y1,
   fill="blue",
   tag=("player"),
  )
```

Each time we call draw_player, we want to delete the player circle if one already exists. Add the following to the top of the method.

```
def draw_player:
  self.canvas.delete("player")
```

Finally, we’ll call draw_player at the end of update_map.

```
def update_map(self, event=None):
  self.canvas.delete("all")
  
  self.canvas.update_idletasks()
  
  self.draw_tiles()
  
  self.draw_player()
```

### Full Code
```
from tkinter import * 

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.map_size = 10
  
  self.player_x = 0
  self.player_y = 0
  
  self.canvas = Canvas(
   self,
   highlightbackground="black",
   highlightthickness=5,
  )
  self.canvas.pack(fill="both", expand=1)
  
  self.bind("<Configure>", self.update_map)
  
 def update_map(self, event=None):
  self.canvas.delete("all")
  
  self.canvas.update_idletasks()
  
  self.draw_tiles()
  
  self.draw_player()
  
 def draw_tiles(self):
  canvas_width = self.canvas.winfo_width()
  canvas_height = self.canvas.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  for y in range(self.map_size):
   for x in range(self.map_size):
    tx = x * tile_width
    ty = y * tile_height
    
    tx1 = tx + tile_width
    ty1 = ty + tile_height
    
    self.canvas.create_rectangle(
     tx, ty,
     tx1, ty1,
     width = 5,
    )
    
    self.canvas.create_text(
     tx + tile_width / 2,
     ty + tile_height / 2,
     text=f"({x}, {y})",
     font=("Arial", 15)
    )
    
 def draw_player(self):
  self.canvas.delete("player")
  
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  player_size = min(tile_width, tile_height) * player_scale
  
  radius = player_size / 2
  
  cx = self.player_x * tile_width + tile_width / 2
  cy = self.player_y * tile_height + tile_height / 2
  
  x = cx - radius
  y = cy - radius
  x1 = cx + radius
  y1 = cy + radius
  
  self.canvas.create_oval(
   x, y,
   x1, y1,
   fill="blue",
   tag=("player"),
  )
  
if __name__ == "__main__":
 root = Root()
 root.mainloop()
```

### Result
You should see the player circle in the tile with the same coordinates as player_x and player_y.

![1_3yuaIai1NIbZfsW497yIoQ](https://github.com/user-attachments/assets/27d852d1-b119-4970-9d12-c6dbc6154349)

***
## Moving the Player with Arrow Keys
Now that we have the player circle on the map let’s move it around using the arrow keys.

Let’s add some bindings to each of the arrow keys so that when they are pressed Tkinter knows to move the player. We’ll do this in the Root class underneath the configure binding from earlier.

```
self.bind("<Left>", self.move_left)
self.bind("<Right>", self.move_right)
self.bind("<Up>", self.move_up)
self.bind("<Down>", self.move_down)
```

Next, we have to create each of the move methods that we defined inside of the bindings.

### Moving Left (West)
Starting with the left key binding, let’s add the move_left method to the Root class.

```
def move_left(self, event=None):
  pass
```

In order to move the player left (or west), you just have to subtract the x position by 1.

![1_1w93k1IaTtwRTzt_SZ3M8Q](https://github.com/user-attachments/assets/af62b735-3d2a-4155-b5d1-d1b5ce640a11)

If the player is already at the x position of 0 and tries to move left their new x position will become -1, moving them off of the map.

![1_m_eUocKoEJKjOIgw3fiCNQ](https://github.com/user-attachments/assets/365fb7a9-6749-4d73-87dc-f9625460a7e1)

To prevent this we’ll check to see if the player x is greater than 0 before moving. Then we’ll modify player_x and draw the player at their new tile position.

```
def move_left(self, event=None):
  if self.player_x > 0:
   self.player_x -= 1
   
   self.draw_player()
```

### Moving Right (East)
To move the player right (or east), add 1 to the x position.

![1_V0TQWGHRgFQroEw-HJBeJw](https://github.com/user-attachments/assets/d062f071-9d7f-4caa-9b01-90be4dcbd398)

But if the player is already at the right edge and tries to move right their new x position will move them off the map.

![1_swcbcb_9oVnthEB63DZtTA](https://github.com/user-attachments/assets/50a34206-adde-4beb-9bdc-f282e2163311)

So, we’ll only move the player right if player_x is less than the map size minus 1.

```
def move_right(self, event=None):
  if self.player_x < self.map_size - 1:
   self.player_x += 1
   
   self.draw_player()
```

### Moving Up (North)
To move the player up (or north), you’ll subtract one from the y position.

![1_ebJ99we18FoIx-as0N3XIA](https://github.com/user-attachments/assets/0ab9b45f-edaa-4e23-8156-20f30fe58fb4)

Like before, if the y is already at 0 and you subtract 1, the player will move off of the map.

![1_badpfVWCsWMTLN3rYef1sQ](https://github.com/user-attachments/assets/68c71c64-85b7-4c4d-8a49-16454eabe826)

We can only move the player up if player_y is greater than 0.

```
def move_up(self, event=None):
  if self.player_y > 0:
   self.player_y -= 1
   
   self.draw_player()
```

### Moving Down (South)
To move the player south, you add 1 to the y position.

![1_rPIr3c_xrbsaBF9X5UTpRg](https://github.com/user-attachments/assets/f193ed87-f3ab-4a8b-9733-edc9140d4980)

But if the player is already at the bottom edge, they’ll move off the map if they do down any further.

![1_RA68B0RYhQJcGRR0tJzACw](https://github.com/user-attachments/assets/678cb4a7-e6d0-4fa6-9a45-324e72fbc75d)

Before moving, let’s check if the player_y is less than the map size minus 1.

```
def move_down(self, event=None):
  if self.player_y < self.map_size - 1:
   self.player_y += 1
   
   self.draw_player()
```

### Full Code
```
from tkinter import * 

class Root(Tk):
 def __init__(self):
  super().__init__()
  self.state("zoomed")
  
  self.map_size = 10
  
  self.player_x = 0
  self.player_y = 0
  
  self.canvas = Canvas(
   self,
   highlightbackground="black",
   highlightthickness=5,
  )
  self.canvas.pack(fill="both", expand=1)
  
  self.bind("<Configure>", self.update_map)
  
  self.bind("<Left>", self.move_left)
  self.bind("<Right>", self.move_right)
  self.bind("<Up>", self.move_up)
  self.bind("<Down>", self.move_down)
  
 def update_map(self, event=None):
  self.canvas.delete("all")
  
  self.canvas.update_idletasks()
  
  self.draw_tiles()
  
  self.draw_player()
  
 def draw_tiles(self):
  canvas_width = self.canvas.winfo_width()
  canvas_height = self.canvas.winfo_height()
  
  tile_width = canvas_width / self.map_size
  tile_height = canvas_height / self.map_size
  
  for y in range(self.map_size):
   for x in range(self.map_size):
    tx = x * tile_width
    ty = y * tile_height
    
    tx1 = tx + tile_width
    ty1 = ty + tile_height
    
    self.canvas.create_rectangle(
     tx, ty,
     tx1, ty1,
     width = 5,
    )
    
    self.canvas.create_text(
     tx + tile_width / 2,
     ty + tile_height / 2,
     text=f"({x}, {y})",
     font=("Arial", 15)
    )
    
 def draw_player(self):
  self.canvas.delete("player")
  
  tile_width = self.canvas.winfo_width() / self.map_size
  tile_height = self.canvas.winfo_height() / self.map_size
  
  player_scale = .5
  
  player_size = min(tile_width, tile_height) * player_scale
  
  radius = player_size / 2
  
  cx = self.player_x * tile_width + tile_width / 2
  cy = self.player_y * tile_height + tile_height / 2
  
  x = cx - radius
  y = cy - radius
  x1 = cx + radius
  y1 = cy + radius
  
  self.canvas.create_oval(
   x, y,
   x1, y1,
   fill="blue",
   tag=("player"),
  )
  
 def move_left(self, event=None):
  if self.player_x > 0:
   self.player_x -= 1
   
   self.draw_player()
   
 def move_right(self, event=None):
  if self.player_x < self.map_size - 1:
   self.player_x += 1
   
   self.draw_player()
  
 def move_up(self, event=None):
  if self.player_y > 0:
   self.player_y -= 1
   
   self.draw_player()
   
 def move_down(self, event=None):
  if self.player_y < self.map_size - 1:
   self.player_y += 1
   
   self.draw_player()
  
if __name__ == "__main__":
 root = Root()
 root.mainloop()
```

### Result
You should be able to freely move the player on the map using the arrow keys without moving past the map borders.

![1_JUBc_rAppR4VtEcgNun5qw](https://github.com/user-attachments/assets/bedaf2b4-9cf8-47ec-bb92-bf9c7e81167b)

***

## Wrapping Up
You now have a working 2D tile map built entirely with Python and Tkinter!