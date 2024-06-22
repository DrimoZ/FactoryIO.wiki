Inserters in Factory'I/O are essential for automating item transport within your factory setups. This page covers their general uses, specifications, and customization options through JSON parameters.

## General Uses

Inserters are primarily used to:
- Automatically transfer items between machines and containers.
- Facilitate assembly and production lines by streamlining item movement.
- Respond to redstone signals for conditional item transfer operations.

## Specifications

Inserters in Factory'I/O come in various types, each with unique characteristics:

### Burner Inserter
![Burner Inserter](path/to/burner/inserter/image.png)
- **Description**: Burns fuels instead of energy to operate.
- **Usage**: Ideal for setups without access to energy sources.

### Inserter
![Inserter](path/to/inserter/image.png)
- **Description**: Basic inserter that operates using energy.
- **Usage**: Versatile for general item handling tasks.

### Filter Inserter
![Filter Inserter](path/to/filter/inserter/image.png)
- **Description**: Includes a 5-item filter (whitelist/blacklist) for specific item handling.
- **Usage**: Ensures precise item sorting and handling.

### Long Handed Inserter
![Long Handed Inserter](path/to/long/inserter/image.png)
- **Description**: Grabs items from 2 blocks away, extending reach capabilities.
- **Usage**: Useful for longer reach requirements in production lines.

### Fast Inserter
![Fast Inserter](path/to/fast/inserter/image.png)
- **Description**: Operates faster than basic inserters, enhancing item transfer speed.
- **Usage**: Increases efficiency in high-throughput production environments.

### Stack Inserter
![Stack Inserter](path/to/stack/inserter/image.png)
- **Description**: Grabs and moves multiple items per operation (typically 3 items).
- **Usage**: Efficiently handles large quantities of items, reducing operational cycles.

### Stack Filter Inserter
![Stack Filter Inserter](path/to/stack/filter/inserter/image.png)
- **Description**: Combines the capabilities of both stack and filter inserters.
- **Usage**: Enables efficient handling and sorting of multiple items with specific filtering.

## Customization through JSON Parameters

To customize inserters in Factory'I/O, modify their behavior using JSON configuration files. Below are some parameters you can adjust:

### JSON Parameters

Refer to the following parameters to customize inserter behavior (`config/factory_io/inserters/`):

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

id: Unique identifier for the inserter.
name: Display name of the inserter.
useEnergy: Boolean indicating if the inserter uses energy.
affectedByRedstone: Boolean for redstone control.
energyCapacity: Maximum energy capacity.
energyTransferRate: Rate of energy transfer.
energyConsumption: Energy consumption per operation.
grabDistance: Reach distance for grabbing items.
cooldownBetweenActions: Time delay between consecutive actions.
preferredItemCountPerAction: Number of items preferred per action.
Explore more customization options and adjust parameters to suit your factory automation needs in Factory'I/O.
