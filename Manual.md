# This document is obsolete.  Use the wiki pages from the _sidebar_ instead.

### NAME
pcb2gcode - command-line tool for engraving PCBs using CNCs

### SYNOPSIS
**pcb2gcode** \[options\]

### DESCRIPTION
This manual page documents briefly the **pcb2gcode** command.

**pcb2gcode** is a program that takes the files typically produced by PCB (printed circuit board) designing tools, in particular Gerber (RS-274X) and Excellon (an RS-274C variant) files as parsed by **gerbv**, and produces files that can be used to control a CNC (computer numerical control) milling machine. These files are in G code format (RS-274D/NGC) that can be read, for example, by the linuxcnc EMC2 system.

When these files are executed, an engraving bit is used to remove the surface from a copper covered circuit board, thus creating isolated areas. In another step, holes are drilled into the board at the appropriate positions, and it can be cut out in another step. (For each step, a separate output file is created.)

### OPTIONS
These programs follow the usual GNU command line syntax, with long options starting with two dashes ('-'). A summary of options is included below.

Instead of passing all options on the command line, nearly all options can be stored in a configuration file named _millproject_. There, options are given one per line as _option_=_value_ pairs (without the two dashes), and can be separated by blank lines and commented (everything after a '#' character is treated as a comment). Options that don't take an argument (like **metric**) are entered as _option_=true or _option_=1 there.

Unless configured otherwise, numeric values are in units of inch and inch/minute. When the **--metric** option is given, they are in mm and mm/minute.  For all options that are numeric, units can be specified.  For example, `5 inches` or `300revolutions/second`.  Specified units override the `--metric` option.

**--front** _filename.gbr_ <br>
Engrave the front side according to the given file (typically used in two-sided boards).

**--back** _filename.gbr_ <br>
Engrave the back side according to the given file.

**--outline** _filename.gbr_ <br>
Cut out the board to the shape exposed in the given file. Typically, there is only a polygon in this gerber file. Alternatively, this file can contain a closed line chain (see **--fill-outline**).

**--drill** _filename.cnc_ <br>
Convert the given file (containing drill sizes and positions) to G-code.

**--preamble-text** _filename_ <br>
gcode text preamble file, inserted at the very beginning as a comment. All the round parenthesis will be converted to angled parenthesis (due to gcode's comments limitations). You can use this to include the license header at the top of the gcode output files.

**--preamble** _filename.ngc_ <br>
gcode preamble file, inserted at the very beginning

**--postamble** _filename.ngc_ <br>
gcode postamble file, inserted before M9 and M2

**--g64** _unit_ <br>
maximum deviation from toolpath, overrides internal calculation

For every option **--x** that takes a filename, there is an **--x-output** option that specifies where the resulting G-code is saved, defaulting to _x.gbr_. Instead of giving each output file name, the **--basename** option can be used; the base name will be used as a prefix to the default output file names. You can also specify the output directory with **--output-dir**; if unspecified, the output files will be created in the current directory.

The parameters that define engraving are:

**--zwork** _unit_ <br>
Z-coordinate at which engraving happens

**--zsafe** _unit_ <br>
Z-coordinate for movements between engraving steps

**--mill-feed** _unit/minute_ <br>
feed rate at which engraving takes place (horizontal speed)

**--mill-speed** _rpm_ <br>
spindle speed during engraving (rounds per minute)

**--offset** _unit_ <br>
distance by which the tool movement will be outset from the contours in the gerber file to be engraved. If this distance can't be satisfied because copper areas are too close, a warning will be printed and the line will be drawn between the areas. This behavior can be used to get voronoi-style (flood-filling) areas; simply set the offset to a large value (like 1 inch).

**--extra-passes** _number_ <br>
number of additional isolation passes For each extra pass, engraving is repeated with the offset width increased by half its original value, creating wider isolation areas.

The parameters that define drilling are:

**--zdrill** _unit_ <br>
Z value down to which will be drilled

**--zchange** _unit_ <br>
Z-coordinate for movements with the drill head

**--drill-feed** _unit/minute_ <br>
feed rate for drilling (vertical speed)

**--drill-speed** _rpm_ <br>
spindle speed during drilling (rounds per minute)

**--milldrill** <br>
If **--milldrill** is given, the milling head will be used to drill the holes in the PCB. Holes up to the size of the milling head will be drilled regularly (possibly creating a bigger hole than intended), the other holes are created by moving the head in circles using the feed and infeed parameters used in cutting.

**--drill-side** <br>
use the coordinates for the specified side for drilling.  Valid choices are `front` `back` and `auto`

**--onedrill** <br>
use only one drill bit size

**--nog81** <br>
replace G81 with G0+G1. This option makes the gcode compatible with low-end cnc controllers (like grbl), but also makes it bigger and less clean

Outline cutting takes another set of options:

**--cutter-diameter** _unit_ <br>
amount by half of which the tool path is outset from the shape in the outline file

**--zcut** _unit_ <br>
Z-coordinate indicating where the outline cutting ends

**--cut-feed** _unit/minute_ <br>
feed rate at which outline cutting takes place (horizontal speed)

**--cut-speed** _rpm_ <br>
spindle speed during outline cutting (rounds per minute)

**--cut-infeed** _unit_ <br>
maximum Z distance that is cut away in a single pass (positive value; if less then zcut's value, there will be more than one pass)

**--fill-outline** <a name="fill-outline"></a><br>
If **--fill-outline** is given, it is assumed that the outline file contains not a polygon but a closed chain of lines. The board will be cut along the centres of these lines.

**--outline-width** _unit_ <br>
thickness of the lines that form the outline (if **--fill-outline** is given)

**--cut-front** <br>
cut from the front side. Default is from the back side

**--bridges** _unit_ <br>
add bridges with the given width to the outline cut. **--bridgesnum** bridges will be created for each outline closed line. This option requires **--optimise**

**--zbridges** _unit_ <br>
bridges heigth (Z-coordinates while engraving bridges, default to zsafe)

**--bridgesnum** _number_ <br>
sets the numer of bridges to be created (**--bridgesnum** bridges for each closed line)

The autoleveller feature allows you to mill your project on a surface that isn't at exactly the same height in every point. To use the autoleveller feature you need a probe tool connected to your machine. The autoleveller process is composed by two parts:

 * Initial probing, where the machine "probes" a grid of points and save their heights
 * Actual milling, identical to the standard process, but with an additional Z-correction (based on a bilinear interpolation of the probed points)

Unfortunately each control software (LinuxCNC, Mach3, ...) uses different gcodes for the probing, the parameters and the macros, therefore the output gcode won't be software-independent, and you have to choose the used software with the proper argument.

**--al-front** <br>
enable the autoleveller for the front side

**--al-back** <br>
enable the autoleveller for the back side

**--software** _software_ <br>
the height probing commands are different from software to software. Use this option to select the used software; currently supported softwares are _LinuxCNC_, _Mach3_, _Mach4_ and _custom_. With _custom_ you can specify _al-probecode_, _al-probevar_ and _al-setzzero_, in order to generate gcode for an unsupported software. For compatibility reasons, the custom gcode is much bigger (3-4 times) than the gcode for a supported software.

**--al-x** _unit_ <br>
the width of the probing on the X axis. Higher values increase the levelling precision but also increases the probing time (but not the milling time)

**--al-y** _unit_ <br>
the width of the probing on the Y axis. Higher values increase the levelling precision but also increases the probing time (but not the milling time)

**--al-probefeed** _unit/second_ <br>
probe speed on the Z axis. Higher values decrease the probing time but also increase the wear of the probing tool

**--al-probe-on** _command(s)_ <br>
insert these commands at the start of the probing sequence. You can use this argument to add a M64/M65 command (LinuxCNC) to automatically enable the probe tool. Use a at sign (@) to insert a newline

**--al-probe-off** _command(s)_ <br>
insert these commands at the end of the probing sequence, replacing the standard M0 command. You can use this argument to add a M64/M65 command (LinuxCNC) to automatically disable the probe tool. Use a dollar sign ($) to insert a newline

**--al-probecode** _code_ <br>
custom Z probe code. For example, LinuxCNC uses _G38.2_ while Mach3, Mach4 and TurboCNC use _G31_. If unspecified, _G31_ will be used. This option is relevant only when **--software**=_custom_

**--al-probevar** _number_ <br>
custom Z probe code result variable. For example, LinuxCNC uses _5063_ while Mach3, Mach4 and TurboCNC use _2002_. If unspecified, _2002_ will be used. This option is relevant only when **--software**=_custom_

**--al-setzzero** _code_ <br>
custom gcode for setting the actual height as the zero of the Z axis. For example, LinuxCNC uses _G10 L20 P0 Z0_ while Mach3, Mach4 and TurboCNC use _G92 Z0_. If unspecified, _G92 Z0_ will be used. This option is relevant only when **--software**=_custom_

These options govern the general behavior of **pcb2gcode**:

**--optimise** <br>
optimise output gcode, reducing its output size up to 95%, while accepting a very little loss of precision

**--dpi** _dpi_ <br>
resolution used internally (defaults to 1000). If the software freezes during the layer exporting, try to increasethe dpi value. Sane values for dpi are 1000/2000 for through-hole PCBs and 2000/4000 dpi for SMD PCBs.

**--mirror-absolute** <br>
mirror operations on the back side along the Y axis instead of the board center, which is the default

**--svg** <br>
output SVG file (EXPERIMENTAL)

**--metric** <br>
use metric units for parameters. Does not affect output code

**--metricoutput** <br>
use metric units for output code

**--zero-start** <br>
set the starting point of the project at (0,0). With this option, the projet will be between (0,0) and (max_x_value, max_y_value) (positive values)

The only options that can't be used in the _millproject_ file are the common ones and noconfigfile: 

**--noconfigfile** <br>
Disable the parsing of the millproject file. Use this option if you want to manually pass all the arguments as command line parameters

**-?, --help** <br>
Show summary of options.

**-v, --version** <br>
Show version of program.

### SEE ALSO
**gerbv**(1),
**pcb**(1).

For further information about **pcb2gcode**, see the project wiki https://github.com/pcb2gcode/pcb2gcode/wiki/Manual.

### AUTHOR
pcb2gcode was written by Patrick Birnzain, loosely based on an earlier program of the same name by Jeff Prothero (Cynbe ru Taren), which in term was based even more loosely on Matthew Sager's gerber_to_gcode.

This manual page was written by chrysn &lt;chrysn@fsfe.org&gt; and Nicola Corna &lt;nicola@corna.info&gt; for the Debian project (and may be used by others).