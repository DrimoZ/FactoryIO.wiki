# Customization

Factory'I/O allows extensive customization of its key features, Conveyor Belts and Inserters, through JSON files. These files can be edited to adjust various attributes, enabling you to tailor the mod to your specific needs.

## Customization Overview

### JSON Configuration Files

The mod uses JSON files located in the `config/factoryio` folder. These files control the behavior and properties of Conveyor Belts and Inserters.

### Editing JSON Files

1. Navigate to the `config/factoryio` folder in your Minecraft directory.
2. Open the desired JSON file with a text editor.
3. Modify the attributes as needed.
4. Save the file and restart Minecraft for the changes to take effect.

## Conveyor Belts

Conveyor Belts are used to transport items across your factory. You can customize their speed and direction.

### Configuration File

- **Path:** `config/factoryio/conveyorBelt.json`

### JSON Attributes

- **speed:** Sets the speed of the conveyor belt.
- **direction:** Sets the direction of item movement (e.g., north, south, east, west).

### Example JSON

```json
{
  "conveyorBelt": {
    "speed": "1.5",
    "direction": "north"
  }
}
