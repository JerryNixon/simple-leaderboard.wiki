Other classes that will help your solution are the `Utility` and `Settings` class. Utility will make your overall code smaller while you isolate logic into it and simply reference it from your code. Adding Utilities when you experience large blocks of logic should be your default behavior. 

## Class diagram

```mermaid
classDiagram
    class Utility {
        +Point GetRandomSafePoint(Canvas, Point[])
        +Point WrapPoint(Point, Settings.Direction, Canvas)
        +Point MovePoint(Point, Settings.Direction)
        +void Write(string, int, int, ConsoleColor?, ConsoleColor?)
        +char ConvertDirectionToChar(Settings.Direction)
        +Settings.Direction ConvertDirectionFromKey(ConsoleKeyInfo, Settings.Direction)
        +void WaitFor(out ConsoleKey, ConsoleKey[])
    }
```

## Let's review

Remember these example methods are artifacts of a working sample. They may help you as you plan to modularize your code. Here's a description of each to help you think through your approach.

### GetRandomSafePoint Method
`GetRandomSafePoint()` generates a random point within a given canvas. It avoids any points that are specified in the `avoid` parameter. Handy for positioning fruits or other objects on the canvas while ensuring they don't overlap with existing elements.

### WrapPoint Method
`WrapPoint()` handles the wrapping of a point when it crosses the border of a canvas. For instance, if a point moves off the right edge, it reappears on the left.

### MovePoint Method
`MovePoint()` changes the coordinates of a point based on a specified direction. It acts as a directional guide for objects that need to move around the canvas.

### Write Method
`Write()` deals with text display on the console. It sets colors and positions, making the visual output more controlled and appealing.

### ConvertDirectionToChar Method
`ConvertDirectionToChar()` takes a direction enum and returns the appropriate character to represent the head of the snake based on its current direction.

### ConvertDirectionFromKey Method
`ConvertDirectionFromKey()` handles key inputs to change the snake's direction. It also includes logic to prevent the snake from reversing its direction, which would be an illegal move in most snake games.

### WaitFor Method
`WaitFor()` waits for a specific key input from the user among a set of allowed keys. Useful for menu selections or controlling game states.

This `Utility` class acts as a toolbox for the main game logic, keeping the core classes clean and focused on their primary responsibilities. It's akin to a Swiss Army knife for your code, offering a variety of tools that are frequently needed but don't inherently belong in any single class.