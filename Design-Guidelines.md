# Importing
As much as makes sense, workbenches should handle importing of purpose-specific data
* meshes on the mesh workbench
* FEM data on FEM
* Image data on Image
* gcode data on Path
* spreadsheet data on spreadsheet

File->Import for project level and widely supported formats
* collada
* iges
* step
* dxf
* dwg
* brep

# Exporting

As much as makes sense, workbenches should handle exporting

* meshes on the mesh workbench
* FEM data on FEM
* Image data on Image
* gcode data on Path
* spreadsheet data on spreadsheet

# Workbench Design
* Workbenches should add a single menu that corresponds to the workbench name.

# Toolbar items
* Follow color standard
* grouped by function.
* No more than n tools per toolbar
* tools should enable/disable appropriately rather than throw errors on inappropriate selection

Tree Items
Containers

# Task Panels
## Primary Buttons
Task Panels should always provide at least two buttons:
'ok' button commits the current configuration and closes the panel.
'cancel' closes the panel and reverts all changes to the state prior to opening the panel.  

Task Panels _may_ include an Apply button as well.  The apply button will apply the current configuration to the affected items and update the 3D view but _not_ close the task panel.

if the task panel has an apply button, no changes to any items should affect the 3D window until the apply button is pressed.

If the task panel does _not_ have an apply button, the 3D view should be updated as each property value is changed.  Actual update to the 3D should this be on value change or when the field loses focus??

