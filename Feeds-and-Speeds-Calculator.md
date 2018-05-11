We need an open-source feed and speed tool.  There are a million calculator but no comprehensive tools.  Everything I've seen looks about the same.  Huge forms with tons of fields.  The best ones are so sophisticated they have checkboxes.  (That last sentence should be read with sarcasm)  Sometimes you can tell which information is required and which is optional, but you can never tell which is MORE important or why.  Commercial tools are better but not much and not free (beer or freedom)

## Background:
The Benchmark solution is:  G-wizard
http://www.cnccookbook.com/FeedSpeedsCalculator/CCGWizard.html
Pure commercial, windows only solution.  Very powerful, very well respected. Still big form but GUI is better CNCCookbook is full of good information.  

This all runs in one browser-side page.  Javascript.  GPL3 code
http://brturn.github.io/feeds-and-speeds/

This one runs server-side
http://zero-divide.net/?page=fswizard

calculators
http://www.custompartnet.com/calculator/milling-speed-and-feed

## Vision
Build a feed/speed library with a decent API so it could be incorporated in a variety of different applications.
### license
Permissive: LGPL/BSD/MIT or similar

### language
Prefer python. This isn't computationally heavy but needs to be easily studied/extended/debugged.

### functionality
(note:  I'm describing this in human terms but I'm actually envisioning a real programming library)

I'm envisioning a kind of 'solver' object.  The solver object is like the grizzled old machinist in the shop that has most of Machinery's Handbook memorized and can tell what you're doing wrong by the sound of the machine.  The solver has one method which is effectively 'GetSolution'
GetSolution returns either: 
    a solution object AND a rank list of query objects 
Or 
    just a ranked list of query objects if no solution is possible.  

Query objects would be things like:  
* Tell me about your machine?
* Tell me about your material?
* Tell me about your tool?
* Tell me about your coolant...
* What's more important, finish or speed?
* How important is tool life?
* etc.

The more you tell the solver, the more sophisticated the answer becomes.

The query objects should allow you to input data in any unit you prefer.  

The query objects should have methods to get back translatable strings for properties and concepts  -- kind of a 'why do you want to know?' thing.  So if solver says, 'tell me about your coolant' I can say, 'Why does that matter' and it can respond:  'oil based coolants lower the coefficient of prefabulated amulite when surmounted by a malleable logarithmic casing'

Overall, the solver can provide starting point feed/speed with minimal information but guide user/gui to improve the result by adding information.

### Development Process (incomplete)


Start by implementing the basic functions of a machinist's calculator 

* Calculate between RPM and distance per unit time. 
* Calculate between feed per rev and feed per time 
* Calculate drill point and countersink depths
* Define a structure for a material list containing starting cutting speeds.  Include a handful of common materials for reference.
* Make all the above unit agnostic so user can input and receive in whichever units are desired.

Next implement something in the UI.  Keep it simple.
Extend tool definition to include missing data.
Add a single info pane to the tool controller display to show everything that can be derived from what is already known.  

# REFERENCE MATERIAL

http://www.harveyperformance.com/in-the-loupe/speeds-and-feeds-101/

http://brturn.github.io/feeds-and-speeds/beta.html