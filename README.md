[![Validate with hassfest](https://github.com/RogerSelwyn/mqtt_discoverystream_ha/actions/workflows/hassfest.yaml/badge.svg)](https://github.com/RogerSelwyn/mqtt_discoverystream_ha/actions/workflows/hassfest.yaml) [![HACS Validate](https://github.com/RogerSelwyn/mqtt_discoverystream_ha/actions/workflows/hacs.yaml/badge.svg)](https://github.com/RogerSelwyn/mqtt_discoverystream_ha/actions/workflows/hacs.yaml) [![CodeFactor](https://www.codefactor.io/repository/github/rogerselwyn/mqtt_discoverystream_ha/badge)](https://www.codefactor.io/repository/github/rogerselwyn/mqtt_discoverystream_ha) [![Downloads for latest release](https://img.shields.io/github/downloads/RogerSelwyn/mqtt_discoverystream_ha/latest/total.svg)](https://github.com/RogerSelwyn/mqtt_discoverystream_ha/releases/latest) ![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/RogerSelwyn/mqtt_discoverystream_ha/total?label=downloads%40all)


![GitHub release](https://img.shields.io/github/v/release/RogerSelwyn/mqtt_discoverystream_ha) [![maintained](https://img.shields.io/maintenance/yes/2026.svg)](#) [![maintainer](https://img.shields.io/badge/maintainer-%20%40RogerSelwyn-blue.svg)](https://github.com/RogerSelwyn) [![hacs_badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://github.com/hacs/integration) 

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=RogerSelwyn&repository=mqtt_discoverystream_ha&category=integration)

# MQTT DiscoveryStream integration for Home Assistant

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

## [Buy Me A Beer 🍻](https://buymeacoffee.com/rogtp)
I work on this integration because I like things to work well for myself and others. Whilst I have now made significant changes to the integration, it would not be as it stands today without the initial creation by @koying. Please don't feel you are obligated to donate, but of course it is appreciated.

<a href="https://www.buymeacoffee.com/rogtp" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" height="41" width="174"></a> 
<a href="https://www.paypal.com/donate/?hosted_button_id=F7TGHNGH7A526">
  <img src="https://github.com/RogerSelwyn/actions/blob/e82dab9e5643bbb82e182215a748a3024e3e7eac/images/paypal-donate-button.png" alt="Donate with PayPal" height="40"/>
</a>

## Pre-requisites

1. MQTT configured

## Installation

### HACS

1. Launch HACS
1. Navigate to the Integrations section
1. Search for "MQTT DiscoveryStream Alt"
1. Select "Install this repository"
1. Restart Home Assistant

### Home Assistant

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

## Configuration

### Options

This integration can only be configured via YAML.
The base options are the same as the mqtt_statestream one. 

| key                  | default | required | description                                                                        |
| -------------------- | ------- | -------- | ---------------------------------------------------------------------------------- |
| base_topic           | none    | yes      | Base topic used to generate the actual topic used to publish.                      |
| discovery_topic      | --->    | no       | Topic where the configuration topics will be created. Defaults to base_topic       |
| command_topic        | --->    | no       | Topic where any command responses will be created. Defaults to base_topic          |
| publish_attributes   | false   | no       | Publish attributes of the entity as well as the state.                             |
| publish_timestamps   | false   | no       | Publish the last_changed and last_updated timestamps for the entity.               |
| publish_discovery    | false   | no       | Publish the discovery topic ("config").                                            |
| publish_retain       | None    | deprecated | When set to true publishes messages with retain bit turned on.                   |
| retain_discovery     | false   | no       | When set to true publishes discovery messages with retain bit turned               |
| retain_state         | false   | no       | When set to true publishes state messages with retain bit turned                   |
| unique_prefix        | mqtt    | no       | Prefix applied to the unique id of the created entity                              |
| unique_entity_prefix | none    | no       | Prefix applied to the entity_id of the created entity                              |
| unique_device_prefix | none    | no       | Prefix applied to the device_id of the created entity                              |
| republish_time       | 5 mins  | no       | Sets the time between iterations of republishing discovery/state for all entities. |
| stale_after          | none    | no       | Marks entities unavailable after the configured reporting timeout.                 |
| availability_mode    | latest  | no       | Sets availability handling to `latest`, `all`, or `any`.                           |
| include / exclude    | none    | no       | Configure which integrations should be included / excluded from publishing.        |
| local_status         | none    | no       | See below                                                                          |
| remote_status        | none    | no       | See below                                                                          |


#### local_status

In order for the remote HA instance to be informed when the local HA instance goes offline (and therefore its entities are unavailable), the local HA status needs to be available at the remote broker. By default, at the local end it is located at `homeassistant/status`, which users will likely rewrite to a different location on the remote broker.

| key                | default | required | description                                                                        |
| ------------------ | ------- | -------- | ---------------------------------------------------------------------------------- |
| topic              | none    | no       | Topic at the slave for master's HA status. Defaults to base_topic + `/status`.     |
| online_status      | online  | no       | As configured in MQTT integration for master's HA online status.                   |
| offline_status     | offline | no       | As configured in MQTT integration for master's HA offline status.                  |

```yaml
  local_status:
    topic: master/status
    online_status: online
    offline_status: offline
```


#### remote_status

In order for the master HA instance to be informed when the remote HA instance has come online (and therefore that it should resend discovery information), the remote HA status needs to be available at the local broker. By default, at the remote end it is located at `homeassistant/status`, which users will likely rewrite to a different location on the local broker.

| key                | default | required | description                                                                        |
| ------------------ | ------- | -------- | ---------------------------------------------------------------------------------- |
| topic              | none    | no       | Topic at the master for slave's HA status. Defaults to base_topic + `/status`.     |
| online_status      | online  | no       | As configured in MQTT integration for slave's HA online status.                    |

```yaml
  remote_status:
    topic: master/status
    online_status: online
```

#### unique_device_prefix

When sharing entities between independent Home Assistant instances, devices may have identical identifiers or connections. This can cause unrelated devices to be grouped together on the receiving Home Assistant instance.

The optional `unique_device_prefix` parameter prevents this by generating a source-specific device identifier using the internal Home Assistant device registry ID.

When configured:

- Original device identifiers and connections are replaced by a single source-specific device identifier.
- Multiple entities belonging to the same source device remain grouped together.
- Different source devices retain separate device identities.
- Entity IDs, entity unique IDs, MQTT topics and other device metadata remain unchanged by this option.

Each independent source Home Assistant instance should use a distinct and persistent prefix.

Example:

```yaml
mqtt_discoverystream_alt:
  - base_topic: shared/ha_a/state
    discovery_topic: shared/ha_a/discovery
    command_topic: shared/ha_a/command
    publish_discovery: true
    unique_prefix: ha_a
    unique_entity_prefix: ha_a
    unique_device_prefix: ha_a
    include:
      entities:
        - light.living_room
        - sensor.living_room_temperature
        - sensor.living_room_humidity
```

On another independent Home Assistant instance, use a different prefix, for example `ha_b`.

If `unique_device_prefix` is omitted or empty, the original device identifiers and connections are published, preserving the existing behaviour.

**Migration considerations:**

Enabling this option on an existing installation changes the exported device identifiers. Home Assistant may automatically reassociate existing MQTT entities with the newly identified devices.

Device-based automations, area assignments and custom device names may need to be reviewed after enabling this option.

Changing the prefix or deleting and recreating the source device registry entry will change the exported device identity.

This option does not prevent MQTT discovery topic collisions.

## Services

A service called `publish_discovery_state` is provided when `publish_discovery` is enabled in the configuration. The service triggers a re-publication of the discovery and current state information for each entity that matches the inclusion/exclusion filter. There are no attributes/parameters for the service.

## Topic Handling

* Discovery messages will be published to the `discovery_topic` when `publish_discovery` is enabled. 
* State messages will be sent to the `base_topic`.
* Commands from entities at the slave site will be subscribed to on the `command_topic`.
* Birth messages from the slave site will be subscribed to on the `remote_status/topic`, which must end in `/status`. `/status` will be added to the topic if missing. 

## Discovery of entities and Publication of states

Discovery and state messages will be published under 4 situations:
1. Completion of Home Assistant startup
1. Connection of slave broker and receipt of `online` message at the `remote_status/topic`
1. Initiation of `publish_discovery_state` service
1. First change of state of an entity, where none of the first 3 items has occurred 

## Flowchart

### Startup
```mermaid
sequenceDiagram
participant H as Home Assistant Master
participant I as Integration
participant M as Core/<br/>Master Broker
participant S as Core/<br/>Slave Broker
participant R as Home Assistant Slave
H->>M: Home Assistant Started<br/>(homeassistant/status)
M->>S: Bridge HA Online<br/>(local_topic)
I->>H: Listen for event `homeassistant_started`
H->>I: Event `homeassistant_started`
note right of I: Perform Discovery and State Publication
I->>H: Listen for event `homeassistant_stop`

opt
  H->>I: Entity changed state
  I->>M: Publish discovery<br/>(discovery_topic)
  M->>S: Bridge discovery<br/>(homeassistant)
  S->>R: Create entity
  S->>M: Subscribe to state changes (base_topic)
  I->>M: Subscribe to commands (command_topic)
note right of I: Wait 1.5 seconds
  I->>M: Publish state<br/>(base_topic)
  M->>S: Bridge state<br/>(base_topic)
  S->>R: Set state
end
```

### Running
```mermaid
sequenceDiagram
participant H as Home Assistant Master
participant I as Integration
participant M as Core/<br/>Master Broker
participant S as Core/<br/>Slave Broker
participant R as Home Assistant Slave
opt
  H->>+I: Entity changed state
  I->>M: Publish state<br/>(base_topic)
  M->>S: Bridge state<br/>(base_topic)
  S->>R: Set state
end

opt
  R->>S: Home Assistant Started<br/>(homeassistant/status)
  S->>M: Bridge HA Online<br/>(remote_topic)
  M->>I: Remote HA Online
note right of I: Perform Discovery and State Publication
end
opt
  R->>S: Command initiated
  S->>S: Publish command<br/>(command_topic)
  S->>M: Bridge command<br/>(command_topic)
  M->>H: Perform command on entity
  H->>I: Entity changed state
  I->>M: Publish state<br/>(base_topic)
  M->>S: Bridge state<br/>(base_topic)
  S->>R: Set state
end
opt
  H->>+I: Service request
note right of I: Perform Discovery and State Publication
  I->>-H: End
end
```

### Shutdown
```mermaid
sequenceDiagram
participant H as Home Assistant Master
participant I as Integration
participant M as Core/<br/>Master Broker
participant S as Core/<br/>Slave Broker
participant R as Home Assistant Slave
H->>I: Event `homeassistant_stop`
loop
  I->>M: Publish availability offline<br/>(base_topic)
  M->>S: Bridge availability offline<br/>(base_topic)
  S->>R: Mark entity unavailable
end
H->>M: Home Assistant Stopped<br/>(homeassistant/status)
M->>S: Bridge HA Offline<br/>(local_topic)
```
### Discovery and State Publication
```mermaid
sequenceDiagram
participant H as Home Assistant Master
participant I as Integration
participant M as Core/<br/>Master Broker
participant S as Core/<br/>Slave Broker
participant R as Home Assistant Slave
loop 
  I->>M: Publish discovery<br/>(discovery_topic)
  M->>S: Bridge discovery<br/>(discovery_topic)
  S->>R: Create entity
  S->>M: Subscribe to state changes (base_topic)
  I->>M: Subscribe to commands (command_topic)
end
note right of I: Wait 1.5 seconds
loop 
  I->>M: Publish state<br/>(base_topic)
  M->>S: Bridge state<br/>(base_topic)
  S->>R: Set state
end
```

## Credits

- This custom component is based upon the `mqtt_statestream` one from HA Core.
- Extends the capabilties of the `mqtt_discoverystream` custom integration by `koying`.
