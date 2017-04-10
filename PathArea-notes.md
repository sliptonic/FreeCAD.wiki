# Background
PathArea is a wrapper for libarea.  libArea is an implementation of the clipper lib for polygon offsetting.
PathArea was written by user Realthunder.

## threads and links
Most discussion about the use of PathArea occurs in the [new era thread](https://forum.freecadweb.org/viewtopic.php?f=15&t=20273&sid=272563b63b0325028a1fd36526dac8d7)

An [older thread](https://forum.freecadweb.org/viewtopic.php?f=17&t=20083) predates it and might have some tidbits.

Realthunder also created a [topic for the Pull request](https://forum.freecadweb.org/viewtopic.php?f=27&t=20083&p=154713&hilit=460#p154713) which got some discussion.

The [original pull Request](https://github.com/FreeCAD/FreeCAD/pull/460) on github has some comments.

## Authoritative documentation on ClipperLib 

[Main Site](http://www.angusj.com/delphi/clipper/documentation/Docs/Units/ClipperLib/_Body.htm)

[types of booleans](https://goo.gl/Gj8RUu)

[fill type](https://goo.gl/5pYQQP)

[simplify pologons](https://goo.gl/Mh9XK1)  

[distance](https://goo.gl/jox3JY)

[ClipperOffset end type](https://goo.gl/tj7gkX)

[Round joint precision](https://goo.gl/4odfQh)

[Miter limit for joint type Miter](https://goo.gl/K8xX9h)


# Simple Samples

~~~
# This is the profiling job
import Path
profile = Path.Area(Offset=1,SectionCount=-1)
profile.add(workpiece.Shape)
Path.show(Path.fromShapes(profile.getShape()))
~~~

~~~
# This is the pocketing job
import Path
pocket = Path.Area(PocketMode=4,SectionCount=-1)
pocket.add((workpiece.Shape,model.Shape),op=1)
Path.show(Path.fromShapes(pocket.getShape()))
~~~


# Params helper

duplicate existing area object with params
~~~
new_area = Path.Area(**area.getParams())
~~~

# Logging

# workplane
workplane is optional.  If not set, Area will guess and use the top face parallel to XY plane.
Here's an easy way to set it to the XY plane itself.

~~~
area.setPlane(Part.makeCircle(10))
~~~

# Path Area

## fill type.
See https://goo.gl/5pYQQP",AREA_CLIPPER_FILL_TYPE))\


##  Deflection parameter 
#define AREA_PARAMS_DEFLECTION \
        "Deflection for non circular curve discretization. It also also used for\n"\
        "discretizing circular wires when you 'Explode' the shape for wire operations"))

## Base parameters 
    ((enum,fill,Fill,2,"Fill the output wires to make a face. \n"\
        "Auto means make a face if any of the children has a face.",(None)(Face)(Auto)))\   

 ((enum,coplanar,Coplanar,2,\
        "Specifies the way to check coplanar. 'Force' will discard non coplaner shapes,\n"\
        "but 'Check' only gives warning.",(None)(Check)(Force)))\

    ((bool,reorient,Reorient,true,\
        "Re-orient closed wires in wire only shapes so that inner wires become holes."))\


    ((bool,explode,Explode,false,\
        "If true, Area will explode the first shape into disconnected open edges, \n"\
        "with all curves discretized, so that later operations like 'Difference' \n"\
        "behave like wire cutting. Without exploding, 'Difference' in ClipperLib\n"\
        "behave like face cutting."))\


    ((enum,open_mode,OpenMode,0,\
        "Specify how to handle open wires. 'None' means combin without openeration.\n"\
        "'Edges' means separate to edges before Union. ClipperLib seems to have an.\n"\
        "urge to close open wires.",(None)(Union)(Edges)))\

#define AREA_PARAMS_FIT_ARCS \
    ((bool,fit_arcs,FitArcs,true,"Enable arc fitting"))


## libarea algorithm option parameters 

### tolerance
(long)  Point coincidence tolerance

### fit_arcs
(boolean) 

### Simplify
(boolean)        Simplify polygons after operation.  [ref](https://goo.gl/Mh9XK1)

### clean_distance
(long)  Clean polygon smaller than this distance. [ref](https://goo.gl/jox3JY)

### accuracy 
(long)  Arc fitting accuracy

### units
(long)  Scaling factor for conversion to inch

### min_arc_points
(int) Minimum segments for arc discretization

### max_arc_points
(int) Maximum segments for arc discretization

### clipper_scale
(long) ClipperLib operates on integers. This is the scale factor to convert



## Pocket parameters 

#define AREA_PARAMS_POCKET \
    ((enum,mode,PocketMode,0,"Selects the pocket toolpath pattern",(None)(ZigZag)(Offset)(Spiral)(ZigZagOffset)))\
	((double,tool_radius,ToolRadius,1.0,"Tool radius for pocketing"))\
	((double,extra_offset,PocketExtraOffset,0.0,"Extra offset for pocketing"))\
	((double,stepover,PocketStepover,0.0,"Cutter diameter to step over on each pass. If =0, use ToolRadius."))\
	((bool,from_center,FromCenter,true,"Start pocketing from center"))\
	((double,zig_angle,ZigAngle,45,"Zig angle in degree"))

#define AREA_PARAMS_POCKET_CONF \
    ((bool,thicken,Thicken,false,"Thicken the resulting wires with ToolRadius"))

/** Operation code */
#define AREA_PARAMS_OPCODE \
    ((enum,op,Operation,0,"Boolean operation.\n"\
        "For the first four operations, see https://goo.gl/Gj8RUu.\n"\
        "'Compound' means no operation, normally used to do Area.sortWires().",\
        (Union)(Difference)(Intersection)(Xor)(Compound)))

/** Offset parameters */
#define AREA_PARAMS_OFFSET \
    ((double,offset,Offset,0.0,"Offset value, positive for expansion, negative for shrinking"))\
    ((long,extra_pass,ExtraPass,0,"Number of extra offset pass to generate."))\
    ((double,stepover,Stepover,0.0,"Cutter diameter to step over on each pass. If =0, use Offset"))

#define AREA_PARAMS_SECTION_EXTRA \
    ((enum,mode,SectionMode,2,"Section offset coordinate mode.\n"\
        "'Absolute' means the absolute Z height to start section.\n"\
        "'BoundBox' means relative Z height to the bounding box of all the children shape. Only\n"\
        "positive value is allowed, which specifies the offset below the top Z of the bounding box.\n"\
        "Note that OCC has trouble getting the minimumi bounding box of some solids, particularly\n"\
        "those with non-planar surface.\n"\
        "'Workplane' means relative to workplane.",\
        (Absolute)(BoundBox)(Workplane)))

/** Section parameters */
#define AREA_PARAMS_SECTION \
    ((long,count,SectionCount,0,"Number of sections to generate. -1 means full sections."))\
    ((double,stepdown,Stepdown,1.0,"Step down distance for each section"))\
    ((double,offset,SectionOffset,0.0,"Offset for the first section"))\
    AREA_PARAMS_SECTION_EXTRA

#ifdef AREA_OFFSET_ALGO
#   define AREA_PARAMS_OFFSET_ALGO \
    ((enum,algo,Algo,0,"Offset algorithm type",(Clipper)(libarea)))
#else
#   define AREA_PARAMS_OFFSET_ALGO
#endif

/** Offset configuration parameters */
#define AREA_PARAMS_OFFSET_CONF \
    AREA_PARAMS_OFFSET_ALGO \
    ((enum2,join_type,JoinType,0,"ClipperOffset join type. \nSee https://goo.gl/4odfQh",\
        (Round)(Square)(Miter),(ClipperLib::JoinType,ClipperLib::jt)))\
    ((enum2,end_type,EndType,0,"\nClipperOffset end type. See https://goo.gl/tj7gkX",\
        (OpenRound)(ClosedPolygon)(ClosedLine)(OpenSquare)(OpenButt),(ClipperLib::EndType,ClipperLib::et)))\
    ((double,miter_limit,MiterLimit,2.0,"Miter limit for joint type Miter. See https://goo.gl/K8xX9h"))\
    ((double,round_precision,RoundPreceision,0.0,\
        "Round joint precision. If =0, it defaults to Accuracy. \nSee https://goo.gl/4odfQh"))

#define AREA_PARAMS_MIN_DIST \
    ((double, min_dist, MinDistance, 0.0, \
        "minimum distance for the generated new wires. Wires maybe broken if the\n"\
        "algorithm see fits. Set to zero to disable wire breaking."))

/** Area wire sorting parameters */
#define AREA_PARAMS_SORT \
    ((enum, sort_mode, SortMode, 1, "Wire sorting mode to optimize travel distance.\n"\
        "'2D5' explode shapes into wires, and groups the shapes by its plane. The 'start' position\n"\
        "chooses the first plane to start. The algorithm will then sort within the plane and then\n"\
        "move on to the next nearest plane.\n"\
        "'3D' makes no assumption of planarity. The sorting is done across 3D space\n",\
        (None)(2D5)(3D)))\
    AREA_PARAMS_MIN_DIST

/** Area path generation parameters */
#define AREA_PARAMS_PATH \
    AREA_PARAMS_SORT \
    ((double, threshold, RetractThreshold, 0.0,\
        "If two wire's end points are separated within this threshold, they are consider\n"\
        "as connected. You may want to set this to the tool diameter to keep the tool down."))\
    ((double, height, RetractHeight, 0.0,"Tool retraction absolute height"))\
    ((double, clearance, Clearance, 0.0,\
        "When return from last retraction, this gives the pause height relative to the Z\n"\
        "value of the next move"))\
    ((double,segmentation,Segmentation,0.0,\
        "Break long curves into segments of this length. One use case is for PCB autolevel,\n"\
        "so that more correction points can be inserted"))


# Docstring stuff:
setParam(key=value...): Set algorithm parameters. You can call getParamsDesc() to 
get a list of supported parameters and their descriptions.

* Tolerance(Precision::Confusion()): Point coincidence tolerance

* FitArcs(true): Enable arc fitting

* Simplify(false): Simplify polygons after operation. See https://goo.gl/Mh9XK1

* CleanDistance(0.0): Clean polygon smaller than this distance. See https://goo.gl/jox3JY

* Accuracy(0.01): Arc fitting accuracy

* Unit(1.0): Scaling factor for conversion to inch

* MinArcPoints(4): Minimum segments for arc discretization

* MaxArcPoints(100): Maximum segments for arc discretization

* ClipperScale(10000.0): ClipperLib operate on intergers. This is the scale factor to convert
floating points.

* Fill(2): 0=None,1=Face,2=Auto. Fill the output wires to make a face. 
Auto means make a face if any of the children has a face.

* Coplanar(2): 0=None,1=Check,2=Force. Specifies the way to check coplanar. 'Force' will discard non coplaner shapes,
but 'Check' only gives warning.

* Reorient(true): Re-orient closed wires in wire only shapes so that inner wires become holes.

* Explode(false): If true, Area will explode the first shape into disconnected open edges, 
with all curves discretized, so that later operations like 'Difference' 
behave like wire cutting. Without exploding, 'Difference' in ClipperLib
behave like face cutting.

* OpenMode(0): 0=None,1=Union,2=Edges. Specify how to handle open wires. 'None' means combin without openeration.
'Edges' means separate to edges before Union. ClipperLib seems to have an.
urge to close open wires.

* Deflection(0.01): Deflection for non circular curve discretization. It also also used for
discretizing circular wires when you 'Explode' the shape for wire operations

* SubjectFill(0): 0=NonZero,1=EvenOdd,2=Positive,3=Negative. ClipperLib subject fill type. 
See https://goo.gl/5pYQQP

* ClipFill(0): 0=NonZero,1=EvenOdd,2=Positive,3=Negative. ClipperLib clip fill type. 
See https://goo.gl/5pYQQP

* Offset(0.0): Offset value, positive for expansion, negative for shrinking

* ExtraPass(0): Number of extra offset pass to generate.

* Stepover(0.0): Cutter diameter to step over on each pass. If =0, use Offset

* JoinType(0): 0=Round,1=Square,2=Miter. ClipperOffset join type. 
See https://goo.gl/4odfQh

* EndType(0): 0=OpenRound,1=ClosedPolygon,2=ClosedLine,3=OpenSquare,4=OpenButt. 
ClipperOffset end type. See https://goo.gl/tj7gkX

* MiterLimit(2.0): Miter limit for joint type Miter. See https://goo.gl/K8xX9h

* RoundPreceision(0.0): Round joint precision. If =0, it defaults to Accuracy. 
See https://goo.gl/4odfQh

* PocketMode(0): 0=None,1=ZigZag,2=Offset,3=Spiral,4=ZigZagOffset. Selects the pocket toolpath pattern

* ToolRadius(1.0): Tool radius for pocketing

* PocketExtraOffset(0.0): Extra offset for pocketing

* PocketStepover(0.0): Cutter diameter to step over on each pass. If =0, use ToolRadius.

* FromCenter(true): Start pocketing from center

* ZigAngle(45): Zig angle in degree

* Thicken(false): Thicken the resulting wires with ToolRadius

* SectionCount(0): Number of sections to generate. -1 means full sections.

* Stepdown(1.0): Step down distance for each section

* SectionOffset(0.0): Offset for the first section

* SectionMode(2): 0=Absolute,1=BoundBox,2=Workplane. Section offset coordinate mode.
'Absolute' means the absolute Z height to start section.
'BoundBox' means relative Z height to the bounding box of all the children shape. Only
positive value is allowed, which specifies the offset below the top Z of the bounding box.
Note that OCC has trouble getting the minimumi bounding box of some solids, particularly
those with non-planar surface.
'Workplane' means relative to workplane.

Section Heights

makeSections( mode=2, heights=[], plane=None):
Make a list of area holding the sectioned children shapes on given heights

* mode(2): 0=Absolute,1=BoundBox,2=Workplane. Section offset coordinate mode.
'Absolute' means the absolute Z height to start section.
'BoundBox' means relative Z height to the bounding box of all the children shape. Only
positive value is allowed, which specifies the offset below the top Z of the bounding box.
Note that OCC has trouble getting the minimumi bounding box of some solids, particularly
those with non-planar surface.
'Workplane' means relative to workplane.

* heights ([]): a list of section heights, the meaning of the value is determined by 'mode'.
If not specified, the current SectionCount, and SectionOffset of this Area is used.

* plane (None): optional shape to specify a section plane. If not give, the current workplane
of this Area is used.

# Sorting Wires
sortWires(index=-1, count=0, start=Vector(), allow_break=False,  sort_mode=1, min_dist=0.0):
Returns a tuple (wires,end): sorted wires with minimized travel distance, and the endpoint
of the wires.

* index (-1): the index of the section. -1 means all sections. No effect on planar shape.

* count (0): the number of sections to return. <=0 means all sections starting from index.

* start (Vector()): a vector specifies the start point.

* sort_mode(1): 0=None,1=2D5,2=3D. Wire sorting mode to optimize travel distance.
'2D5' explode shapes into wires, and groups the shapes by its plane. The 'start' position
chooses the first plane to start. The algorithm will then sort within the plane and then
move on to the next nearest plane.
'3D' makes no assumption of planarity. The sorting is done across 3D space


* min_dist(0.0): minimum distance for the generated new wires. Wires maybe broken if the
algorithm see fits. Set to zero to disable wire breaking.


### 'Line' pocket mode. 
 To get unidirectional line pattern, you need to pass sort_mode=0 to Path.fromShapes, and use 'direction' to control the line direction.
