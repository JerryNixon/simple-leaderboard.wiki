Settings will make your code flexible, ensuring that you don't have hard coded values or magic strings that make your code brittle and quickly calcified. As you add more to your application, remember to keep adding settings as you need them. This layout is an artifact of an existing sample. It's a handy starting place to consider how you will handle settings. 

## Class diagram

```mermaid
classDiagram

    class Settings {
        +enum Direction (Left, Right, Up, Down, Default)
        +int HeartBeatMilliseconds
    }

    class Canvas {
        +Rectangle Size
        +char HorizontalChar
        +char VerticalChar
        +char TopLeftChar
        +char TopRightChar
        +char BottomLeftChar
        +char BottomRightChar
        +char FillChar
        +ConsoleColor BorderBackground
        +ConsoleColor BorderForeground
        +ConsoleColor CanvasBackground
    }

    class Snake {
        +char HeadRightChar
        +char HeadLeftChar
        +char HeadUpChar
        +char HeadDownChar
        +char HeadStopChar
        +char TailChar
        +ConsoleColor HeadBackground
        +ConsoleColor HeadForeground
        +ConsoleColor TailBackground
        +ConsoleColor TailForeground
    }

    class Fruit {
        +ConsoleColor Background
        +ConsoleColor Foreground
    }

    Settings -- Canvas : has
    Settings -- Snake : has
    Settings -- Fruit : has
```

## Let's review

The `Settings` class serves as the cornerstone for flexibility in your codebase. It defines various constants and enumerations like `Direction` and `HeartBeatMilliseconds`, which can be universally accessed to keep the behavior consistent across different parts of the application.

### Canvas
This nested class within `Settings` encapsulates various properties related to the game canvas like dimensions, and console colors. By isolating this, you maintain a Single Responsibility Principle, keeping your game layout easy to manage.

### Snake
Another nested class, `Snake` focuses on attributes specific to the snake entity in the game—like characters representing different parts of the snake and their respective colors. Again, isolating these settings simplifies the code for the snake's behavior.

### Fruit
The `Fruit` class within `Settings` keeps track of attributes specific to the fruits that appear in the game. This makes it straightforward to manage how fruits appear and are interacted with in the game.

It's worth mentioning that this arrangement is only a suggestion. Depending on your unique needs or constraints, you might opt for a different structure. However, using a centralized `Settings` class is an effective strategy for making your codebase adaptable and maintainable.

## Code snippet

This snippet is the implementation of the class diagram above. Again, it's a handy reference to give you a starting place, but also a great representation of what can be designed with just a little C# code. 

```csharp
public static class Settings
    {
        public enum Direction { Left, Right, Up, Down, Default }
        public static readonly int HeartBeatMilliseconds = 100;

        // public static readonly string DatabaseConnectionString 
            = Environment.GetEnvironmentVariable("SnakeDatabaseConnectionString") 
               ?? throw new Exception("SnakeDatabaseConnectionString environment variable is missing.");

        public struct Canvas
        {
            public static readonly Rectangle Size = new(0, 0, 40, 20);
            public static readonly char HorizontalChar = '─';
            public static readonly char VerticalChar = '│';
            public static readonly char TopLeftChar = '┌';
            public static readonly char TopRightChar = '┐';
            public static readonly char BottomLeftChar = '└';
            public static readonly char BottomRightChar = '┘';
            public static readonly char FillChar = ' ';

            public static readonly ConsoleColor BorderBackground = ConsoleColor.White;
            public static readonly ConsoleColor BorderForeground = ConsoleColor.Blue;
            public static readonly ConsoleColor CanvasBackground = ConsoleColor.Gray;
        }

        public struct Snake
        {
            public static readonly char HeadRightChar = '>'; // not all will render ▶
            public static readonly char HeadLeftChar = '<'; // not all will render ◀
            public static readonly char HeadUpChar = '▲';
            public static readonly char HeadDownChar = '▼';
            public static readonly char HeadStopChar = '■';
            public static readonly char TailChar = ' ';

            public static readonly ConsoleColor HeadBackground = ConsoleColor.Gray;
            public static readonly ConsoleColor HeadForeground = ConsoleColor.Blue;
            public static readonly ConsoleColor TailBackground = ConsoleColor.Blue;
            public static readonly ConsoleColor TailForeground = ConsoleColor.Gray;
        }

        public struct Fruit
        {
            public static readonly ConsoleColor Background = ConsoleColor.White;
            public static readonly ConsoleColor Foreground = ConsoleColor.Blue;
        }
    }
```

In C#, both `struct` and `class` serve as blueprints for creating objects, but they come with distinct behaviors and characteristics.

**Struct vs Class**

- **Struct**: A value type, which means that when it is assigned to a new variable, a copy of the value is created. Because structs are lightweight, they're useful for small, immutable data structures.
- **Class**: A reference type, which means that when it is assigned to a new variable, the reference is copied, not the actual object. Classes are more versatile but come with the overhead of garbage collection.

**Choice for Settings**

`Struct` is a compelling choice for something like settings because settings are generally lightweight, small, and don't require inheritance or polymorphism. They're often immutable after initialization, making them good candidates for value types.

**Static Keyword**

The `static` keyword indicates that a member belongs to the type itself rather than any particular object instance. It's invaluable for settings, making them globally accessible without the need to instantiate an object. This is especially beneficial for settings that remain constant throughout the application's lifecycle.

**Readonly Modifier**

The `readonly` modifier ensures that a field can only be assigned at the time of declaration or within the constructor of the same class. It's useful in settings to enforce immutability. Once the setting is initialized, it can't be changed, thus maintaining the integrity of the application configuration.

In essence, a static readonly struct for settings combines the best of these features: the lightweight, value-type nature of structs, the global accessibility afforded by `static`, and the immutability guaranteed by `readonly`.
