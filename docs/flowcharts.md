---
title: Flowcharts
nav_order: 90
---

# Flowchart

## Startup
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

## Running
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

## Shutdown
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
## Discovery and State Publication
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