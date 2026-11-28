---
title: Control menu
weight: 40
---

The control menu is one of the ways to organize the user interface for working with the system. Historically, it was the first user interface of the MajorDoMo system, and it remains one of the options available today.

By default, the menu is located in the left section of the [start screen](../config-index/), but it can also be opened directly at:

```
http://IP_address_of_server/menu.html
```

An individual item (or branch) is also available via a direct link of the form:

```
http://IP_address_of_server/menu.html?parent={ID}
```

{ID} is the item identifier

An example of what the menu looks like:
![](../ui-menu-user.png)

The menu is configured in the **Control Panel &rarr; Objects &rarr; Control menu** section.

![](../ui-menu-admin.png)

Structurally, the menu is a tree of items of various types. Details of each item type are given below.

## Main menu item parameters

![](../ui-menu-element.png)

Which parameters are available depends on the type of item being used.

- **ID** -- ???
- **Parent menu item** -- ???
- **Name** -- ???
- **Priority** -- ???
- **Type** -- ???
- **Icon** -- ???
- **Refresh period** -- determines how often the interface contacts the server to update its own state. This matters when the WebSocket protocol is unavailable; otherwise the item updates in real time, regardless of the value set.
- **Use item** -- lets you reuse an item created earlier, along with all its settings, in place of this one
- **Read only** -- when this option is enabled, the item displays the value of the linked property but does not change it. The associated method and script will still be called (if defined).
- **Auto-repeat** -- lets you automatically duplicate a menu item using all available objects of the class to which the linked object of this menu item belongs.
- **Linked object** -- ???
- **Property** -- ???
- **Method** -- ???
- **Script** -- ???
- **Code** -- ???
- **Rotation delay** -- determines the period of time for which this item will be visible before being replaced by another item that also has this field set. Rotating items must be at the same level and follow one another. Item rotation lets you automatically change the displayed data without expanding the physical area occupied by the items.
- **Load child items into a dropdown area** -- ???
- **Access control** -- ???

## Menu item types

### Label

![](../ui-menu-element-label.png)

### Object

![](../ui-menu-element-object.png)

### Link (+new window)

![](../ui-menu-element-link.png)

### New window

### Javascript command

![](../ui-menu-element-js-command.png)

### Button

![](../ui-menu-element-button.png)

### Switch

![](../ui-menu-element-switch.png)

### Select field (select)

![](../ui-menu-element-select.png)

### Select field (radio)

![](../ui-menu-element-radio.png)

### Slider

![](../ui-menu-element-slider.png)

### Plus-minus

![](../ui-menu-element-plusminus.png)

### Time picker

![](../ui-menu-element-time.png)

### Date

![](../ui-menu-element-date.png)

### Text field

![](../ui-menu-element-input.png)

### Color picker

![](../ui-menu-element-color.png)

### HTML block

![](../ui-menu-element-html.png)
