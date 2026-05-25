# Customizing Building Types
You can customize the types of buildings you want to show up on the generated town maps.

The data for each building type is defined inside of a dictionary.

```
{
     "id": "house", # Unique identifier
     "name": "House", # Building name
     "color": "#8B5A2B", # Building color
     "size": (8, 14), # Min/max building size
     "min_quantity": 30, # Minimum quantity
     "max_quantity": 80, # Maximum quantity
     "priority": 1, # Priority. Higher is more important
}
```

That dictionary or dictionaries (if you want multiple buildings) are placed into a final dictionary.

```
building_types = {
     "house": {
          "id": "house",
          "name": "House",
          "color": "#8B5A2B",
          "size": (8, 14),
          "min_quantity": 30,
          "max_quantity": 80,
          "priority": 1,
     },
     "shop": {
          "id": "shop",
          "name": "Shop",
          "color": "#708090",
          "size": (10, 16),
          "min_quantity": 8,
          "max_quantity": 20,
          "priority": 10,
     }
}
```

Finally, you pass the dictionary into the TownForge object.

```
# Initialize TownForge with building types
generator = TownForge(building_types=building_types)

# Generate town map
generator.generate()

# Export town map image
generator.export_town_map_image()
```