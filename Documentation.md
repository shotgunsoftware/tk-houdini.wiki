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

On Windows, we have bundled a compatible PySide build that will work with the python
that Houdini runs.  On Linux, Houdini uses the system python (per http://www.sidefx.com/docs/houdini12.0/hom/)
which needs to have PySide support.

## Menu loading

The Shotgun menu in Houdini is generated before Houdini starts, and Houdini does not
support dynamic changes to its menus at runtime.  Due to this, the toolkit commands
registered in the menu can not update on context changes.

## Houdini engine specific methods

### register_olt(otl_path)

Call this method when your app needs to have Houdini load an OTL file. The method takes only one argument which is the path to the OTL file. Even if the function is called multiple times with the same path because the same app is instanced twice in a config, the engine will make sure Houdini loads up the file once.