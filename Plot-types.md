The following table summarizes available graph types, required arguments, and basic syntax elements:


| Graph Type           | Dimensions | First Argument (%1)    | Second Argument (%2)   | Third Argument (%3)    | Fourth Argument (%4)   | Style (`gp_style`)           |
|----------------------|------------|------------------------|------------------------|------------------------|------------------------|------------------------------|
| Line Graph           | 3          | &lt;Parameter name&gt; | &lt;X-Axis Element&gt; | &lt;Y-Axis Element&gt; |                        | `lines` , `linespoints` etc. |
| Scatter Plot         | 3          | &lt;Parameter name&gt; | &lt;X-Axis Element&gt; | &lt;Y-Axis Element&gt; |                        | `points`                     |
| 3d-Planes            | 4          | &lt;Parameter name&gt; | &lt;X-Axis Element&gt; | &lt;Y-Axis Element&gt; | &lt;Z-Axis Element&gt; |                              |
| Histogram            | 2          | &lt;Parameter name&gt; | –                      | –                      | –                      |                              |
| Clustered Histogram  | 2          | &lt;Parameter name&gt; | –                      | –                      | –                      |                              |
| Spider Plot          | 2          | &lt;Parameter name&gt; | –                      | –                      | –                      | `spiderplot`                 |
| Heatmap              | 3          | &lt;Parameter name&gt; | –                      | –                      | –                      | `heatmap`                    |
| Pie Chart            | 1          | &lt;Parameter name&gt; | –                      | –                      | –                      | `piechart`                   |
| Sector Plot          | 2          | &lt;Parameter name&gt; | –                      | –                      | –                      | `sectorplot`                 |
| Function Plot        | -          | `funtion`              | –                      | –                      | –                      | `lines`, etc.                |






To plot a specific graph type in Gnuplot via gnuplotxyz, you must provide the required arguments and follow the correct syntax for that plot style. Each graph type may require a different number of parameter dimensions and specific plotting options. Detailed, documented examples are available on this wiki to guide you through the process for each graph type.


