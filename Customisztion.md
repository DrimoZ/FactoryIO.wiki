# Customization

Factory'I/O offers extensive customization options through TOML and JSON configuration files. This allows you to control the creation and settings of default inserters and conveyors, as well as create entirely new ones tailored to your needs.

## Default Inserters and Conveyors

### Enabling/Disabling Default Inserters and Conveyors

By editing the `factory_io-common.toml` file located in `config/factory_io`, you can enable or disable the creation of default inserters and conveyors. 

_Adjust the values (true or false) as needed to enable or disable._

### Editing Default Inserters
To customize a default inserter, create a new JSON file in the config/factory_io/inserters/ directory with the same ID as the default inserter you wish to modify.

#### Example: Custom Inserter JSON
Suppose you want to customize the default inserter with ID basic_inserter. Create a file named `basic_inserter.json` in `config/factory_io/inserters/` :

```json
{
  "pickupSpeed": "2.5",
  "dropoffSpeed": "1.8"
}
```