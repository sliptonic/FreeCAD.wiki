# Definitions
Tool:  A CNC tool.  Can be endmills, drills, lathe tools, probes, dragknife, etc

Tool Usage:  Tools can be used in different ways.  Most simply, you can vary the speed of the spindle turning an endmill and also the feed rate that the tool is moved through the material.  The feed/speed properties affect tool wear, surface quality, and how quickly the work can be accomplished.  It is not uncommon for the same tool to be used in different ways in the same job.  For example, One feed/speed combination might be used to rough out a part.  A second combination might be used for finishing.

Tool Library:  There are hundreds of thousands of different tools on the market today.  Users build up a collection of tools over time.  This collection, along with knowledge gained through experience, represent the library of available tools.  A subset of tools from this library will be chosen for specific jobs.

Tool Table (machine):  Machines, especially those with automatic toolchangers, often store a tool table.  This is a collection of tools which also identifies the location of the tool (sometimes called its pocket).  Tools in a tool table, have a tool id which is called out by gcode. A change of tool ID will cause a tool change event.

Even machines without toolchanges can make use of a tool table to store offset data. This can be used for automatic tool length compensation and side compensation.

Tool Properties (current)
Name  User defined string.
ToolType  endmill, drill, centerdrill, etc
Material HSS, Carbide, etc
Diameter
LengthOffset
CuttingEdgeAngle
CuttingEdgeHeight

(desired/future)
-URL
-other meta data (notes)
-linked dressup.  Use of a tool could automatically apply a dressup.

workflow
Desired Workflow
user interaction with FreeCAD/Path/Library

user selection of a tool for a job

user selection of a tool for a path

Border cases to consider

Future Direction

Compensation
East Coast 

West Coast 



