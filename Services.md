A service is a class that inherits from `GObject.Object`. It is a singleton instance that emits signals when an internal value changes or when it receives new values. By default, one can connect to the signals with:

```py
Service().connect("signal-name", callback)
```

An example to test could be the BatteryService:

```python
from PotatoWidgets import BatteryService

BatteryService().connect("percentage", lambda _, value: do_something_with_this_value(value))

```

Now, for example, to use it with widgets:

```python
from PotatoWidgets import BatteryService, Widget

MyDynamicLabel = Widget.Label("")

BatteryService().connect("percentage", lambda _, value: MyDynamicLabel.set_text(value))

# or
OtherDynamicLabel = Widget.Label(
    attributes=lambda self: BatteryService().connect(
        "percentage", lambda _, x: self.set_text(x)
    )
)

```

In the previous case, the instance `BatteryService()` is called, and the `connect` method is used. However, there is also another method for services, which is better to use when services return useful information that should not be modified directly. For example, in a progress bar:

```python
from PotatoWidgets import BatteryService, Widget

Percentage = BatteryService().bind("percentage")

BatteryProgress = Widget.ProgressBar(value=Percentage)
```
In this example, the `bind` method will return a variable that will be updated when the service emits the specified signal.
## Examples

<div align="center">
  <a href="https://github.com/T0kyoB0y/PotatoWidgets/tree/main/examples/BatteryModule" target="_blank">Battery Module</a>
  <br>
  <img src="https://github.com/T0kyoB0y/PotatoWidgets/assets/119447307/3338d6d6-8c21-49ae-be3d-b98a854163c2" width="200"/>
</div>  
  
<div align="center">
  <a href="https://github.com/T0kyoB0y/PotatoWidgets/tree/main/examples/AppLauncher" target="_blank">App Launcher</a>
  <br>
  <img src="https://github.com/T0kyoB0y/PotatoWidgets/assets/119447307/c26ac5c3-0280-411f-bc16-ad4a7cca86e2" width="400"/>
</div>  
  
<div align="center">
  <a href="https://github.com/T0kyoB0y/PotatoWidgets/tree/main/examples/NotificationPopups" target="_blank">Notification Popups</a>
  <br>
  <img src="https://github.com/T0kyoB0y/PotatoWidgets/assets/119447307/c981e162-6fbb-4823-af16-8699d83355dc" width="400"/>
</div>  
