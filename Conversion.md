<h2 id="ColorSpaces">Color Spaces</h2>

<h3 id="Hsl">Hsl</h3>

```js
const TinyColor = require("tinycolor_v3");

let color = new TinyColor("#80cee1");

console.log(color.hsl) // {"h":191.75257731958763,"s":0.6178343949044586,"l":0.692156862745098,"a":1}
console.log(color.hslString) // hsl(192%, 62%, 69%)
```
<h3 id="Hsv">Hsv</h3>

```js
const TinyColor = require("tinycolor_v3");

let color = new TinyColor("#80cee1");

console.log(color.hsv) // {"h":191.75257731958763,"s":0.4311111111111111,"a":1}
console.log(color.hsvString) // hsv(91.8, 43.1, 88.2)
```

***
