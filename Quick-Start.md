## Quick Start

### Install

```js
npm install @thednp/color
```

### Usage

```js
import Color from "@thednp/color";

// provide a web colour, the constructor will determine
const myHEXColor = new Color("red", "hex");
// => { r: 250, g: 0, b: 0, a: 1, ok: true, originalInput: 'red', ...}

// provide a CSS4 valid string
const myRGBColor = new Color("hwb(15deg 0% 0% / 90%)", "rgb");
// => { r: 255, g: 63.75, b: 0, a: 0.9, originalInput: 'hwb(15deg 0% 0% / 90%)', …}

// provide a CSS like string of specific format
const myRGBColor = new Color("hsv 120 80 50", "rgb");
// => { r: 25.5, g: 127.5, b: 25.5, a: 1, ok: true, originalInput: 'hsv 120 80 50', ...}

// provide a number
const myHSLColor = new Color("075", "hsl");
// => {r: 0, g: 119, b: 85, a: 1, originalInput: '075', ...}
```

### Tree Shake

You can import directly the tools you need:

```js
import rgbToHsl from "@thednp/color/src/convert/rgbToHsl";

const myHSLColor = rgbToHsl(0.5, 0.5, 0.5);
// => {h: 0.883, s: 0.677, l: 0.465}
```

_Keep in mind that convert utilities always use and return values in [0-1] range._
