Welcome to the gnuplotxyz wiki!

# GNUPLOTXYZ.GMS 

A Windows based GAMS Interface to GNUPLOT

Uwe A. Schneider

* Credits
* [Description](https://github.com/uwe-schneider/gnuplotxyz/wiki/_new#description)
* [Download](https://github.com/uwe-schneider/gnuplotxyz/wiki/_new#download-and-installation)
* [2D Syntax](https://github.com/uwe-schneider/gnuplotxyz/wiki/_new#2d-plot-syntax)
* 3D Syntax
* Examples
* Options
* Modification

# Credits

This software interface was largely developed by [Uwe Schneider ](https://www.fnu.uni-hamburg.de/en/staff/schneider.html).  Credit goes to [Bruce McCarl](http://agecon2.tamu.edu/people/faculty/mccarl-bruce/) who initiated the project and did some initial programming and to [Thomas Rutherford](http://www.mpsge.org/inclib/tools.htm). Tom's existing gnuplot interface provided useful guidance. Additional contributions were made by Michael Bussieck and Armin Pruessner from [GAMS Development Corporation](https://www.gams.com/). Thanks also to Hans-Bernhard Broeker from the [Gnuplot](http://www.gnuplot.info/)team.

There is (almost) no technical support. Bug reports/fixes are welcome. 

([back to top](https://github.com/uwe-schneider/gnuplotxyz/wiki/_new#gnuplotxyzgms))

# Description

Gnuplotxyz.gms allows users to plot data from GAMS runs in GNUPLOT .  It is somewhat similar to the GNUPLOT interface created by Thomas Rutherford . 

Gnuplotxyz.gms is user friendly as only one single line is needed to produce a good plot. Nevertheless, many of the default options can be changed by using optional statements as illustrated below. In addition, one can modify the gnuplotxyz.gms file for personal needs and preferences.  

([back to top](https://github.com/uwe-schneider/gnuplotxyz/wiki/_new#gnuplotxyzgms))

# Download and Installation  

Download and install the latest version of gnuplot for windows from [http://www.gnuplot.info/download.html](http://www.gnuplot.info/download.html). When installing make sure to select the option "Add application directory to your PATH environment variable". (see below)

![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/instructions/pathvariable.png)

Copy the file  gnuplotxyz.gms to the .\inclib subdirectory of your GAMS system directory.

([back to top](https://github.com/uwe-schneider/gnuplotxyz/wiki/_new#gnuplotxyzgms))

# 2D Plot Syntax  
## 2D Plot - No loop, no histogram

The data to be graphed as 2D-plot must be contained in a three dimensional parameter (a parameter which has three sets/indexes/dimensions). The number of elements in the first argument determines the number of different lines in a plot. The number of elements in the second argument determines the number of points on a particular line. The order of elements in the second index determines how the different data points pertaining to one line are connected. The remaining argument (third index) must contain at least two set elements of which one represents the x-axis and a second the y-axis coordinates. If you choose styles with error bars you may need to give additional values (see examples).

minimum syntax
$libinclude gnuplotxyz <parameter name> <xaxis element> <yaxis element>

multiple plots in sequence with custom formatting
[$setglobal < global variable name> < value>]
[$setglobal < global variable name> <value>]
$libinclude gnuplotxyz < parameter name> <xaxis element> <yaxis element>
[$setglobal < global variable name> <value>]
[$libinclude gnuplotxyz < parameter name> <xaxis element> <yaxis element>]

## 2D - No loop, special styles

Note, depending on how many data columns will be provided, gnuplot may use different calculations (see errorlines, errorbars)

### histograms with 2 dimensions

Applies automatically to parameters with 2 indexes. Only use one argument after $libinclude gnuplotxyz!

[$setglobal gp_hist "clustered gap 2"]
[$setglobal gp_hist "rowstacked"]
[$setglobal gp_hist "columnstacked"]
$libinclude gnuplotxyz < parameter name>

### histograms with 3 dimensions

Applies automatically to parameters with 3 indexes and one argument after $libinclude gnuplotxyz.

$libinclude gnuplotxyz < parameter name>
xerrorlines, xerrorbars

$setglobal gp_style " xerrorlines"
$libinclude gnuplotxyz < parameter name> <xvalue> <yvalue> <xdelta>
or
$libinclude gnuplotxyz < parameter name> <xvalue> <yvalue> <xlowvalue> <xhighvalue>
yerrorlines, yerrorbars

$setglobal gp_style " yerrorbars"
$libinclude gnuplotxyz < parameter name> <xvalue> <yvalue> <ydelta>
or
$libinclude gnuplotxyz < parameter name> <xvalue> <yvalue> <ylowvalue> <yhighvalue>
candlesticks (Note: low value < opening value < closing value < high value)

$setglobal gp_style "candlesticks"
$libinclude gnuplotxyz < parameter name> <xvalue> <opening value> <low value> <high value> <closing value>
xyerrorlines,xyerrorbars

$setglobal gp_style " xyerrorlines"
$libinclude gnuplotxyz < parameter name> <xvalue> <yvalue> <xdelta> <ydelta>
or
$libinclude gnuplotxyz < parameter name> <xvalue> <yvalue> <xlowvalue> <xhighvalue> <ylowvalue> <yhighvalue>

## 2D - Loop

Outside (above) loops:
$libinclude gnuplotxyz
[$setglobal gp_loop1  <setname1>]
[$setglobal gp_loop2  <setname2>]
[$setglobal gp_loop3  <setname3>]
[$setglobal gp_loop4  <setname4>]
The statements in square brackets above are optional. If used, the title of the graph will show the current element of the loop. You can "unset" the values of these variables by assigning "no" or "0" (see below).


Inside loops:
$libinclude gnuplotxyz <parameter name> <xaxis element> <yaxis element>

After loop:
[$setglobal gp_loop1  no]
[$setglobal gp_loop2  no]
[$setglobal gp_loop3  no]
[$setglobal gp_loop4  no]

## 3D Syntax  ([back to top](https://github.com/uwe-schneider/gnuplotxyz/wiki/_new#gnuplotxyzgms))
## 3D - No loop

The data to be graphed as 3D-plot must be contained in a four dimensional parameter (a parameter which has four sets/indexes/dimensions).  The number of elements in the first argument determines the number of different planes in a plot.  The number of elements in the second argument determines the number of x-axis values. The number of elements in the third argument determines the number of y-axis values. The order of the elements in the second and third index determines how the different data points pertaining to one plane are connected. The remaining argument (fourth index) must contain at least three set elements of which one represents the x-axis, another one the y-axis coordinate, and a third one the z-axis coordinate.

$libinclude gnuplotxyz <parameter name> <xaxis element> <yaxis element> <zaxis element>
## 3D - Loop

Outside (above) loops:
$libinclude gnuplotxyz 
[$setglobal gp_loop1  <setname1>]
[$setglobal gp_loop2  <setname2>]
[$setglobal gp_loop3  <setname3>]
[$setglobal gp_loop4  <setname4>]
The statements in square brackets above are optional. If used, the title of the graph will show the current element of the loop. You can "unset" the values of these variables by assigning "no" or "0" (see below).

Inside loops:
$libinclude gnuplotxyz <parameter name> <xaxis element> <yaxis element> <zaxis element>

After loop:
[$setglobal gp_loop1  no]
[$setglobal gp_loop2  no]
[$setglobal gp_loop3  no]
[$setglobal gp_loop4  no]









