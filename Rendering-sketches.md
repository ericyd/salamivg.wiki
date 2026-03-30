Of course, the heart of any generative art library is rendering.

SalamiVG delegates the true pixel-level rendering to the browser (or other SVG-compliant rendering engine). For the purposes of this library, rendering is the process of "writing the SVG code to a text file".

Of course you can write you own helper functions to simplify this process, but since SalamiVG aims to be a one-stop-shop for all your artistic needs, it ships with a simple function to structure your sketches: `renderSvg()`.

## renderSvg()

The most important method that is implemented on the base `Tag` class is `render()`. This returns a `Promise<string>` representation of the tag, including all it's attributes and children.

It is completely possible to write your own helper function to write strings to disk, but in case you'd prefer a simplified wrapper, SalamiVG includes the `renderSvg()` function. It accepts two arguments:

1. a `config` object which includes attributes for the root SVG tag, as well as ["render options"](https://github.com/ericyd/salamivg/blob/5f36b2af45cad2796f220dfa300afa748d6fc274/lib/render.js#L15-L19) to describe how the rendering should happen.
2. a "builder" callback which receives a single argument: and instance of the root `SVG` class.

This allows you to cleanly encapsulate all your logic in one place, e.g.

```js
renderSvg(config, (svg) => {
  // do stuff with your SVG
})
```

## SVG Builder Post Loop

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

The "post loop" also receives contextual arguments which can be useful when operating on the resulting SVG:

- `rendered`: the full rendered SVG string. Can be passed to other programs for post-processing.
- `dirname`: the absolute directory to which the SVG was written.
- `basename`: the file name without the directory or extension.
- `filename`: the absolute file name including directory and extension.

## Async rendering

`renderSvg` can be used with synchronous or asynchronous builder callbacks.

A basic (contrived) async implementation looks like this

```js
import crypto from "node:crypto";
import { promisify } from "node:util";
import { renderSvg, createRng, random } from "./dist/index.js";

const randomBytes = promisify(crypto.randomBytes);

let seed = [0];

renderSvg({ loopCount: 2 }, async (svg) => {
  seed = await randomBytes(1);
  const rng = createRng(seed[0].toString());
  svg.circle({ x: 50, y: 50, radius: random(0, 100, rng), fill: "#c55" });

  return async () => {
    seed = await randomBytes(1);
  };
});
```

A more useful example might be rendering a raster image. For example, you might use [resvg](https://github.com/linebender/resvg) to render the output:

```js
import crypto from 'node:crypto'
import { promisify } from 'node:util'
import { renderSvg, createRng, random } from '@salamivg/core'
import childProcess from 'node:child_process'
import { join } from 'node:path'

const randomBytes = promisify(crypto.randomBytes)
const exec = promisify(childProcess.exec)

let seed = [0]

renderSvg({ loopCount: 2 }, async (svg) => {
  seed = await randomBytes(1)
  const rng = createRng(seed[0].toString())
  svg.circle({ x: 50, y: 50, radius: random(10, 50, rng), fill: '#c55' })

  return async ({ dirname, basename, filename }) => {
    seed = await randomBytes(1)
    await exec(`resvg "${filename}" "${join(dirname, `${basename}.png`)}"`)
  }
})
```

Or, you could use the [@resvg/resvg-js](https://www.npmjs.com/package/@resvg/resvg-js) package:

```js
import crypto from 'node:crypto'
import { promisify } from 'node:util'
import { renderSvg, createRng, random } from './dist/index.js'
import childProcess from 'node:child_process'
import { join } from 'node:path'
import { writeFile } from 'node:fs/promises'
import { Resvg } from '@resvg/resvg-js'

const randomBytes = promisify(crypto.randomBytes)
const exec = promisify(childProcess.exec)

let seed = '0000000000000000'

renderSvg({ loopCount: 1 }, async (svg) => {
  const rng = createRng(seed)
  svg.circle({ x: 50, y: 50, radius: random(10, 50, rng), fill: '#c55' })

  return async ({ dirname, basename, rendered }) => {
    const opts = {
      background: 'rgba(238, 235, 230, .9)',
      fitTo: {
        mode: 'width',
        value: 1200,
      },
    }
    const resvg = new Resvg(rendered, opts)
    const pngData = resvg.render()
    const pngBuffer = pngData.asPng()

    console.info('Original SVG Size:', `${resvg.width} x ${resvg.height}`)
    console.info('Output PNG Size  :', `${pngData.width} x ${pngData.height}`)

    await writeFile(join(dirname, `${basename}.png`), pngBuffer)
  }
})
```

## Config options

The config object accepts many properties. In addition to controlling the render loop, you can also pass [any attributes accepted by the `Svg` class constructor](https://github.com/ericyd/salamivg/wiki/Tags#svg).

Here are the config options specific to the render loop:

- `loopCount: number` (Default: `1`): The number of times you want the loop to run. After this number of loops, the program will exit.
- `openEveryFrame: boolean` (Default: `true`): When `true`, will open every rendered SVG iteration in your browser using the system `open` function, or `start` if on Windows.
- `logFilename: boolean` (Default: `true`): When `true`, logs the rendered file name to the console after each iteration. Only useful for quickly identifying which files were just written to disk.
- `renderDirectory: string` (Default: `screenshots`): The directory (relative to the project root) at which files should be written to disk.
