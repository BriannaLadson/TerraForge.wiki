# Setting Up DungeonForge
In order to use **DungeonForge** you need to either have the dungeonforge.py in your working directory, or the terraforge folder inside of your directory.

Once you have that setup, the first thing you need to do is import it into your file.

```
from dungeonforge import DungeonForge
```

Next, you have to initialize it.

```
generator = DungeonForge()
```

Finally, you call its **.generate** method.

```
dungeon_map = generator.generate()
```

Below are images of generated dungeon maps visualized inside of the console.

![Dungeon Map](https://github.com/user-attachments/assets/d722c6d1-71db-4552-a586-cdf06190f20f)
![Dungeon Map 2](https://github.com/user-attachments/assets/eb1ba319-ec0e-4da9-9e5c-d902e9a65679)
