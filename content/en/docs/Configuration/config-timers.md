---
title: Timers/Schedule
weight: 41
---

The need to perform actions on a schedule or with a time delay is one of the basic functions of any automation system. Below are several ways to implement this functionality.

### Simple Devices (SD) schedule

A feature that lets you set the operating mode of individual devices according to a specified schedule. See [Simple Devices]({{<ref "/docs/Configuration/config-simple-devices#расписание">}}) for details.

![](../config-devices-schedule.png)

### Running scripts on a schedule

In the script settings you can specify the time and days of the week when the given script should be started automatically. See [Scripts]({{<ref "/docs/Configuration/config-scripts#запуск-по-времени">}}) for details.

![](../config-scripts-timer.png)

### Running scripts bound to a time property

If a script is bound to the current time property, it will be executed automatically whenever that property is updated—that is, every minute. See [Scripts]({{<ref "/docs/Configuration/config-scripts#запуск-при-изменении-свойства">}}) for details.

![](../config-scripts-autolink2.png)

### Using Timer class objects

The Objects section contains a special class, Timer; for each of its objects, the onNewMinute (every minute) and onNewHour (every hour) methods are executed automatically.

![](../config-timers-clockchime.png)

Inside the corresponding method you can add your own code, which will run alongside the other method code.

For example, inserting the code below will say "Good morning!" and run the myScript script at 8 a.m. on weekdays:

```php
if (isWeekDay() && timeIs('08:00')) {
  say('Good morning!');
  runScript('myScript');
}
```

In addition to adding code to the methods of an existing ClockChime object, you can create your own additional objects of the Timer class—the onNewMinute/onNewHour methods of these objects will also run automatically.

### Setting timers in code

Internal timers are used to schedule actions without interrupting the execution of the current code. To create a delayed command, use the following function:

```php
setTimeout('timer_name', 'actions', delay_sec);
// example (create timer1, which will run the myScript script in 5 minutes):
setTimeout('timer1', 'runScript("myScript");', 5*60);
```

When a timer is created again with the name of an already existing timer, execution of the first timer will be cancelled. In addition, a timer's action can be cancelled with the following function:

```php
clearTimeout('timer_name');
// example (cancel timer1):
clearTimeout('timer1');
```

### Restricting access to elements by time

Time can also be used as a restriction for access to various parts of the system interface. See [Access Control]({{<ref "/docs/Configuration/config-access">}}) for details.

![](../config-timers-access.png)
