SalamiVG ships with a bespoke noise function called "Oscillator noise". It is comparable to Simplex/Perlin noise, but of course slightly different.

Oscillator noise is inspired by [FM synthesis](https://en.wikipedia.org/wiki/Frequency_modulation_synthesis), which modulate a base wave with additional waveforms. With the right parameters, it can return values that are similar to [fBM](https://en.wikipedia.org/wiki/Fractional_Brownian_motion).

The easiest public interface for Oscillator noise is `createOscNoise(seed: string)` which returns a function that accepts 1 or 2 numeric arguments - essentially a 1D or 2D noise function.

If you want to explore more deeply, you can experiment with the `Oscillator` class directly.

## Scaling values

Noise is a very useful thing for generative art, but it is common to need to modify the values returned from a noise function in order to match the aesthetics you are trying to generate. Specifically, it is common to need to modify the "scale" of the x/y coordinates passed to a noise function in order to make the wavelengths longer or shorter, based on your canvas size.

The `createOscNoise` function accepts two optional scaling arguments. The first scales the x/y coordinates, and the second scales the output value. Typically the output value will be in the range `[-1, 1]`, and passing a third value will apply a scalar to this output range.

For example: `createOscNoise('seed', 0.2, 5)` will return values in the range `[-5, 5]`, and the noise gradients will vary much more gradually across the x/y plane.

## Examples

There is an example sketch using oscillator noise [in the /examples folder of this repo](https://github.com/ericyd/salamivg/blob/ee68f4d6740c5c4b46c70412e377187cd96062d4/examples/oscillator-noise.js). You can see the rendered output [in the project README](https://github.com/ericyd/salamivg/blob/ee68f4d6740c5c4b46c70412e377187cd96062d4/README.md#examples)

