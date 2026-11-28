---
title: Operating Modes
weight: 42
---

Out of the box, the system offers the user several operating modes that can be used to implement common automation tasks. Using these modes is not required, but it can save time when setting up basic Smart Home scenarios. The reverse is also true—users (integrators) can extend the existing modes with their own, by analogy with those already built into the system.

Operating modes are objects of the **OperationalModes** class. Objects have the following properties:
- *active* — the activity status of the mode
- *title* — the name of the mode
- *updated* — the time the mode status was changed (as a Unix timestamp)
- *updatedTime* — the time the mode status was changed (in text form)

The following methods are also available for objects:
- *activate* — method for activating the mode
- *deactivate* — method for deactivating the mode
- *modeChanged* — method triggered when the mode's activity status changes

Below is a list of the "built-in" modes and a brief scenario for using each of them.

### NobodyHomeMode (nobody is home)

The mode is activated after a long period of inactivity in the house. The specific "inactivity" period is set in minutes in the **Behavior** section of [General Settings]({{<ref "/docs/Configuration/config-general#поведение">}})). If the value is **0**, this mode will not be activated automatically.

Activity means motion sensor triggers, as well as changes in the status of any controlled devices if the *"Change indicates activity in the room"* option is enabled in their settings.

By default, activating/deactivating this mode causes a corresponding change in the state of another mode (economy), but this link can be disabled if necessary.

### EconomMode (economy)

When this mode is activated, devices with the *"Turn off in economy mode"* option selected in their settings will be turned off; when it is deactivated, devices with the *"Turn on when exiting economy mode"* option will be turned on (see the image below).

Device settings that determine its behavior depending on the current mode:

![](../config-modes-devices.png)

### DarknessMode (dark time of day)

This mode determines whether the system is operating in daylight or darkness. The mode is activated automatically at sunset (ThisComputer.SunSetTime property) and deactivated at sunrise (ThisComputer.SunRiseTime property).

When this mode is activated, devices with the *"Turn on at sunset"* option selected in their settings will be turned on; when it is deactivated, devices with the *"Turn off at sunrise"* option will be turned off (see the image above).

If devices also have the *"Turn off in economy mode"* option selected, *turning on at sunset* will only trigger if the system is **not** in "nobody home" mode.

### NightMode (night time)

A mode with "manual" activation—the user is expected to activate it right before going to sleep. When this mode is activated, devices with the *"Turn off when entering night mode"* option selected in their settings will be turned off (see the image above). The mode is deactivated automatically (by default at 08:00) without any additional actions.

### GuestsMode (we have guests)

A mode indicating that there are guests in the house. This mode can be used to change the behavior of the house if the presence of guests affects the execution of certain scenarios or the availability of interface elements.

Implementation of the mode activation/deactivation methods is left to the user.

### SecurityArmedMode (armed)

A mode indicating that the house is in Armed mode.

Implementation of the mode activation/deactivation methods is left to the user.
