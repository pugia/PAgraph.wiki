# PAgraph Configuration #
In `PAgraph()` function you can configure various aspect of the graph

## Params
### `mode`
This define the type of graph you want to render, there are three kind of graph:
#### history
This kind of graph is used to represent data within a specified period, compared with something in the same period
#### weekday
The weekday graph shows data grouped by the day of the week
#### daytime
This graph represent the data flow grouped by the time of the day
***
### `filter` only in *history* mode
This parameter define the default filter for the graph in history mode, it is an object of two elements:
* mode
* labels 
