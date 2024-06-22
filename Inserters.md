# Inserters

Inserters in Factory'I/O are essential components for automating item transport within your factory setups. This page covers their general uses, specifications, and customization options through JSON parameters.

## General Uses

Inserters are primarily used to:
- Automatically transfer items between machines and containers.
- Facilitate assembly and production lines by streamlining item movement.
- Respond to redstone signals for conditional item transfer operations.

## Specifications

Inserters in Factory'I/O come with the following specifications:
- **Grab Distance**: Determines how far the inserter can reach to pick up and drop off items.
- **Energy Usage**: Some inserters require energy to operate, with configurable energy consumption rates.
- **Redstone Control**: Can be configured to respond to redstone signals, enabling conditional item transfers.
- **Speed and Efficiency**: Parameters dictate the speed of item transfer and any efficiency modifiers.

### Example Inserter Types
![Inserter Example](path/to/inserter/example/image.png)
- **Basic Inserter**: Simple inserter with standard grab distance and energy consumption.
- **High-Speed Inserter**: Faster transfer rate with higher energy consumption.
- **Redstone-Controlled Inserter**: Operates based on redstone signals, with adjustable parameters.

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
