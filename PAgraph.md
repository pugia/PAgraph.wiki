# PAgraph
## Default configurations
```
$('#graph').PAgraph({	
	mode: 'history',
	filter: {
		mode: 'daily',
		labels: ['daily', 'weekly', 'monthly']
	},
	config: {
		graph: [{
			color: '#88B8C4',
			legend: 'metric',
			format: null
		}, {
			color: '#808E96',
			legend: 'compare',
			format: null
		}],
		grid: {
			x: {
				show: true,
				color: '#E2E6E9',
				label: '#C1C1C1',
				openTime: false
			},
			y: {
				show: true,
				color: '#C6CED3',
				label: '#C1C1C1',
				format: null
			}
		}
	},
	lineInterpolation: 'cardinal',
	preFetch: null,				
});
```
***
### • [Options](PAgraph-Options)
### • [Data models](PAgraph-Data-models)
### • [Examples](PAgraph-Examples)