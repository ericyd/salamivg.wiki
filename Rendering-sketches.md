Of course, the heart of any generative art library is rendering.

SalamiVG delegates the true pixel-level rendering to the browser (or other SVG-compliant rendering engine). For the purposes of this library, rendering is the process of "writing the SVG code to a text file".

Of course you can write you own helper functions to simplify this process, but since SalamiVG aims to be a one-stop-shop for all your artistic needs, it ships with a simple function to structure your sketches: `renderSvg()`.

## renderSvg()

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

renderSvg({ loopCount: 10 }, (svg) => {
  const rng = createRng(seed)
  console.log(rng()) // => some number in range [0, 1)

  // this callback will run 10 times; once after each render loop
  return () => {
    // this causes `rng` to generate different numbers on each iteration.
    // this is super useful for generative art, because it allows you to
    // see a lot of variations of a single algorithm and find the "best" seed among the values
    seed = randomSeed()
  }
})
```

### Config options

The config object accepts many properties. In addition to controlling the render loop, you can also pass [any attributes accepted by the `Svg` class constructor](https://github.com/ericyd/salamivg/wiki/Tags#svg).

Here are the config options specific to the render loop:

- `loopCount: number` (Default: `1`): The number of times you want the loop to run. After this number of loops, the program will exit.
- `openEveryFrame: boolean` (Default: `true`): When `true`, will open every rendered SVG iteration in your browser using the system `open` function. The `open` function might not work on Windows, please open an issue if this is important to you.
- `logFilename: boolean` (Default: `true`): When `true`, logs the rendered file name to the console after each iteration. Only useful for quickly identifying which files were just written to disk.
- `renderDirectory: string` (Default: `screenshots`): The directory (relative to the project root) at which files should be written to disk.
