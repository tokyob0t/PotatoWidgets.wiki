By default, PotatoWidgets offers various methods for shell-related operations, as well as others for interacting with other Python libraries. See below for more references.

## Bash
"Utility class for shell-related operations using the GLib and Gio libraries. It allows the user to read or create files or folders, retrieve environment variables, execute commands, etc..."
  
### dir_exists
Check if a directory exists at the specified path.

###### Example
```python
from PotatoWidgets import Bash

print(Bash.dir_exists("$HOME")) # True
print(Bash.dir_exists("$HOME/.bashrc")) # False cuz its a file

```

### file_exists
Check if a file exists at the specified path.

###### Example
```python
from PotatoWidgets import Bash

print(Bash.file_exists("$HOME/.bashrc")) # True
print(Bash.file_exists("$HOME")) # False # False :)

```