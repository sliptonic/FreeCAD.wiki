The probe operation creates a regular array of G38 probe points.

The final depth should be lower than the lowest point.
Set up stock object with the top of the stock at the top of the model or very slightly above.
set the probepoints output file path and name.

Configure the toolcontroller for the probe tool with the feed (probe) rate and leave spindle off 

Run the probe job on the machine to generate the probe point file.

Configure the operations and tool controllers as before.
Select the operation and dressup with the zdepthcorrection.
Input the name of the probe file

The dressup generates a surface from the probe points.  the surface is visible when the dressup task panel is open.
Each gcode move command is evaluated.  Arcs are discretized into straight moves and straight moves are broken into smaller segments as controlled by properties.


# Limitations
The dressup expects clean data in the probe points file.  The Number of Y column points must match the number of Y columns of probe points.  Rounding errors can cause a problem
G0 Moves are not re-processed.  G0 moves should be to or at clearance height.  *NOTE especially important for adaptive operation which does many G0 moves through cleared areas at unsafe heights.


# Improvements
Make the surface creation accept dirtier data
consider reprocessing G0 moves
