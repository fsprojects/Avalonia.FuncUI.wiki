# Welcome to the Avalonia.FuncUI wiki!

## Basic Setup

The following steps provide guidance for setting up a minimal POC app using the [Elmish Counter example](https://github.com/JaggerJo/Avalonia.FuncUI/tree/master/src/Examples/CounterElmishExample), following [@JaggerJo](https://github.com/JaggerJo)'s advice from [#9](https://github.com/JaggerJo/Avalonia.FuncUI/issues/9). In the future this may be deprecated by the introduction of dotnet templates.

1. **Create a new F# .Net core console application**

2. **Add the following nuget dependencies to your project:**

    `Avalonia.Desktop`

    `JaggerJo.Avalonia.FuncUI`

    `JaggerJo.Avalonia.FuncUI.Elmish`

3. **Create the following 3 files and add it to your project and copy paste the code from the [example files](https://github.com/JaggerJo/Avalonia.FuncUI/tree/master/src/Examples/CounterElmishExample)**.

    - Lib.fs
    - Counter.fs
    - Main.fs

    Make sure to reference these files in the exact order from above.

4. **Build and execute your app**. 

    You should now see the simple counter UI and a Visual studio debug console that logs the messages dispatched in the app.