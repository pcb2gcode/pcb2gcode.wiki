# Options: Optimizations

These usually don't need to be changed but if pcb2gcode is running to slowly, changing these can make it run faster in exchange for creating less efficient paths.  The defaults are pretty good and you probably don't need to adjust any of them.

These are the useful options:
```
Optimization options, for faster PCB creation, smaller output files, and different algorithms.:
  --optimise [=arg(=1)] (=1)            Reduce output file size by up to 40% 
                                        while accepting a little loss of 
                                        precision (enabled by default).
  --eulerian-paths [=arg(=1)] (=1)      Don't mill the same path twice if 
                                        milling loops overlap.  This can save 
                                        up to 50% of milling time.  Enabled by 
                                        default.
  --dpi arg (=1000)                     virtual photoplot resolution
  --vectorial [=arg(=1)] (=1)           enable or disable the vectorial 
                                        rendering engine
  --tsp-2opt [=arg(=1)] (=1)            use TSP 2OPT to find a faster toolpath 
                                        (but slows down gcode generation)
```

## `--optimise`

This reduces file size greatly by removing some of the accuracy in the trace.  For example, a curve specified with many points will have some of the points removed so that it's roughly the same shape.  It uses the [Ramer-Douglas-Peucker algorithm](https://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm).  Default is "true".

## `--eulerian-paths`

After computing all the paths, sometimes paths will overlap.  `pcb2gcode` can detect overlapping paths and try to mill only one copy of each path, and then optimize the number of starts so that it will move the mill bit up and down the least number of times possible.  This uses [Hierholzer's algorithm](https://en.wikipedia.org/wiki/Eulerian_path#Hierholzer's_algorithm) slightly modified to make sure that milling that is required to occur in a certain direction still happens in that direction.  The default is "true".

## `--vectorial`

This options uses the Boost geometry library to generate paths from gerber files instead of the gerbv raster library.  It's much faster and it's the only one still developed.  Many other features will silently stop working if this is turned off so you should leave it at default, which is "true".

## `--tsp-2opt`

This will cause `pcb2gcode` to use the [2-opt](https://en.wikipedia.org/wiki/2-opt) algorithm to try and further optimize the order of milling.  This can decrease the time spent moving between the end of one milling path and the start of the next.  The default is "true".
