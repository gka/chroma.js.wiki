# Color Scales

Chroma.js comes with support for color scales which aims to simplify the mapping of data values to colors. 

It supports:

* color interpolation in different color spaces
* different classification systems (e.g. quantiles) 
* highly customizable multi-color gradients

## Simple usage

In the simplest case, you would just pass two *colors*. You can pick colors from your scale using *getColor(value)*. The value range is 0 to 1.

	scale = new chroma.ColorScale({
		colors: ['#F7E1C5', '#6A000B']
	})
	scale.getColor(0.23)

![Simple scale](https://github.com/gka/chroma.js/raw/master/demo/cont-hsv.png)

Using the *mode* option you can set the color space, in which the colors should be interpolated. The default mode is *hsv*. The following example would interpolate in **H**ue **C**hroma **L**ightness color space. See all [supported color space](https://github.com/gka/chroma.js/wiki/Color-Spaces). 

	scale = new chroma.ColorScale({
		colors: ['#F7E1C5', '#6A000B'],
		mode: 'hcl'
	})

![CSL scale](https://github.com/gka/chroma.js/raw/master/demo/cont-csl.png)


## Data-specific color scales

In most cases your data is not in the range of [0..1], so you want to tell the color scale a bit about your data. In the next example, we pass the minimum and maximum value through the *limits* parameter. You can now pick colors for values within your data range.

	scale = new chroma.ColorScale({
		colors: ['#F7E1C5', '#6A000B'],
		limits: [0, 10000]
	})
	scale.getColor(2040)
	
You can use the *limits* parameter to convert the continuous scale into a scale with a distinct number of classes. In the next example you see a color scale with five equal interval casses:

	scale = new chroma.ColorScale({
		colors: ['#F7E1C5', '#6A000B'],
		limits: [0, 2000, 4000, 6000, 8000, 10000]
	})

![Equal interval scale](https://github.com/gka/chroma.js/raw/master/demo/equal-csl.png)

### Auto-generated limits
	
Chroma.js comes with a handy utility function **chroma.limits()** that helps you to fill in the limits array. For instance, the following would create the same five-class equidistant color scale as in the last example:

	data = [1194, 0, 9617, 10000, 4273, ...] 
	scale = new chroma.ColorScale({
		colors: ['#F7E1C5', '#6A000B'],
		limits: chroma.limits(data, 'equal', 5)
	})

The data object/array must be passed in the first parameter. 

The **limits()** function currently supports four types of scales: *continuous*, *equal*, *quantiles*, *k-means*. For the type parameter, it's enough to pass the first letter *c*,*e*,*q*,*k*. 

	scale = new chroma.ColorScale({
		colors: ['#F7E1C5', '#6A000B'],
		limits: chroma.limits(data, 'quant', 5)
	})

![Quantiles scale](https://github.com/gka/chroma.js/raw/master/demo/quant-csl.png)

	scale = new chroma.ColorScale({
		colors: ['#F7E1C5', '#6A000B'],
		limits: chroma.limits(data, 'k-means', 5)
	})

![k-means clustering scale](https://github.com/gka/chroma.js/raw/master/demo/kmeans-csl.png)

The descriptions are written by [Gabriel Florit](http://gabrielflor.it/blog-choropleth-classification-systems):

* *equal*: In the **equal intervals** classification system, the entire range of values is divided equally into the desired number of intervals. 
* *quantiles*: In the **quantiles** system, each class is of equal size - each class has the same number of values.
* *k-means*: The **k-means clustering** system creates classes of values such that the sum of the squared distance from each value to the center of its respective class is minimized.
* *continuous*: Equivalent to choosing equal intervals and increasing the number of classes to infinity. Would just return [min, max]


## Complex color scales

The following example creates the "hot" scale which goes from black to red to yellow to white (taken from [Flare Visualization Toolkit](https://github.com/prefuse/Flare/blob/master/flare/src/flare/util/palette/ColorPalette.as#L117)).

	hot = new chroma.ColorScale({
		colors: ['#000000','#ff0000','#ffff00','#ffffff'],
		positions: [0,.25,.75,1],
		mode: 'rgb'
	})

![hot scale](https://github.com/gka/chroma.js/raw/master/demo/hot.png)