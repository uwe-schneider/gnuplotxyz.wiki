`sets`

`scenario     Scenarios     /Coal,Biomass,"Biomass Above Coal","Biomass Below Coal",Solar/`

`CoalBiomass(Scenario)      /Coal,Biomass/`

`Observation  Observations  /1*100/,`

`item         Items         /price,energy,reference/`

`;`

`Parameters example(scenario,Observation,item),deviation(scenario,Observation,item);`

`example(CoalBiomass,Observation,"price")= ord(Observation);`

`example("Coal",Observation,"energy")    = Uniform(1,100) + ord(Observation);`

`example("Biomass",Observation,"energy") = Uniform(1,100) + ord(Observation);`

## *$setglobal gp_ppt yes
## *$setglobal gp_term wxt
## *$setglobal gp_term svg
## * Normal Plot
`$setglobal gp_lc_1 dimgray`

`$setglobal gp_lc_2 limegreen`

`$setglobal gp_lwidth 1.5`

`$setglobal gp_fontsize 18`

`$setglobal gp_title "Normal plot with custom line colors, line width, and font size"`

`$libinclude gnuplotxyz example price energy`

`execute "sleep 1";`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/example_functions/function_plot_plot.gif)

## * Deviation Plot Biomass referenced to coal
`deviation("Biomass Above Coal",Observation,"price") = ord(Observation);`

`deviation("Biomass below Coal",Observation,"price") = ord(Observation);`

`deviation("Biomass Above Coal",Observation,"energy")= example("Biomass",Observation,"energy");`

`deviation("Biomass below Coal",Observation,"energy")= example("Biomass",Observation,"energy");`

## * Biomass above coal fill with red color
`deviation("Biomass Above Coal",Observation,"reference")`

` $(example("Biomass",Observation,"energy") ge example("Coal",Observation,"energy"))`

` = example("Biomass",Observation,"energy");`

`deviation("Biomass Above Coal",Observation,"reference")`

` $(example("Biomass",Observation,"energy") lt example("Coal",Observation,"energy"))`

` = example("Coal",Observation,"energy");`

## * Biomass below coal fill with blue color
`deviation("Biomass below Coal",Observation,"reference")`

` $(example("Biomass",Observation,"energy") lt example("Coal",Observation,"energy"))`

` = example("Biomass",Observation,"energy");`

`deviation("Biomass below Coal",Observation,"reference")`

` $(example("Biomass",Observation,"energy") ge example("Coal",Observation,"energy"))`

` = example("Coal",Observation,"energy");`

`no_gp_legend("Biomass below Coal") = yes;`

`$setglobal gp_lc_1 red`

`$setglobal gp_lc_2 blue`

`$setglobal gp_lwidth 1`

`$setglobal gp_fill "solid 1"`

`$setglobal gp_style filledcurves`

`$setglobal gp_title "Plot deviation from biomass to coal"`

`$libinclude gnuplotxyz deviation price energy reference`

`execute "sleep 1";`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/example_functions/function_plot_deviation.gif)

## * Stack coal biomass and solar and fill space between curves
`example("Solar",Observation,"price")`

` = ord(Observation);`

`example("Biomass",Observation,"energy")`

` = example("Biomass",Observation,"energy")`

` + example("Coal",Observation,"energy");`

`example("Biomass",Observation,"reference")`

` = example("Coal",Observation,"energy");`

`example("Solar",Observation,"energy")`

` = Uniform(1,50) + ord(Observation)`

` + example("Biomass",Observation,"energy");`

`example("Solar",Observation,"reference")`

` = example("Biomass",Observation,"energy");`

`$setglobal gp_lc_1 brown`

`$setglobal gp_lc_2 green`

`$setglobal gp_lc_3 yellow`

`$setglobal gp_style filledcurves`

`$setglobal gp_title "Stack coal biomass and solar and fill space between curves"`

`$libinclude gnuplotxyz example price energy reference`

`execute "sleep 1";`


![](https://github.com/uwe-schneider/gnuplotxyz/blob/master/examples/example_functions/function_plot_coal.gif)

