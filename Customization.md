Factory'I/O offers extensive customization options through TOML and JSON configuration files. This allows you to control the creation and settings of default inserters and conveyor belts, as well as create entirely new ones tailored to your needs.

# Default Inserters and Conveyor Belts

## Enabling/Disabling Default Inserters and Conveyor Belts

By editing the `factory_io-common.toml` file located in `config/factory_io`, you can enable or disable the creation of default inserters and conveyor belts. 

_Adjust the values (true or false) as needed to enable or disable._

## Editing Default Inserters
- Create a new JSON file in the config/factory_io/inserters/ directory.
- Name the JSON file with the same ID as the default inserteryou wish to modify.

[Learn more about creating JSON files for inserter](https://github.com/DrimoZ/FactoryIO/wiki/Customization#creating-new-inserters-and-conveyor-belts).

## Editing Default Conveyor Belts
- Create a new JSON file in the config/factory_io/conveyor-belts/ directory.
- Name the JSON file with the same ID as the default conveyor you wish to modify.

[Learn more about creating JSON files for conveyor-belts](https://github.com/DrimoZ/FactoryIO/wiki/Customization#creating-new-inserters-and-conveyor-belts).


# Creating new Inserters and Conveyor Belts
To create a new Inserter or Conveyor Belt in Factory'I/O, follow these steps:

## Inserters

### Step 1: Create a New Inserter JSON File

1. Navigate to the `config/factory_io/inserters/` directory in your mod installation folder.
2. Create a new JSON file with a unique ID for your inserter. For example, `custom_inserter.json`.

### Step 2: Define Inserter Parameters

Here is an exemple for an :

```json
{
  "id": "custom_inserter",
  "useEnergy": true,
  "affectedByRedstone": true,
  "energyCapacity": 25000,
  "energyTransferRate": 5000,
  "energyConsumption": 300,
  "grabDistance": 1,
  "cooldownBetweenActions": 400,
  "preferredItemCountPerAction": 1,

  
}
```

Use the following template as a starting point for defining parameters for your inserter:

```json
{
  "id": "custom_inserter",
  "name": "Custom Inserter",
  "useEnergy": true,
  "affectedByRedstone": true,
  "energyCapacity": 25000,
  "energyTransferRate": 5000,
  "energyConsumption": 300,
  "grabDistance": 1,
  "cooldownBetweenActions": 400,
  "preferredItemCountPerAction": 1
}
```

### Step 3: Add Textures

1. Locate the textures folder for inserters at `assets/factory_io/textures/block/inserters/`.
2. Add your inserter textures in this folder:
  - `custom_inserter.png` : Texture for the enabled inserter.
  - `custom_inserter_disabled.png` (if `affectedByRedstone` is `true`) : Texture for the disabled inserter when affected by redstone.


## Applying Changes
After editing and saving the TOML and JSON files, restart Minecraft to apply the changes. Your custom settings for inserters and conveyor belts will now be active in your Factory'I/O game.

### Troubleshooting Customizations
If your customizations do not take effect in-game, ensure:

1. **File Paths**: JSON files are correctly placed in `config/factory_io/inserters/` or `config/factory_io/conveyor-belts/`.
2. **Syntax**: JSON files have correct syntax without any errors.
3. **Mod Compatibility**: Ensure your custom configurations are compatible with the current version of Factory'I/O.

For additional help, refer to the [Troubleshooting](https://github.com/DrimoZ/FactoryIO/wiki/Troubleshooting) page or seek assistance in our [Community](https://github.com/DrimoZ/FactoryIO/wiki/Community).