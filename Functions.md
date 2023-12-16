# Function Reference

This page provides detailed information about each function available in [Your Project Name]. Use these functions to control sprites, create interactive elements, and define the logic of your game or simulation.

## Movement Functions
- **`FastForward();`**: Increases the sprite's speed temporarily.
- **`Forward();`**: Moves the sprite forward.
- **`Backward();`**: Moves the sprite backward.
- **`Right();`**: Rotates the sprite to the right.
- **`Left();`**: Rotates the sprite to the left.
- **`Rotate(degrees);`**: Rotates the sprite by a specified number of degrees.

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

## Variable Manipulation
- **`Variable = value;`**: Assigns a value to a variable.
- **`Change Variable by value;`**: Increments a variable by the specified value.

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
