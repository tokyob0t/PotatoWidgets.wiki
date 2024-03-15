## Installation

To install PotatoWidgets, use the following pip command, similar to installing any other Python library. Note that, currently, the project is not available through any distribution repository:

```bash
pip install git+https://github.com/T0kyoB0y/PotatoWidgets.git
```

## Configuration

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

Alternatively, you can use a custom file structure for different window managers. For example, I use bspwm alongside Hyprland (since I have to test Potato on x11 and Wayland).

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

##### ~/.config/potato/Hyprland/\_\_init\_\_.py
```python
from my.file.structure import windows, functions, variables

DATA = {
    "windows": [
        BottomBar,
        Wallpaper,
        OsdWindow,
        StartMenuWindow,
    ],
    "functions": [
        ToggleStartMenu,
        ToggleOverview,
        ToggleControlPanel,
        ToggleNewsPanel,
        CloseOverview,
    ],
    "variables": [
        Variable1,
        Variable2,
        Variable3,
        Variable4,
        ...
    ],
}
```

Then run:

```bash
python ~/.config/potato/Hyprland/
```

If all goes well, then we will be able to use our exported elements:

##### Listing Windows
```bash
potatocli --windows
```
```
*BottomBar
*Wallpaper
OsdWindow
StartMenuWindow
```
##### Listing Functions
```bash
potatocli --functions
```
```
ToggleStartMenu
ToggleOverview
ToggleControlPanel
ToggleNewsPanel
CloseOverview
```
> [!TIP]
> For more info about potatocli, use `potatocli --help`.