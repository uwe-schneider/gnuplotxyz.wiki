`Set building`

` /castles, cottages, schools, factories, stores/;`

`Parameter cityshare(building)`

` /castles     15`

`  cottages    90`

`  schools     46`

`  factories   35`

`  stores      29 /`

`;`

## * Figure 1: default piechart
`$setglobal gp_title "Figure 1: Default Piechart"`

`$setglobal gp_style piechart`

`$libinclude gnuplotxyz cityshare`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/circles/cityshare_1.svg)

## * Figure 2: default piechart
`$setglobal gp_title "Figure 2: Piechart with different origin and radius"`

`$setglobal gp_xrange no`

`$setglobal gp_yrange no`

`$setglobal gp_pie_xcoordinate   -10`

`$setglobal gp_pie_ycoordinate    40`

`$setglobal gp_pie_radius         20`

`$libinclude gnuplotxyz cityshare`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/circles/cityshare_2.svg)

## * Figure 3: piechart without borders and axis labels
`$setglobal gp_title "Figure 3: Piechart without Borders and Axis Labels"`

`$setglobal gp_border no`

`$setglobal gp_xlabel no`

`$setglobal gp_ylabel no`

`$setglobal gp_xtics  no`

`$setglobal gp_ytics  no`

`$libinclude gnuplotxyz cityshare`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/circles/cityshare_3.svg)

## * Figure 4: piechart without color box
`$setglobal gp_title "Figure 4: Piechart without Color Box"`

`$setglobal gp_colorbox no`

`$libinclude gnuplotxyz cityshare`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/circles/cityshare_4.svg)

## * Figure 5: piechart with custom colors
`$setglobal gp_title "Figure 5: Piechart with custom colors"`

`$setglobal gp_custom_palette yes`

`$setglobal gp_lc_1 darkseagreen`

`$setglobal gp_lc_2 lightcoral`

`$setglobal gp_lc_3 fuchsia`

`$setglobal gp_lc_4 darkorange`

`$setglobal gp_lc_5 cornflowerblue`

`$libinclude gnuplotxyz cityshare`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/circles/cityshare_5.svg)

## * Figure 6: piechart with custom labels
`$setglobal gp_title "Figure 6: Piechart with custom colors"`

`$setglobal gp_label_2 '"Castles"   at 2.5,43.5 center front  textcolor rgb "black" font ",20"'`

`$setglobal gp_label_1 '"Cottages"  at -10,60   center front  textcolor rgb "black" font ",20"'`

`$setglobal gp_label_3 '"Schools"   at -20,30   center front  textcolor rgb "black" font ",20"'`

`$setglobal gp_label_4 '"Factories" at  -7,18   center front  textcolor rgb "black" font ",20"'`

`$setglobal gp_label_5 '"Stores"    at   3,30   center front  textcolor rgb "black" font ",20"'`

`$libinclude gnuplotxyz cityshare`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/circles/cityshare_6.svg)

