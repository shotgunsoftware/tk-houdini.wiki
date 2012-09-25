
The Houdini engine contains a standard platform for integrating Tank Apps into Houdini.
It is light weight and straight forward and adds a Tank menu to the houdini menu.

![Houdini Menu](images/menu.png)

# Information for App Developers

## Context tracking

The Houdini Engine will switch context automatically when files are loaded. Whenever a file is loaded,
the engine will look at the file, try and resolve a context from it. Since the Houdini engine also
actively sets the current shotgun project, this may change when a file is opened.

## 456.py

The Houdini engine ships with its own `456.py` file, the code inside of it is used to initialize Tank. By default the path to it is added to the `HOUDINI_PATH` but if you have your own `456` you can copy the function `bootstrap_tank` and the call to it from your own `456`. 