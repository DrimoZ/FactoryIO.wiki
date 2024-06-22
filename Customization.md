# Customization

Factory'I/O offers extensive customization options through TOML and JSON configuration files. This allows you to control the creation and settings of default inserters and conveyors, as well as create entirely new ones tailored to your needs.

## Default Inserters and Conveyors

### Enabling/Disabling Default Inserters and Conveyors

By editing the `factory_io-common.toml` file located in `config/factory_io`, you can enable or disable the creation of default inserters and conveyors. 

_Adjust the values (true or false) as needed to enable or disable._

### Editing Default Inserters
To customize a default inserter, create a new JSON file in the config/factory_io/inserters/ directory with the same ID as the default inserter you wish to modify.

### Editing Default Conveyors
To customize a default conveyor, create a new JSON file in the config/factory_io/conveyors/ directory with the same ID as the default conveyor you wish to modify.

## Creating new Inserters and Conveyors

### Applying Changes
After editing and saving the TOML and JSON files, restart Minecraft to apply the changes. Your custom settings for inserters and conveyors will now be active in your Factory'I/O game.

#### Troubleshooting Customizations
If your customizations do not take effect in-game, ensure:

1. **File Paths**: JSON files are correctly placed in config/factory_io/inserters/ or config/factory_io/conveyors/.
2. **Syntax**: JSON files have correct syntax without any errors.
3. **Mod Compatibility**: Ensure your custom configurations are compatible with the current version of Factory'I/O.

For additional help, refer to the [Troubleshooting](https://github.com/DrimoZ/FactoryIO/wiki/Troubleshooting) page or seek assistance in our [Community](https://github.com/DrimoZ/FactoryIO/wiki/Community).