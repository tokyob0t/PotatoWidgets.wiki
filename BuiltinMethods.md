By default, PotatoWidgets offers various methods for shell-related operations, as well as others for interacting with other Python libraries. See below for more references.

## Bash

"Utility class for shell-related operations using the GLib and Gio libraries. It allows the user to read or create files or folders, retrieve environment variables, execute commands, etc..."

### Bash.dir_exists

Check if a directory exists at the specified path.

###### Example

```python
from PotatoWidgets import Bash

print(Bash.dir_exists("$HOME")) # True
print(Bash.dir_exists("$HOME/.bashrc")) # False cuz its a file

```

### Bash.file_exists

Check if a file exists at the specified path.

###### Example

```python
from PotatoWidgets import Bash

print(Bash.file_exists("$HOME/.bashrc")) # True
print(Bash.file_exists("$HOME")) # False # False :)

```

### Bash.mkdir

Create a directory at the specified path. By default, parent directories are created if they don't exist.

###### Example

```python
from PotatoWidgets import Bash

print(Bash.mkdir("$HOME/my/folder/structure")) # True on success, False otherwise
```

### Bash.touch

Create a file at the specified path.

###### Example

```python
from PotatoWidgets import Bash

print(Bash.touch("$HOME/newfile.txt")) # True
```

### Bash.cat

Read and return the contents of a file.

###### Example

```python
from PotatoWidgets import Bash

print(Bash.cat("$HOME/.bashrc")) # returns the contents of .bashrc file
```

### Bash.run

Run a command in the shell (BLOCKING operation).

###### Example

```python
from PotatoWidgets import Bash

print(Bash.run("ls $HOME")) # True if the command executes successfully
```

### Bash.run_async

Run a command in the shell and pass output to a callback (NON-BLOCKING operation).

###### Example

```python
from PotatoWidgets import Bash

def callback(success):
    print(f"Command executed successfully: {success}")

Bash.run_async("ls $HOME", callback)
```

### Bash.get_output

Run a shell command and return its output (BLOCKING operation).

###### Example

```python
from PotatoWidgets import Bash

output = Bash.get_output("echo Hello, World!")
print(output) # Hello, World!
```

### Bash.get_output_async

Run a shell command and pass its output to a callback (NON-BLOCKING operation).

###### Example

```python
from PotatoWidgets import Bash

def callback(output):
    print(f"Command output: {output}")

Bash.get_output_async("echo Hello, World!", callback)
```

### Bash.popen

Open a subprocess to run a command, especially useful for executing blocking commands.

###### Example

```python
from PotatoWidgets import Bash

def stdout_callback(output):
    print(f"STDOUT: {output}")

def stderr_callback(output):
    print(f"STDERR: {output}")

Bash.popen("ping https://duckduckgo.com/", stdout=stdout_callback, stderr=stderr_callback)
```

### Bash.expandvars

Expand environment variables and user home directory in a given path.

###### Example

```python
from PotatoWidgets import Bash

path = Bash.expandvars("$HOME/Documents")
print(path) # /home/username/Documents
```

### Bash.monitor_file

Monitor changes to a file.

###### Example

```python
from PotatoWidgets import Bash

def file_changed(file, event):
    print(f"File changed: {file.get_path()}, Event: {event}")

monitor = Bash.monitor_file("$HOME/monitored_file.txt", callback=file_changed)
```

### Bash.get_env

Get the value of an environment variable.

###### Example

```python
from PotatoWidgets import Bash

home_path = Bash.get_env("HOME")
print(home_path) # /home/username
```

## Common Methods

### wait

Wait for a specified amount of time and then execute a callback function.

###### Example

```python
from PotatoWidgets import wait

def do_this_after_5s():
	print("helo world")

wait("5s", do_this_after_5s)
```

### interval

Sets a function to be called at regular intervals.

###### Example

```python
from random import randint
from PotatoWidgets import Widget, interval

my_label = Widget.Label("")
id = interval("5s", lambda: my_label.set_text(randint(0, 100)))

```

### idle

Schedule a callback function to be called whenever there are no higher priority events pending.

###### Example

```python
from time import sleep as time_sleep

from PotatoWidgets import Variable, idle, make_async

my_var = Variable(0)

@make_async
def myfunction_async():
    i = 0
    while i < 100:

        idle(my_var.set_value, i)
        i += 1
        time_sleep(5)

```

### make_async

Decorator to execute a function in a separate thread without blocking the main thread

###### Example

```python
import requests
from PotatoWidgets import PotatoLoop, Widget, idle, interval, make_async


@make_async
def my_function_async(callback):
    r = requests.get(
        "https://catfact.ninja/fact"
    )  # now the request its executed in a separate thread
    if r.status_code == 200:
        fact = r.json().get("fact")
        idle(callback, fact)

mylabel = Widget.Label()
id = interval("5s", my_blocking_function, mylabel.set_text)

```

### lookup_icon

Look up an icon by name and return its file path or icon info
