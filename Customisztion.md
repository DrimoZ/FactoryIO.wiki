# Customization

Factory'I/O offers extensive customization options through TOML and JSON configuration files. This allows you to control the creation and settings of default inserters and conveyors, as well as create entirely new ones tailored to your needs.

## TOML Configuration

### Enabling/Disabling Default Inserters and Conveyors

By editing the `factory_io-common.toml` file located in `config/factory_io`, you can enable or disable the creation of default inserters and conveyors.

#### Example `common-configs.toml`

```toml
[common]
enable_default_inserters = true
enable_default_conveyors = true
