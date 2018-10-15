# Intent & Strategies
This page is an attempt to separate two ideas that are bound up in the 'operation' idea common in CAM systems. The operation usually implies both user intent as well as the strategy  employed to achieve that intent.  Here, we'll try to separate them.

## Definitions (working)

### Intent
An intent encapsulates the machinists goal to use a specific tool to achieve a specific result

Examples:
* Use an endmill to clear a pocket area
* Use an endmill to profile around a feature
* Use an endmill to cut a shape from the surrounding stock
* us an endmill to make a circular hole
* Use a drill to make a circular hole

### Strategy
A strategy is a method employed to achieve an intent.  It takes as input:
1. Intent
   1.1 Tool
2. Model
3. Stock
4. Selection

### removalshape
The removalshape is the representation of the material to be removed given a stock, model, and selection, and intent.  If the user selects a face from the model, the removalshape will be different for a pocketing intent vs a profiling intent.



Changing strategy should produce a different(valid) toolpath but should not invalidate any of those four 

This section describes user intent.  It says nothing about _how_ the tool moves only which material the user intends to remove or what outcome the user intends to achieve.


# milling
|intent | Strategies |
| -- | -- |
| remove stock to model top | <ul><li>adaptive</li><li>zigzag</li><li>offset</li></ul> |
| plane the top of a feature | <ul><li>adaptive</li><li>zigzag</li><li>offset</li></ul> |
| cut around a feature |
| cut around a negative feature |
| cut model from surrounding stock |
| clear material out of negative feature ("pocketing") |
| debur a raw edge |
| center-drill/spot-drill a hole |
| drill a hole|
| bore a hole |
| ream a hole |
| engrave a shape |
| form a chamfer/fillet |
| cut a slot |
| broach a hole |
| broach a corner |
| mill a thread (internal) |
| mill a thread (external) |
| 3d roughing |
| 3d surfacing |
| v-carve / centerline engraving |


# Lathe
|intent | Strategies |
| -- | -- |
|Reduce stock to model diameter|
|Face the stock end to make it square|
|Center/Spot drill the end of the stock|
|Drill the center of the stock|
|Turn the profile of the model|
|Part the model from the stock|
|Turn an outside thread|
|Turn an inside thread|
|Knurl the surface|
|Apply a shape-forming tool|

# 4th Axis
|intent | Strategies |
| -- | -- |
|Mill a profile|
|Engrave a shape|

# 2D Machine (laser, plasma, waterjet)
|intent | Strategies |
| -- | -- |
|Cut around a feature |
|Cut Model from surrounding stock|
|Engrave a shape|
|Raster a shape|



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