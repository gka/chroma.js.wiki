chroma.js

chroma.js is a tiny JavaScript library (12kB) for dealing with colors!

Build Status

Quick-start

Here are a couple of things chroma.js can do for you:

read colors from a wide range of formats
analyze and manipulate colors
convert colors into wide range of formats
linear and bezier interpolation in different color spaces
Here's an example for a simple read / manipulate / output chain:

chroma('pink').darken().saturate(2).hex()
"#ff6c93"
Aside from that, chroma.js can also help you generate nice colors using various methods, for instance to be used in color palette for maps or data visualizations.

chroma.scale(['white','green','blue']).colors(5)
[,,,,]
chroma.js has a lot more to offer, but that's the basic gist of it.

API

chroma

The first step is to get your color into chroma.js. That's what the generic constructor chroma() does. The function is trying to guess the color format for you. For instances, it will recognized any named color from the W3CX11 specification:

chroma('hotpink')
#ff69b4
If there's no matching named color chroma.js checks for a hexadecimal string. It ignores case, the # sign is optional, and the shorter three letter format is recognized as well. So any of these are valid hexadecimal representations: #ff3399, FF3399, #f39, etc.

chroma('#ff3399'); 
chroma('F39');
#ff3399
#ff3399
In addition to hex strings, hexadecimal numbers (in fact, just any number between 0 and 16777215), will be recognized, too.

chroma(0xff3399)
#ff3399
If you pass the RGB channels individually, too. Each parameter must be within 0..255. You can pass the numbers as individual arguments or as array.

chroma(0xff, 0x33, 0x99);
chroma(255, 51, 153);
chroma([255, 51, 153]);
#ff3399
#ff3399
#ff3399
You can construct colors from different color spaces by passing the name of color space as the last argument. Here we define the same color in HSL by passing the hue angle (0-360) and percentages for saturation and l*ightness:

chroma(330, 1, 0.6, 'hsl')
#ff3399
chroma.hsl

Alternatively, every color space has it's own constructor function under the chroma namespace. For a list of all supported color spaces, check the appendix.

chroma.hsl(330, 1, 0.6)
#ff3399
chroma.hsv

chroma.lab

chroma.lch

L: Lightness, c: chroma (0-1), h: hue (0-1).

chroma.lch(80, 40, 130);
chroma(80, 40, 130, 'lch');
#aad28c
#aad28c
chroma.hcl

You can use hcl instead of Lch, too. It is all the same, except that lightness and hue channels are switched to be more consistent with HSL.

chroma.hcl(130, 40, 80);
chroma(130, 40, 80, 'hcl');
#aad28c
#aad28c
chroma.cmyk

cyan, magenta, yellow, black, each between 0 and 1.

chroma.cmyk(0.2, 0.8, 0, 0);
chroma(0.2, 0.8, 0, 0, 'cmyk');
#cc33ff
#cc33ff
chroma.gl

GL is a variant of RGB(A), with the only difference that the components are normalized to the range of 0..1.

chroma.gl(0.6, 0, 0.8);
chroma.gl(0.6, 0, 0.8, 0.5);
chroma(0.6, 0, 0.8, 'gl');
#9900cc
#9900cc
#9900cc
chroma.temperature

light 2000K, bright sunlight 6000K. Based on Neil Bartlett's implementation.

chroma.temperature(2000); // candle light
chroma.temperature(3500); // sunset
chroma.temperature(6000); // bright sunlight
#ff8a13
#ffc38a
#fff3ef
The effective temperature range goes from 0 to about 20000 Kelvin:

f = function(i) {
    return chroma.temperature(i * 20000)
}
00.51
chroma.mix

Simplest way. Mix two colors can be achieved in multiple ways. Change the mix ratio by passing a value between 0 and 1 as third parameter. In the following example, red will be mixed with blue.

chroma.mix('red', 'blue');
chroma.mix('red', 'blue', 0.25);
#7f007f
#bf003f
The color mixing produces different results based on what color space the colors are interpolated in. The default color space is rgb but in the following example we interpolate in Lab instead.

chroma.mix('red', 'blue', 0.5, 'rgb');
chroma.mix('red', 'blue', 0.5, 'hsl');
chroma.mix('red', 'blue', 0.5, 'lab');
chroma.mix('red', 'blue', 0.5, 'lch');
#7f007f
#ff00ff
#ca0088
#fa0080
chroma.blend

Blends two colors using RGB channel-wise blend functions. Valid blend modes are multiply, darken, lighten, screen, overlay, burn, and dogde.

chroma.blend('4CBBFC', 'EEEE22', 'multiply');
chroma.blend('4CBBFC', 'EEEE22', 'darken');
chroma.blend('4CBBFC', 'EEEE22', 'lighten');
#46ae21
#4cbb22
#eeeefc
chroma.random

Returns a random color.

chroma.random();
chroma.random();
chroma.random();
#1ef346
#88fa0a
#6357d8
chroma.contrast

Computes the WCAG contrast ratio between two colors. A minimum contrast of 4.5:1 is recommended to ensure that text is still readable against a background color.

// contrast smaller than 4.5 = too low
chroma.contrast('pink', 'hotpink');
// contrast greater than 4.5 = high enough
chroma.contrast('pink', 'purple');
1.721
6.124
chroma.brewer

chroma.brewer is an map of ColorBrewer scales that are included in chroma.js for convenience. chroma.scale uses the colors to construct.

chroma.brewer.OrRd
[,,,,,,,,]
chroma.limits

chroma.limits is a little helper function that computes class breaks for you, based on actual data. Let's take a few numbers as sample data.

var data = [3.0,3.5,3.6,3.8,3.8,4.1,4.3,4.4,
            4.6,4.9,5.2,5.3,5.4,5.7,5.8,5.9,
            6.2,6.5,6.8,7.2,9];
chroma.limits supports three different modes: equidistant breaks, quantiles breaks and breaks based on k-means clusting.

equidistant breaks are the most

chroma.limits(data, 'e', 5);
[3,4.2,5.4,6.6,7.8,9]
In the quantile mode, the input domain is divided into classes ensuring that each class contains the same number of input values.

chroma.limits(data, 'q', 5);
[3,4.04,4.78,5.52,6.26,9]
k-means clusters

chroma.limits(data, 'k', 5);
[3,3.6,4.6,5.9,7.2,9]
color

color.alpha

Get and set the color opacity using color.alpha.

chroma('red').alpha(0.5);
chroma('rgba(255,0,0,0.35)').alpha();
#ff0000
0.35
color.darken / brighten

Once loaded, chroma.js can change colors. One way we already saw above, you can change the lightness.

chroma('hotpink').darken();
chroma('hotpink').darken(2);
chroma('hotpink').brighten();
#c93384
#930058
#ff9ce6
color.saturate

You can also saturate colors. chroma.js will use the Lch color space to saturate/desaturate the colors.

chroma('slategray').saturate(); 
chroma('slategray').saturate(2);
#4b83ae
#0087cd
color.desaturate

chroma('hotpink').desaturate();
chroma('hotpink').desaturate(2);
chroma('hotpink').desaturate(3);
#e77dae
#cd8ca8
#b199a3
color.set

Set a channel of a color space.

// change hue to 0 deg (=red)
chroma('skyblue').set('hsl.h', 0);
// set chromacity to 30
chroma('hotpink').set('lch.c', 30);
#eb8787
#ce8ca9
Relative changes work, too:

// half Lab lightness
chroma('orangered').set('lab.l', '*0.5');
// double Lch saturation
chroma('darkseagreen').set('lch.c', '*2');
#a10000
#63c56c
color.get

chroma('orangered').get('lab.l');
chroma('orangered').get('hsl.l');
chroma('orangered').get('rgb.g');
57.582
0.5
69
color.luminance

Returns the relative brightness of any point in a colorspace, normalized to 0 for darkest black and 1 for lightest white according to the WCAG definition.

chroma('white').luminance();
chroma('aquamarine').luminance();
chroma('hotpink').luminance();
chroma('darkslateblue').luminance();
chroma('black').luminance();
1
0.808
0.347
0.066
0
chroma.js also allows you to adjust the luminance of a color. The source color will be interpolated with black or white until the correct luminance is found.

// set lumincance to 50% for all colors
chroma('white').luminance(0.5);
chroma('aquamarine').luminance(0.5);
chroma('hotpink').luminance(0.5);
chroma('darkslateblue').luminance(0.5);
#bbbbbb
#66ceab
#ff9dce
#bcb8d4
By default, this interpolation is done in RGB, but you can interpolate in different color spaces by passing them as second argument:

chroma('aquamarine').luminance(0.5); // rgb
chroma('aquamarine').luminance(0.5, 'lab');
chroma('aquamarine').luminance(0.5, 'hsl');
#66ceab
#69cdaa
#00d68e
color.hex

Finally, chroma.js allows you to output colors in various color spaces and formats.

Most often you will want to output the color as hexadecimal string.

chroma('orange').hex()
"#ffa500"
color.name

Returns the named color. Falls back to hexadecimal RGB string, if the color isn't present.

chroma('#ffa500').name();
chroma('#ffa505').name();
"orange"
"#ffa505"
color.css

Returns a RGB() or HSL() string representation that can be used as CSS-color definition.

chroma('teal').css();
chroma('teal').alpha(0.5).css();
chroma('teal').css('hsl');
"rgb(0,128,128)"
"rgba(0,128,128,0.5)"
"hsl(180,100%,25.1%)"
color.rgb

Returns an array with the red, green, and blue component, each as number within the range 0..255.

chroma('orange').rgb()
[255,165,0]
color.hsl

Returns an array with the hue, saturation, and lightness component. Hue is the color angle in degree (0..360), saturation and lightness are within 0..1. Note that for hue-less colors (black, white, and grays), the hue component will be NaN.

chroma('orange').hsl();
chroma('white').hsl();
[38.82,1,0.5]
[NaN,0,1]
color.hsv

Returns an array with the hue, saturation, and value components. Hue is the color angle in degree (0..360), saturation and value are within 0..1. Note that for hue-less colors (black, white, and grays), the hue component will be NaN.

chroma('orange').hsv();
chroma('white').hsv();
[38.82,1,1]
[NaN,0,1]
color.hsi

Returns an array with the hue, saturation, and intensity components, each as number between 0 and 255. Note that for hue-less colors (black, white, and grays), the hue component will be NaN.

chroma('orange').hsi();
chroma('white').hsi();
[39.64,1,0.55]
[0,0,1]
color.lab

Returns an array with the L, a, and b components.

chroma('orange').lab()
[74.94,23.93,78.95]
color.lch

Returns an array with the Lightness, chroma, and hue components.

chroma('skyblue').lch()
[79.21,25.94,235.11]
color.hcl

Essentially an alias of lch, but with the components in reverse order.

chroma('skyblue').hcl()
[235.11,25.94,79.21]
color.temperature

Estimate the temperature in Kelvin of any given color, though this makes the only sense for colors from the temperature gradient above.

chroma('#ff3300').temperature();
chroma('#ff8a13').temperature();
chroma('#ffe3cd').temperature();
chroma('#cbdbff').temperature();
chroma('#b3ccff').temperature();
1000
2000
4999
10115
15169
color.gl

chroma('33cc00').gl();
[0.2,0.8,0,1]
For a complete list of supported output formats, read the API docs.

color scales

chroma.scale

A color scale, created with chroma.scale, is a function that maps numeric values to a color palette. The default scale has the domain 0..1 and goes from white to black.

f = chroma.scale();
f(0.25);
f(0.5);
f(0.75);
00.51
#bfbfbf
#7f7f7f
#3f3f3f
You can pass an array of colors to chroma.scale. Any color that can be read by chroma() will work here, too. If you pass more than two colors, they will be evenly distributed along the gradient.

chroma.scale(['yellow', '008ae5']);
chroma.scale(['yellow', 'red', 'black']);
00.51
00.51
scale.domain

You can change the input domain to match your specific use case.

// default domain is [0,1]
chroma.scale(['yellow', '008ae5']);
// set domain to [0,100]
chroma.scale(['yellow', '008ae5']).domain([0,100]);
00.51
050100
You can use the domain to set the exact positions of each color.

// default domain is [0,1]
chroma.scale(['yellow', 'lightgreen', '008ae5'])
    .domain([0,0.25,1]);
00.51
scale.mode

As with chroma.mix, the result of the color interpolation will depend on the color mode in which the channels are interpolated. The default mode is RGB:

chroma.scale(['yellow', '008ae5']);
00.51
This is often fine, but sometimes, two-color RGB gradients goes through kind of grayish colors, and Lab interpolation produces better results:

chroma.scale(['yellow', 'navy']);
chroma.scale(['yellow', 'navy']).mode('lab');
00.51
00.51
Other useful interpolation modes could be HSL or Lch, though both tend to produce too saturated / glowing gradients.

chroma.scale(['yellow', 'navy']).mode('lab');
chroma.scale(['yellow', 'navy']).mode('hsl');
chroma.scale(['yellow', 'navy']).mode('lch');
00.51
00.51
00.51
chroma.brewer

chroma.js includes the definitions from ColorBrewer2.org. Read more about these colors in the corresponding paper by Mark Harrower and Cynthia A. Brewer.

chroma.scale('YlGnBu');
chroma.scale('Spectral');
00.51
00.51
To reverse the colors you could simply reverse the domain:

chroma.scale('Spectral').domain([1,0]);
00.51
You can access the colors directly using chroma.brewer.

chroma.brewer.OrRd
[,,,,,,,,]
scale.correctLightness

Sometimes

chroma.scale(['yellow', '008ae5']).mode('lch');
​
chroma.scale(['yellow', '008ae5'])
    .mode('lch')
    .correctLightness();
00.51
00.51
chroma.bezier

chroma.bezier returns a function that performs a bezier interpolate. The input range of the function is [0..1]. Bezier interpolation is always done in Lab space.

// linear interpolation
chroma.scale(['yellow', 'red', 'black']);
// bezier interpolation
chroma.bezier(['yellow', 'red', 'black']);
// convert bezier interpolator into chroma.scale
chroma.bezier(['yellow', 'red', 'black'])
    .scale().colors(5);
00.51
00.51
[,,,,]
Bezier interpolation

chroma.cubehelix

Dave Green's cubehelix color scheme!!

Parameters (description copied from Dave Green):

start color for hue rotation, default=300
rotations: number of rotations (e.g. 1=360°, 1.5=`540°``), default=-1.5
hue: controls how saturated the colour of all hues are. either single value or range, default=1
gamma factor: can be used to emphasise low or high intensity values, default=1
lightness range: default: [0,1] (black -> white)
// use the default helix...
chroma.cubehelix();
// or customize it
chroma.cubehelix()
    .start(200)
    .rotations(-0.5)
    .gamma(0.8)
    .lightness([0.3, 0.8]);
00.51
00.51
You can call cubehelix.scale() to use the cube-helix through the chroma.scale() interface.

chroma.cubehelix()
    .start(200)
    .rotations(-0.35)
    .gamma(0.7)
    .lightness([0.3, 0.8])
  .scale() // convert to chroma.scale
    .correctLightness()
    .colors(5);
[,,,,]
scale.padding

Reduces the color range by cutting of a fraction of the gradient on both sides. If you pass a single number, the same padding will be applied to both ends.

chroma.scale('RdYlBu');
chroma.scale('RdYlBu').padding(0.15);
00.51
00.51
Alternatively you can specify the padding for each sides individually by passing an array of two numbers.

chroma.scale('OrRd');
chroma.scale('OrRd').padding([0.2, 0]);
00.51
00.51
scale.colors

You can call scale.colors(n) to quickly grab n equi-distant colors from a color scale.

chroma.scale('OrRd').colors(5);
chroma.scale(['white', 'black']).colors(12);
[,,,,]
[,,,,,,,,,,,]
scale.classes

If you want the scale function to return a distinct set of colors instead of a continuous gradient, you can set custom class breaks:

chroma.scale('OrRd').classes(5);
chroma.scale('OrRd').classes(8);
00.51
00.51
You can also define custom class breaks by passing them as array:

chroma.scale('OrRd').classes([0,0.3,0.55,0.85,1]);
00.51
Note that this works with any color scale:

chroma.cubehelix()
    .rotations(-0.35)
    .lightness([0.1, 0.8])
    .scale()
    .classes(breaks)
﻿
Quick-start
API
chroma
chroma.hsl
chroma.hsv
chroma.lab
chroma.lch
chroma.hcl
chroma.cmyk
chroma.gl
chroma.temperature
chroma.mix
chroma.blend
chroma.random
chroma.contrast
chroma.brewer
chroma.limits
color
color.alpha
color.darken / brighten
color.saturate
color.desaturate
color.set
color.get
color.luminance
color.hex
color.name
color.css
color.rgb
color.hsl
color.hsv
color.hsi
color.lab
color.lch
color.hcl
color.temperature
color.gl
color scales
chroma.scale
scale.domain
scale.mode
chroma.brewer
scale.correctLightness
chroma.bezier
chroma.cubehelix
scale.padding
scale.colors
scale.classes