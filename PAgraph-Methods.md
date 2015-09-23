# PAgraph
## Methods

### `mainGraph(data)`
This is the main method, it takes `data`, apply the `preFetch` function if exist, and render it as the main graph
***

### `comareWith(data)`
The second method do the same as mainGraph but for the comparison graph.
***

### `removeCompare()`
Remove the comparison graph.
***

### `setLegendLabel(label, index)`
Change the legend of the graph with `label`. `index` should be 0 for the main graph and 1 for the comparison one.
***

### `setOpeningTime(open, close)` (only in *daytime* mode)
Draw the icons to define the opening time. `open` and `close` should be between 0 and 23.
***

### `removeOpeningTime()` (only in *daytime* mode)
Remove the opening time icons.