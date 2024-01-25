## Getting started

Please check out the [Getting Started page](https://github.com/ericyd/salamivg/wiki/Getting-Started)!

## Core concepts

If you prefer to just dive in with some examples, please see [the README](https://github.com/ericyd/salamivg/blob/5f36b2af45cad2796f220dfa300afa748d6fc274/README.md#examples) for some example scripts and outputs. This guide is intended to give a high-level overview of how to use some specific features of SalamiVG.

### Tags

Tags are the heart of SVGs, so they is also the heart of this library. Tags always have a `render()` method which always returns a string representation of the tag. Strings are the primary intended output of the library: the actual visual rendering must happen in a program that can render SVGs such as a browser.

#### Style inheritance

Tags can have child tags. For example, the root `<svg>` tag will have child tags to define the shapes in the SVG. When child tags are added, there are a few special attributes that get inherited automatically:

* `fill`
* `stroke`
* `stroke-width`

This allows for some simplified patterns to declare visual styles for multiple elements, e.g.

```js
svg.fill = '#45abf8'
svg.circle(c) // automatically gets `fill="#45abf8"` attribute added
```

### Numeric precision

Floats are a pain sometimes. If you don't need 20 decimals of precision on your SVG attributes, you can set the `svg.numericPrecision` property to some lower value such as `3`. This will result in automatically clipping decimal values to this level of precision. For example:

```js
import { svg } from '@salamivg/core'

svg({}, root => {
  root.rect({ x: Math.PI, y: Math.PI, width: Math.LN2, height: Math.LN2 })
}).render()
```

Renders:

```svg
<svg viewBox="0 0 100 100" preserveAspectRatio="xMidYMid meet" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="100" height="100">
  <rect x="3.141592653589793" y="3.141592653589793" width="0.6931471805599453" height="0.6931471805599453"></rect>
</svg>
```

Compared to

```js
import { svg } from '@salamivg/core'

svg({}, root => {
  root.numericPrecision = 3 // sets precision to 3 decimal places
  root.rect({ x: Math.PI, y: Math.PI, width: Math.LN2, height: Math.LN2 })
}).render()
```

Which renders:

```svg
<svg viewBox="0 0 100 100" preserveAspectRatio="xMidYMid meet" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="100" height="100">
  <rect x="3.142" y="3.142" width="0.693" height="0.693"></rect>
</svg>
```

### renderSvg()

The most important method that is implemented on the base `Tag` class is `render()`. This returns a string representation of the tag, including all it's attributes and children.

It is completely possible to write your own helper function to write strings to disk, but in case you'd prefer a simplified wrapper, SalamiVG includes the `renderSvg()` function. It accepts two arguments:

1. a `config` object which includes attributes for the root SVG tag, as well as ["render options"](https://github.com/ericyd/salamivg/blob/5f36b2af45cad2796f220dfa300afa748d6fc274/lib/render.js#L15-L19) to describe how the rendering should happen.
2. a "builder" callback which receives a single argument: and instance of the root `SVG` class.

This allows you to cleanly encapsulate all your logic in one place, e.g.

```js
renderSvg(config, (svg) => {
  // do stuff with your SVG
})
```

A special feature of the SVG builder is that it can optionally return a callback that can get executed after the builder returns. This design pattern closely resembles the API of the `useEffect` hook in React, which can optionally return a "cleanup" callback which runs when the useEffect hook re-runs. For SalamiVG, this is a useful place to run side effects after a script has finished executing, such as updating a `seed` value for your random number generator (rng). For example:

```js
let seed = randomSeed()

renderSvg({ loopCount: 10, ...config }, (svg) => {
  const rng = createRng(seed)
  console.log(rng()) // => some number in range [0, 1]

  // this callback will run 10 times; once after each render loop
  return () => {
    // this causes `rng` to generate different numbers on each iteration.
    // this is super useful for generative art, because it allows you to
    // see a lot of variations of a single algorithm and find the "best" seed among the values
    seed = randomSeed()
  }
})
```

### Math

- SalamiVG ships with some math-y functions
- TODO: more detail

### Oscillator noise

- SalamiVG ships with a bespoke noise function called "Oscillator noise". It is comparable to Simplex/Perlin noise, but of course slightly different.
- Oscillator noise is inspired by [FM synthesis](https://en.wikipedia.org/wiki/Frequency_modulation_synthesis), which modulate a base wave with additional waveforms. With the right parameters, it can return values that are similar to [fBM](https://en.wikipedia.org/wiki/Fractional_Brownian_motion).
- The easiest public interface for Oscillator noise is `createOscNoise(seed: string)` which returns a function that accepts 1 or 2 numeric arguments - essentially a 1D or 2D noise function.
- If you want to explore more deeply, you can experiment with the `Oscillator` class directly.
