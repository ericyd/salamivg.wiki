## Guide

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

### renderSvg()

- TODO
- mention return function type

### Math

- TODO

### Oscillator noise

- TODO
