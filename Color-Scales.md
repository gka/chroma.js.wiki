> [Wiki](Home) ▸ **Color Scales**

**Chroma.js** comes with support for color scales which aims to simplify the mapping of data values to colors. 

It supports:

* color interpolation in different color spaces
* different classification systems (e.g. quantiles) 
* highly customizable multi-color gradients

## Simple usage

In the simplest case, you would just pass two *colors* to chroma.js. You can pick colors from your scale by passing a value in the range of 0 to 1 to it:

```javascript
var scale = chroma.scale(['white', 'red']);
scale(0.5).hex(); // #FF7F7F
```

Specify in which color space the colors should be interpolated by setting the mode. Defaults to "rgb". You can use any of the following spaces:

```javascript
var scale = chroma.scale(['lightyellow', 'navy']);
scale.mode('hsv')(0.5);  // #54C08A
scale.mode('hsl')(0.5);  // #31FF98
scale.mode('lab')(0.5);  // #967CB2
scale.mode('lch')(0.5);  // #D26662
```


## Data-specific color scales

In most cases your data is not in the range of [0..1], so you want to tell the color scale a bit about your data. 

You can specify the input range of your data (defaults to [0..1]).

```javascript
var scale = chroma.scale(['lightyellow', 'navy']).domain([0, 400]);
scale(200);  // #7F7FB0
```

Instead of just passing the minimum and maximum values you can specify custom "stops". chroma.js would now return a distinct set of four different colors:

```javascript
var scale = chroma.scale(['lightyellow', 'navy'])
.domain([0, 100, 200, 300, 400]);
scale(98);  // #7F7FB0
scale(99);  // #7F7FB0
scale(100);  // #AAAAC0
scale(101);  // #AAAAC0
```

If you don't want to pick the stops by hand, you can auto-generate a set of *N* equidistant input classes:

```javascript
chroma.scale(['#eee', '#900']).domain([0, 400], 7);
```

Don't like linear scales? How about logarithmic stops?

```javascript
chroma.scale(['#eee', '#900']).domain([1, 1000000], 7, 'log');
```

For more advanced techniques you need the actual dataset 

```javascript
chroma.scale(['#eee', '#900']).domain(values, 5, 'quantiles');
chroma.scale(['#eee', '#900']).domain(values, 5, 'k-means');
```

Calling .domain() with no arguments will return the current domain.

```
chroma.scale(['white', 'red']).domain([0, 100], 4).domain() // [0, 25, 50, 75, 100]
```


## Complex color scales

The following example creates the "hot" scale which goes from black to red to yellow to white (taken from [Flare Visualization Toolkit](https://github.com/prefuse/Flare/blob/master/flare/src/flare/util/palette/ColorPalette.as#L117)).

```javascript
var hot = chroma.scale(
                       ['#000000', '#ff0000', '#ffff00', '#ffffff'], // colors
                       [0, .25, .75, 1]  // positions
                      )
                       .mode('rgb')
```