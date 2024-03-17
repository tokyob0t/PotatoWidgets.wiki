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
| open      | `int`                  | Opens the window. If an integer is provided, the window is opened for a specified duration (in ms). If not provided, the window remains open. |
| close     |                        | Closes the window. |
| toggle    |                        | Toggles the window state. Closes the window if it's open, and opens it if it's closed. | 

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

### Methods  

| Method         | Arguments Type         | Description |
|----------------|------------------------|-------------|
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

## CenterBox

**Widget.CenterBox** inherits from [Widget.Box](./Widgets#box).

### Constructor Parameters  

| Parameter  | Value Expected  | Default Value | Description |
|------------|-----------------|---------------|-------------|
| start      | `Gtk.Widget`    | None          | Defines the Widget that will be at the start |
| center     | `Gtk.Widget`    | None          |  |
| end        | `Gtk.Widget`    | None          |  |
| orientation| `str`           | "h"           | Orientation of the box. Valid values are `"h"`, `"horizontal"`, `1`, `True` for horizontal, and `"v"`, `"vertical"`, `0`, `False` for vertical. |

### Example  
```python

MyTopbar = Widget.CenterBox(
    start=Widget.Label("Start"),
    center=Widget.Box(
        [
            Widget.Label("C"),
            Widget.Label("E"),
            Widget.Label("N"),
            Widget.Label("T"),
            Widget.Label("E"),
            Widget.Label("R"),
        ]
    ),
    end=Widget.Label("End"),
)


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
| wrap         | `boolean`       | False         | Makes it break lines if text exceeds the parent widget’s size. |

### Methods  

| Method       | Arguments Type         | Description |
|--------------|------------------------|-------------|
| set_text     | `any`                  | Sets the text content of the label. |
| set_wrap     | `boolean`              | If `True`, the label will wrap its text. |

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

<br>  
<br>  
  
## Button  

**Widget.Button** inherits from [Gtk.Button](https://lazka.github.io/pgi-docs/Gtk-3.0/classes/Button.html) and implements **BasicProps**.

### Constructor Parameters  

| Parameter    | Expected Value  | Default Value | Description |
|--------------|-----------------|---------------|-------------|
| children     | `Gtk.Widget`    | None          | The children inside this button. |
| onclick      | `Callable`      | None          | The callback called when a `::clicked` signal is emitted. |
| onmiddleclick| `Callable`      | None          | The callback called when a `::button-press-event` signal is emitted and the click is from mouse scroll. |
| onhover      | `Callable`      | None          | The callback called when a `::enter-notify-event` signal is emitted. |
| onhoverlost  | `Callable`      | None          | The callback called when a `::leave-notify-event` signal is emitted. |
| primaryhold  | `Callable`      | None          | The callback called when a `::button-press-event` signal is emitted. |
| primaryrelease| `Callable`     | None          | The callback called when a `::button-release-event` signal is emitted. |
| secondaryhold| `Callable`      | None          |  |
| secondaryrelease| `Callable`    | None         |  |


> [!IMPORTANT]  
> When passing a callback to an event, the system determines the number of expected arguments and extracts their names. If the callback expects two arguments (widget and event), both are passed. If it expects one argument, it checks for widget or event. If provided, the corresponding argument is passed; otherwise, only the event is passed. If the callback expects no arguments, it's executed without any arguments.  

### Example  

```python

MyButtonWithSubmenu = Widget.Button(
    children=Widget.Label("Click Me"),
    onclick=lambda: print("Button Pressed"),  # the onclick signal, only returns widget
    # onclick = lambda widget: do_something_with_this(widget)
    primaryrelease=lambda event: Widget.Menu(
        [Widget.MenuItem(Widget.Label(i)) for i in range(11)]
    ).popup_at_pointer(
        event
    ),  # here the event is passed as an argument
    secondaryrelease=lambda: print("Left Click Released"),  # here not
)

```
> [!TIP]
> Interested in button events? Take a look at the [events](https://lazka.github.io/pgi-docs/Gdk-3.0/classes/EventButton.html#Gdk.EventButton) page, where the different types of events are explained ;)

<br>  
<br>  
  
## Menu  

**Widget.Menu** inherits from [Gtk.Menu](https://lazka.github.io/pgi-docs/Gtk-3.0/classes/Menu.html) and implements **BasicProps**.

### Constructor Parameters  

| Parameter    | Expected Value  | Default Value | Description |
|--------------|-----------------|---------------|-------------|
| children     |`Widget.MenuItem[]`| None          | The childrens inside this container. |


### Example  

```python

MyMenu = Widget.Menu(
    [
        Widget.MenuItem(Widget.Label(f"Button with text: {i}"))
        for i in ["A", "B", "C", "D", "E"]
    ]
)


MySecondMenu = Widget.Menu(
    [
        Widget.MenuItem(Widget.Label(f"Button with text: A")),
        Widget.MenuItem(Widget.Label(f"Button with text: B")),
        Widget.MenuItem(Widget.Label(f"Button with text: C")),
        Widget.MenuItem(Widget.Label(f"Button with text: D")),
        Widget.MenuItem(Widget.Label(f"Button with text: E")),
    ]
)


```

<br>  
<br>  

## MenuItem  

**Widget.MenuItem** inherits from [Gtk.MenuItem](https://lazka.github.io/pgi-docs/Gtk-3.0/classes/MenuItem.html) and implements **BasicProps**.

### Constructor Parameters  

| Parameter    | Expected Value  | Default Value | Description |
|--------------|-----------------|---------------|-------------|
| children     |   `Gtk.Widget`  |               | The children inside this MenuItem. |
| submenu      |   `Gtk.Menu`    | None          | The menu item’s submenu |
| onactivate   |  `Callable`     | None          | The callback called when a `::activate` signal is emitted. 

### Example  

```python

MyMenu = Widget.Menu(
    [
        # Item 1
        Widget.MenuItem(Widget.Label("Helo, im just a menuitem")),
        # Item 2
        Widget.MenuItem(
            Widget.Label("im a menuitem with an action"),
            onactivate=lambda: print("pressed"),
        ),
        # Item 3
        Widget.MenuItem(
            Widget.Label("im a menuitem with a submenu"),
            submenu=Widget.Menu(
                [
                    Widget.MenuItem(Widget.Label("submenuitem 1")),
                    Widget.MenuItem(Widget.Label("submenuitem 2")),
                    Widget.MenuItem(Widget.Label("submenuitem 3")),
                ]
            ),
        ),
    ]
)

MyButton = Widget.Button(
    children=Widget.Label("click me"),
    primaryrelease=lambda event: MyMenu.popup_at_pointer(event),
)

MyEventBox = Widget.EventBox(
    children=Widget.Label("click me too"),
    secondaryrelease=lambda event: MyMenu.popup_at_pointer(event),
)


```

<br>  
<br>  

## Entry  

**Widget.Entry** inherits from [Gtk.Entry](https://lazka.github.io/pgi-docs/Gtk-3.0/classes/Entry.html) and implements **BasicProps**.


### Constructor Parameters  

| Parameter    | Expected Value  | Default Value | Description |
|--------------|-----------------|---------------|-------------|
| placeholder  |   `Any`         | ""            | Show text in the entry when it’s empty and unfocused. |
| onchange     | `Callable`      | None          | The callback called when the entry's text changes, passing the text as an argument |
| onenter      | `Callable`      | None          | Similar to the above, but triggered when the Enter key is pressed. | 

### Methods  

| Method       | Arguments Type         | Description |
|--------------|------------------------|-------------|
| set_placeholder_text     | `Any`      | Sets text to be displayed when it is empty and unfocused. |
| set_text     | `Any`                  | Sets the text in the widget to the given value. |



### Example  

```python
MyVar = Variable("")
SECRETS = "a very specific text"

MyEntry = Widget.Entry(
    onchange=MyVar.set_value,
    onenter=lambda text: print(
        "omg you're a hacker" if text == SECRETS else "try again"
    ),
)

MyRevealer = Widget.Revealer(
    attributes=lambda self: self.bind(
        MyVar, lambda value: self.set_revealed(value == SECRETS)
    ),
    children=Widget.Box([Widget.Label("If you are seeing this, you're a hacker")]),
)

```

<br>  
<br>  

## Icon  

**Widget.Icon** inherits from [Gtk.Image](https://lazka.github.io/pgi-docs/Gtk-3.0/classes/Image.html) and implements **BasicProps**.


### Constructor Parameters  

| Parameter    | Expected Value  | Default Value | Description |
|--------------|-----------------|---------------|-------------|
| icon         |   `str`         | "face-monkey-symbolic"       | The icon's name |
| size         |   `int`         | 20          | The icon's pixel size |

### Methods  

| Method       | Arguments Type         | Description |
|--------------|------------------------|-------------|
| set_icon     | `str`                  | Sets the new icon to use |
| set_size     | `int`                  | Sets the pixel size of the icon |


> [!TIP]
> Browse icons using the `gtk3-icon-browser`


```python

Monki = Widget.Icon("face-monkey", 60)

# Dynamic Icon
BatteryIcon = Widget.Icon(
    icon=BatteryService().bind("icon-name", initial_value="battery-missing-symbolic"),
    size=30,
)


```

