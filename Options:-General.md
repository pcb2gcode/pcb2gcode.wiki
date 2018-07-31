# Options: General

`pcb2gcode --help` shows all the command-line options available.

## `millproject` file

If a file called `millproject` is available, pcb2gcode will read options from it.  This can be a convenient way to save the options together with the project.

## Units

All options that have units of length, speed, time, etc, can be specified with units.  Many common units are supported so if you just try a common one, it will probably work.  Units must be correct, however, so "60mm" is not a valid speed.  You probably meant "60mm/minute" or "1mm/s".  You can mix SI and imperial units however you like and extra spaces are generally tolerated.

You shouldn't use parameters without units because it's confusing.  For the sake of backwards-compatibility, they default to either inches or millimeters, depending if you specified the `--metric=true` option.