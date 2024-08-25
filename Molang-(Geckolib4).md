Molang is a power expression-based language that can be used to make complex and impressive animations.
It does require surpassing a small learning curve to initially pick up, but once learned it becomes intuitive and a very useful tool.

# What is it exactly?
Molang allows you to type directly write mathematical expressions into your animation keyframe, allowing you to dynamic animations with minimal effort.
For example, instead of typing `20` into your keyframe animation value, you could type `5 * 4`, which would automatically evaluate to 20.

That doesn't seem very useful at face value, but when you add in the ability to use mathematical functions and queries, it becomes much more powerful.
For example, you could use the `math.cos` function to automatically calculate the cosine of a value: `math.cos(5)`.

Or you can use queries, which are a way to retrieve in-game values as doubles for direct magic use in your expressions.
For example, you could use the `query.anim_time` query to based your animation off the time in seconds the animation has been running: `math.cos(query.anim_time)` would cause your animation to automatically move back and forth smoothly, without any further effort

You can start to see from here where this is going. When you allow for both queries and functions, and full mathematical expression, it becomes obvious how powerful this can be, especially when you start to consider more complex expressions, E.G.

`((-0.2 + 1.5 * (math.abs(math.mod(query.ground_speed, 13) - 6.5) - 3.25) / 3.25) * query.ground_speed) * 57.3"`

# More info
You can read more information on Molang [here](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/molangreference/examples/molangconcepts/molangintroduction?view=minecraft-bedrock-stable). Note that GeckoLib's implementation of molang is slightly different to Microsoft's, in that some queries or functions may take slightly different arguments, or some may be added or missing.

# Table of Contents
- [Operators](https://github.com/bernie-g/geckolib/wiki/Molang-(Geckolib4)#operators)
- [Functions](https://github.com/bernie-g/geckolib/wiki/Molang-(Geckolib4)#functions)

# Expressions
GeckoLib supports most basic logical and mathematical operators, as well as most standard queries and functions, which can be combined in any sensible way.
See below for supported feature components in GeckoLib

## Operators
Operators are expression symbols that represent an action to take in the expression

| Operator | Function                      | Description                                                                                                                                                           |
|----------|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `+`        | Addition                      | Adds two values together                                                                                                                                              |
| `-`        | Subtraction                   | Subtracts one value from another                                                                                                                                      |
| `*`        | Multiplication                | Multiplies one value by another                                                                                                                                       |
| `/`        | Division                      | Divides one value by another                                                                                                                                          |
| `%`        | Modulus                       | Returns the modulo (remainder) when dividing one number by another                                                                                                    |
| `^`        | Exponent                      | Raise one value to the power of another                                                                                                                               |
| `&&`       | Logical AND                   | Returns 1 if both conditions return a non-zero value, otherwise 0                                                                                                     |
| `\|\|`     | Logical OR                    | Returns 1 if either condition returns a non-zero value, otherwise 0                                                                                                   |
| `!`        | Logical NOT                   | Returns 1 if the following value returns 0, otherwise 1                                                                                                               |
| `<`        | Less Than                     | Returns 1 if the left value is smaller than the right value, otherwise 0                                                                                              |
| `<=`       | Less Than or Equal            | Returns 1 if the left value is smaller than or equal to the right value, otherwise 0                                                                                  |
| `>`        | Greater Than                  | Returns 1 if the left value is larger than the right value, otherwise 0                                                                                               |
| `>=`       | Greater Than or Equal         | Returns 1 if the left value is larger than or equal to the right value, otherwise 0                                                                                   |
| `==`       | Equal                         | Returns 1 if the left value is equal to the right value, otherwise 0                                                                                                  |
| `!=`       | Not Equal                     | Returns 1 if the left value is not equal to the right value, otherwise 0                                                                                              |
| `=`        | Variable Assignment           | Sets a user-determined variable to the given value, for arbitrary use elsewhere                                                                                       |
| `? :`      | Ternary                       | Evaluates the left expression. If a non-zero value given, return the middle expression, otherwise return the right expression                                         |
| `()`       | Brackets                      | Evaluates the expression inside the brackets before exposing it to outside expression conditions                                                                      |
| `;`        | Compound Expression Separator | Delimiter to split your expression into multiple expressions that run in order before returning the final expression's value. Typically used for variable assignments |

## Functions
Functions are expression components that allow provision of one or more numerical parameters, to generate a resultant value

| Name                    | Function                        | Description                                                                                                                                                            | Parameters                                       |
|-------------------------|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `math.abs`              | Absolute                        | Returns the absolute (non-negative) equivalent of the input value                                                                                                      | `input`                                          |
| `math.acos`             | Arc-cosine                      | Returns the arc-cosine of the input value angle, with the input angle converted to radians                                                                             | `input` (degrees)                                |
| `math.asin`             | Arc-sine                        | Returns the arc-sine of the input value angle, with the input angle converted to radians                                                                               | `input` (degrees)                                |
| `math.atan`             | Arc-tangent                     | Returns the arc-tangent of the input value angle, with the input angle converted to radians                                                                            | `input` (degrees)                                |
| `math.atan2`            | Arc-tangent (theta)             | Returns the arc-tangent theta of the input rectangular coordinate values (y,x), with the output converted to degrees                                                   | `y`, `x`                                         |
| `math.ceil`             | Ceiling                         | Returns the smallest value that is greater than or equal to the input value and is equal to an integer                                                                 | `input`                                          |
| `math.clamp`            | Clamp                           | Returns the first input value if is larger than the second input value and less than the third input value; or else returns the nearest of the second two input values | `value`, `min`, `max`                            |
| `math.cos`              | Cosine                          | Returns the cosine of the input value angle, with the input angle converted to radians                                                                                 | `input` (degrees)                                |
| `math.die_roll`         | Dice Roll                       | Returns a random value determined by the sum of `n` random values generated within in a given range, optionally seeded                                                 | `rolls`, `minroll`, `maxroll`, `seed` (Optional) |
| `math.die_roll_integer` | Dice Roll (Integer)             | Returns a random value determined by the sum of `n` random values generated within in a given range, optionally seeded, with the resultant value being an integer      | `rolls`, `minroll`, `maxroll`, `seed` (Optional) |
| `math.exp`              | Euler's Exponent                | Returns euler's number raised to the power of the input value                                                                                                          | `input`                                          |
| `math.floor`            | Floor                           | Returns the largest value that is less than or equal to the input value and is equal to an integer                                                                     | `input`                                          |
| `math.hermite_blend`    | Hermite Interpolation           | Returns the [Hermite Polynomial](https://en.wikipedia.org/wiki/Hermite_polynomials) (basis `3t^2 - 2t^3`) curve interpolation value based on the input value           | `input`                                          |
| `math.lerp`             | Linear-Interpolate              | Returns the first value plus the difference between the first and second input values multiplied by the third input value                                              | `min`, `max`, `delta`                            |
| `math.lerprotate`       | Rotational Linear-Interpolation | Returns the first value plus the difference between the first and second input values multiplied by the third input value, wrapping the end result as a degrees value  | `min`, `max`, `delta`                            |
| `math.ln`               | Euler-Logarithmic               | Returns the log value (euler base) of the input value                                                                                                                  | `input`                                          |
| `math.max`              | Max                             | Returns the greater of the two input values                                                                                                                            | `inputA`, `inputB`                               |
| `math.min`              | Min                             | Returns the lesser of the two input values                                                                                                                             | `inputA`, `inputB`                               |
| `math.mod`              | Modulus                         | Returns the remainder value of the input value when modulo'd by the modulus value                                                                                      | `input`, `modulus`                               |
| `math.pi`               | PI                              | Returns PI (π)                                                                                                                                                         | None                                             |
| `math.pow`              | Exponent                        | Returns the input value raised to the power of the second input value                                                                                                  | `input`, `exponent`                              |
| `math.random`           | Random                          | Returns a random value between 0 and `inputA`, or betweeen `inputA` and `inputB`, optionally seeded                                                                    | `inputA`, `inputB` (Optional), `seed` (Optional) |
| `math.random_integer`   | Random Integer                  | Returns a random value between 0 and `inputA`, or betweeen `inputA` and `inputB`, optionally seeded, with the resultant value being an integer                         | `inputA`, `inputB` (Optional), `seed` (Optional) |
| `math.round`            | Round                           | Returns the closest integer value to the input value                                                                                                                   | `input`                                          |
| `math.sin`              | Sine                            | Returns the sine of the input value angle, with the input angle converted to radians                                                                                   | `input` (degrees)                                |
| `math.sqrt`             | Square-root                     | Returns the square root of the input value                                                                                                                             | `input`                                          |
| `math.to_deg`           | Radians-to-Degrees              | Converts the input radians value to degrees                                                                                                                            | `input` (radians)                                |
| `math.to_rad`           | Degrees-to-Radians              | Converts the input degrees value to radians                                                                                                                            | `input` (degrees)                                |
| `math.trunc`            | Truncate                        | Returns the closest value that is equal to the input value or closer to zero, and is equal to an integer                                                               | `input`                                          |