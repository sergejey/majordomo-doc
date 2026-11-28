---
title: Plans
weight: 70
---

The Plans module is designed for creating dynamic graphical interfaces based on vector images in SVG format. The initial idea was to use house/apartment floor plans as the base images, but you can work with any images to create unique, dynamic interfaces.

Main features of the module:

- Working with a source image in SVG format
- Setting display styles for individual image elements based on given conditions (show/hide, transparency, animation, etc.)
- Setting reactions to clicks on individual image elements (running a method or code, opening a menu or a window, etc.)
- Dynamic templates for text elements (automatic substitution of values from system data)
- Use of ready-made interactive components
- Real-time updating of the state of all elements (websockets technology)
- A "zoom" interface for the Plan (can be disabled)
- Automatic scaling of the Plan to fit the screen (can be disabled)
- A separate link for viewing the Plan
- Embedding the Plan into other types of interfaces (scenes, menus, etc.)
- An unlimited number of Plans

Working with a Plan revolves around a file in SVG format, which you can create in any vector editor. We recommend the open-source and free [InkScape](https://inkscape.org/) editor (all the examples below use this software). You can additionally use images found online or any other editors for creating individual elements (3D Max, SweetHome3D, etc.)

Let's walk through creating an interface using this image as an example:

![](../ui-plans-1.png)

## Text elements

![](../ui-plans-2.png)

To set up dynamic text elements, it is enough to use an auto-substitution construct of the form "%Object.Property%" right inside the text. When this element is rendered, the data from the system will be automatically substituted. Moreover, when the data changes in the system, the text on the image will change automatically as well. You can use this construct not only on its own but also as part of a sentence, for example: "Now %ThisComputer.TimeNow%" will automatically be replaced with "Now 10:35". In the graphics editor, you can perform any manipulations on the element itself — set fonts, effects, and so on.

## Graphical elements

![](../ui-plans-3.png)

An SVG image can consist of many graphical elements (objects). You can draw elements yourself using the editor's tools, import them from various libraries as ready-made vector or raster images, group elements, arrange them on different layers, and much more. An important feature in our context is that, within the image itself, all elements are stored as separate objects with a unique identifier (ID). Accordingly, so that we can work with individual elements and find them easily later, you need to give them clear identifiers:

![](../ui-plans-4.png)

The editor adds identifiers to all elements automatically, but auto-generated IDs carry no meaning and would be inconvenient to search for later when working with them in MajorDoMo.

Thus, the image you create should contain all possible interface elements. Also note that you must set the image size: File > Document Properties:

![](../ui-plans-5.png)

Once you are done working with the image, save it in SVG format.

## Creating a plan

To create a Plan, go to the MajorDoMo Control Panel, Objects > Plans section.

Main plan data:

![](../ui-plans-6.png)

- **Name** -- the name of the project
- **Image** -- the SVG file created in the graphics editor
- **Zoom control** -- whether a zoom control is needed (zoom in/out buttons)
- **Auto-scaling** -- whether automatic scaling to the device size is needed (used when the Plan is displayed via a separate link).

The uploaded image can be replaced at any time, so you can safely continue working on it in the graphics editor and upload a new version to the Plan as needed.

After saving the form, additional tabs appear for further configuration:

![](../ui-plans-7.png)

- **General** -- general Plan settings
- **States** -- settings for the dynamic states of Plan elements
- **Components** -- inserting elements from the component library into the Plan
- **Additional CSS code** -- additional display styles (optional)
- **Additional Javascript code** -- additional scripts for dynamics (optional)
- **Preview** -- viewing the configuration result and ways to use the Plan in the system (link to the Plan, embed code)

## Working with Plan states

Switching to the States tab, we can configure the dynamics of our Plan. The main idea is to define conditional behavior for individual elements of the SVG image by applying a particular display style depending on data from the system. When adding a new state, the following form is offered:

![](../ui-plans-8.png)

- **Name** -- an arbitrary name for the state
- **Image element** -- the ID of the image element (see above on setting IDs in the graphics editor)
- **Linked object.Property** -- the data source for checking the conditions for applying the state
- **Condition** -- the type of condition
- **Value** -- the comparison value for the condition
- **Apply style** -- the display style to be applied to the element if the condition is successfully met (optional)
- **Apply style ("else")** -- the display style to be applied to the element if the condition is not met (optional)
- **Execute on click** -- the reaction to clicking the element (optional). The reaction can be: running a script, calling an object method, executing PHP code, displaying a Menu item, displaying a Home page, or opening an arbitrary link.

The example above sets the following behavior: the graphical element Motion1 (the person icon) will blink when motion is detected (the Motion17.status property = 1) and will be hidden when the motion ends.

In this way, you can define any number of states that will be dynamically "layered" onto the image, determining the behavior of its individual elements.

## Working with components

The essence of components is the selective replacement of image elements with configurable objects from the component library. Each component is a graphical object whose display and behavior can be adjusted by the user through settings. To insert a component into a Plan, you first need to add a graphical element to the image (for example, an ordinary rectangle), then select the name of that element in the component settings so that it is replaced by the corresponding component when the Plan is generated. In most cases, a component uses the basic characteristics of the original element when placed on the Plan (coordinates, dimensions).

**Example of using a component**

Let's create two rectangles, tempBox and tempBox2, on our plan:

![](../ui-plans-9.png)

Upload a new image to our Plan, go to the Components tab, and add a new component by giving it a name, selecting Gauge as the component type, and choosing tempBox as the element to replace:

![](../ui-plans-10.png)

Once added, additional component settings become available (in this case, a gauge indicator):

![](../ui-plans-11.png)

We can specify the data source and additional image parameters (units of measurement, min/max values, colors, etc.).

After saving, we can duplicate the settings (the Create a copy button) and configure a new component in the same way, with new settings and bound to the tempBox2 element:

![](../ui-plans-12.png)

As a result, when viewing our Plan, instead of the rectangles created in the graphics editor, we will see our configured components:

![](../ui-plans-13.png)

The components work dynamically, moving the needle in real time as the temperature changes.

In addition, the user can configure an action on clicking a component instance in the same way as when configuring states:

![](../ui-plans-14.png)

The component library is expanded by developers (a link to the documentation will be added here).

## Additional CSS code

This section lets you add your own display settings for individual elements/states.

For example, you can add the following code to make the element with the identifier #roof1 always filled green:

```css
#roof1 {
    fill:green !important;
}
```

## Additional Javascript code

This section lets you add your own javascript code for various dynamic events.

For example, this code shows/hides an element depending on the image zoom level:

```javascript
 var zoomLevel=panZoom.getZoom();
 if (zoomLevel>2) {
  $('#roof1').hide();
 } else {
  $('#roof1').show();
 }
 setTimeout('checkZoomLevel()',1000);
}
setTimeout('checkZoomLevel()',1000);
```

## Viewing and using the Plan

This section provides a direct link for viewing the plan, as well as code that can be used
to embed the plan into a scene or other sections.

![](../ui-plans-15.png)

[Link to the plans discussion thread on the forum](https://mjdm.ru/forum/viewtopic.php?f=7&t=6178)
