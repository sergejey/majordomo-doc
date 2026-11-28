---
title: Scenes
weight: 30
---

A scene is an area for placing user interface elements. Elements can be of different types and serve both to inform about the state of the system and to control various equipment and operating modes. A system can contain many scenes. All scenes together are available at:
```
http://IP_address_of_server/popup/scenes.html
```
In this case, you can switch between scenes using the corresponding switch at the bottom of the screen.
In addition, each scene can be opened individually via a link of the form:
```
http://IP_address_of_server/popup/scenes/{ID}.html
```
(instead of {ID}, specify the numeric identifier of the scene)

## General settings

Scene details include:

- **Name** -- the name of the scene
- **Priority** -- the priority of the scene in the general list (the higher the value, the earlier the scene is shown)
- **Do not include in the list of switchable scenes** flag -- when used, the scene will be excluded from the general list of switchable scenes and can only be shown via a direct link.
- **Automatically resize scene** mode -- when enabled, the scene's scale will be automatically adjusted to the device screen
  - By width and height -- taking width and height into account (so the scene is displayed in full)
  - By width -- taking only width into account (vertical scrolling is possible)
  - By height -- taking only height into account (horizontal scrolling is possible)
- **Background image** -- ???
- **Wallpaper** -- ???
  - fixed -- ???
  - no repeat -- ???
- **Background for devices (Theme)** -- light/dark theme for displaying devices
- **Access control** -- access to the scene (see the [Access control](../../config-access) section)

![](../ui-scene-details.png)

The following functions are also available for a scene:

- **Create a copy (clone)** -- creating a new scene with a copy of all elements of the current one;
- **Export** -- exporting the scene and its elements to a file;
- **Preview** -- opening this scene in preview mode separately from the other scenes;

## Elements

A scene consists of elements of different types. Each element type has certain characteristics and some specifics of use.

![](../ui-scene-elements.png)

On the screen with the general list of scene elements, they can be selected individually and exported to a file -- the export function is invoked by the button at the bottom of the list. The reverse function is also available -- importing elements from a file. An export file can be used to copy several elements from one scene to another, as well as to transfer element settings between systems of different users.

**Main characteristics of elements** (availability of some characteristics depends on the element type):

- Name
- Priority
- Scene
- Type
- Linked object / method / property
- Use element
- Style  
- Appearance animation
- Positioning
  - Absolute
  - One after another
- Position relative to    
- Left margin
- Top margin
- Place in a container
- Auto-repeat
- Access control -- see the [Access control]({{<ref "/docs/Configuration/config-access">}}) section
- States (see below)

**Element states**

- Name
- Code
- Execute on click
  - Do nothing
  - Run a script
  - Run object.method
  - Code
  - Show menu on click
  - Show home page on click
  - Show another scene
  - Open a link on click
- Display condition
  - n/a (always show)  
  - Simple
  - Advanced
  - Switch to scene on activation
- Priority  

The **main scene element types** are listed below.

### Device

Adding a Simple Device to a scene. Adding this type of element is similar to using the Devices tab (see the description below), but additionally lets you configure positioning and the appearance effect on the scene.

![](../ui-scene-element-device.png)

### Switch

An element with an icon, a name, and a display of the object's state depending on the value of the linked property. This element also calls the turnOn/turnOff methods when clicked.

![](../ui-scene-element-switch.png)

### Informer

An element designed for displaying values. You can configure states that are triggered when values go beyond the set minimum and/or maximum thresholds.

![](../ui-scene-element-informer.png)

### Notification

Displaying a message on a scene when the given conditions occur.

![](../ui-scene-element-notify.png)

### Image

An element for displaying an image.

![](../ui-scene-element-image.png)

### HTML

One of the most flexible elements -- it allows you to use arbitrary HTML code for states. Additionally, you can enable CSS and JavaScript code that will be shared across all states of the element.

![](../ui-scene-element-html.png)

### Container

A container is a special element that lets you group other elements and configure the behavior of that group. This element is handy for setting a common display condition for a group, as well as for positioning elements inside the container independently of the container's position on the scene.

![](../ui-scene-element-container.png)

Editing the element:

![](../ui-scene-element-container-edit.png)

### Slider

A slider is an element that lets you sequentially display blocks that replace one another, defined through States.

The *Appearance animation* setting controls the slider's animation type (Right-to-left, Bottom-to-top, Blinking).

The *Additional Javascript code* block lets you set slider options ([full list of options](http://ganlanyuan.github.io/tiny-slider/#options\))

![](../ui-scene-element-slider-edit.png)

### Mode indicator

An element for displaying the state of an object, for example one of the system's operating modes. After adding it and specifying the linked object, two states (on/off) will be created automatically, display dependencies will be bound to the active property, and the methods to be executed when a state is clicked (activate/deactivate) will be set.

By changing the style, you can specify the icon corresponding to the given mode.

![](../ui-scene-element-mode.png)

Editing the element:

![](../ui-scene-element-mode-edit.png)

### Button

A simple control element that lets you bind a method call to a button press.

![](../ui-scene-element-button.png)

Editing the element:

![](../ui-scene-element-button-edit.png)

### Nav. link (new window/redirect)

Two similar elements used for navigation.

When using the *Navigation link (new window)* element, clicking it on a scene opens an additional window in which the specified link is opened.

If you use the *Navigation link (redirect)* element, clicking will navigate to the link.

![](../ui-scene-element-link.png)

Editing the element:

![](../ui-scene-element-link-edit.png)

### Menu control

An element for inserting the control menu into a scene.

![](../ui-scene-element-menu.png)

Editing the element:

![](../ui-scene-element-menu-edit.png)

### Object

An element used to insert an Object. The object is displayed using its [Display template]({{<ref "/docs/Integration/integration-object-templates">}}).

Since the display of Simple devices uses the same template mechanism, inserting an object linked to a device will be similar to adding a Device element.

Editing the element:

![](../ui-scene-element-object-edit.png)

## Devices

The Devices tab lets you quickly add control elements for [Simple devices]({{<ref "/docs/Configuration/config-devices">}}) to a scene. When adding a device, you can choose the display template type (full/mini). You need to change the actual arrangement of the elements on the scene by opening the scene in edit mode (see below).

![](../ui-scene-devices.png)

## Widgets

Widgets are an alternative to Elements. On the one hand, they are less flexible in terms of possible display settings, but on the other hand, they are easier to use and let you place information on a scene by specifying a minimal number of parameters.

![](../ui-scene-widgets.png)

An example of the configuration interface for the *Text block* widget:

![](../ui-scene-widgets-text.png)

## Working with a scene in edit mode

Opening a scene in edit mode lets you visually change the position of added elements, resize them, go to the settings of an individual element (left-click), and add new elements at the cursor position (right-click).

![](../ui-scene-edit-mode.png)
