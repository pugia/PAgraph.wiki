# Data models
Based on the kind of graph you need to pass data formatted in a different way
## `history`
History mode require an array with any lenght of elements with this structure:
* `label` a string with the label on the X axis
* `value` the number that will be represented
#### example
```
[
	{ "label": "05 Jun 15", "value": 536 },
	{ "label": "06 Jun 15", "value": 513 },

	...

	{ "label": "27 Jun 15", "value": 159 },
	{ "label": "28 Jun 15", "value": 486 }
]
```

## `weekday`

#### example
```
[
	{
		"label": "sun",
		"value": 253
	}, 
	{
		"label": "mon",
		"value": 183
	}, 
	{
		"label": "tue",
		"value": 124
	}, 
	{
		"label": "wed",
		"value": 142
	}, 
	{
		"label": "thu",
		"value": 155
	}, 
	{
		"label": "fri",
		"value": 143
	}, 
	{
		"label": "sat",
		"value": 223
	}
]
```