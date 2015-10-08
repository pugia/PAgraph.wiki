# PAgraph
## Methods

### `initGraph(index_wanted, color, legend, format)`
This method create the graphic elements for the graph to be drawn. `index_wanted` represent the desired index of graph.

This method return the promise of a deferred object. When it is resolved it pass the generated index.

***

### `setData(data, index)`
This set the data for the graph at the given index

This method return the promise of a deferred object.

***

### `draw()`
Animate the graph with the given data

***

### `removeGraph(index)`
Flatten the graph at the given index and then remove the structure from the DOM

***

### `setLegendLabel(label, index)`
Change the legend of the graph at the given with `label`.
***

### Example
```
var graph = $('#graph').PAgraph({
	mode: 'vertical_bar'
});

$.when(graph.initGraph(0)).done(function(index) {
	$.when(graph.setData(result.data, index)).done(function() {
		graph.draw();
	});
});
```