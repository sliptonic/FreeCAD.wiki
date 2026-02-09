[🏠 Home](Home.md) | [📋 Current State](Current-State/README.md) | [📖 API Reference](PathArea-API-Reference.md)

---

# How does post processing work...really.

[What exactly is “post processing”?](#what-exactly-is-“post-processing”?)

[Structure of a Gcode Program (FreeCAD’s opinionated view)](#structure-of-a-gcode-program-\(freecad’s-opinionated-view\))

[Machine and Postprocessor Configuration](#machine-and-postprocessor-configuration)

[Machine Configuration](#machine-configuration)

[User Preferences](#user-preferences)

[Job Configuration](#job-configuration)

[Custom Postprocessors](#custom-postprocessors)

[Options selected at postprocessing time.](#options-selected-at-postprocessing-time.)

[Stages of Postprocessing](#stages-of-postprocessing)

[Stage 0: Configuration](#stage-0:-configuration)

[Stage 1: Ordering](#stage-1:-ordering)

[Stage 2: Command Expansion](#stage-2:-command-expansion)

[Stage 3: Command Conversion](#stage-3:-command-conversion)

[Stage 4: Filter and optimize](#stage-4:-filter-and-optimize)

[Stage 5: Write to disk](#stage-5:-write-to-disk)

[What happens when you push the button?](#what-happens-when-you-push-the-button?)

[Post Processor Structure](#post-processor-structure)

[Tests](#tests)

[Invoking Post Processing from a script](#invoking-post-processing-from-a-script)

[Relationship to CAM\_Sanity](#relationship-to-cam_sanity)

# What exactly *is* “post processing”? {#what-exactly-is-“post-processing”?}

A CAM job is more than a container of operations and tools.  It encodes the CAM programmer’s intention for the manufacturing of the part. A few of the things implied in the job are:

* The stock size and material  
* The part orientation and placement relative to an origin point  
* The tools to be used and how we will refer to them.  
* The feed rate and spindle speed of those tools  
* The order of operations  
* Where the tool will move in space for each operation  
* Which coordinate systems on the machine (fixtures) will be used.  
* How the final output should be formatted

While this list is extensive, it is not complete.  Many things can’t be known by the CAM system and must be determined later.  Some of these are:

* Exactly which machine to use  
* The length of the tool from the spindle nose  
* How the fixtures relate to one another and the machine’s coordinate system  
* The specific gcode dialect required by the machine  
* Where the tool is positioned at the beginning  
* How tool changes are executed

*Post-processing is the act of converting the CAM Job(s) into gcode program(s) that can execute on a machine.* 

#  Structure of a Gcode Program (FreeCAD’s opinionated view) {#structure-of-a-gcode-program-(freecad’s-opinionated-view)}

Gcode is an old standard. The actual program can be structured many different ways.  In FreeCAD conversation, we shall refer to different parts of a gcode program like this.

Our postprocessing system aims to reliably and predictably construct programs that follow this format.

1) SAFETY BLOCK  
2) HEADER  
   3) This is COMMENT ONLY.    
   4) Includes information for the operator to understand context.  
5) PREAMBLE  
   6) Active commands to establish a machine safe known condition.   
   7) Applies across the entire gcode file  
   8) With POSTAMBLE, brackets the body  
9) JOB(s)  
   10) PREJOB block  
   11) BODY SECTIONS  
      1) TOOLCHANGE(s)  
         1) PRE BLOCK  
         2) Gcode  
         3) POST blocks  
      2) FIXTURE(S)  
         1) PRE BLOCK  
         2) Gcode  
         3) POST blocks  
      3) OPERATION(s)  
         1) PRE BLOCK  
         2) Gcode  
         3) POST blocks  
      4) ROTARY  
         1) PRE BLOCK  
         2) Gcode  
         3) POST blocks  
   12) POSTJOB block  
13) POSTAMBLE  
   14) Gcode to safe the machine  
   15) Gcode to exit program  
16) FOOTER  
   17) Comment only

# Machine and Postprocessor Configuration  {#machine-and-postprocessor-configuration}

Post-processing is already complicated but it gets worse. There are many different types of machines and machine controllers on the market.  Some have been in active use for decades and new ones are being built every day.  Each machine, in production, may have features that necessitate unique gcode output. It is vital that the end user be able to customize how the final output is produced.  This is a big challenge and requires us to strike a careful balance.

We need a system that is:

* Simple enough for a novice user to customize for common changes  
* Powerful enough to handle complex tasks that occur in professional settings.  
* Flexible enough to handle virtually any kind of CNC machine or control  
* Fast, reliable, and predictable  
* Scriptable  
* Understandable enough for the general community to contribute  
* Maintainable and extensible by the development community

To accomplish this, we allow customization at several levels

1. Machine configuration  
2. User preferences  
3. Job configuration  
4. Custom postprocessors  
5. Options selected at post processing time.

## Machine Configuration {#machine-configuration}

Most users will interact with a small number of machines regularly.  For hobbyists, this number is probably one.  For small and medium sized shops, the number is still small, perhaps less than ten.  
Machine configuration has implications beyond post-processing.  Configuration details include:

* settings that will apply to ALL jobs generated for the machine.   
* Selecting which postprocessing script is used to convert FreeCAD Path.Commands into formatted gcode.  
* Selecting how Path commands will be handled.    
  * Arc splitting  
  * Canned cycle expansion, etc.  
* Configuring how gcode will be output.  
  * Line numbering  
  * Precision  
  * Etc

## User Preferences {#user-preferences}

User preferences have limited impact on postprocessing

* Default location to write output  
* Postprocessors available during machine configuration

## Job Configuration {#job-configuration}

* The main configuration point in the job is to select the target machine from the list of configured machines available.   
* Job configuration is streamlined with the use of job templates.

## Custom Postprocessors {#custom-postprocessors}

We strive to make the base postprocessor system flexible and configurable to meet most needs.  
Occasionally, a machine may have features that are not generally applicable.  These are implemented in postprocessor classes that inherit from the base postprocessor and extend it.

Creation of a custom postprocessor should be rare.  

## Options selected at postprocessing time. {#options-selected-at-postprocessing-time.}

The UI should be flexible to allow the user to override key settings without redefining the machine or job.  The options should apply only to the job(s) currently being postprocessed.

# Stages of Postprocessing  {#stages-of-postprocessing}

Postprocessing goes through clear stages. 

1. Stage 0 \- Configuration  
   * Create a configuration blob that takes into account  
     1. Machine configuration  
     2. User preferences  
     3. Job settings  
     4. Last minute options  
   * Instantiate a postprocessor with the configuration.  
2. Stage 1 \- Ordering  
   * Generate the list of ‘postable’ (objects that produce gcode)   
   * Evaluate selected fixtures (WCS)  
   * Explode arrays  
   * Sequence operations, toolchanges, fixture changes appropriately  
3. Stage 2 \- Command Expansion  
   * Header construction (phase 1\)  
   * Canned Cycle Expansion  
     1. Cycle initiation G98/G99  
     2. G80 cycle termination  
   * Cycle translation  
     1. expand drill cycles  
   * Arc splitting  
4. Stage 3 \- Command Conversion  
   * Command suppression  
   * Comment formatting  
   * Unit conversion  
   * Syntax  
   * Precision  
   * Block Delete  
   * Modal axes and feed filtering  
   * Insertion of output blocks (True G-Code)  
     1. preamble/postamble  
     2. pre/post job  
     3. pre/post op  
     4. pre/post fixture change  
5. Stage 4 \- Gcode Optimization  
   * Comment filtering  
   * Deduplication  
   * line numbering  
6. Stage 5 \- Output Production  
   * file name generation  
   * writing to disk  
   * Generation of related documents (sanity)

   

## Stage 0: Configuration {#stage-0:-configuration}

Stage 0 builds a configuration data structure that can be passed through the postprocessing pipeline.  This isolates the postprocessing system from the configuration, job, Machine, and other details that may change over time. 

## Stage 1: Ordering {#stage-1:-ordering}

Gather the list of 'postable objects' from the job and order them in the correct sequence.    
A postable is any object that has a Path property. These are the objects that contribute gcode to the final output.  They include operations, dressups, tool-controllers, customs, and other supplemental objects.

The specific *order* of the postables depends on choices made in the Job.  If the user wishes to do repeated work in multiple fixtures, certain postables must be repeated for each fixture and additional commands added to change fixtures at the right time.  

Also, If two operations use the same tool controller, duplicate tool change commands need not be output between them and can be suppressed.

The step is handled by an important piece of logic called  \_buildPostList() which is implemented in the base class of the postprocessor.  (**/Mod/CAM/Path/Post/Processor.py).** 

**\>\>\>postlist \= [self.post](http://self.post).\_buildPostList()**

The postlist \_buildPostList() method returns a list of tuples, each containing a section name and a list of operations. Here's the structure:  
\[  
   (section1\_name, \[operation1, operation2, ...\]),  
   (section2\_name, \[operation1, operation2, ...\]),  
   ...  
\]

section\_name: A string identifier for the section (e.g., a fixture name like "G54" or "G55" when ordered by fixture).  Section\_names are most important when splitting output into multiple files.  The section names will be used in filename generation.

operations: A list of objects that contain Path Commands to be processed, which can include:

* Fixture setup commands (from \_\_fixtureSetup())  
  * Tool controllers (from PathUtil.toolControllerForOp())  
  * Path operations (from self.\_operations)

For example, when ordered by fixture, the output might look like:

\[  
   ("G54", \[fixture\_setup, tool\_controller1, op1, op2, ...\]),  
   ("G55", \[fixture\_setup, tool\_controller2, op3, ...\]),  
   ...  
\]

## Stage 2: Command Expansion {#stage-2:-command-expansion}

After stage 1, the interim output effectively captures the full intent of the CAM programmer. The order of operations is completely expressed including duplicating operations, tool changes, etc.

However, two problems remain:   
First, these are still FreeCAD Path Commands *not* gcode.  Important context information may be encoded in command annotations.  Modal commands like G98/G99 are not present.

Second, the Gcode implied by these commands may not be supported by the target machine.    
For example,  The selected machine cannot process gcode canned cycles like (G81, G73, G85).  In many cases we are able to translate these high level objects into lower level gcode commands like G0 and G1.

Stage 2 focuses on expanding the set of commands into a structure that more closely approximates gcode and is complete enough for final translation.

Stage 2 is also the last point where we have access to the full context where the postables objects.  Command expansion can use this opportunity to gather and consolidate data for later output. Example,  Constructing an object to summarize and output header comments.

## Stage 3: Command Conversion {#stage-3:-command-conversion}

Stage 3 is the point where FreeCAD’s internal Path Commands are converted to gcode.  
This involves

* Unit conversion with precision  
* Line formatting  
* Comment formatting  
* Command suppression  
* Comment suppression  
* Syntax conversion  
* Gcode word filtering (suppress redundant axis and feed words)  
* Insertion of machine specific blocks

Example: CAM has included commands to change tools.  The actual CNC machine may require specific gcode to retract the spindle, and move to a safe location before the tool can be changed.

Example: Changing fixtures safely may require moving the cutting tool to a safe location so the tool doesn’t collide with the part during the fixture change.

## Stage 4: Filter and optimize {#stage-4:-filter-and-optimize}

At this point, the command set is functionally complete from the perspective of the CNC machine but may not be optimum.   Each operation and command has been processed but the entire result has not been considered as a whole.  This means that moves between operations may be inefficient.

Example:  One operation moves up to a Clearance height and the next operation moves back down to the previous height.  

Example:  Multiple lateral moves may be more efficiently collapsed into a single move.

After redundant and inefficient moves have been optimized, the final output can have line numbers applied.

## Stage 5: Write to disk {#stage-5:-write-to-disk}

At this point, the CAM job has been fully converted into gcode parts.  The only thing remaining is to write the output to persistent storage.  Surprisingly, this is something that the postprocessors do *not* do at all.  That task is left to the calling routine.

Helper logic exists to name files, avoid name collisions, avoid inadvertently overwriting files, and generating names that are safe for the platform.

It is also at this stage where an editor may present the final output to the user to inspect/change before writing to disk.

# What happens when you push the button? {#what-happens-when-you-push-the-button?}

This section needs to be rewritten.  It is included here only for reference and is being deprecated by the revised postprocessing flow

This describes the process as it works from the GUI.  However, the post processing system is designed to be modular and usable both from the GUI and from macros or external scripts.

The process starts when the user clicks the 'Post-Process' button. ![][image1]

The button is only enabled if the user has selected a Job or a document object that is part of a Job.

Pressing the button activates the command **CAM\_Post.**  The command is defined in **Mod/CAM/Path/Post/Command.py:CommandPathPost**

**\>\>\>Gui.runCommand('CAM\_Post',0)**  
(running this command without selecting a job or document object inside a job will do nothing)

Post processors are implemented as python modules.  The command first resolves which python module to use. The logic is in the method \_resolve\_post\_processor\_name().  

The user may have:

* Set a global defaults  
* Defined a default in the current document  
* Have no preferred post at all

If no preferred post is found, the user is prompted to select one from a list of available postprocessors.  Unless the user cancels the dialog, this method will always return a valid postprocessor name.

Next the command uses the PostProcessorFactory to instantiate a postprocessor object from the identified module. The factory requires a postprocessor name and a job object.  The factory is defined in   
**Mod/CAM/Path/Post/Processor:PostProcessorFactory.**

The same thing can be done direction in python  
**\>\>\>post \= PostProcessorFactory.get\_post\_processor(\<\<job\_REF\>\>, "generic")**

With a valid postprocessor initialized, the only thing remaining is to call its export() method. This will be done by the CAM\_Post command.    
The corresponding python:  
**\>\>\>result \= post.export()**

The returned result is a list of sections.  Each section is intended to be a separate gcode file. The calling function, GUI command (or some external code) is responsible for writing the results to final output files.  See the section below on writing output

# Post Processor Structure {#post-processor-structure}

Postprocessors are derived from a base class defined in   
**/Mod/CAM/Path/Post/Processor.py.**

Posts included with FreeCAD are in the directory /Mod/CAM/Path/Post/scripts/

Custom posts may exist in the user's macro directory or CAMAssets location and will be discoverable by the system.

Regardless of location, the post must have a filename that matches the format **\<name\>\_post.py**

A valid post must implement at least the following methods:

| method |  |
| :---- | :---- |
| export()   | The main function to generate gcode |
| tooltip() | Returns a tooltip for the post when shown in the list of valid postprocessors |
| tooltipArgs() | Returns the args that the post accepts to configure operation.  The args can be configured in the global or job preferences. |

The base class also implements

| Method |  |
| :---- | :---- |
| \_buildPostList() | determines the specific objects and order to postprocess Returns a list of objects |

An example postprocessor is included at   
**/Mod/CAM/Path/Post/scripts/generic\_post.py**

Old style postprocessors are adapted to the current framework with a WrapperPost defined in   
**/Mod/CAM/Path/Post/Processor.py:WrapperPost**

# Tests {#tests}

Tests are defined in   
**/Mod/CAM/Tests/[TestPathPost.py](http://TestPathPost.py)**

Tests can be run from the command line  
**./bin/FreeCADCmd \-t TestCAMApp   (optionally, include the specific test name)**

# Invoking Post Processing from a script {#invoking-post-processing-from-a-script}

The simplest example can be replicated in just five lines.

from Path.Post.Processor import PostProcessorFactory  
doc \= FreeCAD.open(FreeCAD.getHomePath() \+ "/Mod/CAM/Tests/boxtest.fcstd")   
job \= doc.getObject("Job")   
post \= PostProcessorFactory.get\_post\_processor(job, "linuxcnc")   
sections \= post.export()

# Relationship to CAM\_Sanity {#relationship-to-cam_sanity}

![][image2]

CAM\_Sanity is a tool to provide useful information to the operator or CAM programmer about a Job.  It’s output is an HTML report that can be shown in a browser.  It shows useful information about setup, fixtures, runtime, and other items.

In order to generate the needed data, CAM\_Sanity must postprocess the job.  However, the user may not wish to write it to disk yet or overwrite an existing file already on the disk.  For this reason, CAM\_Sanity can invoke the postprocessing logic in the same way as the CAM\_Post command but without writing to disk.

# Features

This section contains a quick summary of desired and existing functionality. If already implemented, a brief summary of how it is implemented.  Links to related issues and other resources.

# Status

| Stage 0  |  | Implemented | Tested | Integrated | Comment |
| :---- | :---- | :---- | :---- | :---- | :---- |
|  | Machine Configuration | WIP | WIP | N |  |
|  | User preferences | Y | Y | Y | Revise |
|  | Job Settings  | Y | Y | Y | Revise |
|  | Last minute options | N | N | N |  |
| Stage 1  |  |  |  |  |  |
|  | buildPostables | Y | Y | Y | Order by tool Order by fixture Order by op |
|  | Explode Arrays | Y | Y | Y |  |
| Stage 2 |  |  |  |  |  |
|  | Header Construction | Y | Y | N |  |
|  | Canned Cycle Expansion | Y | Y | N |  |
|  | Cycle Translation | Y | Y | Y |  |
|  | Arc splitting  | Y | Y | Y |  |
|  | bCNC blocks | DONE: Add to postables during command expansion (stage 2.5) Path Command objects inserted with annotationDONE Add Machine configuration | Y |  | After reimplementation, the base operation class will add bcnc annotations to operations.  The base postprocessor will check for the annotation and output the formatted comments if the machine configuration has them enabled. |
|  | TLO | DONECommand expansion stage 2.6 | Y |  | Inserts G43 H\<tn\> |
| Stage 3 |  |  |  |  |  |
|  | command suppression | Y  | Y |  |  |
|  | Comment filtering | Y | Y |  |  |
|  | Comment formatting | Y | Y |  |  |
|  | Unit conversion | Y | Y |  |  |
|  | Syntax | Y | Y |  |  |
|  | Precision | Y | Y |  |  |
|  | Block Delete | Y | Y | Y |  |
|  | Modal axes and feed filtering | Y | Y |  |  |
|  | insertion of output blocks | Y | Y |  | Custom blocks inserted in stage 3 |
|  |  |  |  |  |  |
| Stage 4 |  |  |  |  |  |
|  | Deduplication | Y | Y |  |  |
|  | line numbering | Y | Y |  |  |
| Stage 5 |  |  |  |  |  |
|  | file name generation | Y | Y | Y | Default file extension needs additional discussion and work |
|  | writing to disk | Y | Y | Y |  |
|  | Generation of related documents (sanity) | Y | Y | N | Sanity is its own command. This could be triggered by last minute options |
|  | Present user editor | Y | Y | Y |  |

[image1]: <data:image/png;base64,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>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAJIAAABCCAYAAAC8RY+hAAAgAElEQVR4Xu1dB2AU1do9W9J7o4Qa6R1UUDrYsfsUHkizPBuCv4qgKAiCBetDsYuCFVSaBUEpiohKl16lQwIkpJG67T9nNhOWiCRZ8AmRD9fdzM7M3rn3zPnqvWPJyMjw4Kyc7YGT7AHLWSCdZA+ePdzoAUt6evpZRjoLhpPugbNAOukuPHuCs4x0FgOnrAcss2fPPqvaTll3/nNPZCksLDwLpH/u+J+yK7fk5+f/s4GUkwPrmjWwrFoFy/btsOzeDcuePcChQ0BuLix5eUB+PhAcDE9ICBAaCiQkwFOjBjw1a8JzzjnwtGoFd/PmQFjYKRuYM+1E/zwgFRTAungxrN9+C+uCBbCsXw+43Sc/blYrPE2awH3RRXBfcQXc7doBQUEnf94z5Az/DCARKNZFi2D94APYvvgCOHLk6PCQZdzNmsFz7rnw1KvnZZrq1YFKlQz2MVhIgCAADXYiS+HgQVj27jWYy7J1KywrVxqsZjCXKeHhcF13Hdz9+8PdoQNAoFVkqdhA4qDbJk6Ebfx4WHbu9I6j3Q5327ZwX3op3JdcAo9UEredtDidsBBM1nnzYJ07F9ZffgG4TeKpXRuuQYPguvVWr2qsgMKbLK/i2UhkDvurr8L28suwpKUZw+Y+/3y4eveGu3t3eOLi/vKh1O9aP/8cto8/hnX5ci+g4uPh+r//g/PeewExXQWSigUkj8dQXfaHHzaMZqkT1w03wDV4MNw0iP8usdKQt734ImwzZhj2mIx053PPwXXttcwtWP6uZp3S360wQLLQbgm46y5Y58zxMtBll8HBwfPUrXtKO+xkTmbZtg0BDz5oqD6jjTTKHW+9BY/ssdNcPLxJTyQVAkjW2bMRcOedsKSmGurDSQC5qMJKu9tdLhd27dmLzVt+x/adu7B/fwqSDxxERkYmCgsdcDgdCAoMREREOKKiIlE9sSpq1qjGV3U0blAP8fF+qEix5mefwf7QQ8Xtdbz9Ntzdup22UJpL4K+RM3ECObOBxEGxU0XYR40yLtHVty+cY8fCExt7wotOO5yOmV/NxtSZXyMtIxuegDDYQyIRG5eAqJh4BIZGwGK1w2oLgMvlhKMgF4X5Ocg6nIrM9DS48nlMYTZqJlbGVVdcgq6d2iOpdk3ituxqynL4MOyPPALbhx8abXU+8QScQ4aUCv6/A23Tpk1DLPu0JlXyn4klNze3zMb2I8NHYH9yyt9xLahGNnhmzOijv11YiMCBA2H76CN4IiPh4IC46ImVJr+tWYdhI59BljMAdVp2RGxiHQSFRsIeKOPXAm9nFP3fePNAtG6CxEMbx1GQh8K8bBzauw17N60A8lJxzeVdcedtfRETHVVaE4753vbddwjo1w+WrCy4+vRBIZ0EkAVPJ5k5cyYSExMNIDmLPFHf9llpi5YLSN2uuwEP3jcQcSW8HrfHBYer4JRcu90WCJvlWHc8jR7QS6+8itlf0Fg1bl8nAm+5Bbbp0+GpVQsFem/UqNTf37FrN265635Ua9oZtVt2hYesY0CFgPG4XcjPPYycrBRkpG5Fdvpu5GYfgLMgh6zkgD0gBCHhCYir2gyxVZogLKoaWcsGq8WDrAO7sOaHaWhZtwqee2oEwssZ4bZs3Iigf/0Lll274OJ74fvvAzZbqdfzv9phOvu3OmNreglI7qIArp1hE72YZisfkK664UZ8+N4EskOicQ1Z+alYvH0alu+ZgwJHzim5riB7KJonXoT2tW9EZHC8wQQHD6Wi723/wawZ0wyvJ/Duu71MVKcOCqi/PVWqlPrb6oARY57Dhn05aHpxH9o/LoNp3K5CZBzahl2b5yAzbQPc2I/IhEhEVw1GZFUPgsJdCAhyo+CIDZnJduzflIncw4FIqNoBdVp0R2BIDOw2OzyOI/h5+mu4o9c1uL1/r1LbU3IHS3IyguggWH7/3ctMb7552gQxfYEk0JgAojbDbnrHv7PN5WIkXyCl5ezH6z/di+W7vyl3p5XlgKZVOuOOC8ahUkQtpKdnFgPJ/vTTCHjySS8TCUSKQpdBpJJ79B+ATj0fRKEtingkA+WkYcvKj5B2cBHqXBjJVxgq1bUSPKZqo1pzE2xFLwvZh1SB1G02LJt6GGk7ItC03QMIj66FwKBA5B7chk0/fILpn7yLuNiYMrTq2F0ULQ+iehYzOUaMgHPYsHKf4684wASSaSMdYWZgI1l0DyP7zNUyylJO1WYCqVLleLzx00DM3/I+IoLi0KbW1WSPOOMOP0b499EtsjVKXqa57ahlklOYgZV7yQ75h3BhzRtwd9tXkXuk0ADSnLvuQOCNNxrJ0fwff4SnYcMy99uvy1Zi8Ihn0bn/KOTk5KGAIFo2bySqNMpD+35RiKxyNN9mXAf/c7nccJG5vO980ctzueh12SwIDQ/D8k+BjfPy0bzzCP5dGRHhQVgy4zXc2/da9LiRMSI/xLJpE4I7dQIbiUKqFNfll/txlmMPkSoyx8YY9HI4BTqTgCQbKSoqCmvXrsVeAl7ns1H9St01ollhycnJKbOxffW/bjJUW6Z1B8bMuR4hAREYcflM1IxpYrTc21gvOAwImUAy3r2DY3zyMWJLHqc99mduw/MLexpgGtz5I9QIOReD+vTDtFUrwCJzFHzyiZHHKo+898FkfLNoNep07st0WR5WzCWIGqei810hsAf5wF3qjgxkAMcEkQkoA0xeUHk8bsRXicHiCQ4c3FwbDdsMRFh4BApTVsN1YD3efvWF8jTvmH1tNG6DGIX3xMQgn8FMD6sN/JEC5gc18GKPw/QSBaBKjFnVr18fjRs3ZkFDcJlOKyDt27cPDofD2D8gIAD1mJcUgHQOmQ1+AWnh/gn4dNVT6NlqOLq3Iv0KKD7gMPnFi6uyg8gXbHM2v4nJv43ClY0G4OpzhmBD69a4dP9+OGlkF772Wpk6wHenp59/BRuSC1C5+eVI2b0aG5aMxs0vV0NoNBtJr/24LOQLoGIQmQzlgs1uQ1R4IqYP34ekJg8jrkojMrQTiz4Zi1+/n1XuO99s75IlS9CZXqiVecIUqrrYr78+rrd0ok6QgyIAZGdnoxbNgCq0I2XbsEbfUEmyb7p27YrKlSsb5xa7CBSR9IDFWr6ygFUSv/32G8KZiBZ46hYFeXUOsbSA5ReQJm98GIt3TMPQiybj/BrdihnISc9t6Z5ZOJC1w8tMXp4qZiJTzxUrvCIiSAivhXOrXQG7JcC7C8G3/sCPGPdTfxreXTEgrz/iqdKUI8vnBZUWJzpeBw95bDT2O2JQqUEHbFwxBQFRX+OyBxIYK/K698UsZKivIjZyipn4d7FaK1JxPuousXY8fplgRc7B1khq1hNx0cFY8tmzmPnJBMZeym8nqe0acBAIAU2bQvEmBxPBDiaayyrMn+ITsrauq0WLFsZA+4oGX8CRujKBI/UnBuOsImN/MZfRDorc/1Amm5uwTEai82t/7aftspn8AtKktfdhBe2YRy76FC0SLy4e/EnLHsa8LZPgcJcvFGC3BqFrnb64ueUTxaDbfOhXAqkf6iW0xuPP5SHop59Q+NJLcDIN4o/c+8AwZIYkITbpPGxc/jEiEufgogEsUOM/t68tZNpDxQA6jp1kqD3v9rjKUUjbFIyVUyuhUduHUbVyBFZ/NR6vvzAa5yTV8qepxcfYmT4JZErFReYoICuVVcQg25iOOe+884xD9FmqScDQNrGKWCclJYV4TTPcd7GRbCDZPFKBh1jYJxYTUGYwR6jPAp7AFsSymkDGunSsPDZ5bn4CaRCB9C0e7jqFjHGxwTo70lZj5LfdYLcSzeG1j9K6jwXmG+wzO0V3zcEcxk/chRjWhfZWdBOD4bak/oqXF/dH14z6uGfwUqQHBiEoeb9RqeiP3H3fUBwJr4fomi2xc9N8ZGV+jBvGxMFicxxjUAtUppem4KParL9zs/NpIzCGQgA5TYbieyxDBc60EHz/Ou/YTqNRvWoM1s16DeOfH4k6SbX9aSqk2tq3bw8n1ZKdtkgg1VE+66ncrJkqTaS6PqRaFBNJFa1n4Z7so86dOxss0qBBAwMkW1lHFRERQb8lzGAuAUZqUMfXZtlL1apVmTLajxqsz/rmm28MIJ3DalCpQQFwE52Cg8xvClg6h4W0VGZj+5obuxvG9sS1g+hZfYuhXSYbMR8N/IJt7+PdJQ+iS53e6NVqFM0OVgwWuWnFRrh6ochmMu0nN43Wz9aMwaKdU9C31Vh0qt3LYInNqUsw/udbMPTTMJz/3T68W68+eq5aWVo/Hvd7GYm33fMgUPVcRCY2QXrqAaz98TF6a5Go28GCgJAiiNNxc5BMHaxfc7GU3eVw0X7yIDzBiuQ9qQxYFpbw5FyolBiDIzuj8etHwWjYfjhqEEirvxyHD955GZUT4v1qr6lSNGhBzBvaR440bMMCRb1LkWXLlmHdunVoxWoHMYZyZP9ikFMqTOpMoBIIZDfJnRczydYxPTmptl0MPwhM8cxbpjJ/uYoGv9gqhKUvmzdvNoAo0TnrMJYngJ0UkB7q/DGaV73IOOncLe9i0vJHcHWje9GjxQiv++x2IDn7d+Q6so7x4EIDoshaSYwKC2zA1HVPY86WN3Fzi9HoktTXANKWQ0vwxuLb8N7gHIRkO9C7Uxe8/U3Z6d23v5euWIWBQ55A2xvvYxDVxruoEJkH12LPxg8RVSUb4XEuWO0WAzh52TbkZ9mRl+XgezYiCKLOg+LgtObDye+dVGfGO19Sb+c0qop1M0KRsrkRajXtTSBF4pcpz2DhnOnGwJ2sWHbsQKgqOJnryqUaoWFywlN+zPonAUBGtNhIKus6erhSbdr+888/G7aO2Eo2joCkWJDsHDGLwCuwycUXGLOYulm4cKEBKN2QuqYYepNSj1KDOl6s5CeQBpKRvsPgTh8ZQBLjzNv6Ht5fMQxXNRyAHs1HQEyzct9svLVkIApdvMV9JCQgEo90nobEiPrG1qnrnsG3W99Cr+ZPoHNSHwN0W9KW4seJ/THihSNwsCMvT6yOr6Z9Xu5xkat/z/0PIysgEdWbX4KDB1ghUHQWZ0E2jqRvQUHuAaosdgbTM/bACL6ikJ26Hod2zUKzK2KQ1DocgeFiLrp3ViaKqV3z8wuQvDsNDZvVxYzhBxAa1Q/VzmmPalFObFk4BTOmTCx3W80Dli5dinas+dag6nMX1lNpckL+rFlwUUWdSF6iHdmmTRsDQDq2Nb1dDTrDPIZKkohBNGYChmwd/U5mZqah3sRMYiW9dA6x1nfMB4qlpO5MAAl8UoU6VqD0D0hrCKR93+HBjh+iWRXmrPhv/taJ+GDlo7iywQB0b/4Y1qV8j7eX3ofsAm+Foq+EB8ZiaMfPUSWijnFB09ePxbfb3kbPZqPQuXYf43xbU5cieWQf9JrOu4UG9rU7d/sFpOlffoOx4ycxov0Q9qVkGOUhRY6kN8lGKYpcGJ/Mzy5nHg7vW4ic9I1M0B5kzi2DjEXvhCRzxYM1EVPfwzvahu2LArFyOlCtySDUqF0Hebt/QeOqgRg2eJDfQPJVbUY6goV6qvYsZJWDg+UnJ5KnnnrKcOt1nNjnMqZdpIJkD61kbblAJEYxASPDWawiRhKzSIVJ1QlkYrELLrgAP/zwgwEWMZkYSgCS6JzaLrvqpID0QIf30ZRA0oDM3zYJH656DN3q34P68W3w7vIHcKQwHQ3i26J3yzEMXkYWe2RBtlAE2Tl1pyhAOWP9s/ju93fw76YjaSMxEMfzbSMjhd7aGxescCCdtsGNX80qN5AOHUpDr1vvQe02jDJH1kZaanqxh3k88BwbljgaiT+SthYpWyZSzeXh3OsTkNTOWya77zcr5r+ajIQ6dyIirgka1EvE6m/ewhND70b7C1v7DaSSB9o//RRBt98O5/XXo4A5xhPJk0wfXcSZLAKHgNSNdU4ClYxlGfEytk2XX6wj0EilyRAX68gz0/4KESje1LJlSwOAso+UrBcTCWxiK3lrUp9iOgvRVWZj+9qbehjG9ntkpFVUbfd3mISmlbsYg7Nox2RMWjEENaIbIz0vxWCiunGt0bvFGEQFV/5DYFLge4V2yy9zGCNx0f6g1xZgC6bXF4jrb78FbW9pj/rdbkaN/S4cZByl5/Mv4supn5VrcMa+OB5zl2xEiytux86dyYZd42Ugb2zL+FzESr6fzeCqtomNDm59FR1uCUft8wOxbz2nM9FO2L8xD2tnZyCmRi+ExbZAXEIcwnAY+5Z/gZlTJtFF9r8UpKRqa8+7PojM4KaKyqW6Ko2RSgJJ7FOtWjX8+uuvhnEsIMjWkdu/k5MixCxScfosVpL6MoElO0nBSIFNbCYgyeVXtFzspP5TrZJ/QFpNIFG13dd+IoFEnc1BSaFR/cSCbsfYQ8FkHYN5fMUHtpueOYQBGTG4wKfs4ivq6j1dOuG64T1wfuebEZ3pRgrviJuHPVYuIK3fuAV3DBqK86+5G4fzApB+OLMIOMVQKtZpR7Hkmw/0fj68m7U4DZahw62VseCNZOxdQ3uA2X6LNQpRiVcgMKw6bCxHadCgJtbNm4h+13fFrX17lgvwf2CgokCg7A+xg4VueBABoCqHHLrtZQGS9hFwxEhSXwlMs4hZBCgBR+cVaynGJENa4BKYxEoCmcCn4xSGkLGtbdpfYQOxmD7LZhLDie38BNK9BNJc3NfuPTQhkNzs8bUpC/DGkrsMZimr7HnBgZG51dCORp6L57Cz8VMJpPUd2+Pax25Cl9Y3I4AzevbzDugzYGC5gNTvjkFI99C76HgTdu1ONjy1gvxC4047loW8wPojI3Gr28k82lhcOTQIO5ZlY/OiaoxD9eCu7Ggyp4WReB1brUYVWHN24/CmH/D+W+MQH3fiCs2y9k/xfowkh6uum+rkSJHr/WfnkI0kRtJ1CkhXXXWVEaVWNFq2jV5mukRg0t8KYApo8uoEJjGVtsvQlvc3i0a+XH6pO4FL3poAJPCJwYx6JL9UWxEjDWw7AY0TOmI9yzDeWyGb6DAaxrfDBdWv512qdIeZHjF0SAlV4sGEe8bjroP5aMMOcrCRgbywmaTLdR3aGUDq2qa330Dqfdu92J6ShfqtLyVrRCMitirrslNwJDvnKJCKNZzZTrON3mFyOTJxJOVFNOhgw/oFQYioeis9NiZQjViYF3/RMZGoUYWVAF+/heEP3olrr7ys3DgpeUBJ1daO6iVY5cPlAJLp8QlIUmdiEuXIZDeJleShmawklaZ4k4AkcIhtBA55f1JjMrZ1PiV7ZXBLzcnAlieoc+g4v4D08foh+HnndNzV5nUEMr0xcdUQ2kSpaJjQHv1aPIto2kTq6GMCkmbnC15FoBraozd6792Hc3kXFLChIYxrfEXvYV2Htuj2yLVof8ntVG0epKyganu0fKrtcHoGPvjkM8yaPQ87du9F+xsHIdsZwRiJV8UVg8Gnnabx7/1eEW0HDm8bbwAqIvEGBEdxMqXxlRd4kVHhaEiVtvq7SWjXrBYef+QB4449WSnptfmj2nyB1JDlNjKMTaNaBrLApL/N35JhrWCjQCTDWiDS9/PnzzcMa8WWdG0KJ0gU1TaDlFu2bFGpcFaZje3ruv/bMLbn73oT09Y9i+ZVLsaO9NUGiOrFtcHt576MiEDWJRUz0fFLRszvH+nZh0DajxZEdS7vgHA29Bvq37XtL0SzAXVxZb+XUHM/UyhzaWy/8CK++JwFQOUUUfwdAx9CQWwz5NsqM46UZiqyowb38ZizCGxuFxmMKs7GIKqFnWyzWXk3B/MujKWNEEum+gSxAXkY99zoU6/Siq7VylKQMNoqMrZz6HmdSJ5m4V+XLl0MNSQv7eqrr4aApL83bNhgsJLUnKLbAo0MZQFEwEtmlaZYRvk4eWjy6rZzYQ2pL7GRDGyBRukXRb6l7hT1NuJI/gBpb84ajFvMuh5FrClJMa1w53mvQfGhP9YkmXewqQ6879rv0V790GdfMpoojsHGRvNOmMOLnN+KycJe6bjnlWRc6OP++wMktW/M2JewSVH9+BbYuX3PCUMARmvNW4vxx1C5vQnRvPsiDACFhYXA6s5H1v6tWLX4W1SJtGP8C08isWrp5b5lvQeU5lBAUrEcfe5INgngdG+5/3lcv6AsQDKPNYGkY7RN9UkCgWJJAoJcdwFFUW7ZTrKJBCABSi+pMAFO4DMj3fPoRYvJ5MEpzqTaJr+AZLW78fFvw7Fo12SmOWy0i9ojNoR13MXqy3upJctFtCVzEWdhFC1b+cuXCzCERmsD7pvFRsVRb8/lRb0ZcBDhray4Y3so+q9n9LkoIOkvkGZw6tHbk2fhnE79sXwp52eZrv9xwgAmW4aFhaJRk7qIiQphhJuxkt2/I/PATmQc2M2EbwaaNGqATmTOu//TD9Gc83YqxSz70MDrswKS9ldeQQFzboWMcpcFSALHihUrihnJPEbMJJZRAFKg0UugEHMrN7eDKRmzpEQGuJhKIJLoGLGR4lBmvk6fJX4Bid4v0nMO4NN1o7AqxTuztayS/C7dME6F78Jqwii6lNdFRxureGSwsQmkyAxu+5YGdxYvOI8Nf43vZorEXyBt/X0Hbh80DO17DMaPi9cbHlyx/eZF/FHY83MMDegLLmyB3Wvm47eFXyGpRlU0bljPAE+zJo1Qr24SQmg3mPZFWa/d3/1CO3aEbfVq5H71VakpElO1afDl7l9zzTWGaispAqnYSLaOwKX+kM2jbL9sIn0nwEn1mcDSu1hKHptcf9+SXb+AZLWxCIo2Tb6ThvHBH7Dh0ELjc7H4ph6ObjTGy83dNr+xC+dtSsWddEtdRPw+uvxHeL4oXkCiEE4q/e8BTgW6tCuen7sAtswsI2n75tdf+jUWujvvf5gZ9Ki6LBOuji2bd3iBU2wdHv0cQvXVsVNrbP95KqerbcdjQ+5Dq+ZNaYAG/6Fy0K/GlPMgKz2qMK6YoqTtEcZ8Sls55dlnnzWi0Rp02URSbRp4AcVbwKcyGW8IxPxbQDqeSK0prhStm50i8ImhpNIUApCKNKspLUzWldnYvr5HT8PYDg8P8aK4SDUoQevyeOt5S4vRaJ+05AMYd/8QNFm7Dj2oq3fRI5CNFEGjrzaNvLcZIMu6+GLc/eQo1Hp6LII//NgoI+m+fFk5h+Ho7osW/4pHn3oZ7bo/hIWs3c7L81nLqGg33WEtWjVCaOEebPn5S0x8c5wxRfvvFJWRBI0eDQfXWcqjeitNPmU6RSwjVhEr9ezJqk32qcZLADreuy/AzPMLIGYOTjk3gUn9Y8aSFB6Q26+UiqRcQFKK5KH776N34sec9xI9sJ1ew4ThrPkmuq8iC4mVahJUH1JPf0+mGvDMM6jMRobzrmp6220sbOPESS3J52dhm7L1jz/5PHZlWhDb4CIsX7bOm8D1kYRKsWjdqi7mvT8a/316ODq0bVPauP213xMIEWQjLZCRw1iOqwwrqiiLv5gr0kkFiZmU1jAB5J0F88eXvjcnPuqzCSIzziRGV3hAqk8enpmPU2yqGSszjJkp5WGkYY+PpIt46qZse3LpGfy2Cn1Imd2I+E8JohkM30e2aAkLKyJNGbXwezSnqst/4QUU3nGH34OXnHIAA1hyG5XUGuHVW2LT5t3IOaJwP2dXVInHObUrYdNPM1A5OB/vvv6S38X7fjewxIGB77yDYGb7nXTnc7XSnB/iyzYCkQBTkpVKqjsxj14moJQekVpTcFKenWJQAqqMc80mMfYvD5BMverH9fzpIasZxn+OK4k05J20mR7EM5MnowYjsb5iZzQ2nBFaw06gJ+JP8b95vp279uChR0fDGRyLJE3b5pQqTfPKTduDTUu/Q3yYFS889bixKMTfKSr6D2c8R+85LHV1MY50MuJrD/mCy9de8jVLTDD5AkoAVBTcLPxPSkoqntJULiCdzIWc6NilpO3XuRrHcJaL1C2aqVBy/xCCLYD6v6y2wol+7wjvpo+mTMO0mbOQmcXCOS5fExcbje43XIOeN12PqMiIv+pSy3zeEC4VGMCYkYM2Th4nAZxqMUnheNUP+i3TIzMB5bvteG05Yx5qY2HwLIJhez7zArnqYK12dpKiTsygR6jOEnjKOwP1JH/+Tw8P+PJLhHKFEk2QzGbZiL8TJP+q9p3RQFLj7Sz5DPv3v+HRXCpmrN10ayuaWJnvCmf2nosyIIcLcjnLsFTP6dAHZwwjmZ0VxDhJMD06N0sccrhSm5uGX0URKwvuw668ElamRPIffRQFQ4eeMZd2xgFJy9qEcFXYQBrlbrq2MkTdZVjW5nQfESsjyQaIGE0uvPlm5Gnq0Rm0NveZByQhgi5s6H/+gwBOJTaYiSrAXY6VSU43UFkZUwvjmpdWxmocXIU3d8KE02qhrbL015n7vDZGVkPvv99gJi39l/vee3AwGn6mSQAz6aEs7NfSf2Ki3P/+97Rb+q8sfXrmAklXR68rmB0fPGaMca2FvXohT4twlbIYaVk65q/eR/GhEEb2dSNI8h9/HPm8MUpbifevbpe/5z+zgVR01QFcuS2UdpNCBFoeOY/GeKEW5CrnglL+dmK5jiP4A6dORQhXY9PTAeTa53KZHscZ4p392bVWmAf/aaGFZmSnBBaCSVIZFd5wzz3IPY28ulAmPxu/8QbiGZ2XHGJcbC1ZqJDxojNdKgQjFQ8C7/YALv8S8thjhuEqr0eBy3w+/8PFBObfJTbOCwvmTNkA5ctUykEHIY+zPRxM+5yWrOlHR1UsIBV1AB/5hCCuChtElaGnAUhcXBKmkOmGQq7M8b96qE0gV0wLnDIFNhaYSaR2C6iCC7gqr8fPKgY/xvh/ckiFBJLZc3q+WiDXCgp6/XVYWaBlCMtKnVQpTnp4DkaQXVwVrbRisTKNhJbP43IyAYy42znzwq4ZsUWLm7u1Au+AASjkkwmM579VQKnQQCoeLwYxVUEQyOXwlMfi6mJHtSHra/TgPydrkd2cYeFm5Z+i5WCwZ5kAAAGjSURBVHrQjMEaevgfa6H48F/vo0nJdqoPstLeUSTayqpFO8tgNdPDwrodUzycyiO1KpfeqadJnkHBRX9w/s8Akm/PcLDtLF1R/Mb+/fewMRjIAh1/+u7YY1iz42JQ1MmVQOSBOS+88IyMB/nbEf88IJXoKak/G9lEBrHqo2Wk6yXX3Hz0qJjGo4mPRY8mlY3lZpG88dLTIWnIu7QYVgVTW1oeRwtITGW44uJSgr3/eCD5eweezHGqdTYL7m9jGfGLrMv+M9EERM3lN+Ut1ib16KH1B/56OQukv76PT+oXfIGkonrNEfuzqd5DWQHwDktuzwLppLq8Yh5sAkn1ziqgnzRpkrHOY0lRnbTWKtJsEAFOq8yeZaSKiQm/rsoE0uPMr43mVKMr+EjSyUU5N98Tfs3gal+GDHoxh7icD1gW6M4Cya8ur5gHmUDSIp+3M/OvxRs0mVFTpH2lN59HojWuv2TIYjCnap8ISJp7Nm7cOGP1EDGXVKVm2Gpem8D4Z7OC9bvPMDepKUxiPk1f6sPHfN3FafIysE9kbMt+e4MpHy2V8/8A12iXA9tdaQAAAABJRU5ErkJggg==>