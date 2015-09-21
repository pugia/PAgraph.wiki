# PAgraph
In this library there are two jQuery plugins:
the main one is `PAgraph()`, it's used to render and animate 3 type of graph:
* history
* weekday
* daytime

the second one is `PAcounter()` that can be used to animate a numeric counter

### Requirements
* jQuery >= 1.7.2
* D3.js >= 3.5.0

## Default configurations
##### PAgraph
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
			legend: 'metric'
		}, {
			color: '#808E96',
			legend: 'compare'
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
				label: '#C1C1C1'
			}
		}
	},
	lineInterpolation: 'cardinal',
	preFetch: null,				
});
```
##### PAcounter
```
$('#graph').PAcounter({
	main: {
		value: 0,
		format: {
			decimals: 0,	
			kSeparator: ',',
			dSeparator: '.',
			prefix: '',
			suffix: ''
		}
	},
	diff: {
		value: null,
		format: {
			decimals: 0,	
			kSeparator: '',
			dSeparator: '',
			prefix: '',
			suffix: ''
		}
	},
	icon: null
})
```
***
### Index
* PAgraph
 * options
 * data format
 * examples
* PAcounter
 * options
 * data format
 * examples