# Intent
This section describes user intent.  It says nothing about _how_ the tool moves only which material the user intends to remove or what outcome the user intends to achieve.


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