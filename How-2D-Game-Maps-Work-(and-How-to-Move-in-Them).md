# How 2D Game Maps Work (and How to Move in Them)
_A Beginner’s Guide to 2D Map Grids and Player Movement in Python_

![1_L5BvdxLJyjtJtWd3Q8t2SQ](https://github.com/user-attachments/assets/5aa3bbec-6130-42bf-a472-139df4a8d46e)

***
## Introduction
Game maps are typically represented as a grid of cells or tiles, where each position has a coordinate.

In a 2D map, each tile represents a position along both the x-axis and y-axis. This kind of map is essentially a grid of connected spaces arranged in rows and columns.

In this guide, you’ll create a 2D map using Python, place a player on it, and implement movement logic that lets the player move across the grid in all eight directions.

![1_5EqHhWdkutCAqgGTlcHMuA](https://github.com/user-attachments/assets/7421a0d0-c115-4ed0-b6f3-f7fc6f93cbc2)

Along the way, you’ll gain a solid understanding of two-dimensional grid representation and movement logic — core systems that not only power tile-based games, RPGs, and strategy titles, but also serve as the foundation for advanced topics like procedural map generation and pathfinding.

***
## Understanding 2D Maps
### What is a 2D Map?
Graphically, a 2D map is a grid made up of rows and columns of cells.

Here’s a grid with 5 rows and 5 columns.

![1_gS2Q56fNrFEMiXrLk_cpZw](https://github.com/user-attachments/assets/8dd88d07-04b3-4e26-8766-ec9cf76bfd6a)

Programmatically, this can be represented with a 2D list — or a list with additional lists inside of it.

```
map = [
  [0, 1, 2, 3, 4],
  [0, 1, 2, 3, 4],
  [0, 1, 2, 3, 4],
  [0, 1, 2, 3, 4],
  [0, 1, 2, 3, 4],
]
```

***
### Placing the Player
Each cell represents both an x coordinate (its column) and a y coordinate (its row).

![1_dioC1T86ensetjn1XoFQQg](https://github.com/user-attachments/assets/d5d5a37b-bf15-4102-80f4-e1265fb845c0)

In order to place the player in a specific cell, you’ll set the player’s x and y variable equal to that cell’s coordinates. A common way to do that is by giving the player both an x and y variable and setting them to the appropriate integers.

```
player.x = 0
player.y = 0
```

Let’s say we want to place the player at (1, 3).

```
player.x = 1
player.y = 3
```

To find the correct cell to place the player in, we’ll first find the row that matches the player’s y position.

![1_PAH0uiL1bqjHN12AUQJCsg](https://github.com/user-attachments/assets/a7edb25b-c726-4562-9ecd-84d38dc38b06)

Then we’ll find the column inside of that row that matches the player’s x position.

![1_VL3evFVVXB1-f53Bjtc8Yw](https://github.com/user-attachments/assets/5126b757-6a4b-4868-a02b-3db0add8d233)

This is what placing the player in a specific cell would look like graphically.

![1_OIgiveLzPlp5ajD8SbSQ8g](https://github.com/user-attachments/assets/331b8610-32dd-4720-9917-31685556e028)
![1_ik7Ky-YNgInWXx3KSmiCIQ](https://github.com/user-attachments/assets/4a40775a-b536-4608-ac43-27beae56e13b)
![1_jn6QX6oMkOXn-upTEgSVNw](https://github.com/user-attachments/assets/66f42d7b-3bd6-4030-894f-8f4e921c40c2)

***
### Moving the Player
Moving the player between the cells is as simple as adding or subtracting 1.

If the player wants to move north (or up) from the current cell, you’ll subtract 1 from the y coordinate.

```
player.y -= 1
```

![1_99OXzSRynz4RQDq_9yRsUQ](https://github.com/user-attachments/assets/c894e6b5-4f8e-4d42-aafc-c95d85c3ca97)

Its the opposite when moving south (or down) from the current cell. You’ll add 1 instead.

```
player.y += 1
```

![1_bmvnnhNtnOf1MU7qRE-4cg](https://github.com/user-attachments/assets/af8a7b98-8f26-4db4-bfae-07b07cc1bb2d)

When moving west (or left) you’ll subtract 1 from the x coordinate.

```
player.x -= 1
```

![1_ZhVUn8-XRhpaMewlCC80FQ](https://github.com/user-attachments/assets/a34db832-568c-4091-abca-7d1319fccf92)


When moving east (or right) you’ll add 1 to the x coordinate.

```
player.x += 1
```

![1_MNGQNJfPqNm-MC5FIX-edw](https://github.com/user-attachments/assets/5cdd1199-0822-4d2e-a67b-3c9eb5128a2c)

To move diagonally, you simply adjust both coordinates at the same time.

In order to move northwest, you’ll subtract both of the coordinates by 1.

![1_b4pdNSfFYGrWk7Cuae1hZw](https://github.com/user-attachments/assets/262a13f7-381e-4a8b-ab81-f5bf303590e2)

For northeast, you’ll subtract 1 from the y and add 1 to the x.

![1_Qu5YAAk8X1aMhSGjC_1RSA](https://github.com/user-attachments/assets/0d2f90ed-ddfa-4531-8a29-5c3ebeb5a6c8)

To move southwest, you’ll add 1 to the y and subtract 1 from the x.

![1_0rDVsKq4Z0k7j_UTa0U6Bw](https://github.com/user-attachments/assets/91b32379-3b82-4593-9092-27d88c95923f)

Finally, to move southeast, you’ll add 1 to both coordinates.

![1_TV-MgVNuf4KDmxYAugGLKA](https://github.com/user-attachments/assets/499b3417-f6fe-4f8f-b1ef-be8205b3eacf)

You don’t need to memorize each direction separately. Just remember these two rules:

1. The y coordinate controls vertical movement. Decreasing y moves the player north (up), increasing y moves the player south (down).
2. The x coordinate controls horizontal movement. Decreasing x moves the player west (left), increasing x moves the player east (right).

***
## Coding the 2D Map in Python
Now that you understand how 2D maps work, let’s create one and allow the player to move throughout. Open a blank .py file to code in.

### Defining the Map
The first step is to define the map. We’ll use the same list representation that was shown in the previous section. You can make the map as large or as small as you want!

```
map = [
  [0, 1, 2, 3, 4],
  [0, 1, 2, 3, 4],
  [0, 1, 2, 3, 4],
  [0, 1, 2, 3, 4],
  [0, 1, 2, 3, 4],
]
```

### Displaying the Map
The next step is to display the map. We’ll start off with a for loop that iterates through each y.

```
for y in map:
```

This is what’s happening graphically.

![1_PX3Q2giYOw4CfOrVKHaJSg](https://github.com/user-attachments/assets/2bec65e9-f860-4b36-b12e-0006b408d71d)

Then we’ll add another for loop that iterates through each x that’s inside of each y.

```
for y in map:
  for x in y: # New Line
```

Again, here’s a graphical representation of what’s happening using the first y as an example.

![1_fMhg2cQNE4LgU0XUlyuZ3w](https://github.com/user-attachments/assets/7c8265da-12ec-4e6d-a831-928c53a0aa6f)

Inside of the second loop, we’ll use an f-string. which lets us insert the value of x inside square brackets so that it looks like a tile on the map.

```
for y in map:
  for x in map:
    f"[{x}]" # New Line
```

Next, we’ll display the f-string by using the print function.

By default, the print function automatically moves to the next vertical row when printing. We want the x’s in the same y to be printed on the same row. The first step to achieving this is to use the end keyword argument.

```
for y in map:
  for x in map:
    print(f"[{x}]", end="") # New Line
```

This causes all of the x’s to be printed on the same row.

![1_fpVOh4SByedEh2KIViHRSQ](https://github.com/user-attachments/assets/1b1a1880-75ba-4a0c-b86f-aeba98cb5a6a)

In order to create multiple rows, we need to call the print function inside of the first for loop but after the second loop.

```
for y in map:
  for x in map:
    print(f"[{x}]", end="")
  
  print() #New Line
```

This is the final result for the map.

![1_mpeWxnMtr7Rznynej0j2wA](https://github.com/user-attachments/assets/384fe471-b182-449b-a146-53eb9acc12db)

### Displaying the Player
Now that we have the map displayed we can display the player. Underneath the map, we’ll create a variable called player_x and another variable called player_y. Set both variables equal to 0.

Earlier we used player.x and player.y to show how a player’s position might be stored in a class but since we’re keeping things simple here, we’ll just use a regular variable.

```
player_x = 0
player_y = 0
```

In order to display the player on the map we’re going to take the cell that the player is in and instead of printing [0], we’ll print [@].

Underneath the player coordinates and above the first for loop we need to create another variable called y_index.

```
y_index = 0
```

Later on we’re going to compare the x and y that’s currently being iterated through in the for loops to the player’s coordinates. If they match, we’ll draw the @ instead of the tile’s number.

With the way the for loops are set up, the x is already an integer which makes it easy to compare to the player_x variable. But the y is a list instead of an integer, which means it can’t be compared to player_y. To get around this we created y_index to act as a stand in for the y.

We have the y_index created so the next step is to update it whenever the y changes. Inside of the first for loop but after the second one we’re going to update it.

```
y_index = 0

for y in map:
  for x in map:
    print(f"[{x}]", end="")
  
  y_index += 1 #New Line

  print()
```

Inside of the for loop and above the print statement, we’ll create an if statement that checks if the player is in the current cell. If so, we’ll print [@].

```
y_index = 0

for y in map:
  for x in map:
    if y_index == player_y and x == player_x: # New Lines
      print("[@]", end="") 
    
    print(f"[{x}]", end="")
  
  y_index += 1

  print()
```

If the player isn’t in the current cell, we’ll use an else statement to print the cell’s number instead. Now add an else statement below the if. Inside the else, print the regular cell instead, like this:

```
y_index = 0

for y in map:
  for x in map:
    if y_index == player_y and x == player_x:
      print(f"[@]", end="")
    
    else: # New Lines
      print(f"[{x}]", end="")
  
  y_index += 1

  print()
```

This is what your complete code should look like.

```
map = [
 [0, 1, 2, 3, 4],
 [0, 1, 2, 3, 4],
 [0, 1, 2, 3, 4],
 [0, 1, 2, 3, 4],
 [0, 1, 2, 3, 4],
]

player_x = 0
player_y = 0

y_index = 0

for y in map:
 for x in y:
  if y_index == player_y and x == player_x:
   print(f"[@]", end="")
  
  else:
   print(f"[{x}]", end="")
 
 y_index += 1
 
 print()
```

Your output should look like this when you run the code.

![1_FudkIvkJCL-zDOmY8E2zEQ](https://github.com/user-attachments/assets/e4cf4c4b-d133-4955-b2f1-231f6bd51fdf)

### Moving the Player
Finally, we can implement player movement and allow the player to move in all 8 directions on the map.

To do this, we’ll use a while loop. A while loop runs over and over again as long as its condition is true.

In our case, we’ll use while True:, which means the loop will repeat forever until we manually stop it. This allows the game to continuously update the map and respond to player input.

We’ll start the loop above the y_index variable.

```
while True:
  y_index = 0
```

Next, we’ll move the for loops underneath the while loop.

```
while True:
 y_index = 0

 for y in map:
  for x in y:
   if y_index == player_y and x == player_x:
    print(f"[@]", end="")
   
   else:
    print(f"[{x}]", end="")
  
  y_index += 1
  
  print()
```

In order for the player character to move, the player has to give some type of input. We can use the input statement to get the game to wait for input from the player.

```
cmd = input("-->")
```

The player can type in anything, but we only want the game to react when they type specific commands — like n to move north, w to move west, or q to quit. We can use the if statement to determine what happens next.

The player needs the ability to quit and exit the loop so we’ll check if the player entered the letter q. If they did, we’ll exit the while loop and quit the game by using the break statement.

```
if cmd == "q":
     break
```

Now we can allow the player to move north by checking if they entered the letter n (N).

As you know, moving the player north involves subtracting their current y position by 1 but if they’re at position 0 when they move, the player will move off of the map.

![1_86OrkomtjHM_pL0jUWqt4A](https://github.com/user-attachments/assets/05b9c0f6-82fb-4b28-afc5-3287ea20ae71)

To prevent the player from moving off the map, we’ll only allow north movement if player_y > 0. We combine this with a check for the n command using elif.

```
elif cmd == "n" and player_y > 0:
     player_y -= 1
```

We have to do something similar for when the player wants to move south. We’ll check if the player entered the letter s.

In order to move the player south we have to increase their y position by 1, which is fine until they reach the other end of the map.

![1_L7Ti7y04ZvKLkiPX5qrBCw](https://github.com/user-attachments/assets/1d163390-2104-42ef-bfd8-74a1e18dc4a7)

Notice that the y coordinate for the first row starts at 0. Since there are five rows total, the last row ends at a y coordinate of 4 rather than 5. To make sure the player doesn’t move past the bottom edge, we can check if player_y is less than the length of the map minus 1 before allowing the move. We’ll need another elif statement for this.

```
elif cmd == "s" and player_y < len(map) - 1:
  player_y += 1
```

We’ll repeat the process for the west direction while keeping the player from moving off of the map.

![1_VAKJWxZ4FGeq7L2ndnAaxA](https://github.com/user-attachments/assets/2b031405-f941-4143-a8c7-9346f5107715)

```
elif cmd == "w" and player_x > 0:
  player_x -= 1
```

Yet again, we’ll do the same thing for the east direction.

![1_dZkjAe9pdhrFZNZNUSvLMg](https://github.com/user-attachments/assets/6f8c9577-c772-4f07-8aba-5007f45f2dcd)

```
elif cmd == "e" and player_x < len(map) - 1:
  player_x += 1
```

Now that we have the four main directions implemented we can now add the diagonal directions.

Here’s northwest.

```
elif cmd == "nw" and player_y > 0 and player_x > 0:
  player_y -= 1
  player_x -= 1
```

Northeast.

```
elif cmd == "ne" and player_y > 0 and player_x < len(map) - 1:
  player_y -= 1
  player_x += 1
```

Southwest.

```
elif cmd == "sw" and player_y <  len(map) - 1 and player_x > 0:
  player_y += 1
  player_x -= 1
```

And finally, southeast.

```
elif cmd == "se" and player_y <  len(map) - 1 and player_x < len(map) - 1:
  player_y += 1
  player_x += 1
```

### Complete Code
This is what the complete code should look like:

```
map = [
 [0, 1, 2, 3, 4],
 [0, 1, 2, 3, 4],
 [0, 1, 2, 3, 4],
 [0, 1, 2, 3, 4],
 [0, 1, 2, 3, 4],
]

player_x = 0
player_y = 0

while True:
 y_index = 0

 for y in map:
  for x in y:
   if y_index == player_y and x == player_x:
    print(f"[@]", end="")
   
   else:
    print(f"[{x}]", end="")
  
  y_index += 1
  
  print()
  
 cmd = input("-->")
 
 if cmd == "q":
  break
  
 elif cmd == "n" and player_y > 0:
  player_y -= 1
  
 elif cmd == "s" and player_y < len(map) - 1:
  player_y += 1
  
 elif cmd == "w" and player_x > 0:
  player_x -= 1
  
 elif cmd == "e" and player_x < len(map) - 1:
  player_x += 1
  
 elif cmd == "nw" and player_y > 0 and player_x > 0:
  player_y -= 1
  player_x -= 1
  
 elif cmd == "ne" and player_y > 0 and player_x < len(map) - 1:
  player_y -= 1
  player_x += 1
  
 elif cmd == "sw" and player_y <  len(map) - 1 and player_x > 0:
  player_y += 1
  player_x -= 1
  
 elif cmd == "se" and player_y <  len(map) - 1 and player_x < len(map) - 1:
  player_y += 1
  player_x += 1
```

### Result
Now, if you run the code you’ll be able to move in all 8 directions and quit the game.

![1_5EqHhWdkutCAqgGTlcHMuA](https://github.com/user-attachments/assets/540d7158-caed-4c54-88a0-14eeb277d2cb)

***
## Wrapping Up
Congrats!

You just built a working 2D map system using Python. You learned how to:

* Represent a 2D map with a list
* Display the map in the console
* Place a player on the map
* Move the player in all 8 directions using input

These are fundamental concepts used in countless grid-based games — and now you understand how they work at their core.

