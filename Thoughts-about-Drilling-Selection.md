## Assumptions
Some assumptions to keep in mind working on drilling:
Operation base geometry can be either 3D solid or 2D sketch/draft or imported DXF data.
Geometry might have several different sizes describedAu
Geometry might contain large (100s+) of holes.
The user might wish to drill with a size other than the diameter of the hole (center drill/pre-drill)
The user might wish to identify a location that is NOT part of the base geometry to pre-drill an entry point.


## Automatic Selection
We want the selection of drilling locations to be as simple and fool-proof as possible.  The automatic selection algorithm needs to take into account many things about the Job base object and the features to drill

### 3D Solid
Take the 2D projection of the job base aligned with the Z axis of the machine
Find all interior closed wires that are Part::Circle

### 2D sketch objects (sketch, arch panel cut, arch panel sheet)



