# Background

## threads and links
* [Primary Discussion thread](https://forum.freecadweb.org/viewtopic.php?f=15&t=20273&sid=272563b63b0325028a1fd36526dac8d7)
* [older.  Some info](https://forum.freecadweb.org/viewtopic.php?f=17&t=20083)

* [original pull Request](https://github.com/FreeCAD/FreeCAD/pull/460)

* [ClipperLib docs](http://www.angusj.com/delphi/clipper/documentation/Docs/Units/ClipperLib/_Body.htm)
# clipper docs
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


# Logging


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



