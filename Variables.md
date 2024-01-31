All variables inherit their attributes and methods from **Variable**. See below for examples.


## Variable  
  
inherits from [GObject.Object](https://lazka.github.io/pgi-docs/#GObject-2.0/classes/Object.html)  

#### Unlike a regular variable, a variable that inherits from `gobject.object` is an object that emits a signal when its internal value changes. This allows for the use of dynamic content within widgets.

### Constructor  

| Parameter    | Value Expected | Default Value | Description                                     |
|--------------|----------------|---------------|-------------------------------------------------|
| initial_value | `any`          |               | The initial value of the variable can be of any type. |


### Methods  

| Method      | Arguments Type    | Description                                              |
|-------------|-------------------|----------------------------------------------------------|
| set_value   | `any`             | Sets the internal value of the variable; when it changes, it emits a signal. |
| get_value   |                   | Returns the internal value of the variable.               |
| bind        | `function`        | The `function` argument must be callable. The `bind` method is used to connect to the variable. When the internal value of the variable changes, the callback is executed. By default, the new value is passed as an argument to the callback. | 

### Example
```python
my_first_variable = Variable(False)

bogos_binted = Widget.Button(
    children=Widget.Label(my_first_variable),
    onclick=lambda: my_first_variable.set_value(not my_first_variable.get_value()),
)
```

<br>  
<br>  

## Poll

inherits from [Variable](./Variables#variable)

#### Poll is a specialized variable designed for polling data at intervals. It allows you to specify a callback function that is executed between iterations.

### Constructor

| Parameter    | Value Expected | Default Value | Description                                                       |
|--------------|----------------|---------------|-------------------------------------------------------------------|
| interval     | `str` or `int` |               | Interval between iterations; it can be `"1s"`, `"2m"`, `"3h"`, or `1000` for milliseconds. |
| callback     | `callable`     |               | The callback to execute between iterations.                       |
| initial_value | `any`          | `None`        | The initial value of the variable; can be of any type.            |

### Example
```python
from datetime import datetime

# Example using int for milliseconds or str to convert to milliseconds
# clock = Poll("1s", lambda: datetime.now())
clock = Poll(1000, datetime.now)

label_clock = Widget.Label(clock)

## Both approaches work
# label_clock = Widget.Label(Poll(1000, lambda: datetime.now()))
```

<br>  
<br>  

## Listener  
inherits from [Variable](./Variables#variable)

#### This type of variable is special; instead of using a `return` to return data, a `yield` should be used. Additionally, for each function assigned to a variable listener, it will be executed in a separate thread using multithreading. This type of variable will only update its internal value when you decide, providing an opportunity to use wrappers or monitor elements.


### Constructor  

| Parameter     | Value Expected | Default Value | Description                                     |
|---------------|----------------|---------------|-------------------------------------------------|
| callback      | `any`          |               | The callback to execute between iterations.     |
| initial_value | `any`          | `None`        | The initial value of the variable can be of any type. |    


### Example
```python
def get_brightness():
    def get_value():
        return int(
            subprocess.getoutput("brightnessctl | grep Current | awk '{print $4}'")
            .replace("(", "")
            .replace(")", "")
            .replace("%", "")
        )

    with subprocess.Popen(
        [
            "inotifywait",
            "-m",
            "-e",
            "modify",
            f"/sys/class/backlight/{subprocess.getoutput('ls /sys/class/backlight/')}/brightness",
        ],
        stdout=subprocess.PIPE,
        stderr=subprocess.DEVNULL,
        text=True,
    ) as proc:
        for _ in proc.stdout:
            yield get_value()


brightness = Listener(get_brightness)

Brightness_Label = Widget.Label(brightness)
```