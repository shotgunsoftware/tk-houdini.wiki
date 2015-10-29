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
which needs to have PySide or PyQt support.

## Menu loading

The Shotgun menu in Houdini is generated before Houdini starts, and Houdini does not
support dynamic changes to its menus at runtime.  Due to this, the toolkit commands
registered in the menu can not update on context changes.

## Shotgun shelf

<center>
![Shotgun shelf](images/shelf.png)
</center>

Release v0.2.4 introduces a dynamic Shotgun shelf to the houdini engine. The
shelf displays any registered app commands as tool buttons. The buttons will
be displayed in roughly the same order as the menu commands.

Use the `enable_sg_shelf` setting to turn on the shelf within an environment.
Until a dynamic menu is available in houdini, you may also want to turn off the
shotgun menu when using the shelf. This can be done by setting the
`enable_sg_menu` setting to `false`.

To enable context switching via the shelf, you'll also need to add entity types
to the `sg_entity_types` setting of the `tk-multi-workfiles` app in your engine
configuration.

Here's a look at the settings related to the Shotgun shelf:

```
tk-houdini:
  apps:
    # ... other app definitions
    tk-multi-workfiles:
       # ... other app settings
       sg_entity_types: [Shot, Asset] # allow context switching to Shots or Assets
       # ... other app settings
  enable_sg_shelf: true
  enable_sg_menu: false
  # ... other engine settings
```

Once you've enabled the Shotgun shelf, you need to manually add it to a shelf
set inside houdini. 

<center>
![Add the Shotgun shelf](images/add_shelf.png)
</center>

Once added to a shelf set the Shotgun shelf will remain there between houdini
sessions and will update dynamically as your shotgun context changes. 

## Panels

As of **v0.2.8** the engine adds support for embedded toolkit panels. 

The panel support currently requires Houdini version **15.0.272** or later for
proper embedded panels. Registered panels will show up as panes in the pane 
menu for supported versions of Houdini.

Older versions of Houdini will display the registered panels as dialogs. SESI
may backport some bug fixes to newer builds of Houdini 14. If and when that
happens, we will make embedded panels work for those versions as well. 

## Apps with OTLs

The Houdini engine makes it easy to load application supplied OTLs. If you are writing an app which uses
OTLs, you can just drop them into a folder called **otls** and the Houdini engine
will automatically load them into your session:

<center>
![Houdini OTLs](images/otls_path.png)
</center>

You can then easily access your nodes via the usual Houdini methods.

**Warning!!** Please note that while the use of OTLs may be convenient, it is typically NOT
the right solution if you want to create nodes that persist in a scene. The reason for this is
because as soon as you have put an OTL in the scene, you have introduced a dependency between
that scene and the OTL code. Not only will you need to load the Shotgun Toolkit every time you load the scene, but you also need to carefully manage your code so that any updates to the code does not break
old OTLs being used in scenes.
