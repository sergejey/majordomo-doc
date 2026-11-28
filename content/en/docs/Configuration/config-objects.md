---
title: Object Model
weight: 10
---

### Theory

The object model is one of the core concepts behind the MajorDoMo platform. Understanding it will let you make the most of the system, although it is not required for basic setup and use of the platform (see [Simple Devices]({{<ref "/docs/Configuration/config-simple-devices">}})).

The object model shares some principles of OOP (object-oriented programming), but is not literally a complete implementation of it.

So, the main linking entity in MajorDoMo is a virtual **object**, which, for simplicity, can be thought of as a kind of digital twin of a device, item, or phenomenon in the real world.

For example, let's take a *temperature sensor in the bedroom*. Each object has **properties**, that is, certain characteristics inherent to the object. In our example, these could be the *current value* and the *measurement time*. In addition, objects can include certain actions that can be performed by (or on) them—these actions are called **methods**. For our example, a method could be the action *measure value*.

```plantuml
@startuml
Class "Object: Bedroom temperature sensor" {
 + Property "Current value" and its value
 + Property "Measurement time" and its value
 ..
 + Method "Measure value" and its implementation
}
@enduml
```

Objects with common properties and methods are grouped into **classes**. Thus, a set of properties and methods can be defined at the class level, and all objects belonging to that class will have those properties and store their values. This organization avoids duplicating property descriptions for individual objects—the objects themselves only need to store values.

```plantuml
@startuml
Class "Class: Temperature sensors" as tempSensors #LightGreen {
 + Description of property "Current value"
 + Description of property "Measurement time"
 ..
 + Method implementation: Measure value
}

Class "Object: Bedroom temperature sensor" as sensorBedroom {
 + Value of property "Current value"
 + Value of property "Measurement time"
 ..
 + Reference to method: Measure value
}
Class "Object: Kitchen temperature sensor" as sensorKitchen {
 + Value of property "Current value"
 + Value of property "Measurement time"
 ..
 + Reference to method: Measure value
}

tempSensors <|-- sensorBedroom
tempSensors <|-- sensorKitchen

@enduml
```

Object classes, in turn, can have their own hierarchy, which allows them to be grouped into higher-level classes. For example, let's add the *Humidity sensors* class to our tree and combine them with the temperature sensors into a common "parent" class, *Sensors*:

```plantuml
@startuml
scale 4/5

Class "Class: Sensors" as sensors #LightGreen {
 + Description of property "Current value"
 + Description of property "Measurement time"
 ..
 + Method implementation: Measure value
}

Class "Class: Humidity sensors" as humSensors #LightGreen {
 + Reference to property "Current value"
 + Reference to property "Measurement time"
 ..
 + Method implementation: Measure value
}


Class "Class: Temperature sensors" as tempSensors #LightGreen {
 + Reference to property "Current value"
 + Reference to property "Measurement time"
 ..
 + Method implementation: Measure value
}

Class "Object: Bedroom temperature sensor" as sensorBedroom {
 + Value of property "Current value"
 + Value of property "Measurement time"
 ..
 + Reference to method: Measure value
}
Class "Object: Kitchen temperature sensor" as sensorKitchen {
 + Value of property "Current value"
 + Value of property "Measurement time"
 ..
 + Reference to method: Measure value
}

Class "Object: Kitchen humidity sensor" as sensorHumKitchen {
 + Value of property "Current value"
 + Value of property "Measurement time"
 ..
 + Reference to method: Measure value
}

sensors <|-- tempSensors
sensors <|-- humSensors

humSensors <|-- sensorHumKitchen

tempSensors <|-- sensorBedroom
tempSensors <|-- sensorKitchen

@enduml
```

The diagram above shows the following features of the model:

- Common properties and methods are described at the highest level of generality (the class)
- Lower-level classes "inherit" the properties and methods of higher-level classes
- A high-level class method implementation can operate on properties of objects at any lower level
- Method implementations can differ at different levels

In our example, we can call the method *"Bedroom temperature sensor.Measure value"*, and the code described in the implementation of the *Temperature sensors* class method will be executed, which in turn may invoke code from the method at the *Sensors* class level.

### Practice

Below are examples of the main MajorDoMo Control Panel screens related to configuring classes and objects.

**Class/object tree**

![Class/object tree](../config-objects-1.png)

The **Control Panel &rarr; Objects &rarr; Objects** section shows the general tree of Classes and Objects added to the system. The links on the right side of the list let you edit the class description, class properties, class methods, objects of this class and its child classes, and "Extend" the class by adding a child class that inherits the parent's properties and methods.

**Class description**

![](../config-objects-2.png)

The class setup lets you specify the parent class for this class, the class name, and a description. The latter field is informational and can be used for a brief description of the class's purpose. There is also a feature for exporting class settings with and without objects—this can be used to move a class between systems.

**Class properties and their parameters**

![](../config-objects-3.png)

![](../config-objects-4.png)

Class property settings include:
- **Name** — the system name of the property. It is used to set and read the property value.
- **Description** — an informational field
- **Run method on change** — a class method that will be run automatically when this property's value is set
- **Store history (days)** — the maximum retention period for the property's value history (in days). With a value of **0** (the default), the property's value history is not stored.
- **Data type** — the type of data stored in the property (*General* format is suitable for both text and numeric values)
- **Key data** — a flag indicating that the property value will be displayed in object lists in the Objects section interface (does not affect how the property works).

**Class methods**

![](../config-objects-5.png)

This section lets you create class methods, which are mainly used to process data of objects belonging to this class and its child classes.

**Objects of the class**

![](../config-objects-6.png)

![](../config-objects-7.png)

Objects can have their location (room) specified—this is an informational attribute that does not affect how the object works.

![](../config-objects-8.png)

Objects have the properties of the class they belong to, as well as the "inherited" properties of parent classes. In addition, you can define unique properties at the object level.

Objects can also execute class methods, which in turn can be "overridden" for a specific object, while retaining the ability to run the class's "parent" method before or after executing the object's own implementation.
