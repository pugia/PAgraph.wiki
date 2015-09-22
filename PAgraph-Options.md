# PAgraph
## Options
In `PAgraph()` function you can configure various aspect of the graph

### Params
***
#### `mode`
This define the type of graph you want to render, there are three kind of graph:

| mode | description |
|------|-------------|
| history | This kind of graph is used to represent data within a specified period, compared with something in the same period |
| weekday | The weekday graph shows data grouped by the day of the week |
| daytime | This graph represent the data flow grouped by the time of the day |

***
#### `filter` only in *history* mode
This parameter define the default filter for the graph in history mode, it is an object of two elements:
* `mode` default mode between `daily`, `weekly` and `monthly`
* `labels` array of three elements with the labels for the filters' buttons

Note that filters are not always available:
* `daily` when there are more than 28 points and less than 60 points (default) 
* `weekly` when there are more than 28 points (default when points > 40)
* `monthly` when there are more than 120 points

***
#### `config`
This is where you can configure the appearance of the graph

##### graph
The element `graph` is an array of object with two elements:
* `color` the color of the graph
* `legend` the label of the graph shown in the legend, it's possible to edit this using the method `setLegendLabel(label, index)`
* `format` see [Number format](Number-format)

##### grid
The element `grid` is made of the two axis object `x` and `y`. Each one has these parameters:
* `show` whether to show the grid
* `color` color of the grid
* `label` the color of labels, if *null* labels will not be displayed
* `openTime` whether to show the indication of opening time in daytime mode (**only on X axis**)
* `format` see [Number format](Number-format) (**only on Y axis**)

***
### `lineInterpolation`
In history mode this is the method used by D3 to interpolate the line between the points, all possible options are listed [here](https://github.com/mbostock/d3/wiki/SVG-Shapes#line_interpolate). Default value is `cardinal`

***
### `preFetch`
Optional function that want as parameter the data that the graph is going to render. It's useful when you receive the data with a structure different from the required one for the graph mode.

This function must return an array with the data processed.
```
preFetch: function(data) {
	// do something on data
	return data;
}
```