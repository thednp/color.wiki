## What is Color?

A TypeScript flavored fork of the excellent [TinyColor](https://github.com/bgrins/TinyColor) optimized for [ColorPicker](https://github.com/thednp/color-picker) and features an improved permissive regular expressions.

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

### Parameters

- _input_: `object` | `string` - a colour in either CSS valid format or RGB, HSL, HWB or HEX object,
- _format_: `undefined` | `hex` | `rgb` | `rgb` | `hsl` | `hwb`.

### Color Getters & Setters

#### get isValid

Checks if the current input value is a valid colour.

```js
const isValidColor = new Color("wombat").isValid;

// => false

const isValidColor = new Color("red").isValid;

// => true
```

#### get isDark

Checks if the current input value is a dark colour, useful when you want to determine the right text colour over the background colour.

```js
const isDarkColor = new Color("red").isDark;

// => true

const isDarkColor = new Color("yellow").isDark;

// => false
```

#### get luminance

Returns the [perceived luminance](http://www.w3.org/TR/2008/REC-WCAG20-20081211/#relativeluminancedef) of a color, in the 0-1 range.

```js
const luminance = new Color("red").luminance;

// => 0.2126
```

#### get brightness

Returns the perceived brightness of a color, in the 0-255 range.

```js
const brightness = new Color("red").brightness;

// => 76.245
```

#### get name

Returns the web colour name closest to the current colour.

```js
const brightness = new Color("rgb(150, 0, 200)").name;

// => darkviolet
```

### Public Methods

#### toRgb

Returns the RGBA colour as a `{r, g, b, a}` object, representing the red, green, blue and alpha components.

```js
const rgb = new Color("red").toRgb();

// => { r: 255, g: 0, b: 0, a: 1 }
```

#### toRgbString

Returns the RGBA component values concatenated into a CSS valid string in RGB/RGBA format.

```js
const rgbString = new Color("red").toRgbString();

// => rgb(255, 0, 0)
```

#### toRgbCSS4String

Returns the RGBA component values concatenated into a CSS4 Module valid string in specific format.

```js
const rgbString = new Color("rgba(255, 0, 0, 0.5)").toRgbCSS4String();

// => rgb(255 0 0 / 50%)
```

#### toHex

Returns the hexadecimal value of the current colour.

```js
const hex = new Color("red").toHex();

// => ff0000
```

#### toHexString

Returns the hexadecimal value of the current colour as a CSS valid string.

```js
const hexString = new Color("red").toHexString();

// => #ff0000
```

#### toHwb

Returns the HWB value of the current colour.

```js
const hwb = new Color("red").toHwb();

// => {h:0, w: 0, b: 0, a: 1}
```

#### toHwbString

Returns the HWB value of the current colour as a CSS valid string. The HWB format is part of the CSS4 Module and only supports CSS4 string in all current modern browsers.

```js
const hwbString = new Color("rgba(255, 0, 0, 0.5)").toHwbString();

// => hwb(0% 0% 0% / 50%)
```

**Note**: the HWB format is relatively new, it may still have issues with the rendering on some browsers.

#### toHsv

Returns the HSVA colour as a `{h, s, v, a}` object, or hue, saturation, brightness value and alpha channel. This method is internally used for the rendering the **ColorPicker** controls.

```js
const hsv = new Color("red").toHsv();

// => {h: 0, s: 1, v: 1, a: 1}
```

The **Color** class doesn't provide a `toHsvString` method as current browsers don't suppor the HSV colour format.

#### toHsl

Returns the HSLA color as a `{h, s, l, a}` object, representing the hue, saturation, lightness and alpha components.

```js
const hsl = new Color("red").toHsl();

// => {h: 0, s: 1, l: 0.5, a: 1}
```

#### toHslString

Returns the HSLA values concatenated into a CSS valid string value in HSL/HSLA format.

```js
const hslString = new Color("red").toHslString();

// => hsl(0, 100%, 50%)
```

#### toHslCSS4String

Returns the HSLA values concatenated into a CSS4 Module valid string value in specific format.

```js
const hslString = new Color("rgb(100%, 0%, 0%, 50%)").toHslCSS4String();

// => hsl(0 100% 50% / 50%)
```

#### setAlpha

Sets the alpha value of the current colour.

**Parameters**

- _alpha_: `number` a new alpha value in the [0-1] range.

```js
const rgbAColor = new Color("red").setAlpha(0.5).toRgbString();

// => rgba(255, 0, 0, 0.5)
```

#### saturate

Saturate the colour with a given amount.

**Parameters**

- _amount_: `number` a saturation value in the [0-100] range.

```js
const saturatedColor = new Color("#e61919").saturate(10).toString();

// => #ff0000
```

#### desaturate

Desaturate the colour with a given amount.

**Parameters**

- _amount_: `number` a saturation value in the [0-100] range.

```js
const desaturatedColor = new Color("#ff0000", "hex").desaturate(10).toString();

// => #e61919
```

#### greyscale

Desaturate the colour with the maximum amount.

```js
const greyscaledColor = new Color("#ff0000", "hex").greyscale().toString();

// => #808080
```

#### lighten

Increase the colour lightness by a given amount.

**Parameters**

- _amount_: `number` a lightness value in the [0-100] range.

```js
const lighterColor = new Color("#ff0000", "hex").lighten(10).toString();

// => #ff3333
```

#### darken

Decrease the colour lightness by a given amount.

**Parameters**

- _amount_: `number` a lightness value in the [0-100] range.

```js
const darkerColor = new Color("#ff0000", "hex").darken(10).toString();

// => #cc0000
```

#### toString

Returns the color value in CSS valid string in the format configured on initialization.

**Parameters**

- _allowShorthand_: `boolean` | `undefined` - when true, if the `format` setting is `hex` and the output matches a certain set of conditions, the shorthand hexadecimal value is the return of this method.

```js
const hexColor = new Color("#006699", "hex").toString(true);

// => #069
```
