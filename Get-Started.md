
## Installation

To install PotatoWidgets, utilize the following pip command, similar to installing any other Python library. Note that, at present, the project is not accessible through any distribution repository:

```bash
pip install git+https://github.com/T0kyoB0y/PotatoWidgets.git
```  

## Configuring

Default File structure:

```
~/.config/potato/
├── __init__.py
├── __main__.py
└── style.scss
```

##### ~/.config/potato/\_\_main\_\_.py
```python
from PotatoWidgets import PotatoLoop, DIR_CONFIG_POTATO

if __name__ == "__main__":
    PotatoLoop()
```


Or you can use a custom file structure for different window managers, for example i use bspwm alongside Hyprland (since i have to test potato on x11 and wayland)

```
~/.config/potato/
├── Hyprland/
│   ├── __init__.py
│   ├── __main__.py
│   └── style.scss
└── bspwm/
    ├── __init__.py
    └── __main__.py
    └── style.scss
```  
  
##### ~/.config/potato/Hyprland/\_\_main\_\_.py
```python
from PotatoWidgets import PotatoLoop, DIR_CONFIG_POTATO

if __name__ == "__main__":
    PotatoLoop(f"{DIR_CONFIG_POTATO}/Hyprland") # since the current dir is this
 
```







The basic syntax for defining a Widget.Window is as follows:

```python
from PotatoWidgets import Widget

MyFirstWindow = Widget.Window({
    at={
      "top": "20px",
      "left": "20",
      "right": 20},      # You can use any
    size=["100%", "5%"],      # even %
    position="left top right" 
)
```  

To create a dynamic variable, the Variable module is used. In the following example with the datetime module:

```python
from PotatoWidgets import Poll
from datetime import datetime

## Using a function directly
clock = Poll(1000, datetime.now)

## Alternatively, using a lambda function
# clock = Poll(1000, lambda: datetime.now())

## Or, in a formatted way
# clock = Poll("1m", lambda: datetime.now().strftime("%I:%M %p"))


```

In this instance, `Variable.Poll` establishes a dynamic variable (`clock`) that updates every 1000 milliseconds, capturing the current time with `datetime.now`. The lambda function is provided as an option, particularly useful when dealing with functions like `datetime.now().strftime("%I:%M %p")`, where direct calling is not feasible.

Now, let's incorporate our `clock` variable into a widget, such as a Label:

```python
from PotatoWidgets import Widget, PotatoLoop, Poll

clock = Poll(1000, datetime.now)

MyFirstWindow = Widget.Window(
    at={
       "top": "20px",
       "left": "20",
       "right": 20},
    size=[0, "5%"],
    position="left top right",
    children=Widget.Label(clock)
)

MyFirstWindow.open()

PotatoLoop()
```  
> [!NOTE]  
> By default, when a parameter is passed to any `Widget`, it will check if it is an instance of `Poll`, `Listener`, or `Variable`.
> If it is, it will connect to the variable. When the variable undergoes a change, the attribute to which the variable is assigned will also change simultaneously with the variable.  
  
And with this done, your first top bar should look something like this.   

![image](https://github.com/T0kyoB0y/PotatoWidgets/assets/119447307/80d817c8-e9a4-4eee-9106-6fa820063ec0)
