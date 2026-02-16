# Saving & Loading Presets
TerraForge allows you to save and load full generation configurations using JSON presets.

A preset includes:
- map size
- image size
- island settings
- noise types
- biomes

This makes it easy to reuse or share complete world generation setups.

***
## Exporting a Preset
Save the current configuration to a JSON file:

```
generator = TerraForge(noise_types=noise_types, biomes=biomes)
generator.export_preset("my_preset.json")
```

If the directory does not exist, it will be created automatically.

***
## Importing a Preset
Load a preset onto a TerraForge instance:

```
generator = TerraForge()
generator.import_preset("my_preset.json")
generator.generate()
```

Importing a preset replaces the current configuration on the instance.