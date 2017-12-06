# About Dressups

Dressups are used to modify another path. When applied, they appear in the document tree like other operations with the original operation nested underneath.  

Like other operations, Dressups can have their own properties and task panels.  The modifications they make to a path can be as simple or as complex as desired.

## Why Would You Use a Dressup.
Most of the time, Dressups are used to account for 'real world' limitations of tools or machines.  For example, we use a Contour operation to cut out a shape from the surrounding stock.  The path required to do this is simply the silhouette of the part model.  However, in the real world, the stock material is clamped to the machine bed and when the contour is complete, the part will be cut loose.  This can be dangerous or damaging to the part.  To correct this problem, we leave behind a small amount of material to hold the part in place.  This is a 'holding tag'.  Holding tags aren't always needed -- it depends on the cutting process -- so we relegate this functionality to a dressup.

## How do you write a dressup.
A dressup is like any other FreeCAD Python Feature  https://www.freecadweb.org/wiki/Scripted_objects

The dressup should implement three classes:
### The dressup object:
This has all the logic and properties of the dressup.  It should have an execute() function which actually does the work.  The execute() will be automatically called on recompute if the underlying path changes.

### The Dressup ViewProvider:
This provides the path visualization.  In most cases, you can simply copy this from another dressup and use it unmodified.

### The Command:
The command class gets registered in the GUI and provides the mechanism to apply your dressup to another path.
It should implement the Activated() function.  
Again, it's best to study the existing dressups for examples.

## Naming Convention.
All Path dressups should be placed in the /Mod/Path/PathScripts directory.   
The name should follow the convention of PathDressup<Description>.py  

## Other
If you are submitting your dressup for inclusion in the Path workbench:
Modify /src/Mod/Path/InitGui.py  and add an import line for the Dressup (and DressupGui if you have one)
add the command class name to the dressupcmdlist

Modify /src/Mod/Path/CMakeLists.txt and add the filesnames so they are copied over during the build/install process



 



