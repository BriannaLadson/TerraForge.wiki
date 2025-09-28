# How to Generate a Procedural Elevation Map (from Scratch)
**This tutorial is for those who want to write noise-based procedural generation code from scratch.
If you’ve read other articles on this wiki, you’ll notice some information is repeated—sometimes word for word.
Feel free to skip ahead wherever it overlaps.**

In this article, we'll use Python and the [noise](https://pypi.org/project/noise/) library to generate an elevation map that can be used in games, simulations, and other projects.

<img width="300" height="300" alt="elevation_map" src="https://github.com/user-attachments/assets/6c7c48fc-4cd0-49a7-a801-73c6581ca686" />

***
## What You'll Need to Install First

Before getting started we'll need to install some dependencies first. Open your command prompt and type the following:

```
pip install noise numpy pillow
```

* [noise](https://pypi.org/project/noise/) - Generates Perlin and Simplex noise, which produces smooth, natural-looking randomness by making nearby values more similar instead of completely random.
* [numpy](https://pypi.org/project/numpy/) - Makes it easier to work with large sets of numerical data, which we'll use for storing and manipulating our map values.
* [pillow ](https://pypi.org/project/pillow/)- A Python imaging library we'll use to create and save the generated elevation map as an image file.

***

## Importing the Libraries
Inside of a new .py file, import the libraries we'll be using:

```
import noise
import numpy as np
import PIL.Image, PIL.ImageDraw
```

***
## Setting Up the Map
Next, we're going to set the size of the elevation map.

```
map_size = 300
```

Then we're going to use that size to create a 2D numpy array that's filled with zeroes. This is where the elevation noise values will be stored after generation.

```
elevation_noise = np.zeros((map_size, map_size))
```

Here is the full code so far.

```
import noise
import numpy as np
import PIL.Image, PIL.ImageDraw

#Elevation Noise Map Size
map_size = 300

#Elevation Noise Map
elevation_noise = np.zeros((map_size, map_size))
```

***

## Noise Parameters
The noise library has two functions that you can use to generate 2D noise:
* pnoise2 for Perlin noise
* snoise2 for Simplex noise (We'll be using this!)

These functions have parameters that will determine what noise values are generated, which will determine what the elevation map will look like.

This is an example of the snoise2 function:

```
noise.snoise2(
  x, #The x position you want to generate noise for.
  y, #The y position you want to generate noise for.
  base=0,
  octaves=1,
  persistence=.5,
  lacunarity=2,
)
```

***

### Seed (Base)
The seed (or base) is the main setting that differentiates the generated maps from one another. It can be set to any integer.

Here's an elevation map with a seed of 0:

<img width="300" height="300" alt="1_uU9RiIiBEKRKnYJYQ0VKpw" src="https://github.com/user-attachments/assets/a48c311d-7f39-4cbb-852f-f301fdbdbc85" />

Here's an elevation map with a seed of 1:

<img width="300" height="300" alt="1_wSgTt5-IIr8dVGfkoJQ_Ag" src="https://github.com/user-attachments/assets/e79a0d7e-eacf-4630-962f-55765231c718" />


***

### Octaves
Octaves determine how many layers of noise are combined to create the final elevation map. More octaves means more map detail but it can also increase computation time. Octaves can be set to any positive integer.

This elevation map has 1 octave:

<img width="300" height="300" alt="1_XCKTfqGZduVLYMX_iRV3Lw" src="https://github.com/user-attachments/assets/648d84e9-eb39-4c01-afb7-926ce87b653d" />

This elevation map has 10 octaves:

<img width="300" height="300" alt="1_a8htiZ08ZkT_Oen9SW_BLQ" src="https://github.com/user-attachments/assets/3efdc35a-e009-4bc4-99de-dc440f5439ff" />

***

### Persistence
Persistence controls how much each octave affects the map generation. Lower values cause the map to be smoother while higher values cause the map to be rougher. Persistence can be set to any float that is greater than 0 and less than or equal to 1.

Here is a map with a persistence of 0.5:

<img width="300" height="300" alt="1_R7zvYEmfogUSx4WWFr_uEw" src="https://github.com/user-attachments/assets/19f3b126-e97b-4cd3-b8fb-125fc1cfacda" />

Here is a map with a persistence of 1:

<img width="300" height="300" alt="1_gqmxRtCUOSPVVY980idVLA" src="https://github.com/user-attachments/assets/2df26beb-d7a7-4799-9f97-e1557874b574" />

***

### Lacunarity
Lacunarity controls how quickly detail increases as you add more octaves. Lower values cause the map to have smoother, more natural patterns. High values cause the map to have chaotic, scattered patterns. Lacunarity can be any float that is greater than 0.

This map's lacunarity is set to 1:

<img width="300" height="300" alt="1_mHbOui76sAFUofWNfKcahA" src="https://github.com/user-attachments/assets/4ea9d2d4-5b71-4ea3-bb37-1372b4662bb1" />

This map's lacunarity is set to 2:

<img width="300" height="300" alt="1_IoRU3OBSziFew09ECcvxFg" src="https://github.com/user-attachments/assets/ea50ab83-9874-4603-9260-968130cd7112" />

***

## Setting Up Noise Parameters
Now that we understand what each noise parameter does its time to add them to the code.

```
seed = 0

octaves = 10

persistence = .5

lacunarity = 2
```

This is what the full code should look like as of now:

```
import noise
import numpy as np
import PIL.Image, PIL.ImageDraw

#Elevation Noise Map Size
map_size = 300

#Elevation Noise Map
elevation_noise = np.zeros((map_size, map_size))

#Noise Parameters
seed = 0

octaves = 10

persistence = .5

lacunarity = 2
```

***

## Additional Parameters
There are two more parameters that we're going to include that aren't used in the noise.snoise2 function. Those parameters are zoom and redistribution.

```
zoom = 1

redistribution = 1
```

***

### Zoom
Zoom determines how zoomed in/out the map is. Counterintuitively, higher numbers decrease zoom and lower numbers increase it. Zoom can be set to any positive float.

Here is a map with a zoom of 1:

<img width="300" height="300" alt="1_8lYav8e8hzSH393Skw0BPA" src="https://github.com/user-attachments/assets/dd080e79-7935-4c54-9cd8-bcc68d41f944" />

Here is a map with a zoom of 0.5:

<img width="300" height="300" alt="1_ZzwmaHuUCfuPEXoxz4yp_Q" src="https://github.com/user-attachments/assets/d772951a-2a77-4d82-9101-fa1b8aebdaf0" />

***

### Redistribution
Redistribution skews noise values toward higher or lower extremes to control how common certain features are on the map. It can be set to any positive float.

This map has a redistribution of 1:

<img width="300" height="300" alt="1_2taFWhVfOV1t_qEjJ9KGGA" src="https://github.com/user-attachments/assets/5df390e7-0c98-47b7-8f40-2df54ebfa8c9" />

This map has a redistribution of 2:

<img width="300" height="300" alt="1_vRyLIGhWIIRTQIoHECmXRQ" src="https://github.com/user-attachments/assets/c315869d-a10a-4dbb-af0d-01b58f4034ee" />

***

## Setting Up the Additional Parameters
Again, since we understand what the additional parameters do we're going to add them to the file.

```
zoom = 1

redistribution = 1
```

Here is the full code:

```
import noise
import numpy as np
import PIL.Image, PIL.ImageDraw

#Elevation Noise Map Size
map_size = 300

#Elevation Noise Map
elevation_noise = np.zeros((map_size, map_size))

#Noise Parameters
seed = 0

octaves = 10

persistence = .5

lacunarity = 2

#Additional Parameters
zoom = 1

redistribution = 1
```

***

## Generating Noise
Now that we have all of the parameters set up, we can finally generate noise values for the elevation map.

***

### Step 1 - Iterating through the Map
Noise values are generated for each (x, y) position so we're going to have to iterate through them.

```
for y in range(map_size):
  for x in range(map_size):
    pass
```

***

### Step 2 - Normalizing the (X, Y)
Later on we're going to take the generated noise values and visualize them in a PNG image. We want the noise values to be dependent on the map_size setting not the size of the PNG. In order to do that, we just divide the x and y by the map_size.

Mathematically, this forces the x and y to be in between 0 and 1.

```
nx = (x / map_size)
ny = (y / map_size)
```

Next, we're going to subtract 0.5. This obviously causes the x and y to be in between -0.5 and 0.5 but more importantly it moves the origin (0, 0) from the top left corner to the center of the image.

```
nx = (x / map_size - 0.5)
ny = (y / map_size - 0.5)
```

This is useful for later tutorials where we can come back and apply additional math that generates elevation maps where the middle of the map has higher values that represent land and the edge as lower values that represent water. Essentially, allowing you to generate maps of islands surrounded by water.

Here is an example of an elevation map for an island:

<img width="400" height="400" alt="1_z7QwpsiaDH4zkU-9FeYC2A" src="https://github.com/user-attachments/assets/214e3d50-c2ba-49e6-b7bd-42276e3cf533" />

Here is terrain applied to the same map:

<img width="400" height="400" alt="1_kudfXclRyG9CmpmP_Y7ZaA" src="https://github.com/user-attachments/assets/df359ad4-e1f4-4a99-aaef-6071f560f32a" />

***

### Step 3 - Applying Zoom
Next, we're going to divide the nx and ny by the zoom parameter in order to apply it.

```
nx = (x / map_size - 0.5) / zoom
ny = (y / map_size - 0.5) / zoom
```

***

### Step 4 - Generating the Noise Value
Now we're going to pass in nx/ny into the snoise2 function, along with the other parameters in order to generate the noise values.

```
noise_value = noise.snoise2(
   nx,
   ny,
   base=seed,
   octaves=octaves,
   persistence=persistence,
   lacunarity=lacunarity
  )
```

***

### Step 5 - Normalizing the Noise Value
The snoise2 function returns values between -1 and 1. We need the values to be between 0 and 1 so we have to normalize them by dividing by 2 and adding 0.5.

```
noise_value = (noise_value / 2.0 + 0.5)
```

***

### Step 6 - Applying Redistribution

In order to apply redistribution we're going to set the noise_value to the power of the redistribution value.

```
noise_value = (noise_value / 2.0 + 0.5) ** redistribution
```

***

### Step 7- Storing the Noise Value
Finally, we need to store the noise value inside of elevation_noise for later use. We're going to use the min and max functions to ensure the noise values are within the 0–1 range.

```
elevation_noise[y, x] = min(1, max(0, noise_value))
```

Here is the full code:
```
import noise
import numpy as np
import PIL.Image, PIL.ImageDraw

#Elevation Noise Map Size
map_size = 300

#Elevation Noise Map
elevation_noise = np.zeros((map_size, map_size))

#Noise Parameters
seed = 0

octaves = 10

persistence = .5

lacunarity = 2

#Additional Parameters
zoom = 1

redistribution = 1

#Generate Noise
for y in range(map_size):
 for x in range(map_size):
  nx = (x / map_size - .5) / zoom
  ny = (y / map_size - .5) / zoom
  
  noise_value = noise.snoise2(
   nx,
   ny,
   base=seed,
   octaves=octaves,
   persistence=persistence,
   lacunarity=lacunarity
  )
  
  noise_value = (noise_value / 2.0 + .5) ** redistribution
  
  elevation_noise[y, x] = min(1, max(0, noise_value))
```

***

## Linear Interpolation
We're now generating noise values for the elevation map so the next step is to visualize those values. A common way of doing that is creating a grayscale image. If a noise value at a specific (x, y) is 0 the color is black. If the value is 1 the color is white. Everything in between 0 and 1 are varying shades of gray.

We can use something called linear interpolation to calculate the correct color based on the noise value.

The RGB for black is (0, 0, 0) and the RGB for white is (255, 255, 255). Let's say we have a noise value of 0.10. In order to calculate the color for that noise value we'll first start with the red channel and use the following formula:

```
black [red channel] + (white [red channel] - black [red channel]) * noise_value

new_red = 0 + (255 - 0) * 0.10 = 25.5
```

Then we'll repeat the formula for the green and blue channel.

```
new_red = 0 + (255 - 0) * 0.10 = 25.5

new_blue = 0 + (255 - 0) * .10 = 25.5

new_green = 0 + (255 - 0) * .10 = 25.5
```

If you round, the new RGB would be (26, 26, 26).

***

## Adding the Linear Interpolation Function
Now we're going to turn the linear interpolation formula into a reusable function.

We'll call the function interpolate_color and pass in three parameters: color1 (0, 0, 0), color2 (255, 255, 255), and t (noise value).

```
def interpolate_color(color1, color2, t):
  pass
```

Next we're going to create a sub-function that rounds the calculated RGB and ensures that it is between 0–255 since that's the valid range for RGB values.

```
def clamp_and_round(x):
  return max(0, min(255, int(round(x))))
```

Then we're going to calculate the value for each color channel.

```
r = color1[0] + (color2[0] - color1[0]) * t
g = color1[1] + (color2[1] - color1[1]) * t
b = color1[2] + (color2[2] - color1[2]) * t
```

Finally, we're going to return those values clamped and rounded inside of a tuple.

```
return (
  clamp_and_round(r),
  clamp_and_round(g),
  clamp_and_round(b), 
)
```

Here is the full code:

```
import noise
import numpy as np
import PIL.Image, PIL.ImageDraw

#Elevation Noise Map Size
map_size = 300

#Elevation Noise Map
elevation_noise = np.zeros((map_size, map_size))

#Noise Parameters
seed = 0

octaves = 10

persistence = .5

lacunarity = 2

#Additional Parameters
zoom = 1

redistribution = 1

#Generate Noise
for y in range(map_size):
 for x in range(map_size):
  nx = (x / map_size - .5) / zoom
  ny = (y / map_size - .5) / zoom
  
  noise_value = noise.snoise2(
   nx,
   ny,
   base=seed,
   octaves=octaves,
   persistence=persistence,
   lacunarity=lacunarity
  )
  
  noise_value = (noise_value / 2.0 + .5) ** redistribution
  
  elevation_noise[y, x] = min(1, max(0, noise_value))

#Linear Interpolation
def interpolate_color(color1, color2, t):  
 def clamp_and_round(x):
  return max(0, min(255, int(round(x))))
 
 r = color1[0] + (color2[0] - color1[0]) * t
 g = color1[1] + (color2[1] - color1[1]) * t
 b = color1[2] + (color2[2] - color1[2]) * t
 
 return (
  clamp_and_round(r), 
  clamp_and_round(g), 
  clamp_and_round(b),
 )
```

***

## Drawing the Elevation Map
We're now in the position where we can draw the elevation map as a PNG.

To begin, we'll define an image width and height.

```
img_w = 300
img_h = 300
```

Then we're going to create an image with a RGB mode and a white background.

```
img = PIL.Image.new("RGB", (img_w, img_h), "white")
```

In order to draw onto the image we have to create a Draw object while passing the image in as a parameter.

```
draw = PIL.ImageDraw.Draw(img)
```

Each elevation (x, y) is going to be drawn as a tile on the image so we have to calculate the tile width and height.

```
tile_w = img_w / map_size
tile_h = img_h / map_size
```

Now we're going to iterate through each (x, y) and calculate the top left position for the tile and the bottom right position.

```
for y in range(map_size):
 for x in range(map_size):
  tx = x * tile_w
  ty = y * tile_h
  
  tx1 = tx + tile_w
  ty1 = ty + tile_h
```

Then we're going to get the noise value.

```
noise_value = elevation_noise[y, x]
```

And then calculate the correct color. We'll have to pass in the noise value as a float.

```
color = interpolate_color((0,0,0), (255, 255, 255), float(noise_value))
```

Next we'll draw the rectangle onto the image by passing in the tile coordinates and the fill color.

```
draw.rectangle(
   [tx, ty, tx1, ty1],
   fill=color,
  )
```

Finally, outside of the for loops we'll use img.save to save the elevation map as a PNG.

```
img.save("elevation_map.png", "PNG")
```

***

## Final Code
Here is the final code. If you run the script and check the same directory as your .py file you should see your elevation_map.png.

```
import noise
import numpy as np
import PIL.Image, PIL.ImageDraw

#Elevation Noise Map Size
map_size = 300

#Elevation Noise Map
elevation_noise = np.zeros((map_size, map_size))

#Noise Parameters
seed = 0

octaves = 10

persistence = .5

lacunarity = 2

#Additional Parameters
zoom = 1

redistribution = 1

#Generate Noise
for y in range(map_size):
 for x in range(map_size):
  nx = (x / map_size - .5) / zoom
  ny = (y / map_size - .5) / zoom
  
  noise_value = noise.snoise2(
   nx,
   ny,
   base=seed,
   octaves=octaves,
   persistence=persistence,
   lacunarity=lacunarity
  )
  
  noise_value = (noise_value / 2.0 + .5) ** redistribution
  
  elevation_noise[y, x] = min(1, max(0, noise_value))

#Linear Interpolation
def interpolate_color(color1, color2, t):  
 def clamp_and_round(x):
  return max(0, min(255, int(round(x))))
 
 r = color1[0] + (color2[0] - color1[0]) * t
 g = color1[1] + (color2[1] - color1[1]) * t
 b = color1[2] + (color2[2] - color1[2]) * t
 
 return (
  clamp_and_round(r), 
  clamp_and_round(g), 
  clamp_and_round(b),
 )
 
#Draw Map
img_w = 300
img_h = 300

img = PIL.Image.new("RGB", (img_w, img_h), "white")

draw = PIL.ImageDraw.Draw(img)

tile_w = img_w / map_size
tile_h = img_h / map_size

for y in range(map_size):
 for x in range(map_size):
  tx = x * tile_w
  ty = y * tile_h
  
  tx1 = tx + tile_w
  ty1 = ty + tile_h
  
  noise_value = elevation_noise[y, x]
  
  color = interpolate_color((0,0,0), (255, 255, 255), float(noise_value))
  
  draw.rectangle(
   [tx, ty, tx1, ty1],
   fill=color,
  )

img.save("elevation_map.png", "PNG")
```

***

## What's Next?
You can play around with the different parameters to generate elevation maps that are to your liking.

In the next tutorial we'll go over how to assign terrain/biomes based on the elevation map.