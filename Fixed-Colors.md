`Sets`

`Machinery     /Tractor,Combine,Trailer/,`

`Observation   /1*12/,`

`DateItem          /price,quantity/;`

`Parameters`

`fixedcol_line(Machinery,Observation,DateItem)`

`fixedcol_hist(Machinery,DateItem)`

`;`

`fixedcol_line(Machinery,Observation,"price")`

` = ord(Observation)+20-ord(Machinery);`

`fixedcol_line(Machinery,Observation,"quantity")`

` = ord(Observation);`

`fixedcol_hist(Machinery,DateItem)`

` = uniform(10,20);`

`$setglobal gp_lwidth 3`

`$setglobal gp_lc_1 blue`

`$setglobal gp_lc_2 red`

`$setglobal gp_lc_3 yellow`

`$setglobal gp_fontsize 18`

## * Line plots with fixed colors
`$setglobal gp_fixcolor_set Machinery`

`$setglobal gp_title "All set elements are active"`

`$libinclude gnuplotxyz fixedcol_line quantity price`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/fixedcolors/fixedcol_line_set.svg)

`fixedcol_line("Combine",Observation,DateItem)  = 0;`

`$setglobal gp_title "COMBINE is inactive, color fixing is switched on"`

`$libinclude gnuplotxyz fixedcol_line quantity price`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/fixedcolors/fixedcol_line_is.svg)

`$setglobal gp_fixcolor_set no`

`$setglobal gp_title "COMBINE is inactive, color fixing is switched off again"`

`$libinclude gnuplotxyz fixedcol_line quantity price`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/fixedcolors/fixedcol_line_is.svg)

## * Histograms with fixed colors
`$setglobal gp_lwidth 3`

`$setglobal gp_lc_1 brown`

`$setglobal gp_lc_2 orange`

`$setglobal gp_lc_3 pink`

`$setglobal gp_fontsize 18`

`$setglobal gp_xlabel no`

`$setglobal gp_ylabel no`

`$setglobal gp_fixcolor_set Machinery`

`$setglobal gp_title "All set elements are active"`

`$libinclude gnuplotxyz fixedcol_hist`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/fixedcolors/fixedcol_hist_set.svg)

`fixedcol_hist("Combine",DateItem)  = 0;`

`$setglobal gp_title "COMBINE is inactive, color fixing is switched on"`

`$libinclude gnuplotxyz fixedcol_hist`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/fixedcolors/fixedcol_hist_is.svg)

`$setglobal gp_fixcolor_set no`

`$setglobal gp_title "COMBINE is inactive, color fixing is switched off again"`

`$libinclude gnuplotxyz fixedcol_hist`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/fixedcolors/fixedcol_hist_is.svg)

`display gp_xyz_fixed_col,gp_xyz_ind_col,gp_hex_color_name;`

