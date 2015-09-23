# PAgraph
## Options
In `PAcounter()` function you set values and format of the number, and define the icon.

### Params
***
#### `main`
This parameter define the main number to show in the counter, it is an object of two elements:
* `value` the effective number to show
* `format` see [Number format](Number-format)

***
#### `diff`
This parameter define the secondary number to show in the counter, it is an object of two elements:
* `value` the effective number to show (if *null* it won't be shown)
* `format` see [Number format](Number-format)

***
#### `icon`
This is the icon that will be placed above the main number.
The URL of the image will be placed in an `<img />` tag.
You can also put directly the HTML code of an SVG file.
