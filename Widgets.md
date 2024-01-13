This section explains the parameters that apply to most widgets when a class is instantiated.

| Property   | Value Expected | Default Value | Description |
|------------|----------------|---------------|-------------|
| halign     | `str`          | "fill"        | **Horizontal** alignment, can be `start`, `center`, `end`, `fill`, `baseline` |
| valign     | `str`          | "fill"        | **Vertical** alignment |
| hexpand    | `boolean`      | False         | If the widget should take all the **Horizontal** space available | 
| vexpand    | `boolean`      | False         | Same, but with the **Vertical** space |
| active     | `boolean`      | True          | Defines whether the widget can be interacted with | 
| visible    | `boolean`      | True          | Defines if the widget is visible | 
| classname  | `str`          | None          | It's the class with which the widget will be referenced in CSS/SCSS |
| size       | `int[]`        | [0, 0]        | [Horizontal, Vertical] size of the widget. If you want it to occupy more space, declare it here |
| attributes | `function`     | None          | Function to apply attributes to the widget, taking `self` as an argument. If `attributes` is provided, it calls `attributes(self)`, otherwise, it is set to `None`. |