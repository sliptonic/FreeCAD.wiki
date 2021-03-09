# Intent & Strategies
This page is an attempt to separate two ideas that are bound up in the 'operation' idea common in CAM systems. The operation usually implies both user intent as well as the strategy  employed to achieve that intent.  Here, we'll try to separate them.

## Definitions (working)

### Intent
An intent encapsulates the machinists goal to perform some piece of work which makes the stock more closely approximate the model. Very often the machinist has a specific tool in mind but some intents can be satisfied with multiple strategies.

Examples:
* Use an endmill to clear a pocket area
* Use an endmill to profile around a feature
* Use an endmill to cut a shape from the surrounding stock
* us an endmill to make a circular hole
* Use a drill to make a circular hole

### Strategy
A strategy is a method employing a specific tool to achieve an intent.  It takes as input:
1. Intent
2. Tool
3. Model
4. Stock
5. Selection

A user should be free to change strategy to produce a different(valid) toolpath but the change should not invalidate any of those four inputs.

This section describes user intent as commonly described by 'operations'  It's broken into machining types for clarity.

Lampert Types:
<ul>
<li>VC -- Volume Clearing</li>
<li>LF -- Line Following</li>
<li>S -- Spot</li>
</ul>

# milling (2D, 2.5D, 3D, 4th axis)
|intent | Strategies | Lampert Type|
| -- | -- | -- |
| remove stock to model top | <ul><li>adaptive</li><li>zigzag</li><li>offset</li></ul> | VC |
| plane the top of a feature | <ul><li>adaptive</li><li>zigzag</li><li>offset</li></ul> |VC |
| cut around a feature |<ul><li>profile</li><li>aligned knife cutting</li></ul> | LF |
| cut around a negative feature |<ul><li>profile</li><li>aligned knife cutting</li></ul> | LF |
| cut model from surrounding stock |<ul><li>profile</li><li>aligned knife cutting</li></ul> | LF |
| clear material out of negative feature ("pocketing") |<ul><li>adaptive</li><li>zigzag</li><li>offset</li></ul>  | VC |
| deburr a raw edge | | LF |
| Create a drilling 'dimple' |<ul><li>spot-drill</li></ul>  | S |
| create a circular hole |<ul><li>drill</li><li>helical milling</li><li>annular cutting</li></ul>  | S |
| enlarge/refine a circular hole |<ul><li>bore</li><li>ream</li></ul>  | S |
| create a recess for a bolt head |<ul><li>countersink</li><li>counterbore</li></ul>  | S |
| engrave text or pattern |<ul><li>engraving</li><li>v-carving (centerline)</li></ul> | LF |
| Shape an edge |<ul><li>chamfer</li><li>fillet</li><li>profile</li></ul> | LF |
| cut a slot | <ul><li>adaptive</li><li>straightline</li></ul> | LF, VC |
| cut a slot on the side of the model | <ul><li>slitting saw</li></ul> | LF, VC |
| create a shaped hole |<ul><li>profile</li><li>pocket</li><li>broach</li></ul> | S |
| mill a thread (internal) |<ul><li>tapping</li><li>threadmilling</li></ul>  | LF, S |
| mill a thread (external) |<ul><li>threadmilling</li></ul>  | LF |
| 3d roughing |<ul><li>dropcutter</li><li>waterline</li></ul> | VC |
| 3d surfacing |<ul><li>dropcutter</li><li>waterline</li></ul> | VC |
| Plunge Milling | | VC |
| Apply a pattern to a surface |<ul><li>pattern fill</li><li>raster</li><li>jeweling</li></ul>  | VC |
| Surface Probing | | VC |
| Corner clearing| <ul><li>pencil</li><li>profile</li><li>broaching</li></ul> | LF, ? |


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

# Strategy