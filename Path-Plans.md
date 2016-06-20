Here I'll dump some thoughts about future development of Path.  Mostly this is just draft ideas for things that need to be discussed on the forum.  Take it all with a grain of salt.


## Workflow:
1) User launches workbench.

2) user creates 'project'



## The _Project_ Node:  
'Project' is misleading and an overused term.  Need something more specific to describe what this is. 'cnctask', 'setup', 'job', 'procedure' are possibilities.  Fusion360 uses the term 'setup'.  This is good because a single part might require multiple setups if different faces are being milled.

It should be possible to create multiple _projects_ in a single FreeCAD file.  

The _project_ should have a 1:1 relationship with the thing being worked on (base geometry).  

The _project_ should have a 1:1 relationship with a stock object


## The Stock object:
This should just be another solid or a copy of that solid.  When used as a Path stock, the visibility should change to be mostly transparent so the base object and paths can be seen.

It should be optional.  By default, the stock object is derived from the base object bounding box. 

It should have orientation aligned to machine coordinate system

It should have material properties.


## The Tool Table  (Tool Library).

I want to stop talking about a 'tool table' which is related to a machine and instead talk about a 'tool library'  A tool library is just a collection of tools that the user has which are used in one or more projects.

The new tool library has a couple important features:

1) It persists between FreeCAD projects.  It isn't tied to an individual file like the current Tool Table.  It's more like a user preference in that regard but I think it should be stored as a separate file since the compilation of the tool library represents a significant amount of work and users will want to back it up.  A simple XML file in the .freecad directory or user macro folder is sufficient.

2) New tool library splits to the dialog into two: tool list has the list of tools with any structure we allow users to create.  And tool add dialog for creating new tools.  Both of these will likely get additional features over time.  The Tool add dialog will have at least a rudimentary graphic representation of tool geometry.

3) Tools are added to a Path project directly from the tool library.  Doing so creates a tool controller object in the tree.

4) A custom viewprovider for a toolcontroller.  By default, the tool is not visible.  When the tool is selected in the tree, A model of the tool is visible in the scene at the first gcode move position.  A cylindrical end-mill can be shown as a cylinder of appropriate diameter and length.  A ball-end mill can be shown as a cylinder+sphere.  Only cylinder is needed for first draft.  Additional shapes can be added later.

A very cool feature would be to allow the display of the simulated tool by selecting a line of gcode in the inspect window.  This would position the tool in the scene at the corresponding position.

 



