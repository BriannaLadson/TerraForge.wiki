# Requirements
You'll need to install the following libraries in order to use DungeonForge.
* [noise](https://pypi.org/project/noise/)
* [numpy](https://pypi.org/project/numpy/)
* [pillow](https://pypi.org/project/pillow/)

You can pip install them by using the following command:
```
pip install noise numpy pillow
```

***

# Installing DungeonForge
DungeonForge is a part of the TerraForge library so you'll need to install that. 

You can install TerraForge using [pip](https://pypi.org/project/terraforge-core/).
```
pip install terraforge-core
```

***

# Using DungeonForge 
The first thing you have to do is import DungeonForge into your file.

```
from terraforge import DungeonForge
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
