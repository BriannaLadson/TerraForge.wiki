# How 1D Game Maps Work (and How to Move in Them)
_A Beginner's Guide to 1D Map Grids and Player Movement in Python_

***
## Introduction
Game maps are typically represented as a grid of cells or tiles, where each position has a coordinate.

In a 1D map, each tile represents a position along a single axis — the x-axis. This kind of map is essentially a straight line of connected spaces.

In this guide, you’ll create a 1D map using Python, place a player on it, and implement movement logic that lets the player travel left and right along the map.

Along the way, you’ll gain a solid understanding of grid representation and movement logic — foundational systems that power many types of 2D and 3D games, starting with the basics.

***
## Understanding 1D Maps
### What is a 1D Map?
Graphically, a 1D map is just a single row of cells.

![1_o0zJ0pXCRWI1g5-zallecg](https://github.com/user-attachments/assets/126163c2-0e3c-4f3b-b591-d2d5d714b325)

Programmatically, this can be represented with a list.

```
map = [0, 1, 2]
```

### Placing the Player
Each cell represents an x coordinate or position. In order to place the player in a specific cell you’ll set the player’s x coordinate equal to the cell’s x coordinate. A common way to do that is by giving the player an x variable and setting it to the appropriate integer.

```
player.x = 0
```

This is what placing the player in a specific cell would look like graphically.

![1_dD7x6kVepguJSiGAMKTT6A](https://github.com/user-attachments/assets/78f494a2-1fc8-4686-8901-77871e6e4a98)

### Moving the Player
Moving the player between the cells is as simple as adding or subtracting 1. If the player is at cell 1 and wants to move left, you would do:

```
player.x -= 1
```

![1_7mqEUArWbT9_EYeipzkHZA](https://github.com/user-attachments/assets/76379996-d6f6-4748-9275-55e6f6ddb48b)

If the player wants to move right from cell 1, you would do:

```
player.x += 1
```

![1_6xY0aETysBioGbu4R8cckA](https://github.com/user-attachments/assets/3c8dfcea-4073-42d2-b0c0-312bf0db526b)

***
## Coding the 1D Map in Python
### Introduction
Now that you understand how 1D maps work, let’s create one and allow the player to move throughout horizontally. Open a blank .py file to code in.

### Defining the Map
The first step is to define the map. You’ll use the same list representation that was shown in the previous chapter. You can make the map longer if you want!

```
map = [0, 1, 2]
```

### Displaying the Map
The next step is to display the map. We’ll start off with a for loop that iterates through each cell.

```
for x in map:
```

Inside the loop, we’ll use an f-string, which lets us insert the value of x inside square brackets so that it looks like a tile on the map:

```
for x in map:
     f"[{x}]"
```

Next, we’ll display the f-string by using the print function.

```
for x in map:
     print(f"[{x}]")
```

By default, the print function automatically moves to the next vertical row when printing. We want everything to be printed on the same row, so we’ll need to use the end keyword argument.

```
for x in map:
     print(f"[{x}]", end="")
```

This is what your complete code should look like:

```
map = [0, 1, 2]

for x in map:
     print(f"[{x}]", end="")
```

Now if you run the code, the output should look something like this:

![1_ps13QojLi6nCKPwvif-uEg](https://github.com/user-attachments/assets/0a18150c-8007-48c6-9bc1-dc527bac964f)

### Displaying the Player
Now that we have the map displayed we can display the player. Underneath the map, we’ll create a variable called player_x and set it equal to 0.

Earlier we used player.x to show how a player’s position might be stored in a class. But since we’re keeping things simple here, we’ll just use a regular variable.

```
player_x = 0
```

In order to display the player on the map we’re going to take the cell that the player is in and instead of printing [0], we’ll print [@].

Inside of the for loop and above the print statement, we’ll create an if statement that checks if the player is in the current cell. If so, we’ll print [@].

```
if x == player_x:
     print(f"[@]", end="")
```

If the player isn’t in the current cell, we’ll use an else statement to print the cell’s number instead. Now add an else statement below the if. Inside the else, print the regular cell instead, like this:

```
else:
     print(f"[{x}]", end="")
```

This is what your complete code should look like.

```
map = [0, 1, 2]

player_x = 0

for x in map:
     if x == player_x:
          print(f"[@]", end="")

     else:
          print(f"[{x}]", end="")
```

Your output should look like this when you run the code.

![1_RU0aJitkgqhRBn7J50GTMg](https://github.com/user-attachments/assets/fcd16fd6-322d-4d31-b8d2-7e7979feddd2)

### Moving the Player
Finally, we can implement player movement and allow the player to move left and right on the map.

To do this, we’ll use a while loop. A while loop runs over and over again as long as its condition is true.

In our case, we’ll use while True:, which means the loop will repeat forever until we manually stop it. This allows the game to continuously update the map and respond to player input.

We’ll start the loop underneath the player_x variable.

```
while True:
```

Next, we’ll indent the for loop underneath the while loop.

```
while True:
     for x in map:
          if x == player_x:
               print(f"[@]", end="")

          else:
               print(f"[{x}]", end="")
```

Because the print statements inside of the for loop use the end keyword to stay on the same row, we have to force the program to go to the next row. We’ll call another print statement outside of the for loop.

```
print()
```

In order for the player character to move, the player has to give some type of input. We can use the input statement to get the game to wait for input from the player.


```
cmd = input("-->") 
```

The player can type in anything, but we only want the game to react when they type specific commands — like l to move left, r to move right, or q to quit. We can use the if statement to determine what happens next.

The player needs the ability to quit and exit the loop so we’ll check if the player entered the letter q. If they did, we’ll exit the while loop and quit the game by using the break statement.

```
if cmd == "q":
     break
```

Now we can allow the player to move left by checking if they entered the letter l (L).

As you know, moving the player left involves subtracting their current position by 1 but if they’re at position 0 when they move, the player will move off of the map.

![1_Pfgf_EV9gb5KznXcSNFV0A](https://github.com/user-attachments/assets/d86851bd-eaca-4a9c-a9b9-1fdc6276cf56)

To prevent the player from moving off the map, we’ll only allow left movement if player_x > 0. We combine this with a check for the l command using elif.

Since we already have an if statement, we’ll have to use an elif statement instead.

```
elif cmd == "l" and player_x > 0:
     player_x -= 1
```

We have to do something similar for when the player wants to move right. We’ll check if the player entered the letter r.

In order to move the player right we have to increase their position by 1, which is fine until they reach the other end of the map.

![1_pZt4rwVtVysQPq5e3g3HQg](https://github.com/user-attachments/assets/f9d77c55-a547-48d0-bd09-1482ef31a51b)

Notice that there are three positions in the map but the first position starts with the number or index of 0. We can use this to check if the player_x is less than the length of the map minus 1 in the statement. We’ll need another elif statement.

```
elif cmd == "r" and player_x < len(map) - 1:
     player_x +=1
```

### Complete Code
This is what the complete code should look like:

```
map = [0, 1, 2]

player_x = 0

while True:
     for x in map:
          if x == player_x:
               print(f"[@]", end="")
          else:
               print(f"[{x}]", end="")

     print()

     cmd = input("-->")

     if cmd == 
![1_G9cIaBaq45yyPgM5jZUtDg](https://github.com/user-attachments/assets/d44d7adf-23e5-422a-ac09-c209dc90d16f)
"q":
          break

     elif cmd == "l" and player_x > 0:
          player_x -= 1

     elif cmd == "r" and player_x < len(map) - 1:
          player_x += 1
```

### Result
Now, if you run the code you’ll be able to move left and right and quit the game.

![1_G9cIaBaq45yyPgM5jZUtDg](https://github.com/user-attachments/assets/f2010514-30f4-4645-bdf4-9aaaab45e5d4)

***
## Wrapping Up
Congrats!

You just built a working 1D map system using Python. You learned how to:

* Represent a 1D map with a list
* Display the map in the console
* Place a player on the map
* Move the player left and right using input

These are the exact building blocks behind many game systems — and now you know how they work under the hood.
