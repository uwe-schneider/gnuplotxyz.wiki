`Sets`

`scenario     Scenarios     /Tractor,Combine,Trailer/,`

`obsrvation   Observations  /1*12/,`

`item         Items         /price,quantity/;`

`Parameters`

`example(scenario,obsrvation,item)`

`example_hist(scenario,item)`

`;`

`example(scenario,obsrvation,"price")`

` = ord(obsrvation)+20-ord(scenario);`

`example(scenario,obsrvation,"quantity")`

` = ord(obsrvation);`

`example_hist(scenario,item)`

` = uniform(10,20);`

`$setglobal gp_lwidth 3`

`$setglobal gp_lc_1 blue`

`$setglobal gp_lc_2 red`

`$setglobal gp_lc_3 yellow`

`$setglobal gp_fontsize 18`

## * Line plots with fixed colors
`$setglobal gp_fixcolor_set scenario`

`$setglobal gp_title "All set elements are active"`

`$libinclude gnuplotxyz example quantity price`

![](https://raw.githubusercontent.com/uwe-schneider/gnuplotxyz/master/examples/example_fixedcolors/example_1.svg)

![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/example_fixedcolors/example_1.svg)

`example("Combine",obsrvation,item)  = 0;`

`$setglobal gp_title "COMBINE is inactive, color fixing is switched on"`

`$libinclude gnuplotxyz example quantity price`

![](https://raw.githubusercontent.com/uwe-schneider/gnuplotxyz/master/examples/example_fixedcolors/example_2.svg)

`$setglobal gp_fixcolor_set no`

`$setglobal gp_title "COMBINE is inactive, color fixing is switched off again"`

`$libinclude gnuplotxyz example quantity price`

![](https://raw.githubusercontent.com/uwe-schneider/gnuplotxyz/master/examples/example_fixedcolors/example_3.svg)

## * Histograms with fixed colors
`$setglobal gp_lwidth 3`

`$setglobal gp_lc_1 brown`

`$setglobal gp_lc_2 orange`

`$setglobal gp_lc_3 pink`

`$setglobal gp_fontsize 18`

`$setglobal gp_xlabel no`

`$setglobal gp_ylabel no`

`$setglobal gp_fixcolor_set scenario`

`$setglobal gp_title "All set elements are active"`

`$libinclude gnuplotxyz example_hist`

![](https://raw.githubusercontent.com/uwe-schneider/gnuplotxyz/master/examples/example_fixedcolors/example_4.svg)

`example_hist("Combine",item)  = 0;`

`$setglobal gp_title "COMBINE is inactive, color fixing is switched on"`

`$libinclude gnuplotxyz example_hist`

![](https://raw.githubusercontent.com/uwe-schneider/gnuplotxyz/master/examples/example_fixedcolors/example_5.svg)

`$setglobal gp_fixcolor_set no`

`$setglobal gp_title "COMBINE is inactive, color fixing is switched off again"`

`$libinclude gnuplotxyz example_hist`

![](https://raw.githubusercontent.com/uwe-schneider/gnuplotxyz/master/examples/example_fixedcolors/example_6.svg)
