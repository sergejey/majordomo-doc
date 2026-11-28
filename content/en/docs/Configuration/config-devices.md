---
title: Connecting Equipment
weight: 1
---

In this section of the documentation we describe the general concept of working with equipment in MajorDoMo.

The model is shown in the diagram below:

```plantuml
scale 4/5
!theme plain
participant "Physical\ndevice" as device
box "MajorDoMo" #LightBlue
participant "Module for working\nwith a specific\ntype of equipment" as module
participant "Virtual\nobject" as object #LightGreen
participant "Internal logic" as logic
participant "User\ninterface" as ui
end box
actor "User" as user

device<->module: Interaction with the device \n(communication protocol)
module<->object: Property change
module->object: Method activation
object<->logic: Property change
object<->logic: Method activation
object<->ui: Property change
object<->ui: Interface update
object<->ui: Method activation
ui<->user: Interaction\nwith the user
```

**Physical device** — a specific piece of equipment that performs the function built into it (a controlled switch, sensor, smart bulb, etc.)

**Equipment interaction module** — software code that is part of the MajorDoMo platform, which "knows" the protocol for communicating with the equipment and can exchange data and control commands in both directions between physical devices and the corresponding virtual object entities in the system. Such modules are usually not part of the system core and are installed separately via the [add-ons marketplace]({{<ref "/docs/Integration/integration-market">}}).

**Virtual object** — an internal entity that stores data and methods and acts as a link between real equipment and the rest of the system. This entity is discussed in more detail in the [Object Model]({{<ref "/docs/Configuration/config-objects">}}) section. In addition, to simplify configuration and the creation of typical objects, the system provides the concept of [Simple Devices]({{<ref "/docs/Configuration/config-simple-devices">}}).

**Internal logic** — various procedures for triggering actions and reacting to events (timers, scripts, etc.)

**User interface** — one of the interaction methods provided by the system (web interface, mobile app, voice assistant, etc.)

{{% alert%}}
To integrate equipment successfully, you need the following:
- A module that supports the equipment
- A virtual representation of the equipment in the system, linked through the module
- (optional) A configured user interface for interacting with the virtual object
- (optional) Configured logic for reacting to parameter changes or controlling the virtual object
{{% /alert %}}
