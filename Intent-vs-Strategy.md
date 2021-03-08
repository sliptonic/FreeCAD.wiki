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
2. Tool
3. Model
4. Stock
5. Selection

A user should be free to change strategy to produce a different(valid) toolpath but the change should not invalidate any of those four inputs.

This section describes user intent as commonly described by 'operations'  It's broken into machining types for clarity.
Lampert Types:
 VC -- Volume Clearing
 LF -- Line Following
 S -- Spot

# milling
|intent | Strategies | Lampert Type|
| -- | -- | -- |
| remove stock to model top | <ul><li>adaptive</li><li>zigzag</li><li>offset</li></ul> | VC |
| plane the top of a feature | <ul><li>adaptive</li><li>zigzag</li><li>offset</li></ul> |VC |
| cut around a feature | | LF |
| cut around a negative feature | | LF |
| cut model from surrounding stock | | LF |
| clear material out of negative feature ("pocketing") | | VC |
| debur a raw edge | | LF |
| center-drill/spot-drill a hole | | S |
| drill a hole |  | S |
| bore a hole | | S |
| ream a hole | | S |
| engrave a shape | | LF |
| form a chamfer/fillet | | LF |
| cut a slot | | LF |
| broach a hole | | S |
| broach a corner | | LF |
| mill a thread (internal) | | LF |
| mill a thread (external) | | LF |
| 3d roughing |<ul><li>dropcutter</li><li>waterline</li></ul> | VC |
| 3d surfacing |<ul><li>dropcutter</li><li>waterline</li></ul> | VC |
| v-carve / centerline engraving | | VC |


# Lathe
|intent | Strategies | Lampert Type|
| -- | -- | -- |
|Reduce stock to model diameter| | VC |
|Face the stock end to make it square| | VC |
|Center/Spot drill the end of the stock| | S |
|Drill the center of the stock| | S |
|Turn the profile of the model| | LF |
|Part the model from the stock| | LF |
|Turn an outside thread| | LF |
|Turn an inside thread| | LF |
|Knurl the surface| | LF |
|Apply a shape-forming tool| | LF |

# 4th Axis
|intent | Strategies | Lampert Type|
| -- | -- | -- |
|Mill a profile| | LF |
|Engrave a shape| | LF |

# 2D Machine (laser, plasma, waterjet)
|intent | Strategies | Lampert Type|
| -- | -- | -- |
|Cut around a feature | | LF |
|Cut Model from surrounding stock| | LF |
|Engrave a shape| | LF |
|Raster a shape| | ? |
|Pattern Fill| | VC |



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