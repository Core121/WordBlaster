# WordBlaster

A Windows typing game. Words fly across five lanes; type each one and press Enter to blast it before it gets through. Once all five lanes are lost, the game is over.

## Features

- Five levels, each faster than the last
- **Remove Letter** and **Reverse Word** modifiers: harder to read, but worth double points (triple with both on)
- Live characters-per-minute counter
- Custom levels, loaded from a C# file while the game is running

> [!WARNING]
> Custom levels are compiled and run as code. Only load files you trust.

## Run it

Requires Windows and Visual Studio with the .NET desktop development workload.

1. Open `WordBlaster.sln`.
2. If Visual Studio reports that .NET Framework 4.6 is missing, retarget the project to 4.8.
3. Press **F5**.

## Under the hood

Built with C# and Windows Forms as an exercise in design patterns:

| Pattern | Used for |
| --- | --- |
| Abstract Factory | Creating each level's words, shapes and speed |
| Observer | Moving to the next level when the score is high enough |
| Filter | Applying the word modifiers |
| Singleton and dynamic linkage | Loading custom levels |
