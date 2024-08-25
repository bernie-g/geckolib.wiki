Molang is a power expression-based language that can be used to make complex and impressive animations.
It does require surpassing a small learning curve to initially pick up, but once learned it becomes intuitive and a very useful tool.

# What is it exactly?
Molang allows you type directly write mathematical expressions into your animation keyframe, allowing you to dynamic animations with minimal effort.
For example, instead of typing `20` into your keyframe animation value, you could type `5 * 4`, which would automatically evaluate to 20.

That doesn't seem very useful at face value, but when you add in the ability to use mathematical functions and queries, it becomes much more powerful.
For example, you could use the `math.cos` function to automatically calculate the cosine of a value: `math.cos(5)`.

Or you can use queries, which are a way to retrieve in-game values as doubles for direct magic use in your expressions.
For example, you could use the `query.anim_time` query to based your animation off the time in seconds the animation has been running: `math.cos(query.anim_time)` would cause your animation to automatically move back and forth smoothly, without any further effort

You can start to see from here where this is going. When you allow for both queries and functions, and full mathematical expression, it becomes obvious how powerful this can be, especially when you start to consider more complex expressions, E.G.

`((-0.2 + 1.5 * (math.abs(math.mod(query.ground_speed, 13) - 6.5) - 3.25) / 3.25) * query.ground_speed) * 57.3"`

# More info
You can read more information on Molang [here](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/molangreference/examples/molangconcepts/molangintroduction?view=minecraft-bedrock-stable). Note that GeckoLib's implementation of molang is slightly different to Microsoft's, in that some queries or functions may take slightly different arguments, or some may be added or missing.

# Expressions
GeckoLib supports most basic logical and mathematical operators, as well as most standard queries and functions, which can be combined in any sensible way.
See below for supported feature components

## Operators
| Operator | Function              | Description                                                                          |
|----------|-----------------------|--------------------------------------------------------------------------------------|
| +        | Addition              | Adds two values together                                                             |
| -        | Subtraction           | Subtracts one value from another                                                     |
| *        | Multiplication        | Multiplies one value by another                                                      |
| /        | Division              | Divides one value by another                                                         |
| %        | Modulus               | Returns the modulo (remainder) when dividing one number by another                   |
| ^        | Exponent              | Raise one value to the power of another                                              |
| &&       | Logical AND           | Returns 1 if both conditions return a non-zero value, otherwise 0                    |
| \|\|     | Logical OR            | Returns 1 if either condition returns a non-zero value, otherwise 0                  |
| !        | Logical NOT           | Returns 1 if the following value returns 0, otherwise 1                              |
| <        | Less Than             | Returns 1 if the left value is smaller than the right value, otherwise 0             |
| <=       | Less Than or Equal    | Returns 1 if the left value is smaller than or equal to the right value, otherwise 0 |
| >        | Greater Than          | Returns 1 if the left value is larger than the right value, otherwise 0              |
| >=       | Greater Than or Equal | Returns 1 if the left value is larger than or equal to the right value, otherwise 0  |
| ==       | Equal                 | Returns 1 if the left value is equal to the right value, otherwise 0                 |
| !=       | Not Equal             | Returns 1 if the left value is not equal to the right value, otherwise 0             |
| =        | Variable Assignment   | Sets a user-determined variable to the given value, for arbitrary use elsewhere      |
