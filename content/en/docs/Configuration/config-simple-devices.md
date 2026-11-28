---
title: Simple Devices (SD)
weight: 20
---

## The concept

The Simple Devices (**SD**) concept emerged from work on simplifying system setup for end users. In addition, the [Object Model]({{<ref "/docs/Configuration/config-objects">}}), while maximally flexible to configure, does not include a common standard for setting up typical Smart Home equipment, which in turn is needed for further integration of devices with third-party interaction interfaces such as Yandex's Alice assistant or Apple's Siri.

Thus, the purpose of the Simple Devices module can be summarized as follows:

- A simplified mechanism for adding typical equipment to the system
- Configuration of the main parameters of typical equipment
- Setting up links between different equipment via interaction rules
- A user interface for controlling equipment
- Integration of added devices into third-party control services (voice assistants)

From a technical standpoint, **Simple Devices** are in many respects just a layer on top of the **Object Model**—each device type corresponds to an *object class*, and each device to an instance of the class (*object*).

## Supported device types

{{% alert%}}
The list of supported devices below includes those included in the platform's base "core", but the set of devices can be extended by installing additional modules from the [Add-ons Marketplace]({{<ref "/docs/Integration/integration-market">}}).
{{% /alert %}}

| Device type |
| --- |
| Relay / controlled switch |
| Robot vacuum cleaner |
| Media player |
| TV |
| Thermostat |
| Air conditioner |
| Dimmer (light source with adjustable brightness) |
| RGB (light source with adjustable color) |
| IP camera |
| Motion sensor |
| Opening sensor |
| Water leak sensor |
| Smoke sensor |
| "Openable" (gate/window/door actuator) |
| Meter (water, electricity, etc.) |
| Button (activator) |
| Generic sensor |
| Air temperature sensor |
| Air humidity sensor |
| Soil moisture sensor |
| CO2 level sensor |
| Radiation level sensor |
| Generic percentage-state sensor |
| Pressure sensor |
| Power level sensor |
| Voltage sensor |
| Current sensor |
| Illuminance sensor |

## Links between devices

| Link type | Source | Capabilities |
| --- | --- | --- |
| Event action: toggle | Motion sensor, Button, Opening sensor, IP camera | Turns the linked device on/off on an event |
| Event action: turn on for a period | Motion sensor, Button, Opening sensor, IP camera | Turns the linked device on for a specified time on an event |
| Event action: set color | Motion sensor, Button, Opening sensor, IP camera | Sets the color of the linked device on an event |
| Thermostat control | Thermostat | Turns the linked device on/off depending on the thermostat state |
| Action based on sensor value | Various sensors | Turns the linked device on/off depending on the sensor value (above/below a threshold) |
| Sensor data forwarding | Various sensors | Sets the temperature value of the linked device (thermostat/air conditioner) from an external sensor |

## Configuration example

### Device list

![](../config-devices-list.png)

### General information

![](../config-devices-general-info.png)

### Device settings

![](../config-devices-settings.png)

### Linked devices

Adding a link:

![](../config-devices-linked.png)

Link details:

![](../config-devices-linked-details.png)

### Schedule

![](../config-devices-schedule.png)

### Actions

![](../config-devices-action.png)

### Interface

![](../config-devices-ui.png)

The preinstalled device control interface is available at:

```
http://IP_address_of_server/apps/devices.html
```

![](../config-devices-ui-page.png)

An example of placing devices on a [scene]({{<ref "/docs/Configuration/UI/config-scenes">}}):

![](../config-devices-ui-scene.png)
