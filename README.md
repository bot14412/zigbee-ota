# Zigbee OTA

A collection of Zigbee OTA files for Nacara devices, see `index.json` for an overview of all available firmware files.

## Usage

Add the index to the Zigbee2MQTT `configuration.yaml`, then restart it:

```yaml
ota:
  zigbee_ota_override_index_location: https://raw.githubusercontent.com/bot14412/zigbee-ota/main/index.json
```

Its entries take precedence over the default Zigbee2MQTT index.

## Adding new and updating existing OTA files

1. Build the release image. The firmware build writes the `.zigbee` file and its index entry (`.json`) side by side.
2. Replace the device's previous image in `images/` with the new `.zigbee` file.
3. Replace the device's entry in `index.json` with the content of the `.json` file.
4. Commit and push.

A device only accepts an image with a higher version than its own.