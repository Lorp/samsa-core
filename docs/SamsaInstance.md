[_Samsa docs_](index.md)

## SamsaInstance object

### Description

The `SamsaInstance` object is ...

### Constructor

* `new SamsaInstance(font, axisSettings, options)`  
Creates an instance of `font` (a `SamsaFont`) at the designspace location given by `axisSettings`, an object of axis values in user coordinates keyed by axis tag, e.g. `{wght: 650, opsz: 36}`. Axes not specified take their default values. All properties of options are optional, with defaults indicated in square brackets below.
	* `options.avar1` set `false` to skip the avar version 1 per-axis segment maps: the tuple stays as normalized linearly from fvar [true]
	* `options.avar2` set `false` to skip the avar version 2 ItemVariationStore deltas [true]
	* `options.name` is a name for the instance
	* `options.ppem` is the pixels-per-em size of the instance

	With both `avar1` and `avar2` set `false`, the instance is drawn as if the font had no avar table. Version 2’s deltas are computed from version 1’s output, so `{avar1: false, avar2: true}` feeds the version 2 ItemVariationStore linear values: this is a diagnostic view that no real renderer produces. The other ItemVariationStores (MVAR, HVAR, COLR etc.) and gvar always use the final `tuple`, whichever stages were applied.

	```js
	const linear = new SamsaInstance(font, {opsz: 36}, {avar1: false, avar2: false});
	```

### Instance properties

* `SamsaInstance.userTuple` is the normalized tuple *before* any avar processing
* `SamsaInstance.avar1Tuple` is the tuple after avar version 1 processing; if version 1 was skipped, or the font has no avar table, it is the linear tuple (rounded to 2.14)
* `SamsaInstance.tuple` is the final tuple used for all variations, after both avar stages that were applied
* `SamsaInstance.avar1` and `SamsaInstance.avar2` are booleans recording whether each avar stage was enabled when the instance was made

### Instance methods

* `SamsaInstance.renderText()`  
Returns an SVG string that is ready to display. It takes one argument, `options`. All properties of options are optional, with defaults indicated in square brackets below.
	* `options.text` is the text to be rendered ["hello, world!"]
	* `options.fontSize` is the size of the text in SVG units [12]
	* `options.color` is the 32-bit RGBA color to use [0x000000ff]
	* `options.paletteId` is the palette ID to use for COLR fonts [0]

### Examples

