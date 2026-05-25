# Requirements
You'll need to install the following libraries in order to use TownForge.
* [noise](https://pypi.org/project/noise/)
* [numpy](https://pypi.org/project/numpy/)
* [pillow](https://pypi.org/project/pillow/)

You can pip install them by using the following command:
```
pip install noise numpy pillow
```

***

# Installing TownForge
TownForge is a part of the TerraForge library so you'll need to install that. 

You can install TerraForge using [pip](https://pypi.org/project/terraforge-core/).
```
pip install terraforge-core
```

***

# Using TownForge
The first thing you have to do is import TownForge into your file.

```
from terraforge import TownForge
```

Next, you have to initialize it.

```
generator = DungeonForge()
```

Then, you call its **.generate** method.

```
generator.generate()
```

Finally, you can export the generated map as an image.

```
generator.export_town_map_image()
```

Below are images of generated town maps.

<img width="300" height="300" alt="town_map" src="https://github.com/user-attachments/assets/2fcab288-93aa-41de-9743-ec3e1828492e" />

<img width="300" height="300" alt="town_map" src="https://github.com/user-attachments/assets/1e71f9c8-eff9-4598-adee-df7c4a15490a" />
