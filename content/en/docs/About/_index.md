---
title: About the Project
weight: 1
---

**MajorDoMo** is software that is installed on a server on the local network and provides interaction between equipment from different manufacturers, both manually (via control devices) and automatically according to predefined scenarios.

The overall architecture of the automated system is shown in the diagram below:

```plantuml
!theme plain
scale 4/5
node "MajorDoMo Server" as mjd #99FF99 {
  node "- Services (HTTP, MQTT, etc.)\n- User interface\n- Configuration environment\n- Software modules\n- Automation scenarios\n- Database\n- API"
}
node "Device 1\nDevice 2\nDevice 3\n..." as wifidevices
node "Device 4\nDevice 5\nDevice 6\n..." as zigbeedevices
component "Network hubs\n(Zigbee, KNZ, ZWave, etc.)" as zigbeehub
usecase "Local control:\n- Tablets\n- Phones" as controldevices
cloud "CONNECT\n(Internet service)" as connect
usecase "Remote control" as remotecontrol
node "Smart speakers:\n- Yandex Alice\n- Google Home\n- Amazon Alexa" as smartspeakers
:Users: as users

mjd<-->controldevices
mjd<-->wifidevices
mjd<-->zigbeehub
zigbeehub<-->zigbeedevices
users-->controldevices
mjd<..>connect
connect<-->smartspeakers
connect<-->remotecontrol
users-->remotecontrol
users-->smartspeakers
```

Although the MajorDoMo server is the central node, this does not mean that equipment cannot or should not interact with each other directly. Moreover, mission-critical equipment should be set up so as to minimize the number of intermediate nodes that could potentially become points of failure. This also applies to MajorDoMo, since the reliability of its operation depends on many server configuration parameters.

{{% alert title="Внимание" color=warning %}}
The MajorDoMo developers do not guarantee flawless operation of the platform and are not responsible for any potential damage caused by incorrect operation of the system. The system is installed at the user's own risk, and its use is not permitted where incorrect operation could pose a threat to human life or health.
{{% /alert %}}

{{% alert title="Лицензия" %}}
The MajorDoMo platform is open-source software distributed under the [**MIT**](https://en.wikipedia.org/wiki/MIT_License) license, which means **free use for personal or commercial purposes**.

This software may be used for commercial purposes provided that **the name of and a link to the MajorDoMo project are included**.

Individual open-source components integrated into the platform may be standalone projects with their own license agreements—their use for commercial purposes should be considered separately from the MajorDoMo license.{{% /alert %}}
