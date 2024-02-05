The root of all that is good!

TODO: add details

```
/**
* @param {Vector2} other 
* @returns {Vector2}
*/
add(other)
/**
* @param {Vector2} other 
* @returns {Vector2}
*/
subtract(other)
/**
* @param {number} n
* @returns {Vector2}
*/
divide(n)
/**
* @param {number} n
* @returns {Vector2}
*/
multiply(n)
/**
* Alias for `multiply`
* @param {number} n
* @returns {Vector2}
*/
scale(n)
/**
* Returns a Vector2 that is a mix
* @param {Vector2} a 
* @param {Vector2} b 
* @param {number} mix a mix percentage in range [0, 1] where 0 returns a and 1 returns b
* @returns {Vector2}
*/
static mix(a, b, mix)
/**
* @param {Vector2} other 
* @returns {number}
*/
distanceTo(other)
/**
* The euclidean length of the vector
* @returns {number}
*/
length()
/**
* Dot product
* @param {Vector2} other 
*/
dot(other)
/**
* @param {Vector2} other 
* @returns {number}
*/
angleTo(other)
/**
* @param {Vector2} a
* @param {Vector2} b 
* @returns {Vector2}
*/
static midpoint(a, b)
/**
*
* @param {number} xMin
* @param {number} xMax
* @param {number} yMin
* @param {number} yMax
* @param {import('./random.js').Rng} rng
* @returns {Vector2}
*/
static random(xMin, xMax, yMin, yMax, rng)
/**
* Constructs a Vector2 instance from the given angle, in Radians.
* @param {Radians} angle 
* @returns {Vector2}
*/
static fromAngle(angle)
/**
* Returns a new Vector2, randomly offset by a maximum of `amount`
* @param {number} amount 
* @param {import('./random.js').Rng} rng 
* @returns {Vector2}
*/
jitter(amount, rng)
/**
* Value equality check
* @param {Vector2} other 
* @returns {boolean}
*/
eq(other)
```