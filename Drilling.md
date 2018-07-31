# Drilling

These are the options are are useful for drilling:
```
  --drill arg                           Excellon drill file
  --milldrill [=arg(=1)] (=0)           [DEPRECATED] Use min-milldrill-hole-dia
                                        meter=0 instead
  --milldrill-diameter arg              diameter of the end mill used for 
                                        drilling with --milldrill
  --min-milldrill-hole-diameter arg (=inf)
                                        minimum hole width or milldrilling.  
                                        Holes smaller than this are drilled.  
                                        This implies milldrill
  --zdrill arg                          drill depth
  --drill-feed arg                      drill feed in [i/m] or [mm/m]
  --drill-speed arg                     spindle rpm when drilling
  --drill-side arg (=auto)              drill side; valid choices are front, 
                                        back or auto (default)
  --drills-available arg                list of drills available
  --onedrill [=arg(=1)] (=0)            use only one drill bit size
  --drill-output arg (=drill.ngc)       output file for drilling
  --milldrill-output arg (=milldrill.ngc)
                                        output file for milldrilling
```