# Job Definition and control

## Job Types
User selects when creating job.  Equivalent to selecting a machine type.  (Lathe, mill, 4th axis)  
The type of job drives which operations & dressups are allowed or appropriate.

## Work Coordinate Systems
G54 is the default WCS in most controllers.  We currently post-process jobs for the G54 system only.  However, it is possible to set up multiple WCS in a job and make more than one part at at time.  Postprocessing would copy the gcode for each WCS in optional ways:

* (Order by WCS) Do all operations and tool changes in one WCS, then switch WCS and repeat
* (Order by tool) Do all operations possible in first WCS with the current tool. Switch WCS and repeat. After last WCS, change tool, return to first WCS and do all ops with that tool.  Etc. 
* (order by op) Do first operation in first WCS, first op in second WCS, second op in first WCS, second op in second WCS, etc.

https://www.youtube.com/watch?v=-Qtvj5iM_VI


## Multi-spindle programming.  
More and more commercial systems have multiple independent spindles.  The spindles can simultaneously execute different work in different parts of the stock or can be execute identical work.  
(RESEARCHING)

# Tool Definition.

## Tool Properties
As of Sept 2018 we only use Diameter (D) in any calculation.
We could use cutting edge height (H) to compare against step-down.  

~~At a minimum, we should add a shape selector that has options for Ball, Cylinder, and Bull/Toroidal cutters. These are the cutter shapes that OCL uses and it DOES take them into account when doing the waterline and dropcutter calculations.~~

Need to add flute count and chipload properties

At the other extreme, is attempting to achieve some kind of ISO compliance.  The standards for this are huge and not easily available.  It's one of those 'standards' you have to pay $$ for.

## Improved Library Manager
A better GUI for creating TCs, importing and exporting,  Sorting tools. etc

# Operations

## Better selection tools.  We should find a way to show the removal shape like a 'ghost' and show it while the user is building the base geometry.

## Milling
### slotting operation
This is partly addressed now with toroidal and extension.  What's left?

### V-Carving
Now with openvoronoi available, medial-line and v-carve engraving is possible.

### REST milling
Use the shape calculated from the simulation to produce a subsequent toolpath that only addresses remaining material.

### Probe Surface Compensation
Probe a surface and build a depth-map.  then use the depth map to modify an existing operation.  Operation + dressup.

### Broaching
Broaching is used to cut square holes and corners.  For corners, The idea is to push a cutter up and down in Z while moving into the corner from the cleared area.  For holes, a rotary broach is usually used.  

### Thread Milling
Thread milling creates a helical thread either inside or outside a cylindrical shape using a shape cutter (thread mill)  The spindle spins at cutting speed while descending a helix corresponding to the thread pitch and diameter

## Lathe

### Turning
### Boring
### Facing
### Threading

## 4th Axis Milling
### Roughing carve.
OpenCamlib Drop cutter uses the tool shape.  So a 4th axis carve should be possible. This would rotate the part through a number of steps and do a drop cutter operation along each one.

# Post Processing
## Refactor post-processing
Make it easier to write new posts.

# Miscellaneous Tools and UI improvements

## Partial Loop Selection
Allow user to select two non-connected edges in a loop.  The tool will complete the chain-select going clockwise. This is an feature improvement to the the existing loop select tool

## Feed/speed calculator?
Suggest Feed / Speed given IPT/chipload 

## Custom Super-Operations
Let user specify that an operation + Dressup(s) can be stored and applied as a unit.

## No-Go zones
User should be able to specify areas to avoid where clamps and other obstructions exist.

## automatic helper objects for edge features
User should be able to select an arbitrary set of faces and edges to identify void 'features' for clearing and profiling 

## Disabled Operations should have an icon overlay - big red X

## a command and keyboard equivalent should exist to toggle operation active

