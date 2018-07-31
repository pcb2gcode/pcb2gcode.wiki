# Options: Two-sided PCB

Printing a two-sided PCB has specific challenges because you need a way to reliably flip over the PCB and do the other side while maintaining alignment.  The method that pcb2gcode uses is alignment pins.  The steps are:

1. Zero the CNC and place the PCB on it firmly.
2. Jog the CNC to the alignment holes and drill holes through the PCB and into the wasteboard below.
3. Put alignment pins into those holes to hold the PCB in place.
4. Mill one side.
5. Flip the PCB over and place on the alignment pins.
6. Mill the other side.

## Options

These are the useful options:
```
  --x-offset arg (=0)                   offset the origin in the x-axis by this
                                        length
  --y-offset arg (=0)                   offset the origin in the y-axis by this
                                        length
  --drill-side arg (=auto)              drill side; valid choices are front, 
                                        back or auto (default)
  --zero-start [=arg(=1)] (=0)          set the starting point of the project 
                                        at (0,0)
  --mirror-axis arg (=0)                For two-sided boards, the PCB needs to 
                                        be flipped along the axis x=VALUE
```

## Zero start

Your PCB might have all the milling and drilling far from the center.  For example, there is no milling near (0,0) and all the milling is far away from the origin.

