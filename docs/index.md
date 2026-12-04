---
title: Home
nav_order: 1
---

# MQTT DiscoveryStream (alternate) integration for Home Assistant

This is an "extension" of the builtin [`mqtt_statestream`](https://www.home-assistant.io/integrations/mqtt_statestream/) integration and builds on the version by [koying](https://github.com/koying/mqtt_discoverystream_ha).

The integration publishes [MQTT Discovery](https://www.home-assistant.io/docs/mqtt/discovery) information for the supported entities, publishes any state changes and handles returned commands from the slave home assistant instance.

## Supported entities
Provides discovery & command support for:

| **Entity Type** | **Entity Created** | **Commands Supported**    | **Notes** |
|:----------------|:-------------------|:--------------------------|:----------|
| Alarm Control Panel | alarm_control_panel | Arm (all), Disarm, Trigger |     |
| Binary Sensor   | binary_sensor      |                           |           |
| Button          | button             | Press                     |           |
| Camera          |                    |                           | Unsuppported |
| Climate         | climate            | Set Humidity, Set HVAC Mode, Set Preset Mode, Set Temperature, Set Swing, Set Fan, Turn On, Turn Off |  |
| Cover           | cover              | Open, Close, Stop, Set Position, Set Tilt Position |  |
| Date            | date               | Set Value                 |           |
| DateTime        | datetime           | Set Value                 |           |
| Device Tracker  | device_tracker     |                           |           |
| Device Trigger  |                    |                           | Unsuppported |
| Event           | event              |                           |           |
| Fan             | fan                | Turn On, Turn Off, Set Percentage, Set Preset Mode, Set Oscillating, Set Direction |  |
| Humidifier      | humidifier         | Set Humidity, Set Mode, Turn On, Turn Off |  |
| Image           | image              |                           | References master HA image |
| Infrared        | infrared           |                           | Receiver only |
| Input Boolean   | switch             | Turn On, Turn Off         |           |
| Input Button    | button             | Press                     |           |
| Input DateTime  | datetime/date/time | Set DateTime/Date/Time    | Entity created is based on configuration of `has_date` and `has_time` |
| Input Number    | number             | Set Value                 |           |
| Input Select    | select             | Select Option             |           |
| Input Text      | text               | Set Value                 |           |
| Lawn Mower      | lawn_mower         | Dock, Pause, Start Mowing, Stop |           |
| Light           | light              | Turn On, Turn Off         |           |
| Lock            | lock               | Lock, Unlock, Open        |           |
| Number          | number             | Set Value                 |           |
| Scene           | scene              | Apply                     |           |
| Sensor          | sensor             |                           |           |
| Select          | select             | Select Option             |           |
| Siren           | siren              | Turn On, Turn Off         |           |
| Switch          | switch             | Turn On, Turn Off         |           |
| Tag             | Sensor             |                           |           |
| Text            | text               | Set Value                 |           |
| Time            | time               | Set Value                 |           |
| Update          | update             | Install                   | Not able to install specific version or trigger backup |
| Vacuum          | vacuum             | Start, Stop, Pause, Return To Base, Locate, Clean Spot, Set Fan Speed, Send Custom Command |  |
| Valve           | valve              | Open, Close, Stop, Set Position |  |
| Water Heater    | water_heater       | Set Mode, Set Temperature, Turn On, Turn Off | Does not support `Set Away Mode` |

## Pre-requisites

1. MQTT configured

# Installation
[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=RogerSelwyn&repository=mqtt_discoverystream_ha&category=integration)

You can either use Marketplace or install the component manually:
- **Marketplace** 
  - Add this repostory as a custom repository
  - If needed search for and install MQTT DiscoveryStream Alt

- **Manual** - Put the files from `/custom_components/mqtt_discoverystream_alt/` in your folder `<config directory>/custom_components/mqtt_discoverystream_alt`

## Example Configuration
The integration is configured via YAML only.

Example:

```yaml
mqtt_discoverystream_alt:
  - base_topic: test_HA
    publish_attributes: false
    publish_timestamps: true
    publish_discovery: true
    include:
      entities:
        - sensor.owm_hourly_humidity
        - sensor.jellyfin_cloud
        - light.wled_esp
    exclude:
      entities:
        - sensor.plug_xiaomi_1_electrical_measurement
  - base_topic: test_HA_2
    ...

```


## Removing the integration

Remove the configuration settings from your config YAML. Remember to remove via Marketplace as well.


## Credits

- This custom component is based upon the `mqtt_statestream` one from HA Core.
- Extends the capabilties of the `mqtt_discoverystream` custom integration by `koying`.