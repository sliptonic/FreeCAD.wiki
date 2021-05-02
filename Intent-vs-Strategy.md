# Intent, Strategies, and Operations
This page is an attempt to disambiguate ideas that are implied by the 'operation' concept in CAM systems like FreeCAD/Path.

# Definitions

## Intent
An intent encapsulates the machinists goal to perform a discrete unit of work which makes the stock more closely approximate the model. Very often the machinist has a specific tool in mind.

An intent is often related to a feature of the model but there is not always a 1:1 relationship.  For example the machinist might center drill, drill, and ream a hole.  Likewise, he might set up an operation to drill multiple holes at one time.

Examples:
* Use an endmill to clear a pocket area
* Use an endmill to profile around a feature
* Use an endmill to cut a shape from the surrounding stock
* us an endmill to make a circular hole
* Use a drill to make several circular holes
* Use a reamer to enlarge a hole

## Operation
An operation is a discrete unit of work within a job.

### Strategy
The strategy is the method employing a specific tool to achieve an intent. It is reasonable to assume the user may switch strategies while keeping everything else about an operation unchanged.

It takes as input:
1. Tool
2. Model
3. Stock
4. Selection

A user should be free to change strategy to produce a different(valid) toolpath but the change should not invalidate any of those four inputs.  e.g.  User may switch from Drilling a hole to a helical bore strategy

A strategy might have additional configuration options unique to it. e.g. a pocketing op might have zigzag and offset patterns.

### Path Generator
The specific code that takes input geometry and produces a toolpath. Path Generators are not a user-space concept. They exist for code modularity and reuse only

## Geometry
Operations work on the model or parts of the model.

### User Selection
What the user selects from the model to communicate intent

### InputGeometry
The shape which is the input to the path generator. The BaseGeometry may be either material to remove or material to avoid depending on the operation context.  For example, the BaseGeometry of a pocket will be the material the user wants to remove but the BaseGeometry of a Profile might be the entire model. The BaseGeometry inherently includes:

#### RemovedShape
The shape of the material successfully removed by an operation.

#### RemainderShape
The shape of the material left over after an operation has completed. It is material the user wished to remove but which the operation was not able to remove.


This section describes user intent as commonly described by 'operations'  It's broken into machining types for clarity.

Lampert Types:
<ul>
<li>VC -- Volume Clearing</li>
<li>LF -- Line Following</li>
<li>S -- Spot</li>
</ul>

# milling (2D, 2.5D, 3D, 4th axis)
| intent                                               | Strategies                                                              | Lampert Type |
| --                                                   | --                                                                      | --           |
| remove stock to model top                            | <ul><li>adaptive</li><li>zigzag</li><li>offset</li></ul>                | VC           |
| plane the top of a feature                           | <ul><li>adaptive</li><li>zigzag</li><li>offset</li></ul>                | VC           |
| cut around a feature                                 | <ul><li>profile</li><li>aligned knife cutting</li></ul>                 | LF           |
| cut around a negative feature                        | <ul><li>profile</li><li>aligned knife cutting</li></ul>                 | LF           |
| cut model from surrounding stock                     | <ul><li>profile</li><li>aligned knife cutting</li></ul>                 | LF           |
| clear material out of negative feature ("pocketing") | <ul><li>adaptive</li><li>zigzag</li><li>offset</li></ul>                | VC           |
| deburr a raw edge                                    |                                                                         | LF           |
| Create a drilling 'dimple'                           | <ul><li>spot-drill</li></ul>                                            | S            |
| create a circular hole                               | <ul><li>drill</li><li>helical milling</li><li>annular cutting</li></ul> | S            |
| enlarge/refine a circular hole                       | <ul><li>bore</li><li>ream</li></ul>                                     | S            |
| create a recess for a bolt head                      | <ul><li>countersink</li><li>counterbore</li></ul>                       | S            |
| engrave text or pattern                              | <ul><li>engraving</li><li>v-carving (centerline)</li></ul>              | LF           |
| Shape an edge                                        | <ul><li>chamfer</li><li>fillet</li><li>profile</li></ul>                | LF           |
| cut a slot                                           | <ul><li>adaptive</li><li>straightline</li></ul>                         | LF, VC       |
| cut a slot on the side of the model                  | <ul><li>slitting saw</li></ul>                                          | LF, VC       |
| create a shaped hole                                 | <ul><li>profile</li><li>pocket</li><li>broach</li></ul>                 | S            |
| mill a thread (internal)                             | <ul><li>tapping</li><li>threadmilling</li></ul>                         | LF, S        |
| mill a thread (external)                             | <ul><li>threadmilling</li></ul>                                         | LF           |
| 3d roughing                                          | <ul><li>dropcutter</li><li>waterline</li></ul>                          | VC           |
| 3d surfacing                                         | <ul><li>dropcutter</li><li>waterline</li></ul>                          | VC           |
| Plunge Milling                                       |                                                                         | VC           |
| Apply a pattern to a surface                         | <ul><li>pattern fill</li><li>raster</li><li>jeweling</li></ul>          | VC           |
| Surface Probing                                      |                                                                         | VC           |
| Corner clearing                                      | <ul><li>pencil</li><li>profile</li><li>broaching</li></ul>              | LF, ?        |


# Lathe
|intent | Strategies | Lampert Type|
| -- | -- | -- |
|Reduce stock to model diameter| | VC |
|Face the stock end to make it square| | VC |
| Create a drilling 'dimple' |<ul><li>spot-drill</li><li>center-drill</li></ul>  | S |
|Drill the center of the stock| | S |
|Turn the profile of the model| | VC, LF |
|Part the model from the stock| | LF |
|Turn an outside thread| | LF |
|Turn an inside thread| | LF |
|Knurl the surface| | LF |
|Apply a with a shape-forming tool| | LF |




## Remove Stock to Model Top
![](https://i.imgur.com/7iD4KoM.png)

The user intends to thin the stock down to an initial working height. At this point, the user is probably more focused on preparing the stock rather than completing the model.  Planing can often use large diameter cutters so entry move modifications are critical.

Modifications: Entry methods

Selection:  NONE

* May have step-downs
* uses stock boundaries
* Start Depth = Stock Z-Max
* Bottom = Model Z-max

## Plane the top of a feature
![](https://i.imgur.com/NC0LLbV.png)
The user wants to finish the top surface of a feature.  The feature may not be the tallest part of the model. The chosen tool may be a large fly-cutter without plunge ability so entry methods are likely

Selection: Face(s), Edge(s)
Modifications: Entry methods

* May have step-downs
* Uses feature boundaries
* Start Depth = ??
* Bottom = Feature Z-max

## Cut Model from surrounding stock
![](https://i.imgur.com/6DGXu3r.png)

Removing material is almost incidental. The user's goal is to cut the part from the surrounding material. This is often the last operation in a 2D job so surface finish is to be considered.  Roll-on/off and other entry/exit methods likely.  Holding tags probable. Dogbones possible.

Selection: None
Modifications: Dogbones, Holding tags, Entry methods

* Uses Model perimeter
* Uses step-downs

## Edge Feature Clearing
![](https://i.imgur.com/JVy5Dpa.png)

The user wants to remove material from an edge void by reducing it to chips. 

Selection: Face(s), Edge(s)
Modifications: Entry methods

* Uses model and stock and selection to correctly identify the material to be removed
* Uses step-downs

## Edge Feature Profile
![](https://i.imgur.com/hHq8RKv.png)

The user wants to remove material from an edge void by cutting around the void shape. The main piece of material removed will come away intact rather than in chips. 

Selection: Face(s), Edge(s)
Modifications: Entry methods

* Uses model and stock and selection to correctly identify the material to be removed
* Uses step-downs




Job Types
2D. XY movement and spindle on/off   (eg laser, waterjet, plasma)
3D  XYZ movment.  Includes both traditional 2.5D cuts and 3D surfacing
45I 4th and 5th axis indexed cutting.  3D + indexed AB rotations.
Lathe


User Selections
(F)ace
(E) Edge or Line
(W)wire
(WL) Wire Loop
(FL) Face Loop
(S)olids
(C)ircular Edge/Face
c(Y)lindrical Face
*A number preceding a selection indicates count


| Op              | Strategy        | job type  | Input Geometry | solid selection | face selection | Edge Selection |
|-----------------|-----------------|-----------|----------------|-----------------|----------------|----------------|
| Volume Removal  |                 | 3D/4A     |                |                 |                |                |
|                 | Adaptive        |           | solid          | N               | Y              | Y              |
|                 | Pattern Pocket  |           | solid          | F/WL/FL         |                |                |
|                 | Vcarve          |           | solid          | F/WL/FL         |                |                |
|                 | Waterline       |           | solid          | F/WL/FL         |                |                |
|                 | Dropcutter      |           | solid          | F/WL/FL         |                |                |
|                 | PlungeMill      |           | solid          | F/WL/FL         |                |                |
|                 |                 |           |                |                 |                |                |
| Face Decoration |                 | 2D/3D/45I |                |                 |                |                |
|                 | Pattern fill    |           | Face           | F/WL            |                |                |
|                 | Jewel           |           | Face           | F/WL            |                |                |
|                 | Engrave         |           | Face & wire(s) | F & W           |                |                |
|                 | Data Engrave    |           | Face           | F               |                |                |
|                 |                 |           |                |                 |                |                |
| Profile         |                 | 2D/3D/45I |                |                 |                |                |
|                 | Profile         |           | Wire           | F/S/W           |                |                |
|                 | Aligned knife   |           | Wire           | F/S/W           |                |                |
|                 | Deburr          |           | Wire           | F/W             |                |                |
|                 |                 |           |                |                 |                |                |
| Pencil          |                 | 3D/45I    |                |                 |                |                |
|                 | Pencil          |           | wire           | F/W             |                |                |
|                 |                 |           |                |                 |                |                |
| CircularHole    |                 | 3D/45I    |                |                 |                |                |
|                 | Drill           |           | Edge           | C/Y             |                |                |
|                 | Bore            |           | Edge           | C/Y             |                |                |
|                 | Helix           |           | Edge           | C/Y             |                |                |
|                 | counterbore     |           | Edge           | C/Y             |                |                |
|                 | annular         |           | Edge           | C/Y             |                |                |
|                 | thread          |           | Edge           | C/Y             |                |                |
|                 | Ream            |           | Edge           | C/Y             |                |                |
|                 |                 |           |                |                 |                |                |
| Slot            | slot            | 2D/3D/45I | Edge           | F/2E/2F         |                |                |
|                 |                 |           |                |                 |                |                |
| Chamfer         | Chamfer         | 3D/45I    | Edge           | F               |                |                |
|                 |                 |           |                |                 |                |                |
| Stop            |                 | any       | None           | None            |                |                |
| Custom          |                 | any       | None           | None            |                |                |
| Comment         |                 | any       | None           | None            |                |                |
| Probe           | Probe           | 3D/45I    | Face           | F/WL            |                |                |
|                 |                 |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
| Lathe Center    |                 | Lathe     |                |                 |                |                |
|                 | Center Drill    |           |                |                 |                |                |
|                 | Drill           |           |                |                 |                |                |
|                 | Ream            |           |                |                 |                |                |
|                 | Tap             |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
| Lathe Bore      |                 | Lathe     |                |                 |                |                |
|                 | Internal Thread |           |                |                 |                |                |
|                 | Bore            |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
| Lathe contour   |                 | Lathe     |                |                 |                |                |
|                 | Rough           |           |                |                 |                |                |
|                 | Finish          |           |                |                 |                |                |
|                 | External thread |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
| Lathe Face      |                 |           |                |                 |                |                |
|                 | Trepan          |           |                |                 |                |                |
|                 | Face            |           |                |                 |                |                |
|                 | Deburr          |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
| Lathe Parting   |                 | Lathe     |                |                 |                |                |
|                 | Part            |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |
|                 |                 |           |                |                 |                |                |


