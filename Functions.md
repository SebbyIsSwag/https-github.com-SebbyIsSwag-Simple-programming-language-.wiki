# Function Reference

This page provides detailed information about each function available in [Your Project Name]. Use these functions to control sprites, create interactive elements, and define the logic of your game or simulation.

## Movement Functions
- **`FastForward();`**: Increases the sprite's speed temporarily.
- **`Forward();`**: Moves the sprite forward.
- **`Backward();`**: Moves the sprite backward.
- **`Right();`**: Rotates the sprite to the right.
- **`Left();`**: Rotates the sprite to the left.
- **`Rotate(degrees);`**: Rotates the sprite by a specified number of degrees.
- **`x.position`**: Finds the x position of a sprite.
- **`y.position`**: Finds the y position of a sprite.

## Control Structures
- **`If(condition);`**: Executes the following block if the condition is true.
- **`If(condition) then { ... } Else { ... };`**: Executes the first block if the condition is true, otherwise executes the else block.
- **`Repeat(times);`**: Repeats the following block a specified number of times.
- **`RepeatUntil(condition);`**: Repeats the following block until the condition becomes true.
- **`#During#;`**: Executes a block of code while a certain condition is true.

## Logical and Mathematical Operations
- **`# + #;`**: Adds two values.
- **`# - #;`**: Subtracts the second value from the first.
- **`# == #;`**: Checks if two values are equal.
- **`# < #`**: Is # smaller than #?
- **`# > #`**: Is # larger than #?
- **`# <= #`**: is # approximately smaller than #?
- **`# >= #`**: is # approximately larger than #?
- **`not(#)`**: If # is false, than not will return true.
- **`# or #`**: If # and/or # is true, it will return true.
- **`# and #`**: if both is true, it will return true.
- **`# xor #`**: If one of the values is true, it will return true. If both are true, it will return false.

## Variable Manipulation
- **`Variable = value;`**: Assigns a value to a variable.
- **`Change Variable by value;`**: Increments a variable by the specified value.
- **`list()`**: Finds an array or a variable.
- **`add#to#`**: Adds to an array or a variable.
- **`replace#with#`**: Replaces an item in an array or a letter in a variable.
- **`item#of#`**: Returns an item # in an array #, or a letter # in a variable #.
- **`indexof#in#`**: Returns the index of # in an array # or a letter # in a variable #.

## Game-Specific Functions
- **`it?`**: Checks if the current sprite is 'it'.
- **`touching OtherSprite?`**: Checks if the current sprite is touching another sprite.
- **`PlayGameFunction();`**: Triggers the 'it' game function.
- **`Attack();`**: Causes the sprite to fast forward while pushing the other sprite.

## Custom Functions
- **`DefineFunction(name, function);`**: Defines a custom function with the specified name and functionality.

## Example Usage
Here's an example showing how some of these functions can be used:

```simple-programming-language
DefineFunction('MoveAndRotate', function(sprite) {
    Forward(sprite);
    Rotate(sprite, 90);
});

If(sprite.x > 100) {
    PlayGameFunction();
}

Repeat(5) {
    FastForward(sprite);
}
Tips for Using Functions
Pay attention to the syntax and parameters required for each function.
Combine multiple functions to create complex behaviors and interactions.
Experiment with different functions to learn how they affect the sprites and the environment.
For more detailed examples and tutorials, visit our Examples and Tutorials page.
