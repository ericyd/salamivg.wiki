## Contents

- [Grid](#grid)
- [Fractalized Line](#fractalized-line)

## Grid

The `Grid` data structure has two intended uses:

1. Provide an easy iterator over a 2D matrix.
2. Provide an easy interface for storing/retrieving data that adheres to a grid/matrix structure.

Let's look at examples of both

### Iterator over 2D matrix

Sometimes it is useful to iterate over a 2D matrix without having to set up a nested loop. In particular, having a single iterator is useful if you want to `continue` or `break`, since doing so in a nested loop requires some additional work.

The `Grid` constructor takes a variety of arguments, which are probably best explained by examples.

The simplest way to create a `Grid` is be defining your `columnCount` and `rowCount` properties.

```js
for (const [{ x, y }] of new Grid({ columnCount: 3, rowCount: 4 })) {
  console.log(x, y) // (0,0), (1,0), (2,0), (0,1), (1,1), (2,1), (0,2), (1,2), (2,2), (0,3), (1,3), (2,3)
}
```

If you prefer to iterate in a column-major order, you can use the `order` argument.

```js
for (const [{ x, y }] of new Grid({ columnCount: 3, rowCount: 4, order: 'column major' })) {
  console.log(x, y) // (0,0), (0,1), (0,2), (0,3), (1,0), (1,1), (1,2), (1,3), (2,0), (2,1), (2,2), (2,3)
}
```

You can also define x/y bounds. Note that the range is always `[min, max)`.

```js
for (const [{ x, y }] of new Grid({ xMin: 2, xMax: 4, yMin: 5, yMax: 7 })) {
  console.log(x, y) // (2,5), (3,5), (2,6), (3,6)
}
```

Step size can optionally be defined by x and y directions.

```js
for (const [{ x, y }] of new Grid({ xMin: 2, xMax: 8, xStep: 2, yMin: 5, yMax: 9, yStep: 2 })) {
  console.log(x, y) // (2,5), (4,5), (6,5), (2,7), (4,7), (6,7)
}
```

The iterator yields an array of 3 elements:

- `position: Vector2`: The grid/matrix position, expressed as a Vector2
- `value: T`: Whatever value is held in the `Grid` at this position. It will be `undefined` if nothing was set.
- `index: number`: The integer index of the iteration cycle.

```js
for (const [_position, value, index] of new Grid({ columnCount: 2, rowCount: 2, fill: 'a' })) {
  console.log(value, index) // (a,0), (a,1), (a,2), (a,3)
}
```

### Data storage/retrieval for 2D matrix-structured data

Sometimes it is useful to have an easy way to store arbitrary data in a grid/matrix structure, without having to rely on nested arrays. I've always found the `matrix[0][2]` syntax to be very clunky. The `Grid` structure provides an easy way to store and retrieve this data.

> [!TIP]
> The `fill` property provides a way to initialize all the cells of the `Grid` with a certain piece of data. Currently it only accepts a static piece of data; future versions might accept a callback which receives the position and index as an argument.

```js
const grid = new Grid({ columnCount: 3, rowCount: 3, fill: false })
grid.set(0, 0, true)
grid.set(1, 1, true)
grid.set(2, 2, true)

for (const [position, isFilled] of grid) {
  if (isFilled) {
    console.log(position.toString()) // `Vector2 { x: 0, y: 0 }, Vector2 { x: 1, y: 1 }, Vector2 { x: 2, y: 2 }
  }
}
```

> [!WARNING]
> Unfortunately, due to the way SalamiVG implements TypeScript type declarations, it isn't possible to add a generic typedef to the Grid constructor. This means that the values stored in your `Grid` will be of type `any` when used in a TypeScript sketch. Of course, this doesn't matter if you're writing sketches in plain JavaScript.

## Fractalized Line

`FractalizedLine` is a weird name for a line which has been recursively subdivided, where the midpoint of each subdivision is offset perpendicular to the line's orientation by a random amount. This can create "noisy" lines with some interesting shapes! The idea of this data structure was inspired by [this rectangleworld blog post](http://rectangleworld.com/blog/archives/462); the algorithmic content has been removed from that post but this data structure lives on.

The idea of a "fractalized line" is this: start with a list of points (at least 2), and then add noise to the line recursively by subdividing and offsetting the midpoints. Here's an example:

```js
const rng = createRng()
const points = [vec2(0, 0), vec2(svg.width, svg.height)]
const line = new FractalizedLine(points, rng)
svg.path(line.perpendicularSubdivide(10, 0.25).path())
```

The `perpendicularSubdivide` method is the primary useful method on the `FractalizedLine` class. After the subdivision occurs, you can access the raw `points: Vector2[]` property, or use the `path()` method to return an instance of the `Path` component.

`perpendicularSubdivide` takes 2 arguments:

- `subdivisionCount: number` (Required): The number of times the line should be subdivided. Remember this is recursive, so if a line starts with 2 points and is subdivided 3 times, the resulting line will have 9 points: the first subdivision will result in a line with 3 points (add 1 midpoint), the next subdivision will result in 5 points (add 1 midpoint for each of the 2 segments), and the final subdivision will result in 9 points (add 1 midpoint for each of the 4 segments).
- `offsetPercentage: number` (Default: 0.5): This defines how large the perpendicular offset can be when subdivisions occur. The maximum magnitude of offset is defined as the `offsetPercentage` times half the segment length.
