---
title: Scripts
weight: 40
---

Location: **Control Panel &rarr; Objects &rarr; Scripts**

A script is a program that executes a specified sequence of actions. In the **Scripts** section you can create any number of such programs and, for better organization, assign them to specific *categories*.

The required properties of any script are **Name** and **Code**.

**Description** is not required, but you can use it to describe the essence of the script in a few sentences.

![](../config-scripts-edit.png)

## Ways to program a script

There are several ways to write scripts; they are selected with the "Use for programming" option. Note that the programming approaches described below can be used not only in scripts, but also in other parts of the system that allow you to define code (for example, object methods).

### Code

The "classic" way to program is to write a program using a programming language. The main programming language used in the project is **[PHP](https://www.php.net/manual/ru/intro-whatis.php)** (most of the project's code is written in it). So you can use the built-in code editor to write a full-fledged program, using all the functions and operators available in PHP, as well as an additional set of functions provided by MajorDoMo (see [Built-in PHP Functions]({{<ref "/docs/Integration/integration-functions">}})).

An example of script PHP code:

```php
$weather = "Forecast for today: ".str_replace('&deg;',' ',getGlobal('weatherToday'));
$weather .= ". Tomorrow: ".str_replace('&deg;',' ',getGlobal('weatherTomorrow'));
$weather .= ". Currently outside: ".getGlobal('TempOutside').'.';
$weather = str_replace('&deg;','',$weather);
say($weather,2);
```

In addition to PHP, code can also be written in **Python**, which is also supported by the system (see [Python Support]({{<ref "/docs/Integration/integration-python">}})).

### Blockly

When the **Blockly** option is selected, you get access to a visual programming environment where the program is created by dragging blocks, as in a children's Lego constructor. The left side of the interface contains categories; clicking one shows a list of blocks, any of which can be added to the program by dragging it into the main workspace.

An example Blockly program:

![](../config-scripts-blockly.png)

It is important to note that a Blockly program ultimately becomes the same PHP code—switching to the *Code* programming option will keep the Blockly program but display it as code.

An example of the program above represented as code:

```php
function length($value) {
  if (is_string($value)) {
    return strlen($value);
  } else {
    return count($value);
  }
}

if (length('123') > 2) {
  say('Hello', 2);
  callMethod("Dimmer11.turnOn");
}
```

### Devices

A less flexible but the simplest way to define a sequence of actions on Simple Devices during script execution: you can only add a device and specify what action should be performed with it.

Example:

![](../config-scripts-devices.png)

## Ways to call a script

Scripts are written so that the program they contain runs automatically; for that, the script must be called. There are several ways to call a script, listed below (assume our script is named *MyScript*).

### Calling from code

A script can be called via the special *runScript* function as part of another script. You can not only call the script, but also pass parameters for its execution.

```php
runScript('MyScript'); // simple call
runScript('MyScript',array('param1'=>123, 'param2'=>'Test')); // call with parameters
```

The passed parameters are available inside the MyScript code as the $params array, so they can be used like this:

```php
if ($params['param1']===123) { // condition check
  say("Parameter value: ".$params['param2']); // part of the code
}
```

### Calling by time

Another way is to set a schedule in the script's own settings. In this case, the script will run on its own according to the schedule.

An example schedule:

![](../config-scripts-timer.png)

### Calling when a property changes

A script can be run automatically when a property associated with it changes. If the script's source code starts with a check of a specific property, the system offers to automatically link the script to that property.

In this example, the script starts by checking the current time:

![](../config-scripts-autolink1.png)

The system automatically linked the script to the ClockChime.time property; if automatic startup is selected, the script will be executed every time the specified property changes:

![](../config-scripts-autolink2.png)

### Calling as a "method"

In many sections of the system you can "bind" a specific event to a script or object method. Where only an object method can be bound, you can use the "virtual" object AllScripts, whose methods include all created scripts.

### Calling by link

Any script can also be executed by simply opening a link of the form:

```
http://IP_address_of_server/objects/?script=devicesTest
```

Parameters can also be passed the same way as through a code call:

```
http://IP_address_of_server/objects/?script=devicesTest&param1=123&param2=Test
```

This method can be used to trigger certain actions by opening a link from another device.
