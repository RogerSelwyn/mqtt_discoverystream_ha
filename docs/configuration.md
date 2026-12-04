---
title: Configuration
nav_order: 10
---

# Configuration

## Options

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
| unique_device_prefix | none    | no       | Prefix applied to the device_id of the created entity - [Details](device_prefix.md)|
| republish_time       | 5 mins  | no       | Sets the time between iterations of republishing discovery/state for all entities. |
| stale_after          | none    | no       | Marks entities unavailable after the configured reporting timeout.                 |
| availability_mode    | latest  | no       | Sets availability handling to `latest`, `all`, or `any`.                           |
| include / exclude    | none    | no       | Configure which integrations should be included / excluded from publishing.        |
| local_status         | none    | no       | See below                                                                          |
| remote_status        | none    | no       | See below                                                                          |


### local_status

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


### remote_status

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

## Topic Handling

* Discovery messages will be published to the `discovery_topic` when `publish_discovery` is enabled. 
* State messages will be sent to the `base_topic`.
* Commands from entities at the slave site will be subscribed to on the `command_topic`.
* Birth messages from the slave site will be subscribed to on the `remote_status/topic`, which must end in `/status`. `/status` will be added to the topic if missing. 
