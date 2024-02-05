SalamiVG ships with some utility functions


## `array`

`array(n: number): Array<number>`

Returns a new array of length `n` filled with the indices.

Examples:

- `array(3)` returns `[0, 1, 2]`

## `range`

`range(min: number, max: number, step = 1): Array<number>`

Returns a new array filled with values in range `[min, max)`.

Examples:

- `range(2, 8, 2)` returns `[2, 4, 6]`

## `rangeWithIndex`

`rangeWithIndex(min: number, max: number, step = 1): Array<number>`

Returns a new array filled with tuples of `[number, index]`.

Examples:

- `range(2, 8, 2)` returns `[[2, 0], [4, 1], [6, 2]]`

## `degToRad`

`degToRad(degrees: number): number`

Converts degrees to radians

Examples:

- `degToRad(180) === Math.PI`

## `map`

`map(beforeLeft: number, beforeRight: number, afterLeft: number, afterRight: number, value: number, shouldClamp = false): number`

Maps values from one numeric domain to another numeric domain.

Examples:

- `map(0, 1, 10, 20, 0.5) === 15`
- `map(0, 1, 10, 20, 1.5, true) === 20`

## `pickBy`

`pickBy<T>(test: (val) => boolean, obj: Record<string, T>): Record<string, T>`

Returns a new object where key/value pairs match the predicate `test` function.

Examples:

- `pickBy(val => val % 2 === 0, { a: 1, b: 2, c: 3, d: 4 })` returns `{ b: 2, d: 4 }`

## `clamp`

`clamp(min: number, max: number, value: number): number`

Returns a number clamped to the specified range

Examples:

- `clamp(0, 100, 101) === 100`
- `clamp(0, 100, -1) === 0`
- `clamp(0, 100, 50) === 50`

## `quantize`

`quantize(quantum: number, value: number): number`

Returns a value quantized to the nearest `quantum`. Think of it as a "round to the nearest" function.

Examples:

- `quantize(5, 13) === 15`
- `quantize(5, 21) === 20`
