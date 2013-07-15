Chroma.js now includes a set of named colors and color scales. To include them you need to load the `chroma.colors.js` into your project.

    <script src="chroma.min.js"></script>
    <script src="chroma.colors.js"></script>

The **named colors** are defined by the W3C as [X11 Colors](http://www.w3.org/TR/css3-color/#svg-color). Besides accessing them directly you can basically use the named colors instead of the hexadecimal strings:

```javascript
chroma.colors.azure  // "#f0ffff"
new chroma.Color('azure').hex() // "#f0ffff"
new chroma.ColorScale({
    colors: ['wheat', 'maroon']
});
```

![wheat maroon gradient](https://github.com/gka/chroma.js/raw/c17a9fcd3a6b58d9e5546d3936d07951e9b58c30/demo/wheatmaroon.png)

The **color scales** are taken from [ColorBrewer](http://colorbrewer2.com/), a lovely collection of hand-picked color scales. Note that, depending on how you configure the color scale, eventually colors will be interpolated.

```javascript
chrome.brewer.YlGn[1] // #f7fcb9

new chroma.ColorScale({
    colors: chroma.brewer.RdYlBu
    limits: chroma.limits(data, 'equal', 11)
});
```

![RdYlBl](https://github.com/gka/chroma.js/raw/c17a9fcd3a6b58d9e5546d3936d07951e9b58c30/demo/rdylbu.png)


Here's a view of all included colors and color scales:

![named colors and colorbrewer scales](https://github.com/gka/chroma.js/c17a9fcd3a6b58d9e5546d3936d07951e9b58c30/master/demo/allcolors.png)

