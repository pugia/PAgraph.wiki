# PAgraph
## Data models
Based on the kind of graph you need to pass data formatted in a different way
### `history`
History mode require an array with any lenght of elements with this structure:
* `label` a string with the label on the X axis
* `value` the number that will be represented

##### example
```
[
	{ "label": "05 Jun 15", "value": 536 },
	{ "label": "06 Jun 15", "value": 513 },

	...

	{ "label": "27 Jun 15", "value": 159 },
	{ "label": "28 Jun 15", "value": 486 }
]
```
***
### `weekday`
In weekday mode you have to pass an array of 7 elements, with this structure:
* `label` a string with the day of the week
* `value` the number that will be represented

##### example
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
***
### `daytime`
History mode require an array made of 24 elements with this structure: 
* `label` a number with the hour of the day
* `value` the number that will be represented

##### example
```
[
	{ "label": 0, "value": 292 },
	{ "label": 1, "value": 119 },
	{ "label": 2, "value": 121 },
	{ "label": 3, "value": 391 },
	{ "label": 4, "value": 266 },
	{ "label": 5, "value": 226 },
	{ "label": 6, "value": 398 },
	{ "label": 7, "value": 122 },
	{ "label": 8, "value": 139 },
	{ "label": 9, "value": 210 },
	{ "label": 10, "value": 307 },
	{ "label": 11, "value": 386 },
	{ "label": 12, "value": 138 },
	{ "label": 13, "value": 374 },
	{ "label": 14, "value": 397 },
	{ "label": 15, "value": 364 },
	{ "label": 16, "value": 160 },
	{ "label": 17, "value": 252 },
	{ "label": 18, "value": 213 },
	{ "label": 19, "value": 350 },
	{ "label": 20, "value": 213 },
	{ "label": 21, "value": 247 },
	{ "label": 22, "value": 204 },
	{ "label": 23, "value": 183 }
]
```