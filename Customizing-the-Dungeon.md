# Customizing the Dungeon
There are several options you can pass into DungeonForge in order to generate a dungeon map that's to your liking.

***

## Seed
The **seed** is a value that initializes the random number generator. If you use the same **seed**, you'll get the same dungeon layout every time (as long as you keep the other settings the same). Valid values include any integer or string. Its default value is None.

```
generator = DungeonForge(
   seed = 10,
)
```

Below are dungeon maps with different seeds.

![Dungeon Map 3](https://github.com/user-attachments/assets/401640bd-415c-4236-83fc-894fe465ffde)
![Dungeon Map 4](https://github.com/user-attachments/assets/eea15e29-a4e8-4fa6-a3ae-ca57154731b3)

***

## Level Size
The **level_size** determines the width and height of the dungeon. Valid values are positive integers. Its default value is 25.

```
generator = DungeonForge(
   level_size = 15,
)
```

Below are dungeon maps with different level sizes.

![Dungeon Map 5](https://github.com/user-attachments/assets/0022162e-40ea-4a54-85aa-2ae3ca16c26d)
![Dungeon Map 6](https://github.com/user-attachments/assets/01a79839-c7cf-48eb-a1dd-f9e1933e4504)

***
## Room Size
The **room_size** sets the minimum/maximum width and height for the rooms. A valid value is a tuple with two positive integers (minimum, maximum). Its default value is (3, 6).

```
generator = DungeonForge(
   room_size = (10, 30),
)
```

Below are dungeon maps with different room sizes.

![Dungeon Map 7](https://github.com/user-attachments/assets/79307427-fac7-41d9-af26-4f0a8496140d)
![Dungeon Map 8](https://github.com/user-attachments/assets/fd16393c-4ea9-4817-a981-e0e0dab62d9c)

***
## Maximum Number of Rooms
The **max_rooms** sets the maximum number of rooms that will be generated on a level. Valid values are positive integers. Its default value is 10.

```
generator = DungeonForge(
   max_rooms = 6,
)
```

Below are dungeon maps with different **max_rooms** values.

![Dungeon Map 9](https://github.com/user-attachments/assets/12b08902-6947-4ce1-9ac7-68058bb9058b)
![Dungeon Map 10](https://github.com/user-attachments/assets/4d423d0c-b604-4b15-9e92-3749f9d3e109)

***
## Maximum Number of Failure
The **max_failure** sets the number of room placements failures that are allowed to happen on a level before stopping. Valid values are positive integers. Its default value is 10.

```
generator = DungeonForge(
   max_failure = 8,
)
```

***

## Number of Levels
The **z_levels** sets the number of levels to generate for the dungeon. Valid values are positive integers. Its default value is 3.

```
generator = DungeonForge(
   z_levels = 5,
)
```

Below is a short clip of the **dungeon_demo.py**, which allows you to move between the dungeon levels. 

![DungeonForge Gif](https://github.com/user-attachments/assets/4fd87d6f-8627-4d3b-953a-6a0b51fd070e)
