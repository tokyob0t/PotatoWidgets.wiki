Most widgets inherit methods from the **BasicProps** class.

This section explains the parameters that apply to most widgets when a class is instantiated.  

### Constructor  

| Parameter  | Value Expected  | Default Value | Description |
|------------|-----------------|---------------|-------------|
| halign     | `str`           | "fill"        | **Horizontal** alignment, can be `start`, `center`, `end`, `fill`, `baseline` |
| valign     | `str`           | "fill"        | **Vertical** alignment |
| hexpand    | `boolean`       | False         | If the widget should take all the **Horizontal** space available | 
| vexpand    | `boolean`       | False         | If the widget should take all the **Vertical** space available |
| active     | `boolean`       | True          | Defines whether the widget can be interacted with | 
| visible    | `boolean`       | True          | Defines if the widget is visible | 
| classname | `str` | None | The class used to reference the widget in CSS/SCSS. To assign multiple classes, separate them with spaces. |
| size       | `int[]` or `int`| [0, 0]        | `[Horizontal, Vertical]` size of the widget. If you want it to occupy more space, declare it here. You can pass either a single `int` (assumed for both width and height) or a list `[int, int]`. |
| attributes | `function`      | None          | Function to apply attributes to the widget, taking `self` as an argument. If `attributes` is provided, it calls `attributes(self)`, otherwise, it is set to `None`.  

### Common Methods

Also, listed below are some common `methods` for every widget that inherits from **BasicProps**.

| Method    | Arguments Type         | Description |
|-----------|------------------------|-------------|
| bind      | `variable`, `callback` | The `variable` parameter should receive an instance of `Variable`, `Listener`, or `Poll`. The `callback` is executed when the variable emits a signal (when the internal value changes). By default, the new value is passed as an argument to the callback.   |
| set_size  | `int[]` or `int`        | Sets the size of the widget using the same logic as the constructor. |
| set_halign| `str`                | Sets the horizontal alignment of the widget using the same logic as the constructor. |
| set_valign| `str`                | Sets the vertical alignment of the widget using the same logic as the constructor. |
| set_active| `boolean`                | Sets the widget's active state using the same logic as the constructor. |  


### Bind Method
`bind()` is a special method for connecting a variable to a callback function. It is commonly used for responding to changes in the internal value of a `Variable`, `Listener`, or `Poll`. While using the `bind` method, it's essential to understand its behavior, especially when working with lambda expressions.

When using a lambda expression as the callback, the `bind` method ensures proper handling of the callback function with different argument counts:

- If the lambda expression has one argument, and "self" is present in the argument names, it connects the variable to a lambda function, which then calls the callback with `self`.
- If the lambda expression has one argument without "self," it connects the variable to a lambda function that calls the callback with the output value.
- If the lambda expression has two arguments, it connects the variable to a lambda function that calls the callback with both `self` and the output value.



<br>
<br>  


## Window

**Widget.Window** inherits from [Gtk.Window](https://lazka.github.io/pgi-docs/Gtk-3.0/classes/Window.html)  

### Constructor Parameters  

| Parameter  | Value Expected  | Default Value | Description |
|------------|-----------------|---------------|-------------|
| size       | `list`          | [0, 0]        | Defines the `[Width, Height]` of the window, specified in pixels or as a percentage. Accepted values include `"10px"`, `10`, `"10%"`. |
| at         | `dict`          | {}            | Defines the margins for each anchor of the screen. Valid keys are `"top"`, `"bottom"`, `"left"`, `"right"`. |
| position   | `str`           | "center"      | Default position of the window in the current monitor. |
| layer      | `str`           | "top"         | Sets the "layer" on which the window appears. Valid values are `"background"`, `"bottom"`, `"top"`, and `"overlay"`. | 
| exclusive  | `boolean` or `int` | False | Has no effect unless the surface is anchored to an edge. If `True`, the exclusive zone is automatically set to the size of the window + relevant margin. If it's an `int`, it requests that the compositor does not place other surfaces within the given exclusive zone of the anchored edge. |  


### Methods  

| Method    | Arguments Type         | Description |
|-----------|------------------------|-------------|
| bind      | `variable`, `callback` | The `variable` parameter should receive an instance of `Variable`, `Listener`, or `Poll`. The `callback` is executed when the variable emits a signal (when the internal value changes). By default, the new value is passed as an argument to the callback. |
| open      | `int`                  | Opens the window. If an integer is provided, the window is opened for a specified duration (in ms). If not provided, the window remains open. |
| close     | None                   | Closes the window. |
| toggle    | None                   | Toggles the window state. Closes the window if it's open, and opens it if it's closed. | 

### Example  

```python
MyFirstWindow = Widget.Window(
    size=[0, 50],
    position="top left right",
    exclusive=True,
    children=Widget.Box()
)

MyFirstWindow.open()

```

<br>
<br>  

## Box

**Widget.Box** inherits from [Gtk.Box](https://lazka.github.io/pgi-docs/Gtk-3.0/classes/Box.html) and implements **BasicProps**.

### Constructor Parameters  

| Parameter  | Value Expected  | Default Value | Description |
|------------|-----------------|---------------|-------------|
| children   | `Gtk.Widget[]`  | []    | List of child widgets to be added to the box. |
| orientation| `str`           | "h"           | Orientation of the box. Valid values are `"h"`, `"horizontal"`, `1`, `True` for horizontal, and `"v"`, `"vertical"`, `0`, `False` for vertical. |
| spacing    | `int`           | 0             | Spacing between children in the box. |
| homogeneous| `boolean`       | False         | If `True`, all children are allocated the same amount of space. |
| attributes | `function`      | None          | Function to apply additional attributes to the box, taking `self` as an argument. If `attributes` is provided, it calls `attributes(self)`, otherwise, it is set to `None`. |

### Methods  

| Method         | Arguments Type         | Description |
|----------------|------------------------|-------------|
| bind           | `variable`, `callback` | The `variable` parameter should receive an instance of `Variable`, `Listener`, or `Poll`. The `callback` is executed when the variable emits a signal (when the internal value changes). By default, the new value is passed as an argument to the callback. |
| set_orientation| `str`                  | Sets the orientation of the box. Valid values are `"h"`, `"horizontal"`, `1`, `True` for horizontal, and `"v"`, `"vertical"`, `0`, `False` for vertical. |
| set_children   | `list`                 | Sets the list of child widgets for the box. Existing children not in the new list are removed. |  

### Example  
```python

MyFirstBox = Widget.Box(
    orientation="v",
    valign="center",
    homogeneous=True,
    children=[
        Widget.Label("A"),
        Widget.Label("B"),
        Widget.Label("C")
    ]
)

MySecondBox = Widget.Box([
    Widget.Label("1"),
    Widget.Label("2"),
    Widget.Label("3")
]) 

```

<br>
<br>  

## Label

**Widget.Label** inherits from [Gtk.Label](https://lazka.github.io/pgi-docs/Gtk-3.0/classes/Label.html) and implements **BasicProps**.

### Constructor Parameters  

| Parameter    | Value Expected  | Default Value | Description |
|--------------|-----------------|---------------|-------------|
| text         | `any`           | ""            | The text content of the label. |
| yalign       | `float`         | 0.5           | Vertical alignment of the label. Valid values are between 0.0 (top) and 1.0 (bottom). |
| xalign       | `float`         | 0.5           | Horizontal alignment of the label. Valid values are between 0.0 (left) and 1.0 (right). |
| angle        | `float`         | 0.0           | Rotation angle of the label in degrees. |
| maxchars     | `int`           | None          | Maximum width of the label in characters. |
| wrap         | `boolean`       | False         | If `True`, the label will wrap its text. |

### Methods  

| Method       | Arguments Type         | Description |
|--------------|------------------------|-------------|
| set_text     | `any`                  | Sets the text content of the label. |
| set_wrap     | `boolean`              | Makes it break lines if text exceeds the parent widget’s size.|

### Example  

```python

MyFirstLabel = Widget.Label(
    text="Hi, im a label!",
    yalign=0.5,
    xalign=0.5,
    maxchars=5,
    classname="myfirstlabelwithclass anotherclass anotheranotherclass"
)

MySecondLabel = Widget.Label("Hi, im another label!!!")

```