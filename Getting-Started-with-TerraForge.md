# Requirements
You'll need to install the following libraries in order to use TerraForge.
* [noise](https://pypi.org/project/noise/)
* [numpy](https://pypi.org/project/numpy/)
* [pillow](https://pypi.org/project/pillow/)

You can pip install them by using the following command:
```
pip install noise numpy pillow
```

# Installing TerraForge
You can install TerraForge using [pip](https://pypi.org/project/terraforge-core/).
```
pip install terraforge-core
```

# Using TerraForge
Assuming that you have TerraForge installed or have the terraforge.py in your working directory, the first thing you have to do is import it into your file.

`from terraforge import TerraForge`

Next, you have to initialize it.

`TerraForge()`

Finally, you call its **.generate** method.

`TerraForge.generate()`

If you check inside your working directory. You'll see a biome_map.png and an elevation_map.png. Below are examples.

![biome_map](https://github.com/user-attachments/assets/dd6275be-7e78-4564-8924-ddf84d299325)
![elevation_map](https://github.com/user-attachments/assets/7c89ceca-a337-4593-a8e7-6183b57d6a69)


