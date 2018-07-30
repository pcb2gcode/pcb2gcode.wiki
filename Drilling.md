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
  --drill-front [=arg(=1)]              [DEPRECATED, use drill-side instead] 
                                        drill through the front side of board
  --drill-side arg (=auto)              drill side; valid choices are front, 
                                        back or auto (default)
  --drills-available arg                list of drills available
  --onedrill [=arg(=1)] (=0)            use only one drill bit size
  --metric [=arg(=1)] (=0)              use metric units for parameters. does 
                                        not affect gcode output
  --metricoutput [=arg(=1)] (=0)        use metric units for output
  --optimise [=arg(=1)] (=1)            Reduce output file size by up to 40% 
                                        while accepting a little loss of 
                                        precision (enabled by default).
  --eulerian-paths [=arg(=1)] (=1)      Don't mill the same path twice if 
                                        milling loops overlap.  This can save 
                                        up to 50% of milling time.  Enabled by 
                                        default.
  --bridges arg (=0)                    add bridges with the given width to the
                                        outline cut
  --bridgesnum arg (=2)                 specify how many bridges should be 
                                        created
  --zbridges arg                        bridges height (Z-coordinates while 
                                        engraving bridges, default to zsafe) 
  --tile-x arg (=1)                     number of tiling columns. Default value
                                        is 1
  --tile-y arg (=1)                     number of tiling rows. Default value is
                                        1
  --al-front [=arg(=1)] (=0)            enable the z autoleveller for the front
                                        layer
  --al-back [=arg(=1)] (=0)             enable the z autoleveller for the back 
                                        layer
  --software arg                        choose the destination software (useful
                                        only with the autoleveller). Supported 
                                        programs are linuxcnc, mach3, mach4 and
                                        custom
  --al-x arg                            width of the x probes
  --al-y arg                            width of the y probes
  --al-probefeed arg                    speed during the probing
  --al-probe-on arg (=(MSG, Attach the probe tool)@M0 ( Temporary machine stop. ))
                                        execute this commands to enable the 
                                        probe tool (default is M0)
  --al-probe-off arg (=(MSG, Detach the probe tool)@M0 ( Temporary machine stop. ))
                                        execute this commands to disable the 
                                        probe tool (default is M0)
  --al-probecode arg (=G31)             custom probe code (default is G31)
  --al-probevar arg (=2002)             number of the variable where the result
                                        of the probing is saved (default is 
                                        2002)
  --al-setzzero arg (=G92 Z0)           gcode for setting the actual position 
                                        as zero (default is G92 Z0)
  --dpi arg (=1000)                     virtual photoplot resolution
  --vectorial [=arg(=1)] (=1)           enable or disable the vectorial 
                                        rendering engine
  --zero-start [=arg(=1)] (=0)          set the starting point of the project 
                                        at (0,0)
  --g64 arg                             [DEPRECATED, use tolerance instead] 
                                        maximum deviation from toolpath, 
                                        overrides internal calculation
  --tolerance arg                       maximum toolpath tolerance
  --nog64 [=arg(=1)] (=0)               do not set an explicit g64
  --mirror-absolute [=arg(=1)] (=1)     [DEPRECATED, must always be true] 
                                        mirror back side along absolute zero 
                                        instead of board center
  --mirror-axis arg (=0)                For two-sided boards, the PCB needs to 
                                        be flipped along the axis x=VALUE
  --tsp-2opt [=arg(=1)] (=1)            use TSP 2OPT to find a faster toolpath 
                                        (but slows down gcode generation)
  --output-dir arg                      output directory
  --basename arg                        prefix for default output file names
  --front-output arg (=front.ngc)       output file for front layer
  --back-output arg (=back.ngc)         output file for back layer
  --outline-output arg (=outline.ngc)   output file for outline
  --drill-output arg (=drill.ngc)       output file for drilling
  --milldrill-output arg (=milldrill.ngc)
                                        output file for milldrilling
  --preamble-text arg                   preamble text file, inserted at the 
                                        very beginning as a comment.
  --preamble arg                        gcode preamble file, inserted at the 
                                        very beginning.
  --postamble arg                       gcode postamble file, inserted before 
                                        M9 and M2.
  --no-export [=arg(=1)] (=0)           skip the exporting process
