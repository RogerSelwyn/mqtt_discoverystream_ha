---
title: Device Prefix
nav_order: 50
---

# unique_device_prefix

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