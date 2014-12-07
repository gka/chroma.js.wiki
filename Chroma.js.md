> [Wiki](Home) ▸ **Chroma.js**

Welcome to **chroma.js**, a tiny JavaScript library (8.5kB) for all kinds of color conversions and color scales.

In short, with chroma.js you can convert colors between different color spaces:

```javascript
chroma('#008000').lab() // [ 46.227, -51.698, 49.8968]
chroma.hsl(120,.5,.7).hex() // "#8CD98C" 
chroma.lab(.5,.7,-.4).hex() // "#D22FA5"
chroma('deepskyblue').hex() // "#00bfff"
```

* [How to work with colors](https://github.com/gka/chroma.js/wiki/Colors)
* [Which color spaces are supported?](https://github.com/gka/chroma.js/wiki/Color-Spaces)

The second cool feature of chroma.js is color scales:

```javascript
scale = chroma.scale(['#F7E1C5', '#6A000B'])
scale(0.23).hex() // "#D7A584"
```

* [How to work with color scales](https://github.com/gka/chroma.js/wiki/Color-Scales)

And, last but not least, chroma.js contains a wide range of [pre-defined colors and color scales](https://github.com/gka/chroma.js/wiki/Predefined-Colors).