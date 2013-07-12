The Houdini engine contains a standard platform for integrating Shotgun Apps into Houdini.
It is light weight and straight forward and adds a bunch of new things to Houdini.

It creates a **Shotgun Menu** in Houdini on which various items are displayed:

<center>
![Tank Menu](images/menu.png)
</center>

# Information for App Developers

## Supported platforms

The Houdini engine is currently only supported on Windows and Linux.  Due to the way that
Houdini is compiled on OSX (with operating system level garbage collection) there is no
supported Qt build that is binary compatible with the application.

## PySide

The engine depends on there being a PySide install compatible with the python interpreter
that Houdini is configured to run.  The engine config options for extra syspath can be
used to make sure a directory with that PySide is in Houdini's lookup path.

## Menu loading

The Shotgun menu in Houdini is generated before Houdini starts, and Houdini does not
support dynamic changes to its menus at runtime.  Due to this, the toolkit commands
registered in the menu can not update on context changes.